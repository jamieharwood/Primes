# Blood solution by jamieharwood

![Algorithm](https://img.shields.io/badge/Algorithm-wheel-yellowgreen)
![Faithfulness](https://img.shields.io/badge/Faithful-yes-green)
![Parallelism](https://img.shields.io/badge/Parallel-no-green)
![Bit count](https://img.shields.io/badge/Bits-1-green)

This is a faithful 1-bit wheel sieve. Factors are sought on the 8-of-30 wheel (residues coprime to 2, 3 and 5). Odd multiples of 3 and 5 are marked first so later searches skip them. Remaining factors still clear multiples one bit at a time from `factor * factor`, stepping by `2 * factor` on the number line.

`PrimeSieve` owns the packed buffer and is recreated on every pass. The residue and step tables describe the wheel itself; they are not a list of primes found in the sieve. Known prime counts from 10 through 1,000,000 are checked before timing.

On this machine the wheel search without hybrid marking was slower than both the 1-bit `solution_2` and the extreme-hybrid `solution_5`. It is included so the wheel experiment is measured rather than assumed.

## Run instructions

Blood 0.0.30, Clang 18+, and `lld`:

```
blood test --release
blood build --opt 3 --lto thin -o primeblood
./primeblood
```

Docker:

```
docker build -t primeblood-7 .
docker run --rm primeblood-7
```

## Output

Measured with `make DIRECTORY=PrimeBlood` on an Intel Xeon (4 cores), Docker:

```
jamieharwood_wheel;6781;5.00071;1;algorithm=wheel,faithful=yes,bits=1
```

Native Blood 0.0.30 build on the same machine:

```
jamieharwood_wheel;6940;5.000052;1;algorithm=wheel,faithful=yes,bits=1
```
