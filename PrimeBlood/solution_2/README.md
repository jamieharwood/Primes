# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-base-green)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-no-green)
![Bit count](https://img.shields.io/badge/Bits-1-green)

This is a faithful 1-bit base sieve in Blood. It is a separate solution from `solution_1` because the flag storage is 1 bit rather than 8 bits.

- `PrimeSieve` owns a packed `Vec<u64>` of odd candidates and is recreated on every pass.
- The next factor is found with word-wise scans and `trailing_zeros`.
- Multiples are cleared one bit at a time from `factor * factor`, stepping by `2 * factor`.
- Known prime counts from 10 through 1,000,000 are checked before timing.

On this machine the 8-bit `solution_1` was faster, which matches the usual result at sieve size 1,000,000 when the byte array still fits in cache. The 1-bit version is included because it is the denser faithful layout used by many other languages.

See `solution_1` for Blood toolchain notes. The Dockerfile pins Blood 0.0.30 and verifies the official tarball SHA-256.

## Run instructions

```
blood test --release
blood build --opt 3 -o primeblood
./primeblood
```

Docker:

```
docker build -t primeblood-2 .
docker run --rm primeblood-2
```

## Output

Measured with `make DIRECTORY=PrimeBlood` on an Intel Xeon (4 cores), Docker:

```
jamieharwood_1bit;8227;5.00041;1;algorithm=base,faithful=yes,bits=1
```

Native Blood 0.0.30 build on the same machine:

```
jamieharwood_1bit;8226;5.000572;1;algorithm=base,faithful=yes,bits=1
```
