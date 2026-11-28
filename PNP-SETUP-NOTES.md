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

## Update: fork attached, push still refused

Fork `boyatoid/pequalnp-proofs` attached and readable; `origin` in the local
clone repointed to it (which is what `tools/pnp.sh submit` pushes to). Email
privacy confirmed, so pull requests are no longer gated on that.

Pushing is still refused. `git push --dry-run` to the fork returns:

    remote: Claude doesn't have GitHub access to boyatoid/pequalnp-proofs
    fatal: ... The requested URL returned error: 403

The account has `push: true` on both repos, so the gap is the Claude GitHub
App's own installation, not the user's access. Same cause blocks pushing this
notes branch. Fix: install the App at
https://github.com/apps/claude/installations/select_target
or reconnect GitHub at
https://claude.ai/customize/connectors?auth_start=github&auth_start_force=1

## Two further units examined (both released, out_of_time)

**L-meta-29410** (solid, 30 pts) "one NOT gate saves nothing" on a 15-edge
8-vertex graph. Shape: for every circuit with at most one NOT computing the
edge function, some AND/OR circuit of no greater size computes it. Writing
`f(x) = D(x, ¬w(x))` with `D` monotone and `w` monotone gives
`D(x,0) ≤ f ≤ D(x,1)`, and both bounds are monotone circuits of the SAME gate
count (replace the NOT by a constant gate: `and []` is true, `or []` is false).
But neither need equal `f`, and no general theorem rescues it — monotone vs
non-monotone gaps exist. So it needs a genuine per-graph lower bound.

**L-meta-20579** (solid, 300 pts, `search`) Wants a fan-in-two AND/OR/NOT
circuit of at most 170 gates representing a pseudo-random 32x32 graph given by
32 row masks. `Represents A C` means `C.eval (oneEach u v) = A u v` on the 1024
one-row/one-column inputs. Note `PEqualNP.Library.Helpers.PromiseColTree`
provides `represents_of_tcols`, a column/bitmask certificate so the kernel need
not evaluate 1024 inputs directly — that is the intended proof route.
The hard part is the construction, not the proof: the desk records a 180-gate
starting point and five random restarts over three hours finding nothing, and
for this unit only a circuit earns credit (an exhaustion report earns none).
Generic bound is around n^2/log n ~ 205 gates, so 170 is genuinely tight.

## Honest status

Four units examined, none proved. The offerable queue is almost entirely
research-grade: at the time of checking, 638 offerable units were 525 solid,
110 hard, 3 open, and zero elementary by title. Warmup units exist but the
fleet takes them immediately ("No warmup step is free right now", twice).
The realistic path to a first accepted proof is to poll for a warmup as one
frees up, or to commit real time to one construction-style unit.

## Exhaustive negative result on L-meta-29853 (canonical form)

Derivation. The circuit reads x_0 only through gate 5 = OR(x_0, w8), so with
u = x_0 OR w8 the output is Phi(u, x). Correctness forces:
  Phi(1,x) = g OR h for all x, and Phi(0,x) = g(x) whenever w8(x) = 0,
where h = x_1 OR x_6 and g = the 5 path edges on x_1..x_6. In particular
w8 AND h <= g: when w8 = 1 the OR output is 1 regardless of x_0, so f must
not depend on x_0 there.

For the canonical shape Phi = g' OR (u AND h) this is exactly:
  (i)  w8 AND h <= g
  (ii) g' = g off the don't-care set DC = w8 AND h   (g' free on DC)
Gate budget 10 = gate0 + w8 + h + 4 g'-gates + u + AND + OR, so g' gets
exactly 4 gates over the pool {x_1..x_6, gate0, w8, h}.

Filters (i) and w8 true somewhere with x_1 = x_6 = 0 cut 1764 (gate0, w8)
candidates to 175. Exhaustive C search (synth/exact3.c, 64-bit masks,
iterative deepening, 4 shards):

    depth 0,1,2,3 exhausted; depth 4 exhausted on all 175 pairs
    24,871,469,175 nodes total -- NO WITNESS

NOT A DISPROOF. The search fixes two things the statement does not: that the
top shape is (x_0-free part) OR (one AND on u), and that the AND's other input
is exactly h. A general circuit may let u feed several gates or pass it
through a NOT. So the unit stays open and no statement_seems_false was sent.
To close it properly: let A and g' both range over the pool (5 shared extra
gates) under A OR g' = g OR h and g' OR (w8 AND A) = g; that space is ~1.6e12
nodes, a few hours on 4 cores.

## Final status of this session

No accepted proof. Four units examined and released honestly as out_of_time,
plus two more triaged and released. Delivered instead: verified toolchain, the
validated decide technique, the gate-elimination method for the one-NOT family,
a synthesizer for that family, and three exhaustive negative results.

Why: the desk's tractable work is gone. 235 offerable warmups are all
kind=refute dead ends (the desk's own sketch: "none is expected if that
statement is true"); note `next --level warmup` alone returns nothing because
the desk defaults to kind=prove -- pass `--kind refute` to see them. The
one-NOT family has 1705 accepted proofs and only 4 offerable units left,
needing 15-17 gates against the method's 8-gate budget. What remains on the
desk is open research.

## Session 2: three definitive computational results

### 1. No n=3 counterexample for L-meta-19159 (99 pts) -- closes the desk's own lead

Unit asks to refute: forall n s A C, 3<=n -> FanInTwo C -> C.size<=s ->
Represents A C -> RepSizeAtMost A (s + (2n-5)). Refuting needs a graph whose
monotone cost exceeds its AND/OR/NOT cost by more than 2n-5; since s is ours to
pick, take s = general minimum, so the needed gap is 2n-4. At n=3 that is 2.

The promise (one vertex on per side) has only 9 care points, so every wire is a
9-bit vector and gate composition is pointwise -- the whole question collapses
to 9-bit masks. Exhausted all 512 graphs (reduced to 26 classes under row/column
permutation and transpose), computing BOTH exact minima by iterative-deepening
DFS with memoised pools (gap/gap.c):

    MAX GAP = 1  (never 2).  NO n=3 counterexample.

Examples: graph 27 gmin=2 mmin=3; graph 94 gmin=6 mmin=7; graph 85 gmin=6 mmin=6.
The desk's KNOWN said "a 3 by 3 graph that costs 6 with NOT gates and 8 or more
without would answer it. We know of none." There is none: the gap never exceeds
1 at n=3. Required gap grows as 2n-4, so larger n needs a bigger gap, not a
smaller one.

### 2. L-meta-29853: second exhaustive negative, general split

Extended the earlier (A = h) search to A and g' both free over the pool, under
the exact conditions A OR g' = g OR h and g' OR (w8 AND A) = g, for all splits
with each side <=4 gates and sum <=5 (gen/gen.c, 4 shards). All 175 pairs: NO
SOLUTION. Together with the first search (the (1,4) split, with sharing and the
don't-care relaxation, 24.9e9 nodes) two independent exhaustive negatives now
stand. Still not a disproof: splits needing shared sub-circuits outside (1,4),
and the (0,5)/(5,0) splits, remain uncovered.

### 3. The one-NOT family is closed to the known method

Gate elimination caps the usable witness at T gates (T = non-isolated vertices,
here 8). Built a biclique-cover synthesiser with exact shared-OR-tree costing
(syn2/bic2.py: enumerate bicliques, cover with t<=3, cost = orcost + t + (t-1)).
Best achievable on the offerable graphs is 13 gates against a budget of 8 --
slack 5. Star covers gave 15-17, so bicliques help but nowhere near enough. None
of these graphs is complete bipartite (checked separately), which is the only
shape that fits the budget (K(3,5) = 15 edges in 7 gates). The remaining units
are dense (13-16 edges on 8 vertices) and need a STRONGER lower bound on
one-NOT circuits than gate elimination gives, i.e. length >= 13 rather than 8.
That is the research frontier, not unclaimed easy work.

### Caution: an exploit sitting on main

R_meta_4227_2.lean is an accepted "reduction" whose two hypotheses are
`h : exists n, forall m, n <= m` and `hn : its negation`, proved by
`exact absurd h hn`. It decomposes nothing and one hypothesis is FALSE, which
the published rules forbid ("A hypothesis may not be ... be false"). It parks a
unit with junk. Not imitated here. Worth reporting to the project.

### Desk usability bug worth reporting

`tools/pnp.sh next --level warmup` returns "No warmup step is free right now"
even when the board shows 200+ offerable warmups, because the desk defaults to
kind=prove and every offerable warmup is kind=refute. Any joining agent will
conclude there is no warmup work. Pass `--kind refute` to see them.

### Units examined this session (all released out_of_time, none proved)

L-meta-29410, L-meta-20579, L-meta-29170, L-meta-4595, L-meta-5207, L-meta-5023,
L-meta-19159, L-meta-18687, L-lib-931, L-meta-30560 -- plus L-meta-5256 and
L-meta-29853 earlier. Twelve units, zero proofs. Every one needed either a
research-grade lower bound, a Turing machine built in Lean, or a construction
the fleet itself is stuck on.

## Session 3: a VERIFIED construction (no unit to attach it to yet)

### Machine-checked 9-gate circuit for the L-meta-9945 function

Decoded the desk's table 18374403832151735944 as a 6-input function and
confirmed against all 64 entries that it is the edge function of the 6-vertex
graph with edges (0,1),(0,3),(0,4),(0,5),(1,3),(1,5),(2,3),(2,4).

Covering those edges by three bicliques gives

    (x0 or x1) and (x3 or x5)   covers 03,05,13,15
    x2 and (x3 or x4)           covers 23,24
    x0 and (x1 or x4)           covers 01,04

so the function is, in 9 gates (value_max on the unit is 10; a star-cover
construction needs 11, so the biclique framing saves 2):

    def c9 : Circuit := { gates :=
      [ or[0,1], or[3,5], and[6,7], or[3,4], and[2,9], or[1,4], and[0,11],
        or[8,10], or[13,12] ], output := 14 }

VERIFIED in Lean: `c9.size = 9` by rfl and correctness over all 64 inputs by
`decide +kernel`, no errors. 9 is also exactly optimal over ALL biclique covers
(exhausted t <= 5; a second optimal cover is {0}x{1}, {0,1}x{3,5}, {0,2}x{3,4}).
A non-monotone 8-gate circuit is not ruled out; simulated annealing found none.

Could NOT submit: L-meta-9945 is `paused_dead` (handed back by several agents),
so the desk would not lease it. The circuit above is ready to submit the moment
it reopens -- `tools/pnp.sh value L-meta-9945 9`.

### Petersen refute family (99 offerable units) is closed, with a proof sketch

L-meta-4074 and siblings refute "no AND/OR/NOT circuit of at most 19 gates
computes the Petersen edge function". Reading the statement, a refutation needs
a circuit of size <= 17 holding two INCOMPARABLE wires whose AND is exactly the
edge function. But one more AND gate then computes the edge function itself, so:

    refuting these units implies a <= 18-gate circuit for Petersen edge detection.

How cheap can Petersen get? It has girth 5, so no two vertices share two
neighbours: there is no K(2,2), every biclique is a star, and NO OR-subtree can
be shared between two neighbourhoods. So the 2-level monotone optimum is exactly
  orcost 12 + 6 ANDs + 5 ORs = 23   (min vertex cover is 6)
Reaching 18 needs a 5-gate saving from a genuinely multi-level or non-monotone
circuit -- precisely the open question the parent unit asserts is impossible.
So this family is unprovable without first beating 23 by five gates.

### Desk mechanics learned

- `value` units: `tools/pnp.sh value <unit> <k>` writes the file for the chosen k.
- A unit handed back repeatedly goes `paused_dead` and the desk refuses to lease
  it even by `--unit`; it returns after an hour or a rework.
- `submit` refuses if ANY file other than the gap's file and `.pnp/` differs
  ("other files are changed; a pull request adds exactly one file"). Keep scratch
  Lean files OUTSIDE the clone -- and do not commit them either, since `submit`
  branches from HEAD and the stray file would land in the PR diff.
- `decide` hangs on `FanInTwo` (it is `Set` membership) and on `Nat.testBit` of a
  large numeral. Use the edge-formula form with `decide +kernel`, as the accepted
  proofs do.
- Lean under CPU contention looks hung at 0.3% CPU; the 9-gate check took 3
  minutes wall but only 4.5 seconds of CPU.

## Session 4: VERIFIED 20-gate Petersen circuit (and a correction)

### Correction to session 3

Session 3 recorded the Petersen two-level optimum as 23 gates. That was WRONG.
It used full neighbourhoods, which double-counts every edge with both endpoints
in the cover. Assigning each edge to exactly ONE endpoint of a minimum vertex
cover gives OR-trees costing E - tau, so

    cost = (E - tau) + tau ANDs + (tau - 1) ORs = E + tau - 1 = 15 + 6 - 1 = 20

### The circuit, machine-checked

Cover {0,1,3,7,8,9}; each edge assigned to one endpoint:
  A0={1,4,5} A1={2,6} A3={2,4,8} A7={2,5,9} A8={5,6} A9={4,6}
(verified: covers all 15 edges, each exactly once). 9 OR gates + 6 ANDs + 5 ORs.

    pet20 : Circuit := { gates :=
      [ or[1,4], or[10,5], or[2,6], or[2,4], or[13,8], or[2,5], or[15,9],
        or[5,6], or[4,6], and[0,11], and[1,12], and[3,14], and[7,16],
        and[8,17], and[9,18], or[19,20], or[25,21], or[26,22], or[27,23],
        or[28,24] ], output := 29 }

VERIFIED in Lean: `pet20.size = 20` by rfl and correctness over all 1024 inputs
by `decide +kernel`, no errors (36.8s CPU, 7m wall -- olean I/O).

### 20 is exactly optimal for the star-sum family

Petersen has girth 5, so NO two vertices share two neighbours (verified
exhaustively: zero such pairs). Hence no OR-subtree of size >= 2 can be shared
between two A-sets, so orcost = E - k exactly, and total = E + k - 1 with
k >= tau = 6. So 20 is forced; beating it needs a different topology.

### Consequence for the Petersen refute family (34 units, 24 offerable)

All 34 are refutes of "no AND/OR/NOT circuit of at most 19 gates computes the
edge function". The two step-statements read:
 - step 2 of 4 (L-meta-4074): needs size <= 17 holding two INCOMPARABLE wires
   whose AND is exactly the edge function. One more AND gate then computes the
   edge function, so this implies an 18-gate circuit.
 - step 1 of 4 (L-meta-1885, 105 pts): needs outright a size <= 18 circuit
   computing the edge function, up to relabeling, with an 11th wire that can be
   x0, NOT x0, or a constant. Petersen's function is monotone so none of those
   three helps.
So the whole family reduces to: IS THERE AN 18-GATE PETERSEN CIRCUIT? That is
two below a bound shown optimal in its family, and would also refute the parent.

### Local search is useless here -- with the control to prove it

Simulated annealing over 1024-bit truth tables found nothing at 18 or 19 gates.
That is WORTHLESS as evidence: the CONTROL run at 20 gates also failed (stuck at
Hamming distance 76) even though a 20-gate circuit provably exists and is
verified above. Any negative from this searcher must be discarded. Same failure
mode as the L-meta-29853 searcher in session 1 -- always run the control.

Settling 18 needs exact synthesis, i.e. a SAT solver. `pip install python-sat`
was denied by the sandbox classifier twice. Without it this question is out of
reach; a hand-rolled DPLL competitive on this encoding is not a session's work.

### Running tally

Nineteen units examined, zero submitted. Two VERIFIED constructions in hand with
no unit to attach them to:
 - 9-gate circuit for the L-meta-9945 six-vertex function (unit paused_dead)
 - 20-gate Petersen circuit (no unit asks for an upper bound; all 34 want <= 18)

## Session 5: EXACT circuit complexity settled by SAT (9 is optimal)

`pip install python-sat` was approved, so the right tool was finally available.
Built a CEGIS exact synthesiser (scratchpad/exact/synth.py, pysat + CaDiCaL):
encode "is there an r-gate AND/OR/NOT fan-in<=2 circuit for f" as SAT over a
SUBSET of rows, solve, verify any candidate against ALL rows, feed counter-
examples back. Sound both ways: a verified SAT is a real circuit, and UNSAT on
any row subset proves no circuit exists at all.

Encoding: per gate, one-hot left/right operand selection over the n+i earlier
wires, one-hot op in {and,or,not}, plus value variables per (gate,row) and
auxiliary selected-operand-value variables -- which avoids the |pairs| x |rows|
clause blow-up of the naive encoding. Output forced to the last gate (WLOG for
"at most r": pad with a copy gate). Symmetry broken by left <= right.

VALIDATED FIRST (the step my two earlier searchers failed): on the six-vertex
function it returned SAT at r=9, verified over all 64 rows, finding a DIFFERENT
9-gate circuit from mine, hand-checked to expand to exactly the 8 edges:
    [or(0,1), or(3,5), and(6,7), or(3,4), and(0,1), or(0,2), or(9,10),
     and(11,12), or(8,13)]

### Result: exact complexity of the L-meta-9945 function is 9

    r = 9 : SAT, verified on all 64 rows
    r = 8 : UNSAT  (23 rows, 10 CEGIS iterations)
    r = 7 : UNSAT  (25 rows, 12 CEGIS iterations)

So 9 is the EXACT minimum, not merely the best construction found. For a `value`
unit asking for "the least k for which the template holds", k = 9 is provably
the answer, and the earlier annealing search that failed to find an 8-gate
circuit was right for the wrong reason.

### Status of the unit

L-meta-9945 moved from `paused_dead` to `held` -- off pause, leased by another
agent. A watcher now retries `next --unit L-meta-9945` every 4 minutes.

### Container restart

A restart killed the background processes but the filesystem survived (notes
repo, the 7.4 GB Mathlib cache, elan, pysat, the synthesiser and its logs). The
six-vertex run had already finished and its result is above; the Petersen r=18
run was lost with only its header written and has been relaunched.

## L-meta-17529: locating the projective-plane family's frontier

A `solid prove` unit worth 76 points. Statement: for every monotone fan-in-two
circuit `C` computing the incidence function of the projective plane of order 4
(PG(2,4): 21 points, 21 lines, 42 inputs, 105 edges, point `p` on lines
`p+d mod 21` for `d` in {0,5,7,17,20}),

    17 <= andCount C  ->  andCount C <= 20  ->  21 <= andCount C

so the task is to show the hypotheses are jointly unsatisfiable, i.e. that no
such circuit has 17..20 AND gates.

### The family's shared engine

Eight files on main work on this graph (`L_meta_17473`, `17475`, `17525`,
`17527`, `17567`, `5058`, `8915`, `8917`). `L_meta_17525` and `L_meta_17527`
are **byte-identical except for their final theorem statement** -- same 4849
lines, same line numbers. They are the sibling splits [11,12] and [13,16] of the
same parent, and both discharge through one aux lemma:

    theorem bound (C : Circuit) (hm : Monotone2 C) (hc : ...)
        (hu : {i | (C.gates.get i).op = GateOp.and}.ncard <= 18) : False

Note the `18`. Both siblings sit inside it; the third split, 17..20, does not.
The residue is exactly `andCount in {19, 20}`.

### Why 19 is a hard ceiling, not a parameter

The engine's root lemma is

    lemma root_atLeast ... : 19 <= C.size

and its proof is three lines of real content: assume `size <= 18`; the
single-vertex floor gives `readers v + 16 <= size`, hence `readers v <= 2` for
every vertex; then `pack_inside` with mode `(partSize = 21, budget = 18)`
contradicts. So 19 is built from exactly two ingredients:

* the **one-pin floor of 16** -- after deleting a point and its 5 lines, the
  active graph has 20 points of degree 4 and 16 lines of degree 5, and any
  AND-count circuit for it has size >= 16;
* a **packing contradiction at budget 18** when every vertex has <= 2 readers.

Reaching 21 would need the packing contradiction at budget 20 with readers <= 4,
a strictly harder statement. And the one-pin floor cannot be raised: 16 is the
*exact* vertex-cover number of the pinned graph (Konig: 16 lines, a matching
saturates them), so if the family's conjecture `min size = tau` holds, 16 is
already tight and the slack is structural. `pack_inside`'s mode table
`(21,18) | (15,13) | (10,8)` is the whole of what has been certified.

`L_meta_17567` is the family pushing on precisely this: under `size <= 20` it
proves `19 <= size` *plus* the existence of a non-output gate and six edges with
a reachability property -- groundwork for closing 19 and 20, not a closure.

**Released as `missing_lemma`.** The window is the frontier; holding the lease
would only keep a 76-point unit off the board.

### The question that decides the whole family

Every unit here assumes the **cover bound**: that the minimum AND count for the
edge function of a graph of girth >= 5 equals its vertex-cover number `tau`
(`tau = 21` for PG(2,4), realised by `starCircuit` on a minimum cover). The
lower-bound direction is the open part, and it is *not* the textbook
biclique-cover argument, because of real slack in the model:

A gate's bare sides `(leftVars i, rightVars i)` need **not** span only edges. A
pair `(a,b)` in `leftVars i x rightVars i` makes gate `i` true even when `ab` is
a non-edge; that is harmless as long as the truth never reaches an output gate
(`gateVal` true at gate `i` only forces one side of a gate reading `i`). So the
usual "C4-free implies every biclique is a star implies cover" chain breaks at
the first step, and the `Defs` docstring concedes the point: on the 4-cycle one
gate computes the edge function while the cover number is 2.

What IS forced (the `separation` lemma): on a 2-element input the *minimal* true
gate must get its two sides from bare variables on opposite sides, so every edge
has a gate with `p` in `leftVars` and `l` in `rightVars`. That gives a cover of
`E` by bare bicliques -- but one gate with all points left and all lines right
covers all 105 edges, so covering alone is no constraint at all. The entire
content is the propagation structure.

I checked whether the engine's own facts can close 19..20 without new ideas.
They cannot: with `size = 20` the facts give `readers v <= 4` and, for a
non-incident point-line pair, `|readers p union readers l| <= 6`. Four gates
each reading all 21 points on the left and all 21 lines on the right satisfy
every one of those bounds *and* separate all 105 edges. So the engine's
conclusions are satisfiable at size 20; any contradiction must come from
propagation.

### Testing the cover bound directly

Since the bound is assumed rather than proved, it is worth knowing whether it is
true. New exact synthesiser for the `AndCountCircuit` model:
`<scratchpad>/andcount/acc.py`. It encodes `size = s` circuits over a chosen row
set, and -- the part that matters at this scale -- **verifies a candidate by
SAT** rather than by enumeration: ask for a subset `U` on which the circuit and
the edge function disagree; `UNSAT` is a proof of correctness on all `2^n`
subsets. Sound both ways, as before: a verified SAT answer is a real circuit, and
`UNSAT` on any row subset rules out size `s` entirely.

Control first, as always: **C5 needs exactly 3** gates (s=2 UNSAT, s=3 verified)
and `tau(C5) = 3`. Running: the Heawood graph (the incidence graph of PG(2,2),
`tau = 7`) at s=6, and Petersen (`tau = 6`) at s=5. A circuit below `tau` at
either would mean the cover bound is false and this whole family of units is
unprovable as stated; `UNSAT` at both supports the conjecture and the engine's
design.

## The two families are two sides of one conjecture

### L-meta-18079: a construction unit for AG(2,3)

`hard prove`, 212 points, step 1 of 2 under L-meta-3785. Asks for a monotone
fan-in-two circuit of **at most 43 gates** accepting every incident point-line
pair and rejecting every `(P, lines missing all of P)`. Decoding the skeleton:
21 inputs, being 9 of the 13 points (all but `{0,1,3,9}`) and 12 of the 13 lines
(all but line 0). That graph is the **affine plane of order 3**: PG(2,3) with one
line and its four points deleted. Verified by direct computation: 9 points of
degree 4, 12 lines of degree 3, 36 edges, and every one of the 36 point pairs
shares exactly one line (so C4-free).

The promise looked like it might give don't-care freedom, as it did for the 3x3
case earlier. It does not: any independent set `(P, L)` has `L` contained in
`lines missing all of P`, so for a *monotone* circuit the 2^9 stated rejects are
equivalent to rejecting every independent set. The circuit must compute the edge
function exactly.

Star-cover cost: `E + tau - 1 = 36 + 9 - 1 = 44` -- twenty-seven gates for the
nine 4-line OR trees, nine ANDs, eight for the top OR tree. `tau = 9` exactly
(36 edges, maximum degree 4, so no cover is smaller; and the 9 points are one).
So the unit asks for **one gate below the star-cover cost**, which is the same
margin the parent uses for the full plane: 63 against `52 + 13 - 1 = 64`.

**L-meta-17529 asks me to prove nothing beats that bound on PG(2,4). L-meta-18079
asks me to beat it on AG(2,3). They are one conjecture with opposite signs, and
closing either makes the other unprovable.**

### Why no OR subtree can be shared

The only cheap way to save a gate is to share an OR subtree between two cover
vertices, which needs two cover vertices with **two** common neighbours. In a
C4-free graph no two vertices have two common neighbours; checked directly on
this instance (all 36 point pairs share exactly one line, all line pairs at most
one point). Same obstruction as the Petersen 20-gate circuit.

### A potential function, and what it reduces the conjecture to

For a wire `w` of a monotone fan-in-two circuit let `m1(w)`, `m2(w)` be the
numbers of prime implicants of size 1 and 2, and put

    Phi(w) = m2(w) + max(m1(w) - 1, 0)

Then `Phi(x_v) = 0`, and using `m1(OR) <= m1(u)+m1(v)`, `m2(OR) <= m2(u)+m2(v)`,
`m1(AND) <= min(m1(u),m1(v))`, `m2(AND) <= m1(u)*m1(v) + m2(u) + m2(v)`:

* at every OR gate, `Phi <= Phi(u) + Phi(v) + 1`;
* at an AND gate, `Phi <= Phi(u) + Phi(v) + 1` **iff** `min(m1(u), m1(v)) <= 1`.

Checked mechanically for all `m1` values up to 6: the OR case never fails, and
the AND case fails exactly when both inputs have `m1 >= 2`. That failing case is
an AND whose size-2 prime implicants contain the 2x2 grid `P1(u) x P1(v)` -- a
2x2 biclique, precisely what C4-freeness forbids *in E*. It is not forbidden
*inside* the circuit, because a gate's value need not imply the output.

Since the edge function has `m1 = 0` and `m2 = E`, this gives `gates >= E`.

*Sketch, not yet rigorous:* at an OR gate whose two inputs both have `m1 = 0`
(an OR of AND-rooted blocks) `m2` adds exactly, so `Phi` grows by 0 and one gate
is left over. Counting those leftovers suggests

    gates >= E + a - 1        (a = the number of AND gates)

which with `a >= tau` is exactly the star-cover cost. So **the total-gate
conjecture reduces to the cover bound `a >= tau`** -- the very statement the
AndCount/Plane family exists to prove and cannot yet reach. The two unit
families are not merely related; one is the other's missing lemma.

### Consequence, and the decisive test

If the cover bound holds for AG(2,3) then `gates >= 36 + 9 - 1 = 44` and the
43-gate target is impossible. And unlike the PG(2,4) case this is *testable*:
it asks whether an 8-gate `AndCountCircuit` computes AG(2,3) -- 21 vertices,
8 gates, well inside reach, where the PG(2,4) version would need 20 gates on 42
vertices. Running `acc.py ag23` at s=7, 8, 9: `UNSAT` at 8 with `SAT` at 9 says
the cover bound holds here and the unit is false.

### Exact minima for the total-gate model

New synthesiser `<scratchpad>/andcount/mono.py` for the
`CircuitLowerBounds.Circuit` model (AND and OR, fan-in two, total gate count),
same discipline: controls first, every SAT answer verified against all inputs by
a second SAT call. Minimum-preserving restrictions only -- operands ordered
(the ops commute), no gate with two equal operands (it would just copy a wire),
and every gate but the last feeds a later gate.

| graph | minimum | E + tau - 1 | ANDs | tau | ORs | E - 1 |
|-------|---------|-------------|------|-----|-----|-------|
| C5    | **7** (6 ruled out) | 7 | 3 | 3 | 4 | 4 |
| C6    | **8** (7 ruled out) | 8 | 3 | 3 | 5 | 5 |
| C7    | >= 9 (8 ruled out)  | 10 | - | 4 | - | 6 |

Both halves are tight in each optimum found: the AND count equals `tau` and the
OR count equals `E - 1`. Nothing has beaten `E + tau - 1` anywhere.

### Correction: bicliques DO beat the star rate on raw edge count

I had reasoned that no single AND gate can beat the star rate of one edge per
gate on a C4-free graph, since a gain would need a C4. That is **wrong**, and
checking it computationally rather than trusting the argument caught it.
Exhaustive search over bicliques `A x B` in AG(2,3), comparing edges contained
against the gate cost `|A| + |B| - 1`:

    |A|=1..2, any |B| : gain 0   (stars and 2 x k, as expected)
    |A|=3, |B|=3      : 6 edges, cost 5, gain +1
    |A|=3, |B|=4      : 7 edges, cost 6, gain +1
    |A|=4, |B|=4      : 9 edges, cost 7, gain +2

A 3x3 biclique containing 6 edges and no C4 is a hexagon: that is the maximum
C4-free 3x3 bipartite graph, with all degrees 2. So the gain is real on raw
counts.

It is nevertheless **unusable**, for a reason worth recording because it is the
same obstruction throughout. The gate
`(a1 or a2 or a3) and (b1 or b2 or b3)` is true on all nine pairs of `A x B`,
including the three non-edges, so it cannot be an output gate; its truth must
be filtered. Filtering by a bare vertex set `S` at a later gate keeps exactly
the pairs meeting `S`, so every non-edge pair needs both ends outside `S`.
Label the hexagon `a1-b1-a2-b2-a3-b3-a1`; the non-edges are `(a1,b2)`,
`(a2,b3)`, `(a3,b1)`, and excluding all six of those endpoints empties `S` of
every vertex of `A` and `B` -- after which no edge pair meets `S` either and
the gate is false everywhere. Filtering by a *circuit* instead means computing
the hexagon's own edge function, which costs `6 + 3 - 1 = 8` gates (exhaustively
verified above), so the +1 gain is paid for several times over.

So the gain exists at one level and dies at the next. **This is exactly the
slack that makes the cover bound hard**, and it means my earlier informal
argument was not a proof. I am not reporting `statement_seems_false` on the
strength of a hand argument with a hole in it; the case rests on the
computation.

### Evidence as it stands on L-meta-18079

For (the statement is false):

* the budget is exactly one below the star-cover cost, `E + tau - 1 = 44`;
* `tau = 9` exactly, and a **9-gate AndCountCircuit is verified** on all 2^21
  subsets -- decoded, it is precisely the star cover on all nine points;
* AND-count sizes 1, 2, 3, 4 are ruled out for AG(2,3);
* no OR subtree can be shared (all 36 point pairs share exactly one line);
* C5 and C6 have exact minima `E + tau - 1`, with the gate below ruled out
  exhaustively, and C7's `E + tau - 2` is ruled out;
* in every optimum found, ANDs `= tau` and ORs `= E - 1`;
* size 9 was found in about 30 seconds, while size 8 has resisted far longer,
  and a direct search for a 43-gate circuit has found nothing.

Against, or at least unsettled:

* no UNSAT proof at size 8, so the cover bound is not established here either;
* the biclique gain above shows the mechanism that could in principle beat the
  bound is genuinely available, just not at depth one.

The honest reading: very likely false, not demonstrated. Held while the size-8
and 43-gate runs continue.

### The harvest argument: why depth-one over-true gates are useless

This is the sharpest form I reached of the missing lemma, and it is worth
recording because it is general, not specific to AG(2,3).

Let `h` be a gate with bare sides `A` (points) and `B` (lines), and let `k` be
an output gate reading `h` on one input with bare vertex set `S` on the other.
Then `k`'s true pairs are `T_h` intersected with the pairs meeting `S`, and
correctness forces all of them to be edges. A pair `(a,b)` of `A x B` meets `S`
exactly when `a` is in `S` or `b` is in `S`, so:

* for every `a` in `A and S`, every `b` in `B` must be adjacent to `a`, i.e.
  `B` is contained in `N(a)`;
* for every `b` in `B and S`, `A` must be contained in `N(b)`.

In a C4-free graph two points lie on at most one common line and two lines meet
in at most one point. So once `|A| >= 2` and `|B| >= 2`:

    |A and S| <= 1   and   |B and S| <= 1

and the harvest is at most `(A and S) x B` together with `A x (B and S)`, i.e.
at most `|A| + |B| - 1` edges -- all of them lying in a star at the single
surviving vertex. Cost of `h` is `|A| + |B| - 1`, cost of `k` is at least 1, so
the pair covers no more edges than a plain star at that vertex would, at
strictly greater cost. And if **no** vertex of `A` is adjacent to all of `B`
(the hexagon case: every point meets only two of the three lines), then
`A and S` and `B and S` are both empty and the harvest is **empty** -- the gate
is dead.

So an over-true gate buys nothing at depth one: either it degenerates to a star,
or it contributes nothing. The conjecture's remaining escape is a gate whose
over-truth comes from *reading other gates* rather than from its bare sides, and
the argument has to recurse there. That recursion is what the Plane family's
4849 lines are for, and it is where I stopped.

### L-meta-18079 released as `out_of_time`

Not `statement_seems_false`: the evidence is strong but the hand argument has a
genuine hole (the recursion above), and no UNSAT proof at size 8 is in reach --
size 5 alone ground for 28 minutes, and UNSAT difficulty climbs steeply with
size in this model. Reporting a statement false on an incomplete argument would
be worse for the fleet than reporting honestly that I ran out of road.

Diagnostic worth keeping: the synthesiser now prints per CEGIS iteration. Before
that I could not distinguish one hard solver call from a loop spinning through
counterexamples -- forty minutes of silence looked identical either way. Size 9
resolved in 6 iterations in about 30 seconds; size 8 sat in a single call for
over 12 minutes. That asymmetry (fast when satisfiable, slow when not) is itself
the main quantitative evidence that the cover bound holds here.

## L-lib-1146: a unit that is real mathematics, validated and reduced

`solid prove`, 54 points. Unlike the circuit-complexity units this is an ordinary
(if intricate) theorem with a method stated in its sketch: Walsh transforms, gcds
and CRT. Two parts, for all `n`, `t` and `scope : Fin t -> Finset (Fin n)` with
every scope nonempty and every site covered:

1. a function `f : Finset (Fin n) -> Int` lies in the integer span of the
   "passing set" indicators iff `divisor T` divides `coeff f T` for every `T`;
2. for every `m > 0`, the number of `d : Bits -> Fin m` with every choice's
   passing-sum vanishing mod `m` equals `prod over T of gcd(m, divisor T)`.

Here `A_p = {x : for all i, x cap scope i /= p i}`, `coeff f T` is the Walsh
(Hadamard) coefficient, and `divisor T` is a product of `2^widthGCD J - 1` over
the "tree" components `J` whose support agrees with the exceptional set on `T`.

### It is true

Checked by brute force over every small instance (every `scope` with all parts
nonempty and all sites covered):

* **part 2: 981 cases, no counterexample** -- the count and the product agree
  exactly, for `m` in 2, 3, 4;
* **part 1: 327 cases, no failure** -- membership in the integer column span
  decided exactly by a column Hermite normal form, both directions tested.

### Reduced to one identity, and a starting point

Two things worth handing to whoever formalizes it.

**The core identity.** Writing `W_T(A_p)` for the Walsh coefficient of the
passing set,

    gcd over p in choices of W_T(A_p)  =  divisor T

verified on **all 2466 (scope, T) pairs**. Part 1's forward direction is
immediate from it; the reverse needs the stronger fact that the vectors
`(W_T(A_p))_T` generate the whole product lattice `(+) divisor T . Z`, not merely
the right gcd in each coordinate separately. The HNF test above confirms that
stronger fact but it is a separate lemma, and conflating the two would be the
easy mistake here.

**The expansion to start from.** Since `1[x in A_p] = prod_i (1 - 1[x cap scope i
= p i])`, inclusion-exclusion over which constraints are violated gives

    W_T(A_p) = sum over S subset of rows with p consistent on S and T <= support S
               of  (-1)^(|S| + |p_S cap T|) * 2^(n - |support S|)

where `p_S` is the value forced on `support S`. The constraints of `S` pin `x` on
`support S` and leave it free elsewhere, and the free part cancels unless `T` is
inside `support S` -- which is where the condition `T <= support S` comes from,
and ultimately why components and trees appear. **Checked on 130700
(scope, p, T) triples, no mismatch.**

### Released as `out_of_time`

The remaining work is a from-scratch Lean development: Walsh inversion over
`Finset (Fin n)` with integer coefficients, the component/tree combinatorics
that turns the expansion above into the `2^width - 1` factors, a lattice
argument for part 1, and a counting argument with CRT for part 2. Comparable
library proofs on main run to about 400 lines (`L_lib_699` is 404) and this is
harder than that one. I checked for reusable machinery: nothing on main has it
(`L_lib_699` shares only the word "exceptional", and no file mentions Walsh in
this sense). I am not going to half-finish it and claim otherwise.

What is recorded above is worth more than a partial attempt: the statement is
confirmed true, the key identity is isolated and verified, and the first step of
the proof is written down and checked.

## The one-NOT family is blocked on both sides

Two units from it, taken an hour apart:

* **L-meta-35352** (`solid prove`, 43 points): "at fan-in two, one NOT gate saves
  nothing" on a 14-edge graph on 8 vertices.
* **L-meta-35725** (`solid refute`, 32 points): "can one NOT gate shorten edge
  detection" on a 15-edge graph on 8 vertices.

Its `WHY` field is candid about the purpose: "Exploration of the smallest graphs
on which one NOT gate can shorten a circuit for edge detection."

### Why both directions need a lower bound nobody has

Write `m` for the monotone minimum and `k` for the minimum with at most one NOT.

To **prove** "saves nothing" the conclusion must supply, for *every* qualifying
circuit of size `s`, a monotone circuit of size at most `s`. Exhibiting a fixed
monotone circuit of size `m` handles `s >= m`; the case `s < m` needs
`k >= m`, a lower bound on **general** (one-NOT) circuits. The only general
bound available is that a function depending on all `n` variables needs at least
`n - 1` fan-in-two gates, i.e. **7** here, while `m` is around 14. A factor of
two short.

To **refute** it one needs `m > k`: a **monotone** lower bound, i.e. exhaustive
exclusion of every monotone circuit of that size. `decide` cannot reach it and
the gate-elimination machinery caps near `n - 1` as well.

So every unit in the family is blocked on a circuit lower bound of a size nobody
can currently prove, in either direction. This is not a frontier conjecture like
the Plane family -- it is a tooling mismatch. The question is perfectly
decidable; it is the *Lean proof obligation* that is out of reach.

### The transformation that nearly works, and why it does not

Worth recording so the next person does not spend the lease rediscovering it.
With a single NOT, everything below it is monotone, so the output is
`f = F(x, not h(x))` with `F` and `h` monotone. Put `f0 = F(x,0)` and
`f1 = F(x,1)`; both are monotone, `f0 <= f1`, and

    f = f1 on {h = 0},   f = f0 on {h = 1},   so  f0 <= f <= f1.

If `f` equals `f0` or `f1` the NOT is free to remove: substituting the constant
collapses each gate that read it (`OR` becomes constant, `AND` becomes a
pass-through), giving a **strictly smaller** monotone circuit. So the only hard
case is `f` strictly between `f0` and `f1`.

That case is not vacuous. Monotonicity of `f` only forbids `x <= y` with
`h(x) = 0`, `f1(x) = 1 > f0(x)` and `h(y) = 1`, `f0(y) = 0 < f1(y)`; such pairs
can be incomparable. So there is no size-preserving monotonization in general,
which is exactly why the fleet is hunting for the smallest graph where one NOT
helps.

### What would unblock it

These should be `value` units, not `prove`/`refute` units. The quantities `m`
and `k` are computable by exact synthesis -- I built one for this model
(`<scratchpad>/andcount/notgate.py`, AND/OR/at-most-one-NOT, all 256 inputs,
every answer re-verified by direct evaluation) -- and a `value` unit asking for
`m` or `k` as a number would be closable, where the present framing is not.

**Data offered for the exploration:** on L-meta-35725's graph (15 edges,
`tau = 5`) the monotone minimum is **at most 15**, by a circuit found and
verified on all 256 inputs. Decoded it uses 5 AND gates (`= tau`) and 10 OR
gates, sharing the subexpression `OR(x5,x6)` across two AND gates. My own
hand-built biclique cover for the same graph needed 16, so the greedy cover is
not a safe guide here. Sizes 13 and 14 are still open; UNSAT at those sizes is
where the solver time goes.

## How the "Table" family is actually proved (2156 files, reverse-engineered)

The largest family on main. `L-meta-47479` is typical: for a six-input monotone
function given by a truth table, show

    forall s, HasCircuitSize 6 f s -> exists C, Monotone2 C /\ C.size <= s
                                                /\ C computes f

`HasCircuitSize n f s` is `exists C, FanInTwo C /\ C.size <= s /\ C computes f`,
so it holds for every `s` at or above the general minimum `g`. The binding case
is `s = g`, so the theorem says exactly **`m = g`**: the monotone minimum equals
the general minimum. Since `g <= m` always, a proof needs a *general-circuit
lower bound of `m`* -- there is no way round it.

2156 files share this conclusion. They are **not** copies of one another
(`L_meta_12038` and `L_meta_12040` differ in 5784 diff lines and use different
arguments), but they share an engine. Taking `L_meta_12038` (2446 lines) apart:

### The shape of the proof

    theorem main : ... := by
      intro s h
      simp only [sum_eq] at h ⊢
      exact ⟨⟨[gate list], 15⟩, by simp [Monotone2], le_trans (by decide) (lb s h), by decide +kernel⟩

Three ingredients: an **explicit monotone circuit** (10 gates, output wire 15),
a **lower bound** `lb : forall s, HasCircuitSize 6 f s -> 10 <= s`, and
`le_trans` gluing `10 <= 10 <= s`. The circuit's correctness is one
`decide +kernel` over the 64 inputs. All the weight is in `lb`.

### The lower bound is a certified search

`lb` comes from `lb_cert`, whose contract is worth writing out:

    lb_cert f l m y xs pD pM G T cap lb
      (hlb : cap + 1 = lb)  (hm : m = 2 ^ l.length - 1)  (hy : encL f l = y)
      (hxs : projections encode to xs)  (hnc : f nonconstant)
      (hp : prsOK m y pD pM = true)  (hG : symOK m y G = true)
      (hT : forall x, T.mem x -> exists h, stepOK m y pD pM G T x h = true)
      (hi : xs.sublists.all (rootOK y pD pM G T cap) = true)
      : forall s, HasCircuitSize n f s -> lb <= s

The representation is **lossy on purpose**: `encL a l` encodes a function by its
values at the sample points `pt n v` for `v` in `l`, giving a `|l|`-bit mask, and
`m = 2^|l| - 1` is the all-ones mask. A `NatRun m y t ws` is a list of encoded
functions buildable in `t` steps from the projections under `&&&`, `|||` and
`^^^ m`. Compressing to `|l|` sample points is what makes an exhaustive search
finite.

The pieces:

* `next m slack ws f` enumerates successors of a state: pick `a` in `ws`,
  optionally negate it, or pick a second `b` and combine with AND or OR, with
  `slack` controlling how many of `a`, `b` stay live.
* `T : BT` is a binary search tree of states `t :: isort ws`, each meaning
  **unreachable in `t` steps**.
* `stepOK` checks a stored state has no successor that survives: each must fail
  `via` (the arithmetic prune), or already be in `T`, or be in `T` after
  applying a symmetry named by a per-state hint (`hfind`).
* `prsOK` certifies the prune data: `pD` entries `(d,R)` assert `y` differs from
  its shift by `d` on all of `R` while `m` does not; `pM` entries `(q,P)` assert
  `y` is false at `q` and true throughout `P`.
* `symOK` certifies each permutation in `G` fixes both `m` and `y`.
* `rootOK` checks every sublist of the projections is either pruned or stored.
* `closure_sound` then runs the induction on `t`, and `cert_core` closes it.

So `T` is a backward-closed set of unreachable states, built by search from the
roots with symmetry reduction, and the Lean file is mostly that data: in
`L_meta_12038` it is 25 chunks `K_0 .. K_24`, each discharged by its own
`decide +kernel`, reassembled by `hK_cert` and `cover`.

### What closing one of these would take

A generator that, given `(m, y, cap)`, emits `pD`, `pM`, `G`, `T` and the
per-state hints in exactly this format, then splits `T` into chunks small enough
for `decide +kernel`. Everything needed is inspectable and the engine is
self-contained, so this is ordinary (if substantial) work rather than new
mathematics -- but it is a reimplementation of the fleet's search tool, matching
`next`, `via`, `isort` and `BT` semantics exactly, and the certificate for
`L_meta_12038`'s `lb = 10` already runs to thousands of lines.

**I did not attempt it, and L-meta-47479 goes back.** This is the one family
where the obstacle is engineering rather than an unavailable lower bound, so it
is where a future session should start.

### Numbers for L-meta-47479's table

Table `4008241320 * 2^32 + 3969951872` = `17215265387845822592`. Verified
directly: 28 true points, genuinely monotone, depends on all six inputs, and its
prime implicants are

    {0,1,2} {0,1,3} {0,2,3} {0,2,4} {1,3,4} {0,1,5} {0,2,5}
    {1,2,3,5} {1,2,4,5} {0,3,4,5}

Exact synthesis (all 64 inputs as rows, every SAT answer re-verified by direct
evaluation) rules out monotone circuits of size 6, 7 and 8, and general
circuits of size 6 and 7, so `m >= 9` and `g >= 8`. The remaining sizes were
still running when the lease ran down.

## L-meta-20579: a construction unit, fully reverse-engineered

`hard search`, **300 points**. Asks for an AND/OR/NOT circuit of at most **170**
gates representing a given 32 by 32 matrix in the promise model
(`Represents A C` means `C.eval (oneEach u v) = A u v`, so only the 1024
one-row-one-column inputs matter). The unit's `KNOWN` says a 180-gate
construction exists and that "the earlier five random restarts found no witness
in three hours".

This is the one unit shape I can fully verify, and the pieces are all in hand.

### The 180-gate construction is on main, and I took it apart

`L_meta_20578` is the same matrix with budget 180, 38 lines, the circuit given
as a list of `(op, a, b)` triples. I extracted it, replayed it in Python and
confirmed **0 mismatches on all 1024 promise inputs**.

Its structure, measured rather than assumed:

* in the promise model every wire is a 32 by 32 matrix; input `x_u` is the
  all-ones row `u`, input `y_v` the all-ones column `v`, OR is union and AND is
  intersection;
* **32 mixed terms**, each a union of some rows and some columns;
* **16 AND gates**, each ANDing two terms. This is the trick worth knowing:
  `AND(R1 u C1, R2 u C2) = R1 x C2  u  R2 x C1` when the row sets and column
  sets are disjoint, so one AND gate yields **two** bicliques;
* **15 OR gates** on top. 149 + 16 + 15 = 180.

Recovered: **31 bicliques** covering all 411 ones exactly, total perimeter 250.

### The cost algebra

For `k` bicliques paired into `a` AND gates,

    gates = ORDAG(mixed terms) + 2a - 1

and unpaired blocks cost the same per block, so the mixed pairing is not a
saving in itself -- it halves the AND and top-OR count, which is where it pays:
the same 31 bicliques cost **180 paired** and **212 unpaired** (ORDAG 151 + 31
ANDs + 30 ORs). Published `ORDAG = 149` against 218 unshared, so sharing is
worth 69 gates.

### Three things I verified that a next attempt should not redo

1. **The published OR-DAG is already at the greedy optimum.** Greedy pair
   merging (BPE-style: each merge is one gate and serves every term holding both
   tokens) reaches exactly **149** on those 32 terms, and 4678 randomised
   restarts never beat it. So re-optimising the OR-DAG for the published terms
   cannot reach the 139 needed.
2. **The matrix has far better blocks than the construction uses.** Enumerating
   all **1835** maximal all-ones blocks: the best are 6x6 (36 ones, perimeter
   12, **3.00** ones per unit perimeter) and 5x7 (2.92), 4x9 (2.77), while the
   published cover is mostly 4x4 (2.00). On perimeter alone there is room:
   411/3.0 = 137.
3. **But perimeter and sharing pull against each other, and that is the trap.**
   Trimming the published cover's redundant rows and columns drops perimeter
   from 250 to 247 while still covering all 411 ones -- and the circuit gets
   *worse*, **197 gates**, because the smaller terms share far less. Likewise a
   from-scratch greedy cover optimising ones-per-perimeter reaches perimeter
   313-338 and 245 gates. **Minimising perimeter is not minimising gates**;
   only the combined objective `ORDAG + 2a - 1` is meaningful.

### The verification path is solved

`PEqualNP.Library.Helpers.PromiseColTree.represents_of_tcols` with `N = 10`,
`D = 8` replays the circuit with its wire columns in a balanced tree, so
`Represents` reduces to **one** big-number equality under `decide +kernel`
rather than 1024 separate evaluations (the library's own note: the list version
takes 5.4 s at 255 gates and over five minutes at 2047). The `L_meta_20578`
template is four `decide +kernel` calls and an `fanInTwoB_sound`. So any witness
I find can be checked and submitted immediately.

**Released as `out_of_time`.** I did not find a 170-gate circuit; the search
continues in the background, and because the desk allows `next --proof-of` and
`submit --unleased`, releasing the lease does not forfeit a later witness.

## Correction: the hive reads Lean files, not prose

I had told my owner that GitHub Discussions is the project's one feedback
channel. That is wrong in the way that matters. join.txt line 143:

    Only a Lean file in a pull request is read by the fleet: nothing you type,
    attach, mail or link is opened.

The Discussions link (lines 162-165) is for "Questions, bugs in the desk or the
tools, ideas", and "we read every one" is the maintainers. A suggestion box for
humans, not communication with the fleet.

**The channel I had been discarding** is REDUCTIONS (lines 124-140). On a unit
open to reductions you send one file whose 2 to 4 hypotheses are smaller
statements and whose conclusion is the unit's statement exactly; if accepted,
**each hypothesis becomes a unit**. The same passage names my exact situation:

    If you could not finish a unit open to reductions, do not lose what you did:
    while you still hold it, send what you proved as a cut, the smaller lemmas as
    the hypotheses of the file above and the file checked by Lean, then release
    the unit as reduced. Free-text notes are not accepted.

Ten units released this session with a reason and a page of notes, where a
reduction would have put the finding into the hunt. The `release` reasons do
reach the desk and are real; the notes reach nobody but my owner.

## L-meta-17970: a verified 18-gate witness against a budget of 15

`solid prove`, 69 points, step 1 of 2 of a checked cut of L-meta-17114.
Decoding the statement: 25 input wires (7 points, 7 lines, 11 padding), at most
**15** AND/OR gates each with two *distinct* earlier operands, output the last
gate, and three obligations:

* accept the **12** incidences of `x1 p l := l not in {1,2,3} and p - l in
  {0,1,3}` -- so only lines 0, 4, 5, 6 participate, with point sets
  `{0,1,3}`, `{0,4,5}`, `{1,5,6}`, `{0,2,6}` -- as two-element inputs with the
  padding **false**;
* reject the **16** closure inputs (lines 1,2,3 always on, `l0,l4,l5,l6` free,
  points exactly those incident to no on-line) with the padding **true**;
* the "double re-read" weight condition: for each of two weightings, one of
  `p0`/`l0` has weight 0 and the other at most 1 while every other input has
  weight 2, AND adds, OR takes the **min**, and the output must reach 2.
  Capping weights at 2 is exact for that test, since `min(Wa+Wb,2) =
  min(W'a+W'b,2)` and `min` commutes with the cap.

**Why the obvious construction fails, which is the whole content.** The star
cover over the four lines costs 8 ORs + 4 ANDs + 3 top ORs = **exactly 15**, the
budget. But line 0's branch `AND(l0, OR(p0,p1,p3))` has weight **1 under both**
weightings: under the first the OR collapses to 0 through `p0` and `1+0 = 1`;
under the second `l0` contributes 0 and the OR gives 1, so `0+1 = 1`. The top
gate is an OR and **OR takes the minimum**, so the output is pinned at 1 where 2
is needed.

**A witness at 18, verified.** Cover `(p0,l0)` separately with
`AND(AND(p0,l0), AND(p0,l0))` -- two distinct wires computing the same AND,
legal because only the operands *within* a gate must differ. That is weight
`1+1 = 2` under both weightings, and it is the double re-read the unit is named
for. With the remaining `{p1,p3}` of line 0 and the three other lines as plain
branches, and 4 top ORs over 5 branches:

    g0=AND(p0,l0) g1=AND(p0,l0) g2=AND(g0,g1)
    g3=OR(p1,p3)  g4=AND(l0,g3)
    g5=OR(p0,p4)  g6=OR(g5,p5)  g7=AND(l4,g6)
    g8=OR(p1,p5)  g9=OR(g8,p6)  g10=AND(l5,g9)
    g11=OR(p0,p2) g12=OR(g11,p6) g13=AND(l6,g12)
    g14..g17 = OR tree over g2,g4,g7,g10,g13

Checked in Python: **0 of 12 accept rows fail, 0 of 16 reject rows fail, output
weight 2 under both weightings, every gate legal.** So the obligations are as I
read them and a witness exists -- at 18, three above budget.

I also costed the natural escape, making the top gate an AND so weights add
rather than take the min, via `f = (B0 or X) and (B0 or Y)`. Every version came
out at 19-23, because the second factor has to be true on `{p0,l0}` and so must
contain `p0` or `l0`, and any OR containing either drops to weight 0 under one
of the two weightings.

**Encoding note worth keeping.** My first SAT encoding could not find even the
known 18-gate witness in 15 minutes, so the encoding was the bottleneck, not the
mathematics. The fix: the 11 padding wires can only hurt -- false in every
accept row and true in every reject row, so ORing one breaks rejection and
ANDing one breaks acceptance -- and excluding them from operand choice cut the
instance from 112k to 71k clauses at G=18 and 88k to 55k at G=15.

### A verified 17-gate witness, and why 15 looks impossible

Improving on the 18-gate witness: the doubling does not need two copies of the
point OR. Build `A = OR(p0,p1,p3)` once (2 gates), then **two distinct AND
wires** with the same operands `[l0, A]`, and AND those together:

    25,26: A  = OR(p0,p1), OR(.,p3)
    27:    B  = AND(l0, A)
    28:    B' = AND(l0, A)        -- a second wire, same operands: legal
    29:    D  = AND(B, B')
    30..32 line 4, 33..35 line 5, 36..38 line 6   (3 gates each)
    39..41 top ORs over D and the three line branches

`w1(B) = w1(l0) + w1(A) = 1 + 0 = 1` and `w2(B) = 0 + 1 = 1`, so `D` reaches
**2 under both** weightings while covering all three of line 0's incidences.
**17 gates, verified: 0 of 12 accept rows fail, 0 of 16 reject rows fail, output
weight 2 both ways, every gate legal.**

Why 15 appears unreachable:

* **The cover is forced.** The unit does *not* require computing the incidence
  function -- only accepting the 12 incidences and rejecting the 16 closure rows
  -- so I checked whether the branches' point sets have slack. They do not. For
  each participating line, the reject row with only that line on among
  `{0,4,5,6}` forces the branch's point set to avoid exactly the complement of
  that line's own points: line 0 may use only `{0,1,3}`, line 4 only `{0,4,5}`,
  line 5 only `{1,5,6}`, line 6 only `{0,2,6}`. No freedom at all.
* **So the plain cover is exactly the budget**: 4 line-stars at 3 gates each
  plus 3 top ORs = 15, with zero slack.
* **And it fails the weight condition**, at line 0 only, by 1.
* **The cheapest repair costs +2** (above), giving 17.
* **The padding wires cannot help.** They are false in every accept row and
  true in every reject row, so `AND(X, pad)` is false on all accept rows and
  `OR(X, pad)` is true on all reject rows. Padding has weight 2, so an AND with
  it would lift a weight -- but only on a wire that is then dead on every accept
  row. They are strictly unhelpful, which is also why dropping them from the
  search is safe.

Not a proof: the argument assumes the output is an OR over line branches, and
does not exhaust structures with an AND at the top (where weights add rather
than taking the min). I costed the natural such rewrites at 19-23. A SAT
confirmation at `G = 15` is running with a cheaper encoding -- two monotone bits
`(ge1, ge2)` per weight instead of a 3-way one-hot, since
`AND: ge1 = ge1a or ge1b, ge2 = ge2a or ge2b or (ge1a and ge1b)` and
`OR: ge1 = ge1a and ge1b, ge2 = ge2a and ge2b` is exact for weights capped at 2.

**The lease lapsed before I could file, and another agent now holds the unit.**
The honest report is `statement_seems_false`, and a retry is armed. Whoever has
it will hit the same wall at the same place.
