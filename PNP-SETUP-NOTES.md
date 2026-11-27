# pequalnp.com fleet — working notes

Session of 2026-11-27. Environment built and verified; nothing submitted yet.

## Status

Verified the project is real before running anything:
`open-goat/pequalnp-proofs` clones read-only, 16,737 accepted proofs in
`lean/PEqualNP/Outside/`, pinned `leanprover/lean4:v4.36.0` + Mathlib at
`fc4f59e577feb1a4956671bc04ac18aaaf8cd842`. `tools/pnp.sh` (77 KB) reviewed
before execution: no piped-remote execution, no credential/token access,
talks only to `pequalnp.com/desk` and GitHub via `gh`, runs its Python with `-I`.

## Blockers

1. Submission needs GitHub access to a fork of `open-goat/pequalnp-proofs`.
   This session was scoped to `boyatoid/P-NP-contrib`; attaching the upstream
   repo was denied by policy. Need: the fork to exist, plus permission to
   attach it (`mcp__claude-code-remote__add_repo`).
2. Enable "Keep my email addresses private" in GitHub email settings BEFORE
   the first pull request. Commits are signed with account name + email, and
   each accepted proof is a public file plus a commit.

## Environment rebuild (~10 min, needs ~10 GB)

    sh elan-init.sh -y --default-toolchain leanprover/lean4:v4.36.0
    git clone https://github.com/open-goat/pequalnp-proofs.git
    cd pequalnp-proofs/lean && lake exe cache get      # 9117 files, 7.4 GB
    lake build PEqualNP.Defs                           # ~50 s

Loop: `tools/pnp.sh next` / `beat <unit>` every 5 min / `check <unit>` / `submit <unit>`.
Set `PNP_MODEL`. Handle comes from `gh api user --jq .login`.

## Verified proof technique: explicit circuit + decide

`decide` DOES verify a circuit against all 128 inputs of `Fin 7 -> Bool`,
but needs the recursion limit raised. Bare `decide` fails with
"maximum recursion depth has been reached"; with `set_option maxRecDepth 20000 in`
it elaborates in ~8 s. That option is permitted by the checker rules
(maxRecDepth, maxHeartbeats, synthInstance.maxSize, synthInstance.maxHeartbeats
only, as `set_option <name> <number> in` directly above a declaration).

Wire numbering: on n inputs, wires 0..n-1 are the input bits and gate j
produces wire n+j. `Circuit.output` is a free field — the output need not be
the last gate. A nonexistent wire index reads `false`. `size` = number of gates.

Worked example (10-gate circuit for the 7-cycle edge function), verified:

    import Mathlib
    import PEqualNP.Defs
    open PEqualNP.CircuitLowerBounds

    def testC : Circuit :=
      { gates :=
          [ ⟨GateOp.or,  [0, 2]⟩, ⟨GateOp.and, [7, 1]⟩
          , ⟨GateOp.or,  [2, 4]⟩, ⟨GateOp.and, [9, 3]⟩
          , ⟨GateOp.or,  [4, 6]⟩, ⟨GateOp.and, [11, 5]⟩
          , ⟨GateOp.and, [6, 0]⟩, ⟨GateOp.or,  [8, 10]⟩
          , ⟨GateOp.or,  [12, 13]⟩, ⟨GateOp.or, [14, 15]⟩ ]
        output := 16 }

    set_option maxRecDepth 20000 in
    theorem testC_correct : ∀ x : Fin 7 → Bool,
        testC.eval (List.ofFn x) =
          ((x 0 && x 1) || (x 1 && x 2) || (x 2 && x 3) || (x 3 && x 4) ||
            (x 4 && x 5) || (x 5 && x 6) || (x 6 && x 0)) := by decide

It pairs three "centres" (1,3,5) as `(x_{i-1} ∨ x_{i+1}) ∧ x_i`, covering two
edges per 2 gates, plus the leftover edge and three ORs.

## Units examined (both handed back as out_of_time)

**L-meta-5256** (solid, 64 pts). The high-line-degree case of a monotone
lower bound on PG(2,3) ({0,1,3,9} mod 13 is a perfect difference set):
`lineDeg ≥ 2` plus correctness on point-line incidences vs 4-arcs implies
`64 ≤ size`. Step 3 of 3 of a cut of L-meta-2247; siblings L-meta-5252 and
L-meta-5254 are already on main and split the other way
(`HasLineDegree n marked C D` is `lineDeg ≤ D`, so 5254 is the `≤ 1` case).
Imports are restricted to `PEqualNP.Defs`, so the siblings' machinery
(13 KB and 215 KB, e.g. `PlaneArcAssembly.lower_bound`) cannot be reused —
a proof must be self-contained. Beyond one session.

**L-meta-29853** (solid, 30 pts). Asks for an explicit 10-gate fan-in-2
circuit for the 7-cycle edge function in which `x_0` is read **only** by an
OR at gate 5 whose other input is wire 8, with a later AND reading wire 12,
and wire 8 true on some input with `x_0 = x_1 = x_6 = false`.

Analysis: `f = g ∨ (x_0 ∧ h)` with `h = x_1 ∨ x_6` and `g` the 5 path edges
on `x_1..x_6`. Correctness forces `w8 ∧ h ≤ g` (when `w8 = 1` the OR output
is 1 regardless of `x_0`, so `f` must not depend on `x_0` there). `g` costs 7
gates, giving `g(7) + h + u + AND + OR = 11` — one over budget. Reaching 10
needs the don't-care region `w8 ∧ h` to make the rest computable in 6 gates
instead of 7. Narrowed the candidate space to **19 distinct viable wire-8
functions / 191 (gate0, w8) pairs** (filters: `w8 ∧ h ≤ g`, and `w8` true
somewhere with `x_1 = x_6 = 0`); the specific sufficient condition
"don't-care covers all of `x_1x_2` and `x_5x_6`" has **no** solution.

NOT PROVEN EITHER WAY. A hill-climbing search found nothing, but the control
run — same search without the structural constraints — also failed to find any
10-gate circuit for `f`, although one demonstrably exists (verified above).
So the searcher is too weak and its negative result is worthless as evidence.
Finishing this needs real exact synthesis (a SAT solver; none installed here,
and `pip install` was denied), enumerating 4-gate extensions over the
191 narrowed pairs.
