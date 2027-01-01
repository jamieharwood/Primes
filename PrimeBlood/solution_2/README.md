# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-other-yellowgreen)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-no-green)
![Parallelism](https://img.shields.io/badge/Parallel-yes-green)
![Bit count](https://img.shields.io/badge/Bits-1-green)

This is a sieve in Blood that leaves out the multiples of 2, 3 and 5 and clears some of its factors in batches. One byte covers 30 numbers: its eight bits stand for the eight residues that 2, 3 and 5 do not divide. The flags are in a `Vec<u8>` that is allocated at run time for every pass.

## How it works

1. **Presieve.** The primes known in advance are the 25 primes below 100. 2, 3 and 5 make up the wheel. The multiples of 7 to 97 come from eleven repeating patterns, most of them for two primes each. `make_table` composes the patterns from the primes they cover, one multiple at a time, when the program is compiled. Every pass combines them over its own sieve.
2. **Factors from 101 to 180.** These are found in the sieve at run time. They are cleared eight at a time: each factor's pattern is built at run time, and then all eight are applied to one 512-byte block after the other. The first batch starts below its square, so it also hits the factors themselves, and these flags are restored afterwards.
3. **Factors above 180.** These are found in the sieve at run time too, and cleared on their own from the square on. One turn of the wheel is eight multiples, and each of these eight streams always sets the same bit. Each residue class has its own routine with constant bits.

A factor is only read from a flag that is already final. After the presieve, all flags below 101 * 101 are final, and every factor up to 180 has been cleared before a larger one is used.

The step 1 and 2 loops work on `u8x64` vectors. Index masks and equally long slices remove the bounds checks from the hot loops, so there is no unsafe code.

`jamieharwood_w30_batch` is single-threaded. `jamieharwood_w30_batch_par` runs independent sieves on every thread for 5 seconds and adds up the passes.

## Why this is tagged `other`

Without step 2 this would be a wheel algorithm as [CONTRIBUTING.md](../../CONTRIBUTING.md#wheel-algorithm) describes it: the primes known in advance are the smallest ones, in order and below 100, all other factors are found in the sieve at run time, and the patterns are composed in code.

Step 2 is the reason for the tag. It takes eight factors between 101 and 180 from the sieve first, and then clears the multiples of all eight in each block. The next factors are therefore sought before the multiples of the first one have been cleared. CONTRIBUTING.md defines the outer loop of the [base algorithm](../../CONTRIBUTING.md#base-algorithm) as searching for the next prime and then clearing that prime's multiples. The review of [#1103](https://github.com/PlummersSoftwareLLC/Primes/pull/1103) spelled out what follows from that: clearing one factor block by block is fine as long as its pass is finished before the next prime is sought, and a solution that doesn't do so is `other`. We apply the same reading here. `rogiervandam_other` in PrimeC/solution_5 and `pbednarcik-hybrid-segmented` in PrimeCSharp/solution_4 are tagged `other` for a similar reason.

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
docker build -t primeblood-2 .
docker run --rm primeblood-2
```

The image must be built on the machine that runs it, as the benchmark does.

## Toolchain

The Dockerfile pins Blood 0.0.30. It downloads the official release tarball from GitHub and checks its SHA-256. No Linux distribution that we know of packages Blood. Building it from source doesn't avoid a prebuilt binary either: the compiler is written in Blood, so the build has to start from an existing Blood compiler.

## Output

Median of three Docker runs on a 4-core Intel Xeon VM (Emerald Rapids, AVX-512, 48 KB L1d and 2 MB L2 per core):

```
jamieharwood_w30_batch;241168;5.000009;1;algorithm=other,faithful=yes,bits=1
jamieharwood_w30_batch_par;948511;5.000026;4;algorithm=other,faithful=yes,bits=1
```
