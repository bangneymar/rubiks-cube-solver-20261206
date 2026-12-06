# Rubik's Cube solver — two-phase, deterministic

A single program (`main.ts`, Node 22) that answers 10 scrambled 3x3x3
cubes in one run. Each cube arrives as a 54-letter facelet string
(Kociemba order) in `/input/<id>/cube.txt`; the program writes a short
move string to `/output/<id>/solution.txt` for each of `i001`–`i010`.

## Method

Herbert Kociemba's two-phase algorithm, implemented from scratch:

- **Phase 1** drives the cube into the subgroup `<U, D, R2, F2, L2, B2>`
  (oriented corners and edges, middle-slice edges in the middle slice).
- **Phase 2** solves inside that subgroup.

Both phases are depth-first searches pruned by tables that lower-bound
the remaining moves: slice×twist, slice×flip, and twist×flip for phase 1;
slice×corner-permutation and slice×edge-permutation (with corner parity)
for phase 2. All tables are built once at start-up by breadth-first
search from the solved state, from compact move tables — nothing large
is shipped in the repository (the whole repo is ~25 KB).

The search is cut off by a **fixed node budget** (10,000,000 nodes per
cube), never by the wall clock, so two runs write byte-identical outputs.
Phase-1 depth is capped at 13; solutions are kept improving until the
budget is spent, so the answer is the shortest solution the budget finds,
not merely the first one.

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Practice-set result

On the competition's practice set the solver scores **667,388** (of
1,000,000) — solutions of 18–21 moves against par 14–16 — against
**585,405** for the house baseline two-phase solver on the same set,
in about 20 seconds for the whole set on this machine.

## License

MIT — see `LICENSE`. Credits in `NOTICE`.
