# cx-bench results, 2026-12-08

Machine: Intel Core i7-3770K, 8 logical CPUs, 31 GB RAM, EndeavourOS, Linux 7.2.11, load average 1.0 to 1.3 per set. Tools: clang 23.1.3, Go 1.27.4, TinyGo 0.45.0 (LLVM 22.1.4), Lua 5.4.9 and 5.5.1, LuaJIT 2.1.1792588164, gopher-lua 1.1.2, Python 3.14.8, node 26.12.1, skycoin-cx 20ddcb8a. See notes.md.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T04:16:37Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T04:25:13Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T04:33:22Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T04:44:22Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T04:49:47Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T04:59:48Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T05:05:37Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T05:10:51Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T05:15:58Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T05:21:33Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T06:16:10Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T20:22:58Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T21:15:18Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T21:23:36Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T22:08:36Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T22:52:18Z.

Harness: linux/amd64, 8 logical CPUs, started 2026-12-08T23:41:50Z.

Time per round is the time of the two passes over two times the size, from the phase markers. A form without markers (the CX forms) has it from the whole run less its empty program, marked est. A difference to C counts (sig yes) only when it is larger than the run to run spread and the placement delta of both forms. A form under a tenth of C on a benchmark is marked precomputed: its compiler worked out the result at build time and removed the work, and the best of table leaves it out.

![best of chart](chart.png)

## Best of each language, per benchmark

| benchmark | best CX | x C | best Lua | x C | best Go | x C | C | sig CX vs C |
|---|---|---:|---|---:|---|---:|---:|---|
| count | cx-llvm 291.2 us est | 1.00 | luajit 1.5 ms | 5.33 | tinygo 290.9 us | 1.00 | 291.0 us | no |
| fib | not run | - | luajit 742.7 us | 2.73 | tinygo-wasm/turbofan 254.9 us | 0.94 | 272.4 us | - |
| fibiter | cx-llvm-wasm/turbofan 5.52 ns est | 1.11 | luajit 52 ns | 10.52 | tinygo 4.98 ns | 1.00 | 4.97 ns | yes |
| array | cx-llvm-wasm/turbofan 6.6 us est | 0.50 | luajit 13.5 us | 1.03 | tinygo-wasm/turbofan 13.2 us | 1.00 | 13.2 us | yes |
| struct | cx-llvm 21 ns est | 1.04 | luajit 281 ns | 13.90 | tinygo 20 ns | 0.98 | 20 ns | yes |
| memtest | cx-llvm 7.6 ms est | 1.00 | luajit 27.1 ms | 3.54 | tinygo 8.3 ms | 1.08 | 7.6 ms | yes |
| primes | cx-llvm 46.5 ms est | 1.00 | luajit 96.9 ms | 2.08 | tinygo 46.4 ms | 0.99 | 46.7 ms | no |
| ackermann | not run | - | luajit 110.5 us | 3.16 | tinygo 41.8 us | 1.19 | 35.0 us | - |
| ackermanniter | cx-llvm 42.1 us est | 0.97 | luajit 233.6 us | 5.37 | tinygo 39.8 us | 0.92 | 43.5 us | yes |
| digitalroot | cx-llvm 1.1 ms est | 1.03 | luajit 8.6 ms | 8.29 | tinygo 977.8 us | 0.95 | 1.0 ms | yes |
| factorialiter | cx-llvm-wasm/turbofan 98 ns est | 1.20 | luajit 1.4 us | 16.58 | tinygo-wasm/turbofan 98 ns | 1.19 | 82 ns | yes |
| factorialrec | not run | - | luajit 2.2 us | 25.64 | tinygo 88 ns | 1.01 | 87 ns | - |
| structs | cx-llvm 121.0 us est | 0.99 | luajit 300.9 us | 2.46 | tinygo 151.3 us | 1.24 | 122.5 us | yes |
| structserialize | cx-llvm 3.86 ns est | 1.40 | luajit 279 ns | 101.29 | tinygo 4.43 ns | 1.61 | 2.76 ns | yes |

## Phases of the best forms

Load is process start to S, Loop 1 and Loop 2 the two identical passes, Finish from 2 to exit. Percent of the whole run.

| benchmark | language | form | size | Load | Loop 1 | Loop 2 | Finish | Load % | Loop 1 % | Loop 2 % | Finish % | spread % | placement % | load avg |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| count | CX | cx-llvm | 4001 | 563.6 us est | 1165.0 ms | 1165.0 ms | in Load | 0.0 | 50.0 | 50.0 | - | 0.6 | 0.1 | 1.01-1.01 |
| count | Lua | luajit | 738 | 1.3 ms | 1147.1 ms | 1140.7 ms | 341.5 us | 0.1 | 50.1 | 49.8 | 0.0 | 0.4 | - | 1.00-1.00 |
| count | Go | tinygo | 4001 | 548.1 us | 1166.0 ms | 1159.6 ms | 173.6 us | 0.0 | 50.1 | 49.8 | 0.0 | 0.6 | 0.2 | 1.27-1.29 |
| count | C | c | 4001 | 600.9 us | 1166.5 ms | 1160.6 ms | 240.9 us | 0.0 | 50.1 | 49.9 | 0.0 | 0.4 | 0.1 | 1.00-1.01 |
| fib | Lua | luajit | 1554 | 1.2 ms | 1158.8 ms | 1149.7 ms | 384.7 us | 0.1 | 50.2 | 49.8 | 0.0 | 0.6 | - | 1.00-1.00 |
| fib | Go | tinygo-wasm/turbofan | 21813 | 187.9 ms | 5570.5 ms | 5550.7 ms | 64.9 ms | 1.7 | 49.0 | 48.8 | 0.6 | 0.2 | - | 1.05-1.10 |
| fib | C | c | 4219 | 735.8 us | 1153.5 ms | 1144.5 ms | 255.4 us | 0.0 | 50.2 | 49.8 | 0.0 | 0.4 | 0.3 | 1.00-1.00 |
| fibiter | CX | cx-llvm-wasm/turbofan | 909686935 | 88.2 ms est | 5021.2 ms | 5021.2 ms | in Load | 0.9 | 49.6 | 49.6 | - | 0.3 | - | 1.02-1.04 |
| fibiter | Lua | luajit | 21909840 | 1.3 ms | 1155.0 ms | 1147.6 ms | 366.7 us | 0.1 | 50.1 | 49.8 | 0.0 | 2.1 | - | 1.00-1.00 |
| fibiter | Go | tinygo | 231323995 | 493.3 us | 1156.0 ms | 1148.3 ms | 176.8 us | 0.0 | 50.2 | 49.8 | 0.0 | 0.5 | 0.0 | 1.07-1.09 |
| fibiter | C | c | 232191860 | 729.2 us | 1158.4 ms | 1150.0 ms | 263.9 us | 0.0 | 50.2 | 49.8 | 0.0 | 0.3 | 0.0 | 1.00-1.00 |
| array | CX | cx-llvm-wasm/turbofan | 761177 | 88.2 ms est | 5001.9 ms | 5001.9 ms | in Load | 0.9 | 49.6 | 49.6 | - | 0.3 | - | 1.00-1.01 |
| array | Lua | luajit | 85072 | 1.2 ms | 1152.1 ms | 1145.7 ms | 362.7 us | 0.1 | 50.1 | 49.8 | 0.0 | 0.7 | - | 1.00-1.00 |
| array | Go | tinygo-wasm/turbofan | 424995 | 190.3 ms | 5604.3 ms | 5585.4 ms | 66.8 ms | 1.7 | 49.0 | 48.8 | 0.6 | 0.2 | - | 1.00-1.00 |
| array | C | c-wasm/turbofan | 412884 | 93.2 ms | 5437.6 ms | 5430.3 ms | 21.9 ms | 0.8 | 49.5 | 49.4 | 0.2 | 0.2 | - | 1.02-1.04 |
| struct | CX | cx-llvm | 55112560 | 563.6 us est | 1152.7 ms | 1152.7 ms | in Load | 0.0 | 50.0 | 50.0 | - | 0.6 | 0.5 | 1.00-1.00 |
| struct | Lua | luajit | 4059914 | 1.2 ms | 1145.6 ms | 1139.7 ms | 378.6 us | 0.1 | 50.1 | 49.8 | 0.0 | 0.6 | - | 1.00-1.00 |
| struct | Go | tinygo | 44827038 | 444.2 us | 894.5 ms | 887.0 ms | 165.0 us | 0.0 | 50.2 | 49.8 | 0.0 | 0.6 | 0.8 | 1.02-1.02 |
| struct | C | c | 56637356 | 702.8 us | 1148.8 ms | 1141.1 ms | 251.3 us | 0.0 | 50.1 | 49.8 | 0.0 | 0.4 | 3.4 | 1.00-1.00 |
| memtest | CX | cx-llvm | 152 | 563.6 us est | 1156.7 ms | 1156.7 ms | in Load | 0.0 | 50.0 | 50.0 | - | 0.3 | 0.2 | 1.00-1.00 |
| memtest | Lua | luajit | 43 | 1.2 ms | 1169.2 ms | 1156.1 ms | 785.5 us | 0.1 | 50.2 | 49.7 | 0.0 | 1.4 | - | 1.00-1.00 |
| memtest | Go | tinygo | 139 | 461.9 us | 1151.3 ms | 1147.2 ms | 363.4 us | 0.0 | 50.1 | 49.9 | 0.0 | 0.6 | 0.1 | 1.01-1.01 |
| memtest | C | c | 152 | 704.7 us | 1164.4 ms | 1156.6 ms | 356.9 us | 0.0 | 50.1 | 49.8 | 0.0 | 0.2 | 0.1 | 1.00-1.00 |
| primes | CX | cx-llvm | 25 | 563.6 us est | 1162.1 ms | 1162.1 ms | in Load | 0.0 | 50.0 | 50.0 | - | 0.4 | 0.7 | 1.00-1.00 |
| primes | Lua | luajit | 12 | 1.4 ms | 1174.4 ms | 1152.6 ms | 10.8 ms | 0.1 | 50.2 | 49.3 | 0.5 | 0.5 | - | 1.06-1.07 |
| primes | Go | tinygo | 25 | 466.0 us | 1165.0 ms | 1156.7 ms | 247.4 us | 0.0 | 50.2 | 49.8 | 0.0 | 0.5 | 0.3 | 1.01-1.01 |
| primes | C | c | 25 | 608.8 us | 1172.2 ms | 1163.2 ms | 382.2 us | 0.0 | 50.2 | 49.8 | 0.0 | 1.7 | 1.2 | 1.00-1.00 |
| ackermann | Lua | luajit | 10003 | 1.3 ms | 1109.7 ms | 1102.0 ms | 355.5 us | 0.1 | 50.1 | 49.8 | 0.0 | 0.2 | - | 1.04-1.05 |
| ackermann | Go | tinygo | 27320 | 472.3 us | 1144.5 ms | 1140.6 ms | 178.8 us | 0.0 | 50.1 | 49.9 | 0.0 | 0.4 | 4.1 | 1.00-1.00 |
| ackermann | C | c | 32336 | 628.0 us | 1130.8 ms | 1128.9 ms | 253.9 us | 0.0 | 50.0 | 49.9 | 0.0 | 1.2 | 0.1 | 1.00-1.00 |
| ackermanniter | CX | cx-llvm | 27186 | 563.6 us est | 1145.2 ms | 1145.2 ms | in Load | 0.0 | 50.0 | 50.0 | - | 0.4 | 0.4 | 1.00-1.00 |
| ackermanniter | Lua | luajit | 4923 | 1.2 ms | 1153.8 ms | 1145.8 ms | 341.7 us | 0.1 | 50.1 | 49.8 | 0.0 | 0.7 | - | 1.02-1.03 |
| ackermanniter | Go | tinygo | 28804 | 548.9 us | 1153.8 ms | 1137.3 ms | 166.0 us | 0.0 | 50.3 | 49.6 | 0.0 | 0.8 | 4.3 | 1.00-1.00 |
| ackermanniter | C | c | 26428 | 681.6 us | 1155.5 ms | 1146.8 ms | 220.5 us | 0.0 | 50.2 | 49.8 | 0.0 | 1.7 | 0.1 | 1.11-1.18 |
| digitalroot | CX | cx-llvm | 1003 | 563.6 us est | 1069.2 ms | 1069.2 ms | in Load | 0.0 | 50.0 | 50.0 | - | 0.3 | 0.1 | 1.00-1.00 |
| digitalroot | Lua | luajit | 135 | 1.4 ms | 1160.5 ms | 1150.9 ms | 370.4 us | 0.1 | 50.2 | 49.8 | 0.0 | 1.0 | - | 1.02-1.02 |
| digitalroot | Go | tinygo | 1204 | 497.1 us | 1182.7 ms | 1173.0 ms | 161.5 us | 0.0 | 50.2 | 49.8 | 0.0 | 0.2 | 0.3 | 1.00-1.00 |
| digitalroot | C | c | 1003 | 686.7 us | 1040.5 ms | 1035.2 ms | 260.8 us | 0.0 | 50.1 | 49.8 | 0.0 | 1.0 | 0.1 | 1.10-1.11 |
| factorialiter | CX | cx-llvm-wasm/turbofan | 50355611 | 88.2 ms est | 4934.0 ms | 4934.0 ms | in Load | 0.9 | 49.6 | 49.6 | - | 0.4 | - | 1.03-1.06 |
| factorialiter | Lua | luajit | 840437 | 1.3 ms | 1145.6 ms | 1136.7 ms | 374.3 us | 0.1 | 50.2 | 49.8 | 0.0 | 0.5 | - | 1.07-1.08 |
| factorialiter | Go | tinygo-wasm/turbofan | 57150414 | 191.0 ms | 5588.7 ms | 5565.3 ms | 66.1 ms | 1.7 | 49.0 | 48.8 | 0.6 | 0.2 | - | 1.00-1.01 |
| factorialiter | C | c | 14054466 | 576.8 us | 1155.5 ms | 1148.5 ms | 224.8 us | 0.0 | 50.1 | 49.8 | 0.0 | 0.8 | 1.1 | 1.06-1.07 |
| factorialrec | Lua | luajit | 518132 | 1.3 ms | 1162.2 ms | 1146.0 ms | 360.8 us | 0.1 | 50.3 | 49.6 | 0.0 | 1.2 | - | 1.04-1.05 |
| factorialrec | Go | tinygo | 13029346 | 482.3 us | 1147.2 ms | 1139.3 ms | 179.2 us | 0.0 | 50.2 | 49.8 | 0.0 | 0.2 | 0.1 | 1.00-1.00 |
| factorialrec | C | c | 13145516 | 566.7 us | 1152.2 ms | 1145.5 ms | 239.3 us | 0.0 | 50.1 | 49.8 | 0.0 | 1.7 | 1.2 | 1.03-1.03 |
| structs | CX | cx-llvm | 9487 | 563.6 us est | 1148.5 ms | 1148.5 ms | in Load | 0.0 | 50.0 | 50.0 | - | 0.6 | 0.0 | 1.00-1.00 |
| structs | Lua | luajit | 3334 | 1.1 ms | 1006.4 ms | 999.2 ms | 515.5 us | 0.1 | 50.1 | 49.8 | 0.0 | 0.5 | - | 0.96-0.97 |
| structs | Go | tinygo | 7607 | 460.8 us | 1151.9 ms | 1149.2 ms | 249.1 us | 0.0 | 50.0 | 49.9 | 0.0 | 0.5 | 7.4 | 1.00-1.00 |
| structs | C | c | 9331 | 649.8 us | 1146.7 ms | 1139.2 ms | 290.2 us | 0.0 | 50.1 | 49.8 | 0.0 | 0.2 | 0.2 | 1.02-1.02 |
| structserialize | CX | cx-llvm | 296480434 | 563.6 us est | 1143.4 ms | 1143.4 ms | in Load | 0.0 | 50.0 | 50.0 | - | 0.8 | 0.5 | 1.06-1.07 |
| structserialize | Lua | luajit | 4123802 | 1.7 ms | 1154.2 ms | 1148.2 ms | 411.0 us | 0.1 | 50.1 | 49.8 | 0.0 | 0.7 | - | 0.98-0.98 |
| structserialize | Go | tinygo | 259080939 | 503.3 us | 1152.2 ms | 1145.8 ms | 175.9 us | 0.0 | 50.1 | 49.8 | 0.0 | 0.5 | 0.2 | 1.00-1.08 |
| structserialize | C | c | 414054912 | 602.1 us | 1144.7 ms | 1136.5 ms | 263.9 us | 0.0 | 50.2 | 49.8 | 0.0 | 0.8 | 0.5 | 1.14-1.15 |

## Every form

Sweep is the whole run, start up included, per round at size/8, /4, /2 and the size: flat means the start up is amortized. Server is the time per round the program measured itself in server mode, first and third run of one process. Self is how far the program's own -time=us loop times are from the harness markers.

| form | benchmark | size | per round | min | max | spread % | placement % | sweep /8 | /4 | /2 | x1 | server 1st | 3rd | self % | load avg |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| c | count | 4001 | 291.0 us | 290.1 us | 291.2 us | 0.4 | 0.1 | 311.1 us | 296.0 us | 292.8 us | 290.9 us | 292.3 us | 290.0 us | -0.0 | 1.00-1.01 |
| c | fib | 4219 | 272.4 us | 271.8 us | 272.9 us | 0.4 | 0.3 | 272.5 us | 276.1 us | 272.8 us | 272.5 us | 271.6 us | 270.6 us | -0.0 | 1.00-1.00 |
| c | fibiter | 232191860 | 4.97 ns | 4.96 ns | 4.98 ns | 0.3 | 0.0 | 5.14 ns | 5.03 ns | 5.00 ns | 4.97 ns | 5.00 ns | 4.96 ns | -0.0 | 1.00-1.00 |
| c | array | 85225 | 13.4 us | 13.4 us | 13.4 us | 0.2 | 0.5 | 14.3 us | 14.5 us | 13.5 us | 13.4 us | 13.4 us | 13.4 us | -0.0 | 1.00-1.00 |
| c | struct | 56637356 | 20 ns | 20 ns | 20 ns | 0.4 | 3.4 | 21 ns | 20 ns | 20 ns | 20 ns | 20 ns | 20 ns | -0.0 | 1.00-1.00 |
| c | memtest | 152 | 7.6 ms | 7.6 ms | 7.6 ms | 0.2 | 0.1 | 7.9 ms | 7.6 ms | 7.7 ms | 7.6 ms | 7.7 ms | 7.6 ms | -0.0 | 1.00-1.00 |
| c | primes | 25 | 46.7 ms | 46.4 ms | 47.1 ms | 1.7 | 1.2 | 48.2 ms | 47.4 ms | 47.5 ms | 46.7 ms | 46.6 ms | 46.6 ms | -0.0 | 1.00-1.00 |
| c | ackermann | 32336 | 35.0 us | 34.7 us | 35.1 us | 1.2 | 0.1 | 36.2 us | 35.4 us | 35.2 us | 35.0 us | 35.1 us | 34.7 us | -0.0 | 1.00-1.00 |
| c | ackermanniter | 26428 | 43.5 us | 43.3 us | 44.0 us | 1.7 | 0.1 | 44.8 us | 43.9 us | 43.4 us | 43.6 us | 43.2 us | 43.3 us | +0.0 | 1.11-1.18 |
| c | digitalroot | 1003 | 1.0 ms | 1.0 ms | 1.0 ms | 1.0 | 0.1 | 1.1 ms | 1.1 ms | 1.0 ms | 1.0 ms | 1.0 ms | 1.0 ms | -0.0 | 1.10-1.11 |
| c | factorialiter | 14054466 | 82 ns | 82 ns | 82 ns | 0.8 | 1.1 | 84 ns | 82 ns | 81 ns | 82 ns | 82 ns | 82 ns | -0.0 | 1.06-1.07 |
| c | factorialrec | 13145516 | 87 ns | 87 ns | 89 ns | 1.7 | 1.2 | 90 ns | 89 ns | 87 ns | 87 ns | 88 ns | 87 ns | -0.0 | 1.03-1.03 |
| c | structs | 9331 | 122.5 us | 122.4 us | 122.6 us | 0.2 | 0.2 | 125.6 us | 123.9 us | 125.0 us | 122.5 us | 123.3 us | 122.3 us | -0.0 | 1.02-1.02 |
| c | structserialize | 414054912 | 2.76 ns | 2.74 ns | 2.76 ns | 0.8 | 0.5 | 2.75 ns | 2.75 ns | 2.78 ns | 2.76 ns | 2.75 ns | 2.73 ns | -0.0 | 1.14-1.15 |
| go | count | 2124 | 545.3 us | 544.5 us | 545.9 us | 0.3 | 0.5 | 558.7 us | 551.4 us | 547.4 us | 545.6 us | 546.4 us | 543.2 us | -0.0 | 1.06-1.07 |
| go | fib | 2862 | 378.2 us | 377.9 us | 379.1 us | 0.3 | 0.1 | 391.6 us | 379.2 us | 380.5 us | 378.8 us | 379.6 us | 377.6 us | +0.0 | 1.04-1.04 |
| go | fibiter | 78821677 | 15 ns | 15 ns | 15 ns | 0.4 | 0.1 | 15 ns | 15 ns | 14 ns | 15 ns | 15 ns | 14 ns | -0.0 | 1.02-1.02 |
| go | array | 80430 | 14.2 us | 14.2 us | 14.3 us | 0.4 | 0.1 | 14.3 us | 14.4 us | 14.5 us | 14.3 us | 14.3 us | 14.2 us | -0.0 | 1.01-1.01 |
| go | struct | 14850733 | 77 ns | 77 ns | 77 ns | 0.4 | 0.4 | 80 ns | 77 ns | 78 ns | 77 ns | 77 ns | 77 ns | -0.0 | 1.00-1.00 |
| go | memtest | 54 | 21.6 ms | 21.5 ms | 21.6 ms | 0.1 | 0.2 | 21.7 ms | 21.8 ms | 21.7 ms | 21.6 ms | 21.7 ms | 21.5 ms | -0.0 | 1.00-1.00 |
| go | primes | 22 | 52.7 ms | 52.5 ms | 52.9 ms | 0.7 | 0.2 | 55.4 ms | 53.3 ms | 53.2 ms | 52.7 ms | 52.8 ms | 52.2 ms | -0.0 | 1.00-1.00 |
| go | ackermann | 6482 | 176.5 us | 175.9 us | 180.4 us | 2.5 | 0.1 | 182.3 us | 179.3 us | 177.5 us | 177.4 us | 177.5 us | 175.9 us | -0.0 | 1.00-1.00 |
| go | ackermanniter | 19591 | 58.5 us | 58.3 us | 58.6 us | 0.5 | 0.3 | 60.8 us | 59.1 us | 59.2 us | 58.5 us | 58.7 us | 58.1 us | -0.0 | 1.00-1.00 |
| go | digitalroot | 923 | 1.2 ms | 1.2 ms | 1.3 ms | 0.4 | 0.2 | 1.3 ms | 1.3 ms | 1.2 ms | 1.3 ms | 1.2 ms | 1.2 ms | -0.0 | 1.00-1.00 |
| go | factorialiter | 6362728 | 181 ns | 177 ns | 181 ns | 2.2 | 0.1 | 187 ns | 181 ns | 182 ns | 180 ns | 182 ns | 176 ns | -0.0 | 1.00-1.00 |
| go | factorialrec | 4855355 | 237 ns | 236 ns | 237 ns | 0.6 | 0.2 | 242 ns | 241 ns | 238 ns | 237 ns | 239 ns | 236 ns | -0.0 | 1.00-1.00 |
| go | structs | 5360 | 214.4 us | 213.7 us | 214.9 us | 0.6 | 7.2 | 217.3 us | 215.0 us | 221.0 us | 214.5 us | 215.2 us | 214.2 us | -0.0 | 1.00-1.00 |
| go | structserialize | 13160264 | 87 ns | 87 ns | 88 ns | 0.8 | 0.1 | 90 ns | 88 ns | 88 ns | 88 ns | 88 ns | 87 ns | -0.0 | 1.00-1.00 |
| lua/5.4 | count | 53 | 21.5 ms | 21.4 ms | 21.6 ms | 0.6 | - | 22.4 ms | 22.2 ms | 21.7 ms | 21.5 ms | 21.8 ms | 21.9 ms | -0.1 | 1.00-1.00 |
| lua/5.4 | fib | 185 | 6.2 ms | 6.2 ms | 6.2 ms | 0.6 | - | 7.1 ms | 6.3 ms | 6.3 ms | 6.2 ms | 6.9 ms | 6.9 ms | -0.1 | 1.00-1.00 |
| lua/5.4 | fibiter | 3265876 | 353 ns | 322 ns | 370 ns | 13.4 | - | 326 ns | 327 ns | 357 ns | 350 ns | 310 ns | 309 ns | -0.1 | 1.00-1.00 |
| lua/5.4 | array | 3317 | 341.8 us | 341.3 us | 343.8 us | 0.8 | - | 353.1 us | 344.2 us | 343.1 us | 342.6 us | 342.0 us | 339.1 us | -0.1 | 1.00-1.00 |
| lua/5.4 | struct | 315782 | 3.6 us | 3.6 us | 3.6 us | 1.6 | - | 3.6 us | 3.6 us | 3.6 us | 3.6 us | 3.6 us | 3.6 us | -0.1 | 1.00-1.00 |
| lua/5.4 | memtest | 3 | 412.4 ms | 411.3 ms | 415.5 ms | 1.0 | - | - | - | 424.9 ms | 413.5 ms | 411.0 ms | 410.5 ms | -0.9 | 1.00-1.00 |
| lua/5.4 | primes | 4 | 362.3 ms | 354.2 ms | 380.7 ms | 7.3 | - | - | 377.2 ms | 368.4 ms | 366.8 ms | 393.5 ms | 393.1 ms | -1.6 | 1.00-1.00 |
| lua/5.4 | ackermann | 1240 | 928.3 us | 926.5 us | 936.0 us | 1.0 | - | 958.0 us | 935.1 us | 938.3 us | 930.0 us | 939.9 us | 929.6 us | -0.1 | 1.10-1.12 |
| lua/5.4 | ackermanniter | 701 | 1.6 ms | 1.6 ms | 1.6 ms | 0.4 | - | 1.6 ms | 1.7 ms | 1.6 ms | 1.6 ms | 1.7 ms | 1.6 ms | -0.1 | 1.15-1.16 |
| lua/5.4 | digitalroot | 30 | 40.2 ms | 38.7 ms | 42.3 ms | 8.9 | - | 46.3 ms | 39.7 ms | 42.6 ms | 40.4 ms | 40.4 ms | 40.1 ms | -0.2 | 1.16-1.19 |
| lua/5.4 | factorialiter | 311438 | 3.6 us | 3.3 us | 3.7 us | 10.3 | - | 3.8 us | 3.8 us | 3.7 us | 3.6 us | 3.6 us | 3.6 us | -0.1 | 1.10-1.12 |
| lua/5.4 | factorialrec | 155285 | 7.2 us | 6.9 us | 7.4 us | 5.9 | - | 7.2 us | 7.4 us | 7.5 us | 7.1 us | 7.3 us | 7.3 us | -0.1 | 1.07-1.09 |
| lua/5.4 | structs | 245 | 4.7 ms | 4.7 ms | 4.7 ms | 0.3 | - | 4.9 ms | 4.8 ms | 4.7 ms | 4.7 ms | 4.6 ms | 4.6 ms | -0.5 | 1.05-1.06 |
| lua/5.4 | structserialize | 261774 | 4.6 us | 4.5 us | 4.7 us | 2.5 | - | 4.7 us | 4.7 us | 4.6 us | 4.6 us | 4.5 us | 4.4 us | -0.1 | 1.03-1.04 |
| lua/5.5 | count | 124 | 9.6 ms | 9.5 ms | 9.6 ms | 0.4 | - | 9.9 ms | 9.6 ms | 9.6 ms | 9.6 ms | 9.6 ms | 9.5 ms | -0.1 | 1.02-1.02 |
| lua/5.5 | fib | 186 | 6.2 ms | 6.2 ms | 6.2 ms | 1.0 | - | 6.4 ms | 6.3 ms | 6.3 ms | 6.2 ms | 6.2 ms | 6.2 ms | -0.2 | 1.01-1.02 |
| lua/5.5 | fibiter | 3333334 | 344 ns | 342 ns | 389 ns | 13.5 | - | 352 ns | 387 ns | 345 ns | 355 ns | 343 ns | 342 ns | -0.1 | 1.01-1.01 |
| lua/5.5 | array | 3287 | 348.6 us | 343.9 us | 356.8 us | 3.7 | - | 344.6 us | 348.2 us | 347.3 us | 350.2 us | 344.5 us | 343.7 us | -0.1 | 1.00-1.01 |
| lua/5.5 | struct | 313910 | 3.8 us | 3.6 us | 3.8 us | 5.3 | - | 3.8 us | 3.9 us | 3.9 us | 3.8 us | 3.7 us | 3.7 us | -0.1 | 1.00-1.00 |
| lua/5.5 | memtest | 3 | 438.1 ms | 437.1 ms | 439.7 ms | 0.6 | - | - | - | 444.9 ms | 438.5 ms | 433.9 ms | 444.8 ms | -0.9 | 1.00-1.00 |
| lua/5.5 | primes | 4 | 330.5 ms | 320.9 ms | 361.9 ms | 12.4 | - | - | 342.3 ms | 329.0 ms | 335.0 ms | 328.6 ms | 327.5 ms | -1.5 | 1.00-1.00 |
| lua/5.5 | ackermann | 1218 | 948.6 us | 942.6 us | 982.4 us | 4.2 | - | 977.6 us | 948.0 us | 945.0 us | 954.1 us | 950.0 us | 942.6 us | -0.1 | 1.06-1.07 |
| lua/5.5 | ackermanniter | 752 | 1.5 ms | 1.5 ms | 1.5 ms | 0.7 | - | 1.6 ms | 1.8 ms | 1.8 ms | 1.5 ms | 1.5 ms | 1.5 ms | -0.1 | 1.04-1.04 |
| lua/5.5 | digitalroot | 31 | 38.1 ms | 37.5 ms | 50.6 ms | 34.6 | - | 51.0 ms | 38.3 ms | 39.6 ms | 40.6 ms | 37.8 ms | 37.7 ms | -0.1 | 1.02-1.03 |
| lua/5.5 | factorialiter | 333334 | 3.7 us | 3.3 us | 3.8 us | 12.2 | - | 3.6 us | 3.7 us | 3.6 us | 3.6 us | 3.6 us | 3.6 us | -0.2 | 1.02-1.02 |
| lua/5.5 | factorialrec | 145620 | 7.4 us | 7.2 us | 7.5 us | 3.9 | - | 7.5 us | 7.4 us | 7.1 us | 7.4 us | 7.0 us | 6.9 us | -0.1 | 1.01-1.01 |
| lua/5.5 | structs | 244 | 4.7 ms | 4.7 ms | 4.7 ms | 0.3 | - | 4.9 ms | 4.8 ms | 4.7 ms | 4.7 ms | 4.7 ms | 4.7 ms | -0.5 | 1.01-1.01 |
| lua/5.5 | structserialize | 275343 | 4.1 us | 4.0 us | 4.6 us | 14.2 | - | 4.1 us | 4.6 us | 4.2 us | 4.2 us | 4.6 us | 4.5 us | -0.1 | 1.00-1.00 |
| luajit | count | 738 | 1.5 ms | 1.5 ms | 1.6 ms | 0.4 | - | 1.6 ms | 1.6 ms | 1.6 ms | 1.6 ms | 1.6 ms | 1.5 ms | -0.0 | 1.00-1.00 |
| luajit | fib | 1554 | 742.7 us | 740.4 us | 744.8 us | 0.6 | - | 788.3 us | 754.6 us | 742.2 us | 743.3 us | 745.2 us | 741.0 us | -0.0 | 1.00-1.00 |
| luajit | fibiter | 21909840 | 52 ns | 52 ns | 53 ns | 2.1 | - | 53 ns | 53 ns | 54 ns | 53 ns | 53 ns | 52 ns | -0.0 | 1.00-1.00 |
| luajit | array | 85072 | 13.5 us | 13.5 us | 13.6 us | 0.7 | - | 13.6 us | 13.5 us | 13.7 us | 13.5 us | 13.5 us | 13.5 us | -0.0 | 1.00-1.00 |
| luajit | struct | 4059914 | 281 ns | 281 ns | 283 ns | 0.6 | - | 291 ns | 285 ns | 283 ns | 282 ns | 283 ns | 280 ns | -0.0 | 1.00-1.00 |
| luajit | memtest | 43 | 27.1 ms | 26.8 ms | 27.2 ms | 1.4 | - | 28.0 ms | 27.5 ms | 27.2 ms | 27.1 ms | 27.0 ms | 26.7 ms | -0.2 | 1.00-1.00 |
| luajit | primes | 12 | 96.9 ms | 96.8 ms | 97.3 ms | 0.5 | - | 108.8 ms | 100.8 ms | 98.3 ms | 97.5 ms | 92.0 ms | 91.9 ms | -0.5 | 1.06-1.07 |
| luajit | ackermann | 10003 | 110.5 us | 110.5 us | 110.7 us | 0.2 | - | 114.2 us | 112.0 us | 111.1 us | 110.6 us | 111.0 us | 109.9 us | -0.0 | 1.04-1.05 |
| luajit | ackermanniter | 4923 | 233.6 us | 232.5 us | 234.1 us | 0.7 | - | 234.2 us | 233.1 us | 233.1 us | 233.7 us | 189.2 us | 187.7 us | -0.0 | 1.02-1.03 |
| luajit | digitalroot | 135 | 8.6 ms | 8.5 ms | 8.6 ms | 1.0 | - | 8.8 ms | 8.7 ms | 8.6 ms | 8.6 ms | 8.6 ms | 8.5 ms | -0.0 | 1.02-1.02 |
| luajit | factorialiter | 840437 | 1.4 us | 1.4 us | 1.4 us | 0.5 | - | 1.4 us | 1.4 us | 1.4 us | 1.4 us | 1.4 us | 1.4 us | -0.0 | 1.07-1.08 |
| luajit | factorialrec | 518132 | 2.2 us | 2.2 us | 2.2 us | 1.2 | - | 2.3 us | 2.2 us | 2.2 us | 2.2 us | 2.3 us | 2.3 us | -0.0 | 1.04-1.05 |
| luajit | structs | 3334 | 300.9 us | 299.8 us | 301.4 us | 0.5 | - | 303.4 us | 306.2 us | 304.1 us | 301.0 us | 301.1 us | 298.7 us | -0.1 | 0.96-0.97 |
| luajit | structserialize | 4123802 | 279 ns | 278 ns | 280 ns | 0.7 | - | 287 ns | 284 ns | 284 ns | 279 ns | 281 ns | 279 ns | -0.0 | 0.98-0.98 |
| gopher-lua | count | 14 | 201.6 ms | 199.5 ms | 206.8 ms | 3.6 | - | 156.3 ms | 218.2 ms | 204.5 ms | 202.7 ms | 203.7 ms | 208.0 ms | -0.8 | 1.13-1.20 |
| gopher-lua | fib | 90 | 30.0 ms | 29.6 ms | 30.1 ms | 1.7 | - | 33.1 ms | 30.8 ms | 30.7 ms | 29.9 ms | 30.0 ms | 29.8 ms | -0.9 | 1.18-1.26 |
| gopher-lua | fibiter | 190436 | 14.0 us | 13.9 us | 14.3 us | 3.2 | - | 13.1 us | 14.3 us | 14.4 us | 14.0 us | 14.5 us | 13.6 us | -0.7 | 1.09-1.17 |
| gopher-lua | array | 769 | 3.5 ms | 3.4 ms | 3.6 ms | 8.2 | - | 3.5 ms | 3.2 ms | 3.3 ms | 3.5 ms | 3.4 ms | 3.5 ms | -0.8 | 1.05-1.08 |
| gopher-lua | struct | 65572 | 38.9 us | 38.0 us | 39.6 us | 4.1 | - | 40.2 us | 41.1 us | 39.4 us | 38.9 us | 39.0 us | 39.9 us | -1.0 | 1.02-1.03 |
| gopher-lua | memtest | 1 | 3651.4 ms | 3595.3 ms | 3674.8 ms | 2.2 | - | - | - | - | 3643.5 ms | 3515.1 ms | 3435.1 ms | -4.0 | 1.10-1.17 |
| gopher-lua | ackermann | 334 | 7.3 ms | 7.2 ms | 7.3 ms | 1.5 | - | 8.0 ms | 7.3 ms | 7.2 ms | 7.3 ms | 7.1 ms | 7.4 ms | -1.1 | 1.04-1.06 |
| gopher-lua | ackermanniter | 211 | 13.2 ms | 12.5 ms | 13.5 ms | 7.7 | - | 13.5 ms | 13.7 ms | 13.2 ms | 13.0 ms | 13.3 ms | 13.7 ms | -0.7 | 1.02-1.02 |
| gopher-lua | digitalroot | 2 | 1362.3 ms | 1315.8 ms | 1380.8 ms | 4.8 | - | - | - | 1362.7 ms | 1357.5 ms | 1354.9 ms | 1440.8 ms | -0.8 | 1.00-1.01 |
| gopher-lua | structs | 54 | 51.0 ms | 49.1 ms | 52.1 ms | 5.8 | - | 62.3 ms | 49.3 ms | 53.8 ms | 50.8 ms | 47.6 ms | 49.0 ms | -2.2 | 1.00-1.16 |
| gopher-lua | structserialize | 40001 | 67.3 us | 64.4 us | 67.8 us | 5.1 | - | 64.5 us | 64.5 us | 63.8 us | 66.5 us | 65.9 us | 67.0 us | -1.2 | 1.06-1.09 |
| python | count | 13 | 100.4 ms | 99.1 ms | 102.5 ms | 3.4 | - | 107.7 ms | 101.9 ms | 101.0 ms | 101.3 ms | 100.0 ms | 99.6 ms | -0.0 | 1.03-1.04 |
| python | fib | 101 | 12.4 ms | 12.3 ms | 12.5 ms | 1.4 | - | 13.5 ms | 12.8 ms | 12.6 ms | 12.5 ms | 12.4 ms | 12.3 ms | -0.0 | 1.02-1.02 |
| python | fibiter | 1000003 | 1.1 us | 1.1 us | 1.1 us | 1.1 | - | 1.2 us | 1.1 us | 1.1 us | 1.1 us | 1.1 us | 1.1 us | -0.0 | 1.01-1.01 |
| python | array | 1003 | 1.2 ms | 1.2 ms | 1.2 ms | 1.5 | - | 1.3 ms | 1.3 ms | 1.2 ms | 1.2 ms | 1.3 ms | 1.3 ms | -0.1 | 1.01-1.01 |
| python | struct | 199365 | 6.2 us | 6.2 us | 6.3 us | 2.1 | - | 7.1 us | 6.5 us | 6.5 us | 6.3 us | 6.3 us | 6.2 us | -0.1 | 1.13-1.15 |
| python | memtest | 1 | 1812.2 ms | 1801.0 ms | 1834.9 ms | 1.9 | - | - | - | - | 1824.6 ms | 1804.7 ms | 1801.6 ms | -0.1 | 1.13-1.17 |
| python | primes | 1 | 1199.3 ms | 1190.9 ms | 1235.1 ms | 3.7 | - | - | - | - | 1218.5 ms | 1194.8 ms | 1190.6 ms | -0.1 | 1.09-1.10 |
| python | ackermann | 334 | 3.3 ms | 3.3 ms | 3.3 ms | 1.0 | - | 3.7 ms | 3.4 ms | 3.4 ms | 3.3 ms | 3.3 ms | 3.3 ms | -0.0 | 1.06-1.07 |
| python | ackermanniter | 401 | 3.1 ms | 3.1 ms | 3.2 ms | 1.5 | - | 3.4 ms | 3.3 ms | 3.2 ms | 3.1 ms | 3.1 ms | 3.1 ms | -0.0 | 1.04-1.05 |
| python | digitalroot | 14 | 89.3 ms | 88.0 ms | 90.3 ms | 2.7 | - | 101.3 ms | 94.7 ms | 92.0 ms | 90.0 ms | 88.7 ms | 88.5 ms | -0.1 | 1.13-1.16 |
| python | factorialiter | 90415 | 13.3 us | 13.3 us | 13.5 us | 1.8 | - | 14.4 us | 14.1 us | 13.7 us | 13.5 us | 13.6 us | 13.5 us | -0.1 | 1.09-1.11 |
| python | factorialrec | 69446 | 17.6 us | 17.5 us | 17.8 us | 1.7 | - | 19.0 us | 18.2 us | 18.2 us | 17.8 us | 17.6 us | 17.6 us | -0.1 | 1.13-1.15 |
| python | structs | 68 | 18.2 ms | 18.0 ms | 18.2 ms | 1.1 | - | 20.7 ms | 19.1 ms | 18.5 ms | 18.3 ms | 19.3 ms | 19.1 ms | -0.1 | 1.08-1.09 |
| python | structserialize | 88222 | 14.0 us | 13.9 us | 14.1 us | 1.8 | - | 15.0 us | 14.5 us | 14.3 us | 14.1 us | 14.2 us | 14.2 us | -0.0 | 1.05-1.06 |
| cx-vm | count | 34 | 29.5 ms est | 29.4 ms | 29.6 ms | 0.8 | 0.2 | 32.5 ms | 31.0 ms | 30.0 ms | 29.7 ms | - | - | - | 1.04-1.04 |
| cx-vm | fibiter | 828672 | 1.4 us est | 1.4 us | 1.4 us | 0.8 | 28.3 | 1.5 us | 1.4 us | 1.4 us | 1.4 us | - | - | - | 1.02-1.02 |
| cx-vm | array | 549 | 2.1 ms est | 2.1 ms | 2.1 ms | 0.9 | 7.8 | 2.2 ms | 2.2 ms | 2.1 ms | 2.1 ms | - | - | - | 1.01-1.02 |
| cx-vm | struct | 98465 | 11.5 us est | 11.5 us | 11.6 us | 0.5 | 14.3 | 12.5 us | 12.0 us | 11.8 us | 11.6 us | - | - | - | 1.01-1.01 |
| cx-vm | memtest | 1 | 1204.1 ms est | 1198.1 ms | 1206.2 ms | 0.7 | 0.1 | - | - | - | 1210.3 ms | - | - | - | 1.00-1.00 |
| cx-vm | primes | 2 | 716.3 ms est | 714.3 ms | 720.4 ms | 0.9 | 2.3 | - | - | 727.5 ms | 720.1 ms | - | - | - | 1.00-1.00 |
| cx-vm | ackermanniter | 334 | 3.2 ms est | 3.2 ms | 3.2 ms | 0.7 | 10.8 | 3.5 ms | 3.3 ms | 3.3 ms | 3.2 ms | - | - | - | 1.00-1.00 |
| cx-vm | digitalroot | 22 | 52.3 ms est | 52.2 ms | 52.4 ms | 0.3 | 10.3 | 58.6 ms | 54.8 ms | 53.1 ms | 52.6 ms | - | - | - | 1.00-1.00 |
| cx-vm | factorialiter | 148912 | 7.7 us est | 7.7 us | 7.7 us | 0.2 | 6.8 | 8.3 us | 8.0 us | 7.8 us | 7.7 us | - | - | - | 1.00-1.00 |
| cx-vm | structs | 88 | 13.1 ms est | 13.1 ms | 13.1 ms | 0.4 | 0.1 | 14.1 ms | 13.6 ms | 13.4 ms | 13.2 ms | - | - | - | 1.00-1.00 |
| cx-vm | structserialize | 100003 | 10.9 us est | 10.9 us | 11.0 us | 1.3 | 8.8 | 12.3 us | 11.4 us | 11.1 us | 11.0 us | - | - | - | 1.00-1.00 |
| cx-image | count | 28 | 41.2 ms est | 40.8 ms | 41.3 ms | 1.1 | 28.6 | 41.9 ms | 41.4 ms | 41.1 ms | 41.1 ms | - | - | - | 1.06-1.07 |
| cx-image | fibiter | 1000003 | 1.0 us est | 1.0 us | 1.0 us | 0.5 | 3.2 | 1.0 us | 1.0 us | 1.0 us | 1.0 us | - | - | - | 1.04-1.05 |
| cx-image | array | 607 | 1.9 ms est | 1.9 ms | 1.9 ms | 0.4 | 0.3 | 1.9 ms | 1.9 ms | 1.9 ms | 1.9 ms | - | - | - | 1.02-1.03 |
| cx-image | struct | 81435 | 14.0 us est | 14.0 us | 14.0 us | 0.6 | 21.6 | 14.1 us | 14.3 us | 14.2 us | 14.0 us | - | - | - | 1.01-1.02 |
| cx-image | memtest | 1 | 1202.1 ms est | 1199.3 ms | 1206.0 ms | 0.6 | 0.4 | - | - | - | 1203.1 ms | - | - | - | 1.01-1.01 |
| cx-image | primes | 2 | 660.0 ms est | 659.1 ms | 661.3 ms | 0.3 | 1.9 | - | - | 662.3 ms | 660.3 ms | - | - | - | 1.00-1.00 |
| cx-image | ackermanniter | 334 | 3.2 ms est | 3.2 ms | 3.3 ms | 0.6 | 10.0 | 3.3 ms | 3.3 ms | 3.3 ms | 3.2 ms | - | - | - | 1.00-1.00 |
| cx-image | digitalroot | 22 | 53.5 ms est | 53.3 ms | 53.5 ms | 0.3 | 7.7 | 55.8 ms | 54.3 ms | 53.3 ms | 53.5 ms | - | - | - | 1.00-1.00 |
| cx-image | factorialiter | 145470 | 7.9 us est | 7.9 us | 7.9 us | 0.5 | 1.8 | 8.1 us | 8.0 us | 7.9 us | 7.9 us | - | - | - | 1.06-1.07 |
| cx-image | structs | 87 | 13.0 ms est | 13.0 ms | 13.4 ms | 2.9 | 0.3 | 13.2 ms | 13.4 ms | 13.0 ms | 13.1 ms | - | - | - | 1.04-1.04 |
| cx-image | structserialize | 100003 | 10.8 us est | 10.8 us | 10.8 us | 0.5 | 1.1 | 10.9 us | 11.0 us | 10.8 us | 10.8 us | - | - | - | 1.02-1.02 |
| cx-llvm | count | 4001 | 291.2 us est | 290.1 us | 292.0 us | 0.6 | 0.1 | 292.5 us | 291.4 us | 292.7 us | 291.2 us | - | - | - | 1.01-1.01 |
| cx-llvm | fibiter | 202045729 | 5.70 ns est | 5.68 ns | 5.70 ns | 0.4 | 0.1 | 5.70 ns | 5.76 ns | 5.73 ns | 5.70 ns | - | - | - | 1.01-1.01 |
| cx-llvm | array | 168558 | 6.7 us est | 6.7 us | 6.8 us | 0.3 | 0.5 | 6.8 us | 6.7 us | 6.8 us | 6.7 us | - | - | - | 1.00-1.00 |
| cx-llvm | struct | 55112560 | 21 ns est | 21 ns | 21 ns | 0.6 | 0.5 | 21 ns | 21 ns | 21 ns | 21 ns | - | - | - | 1.00-1.00 |
| cx-llvm | memtest | 152 | 7.6 ms est | 7.6 ms | 7.6 ms | 0.3 | 0.2 | 7.8 ms | 7.6 ms | 7.6 ms | 7.6 ms | - | - | - | 1.00-1.00 |
| cx-llvm | primes | 25 | 46.5 ms est | 46.4 ms | 46.6 ms | 0.4 | 0.7 | 48.0 ms | 47.2 ms | 46.4 ms | 46.5 ms | - | - | - | 1.00-1.00 |
| cx-llvm | ackermanniter | 27186 | 42.1 us est | 42.0 us | 42.2 us | 0.4 | 0.4 | 43.5 us | 42.7 us | 42.1 us | 42.1 us | - | - | - | 1.00-1.00 |
| cx-llvm | digitalroot | 1003 | 1.1 ms est | 1.1 ms | 1.1 ms | 0.3 | 0.1 | 1.1 ms | 1.1 ms | 1.1 ms | 1.1 ms | - | - | - | 1.00-1.00 |
| cx-llvm | factorialiter | 10000003 | 104 ns est | 104 ns | 105 ns | 0.8 | 0.6 | 107 ns | 105 ns | 105 ns | 104 ns | - | - | - | 1.00-1.00 |
| cx-llvm | structs | 9487 | 121.0 us est | 120.7 us | 121.5 us | 0.6 | 0.0 | 124.9 us | 122.7 us | 121.7 us | 121.1 us | - | - | - | 1.00-1.00 |
| cx-llvm | structserialize | 296480434 | 3.86 ns est | 3.84 ns | 3.87 ns | 0.8 | 0.5 | 4.03 ns | 3.92 ns | 3.87 ns | 3.86 ns | - | - | - | 1.06-1.07 |
| go-wasm | count | 2583 | 2.0 ms | 2.0 ms | 2.0 ms | 0.4 | - | 2.1 ms | 2.2 ms | 2.0 ms | 2.0 ms | 2.6 ms | 1.3 ms | -0.1 | 1.01-1.03 |
| go-wasm | fib | 3330 | 1.5 ms | 1.5 ms | 1.5 ms | 0.8 | - | 1.7 ms | 1.6 ms | 1.6 ms | 1.5 ms | 1.5 ms | 1.5 ms | -0.1 | 1.06-1.13 |
| go-wasm | fibiter | 68212689 | 75 ns | 74 ns | 81 ns | 8.8 | - | 80 ns | 77 ns | 77 ns | 77 ns | 96 ns | 53 ns | -0.0 | 1.01-1.02 |
| go-wasm | array | 100003 | 48.9 us | 48.7 us | 49.3 us | 1.3 | - | 53.0 us | 51.0 us | 49.8 us | 49.4 us | 63.4 us | 34.2 us | -0.0 | 1.17-1.33 |
| go-wasm | struct | 16425700 | 310 ns | 309 ns | 311 ns | 0.6 | - | 333 ns | 323 ns | 316 ns | 313 ns | 404 ns | 216 ns | -0.1 | 1.14-1.28 |
| go-wasm | memtest | 68 | 76.0 ms | 75.7 ms | 76.0 ms | 0.4 | - | 82.2 ms | 78.8 ms | 77.6 ms | 76.6 ms | 96.0 ms | 55.7 ms | -0.1 | 1.02-1.05 |
| go-wasm | primes | 58 | 89.1 ms | 88.2 ms | 89.9 ms | 1.8 | - | 96.1 ms | 92.5 ms | 90.1 ms | 89.8 ms | 102.2 ms | 75.5 ms | -0.1 | 1.00-1.01 |
| go-wasm | ackermann | 13267 | 388.6 us | 385.8 us | 389.8 us | 1.0 | - | 420.3 us | 410.4 us | 397.6 us | 391.5 us | 388.8 us | 386.5 us | -0.1 | 1.00-1.00 |
| go-wasm | ackermanniter | 16299 | 315.0 us | 314.5 us | 315.6 us | 0.4 | - | 335.6 us | 326.1 us | 320.0 us | 318.1 us | 443.9 us | 186.4 us | -0.1 | 1.00-1.14 |
| go-wasm | digitalroot | 1204 | 4.4 ms | 4.4 ms | 4.4 ms | 1.0 | - | 4.7 ms | 4.6 ms | 4.5 ms | 4.4 ms | 5.7 ms | 3.1 ms | -0.1 | 1.02-1.04 |
| go-wasm | factorialiter | 8019543 | 639 ns | 636 ns | 640 ns | 0.6 | - | 691 ns | 664 ns | 653 ns | 644 ns | 811 ns | 469 ns | -0.1 | 1.00-1.00 |
| go-wasm | factorialrec | 4782473 | 926 ns | 918 ns | 986 ns | 7.2 | - | 1.0 us | 1.0 us | 959 ns | 954 ns | 1.0 us | 858 ns | -0.1 | 1.00-1.00 |
| go-wasm | structs | 9451 | 542.0 us | 541.6 us | 543.0 us | 0.3 | - | 585.0 us | 562.1 us | 553.9 us | 547.1 us | 724.9 us | 362.7 us | -0.1 | 1.00-1.16 |
| go-wasm | structserialize | 17992101 | 285 ns | 281 ns | 285 ns | 1.6 | - | 310 ns | 291 ns | 296 ns | 286 ns | 339 ns | 220 ns | -0.1 | 1.02-1.04 |
| go-wasm/turbofan | count | 3937 | 1.3 ms | 1.3 ms | 1.3 ms | 0.4 | - | 2.5 ms | 1.9 ms | 1.6 ms | 1.5 ms | 1.3 ms | 1.3 ms | -0.6 | 1.00-1.08 |
| go-wasm/turbofan | fib | 3280 | 1.6 ms | 1.5 ms | 1.7 ms | 15.1 | - | 2.9 ms | 2.2 ms | 1.9 ms | 1.7 ms | 1.5 ms | 1.5 ms | -0.5 | 1.02-1.04 |
| go-wasm/turbofan | fibiter | 93391288 | 55 ns | 54 ns | 55 ns | 1.0 | - | 104 ns | 79 ns | 67 ns | 61 ns | 55 ns | 54 ns | -0.6 | 1.00-1.32 |
| go-wasm/turbofan | array | 149466 | 34.3 us | 34.1 us | 35.1 us | 2.9 | - | 64.7 us | 49.5 us | 41.9 us | 38.2 us | 34.0 us | 33.9 us | -0.6 | 1.03-1.08 |
| go-wasm/turbofan | struct | 21523360 | 221 ns | 220 ns | 221 ns | 0.7 | - | 436 ns | 329 ns | 273 ns | 246 ns | 221 ns | 220 ns | -0.7 | 1.03-1.06 |
| go-wasm/turbofan | memtest | 91 | 55.8 ms | 55.7 ms | 57.4 ms | 3.1 | - | 109.3 ms | 82.0 ms | 68.5 ms | 62.1 ms | 55.7 ms | 55.3 ms | -0.6 | 1.04-1.17 |
| go-wasm/turbofan | primes | 64 | 75.8 ms | 75.4 ms | 77.6 ms | 2.9 | - | 148.9 ms | 116.2 ms | 95.7 ms | 84.7 ms | 76.8 ms | 76.1 ms | -0.6 | 1.07-1.15 |
| go-wasm/turbofan | ackermann | 12541 | 405.4 us | 404.7 us | 406.6 us | 0.5 | - | 770.5 us | 589.4 us | 497.4 us | 449.0 us | 402.1 us | 401.9 us | -0.7 | 1.01-1.02 |
| go-wasm/turbofan | ackermanniter | 27046 | 186.9 us | 186.5 us | 187.3 us | 0.4 | - | 357.1 us | 270.5 us | 228.0 us | 207.1 us | 185.6 us | 185.3 us | -0.7 | 1.00-1.00 |
| go-wasm/turbofan | digitalroot | 1628 | 4.0 ms | 3.9 ms | 4.0 ms | 2.4 | - | 6.8 ms | 5.4 ms | 4.8 ms | 4.3 ms | 4.0 ms | 4.0 ms | -0.5 | 1.00-1.00 |
| go-wasm/turbofan | factorialiter | 11191162 | 472 ns | 456 ns | 476 ns | 4.2 | - | 870 ns | 683 ns | 556 ns | 516 ns | 458 ns | 454 ns | -0.6 | 1.00-1.00 |
| go-wasm/turbofan | factorialrec | 5940492 | 843 ns | 821 ns | 982 ns | 19.1 | - | 1.6 us | 1.2 us | 1.0 us | 959 ns | 827 ns | 826 ns | -0.7 | 1.00-1.00 |
| go-wasm/turbofan | structs | 13981 | 365.4 us | 364.6 us | 366.2 us | 0.5 | - | 690.5 us | 527.1 us | 444.5 us | 404.4 us | 362.5 us | 362.8 us | -0.7 | 1.00-1.00 |
| go-wasm/turbofan | structserialize | 20105367 | 251 ns | 229 ns | 252 ns | 9.3 | - | 458 ns | 365 ns | 307 ns | 274 ns | 228 ns | 226 ns | -0.6 | 1.02-1.06 |
| cx-wasm | count | 16 | 363.1 ms est | 358.2 ms | 370.1 ms | 3.3 | - | 462.7 ms | 416.1 ms | 388.8 ms | 382.0 ms | - | - | - | 0.56-0.81 |
| cx-wasm | fibiter | 598673 | 9.3 us est | 9.2 us | 9.4 us | 2.1 | - | 12.3 us | 10.8 us | 10.1 us | 9.8 us | - | - | - | 0.92-0.96 |
| cx-wasm | array | 334 | 14.1 ms est | 13.9 ms | 14.2 ms | 2.0 | - | 19.3 ms | 17.1 ms | 15.5 ms | 14.9 ms | - | - | - | 1.04-1.25 |
| cx-wasm | struct | 128912 | 42.8 us est | 41.9 us | 43.7 us | 4.1 | - | 57.6 us | 52.6 us | 47.0 us | 44.8 us | - | - | - | 1.18-1.32 |
| cx-wasm | memtest | 1 | 14801.2 ms est | 14513.9 ms | 15361.2 ms | 5.7 | - | - | - | - | 15174.9 ms | - | - | - | 1.04-1.28 |
| cx-wasm | primes | 2 | 3323.8 ms est | 3208.9 ms | 3391.0 ms | 5.5 | - | - | - | 4391.3 ms | 3435.5 ms | - | - | - | 1.20-1.39 |
| cx-wasm | ackermanniter | 177 | 30.5 ms est | 30.1 ms | 31.2 ms | 3.6 | - | 42.3 ms | 35.6 ms | 33.5 ms | 32.2 ms | - | - | - | 1.14-1.45 |
| cx-wasm | digitalroot | 12 | 504.6 ms est | 497.9 ms | 509.7 ms | 2.3 | - | 699.6 ms | 587.1 ms | 532.0 ms | 527.4 ms | - | - | - | 1.16-1.40 |
| cx-wasm | factorialiter | 68095 | 80.7 us est | 80.4 us | 81.8 us | 1.8 | - | 108.1 us | 92.6 us | 88.2 us | 84.9 us | - | - | - | 1.11-1.24 |
| cx-wasm | structs | 89 | 67.1 ms est | 62.0 ms | 72.2 ms | 15.2 | - | 87.8 ms | 78.1 ms | 83.0 ms | 70.0 ms | - | - | - | 1.20-1.37 |
| cx-wasm | structserialize | 120004 | 50.0 us est | 44.9 us | 55.0 us | 20.2 | - | 67.0 us | 57.7 us | 50.1 us | 52.8 us | - | - | - | 1.14-1.33 |
| cx-wasm/turbofan | count | 6 | 307.3 ms est | 289.8 ms | 330.0 ms | 13.1 | - | - | 4284.8 ms | 1549.8 ms | 858.6 ms | - | - | - | 1.01-1.01 |
| cx-wasm/turbofan | fibiter | 228637 | 7.9 us est | 7.8 us | 8.0 us | 2.1 | - | 150.4 us | 77.1 us | 40.7 us | 22.4 us | - | - | - | 1.03-1.10 |
| cx-wasm/turbofan | array | 133 | 12.9 ms est | 12.2 ms | 13.3 ms | 8.8 | - | 265.8 ms | 131.7 ms | 69.8 ms | 37.7 ms | - | - | - | 1.08-1.15 |
| cx-wasm/turbofan | struct | 16959 | 94.8 us est | 93.5 us | 103.8 us | 10.9 | - | 2.0 ms | 1.0 ms | 550.1 us | 291.5 us | - | - | - | 1.01-1.02 |
| cx-wasm/turbofan | memtest | 1 | 7771.2 ms est | 7449.7 ms | 7962.1 ms | 6.6 | - | - | - | - | 11053.2 ms | - | - | - | 1.00-1.08 |
| cx-wasm/turbofan | primes | 1 | 3592.3 ms est | 3517.3 ms | 3959.1 ms | 12.3 | - | - | - | - | 6955.2 ms | - | - | - | 1.06-1.16 |
| cx-wasm/turbofan | ackermanniter | 58 | 29.2 ms est | 28.0 ms | 30.1 ms | 7.4 | - | 606.3 ms | 311.0 ms | 158.0 ms | 86.1 ms | - | - | - | 1.01-1.02 |
| cx-wasm/turbofan | digitalroot | 4 | 456.7 ms est | 441.7 ms | 481.1 ms | 8.6 | - | - | 4387.3 ms | 2314.9 ms | 1286.4 ms | - | - | - | 1.00-1.00 |
| cx-wasm/turbofan | factorialiter | 25271 | 71.0 us est | 69.2 us | 81.8 us | 17.8 | - | 1.4 ms | 694.0 us | 374.3 us | 203.5 us | - | - | - | 1.01-1.09 |
| cx-wasm/turbofan | structs | 14 | 129.9 ms est | 125.7 ms | 134.0 ms | 6.4 | - | 4285.3 ms | 1468.6 ms | 674.7 ms | 366.0 ms | - | - | - | 1.00-1.01 |
| cx-wasm/turbofan | structserialize | 18122 | 98.1 us est | 94.8 us | 103.0 us | 8.3 | - | 1.9 ms | 975.6 us | 508.6 us | 280.8 us | - | - | - | 1.07-1.15 |
| tinygo | count | 4001 | 290.9 us | 289.5 us | 291.3 us | 0.6 | 0.2 | 291.9 us | 294.0 us | 292.9 us | 290.7 us | 292.4 us | 290.5 us | -0.0 | 1.27-1.29 |
| tinygo | fib | 4217 | 272.4 us | 271.6 us | 273.6 us | 0.7 | 4.3 | 275.1 us | 275.2 us | 274.5 us | 272.6 us | 272.0 us | 272.1 us | -0.0 | 1.13-1.16 |
| tinygo | fibiter | 231323995 | 4.98 ns | 4.97 ns | 4.99 ns | 0.5 | 0.0 | 5.12 ns | 5.04 ns | 5.00 ns | 4.98 ns | 5.00 ns | 4.97 ns | -0.0 | 1.07-1.09 |
| tinygo | array | 84727 | 13.4 us | 13.4 us | 13.4 us | 0.4 | 1.0 | 13.8 us | 13.6 us | 13.4 us | 13.4 us | 13.5 us | 13.4 us | -0.0 | 1.04-1.05 |
| tinygo | struct | 44827038 | 20 ns | 20 ns | 20 ns | 0.6 | 0.8 | 20 ns | 20 ns | 26 ns | 20 ns | 20 ns | 20 ns | -0.0 | 1.02-1.02 |
| tinygo | memtest | 139 | 8.3 ms | 8.2 ms | 8.3 ms | 0.6 | 0.1 | 8.6 ms | 8.4 ms | 8.3 ms | 8.3 ms | 8.3 ms | 8.2 ms | -0.0 | 1.01-1.01 |
| tinygo | primes | 25 | 46.4 ms | 46.4 ms | 46.6 ms | 0.5 | 0.3 | 47.7 ms | 47.1 ms | 46.7 ms | 46.4 ms | 46.6 ms | 46.3 ms | -0.0 | 1.01-1.01 |
| tinygo | ackermann | 27320 | 41.8 us | 41.7 us | 41.9 us | 0.4 | 4.1 | 43.0 us | 42.3 us | 42.2 us | 41.8 us | 42.0 us | 41.7 us | -0.0 | 1.00-1.00 |
| tinygo | ackermanniter | 28804 | 39.8 us | 39.6 us | 39.9 us | 0.8 | 4.3 | 42.6 us | 39.9 us | 40.0 us | 39.8 us | 47.4 us | 38.9 us | -0.0 | 1.00-1.00 |
| tinygo | digitalroot | 1204 | 977.8 us | 977.3 us | 979.4 us | 0.2 | 0.3 | 1.0 ms | 990.0 us | 982.8 us | 978.5 us | 979.6 us | 972.4 us | -0.0 | 1.00-1.00 |
| tinygo | factorialiter | 10000003 | 107 ns | 107 ns | 107 ns | 0.2 | 2.4 | 107 ns | 109 ns | 107 ns | 107 ns | 107 ns | 106 ns | -0.0 | 1.00-1.00 |
| tinygo | factorialrec | 13029346 | 88 ns | 88 ns | 88 ns | 0.2 | 0.1 | 88 ns | 89 ns | 88 ns | 88 ns | 88 ns | 87 ns | -0.0 | 1.00-1.00 |
| tinygo | structs | 7607 | 151.3 us | 150.8 us | 151.5 us | 0.5 | 7.4 | 151.8 us | 153.6 us | 151.6 us | 151.3 us | 150.1 us | 150.4 us | -0.0 | 1.00-1.00 |
| tinygo | structserialize | 259080939 | 4.43 ns | 4.43 ns | 4.45 ns | 0.5 | 0.2 | 4.60 ns | 4.51 ns | 4.44 ns | 4.44 ns | 4.45 ns | 4.42 ns | -0.0 | 1.00-1.08 |
| tinygo-wasm | count | 8420 | 427.1 us | 426.2 us | 427.9 us | 0.4 | - | 456.6 us | 441.0 us | 434.1 us | 430.9 us | 559.8 us | 291.5 us | -0.0 | 1.07-1.11 |
| tinygo-wasm | fib | 8829 | 408.0 us | 407.6 us | 408.5 us | 0.2 | - | 436.3 us | 422.7 us | 414.2 us | 411.7 us | 407.6 us | 406.6 us | -0.0 | 1.02-1.03 |
| tinygo-wasm | fibiter | 418869226 | 8.60 ns | 8.59 ns | 8.64 ns | 0.6 | - | 9.20 ns | 8.96 ns | 8.76 ns | 8.68 ns | 12 ns | 5.68 ns | -0.0 | 1.00-1.08 |
| tinygo-wasm | array | 209191 | 17.3 us | 17.2 us | 17.4 us | 1.2 | - | 18.8 us | 17.9 us | 17.6 us | 17.5 us | 21.5 us | 13.1 us | -0.0 | 1.07-1.12 |
| tinygo-wasm | struct | 41385872 | 86 ns | 86 ns | 87 ns | 0.6 | - | 93 ns | 90 ns | 88 ns | 87 ns | 117 ns | 59 ns | -0.0 | 1.05-1.08 |
| tinygo-wasm | memtest | 159 | 22.8 ms | 22.7 ms | 22.8 ms | 0.4 | - | 24.7 ms | 23.6 ms | 23.1 ms | 23.0 ms | 30.2 ms | 15.3 ms | -0.0 | 1.01-1.02 |
| tinygo-wasm | primes | 58 | 62.7 ms | 62.5 ms | 62.8 ms | 0.4 | - | 66.5 ms | 65.1 ms | 63.4 ms | 63.2 ms | 73.8 ms | 51.3 ms | -0.0 | 1.00-1.00 |
| tinygo-wasm | ackermann | 46249 | 78.0 us | 78.0 us | 78.1 us | 0.1 | - | 82.5 us | 80.8 us | 79.2 us | 78.7 us | 78.0 us | 77.9 us | -0.0 | 1.00-1.00 |
| tinygo-wasm | ackermanniter | 40001 | 91.5 us | 90.6 us | 99.9 us | 10.2 | - | 96.6 us | 94.0 us | 93.2 us | 93.6 us | 114.0 us | 67.3 us | -0.0 | 1.00-1.00 |
| tinygo-wasm | digitalroot | 1003 | 3.3 ms | 3.3 ms | 3.3 ms | 0.2 | - | 3.6 ms | 3.4 ms | 3.4 ms | 3.3 ms | 5.0 ms | 1.6 ms | -0.0 | 1.00-1.00 |
| tinygo-wasm | factorialiter | 15009240 | 240 ns | 238 ns | 240 ns | 0.6 | - | 255 ns | 247 ns | 243 ns | 241 ns | 383 ns | 97 ns | -0.0 | 1.00-1.00 |
| tinygo-wasm | factorialrec | 18833143 | 192 ns | 191 ns | 1.1 us | 450.2 | - | 205 ns | 200 ns | 196 ns | 366 ns | 272 ns | 111 ns | -0.0 | 1.00-1.00 |
| tinygo-wasm | structs | 14168 | 254.3 us | 253.9 us | 255.0 us | 0.4 | - | 286.3 us | 262.8 us | 260.3 us | 256.7 us | 311.9 us | 196.5 us | -0.0 | 1.00-1.00 |
| tinygo-wasm | structserialize | 601629715 | 5.98 ns | 5.97 ns | 5.99 ns | 0.3 | - | 6.34 ns | 6.17 ns | 6.09 ns | 6.03 ns | 6.55 ns | 5.36 ns | -0.0 | 1.07-1.12 |
| tinygo-wasm/turbofan | count | 18697 | 297.9 us | 293.7 us | 298.1 us | 1.5 | - | 355.8 us | 323.7 us | 307.7 us | 303.4 us | 295.6 us | 295.5 us | -0.2 | 1.02-1.17 |
| tinygo-wasm/turbofan | fib | 21813 | 254.9 us | 254.6 us | 255.3 us | 0.2 | - | 305.8 us | 280.0 us | 266.9 us | 260.7 us | 254.6 us | 254.5 us | -0.2 | 1.05-1.10 |
| tinygo-wasm/turbofan | fibiter | 971990340 | 5.69 ns | 5.69 ns | 5.70 ns | 0.2 | - | 6.82 ns | 6.24 ns | 5.96 ns | 5.83 ns | 5.68 ns | 5.69 ns | -0.2 | 1.00-1.01 |
| tinygo-wasm/turbofan | array | 424995 | 13.2 us | 13.2 us | 13.2 us | 0.2 | - | 15.7 us | 14.5 us | 13.8 us | 13.5 us | 13.1 us | 13.1 us | -0.2 | 1.00-1.00 |
| tinygo-wasm/turbofan | struct | 93030633 | 59 ns | 59 ns | 59 ns | 0.3 | - | 71 ns | 65 ns | 62 ns | 61 ns | 59 ns | 59 ns | -0.2 | 1.00-1.00 |
| tinygo-wasm/turbofan | memtest | 334 | 15.4 ms | 15.4 ms | 15.4 ms | 0.1 | - | 18.6 ms | 17.0 ms | 16.2 ms | 15.8 ms | 15.4 ms | 15.4 ms | -0.2 | 1.08-1.15 |
| tinygo-wasm/turbofan | primes | 103 | 51.1 ms | 51.0 ms | 51.2 ms | 0.2 | - | 62.7 ms | 56.6 ms | 53.7 ms | 52.3 ms | 50.9 ms | 50.8 ms | -0.2 | 1.03-1.07 |
| tinygo-wasm/turbofan | ackermann | 100003 | 50.8 us | 50.8 us | 50.9 us | 0.2 | - | 62.2 us | 56.4 us | 53.5 us | 52.1 us | 50.7 us | 50.7 us | -0.2 | 1.00-1.01 |
| tinygo-wasm/turbofan | ackermanniter | 88573 | 62.3 us | 62.3 us | 62.5 us | 0.4 | - | 74.6 us | 68.4 us | 65.3 us | 63.8 us | 62.2 us | 62.1 us | -0.2 | 1.05-1.11 |
| tinygo-wasm/turbofan | digitalroot | 3334 | 1.6 ms | 1.6 ms | 1.6 ms | 0.4 | - | 1.9 ms | 1.8 ms | 1.7 ms | 1.7 ms | 1.6 ms | 1.6 ms | -0.2 | 1.02-1.08 |
| tinygo-wasm/turbofan | factorialiter | 57150414 | 98 ns | 98 ns | 98 ns | 0.2 | - | 117 ns | 107 ns | 102 ns | 100 ns | 97 ns | 97 ns | -0.2 | 1.00-1.01 |
| tinygo-wasm/turbofan | factorialrec | 50012639 | 112 ns | 111 ns | 112 ns | 0.2 | - | 134 ns | 122 ns | 117 ns | 114 ns | 118 ns | 111 ns | -0.2 | 1.00-1.00 |
| tinygo-wasm/turbofan | structs | 28116 | 197.1 us | 195.1 us | 201.4 us | 3.2 | - | 236.3 us | 214.6 us | 204.8 us | 201.7 us | 196.9 us | 196.6 us | -0.2 | 1.01-1.02 |
| tinygo-wasm/turbofan | structserialize | 1000000003 | 5.38 ns | 5.38 ns | 5.39 ns | 0.1 | - | 6.51 ns | 5.94 ns | 5.65 ns | 5.51 ns | 5.38 ns | 5.37 ns | -0.2 | 1.00-1.00 |
| c-wasm | count | 7627 | 429.4 us | 428.5 us | 429.5 us | 0.2 | - | 461.8 us | 442.8 us | 437.1 us | 433.1 us | 561.6 us | 298.4 us | -0.0 | 1.00-1.00 |
| c-wasm | fib | 8086 | 408.9 us | 408.3 us | 411.7 us | 0.8 | - | 442.2 us | 423.6 us | 416.3 us | 413.1 us | 407.6 us | 406.7 us | -0.0 | 1.03-1.05 |
| c-wasm | fibiter | 333333334 | 8.62 ns | 8.60 ns | 8.79 ns | 2.2 | - | 9.44 ns | 9.06 ns | 8.78 ns | 8.74 ns | 12 ns | 5.44 ns | -0.0 | 1.01-1.02 |
| c-wasm | array | 190455 | 17.3 us | 17.3 us | 17.4 us | 0.6 | - | 18.7 us | 17.9 us | 17.7 us | 17.5 us | 21.6 us | 13.2 us | -0.0 | 1.06-1.11 |
| c-wasm | struct | 33333334 | 87 ns | 86 ns | 87 ns | 1.0 | - | 94 ns | 91 ns | 89 ns | 88 ns | 114 ns | 60 ns | -0.0 | 1.02-1.04 |
| c-wasm | memtest | 149 | 22.2 ms | 22.2 ms | 22.3 ms | 0.4 | - | 23.8 ms | 23.0 ms | 22.7 ms | 22.4 ms | 30.2 ms | 14.2 ms | -0.0 | 1.01-1.01 |
| c-wasm | primes | 52 | 63.4 ms | 63.0 ms | 123.9 ms | 96.0 | - | 69.3 ms | 65.5 ms | 64.5 ms | 76.0 ms | 93.9 ms | 51.8 ms | -0.0 | 1.00-1.00 |
| c-wasm | ackermann | 41934 | 78.4 us | 78.3 us | 78.5 us | 0.3 | - | 83.9 us | 81.2 us | 80.0 us | 79.1 us | 78.5 us | 78.5 us | -0.0 | 1.00-1.00 |
| c-wasm | ackermanniter | 33334 | 91.9 us | 91.4 us | 102.3 us | 11.9 | - | 98.7 us | 95.0 us | 93.2 us | 94.8 us | 121.3 us | 62.4 us | -0.0 | 1.00-1.00 |
| c-wasm | digitalroot | 996 | 3.3 ms | 3.3 ms | 3.3 ms | 0.6 | - | 3.6 ms | 3.4 ms | 3.4 ms | 3.3 ms | 5.0 ms | 1.6 ms | -0.0 | 1.00-1.00 |
| c-wasm | factorialiter | 16711791 | 197 ns | 196 ns | 197 ns | 0.6 | - | 212 ns | 385 ns | 200 ns | 199 ns | 277 ns | 116 ns | -0.0 | 1.00-1.00 |
| c-wasm | factorialrec | 17018365 | 193 ns | 192 ns | 193 ns | 0.6 | - | 207 ns | 199 ns | 197 ns | 195 ns | 273 ns | 112 ns | -0.0 | 1.02-1.04 |
| c-wasm | structs | 14781 | 222.7 us | 222.5 us | 226.1 us | 1.6 | - | 238.6 us | 230.6 us | 226.8 us | 225.4 us | 271.8 us | 173.2 us | -0.0 | 1.00-1.01 |
| c-wasm | structserialize | 641398785 | 5.13 ns | 5.12 ns | 5.13 ns | 0.1 | - | 5.51 ns | 5.28 ns | 5.23 ns | 5.18 ns | 5.72 ns | 4.58 ns | -0.0 | 1.00-1.00 |
| c-wasm/turbofan | count | 18145 | 298.7 us | 298.2 us | 299.0 us | 0.3 | - | 323.5 us | 314.1 us | 305.2 us | 301.8 us | 299.8 us | 299.8 us | -0.0 | 1.00-1.00 |
| c-wasm/turbofan | fib | 18488 | 293.9 us | 293.5 us | 294.8 us | 0.4 | - | 321.3 us | 306.4 us | 300.1 us | 297.1 us | 293.8 us | 294.3 us | -0.0 | 1.00-1.00 |
| c-wasm/turbofan | fibiter | 994394373 | 5.44 ns | 5.43 ns | 5.45 ns | 0.4 | - | 5.90 ns | 5.67 ns | 5.57 ns | 5.50 ns | 5.43 ns | 5.43 ns | -0.0 | 1.04-1.18 |
| c-wasm/turbofan | array | 412884 | 13.2 us | 13.2 us | 13.2 us | 0.2 | - | 14.3 us | 13.7 us | 13.5 us | 13.3 us | 13.2 us | 13.1 us | -0.0 | 1.02-1.04 |
| c-wasm/turbofan | struct | 91207629 | 59 ns | 59 ns | 60 ns | 0.5 | - | 65 ns | 62 ns | 61 ns | 60 ns | 59 ns | 59 ns | -0.0 | 1.00-1.00 |
| c-wasm/turbofan | memtest | 334 | 14.2 ms | 14.2 ms | 14.2 ms | 0.2 | - | 15.6 ms | 15.0 ms | 14.5 ms | 14.4 ms | 14.2 ms | 14.2 ms | -0.0 | 1.00-1.08 |
| c-wasm/turbofan | primes | 103 | 52.0 ms | 51.9 ms | 52.1 ms | 0.4 | - | 56.8 ms | 54.3 ms | 53.1 ms | 52.5 ms | 51.9 ms | 51.9 ms | -0.0 | 1.01-1.03 |
| c-wasm/turbofan | ackermann | 87489 | 61.8 us | 61.8 us | 61.9 us | 0.2 | - | 67.2 us | 64.4 us | 63.2 us | 62.5 us | 61.9 us | 61.8 us | -0.0 | 1.04-1.11 |
| c-wasm/turbofan | ackermanniter | 87073 | 62.1 us | 62.1 us | 62.2 us | 0.2 | - | 67.7 us | 64.7 us | 63.4 us | 62.8 us | 62.2 us | 62.4 us | -0.0 | 1.02-1.04 |
| c-wasm/turbofan | digitalroot | 3334 | 1.6 ms | 1.6 ms | 1.6 ms | 0.4 | - | 1.7 ms | 1.6 ms | 1.6 ms | 1.6 ms | 1.6 ms | 1.6 ms | -0.0 | 1.02-1.04 |
| c-wasm/turbofan | factorialiter | 46915757 | 116 ns | 115 ns | 116 ns | 0.5 | - | 125 ns | 122 ns | 118 ns | 117 ns | 116 ns | 116 ns | -0.0 | 1.02-1.04 |
| c-wasm/turbofan | factorialrec | 48418644 | 112 ns | 112 ns | 112 ns | 0.2 | - | 122 ns | 117 ns | 114 ns | 113 ns | 112 ns | 112 ns | -0.0 | 1.00-1.00 |
| c-wasm/turbofan | structs | 31029 | 173.9 us | 173.5 us | 174.6 us | 0.6 | - | 188.2 us | 182.0 us | 177.5 us | 175.8 us | 173.9 us | 173.6 us | -0.0 | 1.00-1.00 |
| c-wasm/turbofan | structserialize | 1073741824 | 4.59 ns | 4.58 ns | 4.59 ns | 0.2 | - | 5.03 ns | 4.82 ns | 4.69 ns | 4.64 ns | 4.59 ns | 4.59 ns | -0.0 | 1.12-1.24 |
| lua-wasm | count | 190 | 24.1 ms | 24.1 ms | 24.2 ms | 0.5 | - | 25.7 ms | 25.0 ms | 24.4 ms | 24.3 ms | 24.2 ms | 24.1 ms | -0.0 | 1.13-1.24 |
| lua-wasm | fib | 329 | 13.8 ms | 13.8 ms | 14.1 ms | 2.4 | - | 14.8 ms | 14.4 ms | 14.1 ms | 14.0 ms | 13.9 ms | 13.8 ms | -0.0 | 1.03-1.05 |
| lua-wasm | fibiter | 5762821 | 789 ns | 788 ns | 793 ns | 0.7 | - | 844 ns | 807 ns | 804 ns | 796 ns | 800 ns | 798 ns | -0.0 | 1.00-1.01 |
| lua-wasm | array | 4652 | 979.6 us | 977.3 us | 988.9 us | 1.2 | - | 1.0 ms | 1.0 ms | 1.0 ms | 988.2 us | 982.8 us | 979.5 us | -0.0 | 1.03-1.32 |
| lua-wasm | struct | 789684 | 5.9 us | 5.6 us | 5.9 us | 4.0 | - | 6.2 us | 6.8 us | 5.8 us | 5.9 us | 6.0 us | 6.0 us | -0.0 | 1.06-1.13 |
| lua-wasm | memtest | 4 | 1146.3 ms | 1145.6 ms | 1159.7 ms | 1.2 | - | - | 1201.9 ms | 1171.1 ms | 1157.5 ms | 1141.9 ms | 1136.5 ms | -0.5 | 1.01-1.03 |
| lua-wasm | primes | 7 | 714.1 ms | 713.4 ms | 716.3 ms | 0.4 | - | - | 785.3 ms | 732.9 ms | 719.5 ms | 707.8 ms | 707.0 ms | -0.8 | 1.00-1.00 |
| lua-wasm | ackermann | 1839 | 2.5 ms | 2.5 ms | 2.5 ms | 0.6 | - | 2.6 ms | 2.6 ms | 2.5 ms | 2.5 ms | 2.4 ms | 2.4 ms | -0.0 | 1.00-1.00 |
| lua-wasm | ackermanniter | 1204 | 3.9 ms | 3.9 ms | 3.9 ms | 0.2 | - | 4.1 ms | 4.0 ms | 4.0 ms | 4.0 ms | 4.0 ms | 3.9 ms | -0.0 | 1.00-1.00 |
| lua-wasm | digitalroot | 55 | 84.5 ms | 84.3 ms | 84.6 ms | 0.4 | - | 89.9 ms | 87.0 ms | 87.1 ms | 85.1 ms | 84.9 ms | 84.5 ms | -0.0 | 1.00-1.08 |
| lua-wasm | factorialiter | 687831 | 6.5 us | 6.4 us | 6.7 us | 3.6 | - | 6.8 us | 6.8 us | 6.6 us | 6.6 us | 6.5 us | 6.5 us | -0.0 | 1.01-1.02 |
| lua-wasm | factorialrec | 288803 | 15.8 us | 15.8 us | 16.4 us | 3.9 | - | 16.8 us | 16.4 us | 16.0 us | 16.1 us | 15.4 us | 15.4 us | -0.0 | 1.00-1.00 |
| lua-wasm | structs | 531 | 8.6 ms | 8.6 ms | 8.8 ms | 2.6 | - | 9.2 ms | 8.9 ms | 8.7 ms | 8.7 ms | 8.6 ms | 8.5 ms | -0.2 | 1.00-1.00 |
| lua-wasm | structserialize | 468313 | 9.7 us | 9.7 us | 9.8 us | 1.9 | - | 10.5 us | 10.0 us | 9.8 us | 9.8 us | 9.6 us | 9.6 us | -0.0 | 1.00-1.00 |
| lua-wasm/turbofan | count | 410 | 13.5 ms | 13.4 ms | 13.5 ms | 0.4 | - | 17.7 ms | 15.5 ms | 14.5 ms | 14.0 ms | 13.4 ms | 13.4 ms | -0.2 | 1.12-1.26 |
| lua-wasm/turbofan | fib | 556 | 9.7 ms | 9.7 ms | 10.1 ms | 4.1 | - | 12.8 ms | 11.3 ms | 10.5 ms | 10.2 ms | 9.8 ms | 9.8 ms | -0.2 | 1.02-1.05 |
| lua-wasm/turbofan | fibiter | 10000003 | 511 ns | 492 ns | 540 ns | 9.3 | - | 693 ns | 607 ns | 536 ns | 531 ns | 493 ns | 492 ns | -0.2 | 1.00-1.01 |
| lua-wasm/turbofan | array | 7658 | 717.7 us | 715.5 us | 721.9 us | 0.9 | - | 947.0 us | 830.3 us | 773.5 us | 744.8 us | 722.4 us | 719.4 us | -0.2 | 1.00-1.00 |
| lua-wasm/turbofan | struct | 953498 | 5.6 us | 5.6 us | 7.5 us | 33.7 | - | 9.3 us | 6.5 us | 6.1 us | 6.2 us | 7.0 us | 7.1 us | -0.2 | 1.00-1.00 |
| lua-wasm/turbofan | memtest | 9 | 647.6 ms | 647.4 ms | 650.2 ms | 0.4 | - | 879.9 ms | 765.9 ms | 702.2 ms | 671.1 ms | 642.5 ms | 642.5 ms | -0.5 | 1.00-1.00 |
| lua-wasm/turbofan | primes | 12 | 489.1 ms | 483.6 ms | 497.6 ms | 2.9 | - | 726.5 ms | 568.0 ms | 536.0 ms | 506.8 ms | 482.0 ms | 481.2 ms | -0.7 | 1.00-1.00 |
| lua-wasm/turbofan | ackermann | 3334 | 1.5 ms | 1.5 ms | 1.9 ms | 25.2 | - | 2.0 ms | 1.9 ms | 1.6 ms | 1.6 ms | 1.9 ms | 1.9 ms | -0.2 | 1.00-1.00 |
| lua-wasm/turbofan | ackermanniter | 2019 | 2.7 ms | 2.7 ms | 2.7 ms | 0.4 | - | 3.6 ms | 3.5 ms | 3.4 ms | 2.8 ms | 2.7 ms | 2.7 ms | -0.2 | 1.00-1.08 |
| lua-wasm/turbofan | digitalroot | 93 | 58.2 ms | 56.0 ms | 60.1 ms | 7.0 | - | 78.4 ms | 70.7 ms | 63.0 ms | 60.3 ms | 57.5 ms | 57.3 ms | -0.2 | 1.02-1.06 |
| lua-wasm/turbofan | factorialiter | 1000003 | 4.9 us | 4.8 us | 5.4 us | 13.8 | - | 6.5 us | 5.6 us | 5.7 us | 5.3 us | 5.4 us | 5.4 us | -0.2 | 1.07-1.14 |
| lua-wasm/turbofan | factorialrec | 523715 | 10.6 us | 10.5 us | 10.9 us | 3.2 | - | 13.8 us | 12.6 us | 11.6 us | 11.0 us | 10.9 us | 10.9 us | -0.2 | 1.01-1.02 |
| lua-wasm/turbofan | structs | 642 | 8.6 ms | 8.6 ms | 8.6 ms | 0.4 | - | 11.4 ms | 9.9 ms | 9.2 ms | 8.9 ms | 8.5 ms | 8.5 ms | -0.3 | 1.00-1.00 |
| lua-wasm/turbofan | structserialize | 823241 | 6.7 us | 6.6 us | 6.8 us | 2.9 | - | 9.9 us | 7.7 us | 8.3 us | 7.0 us | 7.8 us | 7.8 us | -0.2 | 1.00-1.00 |
| cx-llvm-wasm | count | 6023 | 563.6 us est | 561.8 us | 567.0 us | 0.9 | - | 607.8 us | 579.4 us | 574.2 us | 569.3 us | - | - | - | 1.00-1.00 |
| cx-llvm-wasm | fibiter | 276740985 | 12 ns est | 12 ns | 12 ns | 0.4 | - | 13 ns | 13 ns | 12 ns | 12 ns | - | - | - | 1.00-1.08 |
| cx-llvm-wasm | array | 305739 | 11.2 us est | 11.1 us | 11.4 us | 2.5 | - | 11.8 us | 11.6 us | 11.4 us | 11.3 us | - | - | - | 1.07-1.11 |
| cx-llvm-wasm | struct | 25987315 | 131 ns est | 130 ns | 131 ns | 0.4 | - | 142 ns | 137 ns | 135 ns | 132 ns | - | - | - | 1.03-1.04 |
| cx-llvm-wasm | memtest | 139 | 24.4 ms est | 24.3 ms | 25.5 ms | 4.8 | - | 26.3 ms | 25.5 ms | 24.8 ms | 24.9 ms | - | - | - | 1.01-1.02 |
| cx-llvm-wasm | primes | 54 | 63.2 ms est | 62.9 ms | 63.3 ms | 0.6 | - | 68.5 ms | 65.2 ms | 64.1 ms | 63.7 ms | - | - | - | 1.00-1.01 |
| cx-llvm-wasm | ackermanniter | 40001 | 80.7 us est | 80.6 us | 81.8 us | 1.5 | - | 86.9 us | 84.8 us | 82.8 us | 81.6 us | - | - | - | 1.00-1.00 |
| cx-llvm-wasm | digitalroot | 673 | 5.0 ms est | 5.0 ms | 5.1 ms | 0.9 | - | 5.5 ms | 5.2 ms | 5.1 ms | 5.1 ms | - | - | - | 1.06-1.13 |
| cx-llvm-wasm | factorialiter | 7928459 | 399 ns est | 398 ns | 409 ns | 2.7 | - | 430 ns | 422 ns | 413 ns | 404 ns | - | - | - | 1.10-1.16 |
| cx-llvm-wasm | structs | 10003 | 345.1 us est | 334.3 us | 347.4 us | 3.8 | - | 358.3 us | 357.8 us | 339.6 us | 344.8 us | - | - | - | 1.06-1.14 |
| cx-llvm-wasm | structserialize | 572009241 | 5.93 ns est | 5.92 ns | 5.94 ns | 0.4 | - | 6.32 ns | 6.14 ns | 6.04 ns | 5.98 ns | - | - | - | 1.12-1.20 |
| cx-llvm-wasm/turbofan | count | 16785 | 298.9 us est | 298.6 us | 299.8 us | 0.4 | - | 320.1 us | 309.5 us | 304.0 us | 301.7 us | - | - | - | 1.05-1.12 |
| cx-llvm-wasm/turbofan | fibiter | 909686935 | 5.52 ns est | 5.51 ns | 5.53 ns | 0.3 | - | 5.98 ns | 5.71 ns | 5.62 ns | 5.57 ns | - | - | - | 1.02-1.04 |
| cx-llvm-wasm/turbofan | array | 761177 | 6.6 us est | 6.6 us | 6.6 us | 0.3 | - | 7.0 us | 6.8 us | 6.7 us | 6.6 us | - | - | - | 1.00-1.01 |
| cx-llvm-wasm/turbofan | struct | 74186367 | 68 ns est | 68 ns | 68 ns | 0.3 | - | 74 ns | 70 ns | 69 ns | 68 ns | - | - | - | 1.00-1.00 |
| cx-llvm-wasm/turbofan | memtest | 334 | 14.5 ms est | 14.4 ms | 14.5 ms | 0.3 | - | 15.7 ms | 15.1 ms | 14.7 ms | 14.6 ms | - | - | - | 1.00-1.00 |
| cx-llvm-wasm/turbofan | primes | 99 | 51.0 ms est | 50.9 ms | 51.1 ms | 0.3 | - | 54.7 ms | 53.0 ms | 51.9 ms | 51.4 ms | - | - | - | 1.02-1.05 |
| cx-llvm-wasm/turbofan | ackermanniter | 97635 | 51.2 us est | 51.1 us | 51.3 us | 0.4 | - | 54.9 us | 53.1 us | 54.0 us | 51.7 us | - | - | - | 1.01-1.08 |
| cx-llvm-wasm/turbofan | digitalroot | 3158 | 1.6 ms est | 1.6 ms | 1.6 ms | 0.2 | - | 1.7 ms | 1.7 ms | 1.6 ms | 1.6 ms | - | - | - | 1.01-1.03 |
| cx-llvm-wasm/turbofan | factorialiter | 50355611 | 98 ns est | 98 ns | 98 ns | 0.4 | - | 105 ns | 102 ns | 100 ns | 99 ns | - | - | - | 1.03-1.06 |
| cx-llvm-wasm/turbofan | structs | 25910 | 193.3 us est | 192.7 us | 193.5 us | 0.4 | - | 205.9 us | 199.7 us | 196.7 us | 194.9 us | - | - | - | 1.01-1.01 |
| cx-llvm-wasm/turbofan | structserialize | 942429153 | 5.31 ns est | 5.31 ns | 5.34 ns | 0.7 | - | 5.71 ns | 5.51 ns | 5.41 ns | 5.37 ns | - | - | - | 1.00-1.00 |

## Notes

* go-wasm/turbofan: start up 1.076632896s, runs capped at 10s, under 100x start up
* cx-wasm: start up 550.096613ms, runs capped at 10s, under 100x start up
* cx-wasm/turbofan: start up 6.613419403s, runs capped at 10s, under 100x start up
* tinygo-wasm/turbofan: start up 193.908767ms, runs capped at 10s, under 100x start up
* lua-wasm/turbofan: start up 391.710895ms, runs capped at 10s, under 100x start up

## Empty program

| form | layout | start to exit | start to S |
|---|---|---:|---:|
| c | a | 469.8 us | 395.7 us |
| c | b | 663.7 us | 548.7 us |
| c-wasm | a | 57.9 ms | 53.7 ms |
| c-wasm/turbofan | a | 95.7 ms | 90.4 ms |
| cx-image | a | 1.3 ms | - |
| cx-image | b | 1.7 ms | - |
| cx-llvm | a | 563.6 us | - |
| cx-llvm | b | 818.9 us | - |
| cx-llvm-wasm | a | 59.5 ms | - |
| cx-llvm-wasm/turbofan | a | 88.2 ms | - |
| cx-vm | a | 13.6 ms | - |
| cx-vm | b | 12.8 ms | - |
| cx-wasm | a | 550.1 ms | - |
| cx-wasm/turbofan | a | 6613.4 ms | - |
| go | a | 1.2 ms | 928.6 us |
| go | b | 1.3 ms | 1.1 ms |
| go-wasm | a | 90.3 ms | 81.1 ms |
| go-wasm/turbofan | a | 1076.6 ms | 1012.3 ms |
| gopher-lua | a | 47.1 ms | 2.6 ms |
| lua-wasm | a | 80.1 ms | 66.4 ms |
| lua-wasm/turbofan | a | 391.7 ms | 374.2 ms |
| lua/5.4 | a | 1.1 ms | 984.5 us |
| lua/5.5 | a | 1.3 ms | 1.1 ms |
| luajit | a | 1.2 ms | 983.1 us |
| python | a | 21.6 ms | 17.7 ms |
| tinygo | a | 371.2 us | 319.2 us |
| tinygo | b | 501.8 us | 435.2 us |
| tinygo-wasm | a | 63.3 ms | 59.4 ms |
| tinygo-wasm/turbofan | a | 193.9 ms | 186.1 ms |
