# Performance: Cista++ master vs Wirebuf main

Run time, instruction counts and compile time of Cista++ and of Wirebuf, its fork with
C++26 reflection. Measured on 2027-01-02.

**"Wirebuf main" means the code of commit `c799344`.** It includes everything
that sections 10.4 and 10.5 of the [implementation document](cpp26-implementation.md)
describe.

**It is compared with** two versions of the `master` branch of
[Cista++](https://github.com/felixguendling/cista):

| | Original Cista++ master | Improved Cista++ master |
|---|---|---|
| What it is | the last version before this work | has adopted several optimizations of this work (PR #297) |
| Commit | [`4d944895df53532dda89415d2ffbf3880001dad9`](https://github.com/felixguendling/cista/commit/4d944895df53532dda89415d2ffbf3880001dad9) | [`b42da7b39f1a1afdaf2beb584691ec2d4a45b951`](https://github.com/felixguendling/cista/commit/b42da7b39f1a1afdaf2beb584691ec2d4a45b951) |
| Commit time | 2026-12-23 19:54:29 UTC | 2026-12-30 20:52:22 UTC |
| Used in | section 5 | all other sections |

**"Cista++ master" without an addition means the improved one.** So the gains in the other
sections are only what Wirebuf adds to a version that is already faster than the original
one. Section 5 shows the gains over the original Cista++ master.

**One set of measurements.** The speedups in the [README](../README.md) and in
[section 11 of the implementation document](cpp26-implementation.md#11-performance) are
from the same run as the ones below. Earlier versions of this report measured the older
commits `3a09dab`, `b8bcb1e` and `4070bc2`. Do not compare their numbers with these: some
workloads are new or measured in another way, and the time of a few depends on the
benchmark program itself (section 2). Section 7 compares this version with `4070bc2`,
measured in the same run.

| Build | Source | Compiler flags |
|---|---|---|
| original Cista++ master C++17 | `master` of Cista++ (`4d94489`) | `-std=c++17` |
| Cista++ master C++17 | improved `master` of Cista++ (`b42da7b`) | `-std=c++17` |
| Wirebuf main C++17 | Wirebuf (`c799344`), with `b42da7b` merged | `-std=c++17` |
| Wirebuf main C++26 | the same | `-std=c++26 -freflection` |
| Wirebuf before | `4070bc2`, only in sections 6 to 8 | both |

The compiler is GCC 16, except where a build is marked "Clang". All builds use
their default hash function: FNV1A in the original Cista++ master, WYHASH in the others.

## 1. Summary

- **Over the original Cista++ master, at `-O2`:** saving is 7.2× and loading 21× as
  fast with reflection, and 4.0× and 12× in C++17. The improved Cista++ master
  reaches 2.1× and 7.8× (section 5). All other numbers in this summary compare with
  the improved Cista++ master.
- **C++26 with reflection:** at `-O2`, saving is 3.5× and loading 2.64× as fast as
  on Cista++ `master` (geometric means). Without the messages with a type hash it is
  2.70× and 2.07×.
- **C++17:** 1.92× and 1.58×. Without the messages with a type hash it is 1.51×
  and 1.16×.
- **New since `4070bc2`,** the version that the report measured before: loading with
  reflection is faster for data with many pointers. `deep-nesting`, `raw-pointers` and
  `strings` take 11% to 16% less time at `-O2`, and 11% to 30% less at `-O3`
  (section 7). C++17 and saving have not changed.
- **Large gains that the averages do not contain** (sections 2 and 6), in C++17:
  - loading a graph with `DEEP_CHECK` (12.8×), a vector of bools (48×)
  - saving pointers into indexed vectors (4.0×)
  - copying a hash map (60×), searching an `rtree` (3.2×), comparing short strings (6.7×)
- **Messages with `WITH_VERSION` are 15× to 29× as fast** in C++17, and 15× to 78× with
  reflection: the type hash is a constant and no longer computed for each message.
- **Where reflection helps most**, compared with Wirebuf in C++17: loading `forest` with
  `DEEP_CHECK` (5.8×), saving `recs` to a new buffer (4.4×), saving `nested-strings`
  (4.3×), loading `wide-strings` (3.4×) and `strings` (3.1×), saving big-endian data
  (3.0×), and loading `forest` (2.8×).
- **Saving many small objects to a file** (`recs-file`) takes 1.5 ms instead of 493 ms.
- **Some results are more than 5% slower than on Cista++ `master`** (without `rtree-file`
  and `bools save`, whose times vary too much, see section 2):
  - Loading `recs` takes 7% longer in C++17 at `-O2`, with fewer instructions. At `-O3`
    it is not slower.
  - Loading `raw-pointers` takes 9% longer in C++17 at `-O3`. At `-O2` it is faster.
  - Loading `one-pointer-deep-check` takes 34 to 35 instead of 31 ns at `-O2`.
  - In C++17, the best times of `nested-strings save` (`-O2`) and `strings-shuffled save`
    (`-O3`) are 5% and 6% higher, but the medians are not.
- **The output did not change:** the improved Cista++ `master` and every build of Wirebuf
  write byte-identical buffers for all 33 workloads.
- **Compiling wide structs** is 2.6× as fast with reflection and 2.8× as fast in
  C++17 (`-O2`).
- **A file that uses type hashes** compiles 2.1× as fast in C++17 and 1.2× as
  fast with reflection.

Two costs remain. Including the header takes about twice as long in C++26 as in C++17. It
does on Cista++ `master`, too. And it takes longer than on Cista++ `master`: 0.80 instead
of 0.66 s in C++17, and 1.70 instead of 1.25 s in C++26 with reflection (section 8).

Geometric mean of the speedup in wall time over the improved Cista++ `master` in C++17:

| Build | Save, `-O2` | Load, `-O2` | Save, `-O3` | Load, `-O3` |
|---|---:|---:|---:|---:|
| Cista++ master C++26 | 1.01× | 1.02× | 1.08× | 1.04× |
| Wirebuf main C++17 | 1.92× | 1.58× | 1.99× | 1.69× |
| Wirebuf main C++26, packs | 1.97× | 1.58× | 2.00× | 1.70× |
| Wirebuf main C++26, engine | 3.5× | 2.64× | 3.6× | 2.84× |
| Wirebuf main C++17, Clang | 1.89× | 1.79× | 1.87× | 1.79× |

The same without `msg-version` and `msg-version-integrity`:

| Build | Save, `-O2` | Load, `-O2` | Save, `-O3` | Load, `-O3` |
|---|---:|---:|---:|---:|
| Cista++ master C++26 | 0.98× | 0.99× | 1.03× | 1.00× |
| Wirebuf main C++17 | 1.51× | 1.16× | 1.56× | 1.25× |
| Wirebuf main C++26, packs | 1.54× | 1.17× | 1.56× | 1.26× |
| Wirebuf main C++26, engine | 2.70× | 2.07× | 2.79× | 2.25× |
| Wirebuf main C++17, Clang | 1.48× | 1.36× | 1.46× | 1.37× |

"Packs" is the C++26 build without `-freflection`. The Clang row compares with
Cista++ `master` C++17 compiled by Clang. The load columns leave out `pods` and
`indexed-pods`, which every build loads in constant time. The save columns leave
out `recs-file` and `rtree-file`, the workloads that save to a file.

**The averages contain the same 24 workloads as in earlier versions of this report.** The
nine newer ones were added for cases that no benchmark covered, and most of them were
slow. So they would make the averages look better: with them, loading is 1.81× instead of
1.58× as fast in C++17 at `-O2`. They have tables of their own.

## 2. Wall time at `-O2`

Time for one operation on the whole data set; "gain" is Cista++ `master` C++17 divided
by the build. Section 9 describes the workloads.

### Save

| Workload | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++26 gain |
|---|---:|---:|---:|---:|---:|
| pods | 15.0 ms | 4.45 ms | 4.47 ms | 3.4× | 3.4× |
| pods-big-endian | 23.5 ms | 12.9 ms | 4.35 ms | 1.82× | 5.4× |
| recs | 10.2 ms | 5.70 ms | 3.59 ms | 1.78× | 2.83× |
| recs-new-buffer | 31.7 ms | 28.5 ms | 6.41 ms | 1.11× | 4.9× |
| recs-file | 493 ms | 1.51 ms | 1.50 ms | 326× | 330× |
| recs-raw | 10.1 ms | 5.75 ms | 3.55 ms | 1.76× | 2.85× |
| forest | 4.03 ms | 3.38 ms | 1.48 ms | 1.19× | 2.72× |
| forest-deep-check | 4.04 ms | 3.52 ms | 1.53 ms | 1.15× | 2.63× |
| msg | 12 ns | 11 ns | 4 ns | 1.03× | 2.65× |
| msg-new-buffer | 31 ns | 30 ns | 15 ns | 1.03× | 2.06× |
| msg-version | 445 ns | 15 ns | 6 ns | 29.3× | 78.4× |
| msg-version-integrity | 416 ns | 25 ns | 16 ns | 16.7× | 25.9× |
| msg-static-version | 15 ns | 13 ns | 5 ns | 1.18× | 2.83× |
| strings | 1.51 ms | 1.20 ms | 0.92 ms | 1.26× | 1.65× |
| strings-shuffled | 5.20 ms | 5.33 ms | 2.75 ms | 0.98× | 1.89× |
| deep-nesting | 1.02 ms | 0.92 ms | 0.58 ms | 1.11× | 1.77× |
| raw-pointers | 4.95 ms | 2.31 ms | 1.50 ms | 2.15× | 3.3× |
| hash-map | 0.26 ms | 0.14 ms | 0.16 ms | 1.94× | 1.65× |
| hash-map-strings | 1.08 ms | 0.81 ms | 0.54 ms | 1.33× | 1.99× |
| indexed-pods | 4.44 ms | 1.36 ms | 0.93 ms | 3.3× | 4.7× |
| ints-big-endian | 6.43 ms | 2.90 ms | 0.98 ms | 2.22× | 6.5× |
| wide-strings | 0.93 ms | 0.92 ms | 0.62 ms | 1.01× | 1.49× |
| rtree | 3.39 ms | 1.86 ms | 1.72 ms | 1.82× | 1.97× |
| rtree-file | 0.44 ms | 0.48 ms | 0.53 ms | 0.91× | 0.82× |

### Load

| Workload | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++26 gain |
|---|---:|---:|---:|---:|---:|
| pods | 4.1 ns | 2.5 ns | 1.03 ns | 1.67× | 4.0× |
| pods-big-endian | 3.08 ms | 3.05 ms | 2.70 ms | 1.01× | 1.14× |
| recs | 0.94 ms | 1.01 ms | 0.82 ms | 0.93× | 1.15× |
| recs-raw | 2.18 ms | 2.24 ms | 1.08 ms | 0.97× | 2.01× |
| forest | 0.86 ms | 0.79 ms | 0.28 ms | 1.09× | 3.1× |
| forest-deep-check | 1.79 ms | 1.61 ms | 0.28 ms | 1.11× | 6.4× |
| msg | 22 ns | 21 ns | 20 ns | 1.04× | 1.06× |
| msg-version | 452 ns | 21 ns | 20 ns | 21.6× | 22.1× |
| msg-version-integrity | 464 ns | 31 ns | 31 ns | 14.8× | 15.1× |
| msg-static-version | 22 ns | 21 ns | 20 ns | 1.06× | 1.08× |
| strings | 0.48 ms | 0.45 ms | 0.15 ms | 1.07× | 3.3× |
| strings-shuffled | 0.94 ms | 0.93 ms | 0.64 ms | 1.01× | 1.47× |
| deep-nesting | 0.24 ms | 0.22 ms | 0.10 ms | 1.12× | 2.45× |
| raw-pointers | 0.70 ms | 0.61 ms | 0.28 ms | 1.16× | 2.48× |
| hash-map | 0.15 ms | 0.03 ms | 0.03 ms | 5.1× | 4.6× |
| hash-map-strings | 0.45 ms | 0.41 ms | 0.22 ms | 1.11× | 2.01× |
| indexed-pods | 4.1 ns | 2.5 ns | 1.04 ns | 1.65× | 4.0× |
| ints-big-endian | 1.37 ms | 1.37 ms | 0.68 ms | 1.00× | 2.02× |
| wide-strings | 0.23 ms | 0.21 ms | 0.06 ms | 1.09× | 3.7× |
| rtree | 0.13 ms | 0.12 ms | 0.13 ms | 1.07× | 0.98× |

- The `msg` rows measure one small message. Each load is timed on its own, so
  about 20 ns of the time is the clock, and the real gain is larger than shown.
- `pods` and `indexed-pods` load in constant time. Each time is the average of at least
  1,024 loads. Earlier versions of this report timed single loads, which took 130 to
  290 ns and varied by more than a factor of 2.
- Saving goes to a buffer that is used again, except in the workloads whose names end in
  `-new-buffer` and `-file`. The time does not include a copy of the output.
- `rtree` nodes are saved in blocks of 1 MiB, from copies in which deleted
  entries are cleared.
- Saving `rtree-file` with Cista++ `master` took 0.4 to 0.6 ms in 6 of 23 rounds, and
  2.3 ms or more in the others. With Wirebuf, the medians are 0.5 to 0.6 ms.

### Newer workloads

They are not part of the averages in section 1.

| Operation | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++26 gain |
|---|---:|---:|---:|---:|---:|
| recs-mmap save | 12.9 ms | 4.50 ms | 1.51 ms | 2.85× | 8.5× |
| nested-strings save | 7.12 ms | 7.49 ms | 1.76 ms | 0.95× | 4.1× |
| nested-strings load | 0.66 ms | 0.62 ms | 0.36 ms | 1.06× | 1.84× |
| nested-strings-shuffled save | 9.50 ms | 9.02 ms | 3.99 ms | 1.05× | 2.38× |
| nested-strings-shuffled load | 0.66 ms | 0.62 ms | 0.36 ms | 1.06× | 1.83× |
| raw-pointers-deep-check save | 4.03 ms | 2.23 ms | 1.48 ms | 1.81× | 2.72× |
| raw-pointers-deep-check load | 42.4 ms | 3.30 ms | 3.07 ms | 12.8× | 13.8× |
| one-pointer-deep-check save | 5.94 ms | 1.69 ms | 1.69 ms | 3.5× | 3.5× |
| one-pointer-deep-check load | 31 ns | 35 ns | 34 ns | 0.88× | 0.90× |
| indexed-vectors save | 32.2 ms | 8.13 ms | 8.55 ms | 4.0× | 3.8× |
| indexed-vectors load | 0.34 ms | 0.34 ms | 0.15 ms | 1.01× | 2.29× |
| indexed-vectors-in-turns save | 14.2 ms | 6.66 ms | 5.70 ms | 2.14× | 2.50× |
| indexed-vectors-in-turns load | 0.44 ms | 0.43 ms | 0.22 ms | 1.02× | 2.02× |
| bools save | 0.13 ms | 0.14 ms | 0.14 ms | 0.93× | 0.95× |
| bools load | 2.48 ms | 0.05 ms | 0.05 ms | 47.6× | 47.6× |
| padded-zero-padding save | 7.32 ms | 3.06 ms | 1.23 ms | 2.39× | 5.9× |
| padded-zero-padding load | 4.2 ns | 1.97 ns | 1.00 ns | 2.11× | 4.2× |

- Most of the gain with `DEEP_CHECK` comes from how the loader remembers what it has checked:
  one bit for each place where an object can be, instead of an entry in a tree.
- `one-pointer-deep-check` and `padded-zero-padding` load in constant time, whatever the
  size. Their times are averages of at least 1,024 loads, too.
- Saving `bools` is one copy of 4 MB, and its time varies, mostly between 0.11 and 0.20 ms
  in every build. So the differences in this row mean nothing.
- **The time of `recs-mmap` in C++17 depends on the benchmark program.** The last version of
  this report had 1.81 ms. The code of `4070bc2` that it measured takes 4.48 ms in this
  run, and the benchmark program of that report still takes 1.83 ms, with the same number
  of instructions. Without the other workloads, both programs take 5 to 8 ms.
- **Some smaller differences from the last report have the same reason.** With reflection,
  `ints-big-endian load` took 0.57 ms there, and takes 0.68 ms here with both versions.

### Big-endian numbers in detail

The compiler flags matter for big-endian numbers. A separate program saves a vector of
5,000,000 integers into a new buffer with reserved memory:

| Compiler flags | Build | Instructions per integer | Time | Gain |
|---|---|---:|---:|---:|
| `-O2` | Cista++ master C++17 | 14.4 | 4.15 ms |  |
|  | Wirebuf main C++17 | 8.9 | 2.39 ms | 1.74× |
|  | Wirebuf main C++26 | 0.8 | 0.87 ms | 4.8× |
| `-O2 -mssse3` | Cista++ master C++17 | 14.4 | 4.10 ms |  |
|  | Wirebuf main C++17 | 3.0 | 1.86 ms | 2.20× |
|  | Wirebuf main C++26 | 0.8 | 0.87 ms | 4.7× |
| `-O3 -march=native` | Cista++ master C++17 | 15.4 | 4.35 ms |  |
|  | Wirebuf main C++17 | 0.7 | 1.80 ms | 2.42× |
|  | Wirebuf main C++26 | 0.8 | 0.88 ms | 4.9× |

- Cista++ `master` writes each converted number on its own, and checks the bounds of the
  buffer every time. The flags do not help it.
- Wirebuf `main` in C++17 converts 64 numbers in a local array and writes them with one
  check. The loop over these 64 numbers has no other exit, so the compiler can convert
  several numbers at once if SSSE3 or newer is allowed.
- With reflection, one instruction converts 32 bytes, and the result goes directly to the
  buffer. The program checks at run time if the processor has AVX2, so this needs no
  flags. It works for structs of numbers, too: see `pods-big-endian`.

Best of 8 rounds of 20 saves each, in random order. The slowest round was at most
7% above the best. Section 10 has the program.

## 3. Instructions at `-O2`

Instructions executed in user space. They hardly vary between runs, so they
show small differences better than wall time does.

### Save

| Workload | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++26 gain |
|---|---:|---:|---:|---:|---:|
| pods | 5.7 M | 3.7 M | 3.7 M | 1.51× | 1.51× |
| pods-big-endian | 171.7 M | 171.7 M | 9.5 M | 1.00× | 18.1× |
| recs | 61.9 M | 57.5 M | 38.1 M | 1.08× | 1.62× |
| recs-new-buffer | 65.6 M | 61.2 M | 46.2 M | 1.07× | 1.42× |
| recs-file | 119.1 M | 6.9 M | 7.2 M | 17.3× | 16.6× |
| recs-raw | 58.8 M | 56.0 M | 37.4 M | 1.05× | 1.57× |
| forest | 71.7 M | 69.4 M | 26.7 M | 1.03× | 2.69× |
| forest-deep-check | 71.7 M | 69.4 M | 26.7 M | 1.03× | 2.69× |
| msg | 237 | 240 | 111 | 0.99× | 2.14× |
| msg-new-buffer | 691 | 694 | 312 | 1.00× | 2.21× |
| msg-version | 7,337 | 299 | 126 | 24.5× | 58.2× |
| msg-version-integrity | 7,593 | 552 | 325 | 13.8× | 23.4× |
| msg-static-version | 292 | 299 | 126 | 0.98× | 2.32× |
| strings | 22.2 M | 22.4 M | 18.4 M | 0.99× | 1.21× |
| strings-shuffled | 22.2 M | 22.4 M | 20.4 M | 0.99× | 1.09× |
| deep-nesting | 18.4 M | 17.0 M | 12.4 M | 1.08× | 1.48× |
| raw-pointers | 67.5 M | 46.5 M | 30.1 M | 1.45× | 2.24× |
| hash-map | 307,738 | 296,059 | 295,557 | 1.04× | 1.04× |
| hash-map-strings | 13.2 M | 12.9 M | 7.3 M | 1.03× | 1.82× |
| indexed-pods | 8.3 M | 7.9 M | 934,952 | 1.04× | 8.8× |
| ints-big-endian | 71.4 M | 44.6 M | 3.8 M | 1.60× | 19.0× |
| wide-strings | 11.9 M | 12.4 M | 8.6 M | 0.95× | 1.38× |
| rtree | 1.3 M | 2.2 M | 2.2 M | 0.59× | 0.59× |
| rtree-file | 6,732 | 219,032 | 218,920 | 0.03× | 0.03× |

### Load

| Workload | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++26 gain |
|---|---:|---:|---:|---:|---:|
| pods | 116 | 72 | 29 | 1.61× | 4.0× |
| pods-big-endian | 54.0 M | 54.0 M | 9.5 M | 1.00× | 5.7× |
| recs | 25.2 M | 24.5 M | 8.9 M | 1.03× | 2.85× |
| recs-raw | 52.1 M | 50.1 M | 24.8 M | 1.04× | 2.10× |
| forest | 20.5 M | 19.5 M | 7.5 M | 1.05× | 2.73× |
| forest-deep-check | 42.0 M | 40.0 M | 7.5 M | 1.05× | 5.6× |
| msg | 351 | 322 | 275 | 1.09× | 1.28× |
| msg-version | 7,404 | 313 | 280 | 23.7× | 26.4× |
| msg-version-integrity | 7,595 | 516 | 480 | 14.7× | 15.8× |
| msg-static-version | 361 | 313 | 280 | 1.15× | 1.29× |
| strings | 12.8 M | 12.4 M | 4.6 M | 1.03× | 2.78× |
| strings-shuffled | 12.8 M | 12.4 M | 4.6 M | 1.03× | 2.78× |
| deep-nesting | 7.1 M | 6.4 M | 2.7 M | 1.10× | 2.67× |
| raw-pointers | 19.0 M | 17.1 M | 8.0 M | 1.11× | 2.37× |
| hash-map | 3.8 M | 792,857 | 792,830 | 4.8× | 4.8× |
| hash-map-strings | 7.5 M | 7.8 M | 3.0 M | 0.95× | 2.46× |
| indexed-pods | 116 | 72 | 29 | 1.61× | 4.0× |
| ints-big-endian | 30.0 M | 30.0 M | 3.8 M | 1.00× | 8.0× |
| wide-strings | 5.9 M | 5.5 M | 1.9 M | 1.07× | 3.1× |
| rtree | 320,259 | 618,712 | 618,697 | 0.52× | 0.52× |

### Newer workloads

| Operation | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++26 gain |
|---|---:|---:|---:|---:|---:|
| recs-mmap save | 4.4 M | 3.6 M | 7.2 M | 1.22× | 0.61× |
| nested-strings save | 35.2 M | 35.8 M | 30.2 M | 0.98× | 1.16× |
| nested-strings load | 17.6 M | 17.0 M | 6.1 M | 1.04× | 2.88× |
| nested-strings-shuffled save | 35.2 M | 35.8 M | 30.8 M | 0.98× | 1.14× |
| nested-strings-shuffled load | 17.6 M | 17.0 M | 6.1 M | 1.04× | 2.88× |
| raw-pointers-deep-check save | 60.8 M | 46.5 M | 30.1 M | 1.31× | 2.02× |
| raw-pointers-deep-check load | 324.4 M | 85.4 M | 77.9 M | 3.8× | 4.2× |
| one-pointer-deep-check save | 2.3 M | 1.5 M | 1.5 M | 1.53× | 1.53× |
| one-pointer-deep-check load | 826 | 848 | 838 | 0.97× | 0.99× |
| indexed-vectors save | 89.0 M | 89.2 M | 89.5 M | 1.00× | 1.00× |
| indexed-vectors load | 9.2 M | 9.1 M | 4.8 M | 1.01× | 1.91× |
| indexed-vectors-in-turns save | 98.0 M | 111.1 M | 85.9 M | 0.88× | 1.14× |
| indexed-vectors-in-turns load | 11.7 M | 11.1 M | 6.2 M | 1.05× | 1.89× |
| bools save | 187,988 | 148,280 | 147,954 | 1.27× | 1.27× |
| bools load | 56.0 M | 1.1 M | 1.1 M | 49.8× | 49.8× |
| padded-zero-padding save | 50.7 M | 37.1 M | 3.3 M | 1.37× | 15.6× |
| padded-zero-padding load | 115 | 58 | 29 | 1.98× | 4.0× |

- Loading an `rtree` executes more instructions, because Wirebuf `main` also
  checks that the tree is consistent. The time is about the same.
- Saving an `rtree` does, too, because deleted entries are cleared. It takes less time.
- Loading `hash-map-strings` executes 5% more instructions without reflection, but
  takes less time.
- In `rtree-file`, Cista++ `master` writes all nodes with one call, so the program itself
  has next to nothing to do.

## 4. Wall time at `-O3`

### Save

| Workload | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++26 gain |
|---|---:|---:|---:|---:|---:|
| pods | 15.2 ms | 4.54 ms | 4.50 ms | 3.3× | 3.4× |
| pods-big-endian | 23.5 ms | 13.0 ms | 4.42 ms | 1.80× | 5.3× |
| recs | 10.1 ms | 5.60 ms | 3.62 ms | 1.80× | 2.79× |
| recs-new-buffer | 31.7 ms | 29.0 ms | 6.50 ms | 1.10× | 4.9× |
| recs-file | 497 ms | 1.49 ms | 1.45 ms | 333× | 342× |
| recs-raw | 10.1 ms | 5.58 ms | 3.64 ms | 1.81× | 2.78× |
| forest | 4.81 ms | 3.15 ms | 1.46 ms | 1.53× | 3.3× |
| forest-deep-check | 4.80 ms | 3.17 ms | 1.55 ms | 1.51× | 3.1× |
| msg | 12 ns | 10 ns | 4 ns | 1.20× | 3.1× |
| msg-new-buffer | 33 ns | 30 ns | 15 ns | 1.10× | 2.14× |
| msg-version | 414 ns | 15 ns | 6 ns | 28.0× | 66.0× |
| msg-version-integrity | 426 ns | 23 ns | 13 ns | 18.3× | 33.2× |
| msg-static-version | 15 ns | 14 ns | 5 ns | 1.09× | 2.92× |
| strings | 1.52 ms | 1.18 ms | 0.88 ms | 1.29× | 1.73× |
| strings-shuffled | 4.75 ms | 5.04 ms | 2.76 ms | 0.94× | 1.72× |
| deep-nesting | 0.92 ms | 0.89 ms | 0.54 ms | 1.03× | 1.71× |
| raw-pointers | 5.16 ms | 2.28 ms | 1.52 ms | 2.26× | 3.4× |
| hash-map | 0.27 ms | 0.14 ms | 0.15 ms | 1.94× | 1.78× |
| hash-map-strings | 1.07 ms | 0.76 ms | 0.53 ms | 1.41× | 2.03× |
| indexed-pods | 4.51 ms | 1.37 ms | 0.94 ms | 3.3× | 4.8× |
| ints-big-endian | 6.47 ms | 2.88 ms | 0.97 ms | 2.25× | 6.6× |
| wide-strings | 0.92 ms | 0.92 ms | 0.61 ms | 1.00× | 1.49× |
| rtree | 3.39 ms | 1.84 ms | 1.67 ms | 1.84× | 2.02× |
| rtree-file | 0.53 ms | 0.56 ms | 0.56 ms | 0.95× | 0.95× |

### Load

| Workload | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++26 gain |
|---|---:|---:|---:|---:|---:|
| pods | 3.3 ns | 1.72 ns | 1.03 ns | 1.94× | 3.2× |
| pods-big-endian | 3.12 ms | 3.13 ms | 2.73 ms | 1.00× | 1.15× |
| recs | 0.86 ms | 0.83 ms | 0.83 ms | 1.04× | 1.04× |
| recs-raw | 2.15 ms | 1.96 ms | 1.05 ms | 1.09× | 2.05× |
| forest | 0.86 ms | 0.78 ms | 0.26 ms | 1.09× | 3.4× |
| forest-deep-check | 1.80 ms | 1.63 ms | 0.26 ms | 1.10× | 6.9× |
| msg | 22 ns | 21 ns | 20 ns | 1.05× | 1.08× |
| msg-version | 445 ns | 21 ns | 21 ns | 21.0× | 21.5× |
| msg-version-integrity | 452 ns | 29 ns | 28 ns | 15.5× | 15.9× |
| msg-static-version | 22 ns | 21 ns | 21 ns | 1.04× | 1.07× |
| strings | 0.51 ms | 0.43 ms | 0.15 ms | 1.18× | 3.4× |
| strings-shuffled | 0.97 ms | 0.88 ms | 0.63 ms | 1.10× | 1.53× |
| deep-nesting | 0.23 ms | 0.20 ms | 0.08 ms | 1.15× | 2.77× |
| raw-pointers | 0.55 ms | 0.60 ms | 0.26 ms | 0.92× | 2.14× |
| hash-map | 0.15 ms | 0.01 ms | 0.01 ms | 10.4× | 10.8× |
| hash-map-strings | 0.47 ms | 0.35 ms | 0.21 ms | 1.33× | 2.23× |
| indexed-pods | 3.5 ns | 1.73 ns | 0.99 ns | 2.04× | 3.6× |
| ints-big-endian | 1.37 ms | 1.36 ms | 0.68 ms | 1.01× | 2.00× |
| wide-strings | 0.23 ms | 0.18 ms | 0.06 ms | 1.23× | 3.6× |
| rtree | 0.15 ms | 0.14 ms | 0.12 ms | 1.05× | 1.22× |

### Newer workloads

| Operation | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++26 gain |
|---|---:|---:|---:|---:|---:|
| recs-mmap save | 12.9 ms | 4.40 ms | 1.47 ms | 2.93× | 8.8× |
| nested-strings save | 7.43 ms | 7.29 ms | 1.75 ms | 1.02× | 4.2× |
| nested-strings load | 0.66 ms | 0.62 ms | 0.37 ms | 1.06× | 1.79× |
| nested-strings-shuffled save | 10.2 ms | 9.69 ms | 3.84 ms | 1.05× | 2.65× |
| nested-strings-shuffled load | 0.66 ms | 0.61 ms | 0.36 ms | 1.08× | 1.82× |
| raw-pointers-deep-check save | 3.97 ms | 2.22 ms | 1.46 ms | 1.78× | 2.72× |
| raw-pointers-deep-check load | 43.4 ms | 3.24 ms | 2.74 ms | 13.4× | 15.9× |
| one-pointer-deep-check save | 5.93 ms | 1.70 ms | 1.72 ms | 3.5× | 3.5× |
| one-pointer-deep-check load | 30 ns | 31 ns | 31 ns | 0.99× | 0.99× |
| indexed-vectors save | 32.3 ms | 8.36 ms | 7.90 ms | 3.9× | 4.1× |
| indexed-vectors load | 0.34 ms | 0.33 ms | 0.15 ms | 1.03× | 2.24× |
| indexed-vectors-in-turns save | 14.7 ms | 6.84 ms | 5.12 ms | 2.15× | 2.87× |
| indexed-vectors-in-turns load | 0.44 ms | 0.43 ms | 0.18 ms | 1.03× | 2.44× |
| bools save | 0.12 ms | 0.15 ms | 0.11 ms | 0.78× | 1.05× |
| bools load | 2.49 ms | 0.05 ms | 0.05 ms | 47.3× | 47.9× |
| padded-zero-padding save | 7.32 ms | 3.07 ms | 1.24 ms | 2.39× | 5.9× |
| padded-zero-padding load | 1.95 ns | 1.72 ns | 1.03 ns | 1.13× | 1.89× |

## 5. Compared with the original Cista++ master

The original Cista++ master is [`4d94489`](https://github.com/felixguendling/cista/commit/4d944895df53532dda89415d2ffbf3880001dad9)
(2026-12-23 19:54:29 UTC), the version that this work started from. Geometric mean of
the speedup in wall time over it, at `-O2`, with the same workloads left out as in
section 1:

| Build | Save | Load |
|---|---:|---:|
| original Cista++ master (`4d94489`) C++17 | 1.0× | 1.0× |
| improved Cista++ master (`b42da7b`) C++17 | 2.1× | 7.8× |
| Wirebuf main C++17 | 4.0× | 12× |
| Wirebuf main C++26, packs | 4.0× | 12× |
| Wirebuf main C++26, engine | 7.2× | 21× |

These are the averages in the README. The implementation document has the
[gain of each workload](cpp26-implementation.md#111-run-time) over `4d94489`. Saving an
`rtree` to a file took 192 ms with it, and takes 0.48 to 0.53 ms now.

These optimizations were in Wirebuf by 2026-12-27, and are in Cista++ `master` since
2026-12-30, in its own implementation. Some of them were limited to the reflection
engine there, and Cista++ `master` has them for every compiler:

- no second write or check for each element of a block that has been copied
- functions that throw are kept out of line
- objects are only recorded for pointers if there are pointers to resolve
- the members of a struct are visited without building tuples
- `rtree` nodes are saved to a file with few writes

In the other direction, Wirebuf has taken over from Cista++ `master` the forced inlining
of the functions that save and load, WYHASH as the default hash function, and shorter
range checks. This is why both are faster than either was before.

`4d94489` uses another hash function (FNV1A). This is part of the gain of
`msg-version-integrity`, `hash-map` and `hash-map-strings`.

## 6. Containers in memory

`tools/bench/containers.cc` measures the containers without saving or loading anything.
Time for one run at `-O2`, with the same number of operations in all builds:

| Operation | Cista++ master C++17 | Wirebuf main C++17 | Wirebuf main C++26 | C++17 gain | C++17 gain at `-O3` |
|---|---:|---:|---:|---:|---:|
| hash map: insert 200,000 entries | 3.94 ms | 3.46 ms | 3.46 ms | 1.14× | 1.05× |
| the same, in memory that is new for the process | 8.14 ms | 5.93 ms | 5.96 ms | 1.37× | 1.26× |
| the same, with `reserve()` where it exists | 2.31 ms | 1.81 ms | 1.81 ms | 1.28× | 1.04× |
| copy this hash map | 7.46 ms | 0.12 ms | 0.12 ms | 59.9× | 54.3× |
| 200,000 searches that find an entry | 1.05 ms | 0.97 ms | 0.96 ms | 1.08× | 1.02× |
| 200,000 searches that find nothing | 1.48 ms | 1.43 ms | 1.47 ms | 1.03× | 0.98× |
| 1,000,000 times insert and erase, 1,000 entries | 13.6 ms | 13.4 ms | 13.4 ms | 1.02× | 1.00× |
| the same with 150,000 entries | 31.0 ms | 27.8 ms | 27.8 ms | 1.11× | 1.11× |
| erase and insert 50,000 entries, 10 times | 10.2 ms | 9.31 ms | 9.20 ms | 1.09× | 0.98× |
| the same with 150,000 entries | 44.2 ms | 37.0 ms | 37.0 ms | 1.19× | 1.11× |
| copy a hash map with deleted entries | 10.5 ms | 1.08 ms | 1.08 ms | 9.7× | 9.0× |
| hash map with 100,000 strings as keys: copy | 12.2 ms | 4.16 ms | 4.18 ms | 2.94× | 3.2× |
| 100,000 searches with long strings | 4.79 ms | 2.28 ms | 2.37 ms | 2.10× | 2.16× |
| the same with short strings | 2.43 ms | 1.79 ms | 1.80 ms | 1.35× | 1.44× |
| the same with a `cista::string` | 1.94 ms | 1.47 ms | 1.47 ms | 1.32× | 1.34× |
| compare 1,000,000 short strings | 5.66 ms | 0.84 ms | 0.84 ms | 6.7× | 7.2× |
| `size()` of 1,000,000 short strings | 2.13 ms | 0.63 ms | 0.63 ms | 3.4× | 3.4× |
| sort 20,000 short strings | 2.31 ms | 1.28 ms | 1.31 ms | 1.81× | 1.72× |
| `push_back()` of 2,000,000 numbers, new memory | 12.5 ms | 4.91 ms | 4.92 ms | 2.54× | 2.44× |
| erase the first element, 2,000,000 moves | 0.48 ms | 0.14 ms | 0.14 ms | 3.5× | 3.5× |
| compare two vectors of 500,000 structs | 0.34 ms | 0.33 ms | 0.17 ms | 1.02× | 1.01× |
| the same, structs with an `operator==` | 0.33 ms | 0.33 ms | 0.33 ms | 0.99× | 0.99× |
| count bits in a `bitvec`, 100,000 times 64 bits | 0.22 ms | 0.09 ms | 0.11 ms | 2.34× | 3.7× |
| visit the set bits of a `bitset` | 1.82 ms | 0.10 ms | 0.11 ms | 17.5× | 17.3× |
| `rtree`: insert 200,000 points | 25.4 ms | 15.8 ms | 15.5 ms | 1.61× | 1.62× |
| 100,000 searches, about 20 results each | 80.4 ms | 25.1 ms | 25.6 ms | 3.2× | 3.2× |
| 100,000 searches for a point | 26.3 ms | 13.2 ms | 13.3 ms | 1.99× | 2.04× |
| the same, stop at the first result | 12.5 ms | 8.58 ms | 8.86 ms | 1.46× | 1.64× |
| the same, if every entry is a result | 0.86 ms | 0.89 ms | 0.89 ms | 0.97× | 1.88× |
| delete 50,000 points | 11.3 ms | 8.28 ms | 8.32 ms | 1.37× | 1.43× |

- These gains are not in the averages of section 1, which are only for saving and loading.
- Reflection hardly matters here: it only helps when vectors of structs are compared.
- Cista++ `master` has no `reserve()` for hash maps, so its map grows in the third row, too.
- The containers have not become faster or slower since `4070bc2`: all times are within 5%,
  in both directions. The fix for the aliasing in the `rtree` costs nothing measurable.
- `rtree`: with `float` and two dimensions, rectangles are compared with SSE. If a search
  stops at the first result, it executes more instructions than before, but needs less time.
- Copying a hash map no longer inserts every entry again. The entries stay in their slots,
  and plain ones are copied as one block.

## 7. Compared with the version before

`4070bc2` is the version that the last edition of this report measured. Since then, the
code that checks if the data are where `serialize()` puts them is kept together, and the
code for all other data is out of the way. This makes loading with reflection faster:

| Operation | `-O2` before | `-O2` | Gain | `-O3` before | `-O3` | Gain |
|---|---:|---:|---:|---:|---:|---:|
| strings load | 0.17 ms | 0.15 ms | 1.13× | 0.17 ms | 0.15 ms | 1.13× |
| strings-shuffled load | 0.67 ms | 0.64 ms | 1.04× | 0.62 ms | 0.63 ms | 0.98× |
| deep-nesting load | 0.12 ms | 0.10 ms | 1.19× | 0.12 ms | 0.08 ms | 1.43× |
| raw-pointers load | 0.33 ms | 0.28 ms | 1.18× | 0.33 ms | 0.26 ms | 1.29× |
| hash-map-strings load | 0.24 ms | 0.22 ms | 1.09× | 0.22 ms | 0.21 ms | 1.03× |
| nested-strings load | 0.37 ms | 0.36 ms | 1.03× | 0.37 ms | 0.37 ms | 1.00× |
| indexed-vectors load | 0.16 ms | 0.15 ms | 1.10× | 0.16 ms | 0.15 ms | 1.05× |
| indexed-vectors-in-turns load | 0.24 ms | 0.22 ms | 1.10× | 0.22 ms | 0.18 ms | 1.22× |
| pods load | 1.39 ns | 1.03 ns | 1.35× | 1.01 ns | 1.03 ns | 0.98× |
| indexed-pods load | 1.45 ns | 1.04 ns | 1.39× | 1.45 ns | 0.99 ns | 1.46× |
| padded-zero-padding load | 1.86 ns | 1.00 ns | 1.86× | 1.23 ns | 1.03 ns | 1.19× |

- On average, loading with reflection is 2% faster at `-O2` and 6% faster at `-O3`. The
  averages contain many workloads that this does not concern.
- `nested-strings` executes 30% fewer instructions than before, but hardly takes less time.
- **C++17 and saving take as long as before:** their averages differ by less than 2%. Single
  best times differ by up to 19% (without `rtree-file`), such as `nested-strings save` in
  C++17 (6.30 and 7.49 ms), with the same number of instructions. The medians differ by
  11% at most, and there by 1%.
- Loading `bools` with reflection at `-O3` takes 0.05 instead of 0.09 ms, with the same
  number of instructions.
- **Compiling takes about as long as before** (section 8).

## 8. Compile time and code size

One file with 30 generated structs with 50 to 80 members each
(`tools/bench/wide_structs.py`). "G" is 10⁹ instructions.

### Saving and loading, `-O2`

| Build | CPU time | Peak memory | Compiler instructions | Code size |
|---|---:|---:|---:|---:|
| Cista++ master C++17 | 13.4 s | 670 MB | 115.1 G | 359 kB |
| Cista++ master C++26 | 14.9 s | 780 MB | 123.9 G | 395 kB |
| Wirebuf main C++17 | 4.8 s | 520 MB | 35.5 G | 98 kB |
| Wirebuf main C++26, packs | 4.7 s | 480 MB | 33.0 G | 94 kB |
| Wirebuf main C++26, engine | 5.1 s | 454 MB | 38.5 G | 97 kB |
| Wirebuf before C++17 | 4.9 s | 519 MB | 35.5 G | 98 kB |
| Wirebuf before C++26, engine | 5.0 s | 447 MB | 37.9 G | 94 kB |
| Cista++ master C++17, Clang | 5.8 s | 382 MB | 48.4 G | 317 kB |
| Wirebuf main C++17, Clang | 3.7 s | 308 MB | 28.4 G | 113 kB |

### Saving and loading, `-O0`

| Build | CPU time | Peak memory | Compiler instructions | Code size |
|---|---:|---:|---:|---:|
| Cista++ master C++17 | 9.8 s | 1,259 MB | 89.0 G | 3,242 kB |
| Cista++ master C++26 | 10.8 s | 1,314 MB | 94.7 G | 3,304 kB |
| Wirebuf main C++17 | 7.0 s | 981 MB | 60.2 G | 1,928 kB |
| Wirebuf main C++26, packs | 5.9 s | 803 MB | 48.9 G | 1,683 kB |
| Wirebuf main C++26, engine | 3.6 s | 414 MB | 27.1 G | 233 kB |
| Cista++ master C++17, Clang | 4.5 s | 835 MB | 40.0 G | 3,579 kB |
| Wirebuf main C++17, Clang | 3.9 s | 727 MB | 33.8 G | 2,119 kB |

In structs with more than 16 members, the code for a member is not forced into
the function for the struct. This is what keeps these times low.

### Type hashes only, `-O2`

| Build | CPU time | Peak memory | Compiler instructions | Code size |
|---|---:|---:|---:|---:|
| Cista++ master C++17 | 2.7 s | 341 MB | 24.9 G | 64 kB |
| Cista++ master C++26 | 3.6 s | 397 MB | 30.0 G | 64 kB |
| Wirebuf main C++17 | 1.3 s | 282 MB | 9.6 G | 11 kB |
| Wirebuf main C++26, packs | 1.8 s | 362 MB | 11.6 G | 11 kB |
| Wirebuf main C++26, engine | 2.2 s | 360 MB | 16.2 G | 11 kB |
| Cista++ master C++17, Clang | 2.4 s | 287 MB | 20.0 G | 173 kB |
| Wirebuf main C++17, Clang | 1.4 s | 199 MB | 9.2 G | 42 kB |

GCC computes the hashes while it compiles, so the code only returns constants.
Clang computes each hash once at run time, from tables that the code size does
not include.

`WITH_VERSION` makes saving these structs 1.0 G more expensive to compile in
C++17, and 1.8 G with reflection. On Cista++ `master` it is 11.8 G (GCC, `-O2`).

### Only including the header, `-O2`

| Build | CPU time | Peak memory |
|---|---:|---:|
| Cista++ master C++17 | 0.66 s | 182 MB |
| Cista++ master C++26 | 1.25 s | 298 MB |
| Wirebuf main C++17 | 0.80 s | 207 MB |
| Wirebuf main C++26, packs | 1.35 s | 320 MB |
| Wirebuf main C++26, engine | 1.70 s | 346 MB |
| Wirebuf before C++17 | 0.79 s | 207 MB |
| Wirebuf before C++26, engine | 1.69 s | 346 MB |

Most of the extra time in C++26 comes from the larger standard headers:
Cista++ `master` has it as well.

Compared with the version before, the header takes as long. Saving and loading the wide
structs needs 2% more compiler instructions with reflection, and the code is 3% larger. In
C++17, both are the same.

## 9. Method

| | |
|---|---|
| CPU | AMD Ryzen 7 7840HS, 16 threads, `performance` governor |
| System | Linux 7.0 |
| Compiler | GCC 16.2.0, `-DNDEBUG`; Clang 23.1.2 where noted |
| Run time | `tools/bench/runtime.cc` and `tools/bench/containers.cc`, the same files for all builds, pinned to one core |
| Repetitions | builds interleaved, each round in random order; 11 rounds of 2 runs at `-O2` and 12 at `-O3`, until no average changed by more than 1% over 3 rounds; 15 rounds of 5 runs for the containers; best time counts; the Clang builds are part of the same rounds, and so are `4070bc2` and, at `-O2`, `4d94489` |
| Variation | the slowest round was 7% above the best in the median row, and up to 1.4× the best in 95% of the rows; the second-best round was 0.6% above it, and up to 12% in 99% of the rows (without the constant-time loads and `rtree-file`) |

Limits:

- One machine. Clang was measured only in C++17, MSVC not at all.
- The machine was a desktop in use, not idle (load 4, with 16 threads). Read differences
  in wall time below about 10% as equal, and use the instruction counts there.
- Compile times are single runs, one at a time. Only including the header was measured
  five times (median).
- Cista++ `master` saves what deleted `rtree` entries have left behind. The workloads
  clear it before saving, so that all builds write the same bytes.

Workloads:

| Workload | Data |
|---|---|
| pods | vector of 2,000,000 plain structs of 40 bytes |
| pods-big-endian | the same, saved as big endian |
| recs | 300,000 structs with a string, a vector and nested structs |
| recs-new-buffer, recs-raw | the same with a new buffer each time, and with `cista::raw` |
| recs-file | 30,000 of them, saved to a file |
| forest | 500,000 `unique_ptr`s to small structs |
| forest-deep-check | the same with `DEEP_CHECK` |
| msg | one small message with a string |
| msg-new-buffer | the same with a new buffer each time |
| msg-version, -integrity, -static-version | `msg` with a type hash, a checksum or a static type hash |
| strings | 300,000 strings, a third of them short |
| strings-shuffled | the same in random order, so their characters are scattered in memory |
| deep-nesting | 20,000 structs with vectors in three levels |
| raw-pointers | graph of 100,000 nodes with two edges each |
| hash-map | 200,000 entries, integer to plain struct |
| hash-map-strings | 100,000 entries, string to integer |
| indexed-pods | vector of 500,000 `cista::indexed` structs |
| ints-big-endian | vector of 5,000,000 integers, saved as big endian |
| wide-strings | 100,000 UTF-16 strings |
| rtree | 500,000 integers with coordinates, a third of them deleted again |
| rtree-file | the same with 50,000, saved to a file |
| recs-mmap | 30,000 of the structs in `recs`, saved to a mapped file |
| nested-strings | 60,000 structs with a vector of 4 strings each, whose characters are scattered in memory |
| nested-strings-shuffled | the same with the structs in random order |
| raw-pointers-deep-check | graph of 100,000 nodes in 16 layers, with `DEEP_CHECK` |
| one-pointer-deep-check | vector of 4,000,000 integers and one pointer, with `DEEP_CHECK` |
| indexed-vectors | 300,000 pointers into 30,000 indexed vectors, in random order |
| indexed-vectors-in-turns | 30,000 structs, each with an indexed vector and 10 pointers into it and older ones |
| bools | vector of 4,000,000 bools |
| padded-zero-padding | vector of 1,000,000 structs with padding, which is set to zero |

## 10. How to reproduce

Run from a checkout of commit `c799344` of Wirebuf. Cista++ has no such benchmark, so its
headers are compiled with the benchmark of Wirebuf.

```sh
tmp=$(mktemp -d)
git archive b42da7b include | tar x -C "$tmp"
b=tools/bench/runtime.cc

g++-16 -std=c++17 -O2 -DNDEBUG -I"$tmp/include" $b -o "$tmp/cista17"
g++-16 -std=c++17 -O2 -DNDEBUG -Iinclude $b -o "$tmp/wirebuf17"
g++-16 -std=c++26 -freflection -O2 -DNDEBUG -Iinclude $b -o "$tmp/wirebuf26"

for x in cista17 wirebuf17 wirebuf26; do
  taskset -c 6 "$tmp/$x" --runs 3 > "$tmp/$x.txt"
done
python3 tools/bench/compare.py --baseline "$tmp/cista17.txt" \
  --exceptions tools/bench/exceptions.txt \
  "$tmp/wirebuf17.txt" "$tmp/wirebuf26.txt"

# The containers, without saving and loading
c=tools/bench/containers.cc
g++-16 -std=c++17 -O2 -DNDEBUG -I"$tmp/include" $c -o "$tmp/containers-cista17"
g++-16 -std=c++17 -O2 -DNDEBUG -Iinclude $c -o "$tmp/containers-wirebuf17"
for x in cista17 wirebuf17; do taskset -c 6 "$tmp/containers-$x" --runs 5; done

python3 tools/bench/wide_structs.py --cxx g++-16 --std c++17 --opt=-O2 \
  --op serialize+deserialize --perf --include "$tmp/include"
```

The numbers of "Big-endian numbers in detail" are from this program. Compile it
like the benchmark above, with the flags of the table, and pass the number of
saves (20):

```cpp
#include <chrono>
#include <cstdint>
#include <cstdio>
#include <cstdlib>

#include "cista/containers/vector.h"
#include "cista/serialization.h"

int main(int, char** argv) {
  auto const saves = std::atoi(argv[1]);
  auto v = cista::offset::vector<std::uint32_t>{};
  v.resize(5'000'000U);
  for (auto i = 0U; i != v.size(); ++i) {
    v[i] = i * 2654435761U;
  }
  auto best = 1e9;
  auto sum = 0U;
  for (auto i = 0; i != saves; ++i) {
    auto const start = std::chrono::steady_clock::now();
    auto b = cista::buf<cista::byte_buf>{};
    b.reserve(v.size() * 4U + 64U);
    cista::serialize<cista::mode::SERIALIZE_BIG_ENDIAN>(b, v);
    auto const end = std::chrono::steady_clock::now();
    sum += b[20U];
    auto const ms = std::chrono::duration<double, std::milli>(end - start);
    best = ms.count() < best ? ms.count() : best;
  }
  std::printf("%.2f ms (%u)\n", best, sum);
}
```
