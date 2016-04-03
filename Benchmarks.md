## New seed generation

### PCGRandom.new_seed
```bash
Benchmark of Random.new_seed vs PCGRandom.new_seed
==================================================

Benchmark created around: 2016-04-03 05:23:29 +0000

Running for: 100000 iterations

Rehearsal ------------------------------------------------------
Random.new_seed      0.060000   1.040000   1.100000 (  1.106629)
PCGRandom.new_seed   0.080000   1.020000   1.100000 (  1.089735)
--------------------------------------------- total: 2.200000sec

                         user     system      total        real
Random.new_seed      0.070000   1.040000   1.110000 (  1.119493)
PCGRandom.new_seed   0.080000   1.060000   1.140000 (  1.135289)
```

### PCGRandom.raw_seed(16)
```bash
Benchmark of Random.raw_seed(16) vs PCGRandom.raw_seed(16)
==================================================

Benchmark created around: 2016-04-03 05:23:54 +0000

Running for: 100000 iterations

Rehearsal ----------------------------------------------------------
Random.raw_seed(16)      0.080000   1.250000   1.330000 (  1.344069)
PCGRandom.raw_seed(16)   0.090000   1.120000   1.210000 (  1.205356)
------------------------------------------------- total: 2.540000sec

                             user     system      total        real
Random.raw_seed(16)      0.080000   1.260000   1.340000 (  1.356403)
PCGRandom.raw_seed(16)   0.100000   1.030000   1.130000 (  1.140350)
```

## New instance creation

### PCGRandom.new
```bash
Benchmark of Random.new vs PCGRandom.new
==================================================

Benchmark created around: 2016-04-03 05:24:11 +0000

Running for: 100000 iterations

Rehearsal -------------------------------------------------
Random.new      0.940000   1.360000   2.300000 (  2.301964)
PCGRandom.new   0.540000   1.160000   1.700000 (  1.707162)
---------------------------------------- total: 4.000000sec

                    user     system      total        real
Random.new      0.870000   1.080000   1.950000 (  1.940467)
PCGRandom.new   0.520000   0.980000   1.500000 (  1.500552)
```
### PCGRandom.new(Fixnum)
```bash
Benchmark of Random.new(Fixnum) vs PCGRandom.new(Fixnum)
==================================================

Benchmark created around: 2016-04-03 05:24:19 +0000

Running for: 100000 iterations

Rehearsal -------------------------------------------------
Random.new      0.280000   0.020000   0.300000 (  0.305467)
PCGRandom.new   0.190000   0.010000   0.200000 (  0.195063)
---------------------------------------- total: 0.500000sec

                    user     system      total        real
Random.new      0.250000   0.020000   0.270000 (  0.272107)
PCGRandom.new   0.190000   0.000000   0.190000 (  0.185617)
```
### PCGRandom.new(Bignum)
```bash
Benchmark of Random.new(Bignum) vs PCGRandom.new(Bignum)
==================================================

Benchmark created around: 2016-04-03 05:24:20 +0000

Running for: 100000 iterations

Rehearsal -------------------------------------------------
Random.new      0.710000   0.020000   0.730000 (  0.728120)
PCGRandom.new   0.290000   0.000000   0.290000 (  0.294843)
---------------------------------------- total: 1.020000sec

                    user     system      total        real
Random.new      0.740000   0.020000   0.760000 (  0.757198)
PCGRandom.new   0.280000   0.000000   0.280000 (  0.275489)
```

## Random output generation

### PCGRandom.bytes(512)
```bash
Benchmark of Random.bytes(512) vs PCGRandom.bytes(512)
==================================================

Benchmark created around: 2016-04-03 05:49:39 +0000

Running for: 100000 iterations

Rehearsal --------------------------------------------------------
Random.bytes(512)      0.130000   0.020000   0.150000 (  0.155791)
PCGRandom.bytes(512)   0.720000   0.000000   0.720000 (  0.716286)
----------------------------------------------- total: 0.870000sec

                           user     system      total        real
Random.bytes(512)      0.110000   0.010000   0.120000 (  0.119539)
PCGRandom.bytes(512)   0.720000   0.010000   0.730000 (  0.727703)
```

### PCGRandom#rand
```bash
Benchmark of Random#rand vs PCGRandom#rand
==================================================

Benchmark created around: 2016-04-03 05:44:24 +0000

Running for: 100000 iterations

Rehearsal --------------------------------------------------
Random#rand      0.010000   0.000000   0.010000 (  0.012286)
PCGRandom#rand   0.010000   0.000000   0.010000 (  0.010599)
----------------------------------------- total: 0.020000sec

                     user     system      total        real
Random#rand      0.010000   0.000000   0.010000 (  0.007442)
PCGRandom#rand   0.020000   0.000000   0.020000 (  0.009475)
```
### PCGRandom#rand(Fixnum)
```bash
Benchmark of Random#rand(Fixnum) vs PCGRandom#rand(Fixnum)
==================================================

Benchmark created around: 2016-04-03 05:44:24 +0000

Running for: 100000 iterations

Rehearsal ----------------------------------------------------------
Random#rand(Fixnum)      0.000000   0.000000   0.000000 (  0.009732)
PCGRandom#rand(Fixnum)   0.020000   0.000000   0.020000 (  0.010716)
------------------------------------------------- total: 0.020000sec

                             user     system      total        real
Random#rand(Fixnum)      0.010000   0.000000   0.010000 (  0.009434)
PCGRandom#rand(Fixnum)   0.010000   0.000000   0.010000 (  0.011090)
```
### PCGRandom#rand(Bignum)
```bash
Benchmark of Random#rand(Bignum) vs PCGRandom#rand(Bignum)
==================================================

Benchmark created around: 2016-04-03 05:44:24 +0000

Running for: 100000 iterations

Rehearsal ----------------------------------------------------------
Random#rand(Bignum)      0.030000   0.000000   0.030000 (  0.035028)
PCGRandom#rand(Bignum)   0.030000   0.000000   0.030000 (  0.029023)
------------------------------------------------- total: 0.060000sec

                             user     system      total        real
Random#rand(Bignum)      0.030000   0.000000   0.030000 (  0.033505)
PCGRandom#rand(Bignum)   0.030000   0.000000   0.030000 (  0.030436)
```
### PCGRandom#rand(Float)
```bash
Benchmark of Random#rand(Float) vs PCGRandom#rand(Float)
==================================================

Benchmark created around: 2016-04-03 05:44:24 +0000

Running for: 100000 iterations

Rehearsal ---------------------------------------------------------
Random#rand(Float)      0.010000   0.000000   0.010000 (  0.009500)
PCGRandom#rand(Float)   0.010000   0.000000   0.010000 (  0.012542)
------------------------------------------------ total: 0.020000sec

                            user     system      total        real
Random#rand(Float)      0.010000   0.000000   0.010000 (  0.009108)
PCGRandom#rand(Float)   0.010000   0.000000   0.010000 (  0.012377)
```
