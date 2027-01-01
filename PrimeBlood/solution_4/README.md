# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-base-green)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-no-green)
![Parallelism](https://img.shields.io/badge/Parallel-yes-green)
![Bit count](https://img.shields.io/badge/Bits-1-green)

This is an optimised base sieve in Blood. It stores one bit per odd number in a `Vec<u8>` that is allocated at run time for every pass.

## How it works

The algorithm is the plain one: find the next factor in the sieve, clear all of its odd multiples from its square on, and repeat up to the square root. No prime is known in advance. A factor is finished before the next one is looked up, and every multiple is cleared by its own OR of one bit, `2 * factor` after the previous one.

What makes it fast is how the loops are written:

- **Factors up to 127** each have their own routine. The bit positions of a factor repeat after as many 64-bit words as the factor, so one turn of the loop marks 64 multiples in fixed words with fixed bits. The source marks them one by one. The factor is a constant in each routine, so the compiler can join marks that fall into the same word or vector. This is the idea of the Rust "extreme" solution by Michael Barber. The routines exist for every odd number from 3 to 127, prime or not. Which of them run is decided by the sieve at run time.
- **Larger factors** use eight streams. The bit positions of a factor repeat after eight multiples, so each stream always sets the same bit, which depends only on the factor modulo 16. Each of the eight residues has its own routine with constant bits.
- **No bounds checks in the hot loops, and no unsafe code.** Each stream gets its own slice, all of the same length, so that the loop condition is also the bounds check of every stream.

The program runs two orders, which differ only in the order in which the multiples of one factor are cleared:

- `jamieharwood_base` clears them in ascending order.
- `jamieharwood_base_turning` splits the sieve into blocks of 8 KB. Within a block it clears in ascending order. Every other factor takes the blocks from last to first. It therefore starts with the blocks that the factor before it left in the L1 cache, which the 62.5 KB sieve does not fit into. The same multiples are cleared, each factor still starts at its square as the lowest multiple, and each factor is still finished before the next is looked up. Clearing one factor in an order other than ascending is also what `mike-barber_bit-striped-blocks` in PrimeRust/solution_1 does.

The `_par` lines run independent sieves on every thread for 5 seconds and add up the passes.

## Run instructions

With Blood 0.0.30 and a C compiler:

```
blood test --release
blood build --opt 3 -o primeblood
./primeblood
```

Docker:

```
docker build -t primeblood-4 .
docker run --rm primeblood-4
```

The Docker image downloads the official Blood 0.0.30 release and checks its SHA-256, because Ubuntu has no Blood package.

## Output

Measured in Docker on a 4-core Intel Xeon (Emerald Rapids, AVX-512, 48 KB L1d and 2 MB L2 per core):

```
jamieharwood_base;43169;5.000080;1;algorithm=base,faithful=yes,bits=1
jamieharwood_base_turning;71602;5.000056;1;algorithm=base,faithful=yes,bits=1
jamieharwood_base_par;180337;5.000056;4;algorithm=base,faithful=yes,bits=1
jamieharwood_base_turning_par;292888;5.000091;4;algorithm=base,faithful=yes,bits=1
```
