# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-base-green)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-no-green)
![Bit count](https://img.shields.io/badge/Bits-8-yellowgreen)

This is a faithful 8-bit odds-only base sieve. It keeps the `PrimeSieve` layout from `solution_1` and changes the next-factor search: `next_prime_slot` loads 32 flag bytes at a time with `std.simd.u8x32`, builds a bitmask of still-clear slots, and uses `trailing_zeros` to pick the next prime. Multiples are still written one byte at a time from `factor * factor`, stepping by `factor` in the odds-only array.

The sieve is recreated on every pass. Known prime counts from 10 through 1,000,000 are checked before timing.

On this machine a native build of the SIMD scan was a little slower than `solution_1`. The Docker run of the same sources was a little faster than `solution_1`. The marking loop still dominates, so the next-factor scan is not the main cost at sieve size 1,000,000.

## Run instructions

Blood 0.0.30, Clang 18+, and `lld` for thin LTO:

```
blood test --release
blood build --opt 3 --lto thin -o primeblood
./primeblood
```

Docker:

```
docker build -t primeblood-4 .
docker run --rm primeblood-4
```

## Output

Measured with `make DIRECTORY=PrimeBlood` on an Intel Xeon (4 cores), Docker:

```
jamieharwood_byte_simd;9465;5.00045;1;algorithm=base,faithful=yes,bits=8
```

Native Blood 0.0.30 build on the same machine:

```
jamieharwood_byte_simd;9201;5.000000;1;algorithm=base,faithful=yes,bits=8
```
