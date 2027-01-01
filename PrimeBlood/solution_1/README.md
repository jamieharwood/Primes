# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-base-green)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-no-green)
![Bit count](https://img.shields.io/badge/Bits-8-yellowgreen)

This is the first Blood entry in the drag race. Blood is a statically typed, compile-to-native language with compile-time ownership checking and no garbage collector.

The implementation is a faithful base sieve of Eratosthenes up to 1,000,000:

- `PrimeSieve` holds the full sieve state and is recreated on every pass.
- Only odd candidates are stored, one byte per flag (`bits=8`).
- The outer loop walks odd factors from 3 through `sqrt(limit)`.
- Multiples are cleared individually, starting at `factor * factor` and stepping by `2 * factor`.
- Prime counts are validated against the historical results for 10 through 1,000,000 before the timed loop.
- Counting uses Blood's `std.simd` byte compares; the sieve itself stays in ordinary Blood.

On this machine the 8-bit odds-only layout was faster than a packed 1-bit version, so it is `solution_1`. The 1-bit and parallel variants are `solution_2` and `solution_3`.

## Blood notes

Blood 0.0.30 is early pre-alpha. The Dockerfile pins that release, downloads the official GitHub tarball, and checks the published SHA-256. There is no official Blood Docker image, and the compiler is self-hosting, so a source build would still need a previous Blood binary. `CONTRIBUTING.md` prefers building non-distro toolchains from source; this entry uses the pinned official archive instead.

Rough edges hit while writing this:

- Tests cannot declare `needs`; services are supplied with `provide`.
- `main` cannot list `std.tasks.Tasks` in `needs`; `std.tasks.PoolTasks` has to be provided at `main`.
- `u64` has `trailing_zeros` and no `trailing_ones`.
- `BLOOD_CPU=native` printed unrecognized AVX-512 feature warnings on this Xeon, so the Docker build uses Blood's default `x86-64-v3` target.

## Run instructions

Blood 0.0.30 and Clang 18+:

```
blood test --release
blood build --opt 3 -o primeblood
./primeblood
```

Docker:

```
docker build -t primeblood-1 .
docker run --rm primeblood-1
```

## Output

Measured with `make DIRECTORY=PrimeBlood` on an Intel Xeon (4 cores), Docker:

```
jamieharwood;9500;5.00044;1;algorithm=base,faithful=yes,bits=8
```

Native Blood 0.0.30 build on the same machine:

```
jamieharwood;9550;5.000511;1;algorithm=base,faithful=yes,bits=8
```
