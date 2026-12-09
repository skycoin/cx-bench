# cx-bench native CX forms, second build of cx, 2026-11-28

Superseded by [2026-12-08](../2026-12-08/notes.md). These numbers are kept as a dated record.

Machine: Intel Core i7-3770S, 8 logical CPUs, 16 GB RAM, Linux 7.2, with a desktop session and other builds beside the benchmarks (the load average of each run is in the tables). Tools: clang 23.1.4, Go 1.27.3, TinyGo 0.45.0-dev (LLVM 23.1.5), Lua 5.4.9 and 5.5.1, LuaJIT 2.1.1792588164, gopher-lua 1.1.2, Python 3.14.8, node 26.12.1, skycoin-cx 5a06258e.

Harness: linux/amd64, 8 logical CPUs, started 2026-11-28T18:19:08Z.

Time per round is the time of the two passes over two times the size, from the phase markers. A form without markers (the CX forms) has it from the whole run less its empty program, marked est. A difference to C counts (sig yes) only when it is larger than the run to run spread and the placement delta of both forms. A form under a tenth of C on a benchmark is marked precomputed: its compiler worked out the result at build time and removed the work, and the best of table leaves it out.

![best of chart](chart.png)

## Best of each language, per benchmark

| benchmark | best CX | x C | best Lua | x C | best Go | x C | C | sig CX vs C |
|---|---|---:|---|---:|---|---:|---:|---|
| count | cx-llvm 340.8 us est | - | - | - | - | - | - | - |
| fib | not run | - | - | - | - | - | - | - |
| fibiter | cx-llvm 6.93 ns est | - | - | - | - | - | - | - |
| array | cx-llvm 8.0 us est | - | - | - | - | - | - | - |
| struct | cx-llvm 25 ns est | - | - | - | - | - | - | - |
| memtest | cx-llvm 12.6 ms est | - | - | - | - | - | - | - |
| primes | cx-llvm 58.8 ms est | - | - | - | - | - | - | - |
| ackermann | not run | - | - | - | - | - | - | - |
| ackermanniter | cx-llvm 51.3 us est | - | - | - | - | - | - | - |
| digitalroot | cx-llvm 1.3 ms est | - | - | - | - | - | - | - |
| factorialiter | cx-llvm 122 ns est | - | - | - | - | - | - | - |
| factorialrec | not run | - | - | - | - | - | - | - |
| structs | cx-llvm 136.4 us est | - | - | - | - | - | - | - |
| structserialize | cx-llvm 4.63 ns est | - | - | - | - | - | - | - |

## Phases of the best forms

Load is process start to S, Loop 1 and Loop 2 the two identical passes, Finish from 2 to exit. Percent of the whole run.

| benchmark | language | form | size | Load | Loop 1 | Loop 2 | Finish | Load % | Loop 1 % | Loop 2 % | Finish % | spread % | placement % | load avg |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| count | CX | cx-llvm | 829 | 767.1 us est | 285.4 ms | 285.4 ms | in Load | 0.1 | 49.9 | 49.9 | - | 3.6 | 1.6 | 2.74-2.74 |
| fibiter | CX | cx-llvm | 43114684 | 767.1 us est | 299.1 ms | 299.1 ms | in Load | 0.1 | 49.9 | 49.9 | - | 9.4 | 3.0 | 2.56-2.60 |
| array | CX | cx-llvm | 33334 | 767.1 us est | 268.7 ms | 268.7 ms | in Load | 0.1 | 49.9 | 49.9 | - | 6.3 | 1.3 | 2.83-2.83 |
| struct | CX | cx-llvm | 12000004 | 767.1 us est | 302.0 ms | 302.0 ms | in Load | 0.1 | 49.9 | 49.9 | - | 8.2 | 1.8 | 2.92-2.92 |
| memtest | CX | cx-llvm | 30 | 767.1 us est | 362.7 ms | 362.7 ms | in Load | 0.1 | 49.9 | 49.9 | - | 26.4 | 24.1 | 2.78-2.84 |
| primes | CX | cx-llvm | 5 | 767.1 us est | 292.1 ms | 292.1 ms | in Load | 0.1 | 49.9 | 49.9 | - | 4.1 | 0.7 | 2.63-2.63 |
| ackermanniter | CX | cx-llvm | 5805 | 767.1 us est | 300.7 ms | 300.7 ms | in Load | 0.1 | 49.9 | 49.9 | - | 7.1 | 3.2 | 2.54-2.54 |
| digitalroot | CX | cx-llvm | 219 | 767.1 us est | 275.7 ms | 275.7 ms | in Load | 0.1 | 49.9 | 49.9 | - | 5.6 | 2.0 | 2.41-3.10 |
| factorialiter | CX | cx-llvm | 2376712 | 767.1 us est | 290.8 ms | 290.8 ms | in Load | 0.1 | 49.9 | 49.9 | - | 3.5 | 2.4 | 2.93-2.93 |
| structs | CX | cx-llvm | 2093 | 767.1 us est | 286.3 ms | 286.3 ms | in Load | 0.1 | 49.9 | 49.9 | - | 2.4 | 0.8 | 2.72-2.78 |
| structserialize | CX | cx-llvm | 64040556 | 767.1 us est | 300.1 ms | 300.1 ms | in Load | 0.1 | 49.9 | 49.9 | - | 6.5 | 1.8 | 2.83-2.90 |

## Every form

Sweep is the whole run, start up included, per round at size/8, /4, /2 and the size: flat means the start up is amortized. Server is the time per round the program measured itself in server mode, first and third run of one process. Self is how far the program's own -time=us loop times are from the harness markers.

| form | benchmark | size | per round | min | max | spread % | placement % | sweep /8 | /4 | /2 | x1 | server 1st | 3rd | self % | load avg |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| cx-vm | count | 4 | 78.9 ms est | 75.7 ms | 84.6 ms | 11.2 | 3.1 | - | 82.1 ms | 87.5 ms | 81.3 ms | - | - | - | 3.66-3.66 |
| cx-vm | fibiter | 100003 | 2.7 us est | 2.7 us | 2.8 us | 4.2 | 0.2 | 3.5 us | 3.0 us | 2.9 us | 2.8 us | - | - | - | 4.09-4.88 |
| cx-vm | array | 66 | 4.2 ms est | 4.1 ms | 4.4 ms | 7.0 | 4.6 | 5.1 ms | 4.8 ms | 4.5 ms | 4.3 ms | - | - | - | 4.73-4.73 |
| cx-vm | struct | 14211 | 20.2 us est | 19.8 us | 21.3 us | 7.5 | 3.3 | 23.1 us | 22.0 us | 20.3 us | 20.9 us | - | - | - | 4.67-5.74 |
| cx-vm | memtest | 1 | 3072.6 ms est | 2977.4 ms | 3169.6 ms | 6.3 | 3.9 | - | - | - | 3079.3 ms | - | - | - | 5.21-7.07 |
| cx-vm | primes | 1 | 1298.3 ms est | 1275.7 ms | 1341.1 ms | 5.0 | 3.5 | - | - | - | 1308.2 ms | - | - | - | 5.44-6.25 |
| cx-vm | ackermanniter | 33 | 8.2 ms est | 7.9 ms | 8.7 ms | 9.8 | 1.8 | 10.5 ms | 9.2 ms | 8.4 ms | 8.4 ms | - | - | - | 5.36-5.36 |
| cx-vm | digitalroot | 3 | 109.6 ms est | 103.1 ms | 110.4 ms | 6.7 | 6.5 | - | - | 108.6 ms | 110.1 ms | - | - | - | 5.43-5.73 |
| cx-vm | factorialiter | 18324 | 16.0 us est | 15.2 us | 16.5 us | 7.8 | 0.6 | 20.0 us | 17.8 us | 18.9 us | 16.3 us | - | - | - | 5.08-5.08 |
| cx-vm | structs | 10 | 30.1 ms est | 28.8 ms | 31.0 ms | 7.4 | 3.9 | 50.5 ms | 35.8 ms | 30.6 ms | 30.7 ms | - | - | - | 4.52-4.83 |
| cx-vm | structserialize | 14313 | 21.4 us est | 20.2 us | 22.1 us | 8.6 | 6.7 | 24.4 us | 22.7 us | 21.5 us | 21.6 us | - | - | - | 4.24-4.24 |
| cx-image | count | 4 | 81.5 ms est | 75.3 ms | 85.2 ms | 12.3 | 3.6 | - | 75.2 ms | 75.3 ms | 80.6 ms | - | - | - | 4.22-5.08 |
| cx-image | fibiter | 100003 | 2.7 us est | 2.6 us | 2.7 us | 3.0 | 2.2 | 2.9 us | 2.7 us | 2.7 us | 2.7 us | - | - | - | 5.40-5.40 |
| cx-image | array | 71 | 4.1 ms est | 4.1 ms | 4.2 ms | 3.5 | 0.9 | 4.3 ms | 4.3 ms | 4.1 ms | 4.2 ms | - | - | - | 4.96-5.04 |
| cx-image | struct | 14764 | 23.4 us est | 21.2 us | 23.6 us | 10.4 | 4.7 | 19.8 us | 21.4 us | 23.6 us | 22.7 us | - | - | - | 4.72-4.72 |
| cx-image | memtest | 1 | 2923.6 ms est | 2905.4 ms | 3092.1 ms | 6.4 | 2.3 | - | - | - | 2969.0 ms | - | - | - | 3.43-4.12 |
| cx-image | primes | 1 | 1264.1 ms est | 1248.0 ms | 1325.2 ms | 6.1 | 0.6 | - | - | - | 1279.1 ms | - | - | - | 3.30-3.50 |
| cx-image | ackermanniter | 34 | 8.3 ms est | 8.1 ms | 8.5 ms | 5.4 | 6.2 | 8.3 ms | 8.2 ms | 8.3 ms | 8.3 ms | - | - | - | 3.47-3.51 |
| cx-image | digitalroot | 3 | 106.5 ms est | 103.6 ms | 113.0 ms | 8.8 | 2.3 | - | - | 102.4 ms | 107.5 ms | - | - | - | 3.31-3.31 |
| cx-image | factorialiter | 17091 | 15.9 us est | 15.6 us | 16.6 us | 6.0 | 4.0 | 17.0 us | 18.3 us | 16.8 us | 16.2 us | - | - | - | 3.03-3.12 |
| cx-image | structs | 9 | 31.1 ms est | 29.1 ms | 36.0 ms | 22.2 | 8.0 | 32.7 ms | 43.4 ms | 43.7 ms | 32.2 ms | - | - | - | 2.87-2.87 |
| cx-image | structserialize | 11111 | 23.9 us est | 21.2 us | 27.1 us | 24.7 | 2.4 | 22.5 us | 28.3 us | 23.3 us | 24.1 us | - | - | - | 2.81-2.88 |
| cx-llvm | count | 829 | 340.8 us est | 338.9 us | 351.1 us | 3.6 | 1.6 | 330.4 us | 336.8 us | 335.3 us | 344.7 us | - | - | - | 2.74-2.74 |
| cx-llvm | fibiter | 43114684 | 6.93 ns est | 6.65 ns | 7.30 ns | 9.4 | 3.0 | 7.96 ns | 7.03 ns | 7.00 ns | 6.95 ns | - | - | - | 2.56-2.60 |
| cx-llvm | array | 33334 | 8.0 us est | 7.8 us | 8.3 us | 6.3 | 1.3 | 8.0 us | 7.8 us | 8.0 us | 8.1 us | - | - | - | 2.83-2.83 |
| cx-llvm | struct | 12000004 | 25 ns est | 24 ns | 26 ns | 8.2 | 1.8 | 24 ns | 25 ns | 25 ns | 25 ns | - | - | - | 2.92-2.92 |
| cx-llvm | memtest | 30 | 12.6 ms est | 10.5 ms | 13.8 ms | 26.4 | 24.1 | 11.9 ms | 14.3 ms | 10.7 ms | 12.1 ms | - | - | - | 2.78-2.84 |
| cx-llvm | primes | 5 | 58.8 ms est | 56.8 ms | 59.2 ms | 4.1 | 0.7 | - | 62.4 ms | 57.4 ms | 58.5 ms | - | - | - | 2.63-2.63 |
| cx-llvm | ackermanniter | 5805 | 51.3 us est | 50.5 us | 54.1 us | 7.1 | 3.2 | 50.3 us | 50.6 us | 55.2 us | 51.9 us | - | - | - | 2.54-2.54 |
| cx-llvm | digitalroot | 219 | 1.3 ms est | 1.2 ms | 1.3 ms | 5.6 | 2.0 | 1.5 ms | 1.2 ms | 1.3 ms | 1.3 ms | - | - | - | 2.41-3.10 |
| cx-llvm | factorialiter | 2376712 | 122 ns est | 120 ns | 124 ns | 3.5 | 2.4 | 123 ns | 118 ns | 123 ns | 123 ns | - | - | - | 2.93-2.93 |
| cx-llvm | structs | 2093 | 136.4 us est | 135.3 us | 138.6 us | 2.4 | 0.8 | 142.0 us | 137.7 us | 136.7 us | 137.0 us | - | - | - | 2.72-2.78 |
| cx-llvm | structserialize | 64040556 | 4.63 ns est | 4.59 ns | 4.89 ns | 6.5 | 1.8 | 6.02 ns | 4.52 ns | 4.50 ns | 4.69 ns | - | - | - | 2.83-2.90 |

## Empty program

| form | layout | start to exit | start to S |
|---|---|---:|---:|
| cx-image | a | 2.2 ms | - |
| cx-image | b | 2.5 ms | - |
| cx-llvm | a | 767.1 us | - |
| cx-llvm | b | 726.1 us | - |
| cx-vm | a | 14.0 ms | - |
| cx-vm | b | 15.0 ms | - |
