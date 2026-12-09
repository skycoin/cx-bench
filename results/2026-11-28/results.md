# cx-bench native results, 2026-11-28

Superseded by [2026-12-08](../2026-12-08/notes.md). These numbers are kept as a dated record.

Machine: Intel Core i7-3770S, 8 logical CPUs, 16 GB RAM, Linux 7.2, with a desktop session and other builds beside the benchmarks (the load average of each run is in the tables). Tools: clang 23.1.4, Go 1.27.3, TinyGo 0.45.0-dev (LLVM 23.1.5), Lua 5.4.9 and 5.5.1, LuaJIT 2.1.1792588164, gopher-lua 1.1.2, Python 3.14.8, node 26.12.1, skycoin-cx 5a06258e.

Harness: linux/amd64, 8 logical CPUs, started 2026-11-28T16:50:14Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-11-28T18:26:21Z.

Time per round is the time of the two passes over two times the size, from the phase markers. A form without markers (the CX forms) has it from the whole run less its empty program, marked est. A difference to C counts (sig yes) only when it is larger than the run to run spread and the placement delta of both forms. A form under a tenth of C on a benchmark is marked precomputed: its compiler worked out the result at build time and removed the work, and the best of table leaves it out.

![best of chart](chart.png)

## Best of each language, per benchmark

| benchmark | best CX | x C | best Lua | x C | best Go | x C | C | sig CX vs C |
|---|---|---:|---|---:|---|---:|---:|---|
| count | cx-llvm 341.3 us est | 0.72 | luajit 1.8 ms | 3.73 | tinygo 455.0 us | 0.96 | 474.2 us | yes |
| fib | not run | - | luajit 1.0 ms | 3.13 | go 477.9 us | 1.49 | 320.9 us | - |
| fibiter | cx-llvm 7.01 ns est | 1.17 | luajit 64 ns | 10.80 | tinygo 6.00 ns | 1.01 | 5.97 ns | yes |
| array | cx-llvm 8.0 us est | 0.51 | luajit 16.3 us | 1.04 | tinygo 15.5 us | 0.99 | 15.7 us | yes |
| struct | cx-llvm 26 ns est | 1.03 | luajit 342 ns | 13.47 | tinygo 25 ns | 0.98 | 25 ns | no |
| memtest | cx-llvm 9.8 ms est | 1.00 | luajit 37.8 ms | 3.85 | tinygo 9.8 ms | 1.00 | 9.8 ms | no |
| primes | cx-llvm 64.7 ms est | 0.97 | luajit 119.8 ms | 1.80 | tinygo 62.4 ms | 0.94 | 66.5 ms | no |
| ackermann | not run | - | luajit 143.7 us | 3.29 | go 225.4 us | 5.16 | 43.7 us | - |
| ackermanniter | cx-llvm 55.7 us est | 1.09 | luajit 229.3 us | 4.48 | tinygo 49.2 us | 0.96 | 51.2 us | yes |
| digitalroot | cx-llvm 1.3 ms est | 1.04 | luajit 10.3 ms | 8.22 | tinygo 1.2 ms | 0.97 | 1.3 ms | no |
| factorialiter | cx-llvm 119 ns est | 1.16 | luajit 1.6 us | 15.68 | tinygo 126 ns | 1.23 | 103 ns | yes |
| factorialrec | not run | - | luajit 2.7 us | 18.12 | go 331 ns | 2.25 | 147 ns | - |
| structs | cx-llvm 141.0 us est | 0.83 | luajit 350.4 us | 2.07 | tinygo 175.9 us | 1.04 | 169.3 us | yes |
| structserialize | cx-llvm 5.01 ns est | 1.27 | luajit 354 ns | 89.55 | tinygo 4.97 ns | 1.26 | 3.95 ns | yes |

## Phases of the best forms

Load is process start to S, Loop 1 and Loop 2 the two identical passes, Finish from 2 to exit. Percent of the whole run.

| benchmark | language | form | size | Load | Loop 1 | Loop 2 | Finish | Load % | Loop 1 % | Loop 2 % | Finish % | spread % | placement % | load avg |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| count | CX | cx-llvm | 831 | 778.0 us est | 282.7 ms | 282.7 ms | in Load | 0.1 | 49.9 | 49.9 | - | 1.7 | 4.9 | 2.33-2.39 |
| count | Lua | luajit | 150 | 1.2 ms | 268.5 ms | 266.3 ms | 383.3 us | 0.2 | 50.0 | 49.6 | 0.1 | 5.0 | - | 6.33-6.33 |
| count | Go | tinygo | 493 | 493.8 us | 225.2 ms | 240.1 ms | 194.0 us | 0.1 | 48.3 | 51.5 | 0.0 | 18.6 | 4.0 | 3.84-3.86 |
| count | C | c | 616 | 566.1 us | 291.8 ms | 288.1 ms | 259.0 us | 0.1 | 50.2 | 49.6 | 0.0 | 10.3 | 5.3 | 4.62-4.85 |
| fib | Lua | luajit | 304 | 1.4 ms | 308.8 ms | 301.9 ms | 471.3 us | 0.2 | 50.4 | 49.3 | 0.1 | 17.5 | - | 5.90-5.90 |
| fib | Go | go | 550 | 1.5 ms | 267.5 ms | 266.2 ms | 404.5 us | 0.3 | 49.9 | 49.7 | 0.1 | 14.6 | 4.0 | 2.77-2.83 |
| fib | C | c | 828 | 579.6 us | 273.4 ms | 264.3 ms | 241.9 us | 0.1 | 50.8 | 49.1 | 0.0 | 6.8 | 0.7 | 4.41-4.41 |
| fibiter | CX | cx-llvm | 33333334 | 778.0 us est | 234.5 ms | 234.5 ms | in Load | 0.2 | 49.9 | 49.9 | - | 8.6 | 0.3 | 2.52-2.52 |
| fibiter | Lua | luajit | 4451262 | 1.3 ms | 290.6 ms | 286.8 ms | 394.3 us | 0.2 | 50.2 | 49.5 | 0.1 | 12.6 | - | 5.90-6.15 |
| fibiter | Go | tinygo | 49198245 | 497.4 us | 300.1 ms | 290.5 ms | 151.4 us | 0.1 | 50.8 | 49.1 | 0.0 | 7.6 | 0.4 | 5.99-6.25 |
| fibiter | C | c | 47686526 | 543.8 us | 286.8 ms | 282.8 ms | 252.3 us | 0.1 | 50.3 | 49.6 | 0.0 | 5.8 | 1.0 | 4.19-4.19 |
| array | CX | cx-llvm | 33334 | 778.0 us est | 266.2 ms | 266.2 ms | in Load | 0.1 | 49.9 | 49.9 | - | 4.7 | 1.6 | 2.56-2.67 |
| array | Lua | luajit | 17931 | 1.3 ms | 299.8 ms | 292.1 ms | 384.7 us | 0.2 | 50.5 | 49.2 | 0.1 | 10.1 | - | 5.90-6.71 |
| array | Go | tinygo | 18290 | 526.9 us | 286.9 ms | 286.2 ms | 178.2 us | 0.1 | 50.0 | 49.9 | 0.0 | 5.2 | 3.3 | 5.67-5.67 |
| array | C | c | 18105 | 847.4 us | 284.8 ms | 286.6 ms | 214.2 us | 0.1 | 49.8 | 50.1 | 0.0 | 4.2 | 3.1 | 3.78-3.93 |
| struct | CX | cx-llvm | 9965527 | 778.0 us est | 259.3 ms | 259.3 ms | in Load | 0.1 | 49.9 | 49.9 | - | 6.0 | 2.9 | 2.67-2.78 |
| struct | Lua | luajit | 826468 | 1.3 ms | 284.2 ms | 283.7 ms | 498.2 us | 0.2 | 49.9 | 49.8 | 0.1 | 3.5 | - | 6.25-6.25 |
| struct | Go | tinygo | 10000003 | 556.3 us | 248.8 ms | 250.8 ms | 178.2 us | 0.1 | 49.7 | 50.1 | 0.0 | 7.4 | 5.4 | 5.50-5.50 |
| struct | C | c | 10000003 | 509.8 us | 249.9 ms | 248.3 ms | 231.6 us | 0.1 | 50.1 | 49.8 | 0.0 | 17.2 | 3.7 | 3.87-4.04 |
| memtest | CX | cx-llvm | 29 | 778.0 us est | 285.4 ms | 285.4 ms | in Load | 0.1 | 49.9 | 49.9 | - | 4.8 | 8.6 | 2.96-2.96 |
| memtest | Lua | luajit | 9 | 1.1 ms | 328.5 ms | 335.6 ms | 1.4 ms | 0.2 | 49.3 | 50.3 | 0.2 | 13.2 | - | 5.83-5.83 |
| memtest | Go | tinygo | 28 | 539.1 us | 285.2 ms | 278.5 ms | 541.3 us | 0.1 | 50.5 | 49.3 | 0.1 | 12.8 | 21.4 | 5.12-5.22 |
| memtest | C | c | 30 | 679.6 us | 300.0 ms | 296.9 ms | 493.4 us | 0.1 | 50.2 | 49.6 | 0.1 | 7.4 | 4.2 | 3.72-3.72 |
| primes | CX | cx-llvm | 4 | 778.0 us est | 253.1 ms | 253.1 ms | in Load | 0.2 | 49.9 | 49.9 | - | 10.6 | 4.3 | 2.73-2.88 |
| primes | Lua | luajit | 3 | 1.3 ms | 370.0 ms | 350.1 ms | 17.9 ms | 0.2 | 50.0 | 47.4 | 2.4 | 5.3 | - | 5.38-5.76 |
| primes | Go | tinygo | 4 | 569.7 us | 253.6 ms | 266.7 ms | 786.9 us | 0.1 | 48.6 | 51.1 | 0.2 | 27.8 | 1.8 | 5.27-5.73 |
| primes | C | c | 4 | 561.8 us | 264.8 ms | 278.2 ms | 931.5 us | 0.1 | 48.6 | 51.1 | 0.2 | 20.4 | 7.2 | 3.50-3.70 |
| ackermann | Lua | luajit | 2057 | 1.1 ms | 284.6 ms | 314.8 ms | 461.3 us | 0.2 | 47.4 | 52.4 | 0.1 | 9.0 | - | 5.11-5.11 |
| ackermann | Go | go | 1334 | 1.4 ms | 279.9 ms | 324.9 ms | 430.6 us | 0.2 | 46.1 | 53.6 | 0.1 | 20.6 | 0.8 | 3.27-3.81 |
| ackermann | C | c | 6710 | 585.2 us | 288.4 ms | 292.5 ms | 286.1 us | 0.1 | 49.6 | 50.3 | 0.0 | 4.7 | 3.3 | 3.66-3.81 |
| ackermanniter | CX | cx-llvm | 5048 | 778.0 us est | 281.9 ms | 281.9 ms | in Load | 0.1 | 49.9 | 49.9 | - | 6.6 | 1.4 | 3.47-3.47 |
| ackermanniter | Lua | luajit | 1294 | 1.3 ms | 305.0 ms | 294.8 ms | 426.2 us | 0.2 | 50.7 | 49.0 | 0.1 | 8.3 | - | 4.86-4.86 |
| ackermanniter | Go | tinygo | 6306 | 669.3 us | 315.8 ms | 303.8 ms | 272.1 us | 0.1 | 50.9 | 49.0 | 0.0 | 6.6 | 0.7 | 6.74-7.15 |
| ackermanniter | C | c | 5764 | 683.7 us | 300.5 ms | 295.3 ms | 265.4 us | 0.1 | 50.4 | 49.5 | 0.0 | 6.1 | 1.4 | 3.53-3.53 |
| digitalroot | CX | cx-llvm | 209 | 778.0 us est | 281.7 ms | 281.7 ms | in Load | 0.1 | 49.9 | 49.9 | - | 15.5 | 3.4 | 3.24-3.43 |
| digitalroot | Lua | luajit | 28 | 1.2 ms | 288.4 ms | 290.4 ms | 383.1 us | 0.2 | 49.7 | 50.0 | 0.1 | 3.6 | - | 4.71-4.71 |
| digitalroot | Go | tinygo | 219 | 604.7 us | 269.3 ms | 267.3 ms | 173.0 us | 0.1 | 50.1 | 49.7 | 0.0 | 14.7 | 5.2 | 6.44-7.37 |
| digitalroot | C | c | 233 | 671.0 us | 298.3 ms | 294.3 ms | 244.3 us | 0.1 | 50.3 | 49.6 | 0.0 | 5.6 | 1.4 | 3.38-3.38 |
| factorialiter | CX | cx-llvm | 2395141 | 778.0 us est | 284.9 ms | 284.9 ms | in Load | 0.1 | 49.9 | 49.9 | - | 2.3 | 2.2 | 3.14-3.14 |
| factorialiter | Lua | luajit | 172481 | 1.3 ms | 289.2 ms | 285.5 ms | 368.8 us | 0.2 | 50.2 | 49.5 | 0.1 | 14.7 | - | 4.44-4.65 |
| factorialiter | Go | tinygo | 2311461 | 789.2 us | 296.8 ms | 291.3 ms | 270.4 us | 0.1 | 50.4 | 49.4 | 0.0 | 6.9 | 0.9 | 7.26-7.26 |
| factorialiter | C | c | 2796424 | 689.6 us | 297.0 ms | 277.2 ms | 297.8 us | 0.1 | 51.6 | 48.2 | 0.1 | 11.3 | 1.1 | 3.17-3.17 |
| factorialrec | Lua | luajit | 100003 | 1.1 ms | 275.9 ms | 268.7 ms | 429.1 us | 0.2 | 50.5 | 49.2 | 0.1 | 7.9 | - | 4.44-4.49 |
| factorialrec | Go | go | 856013 | 1.5 ms | 280.1 ms | 293.1 ms | 404.7 us | 0.3 | 48.7 | 51.0 | 0.1 | 17.8 | 5.3 | 3.45-3.45 |
| factorialrec | C | c | 2551878 | 1.1 ms | 373.4 ms | 363.2 ms | 287.0 us | 0.2 | 50.6 | 49.2 | 0.0 | 12.9 | 20.6 | 3.24-4.34 |
| structs | CX | cx-llvm | 2086 | 778.0 us est | 296.9 ms | 296.9 ms | in Load | 0.1 | 49.9 | 49.9 | - | 8.8 | 3.2 | 2.96-3.05 |
| structs | Lua | luajit | 790 | 1.3 ms | 278.5 ms | 274.7 ms | 586.1 us | 0.2 | 50.2 | 49.5 | 0.1 | 1.3 | - | 4.45-4.49 |
| structs | Go | tinygo | 1653 | 529.1 us | 304.8 ms | 291.9 ms | 262.6 us | 0.1 | 51.0 | 48.9 | 0.0 | 13.6 | 1.4 | 6.22-6.22 |
| structs | C | c | 1551 | 945.7 us | 276.2 ms | 259.6 ms | 583.3 us | 0.2 | 51.4 | 48.3 | 0.1 | 12.5 | 6.5 | 4.23-6.14 |
| structserialize | CX | cx-llvm | 60793826 | 778.0 us est | 303.7 ms | 303.7 ms | in Load | 0.1 | 49.9 | 49.9 | - | 6.8 | 6.5 | 2.97-2.97 |
| structserialize | Lua | luajit | 869741 | 1.1 ms | 298.6 ms | 316.3 ms | 409.8 us | 0.2 | 48.4 | 51.3 | 0.1 | 8.3 | - | 4.89-4.89 |
| structserialize | Go | tinygo | 57882590 | 538.5 us | 291.1 ms | 285.1 ms | 186.5 us | 0.1 | 50.5 | 49.4 | 0.0 | 2.3 | 1.7 | 5.74-5.74 |
| structserialize | C | c | 77617125 | 1.1 ms | 307.3 ms | 296.5 ms | 662.8 us | 0.2 | 50.8 | 49.0 | 0.1 | 7.3 | 2.1 | 6.78-6.78 |

## Every form

Sweep is the whole run, start up included, per round at size/8, /4, /2 and the size: flat means the start up is amortized. Server is the time per round the program measured itself in server mode, first and third run of one process. Self is how far the program's own -time=us loop times are from the harness markers.

| form | benchmark | size | per round | min | max | spread % | placement % | sweep /8 | /4 | /2 | x1 | server 1st | 3rd | self % | load avg |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| c | count | 616 | 474.2 us | 443.7 us | 492.8 us | 10.3 | 5.3 | 443.2 us | 522.4 us | 446.8 us | 471.4 us | 451.2 us | 449.2 us | -0.0 | 4.62-4.85 |
| c | fib | 828 | 320.9 us | 318.9 us | 340.7 us | 6.8 | 0.7 | 315.9 us | 349.6 us | 335.4 us | 325.2 us | 337.5 us | 315.6 us | -0.0 | 4.41-4.41 |
| c | fibiter | 47686526 | 5.97 ns | 5.81 ns | 6.16 ns | 5.8 | 1.0 | 6.99 ns | 5.80 ns | 6.06 ns | 5.98 ns | 5.84 ns | 6.01 ns | -0.0 | 4.19-4.19 |
| c | array | 18105 | 15.7 us | 15.5 us | 16.1 us | 4.2 | 3.1 | 15.3 us | 16.0 us | 15.3 us | 15.8 us | 16.5 us | 15.7 us | -0.0 | 3.78-3.93 |
| c | struct | 10000003 | 25 ns | 23 ns | 27 ns | 17.2 | 3.7 | 25 ns | 23 ns | 26 ns | 25 ns | 25 ns | 24 ns | -0.0 | 3.87-4.04 |
| c | memtest | 30 | 9.8 ms | 9.6 ms | 10.3 ms | 7.4 | 4.2 | 11.0 ms | 9.6 ms | 9.8 ms | 10.0 ms | 10.0 ms | 9.3 ms | -0.0 | 3.72-3.72 |
| c | primes | 4 | 66.5 ms | 62.2 ms | 75.8 ms | 20.4 | 7.2 | - | 86.9 ms | 76.0 ms | 68.1 ms | 67.1 ms | 57.9 ms | -0.0 | 3.50-3.70 |
| c | ackermann | 6710 | 43.7 us | 42.0 us | 44.1 us | 4.7 | 3.3 | 42.6 us | 44.6 us | 46.9 us | 43.4 us | 40.3 us | 41.2 us | -0.0 | 3.66-3.81 |
| c | ackermanniter | 5764 | 51.2 us | 50.5 us | 53.6 us | 6.1 | 1.4 | 55.0 us | 50.1 us | 52.2 us | 51.8 us | 51.0 us | 56.4 us | -0.0 | 3.53-3.53 |
| c | digitalroot | 233 | 1.3 ms | 1.2 ms | 1.3 ms | 5.6 | 1.4 | 1.4 ms | 1.3 ms | 1.3 ms | 1.3 ms | 1.2 ms | 1.2 ms | -0.0 | 3.38-3.38 |
| c | factorialiter | 2796424 | 103 ns | 97 ns | 109 ns | 11.3 | 1.1 | 105 ns | 102 ns | 99 ns | 103 ns | 113 ns | 105 ns | -0.0 | 3.17-3.17 |
| c | factorialrec | 2551878 | 147 ns | 133 ns | 152 ns | 12.9 | 20.6 | 174 ns | 128 ns | 116 ns | 145 ns | 120 ns | 128 ns | -0.0 | 3.24-4.34 |
| c | structs | 1551 | 169.3 us | 161.7 us | 182.9 us | 12.5 | 6.5 | 184.6 us | 198.4 us | 174.4 us | 173.2 us | 180.4 us | 207.5 us | +0.0 | 4.23-6.14 |
| c | structserialize | 77617125 | 3.95 ns | 3.72 ns | 4.01 ns | 7.3 | 2.1 | 3.65 ns | 3.90 ns | 3.82 ns | 3.90 ns | 3.86 ns | 3.85 ns | -0.0 | 6.78-6.78 |
| luajit | count | 150 | 1.8 ms | 1.8 ms | 1.8 ms | 5.0 | - | 2.0 ms | 1.8 ms | 1.8 ms | 1.8 ms | 1.8 ms | 1.8 ms | -0.0 | 6.33-6.33 |
| luajit | fib | 304 | 1.0 ms | 928.9 us | 1.1 ms | 17.5 | - | 963.3 us | 895.1 us | 902.1 us | 1.0 ms | 889.2 us | 1.0 ms | -0.0 | 5.90-5.90 |
| luajit | fibiter | 4451262 | 64 ns | 61 ns | 69 ns | 12.6 | - | 82 ns | 64 ns | 61 ns | 65 ns | 64 ns | 64 ns | -0.0 | 5.90-6.15 |
| luajit | array | 17931 | 16.3 us | 15.9 us | 17.6 us | 10.1 | - | 16.8 us | 16.4 us | 16.6 us | 16.6 us | 17.1 us | 17.0 us | -0.0 | 5.90-6.71 |
| luajit | struct | 826468 | 342 ns | 339 ns | 351 ns | 3.5 | - | 325 ns | 364 ns | 336 ns | 345 ns | 360 ns | 347 ns | -0.0 | 6.25-6.25 |
| luajit | memtest | 9 | 37.8 ms | 34.0 ms | 39.0 ms | 13.2 | - | 42.1 ms | 43.5 ms | 38.3 ms | 37.0 ms | 37.5 ms | 35.0 ms | -0.9 | 5.83-5.83 |
| luajit | primes | 3 | 119.8 ms | 117.2 ms | 123.6 ms | 5.3 | - | - | - | 131.4 ms | 123.2 ms | 117.2 ms | 116.7 ms | -2.0 | 5.38-5.76 |
| luajit | ackermann | 2057 | 143.7 us | 139.6 us | 152.5 us | 9.0 | - | 146.4 us | 133.6 us | 133.8 us | 146.1 us | 133.2 us | 135.0 us | +0.0 | 5.11-5.11 |
| luajit | ackermanniter | 1294 | 229.3 us | 225.1 us | 244.1 us | 8.3 | - | 242.3 us | 235.6 us | 240.7 us | 232.4 us | 217.9 us | 220.5 us | -0.0 | 4.86-4.86 |
| luajit | digitalroot | 28 | 10.3 ms | 10.1 ms | 10.5 ms | 3.6 | - | 10.8 ms | 10.5 ms | 10.6 ms | 10.4 ms | 10.6 ms | 10.3 ms | -0.0 | 4.71-4.71 |
| luajit | factorialiter | 172481 | 1.6 us | 1.6 us | 1.8 us | 14.7 | - | 1.9 us | 1.8 us | 1.7 us | 1.7 us | 1.6 us | 1.6 us | -0.0 | 4.44-4.65 |
| luajit | factorialrec | 100003 | 2.7 us | 2.6 us | 2.8 us | 7.9 | - | 2.6 us | 3.0 us | 2.8 us | 2.7 us | 2.7 us | 2.6 us | -0.0 | 4.44-4.49 |
| luajit | structs | 790 | 350.4 us | 347.9 us | 352.3 us | 1.3 | - | 387.3 us | 354.0 us | 358.2 us | 351.3 us | 348.2 us | 343.6 us | -0.4 | 4.45-4.49 |
| luajit | structserialize | 869741 | 354 ns | 336 ns | 365 ns | 8.3 | - | 352 ns | 334 ns | 366 ns | 354 ns | 347 ns | 339 ns | -0.0 | 4.89-4.89 |
| cx-image | count | 4 | 79.4 ms est | 77.4 ms | 81.3 ms | 4.8 | 1.3 | - | 78.7 ms | 78.7 ms | 79.6 ms | - | - | - | 4.98-4.98 |
| cx-image | fibiter | 94044 | 2.8 us est | 2.7 us | 2.9 us | 6.2 | 2.9 | 2.8 us | 2.7 us | 2.7 us | 2.8 us | - | - | - | 4.53-4.53 |
| cx-image | array | 69 | 4.5 ms est | 4.2 ms | 4.6 ms | 9.4 | 4.0 | 4.6 ms | 4.2 ms | 4.6 ms | 4.4 ms | - | - | - | 4.33-4.33 |
| cx-image | struct | 14222 | 20.1 us est | 19.2 us | 21.5 us | 11.3 | 7.5 | 19.7 us | 21.4 us | 20.0 us | 20.4 us | - | - | - | 4.20-4.20 |
| cx-image | memtest | 1 | 3132.7 ms est | 3048.1 ms | 3172.9 ms | 4.0 | 1.3 | - | - | - | 3112.6 ms | - | - | - | 3.72-4.41 |
| cx-image | primes | 1 | 1292.7 ms est | 1273.7 ms | 1329.0 ms | 4.3 | 2.2 | - | - | - | 1299.7 ms | - | - | - | 2.83-2.98 |
| cx-image | ackermanniter | 34 | 8.7 ms est | 8.4 ms | 8.9 ms | 5.4 | 6.7 | 8.7 ms | 8.7 ms | 9.3 ms | 8.7 ms | - | - | - | 2.49-2.61 |
| cx-image | digitalroot | 3 | 108.2 ms est | 105.2 ms | 110.6 ms | 5.0 | 12.3 | - | - | 111.6 ms | 108.4 ms | - | - | - | 2.48-2.48 |
| cx-image | factorialiter | 17997 | 16.5 us est | 15.9 us | 17.2 us | 8.0 | 3.3 | 16.5 us | 16.5 us | 16.6 us | 16.6 us | - | - | - | 2.66-2.66 |
| cx-image | structs | 10 | 31.0 ms est | 30.4 ms | 32.2 ms | 5.9 | 6.3 | 35.8 ms | 32.2 ms | 30.1 ms | 31.4 ms | - | - | - | 2.40-2.52 |
| cx-image | structserialize | 13334 | 22.3 us est | 21.8 us | 25.7 us | 17.4 | 2.8 | 22.7 us | 22.0 us | 21.3 us | 23.0 us | - | - | - | 2.45-2.45 |
| cx-llvm | count | 831 | 341.3 us est | 337.4 us | 343.2 us | 1.7 | 4.9 | 347.1 us | 464.6 us | 342.5 us | 340.7 us | - | - | - | 2.33-2.39 |
| cx-llvm | fibiter | 33333334 | 7.01 ns est | 6.73 ns | 7.33 ns | 8.6 | 0.3 | 6.92 ns | 7.20 ns | 6.67 ns | 7.05 ns | - | - | - | 2.52-2.52 |
| cx-llvm | array | 33334 | 8.0 us est | 7.8 us | 8.2 us | 4.7 | 1.6 | 8.0 us | 7.8 us | 8.2 us | 8.0 us | - | - | - | 2.56-2.67 |
| cx-llvm | struct | 9965527 | 26 ns est | 25 ns | 27 ns | 6.0 | 2.9 | 26 ns | 29 ns | 26 ns | 26 ns | - | - | - | 2.67-2.78 |
| cx-llvm | memtest | 29 | 9.8 ms est | 9.6 ms | 10.1 ms | 4.8 | 8.6 | 9.4 ms | 10.0 ms | 9.6 ms | 9.9 ms | - | - | - | 2.96-2.96 |
| cx-llvm | primes | 4 | 64.7 ms est | 59.3 ms | 66.1 ms | 10.6 | 4.3 | - | 58.7 ms | 63.7 ms | 63.4 ms | - | - | - | 2.73-2.88 |
| cx-llvm | ackermanniter | 5048 | 55.7 us est | 54.0 us | 57.7 us | 6.6 | 1.4 | 53.6 us | 53.4 us | 53.7 us | 55.9 us | - | - | - | 3.47-3.47 |
| cx-llvm | digitalroot | 209 | 1.3 ms est | 1.3 ms | 1.5 ms | 15.5 | 3.4 | 1.2 ms | 1.2 ms | 1.3 ms | 1.3 ms | - | - | - | 3.24-3.43 |
| cx-llvm | factorialiter | 2395141 | 119 ns est | 118 ns | 120 ns | 2.3 | 2.2 | 126 ns | 123 ns | 124 ns | 119 ns | - | - | - | 3.14-3.14 |
| cx-llvm | structs | 2086 | 141.0 us est | 135.9 us | 148.3 us | 8.8 | 3.2 | 143.0 us | 137.5 us | 146.7 us | 142.5 us | - | - | - | 2.96-3.05 |
| cx-llvm | structserialize | 60793826 | 5.01 ns est | 4.80 ns | 5.14 ns | 6.8 | 6.5 | 4.75 ns | 4.63 ns | 4.68 ns | 5.00 ns | - | - | - | 2.97-2.97 |
| go | count | 444 | 658.2 us | 651.6 us | 676.0 us | 3.7 | 1.4 | 688.7 us | 658.6 us | 689.8 us | 664.0 us | 677.3 us | 649.6 us | -0.0 | 2.72-2.91 |
| go | fib | 550 | 477.9 us | 448.7 us | 518.5 us | 14.6 | 4.0 | 481.2 us | 486.9 us | 514.6 us | 486.9 us | 510.9 us | 531.5 us | -0.0 | 2.77-2.83 |
| go | fibiter | 16821272 | 17 ns | 16 ns | 17 ns | 6.0 | 0.8 | 17 ns | 17 ns | 17 ns | 17 ns | 17 ns | 17 ns | -0.0 | 3.03-3.03 |
| go | array | 15775 | 16.5 us | 16.4 us | 16.6 us | 1.4 | 1.6 | 17.5 us | 18.5 us | 16.8 us | 16.6 us | 16.6 us | 16.8 us | -0.0 | 3.31-3.31 |
| go | struct | 3053109 | 91 ns | 91 ns | 92 ns | 1.4 | 0.5 | 94 ns | 93 ns | 90 ns | 92 ns | 93 ns | 88 ns | -0.0 | 3.33-3.45 |
| go | memtest | 10 | 27.9 ms | 27.3 ms | 28.5 ms | 4.1 | 0.2 | 36.2 ms | 30.5 ms | 32.1 ms | 27.9 ms | 26.2 ms | 27.4 ms | -0.0 | 3.54-3.54 |
| go | primes | 4 | 73.6 ms | 71.0 ms | 80.3 ms | 12.7 | 5.1 | - | 78.5 ms | 71.0 ms | 75.4 ms | 75.1 ms | 75.5 ms | -0.0 | 3.38-3.38 |
| go | ackermann | 1334 | 225.4 us | 206.7 us | 253.1 us | 20.6 | 0.8 | 209.2 us | 230.4 us | 230.4 us | 227.4 us | 251.7 us | 239.6 us | -0.0 | 3.27-3.81 |
| go | ackermanniter | 4001 | 71.7 us | 69.4 us | 74.1 us | 6.5 | 3.9 | 92.1 us | 73.1 us | 68.6 us | 72.0 us | 66.6 us | 68.6 us | -0.0 | 3.66-3.69 |
| go | digitalroot | 194 | 1.5 ms | 1.4 ms | 1.5 ms | 5.1 | 0.2 | 1.6 ms | 1.5 ms | 1.5 ms | 1.5 ms | 1.5 ms | 1.5 ms | -0.0 | 3.58-3.71 |
| go | factorialiter | 1333334 | 208 ns | 201 ns | 210 ns | 4.4 | 1.0 | 212 ns | 211 ns | 209 ns | 208 ns | 202 ns | 207 ns | -0.0 | 3.53-3.53 |
| go | factorialrec | 856013 | 331 ns | 316 ns | 374 ns | 17.8 | 5.3 | 298 ns | 313 ns | 323 ns | 336 ns | 331 ns | 319 ns | -0.0 | 3.45-3.45 |
| go | structs | 1003 | 260.0 us | 249.2 us | 276.0 us | 10.3 | 4.8 | 328.7 us | 264.3 us | 275.5 us | 262.2 us | 266.6 us | 259.0 us | +0.0 | 3.59-3.73 |
| go | structserialize | 2815286 | 108 ns | 106 ns | 115 ns | 9.0 | 9.5 | 112 ns | 126 ns | 106 ns | 110 ns | 116 ns | 107 ns | -0.0 | 3.47-3.47 |
| tinygo | count | 493 | 455.0 us | 441.6 us | 526.1 us | 18.6 | 4.0 | 457.3 us | 486.0 us | 443.9 us | 472.5 us | 766.5 us | 561.0 us | -0.0 | 3.84-3.86 |
| tinygo | fib | 710 | 556.5 us | 429.3 us | 584.0 us | 27.8 | 26.4 | 432.7 us | 409.3 us | 409.6 us | 533.7 us | 407.9 us | 399.5 us | -0.0 | 4.75-6.53 |
| tinygo | fibiter | 49198245 | 6.00 ns | 5.72 ns | 6.18 ns | 7.6 | 0.4 | 5.97 ns | 5.99 ns | 5.97 ns | 6.01 ns | 5.92 ns | 6.07 ns | -0.0 | 5.99-6.25 |
| tinygo | array | 18290 | 15.5 us | 15.4 us | 16.2 us | 5.2 | 3.3 | 15.7 us | 15.8 us | 15.6 us | 15.7 us | 16.0 us | 15.5 us | -0.0 | 5.67-5.67 |
| tinygo | struct | 10000003 | 25 ns | 24 ns | 26 ns | 7.4 | 5.4 | 37 ns | 26 ns | 26 ns | 25 ns | 25 ns | 28 ns | -0.0 | 5.50-5.50 |
| tinygo | memtest | 28 | 9.8 ms | 9.6 ms | 10.9 ms | 12.8 | 21.4 | 10.6 ms | 11.2 ms | 12.0 ms | 10.1 ms | 12.0 ms | 11.3 ms | -0.0 | 5.12-5.22 |
| tinygo | primes | 4 | 62.4 ms | 58.0 ms | 75.3 ms | 27.8 | 1.8 | - | 68.7 ms | 74.8 ms | 65.2 ms | 62.4 ms | 67.6 ms | -0.0 | 5.27-5.73 |
| tinygo | ackermann | 1003 | 251.5 us | 240.2 us | 273.1 us | 13.1 | 3.3 | 244.4 us | 256.5 us | 246.3 us | 254.9 us | 257.5 us | 235.4 us | -0.0 | 7.51-7.51 |
| tinygo | ackermanniter | 6306 | 49.2 us | 47.7 us | 50.9 us | 6.6 | 0.7 | 51.0 us | 47.6 us | 55.0 us | 49.2 us | 49.0 us | 54.1 us | -0.0 | 6.74-7.15 |
| tinygo | digitalroot | 219 | 1.2 ms | 1.1 ms | 1.3 ms | 14.7 | 5.2 | 1.1 ms | 1.2 ms | 1.2 ms | 1.2 ms | 1.3 ms | 1.2 ms | -0.0 | 6.44-7.37 |
| tinygo | factorialiter | 2311461 | 126 ns | 124 ns | 132 ns | 6.9 | 0.9 | 125 ns | 124 ns | 125 ns | 127 ns | 125 ns | 131 ns | -0.0 | 7.26-7.26 |
| tinygo | factorialrec | 640940 | 443 ns | 442 ns | 466 ns | 5.3 | 0.9 | 455 ns | 440 ns | 462 ns | 449 ns | 442 ns | 448 ns | -0.0 | 6.53-6.53 |
| tinygo | structs | 1653 | 175.9 us | 174.5 us | 198.4 us | 13.6 | 1.4 | 180.3 us | 183.1 us | 174.0 us | 180.7 us | 180.5 us | 183.7 us | -0.0 | 6.22-6.22 |
| tinygo | structserialize | 57882590 | 4.97 ns | 4.92 ns | 5.04 ns | 2.3 | 1.7 | 5.01 ns | 5.07 ns | 5.04 ns | 4.98 ns | 5.09 ns | 5.99 ns | -0.0 | 5.74-5.74 |
| lua/5.4 | count | 22 | 14.7 ms | 13.1 ms | 17.2 ms | 28.2 | - | 19.5 ms | 38.7 ms | 15.6 ms | 14.9 ms | 27.0 ms | 16.7 ms | -1.4 | 6.11-6.11 |
| lua/5.4 | fib | 34 | 7.8 ms | 7.4 ms | 11.8 ms | 56.5 | - | 7.9 ms | 8.2 ms | 7.8 ms | 8.5 ms | 7.6 ms | 7.5 ms | -0.7 | 6.30-6.50 |
| lua/5.4 | fibiter | 717686 | 423 ns | 389 ns | 441 ns | 12.3 | - | 479 ns | 451 ns | 500 ns | 420 ns | 423 ns | 458 ns | -0.6 | 6.12-6.12 |
| lua/5.4 | array | 676 | 436.7 us | 409.1 us | 678.0 us | 61.6 | - | 456.5 us | 417.6 us | 409.3 us | 481.5 us | 410.6 us | 430.0 us | -0.6 | 5.87-5.87 |
| lua/5.4 | struct | 60667 | 4.4 us | 4.2 us | 4.6 us | 8.7 | - | 4.3 us | 4.9 us | 4.2 us | 4.4 us | 4.2 us | 4.5 us | -0.5 | 5.58-5.64 |
| lua/5.4 | memtest | 1 | 550.4 ms | 491.7 ms | 574.2 ms | 15.0 | - | - | - | - | 538.8 ms | 514.3 ms | 473.2 ms | -3.1 | 5.46-5.58 |
| lua/5.4 | primes | 1 | 459.6 ms | 450.1 ms | 507.3 ms | 12.5 | - | - | - | - | 478.8 ms | 462.0 ms | 465.2 ms | -6.4 | 5.01-5.18 |
| lua/5.4 | ackermann | 239 | 1.1 ms | 1.1 ms | 1.2 ms | 4.9 | - | 1.2 ms | 1.1 ms | 1.2 ms | 1.1 ms | 1.1 ms | 1.1 ms | -0.5 | 4.93-4.93 |
| lua/5.4 | ackermanniter | 148 | 2.0 ms | 1.9 ms | 2.4 ms | 25.5 | - | 2.1 ms | 2.2 ms | 2.1 ms | 2.1 ms | 1.9 ms | 1.9 ms | -0.4 | 4.85-4.85 |
| lua/5.4 | digitalroot | 6 | 49.2 ms | 47.4 ms | 56.0 ms | 17.4 | - | - | 51.1 ms | 53.9 ms | 51.1 ms | 46.1 ms | 46.1 ms | -0.7 | 4.49-4.62 |
| lua/5.4 | factorialiter | 63909 | 4.7 us | 4.5 us | 4.9 us | 9.1 | - | 4.8 us | 5.3 us | 4.2 us | 4.7 us | 3.9 us | 3.7 us | -1.2 | 4.45-4.49 |
| lua/5.4 | factorialrec | 33334 | 9.3 us | 8.6 us | 10.9 us | 25.2 | - | 9.1 us | 8.7 us | 8.6 us | 9.7 us | 9.0 us | 10.6 us | -0.5 | 4.50-4.50 |
| lua/5.4 | structs | 48 | 6.1 ms | 5.7 ms | 6.7 ms | 16.1 | - | 7.4 ms | 6.7 ms | 6.0 ms | 6.2 ms | 5.6 ms | 5.8 ms | -1.9 | 4.46-4.46 |
| lua/5.4 | structserialize | 55462 | 5.3 us | 5.2 us | 5.7 us | 9.4 | - | 5.5 us | 5.7 us | 5.4 us | 5.4 us | 5.2 us | 5.4 us | -0.5 | 5.49-5.62 |
| lua/5.5 | count | 22 | 13.3 ms | 13.0 ms | 14.4 ms | 11.0 | - | 13.7 ms | 13.7 ms | 13.4 ms | 13.5 ms | 13.5 ms | 17.1 ms | -0.9 | 5.29-5.49 |
| lua/5.5 | fib | 34 | 7.6 ms | 7.5 ms | 8.0 ms | 6.2 | - | 9.0 ms | 7.4 ms | 7.5 ms | 7.8 ms | 7.4 ms | 7.8 ms | -0.5 | 5.99-5.99 |
| lua/5.5 | fibiter | 656150 | 442 ns | 413 ns | 453 ns | 8.9 | - | 433 ns | 440 ns | 427 ns | 435 ns | 461 ns | 448 ns | -1.3 | 5.67-5.67 |
| lua/5.5 | array | 671 | 436.9 us | 420.9 us | 453.7 us | 7.5 | - | 413.5 us | 408.1 us | 408.6 us | 438.4 us | 391.2 us | 398.9 us | -0.5 | 5.46-5.46 |
| lua/5.5 | struct | 62397 | 4.9 us | 4.5 us | 4.9 us | 9.9 | - | 4.5 us | 4.5 us | 4.7 us | 4.8 us | 4.5 us | 4.5 us | -0.5 | 5.23-5.34 |
| lua/5.5 | memtest | 1 | 534.3 ms | 529.0 ms | 620.0 ms | 17.0 | - | - | - | - | 562.6 ms | 552.7 ms | 528.9 ms | -2.5 | 5.05-5.23 |
| lua/5.5 | primes | 1 | 428.6 ms | 422.1 ms | 439.3 ms | 4.0 | - | - | - | - | 430.6 ms | 426.3 ms | 516.8 ms | -9.5 | 4.88-5.13 |
| lua/5.5 | ackermann | 218 | 1.4 ms | 1.3 ms | 1.5 ms | 17.8 | - | 1.5 ms | 1.4 ms | 1.6 ms | 1.4 ms | 1.4 ms | 1.3 ms | -1.9 | 5.29-5.29 |
| lua/5.5 | ackermanniter | 111 | 3.0 ms | 2.1 ms | 3.3 ms | 38.1 | - | 2.1 ms | 3.2 ms | 2.0 ms | 2.8 ms | 2.2 ms | 1.9 ms | -2.3 | 5.43-5.55 |
| lua/5.5 | digitalroot | 6 | 61.6 ms | 51.1 ms | 66.1 ms | 24.2 | - | - | 93.6 ms | 62.1 ms | 59.0 ms | 63.3 ms | 62.2 ms | -2.2 | 5.55-5.83 |
| lua/5.5 | factorialiter | 54305 | 5.4 us | 4.7 us | 7.8 us | 57.0 | - | 4.7 us | 4.6 us | 4.5 us | 5.8 us | 7.0 us | 4.1 us | -1.6 | 6.08-6.08 |
| lua/5.5 | factorialrec | 30553 | 10.3 us | 9.8 us | 10.3 us | 5.4 | - | 10.4 us | 8.8 us | 10.8 us | 10.1 us | 9.2 us | 11.1 us | -2.4 | 6.24-6.24 |
| lua/5.5 | structs | 41 | 7.0 ms | 7.0 ms | 7.6 ms | 8.5 | - | 6.8 ms | 7.5 ms | 6.5 ms | 7.2 ms | 6.3 ms | 8.6 ms | -2.5 | 6.42-6.46 |
| lua/5.5 | structserialize | 47289 | 5.6 us | 5.3 us | 6.7 us | 24.0 | - | 5.3 us | 6.0 us | 6.6 us | 5.9 us | 5.7 us | 5.9 us | -1.4 | 6.23-6.23 |
| gopher-lua | count | 4 | 151.5 ms | 144.6 ms | 157.8 ms | 8.7 | - | - | 185.5 ms | 188.8 ms | 152.2 ms | 157.3 ms | 149.1 ms | -4.0 | 6.19-6.29 |
| gopher-lua | fib | 13 | 45.7 ms | 44.5 ms | 50.6 ms | 13.5 | - | 63.5 ms | 56.9 ms | 51.4 ms | 46.8 ms | 40.5 ms | 45.8 ms | -8.5 | 6.57-7.01 |
| gopher-lua | fibiter | 47009 | 13.6 us | 13.3 us | 14.9 us | 11.1 | - | 17.9 us | 18.1 us | 14.2 us | 14.0 us | 12.6 us | 11.7 us | -4.1 | 6.71-6.86 |
| gopher-lua | array | 152 | 4.3 ms | 4.2 ms | 4.4 ms | 4.4 | - | 5.1 ms | 4.8 ms | 4.4 ms | 4.4 ms | 3.8 ms | 4.0 ms | -4.0 | 6.33-6.45 |
| gopher-lua | struct | 15840 | 34.0 us | 33.1 us | 34.9 us | 5.3 | - | 51.2 us | 40.1 us | 36.2 us | 34.2 us | 32.3 us | 31.0 us | -4.4 | 6.65-6.71 |
| gopher-lua | memtest | 1 | 4580.3 ms | 4482.8 ms | 4739.5 ms | 5.6 | - | - | - | - | 4613.8 ms | 4406.2 ms | 4191.8 ms | -3.0 | 5.59-6.19 |
| gopher-lua | ackermann | 63 | 10.0 ms | 9.5 ms | 11.0 ms | 14.3 | - | 13.9 ms | 11.2 ms | 10.5 ms | 10.2 ms | 9.5 ms | 9.4 ms | -3.9 | 5.09-5.16 |
| gopher-lua | ackermanniter | 45 | 14.8 ms | 14.3 ms | 15.3 ms | 6.4 | - | 23.6 ms | 17.2 ms | 18.7 ms | 14.9 ms | 14.0 ms | 13.9 ms | -3.9 | 4.61-4.75 |
| gopher-lua | digitalroot | 1 | 1364.5 ms | 1299.7 ms | 1562.7 ms | 19.3 | - | - | - | - | 1406.6 ms | 1381.8 ms | 1244.0 ms | -1.7 | 4.48-4.65 |
| gopher-lua | structs | 11 | 57.4 ms | 54.1 ms | 59.4 ms | 9.2 | - | 117.0 ms | 74.3 ms | 60.8 ms | 57.4 ms | 51.4 ms | 51.2 ms | -10.3 | 4.38-4.75 |
| gopher-lua | structserialize | 9590 | 66.1 us | 64.4 us | 67.3 us | 4.4 | - | 95.0 us | 72.3 us | 76.6 us | 66.2 us | 61.1 us | 61.9 us | -3.8 | 4.85-5.43 |
| python | count | 3 | 132.8 ms | 123.3 ms | 142.4 ms | 14.3 | - | - | - | 142.8 ms | 139.3 ms | 117.6 ms | 110.9 ms | -0.4 | 5.80-5.80 |
| python | fib | 21 | 17.0 ms | 16.3 ms | 18.3 ms | 12.0 | - | 22.5 ms | 19.7 ms | 21.5 ms | 18.0 ms | 17.3 ms | 16.9 ms | -0.5 | 5.51-5.81 |
| python | fibiter | 198819 | 1.6 us | 1.6 us | 1.8 us | 12.3 | - | 2.3 us | 1.9 us | 1.7 us | 1.7 us | 1.5 us | 1.7 us | -0.3 | 6.35-6.35 |
| python | array | 171 | 1.7 ms | 1.6 ms | 2.0 ms | 24.5 | - | 2.8 ms | 2.1 ms | 1.9 ms | 1.8 ms | 1.7 ms | 1.8 ms | -0.2 | 6.07-6.16 |
| python | struct | 33334 | 8.9 us | 8.6 us | 10.3 us | 19.0 | - | 12.4 us | 9.9 us | 9.6 us | 9.5 us | 11.2 us | 9.0 us | -0.4 | 6.14-6.14 |
| python | memtest | 1 | 2851.0 ms | 2795.6 ms | 2917.2 ms | 4.3 | - | - | - | - | 2875.4 ms | 2700.5 ms | 3008.7 ms | -0.2 | 5.58-6.04 |
| python | primes | 1 | 1916.9 ms | 1838.7 ms | 2100.3 ms | 13.6 | - | - | - | - | 1953.8 ms | 1813.3 ms | 1868.8 ms | -0.3 | 4.64-5.02 |
| python | ackermann | 65 | 5.2 ms | 4.7 ms | 5.3 ms | 11.4 | - | 7.4 ms | 6.6 ms | 5.7 ms | 5.3 ms | 5.0 ms | 4.9 ms | -0.4 | 4.10-4.20 |
| python | ackermanniter | 70 | 4.6 ms | 4.3 ms | 5.1 ms | 16.8 | - | 5.6 ms | 4.9 ms | 4.5 ms | 4.9 ms | 4.5 ms | 4.4 ms | -0.4 | 4.01-4.01 |
| python | digitalroot | 3 | 129.1 ms | 120.9 ms | 137.2 ms | 12.6 | - | - | - | 141.1 ms | 133.5 ms | 122.2 ms | 137.3 ms | -0.4 | 3.85-3.86 |
| python | factorialiter | 17975 | 19.0 us | 18.1 us | 21.2 us | 16.5 | - | 24.1 us | 24.3 us | 20.7 us | 20.3 us | 19.3 us | 23.1 us | -0.3 | 3.71-3.71 |
| python | factorialrec | 14083 | 27.9 us | 23.9 us | 28.9 us | 17.9 | - | 34.1 us | 29.0 us | 30.3 us | 28.3 us | 23.2 us | 24.9 us | -0.3 | 3.82-4.07 |
| python | structs | 12 | 29.5 ms | 28.1 ms | 30.8 ms | 9.2 | - | 49.9 ms | 37.3 ms | 31.5 ms | 30.9 ms | 27.5 ms | 26.9 ms | -0.3 | 4.14-4.15 |
| python | structserialize | 16792 | 20.4 us | 19.4 us | 23.7 us | 21.4 | - | 26.0 us | 22.5 us | 22.1 us | 22.1 us | 21.3 us | 19.3 us | -0.3 | 4.14-4.68 |
| cx-vm | count | 4 | 89.2 ms est | 84.3 ms | 94.6 ms | 11.6 | 4.6 | - | 96.1 ms | 88.3 ms | 92.2 ms | - | - | - | 5.17-5.27 |
| cx-vm | fibiter | 94249 | 3.1 us est | 2.9 us | 3.4 us | 15.9 | 4.9 | 3.9 us | 3.8 us | 3.7 us | 3.3 us | - | - | - | 5.08-5.08 |
| cx-vm | array | 59 | 5.2 ms est | 5.0 ms | 6.6 ms | 31.8 | 10.7 | 6.2 ms | 5.9 ms | 5.6 ms | 5.7 ms | - | - | - | 4.99-5.07 |
| cx-vm | struct | 12755 | 24.5 us est | 21.5 us | 36.8 us | 62.6 | 93.1 | 26.7 us | 27.1 us | 22.6 us | 28.6 us | - | - | - | 5.70-7.09 |
| cx-vm | memtest | 1 | 3541.0 ms est | 3421.9 ms | 3829.7 ms | 11.5 | 2.5 | - | - | - | 3592.5 ms | - | - | - | 6.99-7.42 |
| cx-vm | primes | 1 | 1564.3 ms est | 1501.4 ms | 1644.5 ms | 9.1 | 0.1 | - | - | - | 1573.7 ms | - | - | - | 5.07-5.63 |
| cx-vm | ackermanniter | 33 | 9.1 ms est | 8.9 ms | 9.9 ms | 10.8 | 1.6 | 12.1 ms | 10.3 ms | 10.4 ms | 9.5 ms | - | - | - | 5.60-5.60 |
| cx-vm | digitalroot | 3 | 127.0 ms est | 125.8 ms | 131.5 ms | 4.5 | 8.2 | - | - | 135.3 ms | 131.1 ms | - | - | - | 5.36-5.39 |
| cx-vm | factorialiter | 15410 | 18.3 us est | 17.3 us | 19.8 us | 13.2 | 1.7 | 26.4 us | 22.1 us | 22.8 us | 19.2 us | - | - | - | 5.00-5.09 |
| cx-vm | structs | 7 | 37.8 ms est | 36.9 ms | 45.7 ms | 23.5 | 13.3 | - | 70.3 ms | 48.5 ms | 41.1 ms | - | - | - | 4.84-4.84 |
| cx-vm | structserialize | 11778 | 28.3 us est | 23.0 us | 34.5 us | 40.7 | 13.4 | 35.5 us | 29.0 us | 25.4 us | 28.8 us | - | - | - | 4.77-4.79 |

## Empty program

| form | layout | start to exit | start to S |
|---|---|---:|---:|
| c | a | 602.4 us | 524.7 us |
| c | b | 1.2 ms | 989.6 us |
| cx-image | a | 2.3 ms | - |
| cx-image | b | 2.4 ms | - |
| cx-llvm | a | 778.0 us | - |
| cx-llvm | b | 707.8 us | - |
| cx-vm | a | 19.3 ms | - |
| cx-vm | b | 37.6 ms | - |
| go | a | 1.4 ms | 1.2 ms |
| go | b | 1.7 ms | 1.4 ms |
| gopher-lua | a | 55.4 ms | 3.6 ms |
| lua/5.4 | a | 1.5 ms | 1.3 ms |
| lua/5.5 | a | 1.1 ms | 1.0 ms |
| luajit | a | 1.2 ms | 1.0 ms |
| python | a | 31.0 ms | 23.9 ms |
| tinygo | a | 507.4 us | 448.4 us |
| tinygo | b | 588.8 us | 501.9 us |
