# IBE-ET-FDA
Identity-based encryption with equality test supporting flexible designated authorization

## Required Libraries
1. GMP library
2. PBC library
3. OpenSSL


## Build the Project

Tested on Raspberry Pi 5 (Debian 13) and Ubuntu 24.04 LTS.

The library can be cloned and built with networking support as
```
git clone https://github.com/SeongbongChoi/IBE-ET-FDA.git
cd IBE-ET-FDA
mkdir build
cd build
cmake ..
make
```


## Running the Code
- `-p`: PBC pairing parameter file
- `-n`: the number of iteration
- `-m`: the number of tester, comma-separated for multiple values.
  IBE-ET-FDA verifies and benchmarks every value; LGZ22 uses the largest.
- `-s`: scheme (ibe-et-fda, lgz22, llh24, all)
  `ibe-et-fda` is the proposed scheme of the paper; `lgz22` and `llh24` are the compared schemes.

Example usage:
```
./bin/frontend -p params/e256.param -n 10 -m 1,5,10,50,100 -s ibe-et-fda
./bin/frontend -p params/e256.param -n 10 -m 5 -s lgz22
./bin/frontend -p params/e256.param -n 10 -s llh24
```
