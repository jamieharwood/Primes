# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-base-green)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-yes-green)
![Bit count](https://img.shields.io/badge/Bits-8-yellowgreen)

This is the parallel form of the faithful 8-bit Blood sieve from `solution_1`. Each worker runs independent sieve passes for 5 seconds, then the pass counts are summed. The reported thread count is `std.tasks.Tasks.width()`.

The sieve, validation, and tags otherwise match `solution_1`. See that README for Blood toolchain notes.

## Run instructions

```
blood test --release
blood build --opt 3 -o primeblood
./primeblood
```

Docker:

```
docker build -t primeblood-3 .
docker run --rm primeblood-3
```

## Output

Measured with `make DIRECTORY=PrimeBlood` on an Intel Xeon (4 cores), Docker:

```
jamieharwood_par;35715;5.00325;4;algorithm=base,faithful=yes,bits=8
```

Native Blood 0.0.30 build on the same machine:

```
jamieharwood_par;37998;5.000764;4;algorithm=base,faithful=yes,bits=8
```
