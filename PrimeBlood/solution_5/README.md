# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-wheel-yellowgreen)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-no-green)
![Parallelism](https://img.shields.io/badge/Parallel-yes-green)
![Bit count](https://img.shields.io/badge/Bits-1-green)

This is a wheel sieve in Blood. One byte covers 30 numbers: its eight bits stand for the eight residues that 2, 3 and 5 do not divide. The flags are in a `Vec<u8>` that is allocated at run time for every pass.

## How it works

1. **Presieve.** The primes known in advance are the 25 primes below 100. 2, 3 and 5 make up the wheel. The multiples of 7 to 97 come from eleven repeating patterns, most of them for two primes each. `make_table` composes the patterns from the primes they cover, one multiple at a time, when the program is compiled. Every pass combines them over its own sieve.
2. **Factors from 101 to 180.** These are found in the sieve at run time. They are cleared eight at a time: each factor's pattern is built at run time, and then all eight are applied to one 512-byte block after the other. The first batch starts below its square, so it also hits the factors themselves, and these flags are restored afterwards.
3. **Factors above 180.** These are found in the sieve at run time too, and cleared on their own from the square on. One turn of the wheel is eight multiples, and each of these eight streams always sets the same bit. Each residue class has its own routine with constant bits.

A factor is only read from a flag that is already final. After the presieve, all flags below 101 * 101 are final, and every factor up to 180 has been cleared before a larger one is used.

The step 1 and 2 loops work on `u8x64` vectors. Index masks and equally long slices remove the bounds checks from the hot loops, so there is no unsafe code.

`jamieharwood_w30` is single-threaded. `jamieharwood_w30_par` runs independent sieves on every thread for 5 seconds and adds up the passes.

## Run instructions

With Blood 0.0.30 and a C compiler:

```
export BLOOD_CPU=native
blood test --release
blood build --opt 3 -o primeblood
./primeblood
```

`BLOOD_CPU=native` generates code for the CPU of the machine that builds it, like `-march=native` for a C compiler. Without it Blood targets `x86-64-v3`, which has no AVX-512.

Docker:

```
docker build -t primeblood-5 .
docker run --rm primeblood-5
```

The image must be built on the machine that runs it, as the benchmark does. It downloads the official Blood 0.0.30 release and checks its SHA-256, because Ubuntu has no Blood package.

## Output

Measured in Docker on a 4-core Intel Xeon (Emerald Rapids, AVX-512, 48 KB L1d and 2 MB L2 per core):

```
jamieharwood_w30;239742;5.000015;1;algorithm=wheel,faithful=yes,bits=1
jamieharwood_w30_par;948174;5.000019;4;algorithm=wheel,faithful=yes,bits=1
```
