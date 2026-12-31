Supplementary code for "Improved Differential and Linear Cryptanalysis of Dialga"
=================================================================================

Guoqiang Liu and Bing Sun, College of Science, National University of Defense
Technology, Changsha, China.

This package contains the cipher model, the search and measurement programs,
the artefacts they write and the stored solver output for every computed
number in the manuscript. It runs as it stands: each program puts its own
parent directory on sys.path and reads artefacts from results/ beside it, so
the commands below are given relative to the directory holding this file.

The reference implementation in dialga/cipher.py is written from the published
specification and not derived from the designers' code. No part of any other
author's document is redistributed here; where a published table is used as a
comparison, its values are transcribed with the page and table number in the
source file that carries them (dialga/spec.py, scripts/rt_calibrate_appD.py).


1. Requirements
---------------

The versions used are:

  python      3.14
  numpy       2.4        measurement on the reference implementation
  python-sat  1.9        bit-level SAT; cadical195, glucose42 and lingeling
  gurobipy    13.0       cell-level MILP
  ortools     9.15       one enumeration in scripts/gate_twostage.py

The searches ran on one machine with an Intel Core i9-13905H (14 cores, 20
threads) and 32 GB of memory; Appendix B of the paper lists the wall-clock
times, and section 10 below how they are read off the logs.

The SAT programs need no licence. The MILP programs need a Gurobi licence;
their results are in results/ and are read by the programs that depend on
them, so the SAT side can be rerun without one.

Three programs are self-tests of the model and need no solver at all:

  python -I -B scripts/reprice_selftest.py     0.1 s
  python -I -B scripts/diffusion.py            0.2 s
  python -I -B scripts/cell_layer_check.py     20 s

Each exits 0 when it passes. One program exits 1 by design: see section 11.


2. Layout
---------

  dialga/     the cipher, the models, and the constants of the specification
  scripts/    one program per computation, each with its usage line
  results/    the artefacts, in JSON; results/rev_20261228/ holds those of
              the revised version (sections 6, 7 and 10 below)
  logs/       stored output of the long runs, with their times

Every program names its output file on the command line, so a command below
and the artefact it writes carry the same name.


3. The reference implementation and the conventions (Section 2.2)
------------------------------------------------------------------

The written specification leaves three conventions open: the byte order of a
128-bit value inside the 4x4 state, the bit numbering inside a cell, and the
direction of the bit permutation Pb. All eight combinations are tried against
the twelve published test vectors.

  python -I scripts/calibrate.py

Ten of the vectors are fully determined by the specification. Exactly one
combination reproduces all ten and no other combination reproduces any of
them; the program exits 0 only in that case. The other two vectors, for
Dialga-256-PA, are reported separately (section 11). The per-round vectors of
the appendix are checked separately, including which intermediate value the
specification's "r_k" denotes:

  python -I scripts/check_per_round.py


4. Verification of the models (Section 2.2)
-------------------------------------------

The cell layer of the differential and of the linear model is compared with
the reference implementation's 8-bit SubCell over all 262144 pairs, and a
three-round linear trail is measured on the round function.

  python -I -B scripts/cell_layer_check.py          -> results/model_acceptance.json
  python -I -B scripts/lin_measure.py 3 0 26

Both cell layers disagree with the reference SubCell on no pair, and the
three-round trail predicted at 2^-7 measures 2^-7.036 over 2^26 samples.

The impossible-differential model is checked in the other direction, since
there unsatisfiability is the result and the failure mode is a constraint that
is too tight:

  python -I -B scripts/id_validate.py

The related-tweak model is calibrated against the one exact value the design
document states, the 8-round 4/2/2 characteristic of its Appendix D, whose
differential characteristic probability it gives as 2^-49 rather than as a
bound. The example lies in the 12-round structure (Section 5.3). With its six
published differences pinned there, the model admits a characteristic of
weight 49, found by Glucose 4.2 under a totalizer and repriced from the 8-bit
tables; the record is RT_six_endpoint_calibration in

  python -I -B scripts/probability_boundary_audit_20261011.py
                            -> results/probability_boundary_audit_20261011.json

Placed in the 20-round cipher instead, the same six differences admit no
characteristic at any weight probed: scripts/validate_rt.py exits 1 for that
reason, and the stored results/rt_calibrate_appD_*.json record the probes.
Section 5.2 explains why the example belongs to the 12-round structure.

Two further model questions are settled by measurement rather than by reading
the code: which direction masks propagate in (scripts/lin_rule_test.py) and
whether the model collapses correctly when one side of a differential-linear
trail is empty (scripts/dl_reduce.py).


5. The starting phase (Section 3)
---------------------------------

Minimum active S-boxes at the cell level, all four phases (Table 2):

  python -I scripts/as_single_tweak.py 8                    -> results/as_single_tweak.json
  python -I scripts/as_single_tweak_range.py 9 12 results/as_st_9_12.json

The phase-0 column reproduces the published row at 4 to 12 rounds. At 10
rounds the weakest phase gives 48 against 52 at phase 0.

Whether an entry is a certified minimum or only an incumbent rests on the
solver's termination status and dual bound, which the objective alone does not
show, so both are recorded:

  python -I scripts/audit_st_cell_bounds.py results/st_cell_bound_audit.json 120 10

Of the 40 entries 38 terminate with status OPTIMAL and 2 with TIME_LIMIT. The
two uncertified ones are both at 10 rounds, with incumbent 52 against dual
bounds of 36 and 40, and the manuscript reports those bounds rather than the
incumbents.

Minimum linear trail weight by phase (Table 3), in the design document's own
convention of twice the trail weight:

  python -I -B scripts/lin_phases.py 5 results/lin_phases_fixed.json

The four phases coincide up to four rounds. At five rounds three phases give
48, matching the published value, and the fourth gives 42, that is a squared
correlation of 2^-42 against 2^-48.

Rows 6 to 8 of Table 3, and Property 1, come from two pipelines that share no
search code. The first asks the model of lin_phases.py one weight bound at a
time, each query in a process of its own, because the CaDiCaL binding cannot
be interrupted and a time limit has to be enforced from outside. Its controls
are checked first:

  python -I -B scripts/lin_probe_selftest.py
  python -I -B scripts/lin_runner.py run results/lin_long/plan.json \
      results/lin_long/state.json
  python -I -B scripts/lin_runner.py report results/lin_long/state.json

The shipped state.json holds every answer, and every *.out.json and
*.bounds.json beside it is one query with the lower bounds it was given; only
proved values enter those bounds. Running "run" on the shipped state resumes
it, so start from a new state path to repeat the search. The 8-round queries
at weight 40 take 1.4 to 2 hours each.

The second pipeline enumerates the activity patterns of at most W active
cells and tests each with a CNF rebuilt from the reference tables. Its checks
are tested first by planting two faults, which they must catch:

  python -I -B scripts/test_lin_exclusion_recheck.py
  python -I -B scripts/lin_exclusion_recheck.py 8 0 40 results/lin_recheck/r8_p0_w40.json
  python -I -B scripts/lin_recheck_queue.py results/lin_recheck/queue.json

Exit code 0 means no trail of weight at most W exists, 1 that one was found.
At 8 rounds and W = 40 every phase is excluded, over 256 to 432 patterns per
phase in 5 to 9 minutes. The 7-round trail of weight 38 at phase 0, which
gives the published 76, is checked against the first pipeline's model and
repricing:

  python -I -B scripts/check_r7p0_trail.py results/lin_recheck/r7_p0_trail.json

The two pipelines are merged, and the two 6-round trails below the published
66 are measured on the reference round function over the rounds a sample of
2^26 resolves:

  python -I -B scripts/lin_long_table.py        -> results/lin_phases_long.json

As twice the weight, the minima are 66, 66, 62, 64 at 6 rounds and 76, 78,
78, 78 at 7 rounds. At 8 rounds phases 0 and 3 are proved at 86, and phases
1 and 2 are at least 86 with trails of 90 found. Both measured segments are
predicted at 2^-7 and measure 2^-7.01.

Linear hulls, which the design document does not evaluate. Each run takes the
endpoint masks and a weight cap; the three shipped artefacts record the masks
they were run on, for instance

  python -I -B scripts/lin_hull.py 3 0 \
      00020000000080000000000084000000 80800080404000402020002000000000 \
      14 results/lin_hull_3_0.json

At three rounds the hull is the single trail. The two five-round runs are
exhaustive within caps of 31 and 28, each standing seven bits clear of its own
optimum, and each finds one further trail: the hull gains 0.0014 bits at phase
0 and 0.087 bits at phase 3. The caps and the histogram of trail weights are
in the artefacts.


6. Single-tweak characteristics (Section 4)
-------------------------------------------

Minimum characteristic weight by phase at one to five rounds (Table 4):

  python -I scripts/st_table.py 5 results/st_phases_r5.json

Every entry of the table is a proved minimum: the artefact records, per entry,
that each weight below it was shown unsatisfiable. The five-round row is
51, 50, 50, 44 against the published 51, so the best five-round characteristic
has probability 2^-44.

Rows 6 and 7 of Table 4 come from an ascending driver over the two-stage
search: at each threshold W it enumerates every activity pattern of at most
W/2 active cells and tests each at the bit level. A threshold counts only if
the enumeration did not fill its pool, and the run stops at the first one that
does. The first threshold must itself be a proved lower bound.

  python -I -B scripts/table4_driver_20261228.py 6 0 60 71 results/rev_20261228/t4_r6_p0.json 150000 2
  python -I -B scripts/table4_driver_20261228.py 6 1 60 71 results/rev_20261228/t4_r6_p1.json 150000 2
  python -I -B scripts/table4_driver_20261228.py 6 3 65 71 results/rev_20261228/t4_r6_p3.json 150000 2
  python -I -B scripts/table4_driver_20261228.py 7 0 70 79 results/rev_20261228/t4_r7_p0.json 150000 2
  python -I -B scripts/table4_driver_20261228.py 7 2 77 79 results/rev_20261228/t4_r7_p2.json 150000 2

At 6 rounds phases 0 and 1 exclude every weight up to 67 and fill the pool at
68, and phase 3 has minimum 65. At 7 rounds phase 0 excludes every weight up
to 79, and phase 2, starting from the exclusion of 76 in
results/ts_r7_w76_p2.json, excludes 77 and 78 and finds 79.

Threshold queries at the two round counts the data limits make interesting:

  python -I scripts/gate.py 7 79 results/ts_r7_w79_p2.json
  python -I scripts/gate_twostage.py 7 79 1 results/ts_r7_w79_p1.json
  python -I scripts/gate_twostage.py 7 79 3 results/ts_r7_w79_p3.json

The two-stage program enumerates cell-level activity patterns and tests each
at the bit level. At phase 2 it returns a witness of weight 79. At phases 1
and 3 it exhausts 30600 and 56312 patterns and returns none, which is the
exclusion the eight-round corollary rests on.

Those two exclusions are rechecked by a second pipeline that shares no search
code with the first: the S-box clauses are regenerated from the 8-bit SubCell
tables, the cardinality constraint uses a different encoding, and enumeration
and refinement use different solvers.

  python -I -B scripts/st_exclusion_recheck.py 7 1 79 results/recheck_r7_w79_p1.json
  python -I -B scripts/st_exclusion_recheck.py 7 3 79 results/recheck_r7_w79_p3.json

It reproduces the pattern counts and finds nothing satisfiable. Its
calibration controls run first and must pass before the search: the three
witnesses of weight 44, 64 and 79 have to come back at those weights.

Longer rounds, and the extension of the seven-round witness:

  python -I -B scripts/st_long_probe.py 9 2 82
  python -I -B scripts/extend_st_witness.py

Clustering (Section 4.4, Table 5). The characteristics between fixed endpoints
are enumerated by excluding each one found by its SubCell input and output
bits, up to a weight cap, and every one is re-priced from the 8-bit tables:

  python -I -B scripts/st_cluster_20261228.py 5 3 00100000010000000001000018000000 \
      02000202020002020002020200080808 60 results/rev_20261228/cluster_r5_p3.json 36000
  python -I -B scripts/st_cluster_20261228.py 6 2 00000800000000000200000000000021 \
      00000000000808080200020220200020 78 results/rev_20261228/cluster_r6_p2.json 36000
  python -I -B scripts/st_cluster_20261228.py 7 2 20000000000080210000009020800000 \
      00000000000101010000000001000101 91 results/rev_20261228/cluster_r7_p2.json 36000
  python -I -B scripts/st_cluster_verify_20261228.py results/rev_20261228/cluster_r5_p3.json \
      results/rev_20261228/cluster_r6_p2.json results/rev_20261228/cluster_r7_p2.json

The three runs find 2, 9 and 16 characteristics, for differentials of
probability 2^-43.68, 2^-63.06 and 2^-77.27. The program is calibrated on two
3-round differentials, enumerated the same way and then measured on the
reference round function with a fresh round key per round and per pair, over
2^26 pairs:

  python -I -B scripts/st_cluster_20261228.py 3 0 00000008020000000000000000000800 \
      00404040004040400010101000000000 34 results/rev_20261228/cluster_cal_r3_p0.json
  python -I -B scripts/st_cluster_20261228.py 3 2 00000100000100000000000000000004 \
      00000000808000808080008020200020 34 results/rev_20261228/cluster_cal_r3_p2.json
  python -I -B scripts/cluster_measure_20261228.py results/rev_20261228/cluster_cal_r3_p0.json \
      26 results/rev_20261228/cluster_meas_r3_p0.json
  python -I -B scripts/cluster_measure_20261228.py results/rev_20261228/cluster_cal_r3_p2.json \
      26 results/rev_20261228/cluster_meas_r3_p2.json

The predictions are 2^-13.42 and 2^-13.68, and the measurements 2^-13.42 and
2^-13.69.

Key dependence of the seven-round characteristic (Section 4.5). Two
consecutive rounds of the witness carry a segment probability that is either
2^-7 or 0 according to a bit s of one byte of the tweakey schedule. With the
tweak and every other key byte fixed, sweeping K1[10] over its 256 values
gives s = 0 for exactly 128 of them, at every tweak tried:

  python -I -B scripts/shift_over_tweaks_20261201.py results/shift_over_tweaks_20261201.json
  python -I -B scripts/verify_shift_claim.py         -> results/verify_shift_claim.json

The second program drives the two rounds on the reference implementation under
random real master keys. The local cone is then exhausted, and the boundary
optima rechecked under a different solver and cardinality encoding:

  python -I -B scripts/probability_boundary_audit_20261011.py


7. Related-tweak characteristics (Section 5)
--------------------------------------------

A window is a contiguous run of rounds, and its position fixes the phase of
the data path and of the tweakey schedule together, which is why the search is
over starting points rather than over a pair of independent phases.

  python -I scripts/rt_sweep.py 20 9 results/rt_sweep_9b.json 2

With a non-zero difference entering the data path, seven of the eight
nine-round positions are solved to optimality and the best is 24 active cells,
at rounds 7 to 15. The eighth stops at the time limit with a dual bound of 32,
and the manuscript reports that gap rather than the incumbent. Without that
restriction (Table 6, second row) the positions come from the first sweep,
with a rerun of the row the first sweep left at its time limit and a run of the
last row:

  python -I -B scripts/rt_zero_dp_20261228.py 20 9 results/rev_20261228/rt_zero_dp_20r_9.json 2 1800 3
  python -I -B scripts/rt_sweep9_row10_any_20261228.py results/rev_20261228/rt_sweep9_row10.json 3600 4

Every row is then optimal and the best is 17, at rounds 6 to 14.

Appendix C of the design document tabulates minima by the two starting phases
taken as independent parameters. Read as the first r rounds of the cipher
with the two phases as labelled, its Table 23 is not reproduced: at 4, 5 and
7 rounds the model gives fewer active cells in every entry.

  python -I -B scripts/appc_compare_20261228.py <ePrint 2026/547 PDF> \
      results/rev_20261228/appc_prefix_r4_9.json 4 9 600 2

The program reads Table 23 off the PDF, which is not part of this package.

The 12-round variant is a Dialga instance in its own right, and the design
document's worked examples attack exactly that shape:

  python -I -B scripts/rt12_search.py 900 results/rt12_cells.json

Two splits are reproducible, 4/2/2 and 5/2/2; both cell-level minima are
certified, and the calibration row records that the model returns weight 49 on
the Appendix D 4/2/2 example, which the design document gives as 2^-49. With
a zero data-path input allowed, the 8-round minimum stays at 21 and the
9-round one falls from 28 to 25:

  python -I -B scripts/rt_zero_dp_20261228.py 12 8 results/rev_20261228/rt_zero_dp_12r_8.json 1 1800 2
  python -I -B scripts/rt_zero_dp_20261228.py 12 9 results/rev_20261228/rt_zero_dp_12r_9.json 1 1800 2

The bit-level search at 9 rounds (rounds 2 to 10) and its independent check:

  python -I -B scripts/rt_twostage.py 12 2 9 72 results/rev_20261228/rt12_bit_w72.json 20000 36 900
  python -I -B scripts/rt12_verify_20261228.py results/rev_20261228/rt12_bit_w72.json 12 5 2 \
      results/rev_20261228/rt12_bit_w72_verified.json 3000000

The witness has weight 72; the checker re-evaluates every transition from the
8-bit tables and replays every tweak injection on the reference
implementation. The 9-round example of Appendix D (Table 25 of the design
document) is not a characteristic of this structure. Its two t1 differences
are one schedule round apart, and that round cannot map one to the other; the
first program shows it on the reference implementation alone, the others
with the SAT model, under every pair of phases and with each published
difference left free in turn, with the 8-round example as control:

  python -I -B scripts/appD25_direct_20261228.py results/rev_20261228/appD25_direct.json
  python -I -B scripts/appD_phases_20261228.py results/rev_20261228/appD_phases.json
  python -I -B scripts/appD25_diag_20261228.py results/rev_20261228/appD25_diag.json 2000000
  python -I -B scripts/appD25_12r_20261228.py results/rev_20261228/appD25_12r.json

Extending the published characteristic, bounded on both sides rather than only
found:

  python -I -B scripts/rt_optimize_completion_20261011.py


8. Differential-linear transitions of the S-box (Appendix A)
------------------------------------------------------------

The deterministic transitions of the S-box, that is the pairs (difference,
output mask) whose correlation is +-1:

  python -I -B scripts/dl_reduce.py
  python -I -B scripts/dl_verify.py 3 2 0 26

There are nine in all, so the switch in a differential-linear trail can be
crossed without loss of correlation. On an 8-bit cell a transition is
deterministic exactly when each nibble half is; the count over the four 8-bit
tables of the reference implementation is 1089 at every cell position:

  python -I -B scripts/dl8_count_20261228.py results/rev_20261228/dl8_count.json


9. Impossible differentials (Section 6)
---------------------------------------

The cell-level model is the wrong granularity for the designers' claim, which
is a statement about single bits, so the search is bit-level (Table 7):

  python -I -B scripts/id_bitlevel.py 20 6 results/idb_6_full.json single
  python -I -B scripts/id_bitlevel.py 20 7 results/idb_7_full.json single
  python -I -B scripts/id_bitlevel.py 20 7 results/idb_7_related_full.json related

At six rounds the single-tweak search returns 192 impossible differentials out
of 81920 endpoint pairs; at seven rounds neither setting returns any out of
98304. The eight- and nine-round sweeps cover seven structures each at the
reduced width of 32 bits per end, that is 7168 endpoint pairs.

The six-round results are rechecked with a CNF regenerated from the 8-bit
SubCell implementation, importing no cached clause set:

  python -I -B scripts/id_independent_recheck_20261011.py

Of its 634 checks, 626 return UNSAT and 8 return SAT; the satisfiable ones are
the controls, which lie outside the set claimed impossible.


10. Cost of the searches
------------------------

Table 9 of the paper is read off the logs and result files by

  python -I -B scripts/runtimes_20261228.py results/rev_20261228/runtimes.json

The stored output in logs/ carries the measured times. The nine-round
related-tweak sweep is the longest single run at the cell level: its positions
take between 10 and 900 seconds each, the last being the time limit. The
bit-level threshold queries at seven rounds run per activity pattern, and the
enumerations of 30600 and 56312 patterns dominate the single-tweak side. The
linear searches of Section 3.3 take longest: the answered queries of the first
pipeline at 7 and 8 rounds took 0.3 to 14.6 hours each, and the runs of the
second pipeline 17 seconds to 54 minutes. Everything else in this package runs
in minutes.


11. The two test vectors of Dialga-256-PA (Section 2.2)
-------------------------------------------------------

The two published vectors for Dialga-256-PA derive their second tweak block as
T1 = phi(T0), and Section 2.5 of the design document introduces phi without
defining it. A catalogue of 57 candidates is tried against those two vectors:

  python -I scripts/recover_phi.py

This program exits 1, which is the result: no candidate reproduces both
vectors.


12. What is not here
--------------------

The manuscript itself, its bibliography and the programs that typeset and
check it are not part of this package. Neither are the documents of other
authors, nor any text or page image taken from them, nor the programs that
read them.
