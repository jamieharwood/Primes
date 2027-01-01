# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-base-green)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-no-green)
![Bit count](https://img.shields.io/badge/Bits-1-green)

This is a faithful 1-bit odds-only base sieve. It ports the extreme-hybrid marking strategy from `PrimeRust/solution_1` (`unrolled_extreme.rs`) and the same idea used by the faster C#, Nim, and D entries.

- `PrimeSieve` owns a packed `Vec<u64>` of odd candidates and is recreated on every pass.
- The next factor is found with word-wise scans and `trailing_zeros`.
- For odd factors up to 129, `tools/gen_markers.py` emits one Blood function per factor. Each function walks aligned blocks of `factor` words and ORs every composite bit in that block, one bit at a time, reading and writing each touched word once.
- Larger factors use an eight-at-a-time sparse unroll with constant masks derived from the factor and the starting bit.
- Counting uses `std.simd.u64x8` popcounts. The sieve marking itself stays in ordinary Blood bit ORs.
- Known prime counts from 10 through 1,000,000 are checked before timing.

Blood 0.0.30 has no macros and no const generics, so the per-factor loops are generated ahead of time and committed as `markers.blood`. The generator only writes Blood source; the sieve, timing loop, and output formatting are Blood. Each generated store still clears composites individually, matching the base-algorithm rule.

`@inline(never)` on the dense functions was faster here than `@inline(always)`. Thin LTO with `lld` helped. `BLOOD_CPU=native` was slower on this Xeon, so the Docker build uses Blood's default `x86-64-v3` target.

A SIMD mask-OR marking path, in the style of the C# hybrid, passed the count tests and then ran at about 14,000 passes/5s, so it was dropped.

## Run instructions

Blood 0.0.30, Clang 18+, and `lld`:

```
python3 tools/gen_markers.py   # optional; markers.blood is already generated
blood test --release
blood build --opt 3 --lto thin -o primeblood
./primeblood
```

Docker:

```
docker build -t primeblood-5 .
docker run --rm primeblood-5
```

## Output

Measured with `make DIRECTORY=PrimeBlood` on an Intel Xeon (4 cores), Docker:

```
jamieharwood_hybrid;32819;5.00013;1;algorithm=base,faithful=yes,bits=1
```

Native Blood 0.0.30 build with thin LTO on the same machine, after a cooldown:

```
jamieharwood_hybrid;34242;5.000000;1;algorithm=base,faithful=yes,bits=1
```
