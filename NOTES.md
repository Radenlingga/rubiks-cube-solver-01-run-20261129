# Development notes

## v1 (first commit)

A from-scratch Kociemba two-phase solver: cubie model, coordinate move
tables and BFS pruning tables (flip/slice, twist/slice, corner/slice,
edge/slice) all built at startup; phase 1 IDA* into G1, then phase 2 IDA*
per candidate in the order the phase-1 search happens to yield them.

Practice set (kit checker): 633,171. Weaknesses seen while testing:

- Candidates were solved strictly in discovery order, so the node budget
  was spent on deep, unpromising phase-1 prefixes before shallow ones.
- No exact knowledge of shallow phase-2 states: the pruning tables alone
  overestimate badly near the goal, wasting the end of every phase-2 run.
- Only the identity frame was searched; some cubes are much cheaper to
  solve on another axis or from the inverse.

## v2 (second commit)

- Candidates are collected across all phase-1 depths, deduplicated per
  phase-2 state (shallowest phase 1 wins), and attempted in order of
  (phase-1 depth + phase-2 lower bound, then lower bound).
- An exact BFS frontier of all G1 states within 7 moves of solved
  (883,485 states) is held in a typed-array open-addressing hash and used
  as an exact heuristic wherever a phase-2 search is within 7 of the goal.
- The search runs in six frames: three whole-cube axes, each on the cube
  and on its inverse; the best solution over all frames wins.
- Budgets are work-based, never time-based: 150,000 nodes per attempt and
  24,000,000 nodes per cube, so runs are deterministic and byte-identical
  across executions (verified by running the practice set twice and
  diffing every solution file).
- The build-time frontier Map is released after its contents are poured
  into the hash arrays; peak RSS measured at about 324 MB.

Results: practice set 703,035 (house baseline two-phase 1.0.0 scores
564,967 on the same set); 30/30 random kit-style instances solved, mean
712.3 points; about 14 s CPU per 10-cube set locally against the 60 s
wall.
