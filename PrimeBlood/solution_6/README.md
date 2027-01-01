# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-base-green)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-yes-green)
![Bit count](https://img.shields.io/badge/Bits-1-green)

This is the parallel form of the faithful 1-bit extreme-hybrid sieve from `solution_5`. Each worker runs independent sieve passes for 5 seconds, then the pass counts are summed. The reported thread count is `std.tasks.Tasks.width()`.

The sieve, generated markers, validation, and tags otherwise match `solution_5`. See that README for the marking strategy and Blood toolchain notes.

## Run instructions

Blood 0.0.30, Clang 18+, and `lld`:

```
blood test --release
blood build --opt 3 --lto thin -o primeblood
./primeblood
```

Docker:

```
docker build -t primeblood-6 .
docker run --rm primeblood-6
```

## Output

Measured with `make DIRECTORY=PrimeBlood` on an Intel Xeon (4 cores, 1 thread per core), Docker:

```
jamieharwood_hybrid_par;132214;5.00126;4;algorithm=base,faithful=yes,bits=1
```

Native Blood 0.0.30 build on the same machine:

```
jamieharwood_hybrid_par;133706;5.000000;4;algorithm=base,faithful=yes,bits=1
```
