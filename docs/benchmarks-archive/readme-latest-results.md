# README.md latest results, archived

This is the paragraph on the latest results in README.md as it stood until
2026-12-08, written on 2026-11-28 in commit 962107a (#11). Its last
sentence is out of date: skycoin-cx #635 made cx-vm and cx-image faster
again after the run it describes. The results it links are kept unchanged
in results/. Only the links were changed, to point from this folder.

---

The latest results, 2026-11-28, are skycoin-cx 5a06258e on an Intel Core
i7-3770S with clang 23.1.4, Go 1.27.3, TinyGo 0.45.0-dev (LLVM 23.1.5) and
node 26.12.1: native in [results/2026-11-28](../../results/2026-11-28/results.md)
and wasm in [results/2026-11-28-wasm](../../results/2026-11-28-wasm/results.md),
each with a notes.md. They ran at a shorter target time than 2026-11-27,
and cx-vm and cx-image are about two times slower since skycoin-cx #614.
