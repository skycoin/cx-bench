# cx-bench wasm results, 2026-11-28

Superseded by [2026-12-08](../2026-12-08/notes.md). These numbers are kept as a dated record.

Machine: Intel Core i7-3770S, 8 logical CPUs, 16 GB RAM, Linux 7.2, with a desktop session and other builds beside the benchmarks (the load average of each run is in the tables). Tools: clang 23.1.4, Go 1.27.3, TinyGo 0.45.0-dev (LLVM 23.1.5), Lua 5.4.9 and 5.5.1, LuaJIT 2.1.1792588164, gopher-lua 1.1.2, Python 3.14.8, node 26.12.1, skycoin-cx 5a06258e.

Harness: linux/amd64, 8 logical CPUs, started 2026-11-28T17:18:19Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-11-28T17:59:42Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-11-28T18:43:57Z.

Time per round is the time of the two passes over two times the size, from the phase markers. A form without markers (the CX forms) has it from the whole run less its empty program, marked est. A difference to C counts (sig yes) only when it is larger than the run to run spread and the placement delta of both forms. A form under a tenth of C on a benchmark is marked precomputed: its compiler worked out the result at build time and removed the work, and the best of table leaves it out.

![best of chart](chart.png)

## Best of each language, per benchmark

| benchmark | best CX | x C | best Lua | x C | best Go | x C | C | sig CX vs C |
|---|---|---:|---|---:|---|---:|---:|---|
| count | cx-llvm-wasm/turbofan 352.1 us est | 0.86 | lua-wasm/turbofan 22.6 ms | 55.10 | tinygo-wasm/turbofan 589.9 us | 1.44 | 410.3 us | yes |
| fib | not run | - | lua-wasm/turbofan 12.7 ms | 35.71 | tinygo-wasm/turbofan 393.8 us | 1.11 | 355.4 us | - |
| fibiter | cx-llvm-wasm/turbofan 6.74 ns est | 1.02 | lua-wasm/turbofan 810 ns | 122.68 | tinygo-wasm/turbofan 7.66 ns | 1.16 | 6.60 ns | no |
| array | cx-llvm-wasm/turbofan 7.8 us est | 0.51 | lua-wasm/turbofan 1.1 ms | 68.29 | tinygo-wasm/turbofan 16.6 us | 1.07 | 15.4 us | yes |
| struct | cx-llvm-wasm/turbofan 81 ns est | 1.12 | lua-wasm/turbofan 7.4 us | 101.77 | tinygo-wasm/turbofan 85 ns | 1.16 | 73 ns | yes |
| memtest | cx-llvm-wasm/turbofan 18.1 ms est | 1.03 | lua-wasm/turbofan 1068.0 ms | 60.70 | tinygo-wasm/turbofan 24.0 ms | 1.37 | 17.6 ms | no |
| primes | cx-llvm-wasm/turbofan 65.7 ms est | 0.99 | lua-wasm/turbofan 929.2 ms | 13.96 | tinygo-wasm/turbofan 78.2 ms | 1.17 | 66.6 ms | no |
| ackermann | not run | - | lua-wasm/turbofan 2.6 ms | 36.40 | tinygo-wasm/turbofan 63.3 us | 0.87 | 72.4 us | - |
| ackermanniter | cx-llvm-wasm/turbofan 62.0 us est | 0.77 | lua-wasm/turbofan 3.4 ms | 42.88 | tinygo-wasm/turbofan 72.8 us | 0.91 | 80.0 us | yes |
| digitalroot | cx-llvm-wasm/turbofan 2.0 ms est | 1.04 | lua-wasm/turbofan 73.1 ms | 37.39 | tinygo-wasm/turbofan 2.1 ms | 1.07 | 2.0 ms | no |
| factorialiter | cx-llvm-wasm/turbofan 118 ns est | 0.79 | lua-wasm/turbofan 6.2 us | 41.75 | tinygo-wasm/turbofan 136 ns | 0.91 | 150 ns | yes |
| factorialrec | not run | - | lua-wasm/turbofan 13.9 us | 97.61 | tinygo-wasm/turbofan 152 ns | 1.06 | 142 ns | - |
| structs | cx-llvm-wasm/turbofan 228.4 us est | 1.09 | lua-wasm/turbofan 12.1 ms | 57.52 | tinygo-wasm/turbofan 238.5 us | 1.14 | 210.1 us | yes |
| structserialize | cx-llvm-wasm/turbofan 6.45 ns est | 1.16 | lua-wasm/turbofan 8.4 us | 1524.30 | tinygo-wasm/turbofan 6.48 ns | 1.17 | 5.54 ns | yes |

## Phases of the best forms

Load is process start to S, Loop 1 and Loop 2 the two identical passes, Finish from 2 to exit. Percent of the whole run.

| benchmark | language | form | size | Load | Loop 1 | Loop 2 | Finish | Load % | Loop 1 % | Loop 2 % | Finish % | spread % | placement % | load avg |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| count | CX | cx-llvm-wasm/turbofan | 2262 | 107.2 ms est | 797.3 ms | 797.3 ms | in Load | 6.3 | 46.9 | 46.9 | - | 3.7 | - | 2.72-2.87 |
| count | Lua | lua-wasm/turbofan | 27 | 484.5 ms | 609.1 ms | 590.2 ms | 46.0 ms | 28.0 | 35.2 | 34.1 | 2.7 | 18.9 | - | 3.40-3.53 |
| count | Go | tinygo-wasm/turbofan | 378 | 443.3 ms | 318.9 ms | 228.8 ms | 147.0 ms | 39.0 | 28.0 | 20.1 | 12.9 | 80.7 | - | 11.72-11.95 |
| count | C | c-wasm/turbofan | 1813 | 106.0 ms | 753.4 ms | 748.7 ms | 26.3 ms | 6.5 | 46.1 | 45.8 | 1.6 | 5.9 | - | 3.22-3.42 |
| fib | Lua | lua-wasm/turbofan | 49 | 520.4 ms | 629.1 ms | 606.8 ms | 45.8 ms | 28.9 | 34.9 | 33.7 | 2.5 | 10.3 | - | 3.52-3.57 |
| fib | Go | tinygo-wasm/turbofan | 1609 | 341.5 ms | 651.8 ms | 587.7 ms | 105.5 ms | 20.2 | 38.6 | 34.8 | 6.3 | 12.2 | - | 10.84-10.93 |
| fib | C | c-wasm/turbofan | 2157 | 109.9 ms | 773.6 ms | 767.4 ms | 27.2 ms | 6.6 | 46.1 | 45.7 | 1.6 | 3.9 | - | 2.73-2.88 |
| fibiter | CX | cx-llvm-wasm/turbofan | 123329253 | 107.2 ms est | 826.2 ms | 826.2 ms | in Load | 6.1 | 47.0 | 47.0 | - | 4.5 | - | 2.48-2.92 |
| fibiter | Lua | lua-wasm/turbofan | 726345 | 847.8 ms | 595.5 ms | 558.1 ms | 84.5 ms | 40.6 | 28.5 | 26.8 | 4.1 | 17.7 | - | 4.01-5.78 |
| fibiter | Go | tinygo-wasm/turbofan | 74714186 | 302.6 ms | 608.1 ms | 538.4 ms | 83.1 ms | 19.7 | 39.7 | 35.1 | 5.4 | 5.7 | - | 10.15-10.42 |
| fibiter | C | c-wasm/turbofan | 120000004 | 108.4 ms | 804.0 ms | 784.6 ms | 28.1 ms | 6.3 | 46.6 | 45.5 | 1.6 | 2.1 | - | 2.44-2.57 |
| array | CX | cx-llvm-wasm/turbofan | 100003 | 107.2 ms est | 781.0 ms | 781.0 ms | in Load | 6.4 | 46.8 | 46.8 | - | 6.3 | - | 2.70-2.85 |
| array | Lua | lua-wasm/turbofan | 338 | 721.9 ms | 377.1 ms | 338.4 ms | 75.6 ms | 47.7 | 24.9 | 22.4 | 5.0 | 11.0 | - | 6.09-6.47 |
| array | Go | tinygo-wasm/turbofan | 39209 | 303.4 ms | 666.0 ms | 633.8 ms | 96.4 ms | 17.8 | 39.2 | 37.3 | 5.7 | 1.4 | - | 10.07-10.33 |
| array | C | c-wasm/turbofan | 50956 | 105.9 ms | 789.3 ms | 776.3 ms | 28.6 ms | 6.2 | 46.4 | 45.7 | 1.7 | 2.0 | - | 2.09-2.29 |
| struct | CX | cx-llvm-wasm/turbofan | 9534453 | 107.2 ms est | 781.4 ms | 781.4 ms | in Load | 6.4 | 46.8 | 46.8 | - | 3.6 | - | 2.60-2.74 |
| struct | Lua | lua-wasm/turbofan | 78050 | 515.2 ms | 631.0 ms | 621.2 ms | 50.3 ms | 28.3 | 34.7 | 34.2 | 2.8 | 25.8 | - | 5.30-5.42 |
| struct | Go | tinygo-wasm/turbofan | 7827585 | 332.2 ms | 720.4 ms | 784.1 ms | 103.3 ms | 17.1 | 37.1 | 40.4 | 5.3 | 51.3 | - | 9.63-10.62 |
| struct | C | c-wasm/turbofan | 10000003 | 102.6 ms | 713.9 ms | 737.0 ms | 26.9 ms | 6.5 | 45.2 | 46.6 | 1.7 | 4.8 | - | 2.00-2.00 |
| memtest | CX | cx-llvm-wasm/turbofan | 40 | 107.2 ms est | 737.4 ms | 737.4 ms | in Load | 6.8 | 46.6 | 46.6 | - | 10.7 | - | 2.47-2.67 |
| memtest | Lua | lua-wasm/turbofan | 1 | 735.4 ms | 1146.2 ms | 1003.1 ms | 66.9 ms | 24.9 | 38.8 | 34.0 | 2.3 | 27.9 | - | 6.59-6.64 |
| memtest | Go | tinygo-wasm/turbofan | 24 | 238.8 ms | 594.5 ms | 558.9 ms | 76.5 ms | 16.3 | 40.5 | 38.1 | 5.2 | 3.0 | - | 9.25-9.79 |
| memtest | C | c-wasm/turbofan | 39 | 108.6 ms | 701.0 ms | 695.5 ms | 28.1 ms | 7.1 | 45.7 | 45.4 | 1.8 | 6.6 | - | 1.78-1.92 |
| primes | CX | cx-llvm-wasm/turbofan | 12 | 107.2 ms est | 847.6 ms | 847.6 ms | in Load | 5.9 | 47.0 | 47.0 | - | 38.5 | - | 2.38-2.50 |
| primes | Lua | lua-wasm/turbofan | 1 | 756.2 ms | 1039.1 ms | 811.1 ms | 80.1 ms | 28.1 | 38.7 | 30.2 | 3.0 | 5.8 | - | 6.30-6.68 |
| primes | Go | tinygo-wasm/turbofan | 8 | 266.2 ms | 657.0 ms | 607.3 ms | 74.8 ms | 16.6 | 40.9 | 37.8 | 4.7 | 15.8 | - | 8.49-8.53 |
| primes | C | c-wasm/turbofan | 12 | 103.2 ms | 802.7 ms | 791.6 ms | 28.1 ms | 6.0 | 46.5 | 45.9 | 1.6 | 3.7 | - | 1.67-1.73 |
| ackermann | Lua | lua-wasm/turbofan | 128 | 791.6 ms | 361.3 ms | 312.3 ms | 66.2 ms | 51.7 | 23.6 | 20.4 | 4.3 | 15.8 | - | 5.56-5.78 |
| ackermann | Go | tinygo-wasm/turbofan | 9841 | 278.9 ms | 642.4 ms | 599.1 ms | 93.0 ms | 17.3 | 39.8 | 37.1 | 5.8 | 1.6 | - | 7.44-7.82 |
| ackermann | C | c-wasm/turbofan | 10947 | 106.1 ms | 799.1 ms | 791.8 ms | 27.6 ms | 6.1 | 46.3 | 45.9 | 1.6 | 3.4 | - | 1.75-1.82 |
| ackermanniter | CX | cx-llvm-wasm/turbofan | 13101 | 107.2 ms est | 814.4 ms | 814.4 ms | in Load | 6.2 | 46.9 | 46.9 | - | 2.7 | - | 2.16-2.23 |
| ackermanniter | Lua | lua-wasm/turbofan | 150 | 532.2 ms | 538.5 ms | 494.3 ms | 49.9 ms | 33.0 | 33.3 | 30.6 | 3.1 | 6.2 | - | 4.76-5.00 |
| ackermanniter | Go | tinygo-wasm/turbofan | 9269 | 275.0 ms | 705.1 ms | 650.9 ms | 83.5 ms | 16.0 | 41.1 | 38.0 | 4.9 | 1.8 | - | 6.28-6.65 |
| ackermanniter | C | c-wasm/turbofan | 9031 | 133.0 ms | 737.4 ms | 738.0 ms | 35.9 ms | 8.1 | 44.8 | 44.9 | 2.2 | 16.9 | - | 1.87-2.12 |
| digitalroot | CX | cx-llvm-wasm/turbofan | 420 | 107.2 ms est | 854.7 ms | 854.7 ms | in Load | 5.9 | 47.0 | 47.0 | - | 10.3 | - | 2.28-2.50 |
| digitalroot | Lua | lua-wasm/turbofan | 8 | 506.5 ms | 605.8 ms | 570.5 ms | 44.6 ms | 29.3 | 35.1 | 33.0 | 2.6 | 17.8 | - | 3.96-4.41 |
| digitalroot | Go | tinygo-wasm/turbofan | 304 | 278.6 ms | 647.4 ms | 636.7 ms | 83.9 ms | 16.9 | 39.3 | 38.7 | 5.1 | 13.0 | - | 6.20-6.47 |
| digitalroot | C | c-wasm/turbofan | 404 | 137.6 ms | 802.5 ms | 788.0 ms | 33.9 ms | 7.8 | 45.5 | 44.7 | 1.9 | 5.8 | - | 2.60-2.71 |
| factorialiter | CX | cx-llvm-wasm/turbofan | 6548318 | 107.2 ms est | 767.0 ms | 767.0 ms | in Load | 6.5 | 46.7 | 46.7 | - | 4.4 | - | 3.77-4.27 |
| factorialiter | Lua | lua-wasm/turbofan | 85044 | 511.7 ms | 565.3 ms | 533.9 ms | 44.7 ms | 30.9 | 34.1 | 32.2 | 2.7 | 18.3 | - | 3.53-3.57 |
| factorialiter | Go | tinygo-wasm/turbofan | 4615196 | 261.5 ms | 651.5 ms | 612.0 ms | 85.5 ms | 16.2 | 40.5 | 38.0 | 5.3 | 16.9 | - | 5.38-5.58 |
| factorialiter | C | c-wasm/turbofan | 5001062 | 133.0 ms | 736.1 ms | 744.3 ms | 30.9 ms | 8.1 | 44.8 | 45.3 | 1.9 | 12.8 | - | 3.75-3.99 |
| factorialrec | Lua | lua-wasm/turbofan | 41888 | 505.8 ms | 604.6 ms | 560.8 ms | 51.5 ms | 29.4 | 35.1 | 32.6 | 3.0 | 9.0 | - | 3.10-3.11 |
| factorialrec | Go | tinygo-wasm/turbofan | 3883731 | 283.6 ms | 602.6 ms | 572.9 ms | 91.8 ms | 18.3 | 38.9 | 36.9 | 5.9 | 5.4 | - | 5.78-6.03 |
| factorialrec | C | c-wasm/turbofan | 5604189 | 120.4 ms | 807.0 ms | 791.3 ms | 28.5 ms | 6.9 | 46.2 | 45.3 | 1.6 | 5.3 | - | 3.26-3.37 |
| structs | CX | cx-llvm-wasm/turbofan | 3334 | 107.2 ms est | 761.8 ms | 761.8 ms | in Load | 6.6 | 46.7 | 46.7 | - | 3.8 | - | 3.49-3.70 |
| structs | Lua | lua-wasm/turbofan | 39 | 610.2 ms | 487.3 ms | 451.6 ms | 60.1 ms | 37.9 | 30.3 | 28.1 | 3.7 | 12.2 | - | 2.94-2.95 |
| structs | Go | tinygo-wasm/turbofan | 2664 | 248.4 ms | 652.0 ms | 624.7 ms | 88.8 ms | 15.4 | 40.4 | 38.7 | 5.5 | 7.3 | - | 5.20-5.77 |
| structs | C | c-wasm/turbofan | 3615 | 131.2 ms | 773.8 ms | 759.5 ms | 33.0 ms | 7.7 | 45.6 | 44.7 | 1.9 | 4.2 | - | 2.95-3.21 |
| structserialize | CX | cx-llvm-wasm/turbofan | 126356451 | 107.2 ms est | 815.3 ms | 815.3 ms | in Load | 6.2 | 46.9 | 46.9 | - | 7.8 | - | 2.98-3.07 |
| structserialize | Lua | lua-wasm/turbofan | 65340 | 489.0 ms | 558.2 ms | 534.0 ms | 45.7 ms | 30.1 | 34.3 | 32.8 | 2.8 | 6.3 | - | 3.09-3.27 |
| structserialize | Go | tinygo-wasm/turbofan | 98612726 | 234.1 ms | 657.5 ms | 635.9 ms | 71.9 ms | 14.6 | 41.1 | 39.8 | 4.5 | 7.0 | - | 4.23-4.42 |
| structserialize | C | c-wasm/turbofan | 141394907 | 120.1 ms | 790.1 ms | 780.0 ms | 33.5 ms | 7.0 | 45.8 | 45.3 | 1.9 | 1.7 | - | 2.75-2.88 |

## Every form

Sweep is the whole run, start up included, per round at size/8, /4, /2 and the size: flat means the start up is amortized. Server is the time per round the program measured itself in server mode, first and third run of one process. Self is how far the program's own -time=us loop times are from the harness markers.

| form | benchmark | size | per round | min | max | spread % | placement % | sweep /8 | /4 | /2 | x1 | server 1st | 3rd | self % | load avg |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| c-wasm | count | 1003 | 686.6 us | 656.6 us | 721.2 us | 9.4 | - | 1.1 ms | 945.2 us | 856.5 us | 725.7 us | 1.0 ms | 483.9 us | -0.0 | 3.15-3.16 |
| c-wasm | fib | 1565 | 506.0 us | 502.9 us | 523.7 us | 4.1 | - | 691.4 us | 596.8 us | 578.5 us | 531.7 us | 509.9 us | 579.9 us | -0.0 | 3.24-3.26 |
| c-wasm | fibiter | 74976738 | 11 ns | 11 ns | 11 ns | 5.3 | - | 14 ns | 13 ns | 13 ns | 11 ns | 14 ns | 6.39 ns | -0.0 | 4.36-4.56 |
| c-wasm | array | 33334 | 21.2 us | 20.4 us | 23.2 us | 13.3 | - | 28.3 us | 24.6 us | 23.2 us | 22.3 us | 26.3 us | 15.8 us | -0.0 | 4.27-4.29 |
| c-wasm | struct | 7755645 | 108 ns | 103 ns | 110 ns | 6.7 | - | 137 ns | 121 ns | 115 ns | 113 ns | 138 ns | 75 ns | -0.0 | 4.21-4.27 |
| c-wasm | memtest | 23 | 41.0 ms | 37.6 ms | 44.7 ms | 17.3 | - | 58.7 ms | 46.0 ms | 41.0 ms | 43.0 ms | 52.7 ms | 33.3 ms | -0.0 | 4.31-5.29 |
| c-wasm | primes | 7 | 118.1 ms | 116.6 ms | 125.9 ms | 7.9 | - | - | 183.2 ms | 157.1 ms | 127.4 ms | 150.3 ms | 81.1 ms | -0.0 | 4.79-4.86 |
| c-wasm | ackermann | 8161 | 98.3 us | 94.7 us | 100.5 us | 5.9 | - | 140.0 us | 124.0 us | 111.6 us | 102.1 us | 96.2 us | 98.0 us | -0.0 | 5.12-5.48 |
| c-wasm | ackermanniter | 7003 | 122.7 us | 117.6 us | 125.8 us | 6.7 | - | 178.8 us | 149.8 us | 137.2 us | 127.3 us | 156.5 us | 74.9 us | -0.0 | 4.57-4.85 |
| c-wasm | digitalroot | 192 | 4.1 ms | 3.9 ms | 4.2 ms | 7.3 | - | 6.1 ms | 4.9 ms | 4.7 ms | 4.3 ms | 6.5 ms | 2.0 ms | -0.0 | 4.22-4.41 |
| c-wasm | factorialiter | 2956761 | 242 ns | 236 ns | 257 ns | 8.4 | - | 341 ns | 277 ns | 274 ns | 259 ns | 367 ns | 167 ns | -0.0 | 3.95-4.04 |
| c-wasm | factorialrec | 3000010 | 244 ns | 233 ns | 256 ns | 9.4 | - | 347 ns | 295 ns | 261 ns | 259 ns | 346 ns | 150 ns | -0.0 | 4.48-4.60 |
| c-wasm | structs | 2849 | 279.0 us | 270.7 us | 288.7 us | 6.4 | - | 414.2 us | 324.1 us | 315.7 us | 289.5 us | 337.2 us | 214.5 us | -0.0 | 4.20-4.48 |
| c-wasm | structserialize | 120000004 | 6.30 ns | 6.11 ns | 6.40 ns | 4.6 | - | 8.16 ns | 7.15 ns | 6.77 ns | 6.55 ns | 6.84 ns | 5.44 ns | -0.0 | 3.82-4.07 |
| c-wasm/turbofan | count | 1813 | 410.3 us | 407.6 us | 432.0 us | 5.9 | - | 768.8 us | 550.3 us | 512.2 us | 450.7 us | 407.6 us | 415.6 us | -0.3 | 3.22-3.42 |
| c-wasm/turbofan | fib | 2157 | 355.4 us | 350.6 us | 364.3 us | 3.9 | - | 593.1 us | 484.2 us | 415.9 us | 389.0 us | 359.8 us | 358.0 us | -0.3 | 2.73-2.88 |
| c-wasm/turbofan | fibiter | 120000004 | 6.60 ns | 6.55 ns | 6.69 ns | 2.1 | - | 11 ns | 8.59 ns | 8.38 ns | 7.19 ns | 6.75 ns | 6.58 ns | -0.3 | 2.44-2.57 |
| c-wasm/turbofan | array | 50956 | 15.4 us | 15.2 us | 15.5 us | 2.0 | - | 25.8 us | 21.4 us | 18.5 us | 16.7 us | 15.6 us | 15.3 us | -0.3 | 2.09-2.29 |
| c-wasm/turbofan | struct | 10000003 | 73 ns | 71 ns | 74 ns | 4.8 | - | 130 ns | 105 ns | 86 ns | 79 ns | 73 ns | 72 ns | -0.3 | 2.00-2.00 |
| c-wasm/turbofan | memtest | 39 | 17.6 ms | 17.5 ms | 18.7 ms | 6.6 | - | 36.1 ms | 28.3 ms | 21.3 ms | 19.7 ms | 18.8 ms | 17.5 ms | -0.3 | 1.78-1.92 |
| c-wasm/turbofan | primes | 12 | 66.6 ms | 65.1 ms | 67.6 ms | 3.7 | - | 141.0 ms | 90.4 ms | 76.9 ms | 71.9 ms | 68.2 ms | 69.2 ms | -0.3 | 1.67-1.73 |
| c-wasm/turbofan | ackermann | 10947 | 72.4 us | 71.8 us | 74.2 us | 3.4 | - | 122.0 us | 99.4 us | 85.0 us | 78.8 us | 72.7 us | 74.6 us | -0.2 | 1.75-1.82 |
| c-wasm/turbofan | ackermanniter | 9031 | 80.0 us | 75.5 us | 89.0 us | 16.9 | - | 140.7 us | 104.5 us | 90.8 us | 91.0 us | 74.0 us | 71.9 us | -0.4 | 1.87-2.12 |
| c-wasm/turbofan | digitalroot | 404 | 2.0 ms | 1.9 ms | 2.0 ms | 5.8 | - | 3.7 ms | 2.7 ms | 2.5 ms | 2.2 ms | 2.0 ms | 1.9 ms | -0.3 | 2.60-2.71 |
| c-wasm/turbofan | factorialiter | 5001062 | 150 ns | 137 ns | 157 ns | 12.8 | - | 294 ns | 201 ns | 174 ns | 164 ns | 183 ns | 147 ns | -0.3 | 3.75-3.99 |
| c-wasm/turbofan | factorialrec | 5604189 | 142 ns | 139 ns | 147 ns | 5.3 | - | 262 ns | 212 ns | 165 ns | 156 ns | 146 ns | 140 ns | -0.5 | 3.26-3.37 |
| c-wasm/turbofan | structs | 3615 | 210.1 us | 209.7 us | 218.6 us | 4.2 | - | 420.2 us | 288.6 us | 255.4 us | 234.8 us | 252.4 us | 233.9 us | -0.3 | 2.95-3.21 |
| c-wasm/turbofan | structserialize | 141394907 | 5.54 ns | 5.52 ns | 5.62 ns | 1.7 | - | 9.74 ns | 8.06 ns | 6.44 ns | 6.10 ns | 5.74 ns | 5.38 ns | -0.3 | 2.75-2.88 |
| go-wasm | count | 59 | 12.3 ms | 12.2 ms | 12.9 ms | 5.9 | - | 21.0 ms | 16.5 ms | 14.4 ms | 13.3 ms | 19.0 ms | 6.4 ms | -0.1 | 2.58-2.61 |
| go-wasm | fib | 373 | 1.9 ms | 1.8 ms | 2.1 ms | 14.8 | - | 2.9 ms | 2.4 ms | 2.2 ms | 2.1 ms | 1.8 ms | 1.8 ms | -0.2 | 2.60-2.87 |
| go-wasm | fibiter | 8271371 | 93 ns | 91 ns | 97 ns | 6.8 | - | 144 ns | 125 ns | 104 ns | 101 ns | 124 ns | 66 ns | -0.2 | 2.41-2.67 |
| go-wasm | array | 13194 | 60.4 us | 59.8 us | 61.6 us | 3.0 | - | 101.5 us | 75.7 us | 71.9 us | 64.8 us | 79.0 us | 44.0 us | -0.2 | 2.38-2.41 |
| go-wasm | struct | 2020074 | 406 ns | 391 ns | 426 ns | 8.6 | - | 618 ns | 546 ns | 490 ns | 435 ns | 564 ns | 279 ns | -0.2 | 2.20-2.30 |
| go-wasm | memtest | 8 | 101.4 ms | 97.9 ms | 101.9 ms | 3.9 | - | 144.9 ms | 127.5 ms | 113.5 ms | 107.3 ms | 124.9 ms | 74.8 ms | -0.2 | 2.25-2.31 |
| go-wasm | primes | 6 | 130.8 ms | 128.1 ms | 141.9 ms | 10.5 | - | - | 204.0 ms | 218.1 ms | 143.4 ms | 159.8 ms | 101.2 ms | -0.2 | 3.04-3.20 |
| go-wasm | ackermann | 1389 | 492.0 us | 471.0 us | 529.9 us | 12.0 | - | 781.7 us | 656.8 us | 580.9 us | 536.9 us | 472.5 us | 482.2 us | -0.2 | 3.61-3.84 |
| go-wasm | ackermanniter | 2021 | 409.9 us | 382.7 us | 477.0 us | 23.0 | - | 589.6 us | 484.0 us | 449.9 us | 451.7 us | 538.7 us | 232.8 us | -0.1 | 3.29-3.52 |
| go-wasm | digitalroot | 138 | 5.6 ms | 5.4 ms | 7.9 ms | 45.1 | - | 9.0 ms | 7.8 ms | 9.8 ms | 6.6 ms | 7.7 ms | 6.5 ms | -0.5 | 3.24-4.59 |
| go-wasm | factorialiter | 978659 | 796 ns | 790 ns | 822 ns | 4.0 | - | 1.4 us | 1.1 us | 887 ns | 863 ns | 1.0 us | 546 ns | -0.2 | 4.11-4.22 |
| go-wasm | factorialrec | 714170 | 1.3 us | 1.2 us | 1.5 us | 24.9 | - | 2.9 us | 2.0 us | 2.1 us | 1.4 us | 1.7 us | 1.4 us | -0.2 | 3.86-4.02 |
| go-wasm | structs | 756 | 812.2 us | 760.1 us | 1.6 ms | 97.5 | - | 3.6 ms | 2.3 ms | 1.3 ms | 1.2 ms | 1.7 ms | 664.3 us | -0.3 | 4.12-4.58 |
| go-wasm | structserialize | 2157362 | 371 ns | 338 ns | 386 ns | 12.8 | - | 612 ns | 509 ns | 395 ns | 397 ns | 441 ns | 274 ns | -0.2 | 4.02-4.49 |
| tinygo-wasm | count | 1178 | 659.8 us | 642.8 us | 687.5 us | 6.8 | - | 960.2 us | 770.3 us | 738.0 us | 696.4 us | 883.3 us | 409.3 us | -0.0 | 3.43-3.56 |
| tinygo-wasm | fib | 1648 | 508.1 us | 488.1 us | 511.4 us | 4.6 | - | 730.0 us | 573.6 us | 542.0 us | 528.0 us | 514.5 us | 496.5 us | +0.0 | 3.23-3.34 |
| tinygo-wasm | fibiter | 76806170 | 11 ns | 11 ns | 11 ns | 4.7 | - | 14 ns | 13 ns | 12 ns | 11 ns | 14 ns | 7.22 ns | -0.0 | 2.89-3.06 |
| tinygo-wasm | array | 33334 | 22.0 us | 20.9 us | 24.0 us | 14.3 | - | 36.4 us | 27.0 us | 26.1 us | 23.4 us | 28.3 us | 15.9 us | -0.1 | 2.81-2.89 |
| tinygo-wasm | struct | 7237147 | 110 ns | 110 ns | 119 ns | 8.4 | - | 167 ns | 134 ns | 128 ns | 117 ns | 143 ns | 70 ns | -0.1 | 2.76-2.78 |
| tinygo-wasm | memtest | 20 | 35.7 ms | 33.2 ms | 38.3 ms | 14.3 | - | 63.7 ms | 85.3 ms | 51.0 ms | 37.7 ms | 59.5 ms | 30.2 ms | -0.0 | 2.99-2.99 |
| tinygo-wasm | primes | 7 | 110.0 ms | 99.3 ms | 114.0 ms | 13.4 | - | - | 139.3 ms | 114.1 ms | 116.0 ms | 129.9 ms | 96.8 ms | -0.0 | 3.20-3.22 |
| tinygo-wasm | ackermann | 8294 | 93.5 us | 92.8 us | 94.3 us | 1.7 | - | 122.2 us | 115.8 us | 101.2 us | 99.0 us | 92.8 us | 94.3 us | -0.0 | 3.07-3.25 |
| tinygo-wasm | ackermanniter | 7291 | 119.9 us | 117.1 us | 127.2 us | 8.5 | - | 175.6 us | 146.9 us | 147.5 us | 127.8 us | 206.3 us | 81.6 us | -0.0 | 3.28-3.33 |
| tinygo-wasm | digitalroot | 189 | 4.3 ms | 4.2 ms | 4.6 ms | 11.1 | - | 5.9 ms | 4.7 ms | 4.4 ms | 4.6 ms | 6.0 ms | 2.0 ms | -0.1 | 4.08-4.15 |
| tinygo-wasm | factorialiter | 2628641 | 347 ns | 296 ns | 549 ns | 72.6 | - | 727 ns | 609 ns | 535 ns | 398 ns | 865 ns | 277 ns | -0.2 | 4.06-5.96 |
| tinygo-wasm | factorialrec | 1240338 | 618 ns | 493 ns | 668 ns | 28.3 | - | 1.8 us | 1.1 us | 926 ns | 717 ns | 1.0 us | 436 ns | -0.0 | 9.72-10.06 |
| tinygo-wasm | structs | 807 | 642.3 us | 336.3 us | 751.7 us | 64.7 | - | 736.4 us | 519.0 us | 553.2 us | 754.7 us | 467.1 us | 308.5 us | -0.1 | 12.60-14.08 |
| tinygo-wasm | structserialize | 103783837 | 8.56 ns | 7.53 ns | 9.43 ns | 22.2 | - | 14 ns | 9.98 ns | 11 ns | 9.09 ns | 9.23 ns | 8.54 ns | -0.0 | 12.82-13.50 |
| tinygo-wasm/turbofan | count | 378 | 589.9 us | 501.1 us | 977.0 us | 80.7 | - | 5.8 ms | 4.2 ms | 1.4 ms | 1.5 ms | 456.6 us | 484.1 us | -14.7 | 11.72-11.95 |
| tinygo-wasm/turbofan | fib | 1609 | 393.8 us | 362.2 us | 410.1 us | 12.2 | - | 1.5 ms | 769.0 us | 571.1 us | 524.1 us | 307.2 us | 336.6 us | -3.2 | 10.84-10.93 |
| tinygo-wasm/turbofan | fibiter | 74714186 | 7.66 ns | 7.49 ns | 7.93 ns | 5.7 | - | 30 ns | 20 ns | 14 ns | 10 ns | 7.25 ns | 8.22 ns | -3.1 | 10.15-10.42 |
| tinygo-wasm/turbofan | array | 39209 | 16.6 us | 16.4 us | 16.7 us | 1.4 | - | 69.6 us | 40.3 us | 26.7 us | 21.7 us | 16.0 us | 15.7 us | -2.7 | 10.07-10.33 |
| tinygo-wasm/turbofan | struct | 7827585 | 85 ns | 77 ns | 120 ns | 51.3 | - | 420 ns | 215 ns | 131 ns | 124 ns | 91 ns | 77 ns | -3.2 | 9.63-10.62 |
| tinygo-wasm/turbofan | memtest | 24 | 24.0 ms | 23.6 ms | 24.3 ms | 3.0 | - | 77.7 ms | 59.8 ms | 41.1 ms | 30.6 ms | 24.8 ms | 20.9 ms | -3.2 | 9.25-9.79 |
| tinygo-wasm/turbofan | primes | 8 | 78.2 ms | 72.8 ms | 85.2 ms | 15.8 | - | 296.6 ms | 182.0 ms | 135.1 ms | 100.3 ms | 82.2 ms | 76.9 ms | -3.6 | 8.49-8.53 |
| tinygo-wasm/turbofan | ackermann | 9841 | 63.3 us | 62.5 us | 63.5 us | 1.6 | - | 219.5 us | 159.2 us | 108.4 us | 82.0 us | 61.2 us | 61.0 us | -2.6 | 7.44-7.82 |
| tinygo-wasm/turbofan | ackermanniter | 9269 | 72.8 us | 72.6 us | 73.9 us | 1.8 | - | 239.2 us | 145.1 us | 115.8 us | 92.5 us | 72.7 us | 70.8 us | -2.7 | 6.28-6.65 |
| tinygo-wasm/turbofan | digitalroot | 304 | 2.1 ms | 2.0 ms | 2.3 ms | 13.0 | - | 8.6 ms | 4.5 ms | 3.3 ms | 2.7 ms | 2.1 ms | 2.0 ms | -3.0 | 6.20-6.47 |
| tinygo-wasm/turbofan | factorialiter | 4615196 | 136 ns | 128 ns | 151 ns | 16.9 | - | 566 ns | 328 ns | 241 ns | 174 ns | 133 ns | 132 ns | -2.9 | 5.38-5.58 |
| tinygo-wasm/turbofan | factorialrec | 3883731 | 152 ns | 147 ns | 155 ns | 5.4 | - | 584 ns | 357 ns | 277 ns | 200 ns | 145 ns | 152 ns | -2.7 | 5.78-6.03 |
| tinygo-wasm/turbofan | structs | 2664 | 238.5 us | 231.3 us | 248.7 us | 7.3 | - | 807.7 us | 463.1 us | 354.9 us | 302.9 us | 226.1 us | 245.0 us | -2.8 | 5.20-5.77 |
| tinygo-wasm/turbofan | structserialize | 98612726 | 6.48 ns | 6.38 ns | 6.83 ns | 7.0 | - | 18 ns | 14 ns | 9.29 ns | 8.11 ns | 6.33 ns | 6.63 ns | -2.3 | 4.23-4.42 |
| lua-wasm | count | 24 | 36.2 ms | 35.8 ms | 37.0 ms | 3.3 | - | 59.7 ms | 43.9 ms | 44.3 ms | 37.9 ms | 36.4 ms | 37.3 ms | -0.1 | 3.59-3.88 |
| lua-wasm | fib | 45 | 19.3 ms | 18.0 ms | 19.8 ms | 9.5 | - | 29.5 ms | 25.2 ms | 21.0 ms | 20.1 ms | 20.7 ms | 21.8 ms | -0.1 | 3.42-3.59 |
| lua-wasm | fibiter | 719230 | 1.2 us | 1.1 us | 1.2 us | 12.2 | - | 1.8 us | 1.9 us | 1.6 us | 1.3 us | 1.1 us | 1.1 us | -0.1 | 3.68-3.97 |
| lua-wasm | array | 562 | 1.4 ms | 1.3 ms | 1.5 ms | 10.0 | - | 2.5 ms | 2.2 ms | 1.8 ms | 1.5 ms | 1.4 ms | 1.3 ms | -0.1 | 4.71-4.95 |
| lua-wasm | struct | 99745 | 8.1 us | 7.8 us | 8.8 us | 11.8 | - | 14.0 us | 11.3 us | 8.9 us | 8.7 us | 8.7 us | 8.4 us | -0.1 | 5.83-6.08 |
| lua-wasm | memtest | 1 | 1568.6 ms | 1476.7 ms | 1781.0 ms | 19.4 | - | - | - | - | 1658.6 ms | 1445.0 ms | 1488.0 ms | -2.6 | 6.06-6.32 |
| lua-wasm | primes | 1 | 1170.0 ms | 1145.4 ms | 1250.1 ms | 9.0 | - | - | - | - | 1241.8 ms | 897.6 ms | 923.4 ms | -6.4 | 4.81-5.23 |
| lua-wasm | ackermann | 224 | 3.7 ms | 3.4 ms | 4.1 ms | 18.7 | - | 5.5 ms | 4.8 ms | 4.6 ms | 3.9 ms | 3.4 ms | 3.4 ms | -0.1 | 4.35-4.38 |
| lua-wasm | ackermanniter | 143 | 5.5 ms | 5.2 ms | 5.6 ms | 7.5 | - | 7.1 ms | 6.6 ms | 6.5 ms | 5.8 ms | 5.4 ms | 5.4 ms | -0.1 | 4.75-5.25 |
| lua-wasm | digitalroot | 7 | 128.1 ms | 107.5 ms | 147.6 ms | 31.3 | - | - | 176.6 ms | 123.4 ms | 135.7 ms | 116.7 ms | 114.3 ms | -0.1 | 4.94-5.19 |
| lua-wasm | factorialiter | 90425 | 8.9 us | 8.7 us | 9.1 us | 3.9 | - | 16.9 us | 12.6 us | 12.4 us | 9.4 us | 9.9 us | 9.0 us | -0.1 | 4.53-4.75 |
| lua-wasm | factorialrec | 36433 | 20.9 us | 20.7 us | 22.7 us | 9.6 | - | 31.7 us | 25.5 us | 25.1 us | 22.7 us | 22.0 us | 21.1 us | -0.1 | 4.20-4.27 |
| lua-wasm | structs | 62 | 13.9 ms | 13.2 ms | 15.7 ms | 18.4 | - | 21.7 ms | 16.7 ms | 15.0 ms | 14.9 ms | 13.3 ms | 11.7 ms | -0.8 | 4.26-4.37 |
| lua-wasm | structserialize | 59064 | 13.5 us | 12.8 us | 15.3 us | 18.6 | - | 21.6 us | 18.4 us | 18.1 us | 14.8 us | 13.9 us | 12.1 us | -0.1 | 3.84-3.91 |
| lua-wasm/turbofan | count | 27 | 22.6 ms | 20.0 ms | 24.3 ms | 18.9 | - | 113.5 ms | 67.7 ms | 43.5 ms | 32.0 ms | 20.7 ms | 22.2 ms | -2.1 | 3.40-3.53 |
| lua-wasm/turbofan | fib | 49 | 12.7 ms | 11.9 ms | 13.2 ms | 10.3 | - | 58.1 ms | 38.9 ms | 23.7 ms | 18.4 ms | 16.3 ms | 19.0 ms | -2.0 | 3.52-3.57 |
| lua-wasm/turbofan | fibiter | 726345 | 810 ns | 718 ns | 861 ns | 17.7 | - | 5.4 us | 2.7 us | 1.7 us | 1.4 us | 743 ns | 1.0 us | -2.5 | 4.01-5.78 |
| lua-wasm/turbofan | array | 338 | 1.1 ms | 1.0 ms | 1.1 ms | 11.0 | - | 11.0 ms | 6.0 ms | 3.5 ms | 2.2 ms | 1.0 ms | 937.2 us | -4.3 | 6.09-6.47 |
| lua-wasm/turbofan | struct | 78050 | 7.4 us | 7.2 us | 9.1 us | 25.8 | - | 34.5 us | 27.0 us | 16.3 us | 11.6 us | 6.9 us | 7.2 us | -2.1 | 5.30-5.42 |
| lua-wasm/turbofan | memtest | 1 | 1068.0 ms | 944.9 ms | 1242.5 ms | 27.9 | - | - | - | - | 1475.8 ms | 934.1 ms | 958.1 ms | -5.4 | 6.59-6.64 |
| lua-wasm/turbofan | primes | 1 | 929.2 ms | 893.9 ms | 947.5 ms | 5.8 | - | - | - | - | 1343.2 ms | 888.8 ms | 799.2 ms | -11.1 | 6.30-6.68 |
| lua-wasm/turbofan | ackermann | 128 | 2.6 ms | 2.4 ms | 2.9 ms | 15.8 | - | 19.2 ms | 13.0 ms | 6.4 ms | 6.0 ms | 2.3 ms | 2.3 ms | -4.4 | 5.56-5.78 |
| lua-wasm/turbofan | ackermanniter | 150 | 3.4 ms | 3.4 ms | 3.6 ms | 6.2 | - | 25.3 ms | 13.2 ms | 8.6 ms | 5.4 ms | 3.4 ms | 3.3 ms | -3.2 | 4.76-5.00 |
| lua-wasm/turbofan | digitalroot | 8 | 73.1 ms | 67.6 ms | 80.6 ms | 17.8 | - | 381.2 ms | 214.1 ms | 141.8 ms | 108.0 ms | 74.4 ms | 71.8 ms | -2.1 | 3.96-4.41 |
| lua-wasm/turbofan | factorialiter | 85044 | 6.2 us | 6.1 us | 7.2 us | 18.3 | - | 32.5 us | 19.9 us | 14.4 us | 9.7 us | 6.7 us | 6.7 us | -2.1 | 3.53-3.57 |
| lua-wasm/turbofan | factorialrec | 41888 | 13.9 us | 13.2 us | 14.5 us | 9.0 | - | 67.3 us | 39.5 us | 26.6 us | 20.6 us | 13.4 us | 12.6 us | -2.1 | 3.10-3.11 |
| lua-wasm/turbofan | structs | 39 | 12.1 ms | 11.2 ms | 12.6 ms | 12.2 | - | 136.2 ms | 43.0 ms | 31.5 ms | 20.6 ms | 14.8 ms | 15.8 ms | -4.6 | 2.94-2.95 |
| lua-wasm/turbofan | structserialize | 65340 | 8.4 us | 8.1 us | 8.6 us | 6.3 | - | 44.0 us | 24.9 us | 17.6 us | 12.4 us | 9.5 us | 9.7 us | -2.3 | 3.09-3.27 |
| cx-llvm-wasm | count | 955 | 729.4 us est | 723.8 us | 826.1 us | 14.0 | - | 1.1 ms | 892.9 us | 860.4 us | 790.1 us | - | - | - | 3.14-3.21 |
| cx-llvm-wasm | fibiter | 40080553 | 16 ns est | 15 ns | 16 ns | 3.7 | - | 23 ns | 19 ns | 17 ns | 16 ns | - | - | - | 3.02-3.19 |
| cx-llvm-wasm | array | 47644 | 14.0 us est | 13.8 us | 15.2 us | 9.9 | - | 20.0 us | 15.9 us | 15.4 us | 15.1 us | - | - | - | 2.86-2.94 |
| cx-llvm-wasm | struct | 4419662 | 159 ns est | 154 ns | 164 ns | 6.7 | - | 214 ns | 188 ns | 178 ns | 166 ns | - | - | - | 2.80-2.98 |
| cx-llvm-wasm | memtest | 21 | 32.8 ms est | 32.3 ms | 33.3 ms | 3.1 | - | 52.9 ms | 36.4 ms | 34.3 ms | 34.3 ms | - | - | - | 2.75-2.90 |
| cx-llvm-wasm | primes | 9 | 81.3 ms est | 78.2 ms | 87.4 ms | 11.2 | - | 116.4 ms | 123.4 ms | 94.7 ms | 86.3 ms | - | - | - | 2.71-2.77 |
| cx-llvm-wasm | ackermanniter | 6265 | 143.9 us est | 105.0 us | 167.0 us | 43.1 | - | 160.9 us | 145.2 us | 119.7 us | 143.4 us | - | - | - | 2.75-2.93 |
| cx-llvm-wasm | digitalroot | 103 | 6.0 ms est | 5.8 ms | 6.1 ms | 6.1 | - | 9.2 ms | 7.1 ms | 6.4 ms | 6.2 ms | - | - | - | 2.78-2.94 |
| cx-llvm-wasm | factorialiter | 1000003 | 486 ns est | 474 ns | 529 ns | 11.3 | - | 867 ns | 663 ns | 543 ns | 529 ns | - | - | - | 2.64-2.83 |
| cx-llvm-wasm | structs | 1574 | 403.8 us est | 398.7 us | 476.7 us | 19.3 | - | 652.6 us | 502.8 us | 440.7 us | 440.5 us | - | - | - | 2.57-2.76 |
| cx-llvm-wasm | structserialize | 91508733 | 7.38 ns est | 7.11 ns | 9.28 ns | 29.5 | - | 12 ns | 12 ns | 9.60 ns | 8.03 ns | - | - | - | 2.41-2.45 |
| cx-llvm-wasm/turbofan | count | 2262 | 352.1 us est | 346.1 us | 359.2 us | 3.7 | - | 548.1 us | 435.4 us | 393.6 us | 376.2 us | - | - | - | 2.72-2.87 |
| cx-llvm-wasm/turbofan | fibiter | 123329253 | 6.74 ns est | 6.53 ns | 6.83 ns | 4.5 | - | 11 ns | 8.35 ns | 7.45 ns | 7.13 ns | - | - | - | 2.48-2.92 |
| cx-llvm-wasm/turbofan | array | 100003 | 7.8 us est | 7.6 us | 8.1 us | 6.3 | - | 11.6 us | 10.0 us | 8.6 us | 8.3 us | - | - | - | 2.70-2.85 |
| cx-llvm-wasm/turbofan | struct | 9534453 | 81 ns est | 81 ns | 84 ns | 3.6 | - | 125 ns | 106 ns | 92 ns | 88 ns | - | - | - | 2.60-2.74 |
| cx-llvm-wasm/turbofan | memtest | 40 | 18.1 ms est | 17.9 ms | 19.8 ms | 10.7 | - | 31.1 ms | 22.8 ms | 22.9 ms | 19.8 ms | - | - | - | 2.47-2.67 |
| cx-llvm-wasm/turbofan | primes | 12 | 65.7 ms est | 64.4 ms | 89.7 ms | 38.5 | - | 126.9 ms | 85.6 ms | 75.5 ms | 75.1 ms | - | - | - | 2.38-2.50 |
| cx-llvm-wasm/turbofan | ackermanniter | 13101 | 62.0 us est | 61.3 us | 63.0 us | 2.7 | - | 94.8 us | 77.4 us | 71.1 us | 66.3 us | - | - | - | 2.16-2.23 |
| cx-llvm-wasm/turbofan | digitalroot | 420 | 2.0 ms est | 1.9 ms | 2.1 ms | 10.3 | - | 4.1 ms | 2.6 ms | 2.2 ms | 2.2 ms | - | - | - | 2.28-2.50 |
| cx-llvm-wasm/turbofan | factorialiter | 6548318 | 118 ns est | 114 ns | 119 ns | 4.4 | - | 180 ns | 148 ns | 136 ns | 125 ns | - | - | - | 3.77-4.27 |
| cx-llvm-wasm/turbofan | structs | 3334 | 228.4 us est | 224.3 us | 233.1 us | 3.8 | - | 350.1 us | 289.1 us | 252.5 us | 244.6 us | - | - | - | 3.49-3.70 |
| cx-llvm-wasm/turbofan | structserialize | 126356451 | 6.45 ns est | 6.15 ns | 6.65 ns | 7.8 | - | 11 ns | 8.52 ns | 7.95 ns | 6.88 ns | - | - | - | 2.98-3.07 |
| cx-wasm | count | 1 | 427.3 ms est | 398.2 ms | 462.0 ms | 14.9 | - | - | - | - | 765.5 ms | - | - | - | 3.16-3.30 |
| cx-wasm | fibiter | 48631 | 12.5 us est | 12.1 us | 13.3 us | 9.4 | - | 48.8 us | 32.1 us | 23.6 us | 19.5 us | - | - | - | 2.79-3.03 |
| cx-wasm | array | 37 | 22.4 ms est | 19.8 ms | 24.5 ms | 20.8 | - | 76.4 ms | 47.0 ms | 34.9 ms | 31.1 ms | - | - | - | 2.74-3.34 |
| cx-wasm | struct | 9841 | 53.3 us est | 49.3 us | 59.8 us | 19.7 | - | 261.4 us | 171.4 us | 117.8 us | 88.4 us | - | - | - | 3.62-3.85 |
| cx-wasm | ackermanniter | 13 | 39.5 ms est | 35.5 ms | 44.2 ms | 22.2 | - | 303.7 ms | 119.3 ms | 82.3 ms | 65.8 ms | - | - | - | 3.28-3.30 |
| cx-wasm | digitalroot | 1 | 630.4 ms est | 601.4 ms | 664.0 ms | 9.9 | - | - | - | - | 969.3 ms | - | - | - | 3.09-3.41 |
| cx-wasm | factorialiter | 6835 | 102.5 us est | 100.3 us | 105.4 us | 4.9 | - | 377.2 us | 238.0 us | 197.5 us | 152.6 us | - | - | - | 3.03-3.40 |
| cx-wasm | structs | 5 | 100.1 ms est | 93.9 ms | 101.2 ms | 7.4 | - | - | 391.4 ms | 257.9 ms | 165.7 ms | - | - | - | 2.87-2.96 |
| cx-wasm | structserialize | 5678 | 70.2 us est | 64.3 us | 78.6 us | 20.3 | - | 478.1 us | 275.9 us | 184.0 us | 129.8 us | - | - | - | 3.14-3.20 |
| go-wasm/turbofan | count | 364 | 6.5 ms | 6.4 ms | 6.6 ms | 2.2 | - | 30.3 ms | 19.0 ms | 11.9 ms | 9.2 ms | 6.2 ms | 6.6 ms | -2.6 | 4.73-5.04 |
| go-wasm/turbofan | fib | 1055 | 2.2 ms | 2.2 ms | 2.9 ms | 35.3 | - | 10.7 ms | 6.9 ms | 4.2 ms | 3.3 ms | 2.7 ms | 2.9 ms | -2.8 | 3.83-4.27 |
| go-wasm/turbofan | fibiter | 28812928 | 75 ns | 71 ns | 90 ns | 25.4 | - | 396 ns | 217 ns | 146 ns | 115 ns | 69 ns | 73 ns | -2.9 | 3.51-4.17 |
| go-wasm/turbofan | array | 49027 | 48.6 us | 43.3 us | 53.2 us | 20.4 | - | 163.4 us | 99.2 us | 68.6 us | 66.3 us | 40.8 us | 41.6 us | -2.4 | 6.12-6.26 |
| go-wasm/turbofan | struct | 9460273 | 276 ns | 272 ns | 284 ns | 4.5 | - | 893 ns | 692 ns | 596 ns | 348 ns | 265 ns | 264 ns | -1.4 | 3.87-4.21 |
| go-wasm/turbofan | memtest | 40 | 66.9 ms | 66.6 ms | 67.8 ms | 1.8 | - | 217.0 ms | 137.5 ms | 100.9 ms | 83.7 ms | 67.5 ms | 67.1 ms | -1.4 | 3.66-4.60 |
| go-wasm/turbofan | primes | 36 | 104.8 ms | 93.4 ms | 109.5 ms | 15.4 | - | 312.5 ms | 194.3 ms | 152.0 ms | 122.0 ms | 104.3 ms | 104.3 ms | -1.1 | 2.42-2.82 |
| go-wasm/turbofan | ackermann | 4747 | 524.4 us | 510.8 us | 532.4 us | 4.1 | - | 1.9 ms | 1.2 ms | 862.0 us | 696.6 us | 487.6 us | 474.9 us | -1.6 | 2.85-3.02 |
| go-wasm/turbofan | ackermanniter | 11855 | 223.4 us | 221.1 us | 227.1 us | 2.7 | - | 700.9 us | 448.0 us | 332.4 us | 281.3 us | 221.6 us | 214.6 us | -1.6 | 3.39-4.07 |
| go-wasm/turbofan | digitalroot | 862 | 3.7 ms | 3.7 ms | 4.7 ms | 25.3 | - | 10.4 ms | 7.9 ms | 6.3 ms | 4.9 ms | 3.7 ms | 3.7 ms | -1.0 | 2.21-2.52 |
| go-wasm/turbofan | factorialiter | 6132923 | 544 ns | 536 ns | 573 ns | 6.7 | - | 1.4 us | 989 ns | 768 ns | 659 ns | 547 ns | 538 ns | -1.2 | 2.18-2.67 |
| go-wasm/turbofan | factorialrec | 2391484 | 1.2 us | 1.1 us | 1.4 us | 25.7 | - | 4.5 us | 2.9 us | 2.0 us | 1.6 us | 1.1 us | 1.1 us | -2.1 | 1.96-2.71 |
| go-wasm/turbofan | structs | 4683 | 493.5 us | 485.8 us | 506.8 us | 4.2 | - | 2.2 ms | 1.3 ms | 869.2 us | 690.2 us | 490.4 us | 510.1 us | -2.3 | 5.12-5.31 |
| go-wasm/turbofan | structserialize | 7174453 | 336 ns | 316 ns | 406 ns | 26.6 | - | 1.3 us | 846 ns | 522 ns | 489 ns | 296 ns | 292 ns | -2.6 | 7.14-10.39 |

## Notes

* c-wasm/turbofan: start up 117.055695ms, runs capped at 1.5s, under 20x start up
* go-wasm: start up 111.571412ms, runs capped at 1.5s, under 20x start up
* tinygo-wasm: start up 86.809287ms, runs capped at 1.5s, under 20x start up
* tinygo-wasm/turbofan: start up 411.56035ms, runs capped at 1.5s, under 20x start up
* lua-wasm: start up 83.78349ms, runs capped at 1.5s, under 20x start up
* lua-wasm/turbofan: start up 503.418848ms, runs capped at 1.5s, under 20x start up
* cx-llvm-wasm/turbofan: start up 107.194913ms, runs capped at 1.5s, under 20x start up
* cx-wasm: start up 676.374309ms, runs capped at 1.5s, under 20x start up
* go-wasm/turbofan: start up 2.124012312s, runs capped at 6s, under 20x start up

## Empty program

| form | layout | start to exit | start to S |
|---|---|---:|---:|
| c-wasm | a | 73.1 ms | 66.5 ms |
| c-wasm/turbofan | a | 117.1 ms | 110.9 ms |
| cx-llvm-wasm | a | 62.7 ms | - |
| cx-llvm-wasm/turbofan | a | 107.2 ms | - |
| cx-wasm | a | 676.4 ms | - |
| go-wasm | a | 111.6 ms | 102.2 ms |
| go-wasm/turbofan | a | 2124.0 ms | 1995.7 ms |
| lua-wasm | a | 83.8 ms | 71.5 ms |
| lua-wasm/turbofan | a | 503.4 ms | 481.2 ms |
| tinygo-wasm | a | 86.8 ms | 80.5 ms |
| tinygo-wasm/turbofan | a | 411.6 ms | 399.3 ms |
