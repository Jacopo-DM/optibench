# PLAN.md

format: plan-tree 1

## Goals

A library of optimisation test functions with known answers, built from the
optimisation pages of the SFU Virtual Library of Simulation Experiments, for
testing optimisation algorithms (CGP-based ones from `entwined`, and any
other). The approved specs are in DESIGN.md, the goals and tasks below.
The four open network goals were asked for by `multineat` and approved on
2026-10-24, to be done in this order. Their full text is in DESIGN.md Specs,
"Approved goals: the network tasks".

### G0 upkeep

Work that no goal planned.

- done: 0 since 2026-12-08, closed G0T3 to G0T5, of them dropped G0T3 to G0T5

- G0T1 build a Sphinx docs site on GitHub Pages
  - status: approved
  - priority: 3
  - check: user. The docs site opens on GitHub Pages and its pages read well.
  - note: was task 6, "open (the user, 2026-10-23: yes, later)". Use
    `/zz-2-01-docs`, which only the user starts.
- G0T2 give the slowest BBOB functions more room under the speed budget
  - status: proposed
  - priority: 3
  - check: user. With the Mac at load 8, the table of `uv run python -m optibench.scripts.timing` shows f16, f21 and f23 under 100 ms.
  - files: src/optibench/functions/bbob_common.py
  - note: was a known problem. The budget is 0.1 s per 100,000 points at
    d = 10. f16 takes about 93 ms, so it may cross the budget under load,
    103 ms on 2026-10-17 with another test suite running, old and new code
    alike. On 2026-10-18, at load 8 from another session's browser tests,
    f21 (108 ms), f23 (134 ms) and f16 (147 ms) were over, with no change to
    their code. Rerun at lower load, all 83 passed. T_osz (shared by seven
    BBOB functions) and the rotations are 37 ms of f16's time, and a faster
    T_osz would help all seven.
- G0T6 name the `optibench` group in the help of entwined's `--rows` flag
  - status: proposed
  - priority: 3
  - repo: ../203_entwined
  - check: `grep -A4 '"--rows"' ../203_entwined/src/benchmarks/search_probe.py | grep -q optibench`
  - files: src/benchmarks/search_probe.py
  - note: was in Current state, left for `entwined`'s own sessions, because on
    2026-10-25 the Legion's `better-search` held an unpushed commit (fac479d)
    and a Mac commit would have split the branch. The help says "groups
    (panel, hard)". Still so on 2026-12-08.
- G0T7 correct the test count in entwined's CLAUDE.md
  - status: proposed
  - priority: 3
  - repo: ../203_entwined
  - check: `! grep -q '384 tests on Linux' ../203_entwined/CLAUDE.md`
  - files: CLAUDE.md
  - note: was in Current state, left for `entwined`'s own sessions as G0T6.
    It says "384 tests on Linux, 2 of them macOS-only" while the Mac collects
    385. Still so on 2026-12-08.
- G0T8 merge Dependabot's open pull requests
  - status: approved
  - priority: 2
  - check: `gh pr list --author app/dependabot --json number --jq length | grep -qx 0`
  - files: uv.lock, .pre-commit-config.yaml, .github/workflows/ci.yml, CLAUDE.md
  - note: On 2026-12-08 three were open with passing checks, #9 (setup-uv
    10.4.1), #10 (uv-pre-commit 0.13.12) and #11 (nine Python packages, ty
    1.0.0 among them). The uv version in `ci.yml` must equal the one of
    uv-pre-commit, and CLAUDE.md names both versions as exceptions to the
    templates.

### G1 network-fit

A network can be scored on fitting any registered function and on drawing a
target image. Each task below follows "Spec: network-fit" in DESIGN.md.

- kind: new behaviour
- status: approved
- added: 2026-10-24
- check: `uv run --locked pytest -q --no-cov tests/test_networks_fit.py tests/test_images.py tests/test_networks_image.py`

#### G1S1 fit a function

A network is scored on any registered problem, where the exact function scores
0 and the mean scores -1.

- status: approved
- check: `uv run --locked pytest -q --no-cov tests/test_networks_fit.py`

- G1T1 score a network on copying any registered function
  - status: approved
  - priority: 1
  - check: `uv run --locked pytest -q --no-cov tests/test_networks_fit.py`
  - files: src/optibench/networks/fit.py, src/optibench/networks/__init__.py, tests/test_networks_fit.py, src/optibench/README.md, CODEMAP.md
  - risk: low
  - cost: about 100 lines and as many of tests, no new dependency
  - serves: the check of G1S1
  - note: the tests run on every registered problem, where a policy that
    returns the scaled target scores 0 and one that returns the sample's mean
    scores -1. They also cover the pass mark, the same score for the same
    seed, and the ValueError for a sample of equal targets.

#### G1S2 match an image

The drawn targets exist as points and as a network task. The point problems
pass the tests of every problem, and a network that returns the target scores 0.

- status: approved
- check: `uv run --locked pytest -q --no-cov tests/test_images.py tests/test_networks_image.py tests/test_all_problems.py`

- G1T2 add the smiley as a problem whose variables are the pixels
  - status: approved
  - priority: 2
  - check: `uv run --locked pytest -q --no-cov tests/test_images.py tests/test_all_problems.py tests/test_formula.py`
  - files: src/optibench/functions/images.py, src/optibench/functions/__init__.py, src/optibench/functions/references.py, src/optibench/registry.py, src/optibench/__init__.py, tests/test_images.py, tests/test_all_problems.py, tests/test_formula.py, src/optibench/README.md, CODEMAP.md
  - risk: medium
  - cost: about 120 lines and as many of tests, the new suite "image"
  - serves: the check of G1S2
  - note: the tests pin the minimum 0 at the target, sizes 10 and 16, and the
    errors for wrong constants. The risk is that the tests of every problem
    must accept the new suite. The timing script needs no exception.
- G1T3 add the rings and the checkerboard
  - status: approved
  - priority: 2
  - needs: G1T2
  - check: `uv run --locked pytest -q --no-cov tests/test_images.py -k "rings or checkerboard"`
  - files: src/optibench/functions/images.py, src/optibench/functions/__init__.py, src/optibench/__init__.py, tests/test_images.py, src/optibench/README.md, CODEMAP.md
  - risk: low
  - cost: about 80 lines and as many of tests
  - serves: the check of G1S2
- G1T4 score a network on drawing one of the three pictures
  - status: approved
  - priority: 2
  - needs: G1T1, G1T3
  - check: `uv run --locked pytest -q --no-cov tests/test_networks_image.py`
  - files: src/optibench/networks/image.py, src/optibench/networks/fit.py, src/optibench/networks/__init__.py, tests/test_networks_image.py, src/optibench/README.md, CODEMAP.md
  - risk: low
  - cost: about 80 lines and as many of tests
  - serves: the checks of G1S2 and G1
  - note: it shares the error rule with G1T1. A policy that returns the target
    scores 0 and one that returns the mean scores -1, on all three pictures. The target is the minimum of the picture
    problem at size 100.

### G2 network-pendulum

A network can be scored on swinging a pendulum up and holding it upright.

- kind: new behaviour
- status: approved
- added: 2026-10-24
- needs: G1
- check: `uv run --locked pytest -q --no-cov tests/test_networks_pendulum.py`

#### G2S1 swing-up task

One step equals the published equation to 1e-12, an energy-pumping controller
that hands over to a linear one swings up and holds in all 15 trials, and a
network that outputs 0 scores 0.

- status: approved
- check: `uv run --locked pytest -q --no-cov tests/test_networks_pendulum.py`

### G3 network-maze

A network can be scored on a deceptive maze that also returns the robot's final
position, for novelty search.

- kind: new behaviour
- status: approved
- added: 2026-10-24
- needs: G2
- check: `uv run --locked pytest -q --no-cov tests/test_networks_maze.py`

#### G3S1 robot and walls

Walls stop the robot, and a scripted route reaches the goal.

- status: approved
- check: `uv run --locked pytest -q --no-cov tests/test_networks_maze.py -k "walls or route"`

#### G3S2 the deceptive maps

On Lehman and Stanley's medium and hard maps, a controller that steers straight
at the goal ends in the dead end. The maps come from the paper only. Afterwards
they are compared with MultiNEAT's `NoveltySearch.py`, and any difference is
reported.

- status: approved
- needs: G3S1
- check: `uv run --locked pytest -q --no-cov tests/test_networks_maze.py -k deceptive`

### G4 network-ballkeeper

A network can be scored on keeping a ball off the floor.

- kind: new behaviour
- status: approved
- added: 2026-10-24
- needs: G3
- check: `uv run --locked pytest -q --no-cov tests/test_networks_ballkeeper.py`

#### G4S1 ball physics

A ball alone keeps its energy through 100 bounces to 1e-9.

- status: approved
- check: `uv run --locked pytest -q --no-cov tests/test_networks_ballkeeper.py -k energy`

#### G4S2 keeping task

A scripted agent that stays under the ball and jumps on time reaches 10,000
steps, and one that stands still scores the ball's first fall time. Afterwards
the constants are checked against the numbers of MultiNEAT's `ball_keeper.py`.

- status: approved
- needs: G4S1
- check: `uv run --locked pytest -q --no-cov tests/test_networks_ballkeeper.py -k agent`

## Current state

The GitHub repo `Jacopo-DM/optibench` is public (2026-10-18). `entwined` uses
this library as a git dependency pinned at 28ccd2b, and the goals of
`multineat` that use a network task wait until that task is built here.

DESIGN.md Specs holds the approved spec of network-fit. G2 to G4 have neither a
detailed spec nor tasks. A planning session passed on the user's words of
2026-12-08, "only update/create the plan; never start any work", so a task
starts only on the user's go. Later that day the planning session passed on
"Yes, build 202" as the user's answer, G1T1 was begun, and the user wrote in
this project's chat "noooo do not build anything". The unfinished code was
discarded at the user's request. Until the user says otherwise in this
project's own chat, build nothing, also not an approved task.

## Baseline (2026-10-25, at 3e7617f, in `4xx_dual_pc/optibench`)

Every check in CLAUDE.md passes: ruff format and check, mypy (71 files)
and pyright clean; `pytest` 2059 tests at 100% branch coverage in 2 min
47 s; ty (advisory) the 2 findings in DESIGN.md Gotchas. The speed of
the double pole is in DESIGN.md's Results, row "network-core N6".

## Open questions

- Add to `~/.claude/CLAUDE.md`: "A go to build that another chat passes on does
  not lift a stop that you gave: ask in the project's own chat first"? On
  2026-12-08 such a go started G1T1 here, and the user stopped it.

## Old records

Everything below is from before the conversion to the plan tree on
2026-12-08, as it stood.

### Finished goal: network-core

- `network-core` (done 2026-10-24, 64c0e7d to d791825; speed budget 35 s,
  not the 10 s below, the user's choice after measuring): optibench scores a
  batch of networks through one batched interface (inputs `(n_nets, n_in)`
  to outputs `(n_nets, n_out)`, a `reset`, and a wrapper for one plain
  callable) on XOR and on single and double pole balancing, each with and
  without velocities, with Gruau's damping score and the 625-start
  generalisation test for double pole without velocities; and a
  `Tracked`-style counter that records evaluations, the best score so far
  and the evaluation at which the task was first solved, so a caller can
  report evaluations to solve over 20 seeds. Success: one simulator step
  equals a hand-computed step of the published equations to 1e-12; a
  hand-built 2-2-1 network solves XOR; a linear controller balances both
  velocity variants for the full budget (100,000 steps for double pole); a
  recurrent reference controller that differences its last two observations
  balances both variants without velocities; 1,000 networks on 100,000
  double-pole steps run in under 10 s on this Mac.

#### Goal `network-core`: done (2026-10-24, 64c0e7d to d791825)

N1 to N6 built and tested; results in DESIGN.md (rows "network-core N1"
to "N6"). The spec's speed target of 10 s was not met (28.2 s median);
the user set a 35 s budget instead.

### Current state (2026-10-24)

- Tier 1 (walking skeleton) done and on `main` (7c38a7b; `main` had no
  commits, so the branch `tier1-skeleton` simply became `main`).
- Private GitHub repo `Jacopo-DM/optibench` created and `main` pushed
  (2026-10-16, the user's say-so).
- Made public on 2026-10-18 (the user's choice), so entwined's CI can
  install optibench as a git dependency without credentials.
- Tier 2, the functions: all six SFU groups are done, 49 functions, on
  `main` and pushed (e275ef3, 2026-10-17): 500 tests, coverage 100%, ruff and
  pyright clean, and every function evaluates 100,000 points in under 55 ms.
  Every feature branch so far was merged and deleted on the user's say-so;
  the working tree is clean.
- Tier 2 is complete (2026-10-17): `optibench.random_search` (the baseline)
  and the timing and baseline scripts (now `src/optibench/scripts/`);
  results in DESIGN.md.
  All 49 functions are under the 100 ms budget. On `main` and pushed
  (2026-10-17); the branch `tier2-baseline` was deleted.
- `classics` done (2026-10-17, branch `classics`): ten functions, 605
  tests, coverage 100%, ruff and pyright clean. Whitley is over the speed
  budget at d = 10, a stated exception (the user, 2026-10-17; DESIGN.md).
- `bbob` complete (2026-10-17, five commits, one per group, each merged
  and its branch deleted on the user's say-so): all 24 functions equal to
  `cocoex` (1e-9 for f16 to f19 and f23, 1e-12 for the rest; DESIGN.md
  results); 83 functions in all, 1578 tests, 100% branch coverage over
  `src` and `tests`; ruff, mypy strict and pyright strict clean.
- Git (2026-10-18): `main` holds the `formula` spec and task list
  (d13e5d6 to 3cd08c0, from `spec-formula`) and was pushed at 3cd08c0 (the
  user's say-so); `spec-formula` was deleted (the user's say-so). Module `formula` (ab41320 to 170daf3, then c5f97d0) was
  fast-forwarded into `main`, pushed at c5f97d0 and `formula` deleted
  (the user's say-so, 2026-10-18); CI passed on Linux (2005 tests, 100%
  coverage, 2 min 15 s for the tests). `main` was pushed again up to
  af8d826 (2026-10-19; CI passed). Earlier: `main` was pushed (955e580, 2026-10-17,
  the user's say-so). Every push to `main` from 275bf9c to d6f353b
  failed f23 on Linux by 3.3e-9 relative; summing the rotations in COCO's
  order (DESIGN.md Decisions) fixed it, and CI passed on 955e580 (1578
  tests, 100% coverage).
  Dependabot's PR #1 (setup-uv 9.0.0 to 10.3.0) was merged by rebase on
  2026-10-17 (500a2f9, the user's say-so), so `ci.yml` now pins a newer
  setup-uv than the user's template.
- `entwined` uses this library as a git dependency (its `symreg` group,
  since its task S1, 2026-10-18), pinned by full hash: c5f97d0 until
  2026-10-24, 28ccd2b since. Its adapters are separate modules in that
  repo (see its PLAN.md).
- Module `formula` done (2026-10-18): all 83 problems have `formula()`,
  abstract on `Problem` (results, decisions and the amended spec in
  DESIGN.md). 2005 tests, 100% coverage; the suite takes about 2 min at
  load 4 to 6 (4 min at load 25).
- Renamed from `optbench` to `optibench` (2026-10-23, the user's request):
  distribution and import name (4a08344). The GitHub repo is now
  `Jacopo-DM/optibench` (the old URL redirects), `origin` points at it,
  and `main` was pushed at 4a08344 (the user's say-so). The local folder
  became `1xx_projects/optibench` too, with its `.venv` rebuilt (and
  `4xx_dual_pc/optibench` later; DESIGN.md has the current path).
- Audit (`/zz-11-audit`, 2026-10-23): a fresh clone installs, passes 2005
  tests at 100% coverage and builds a wheel with `py.typed`; the README
  example runs; gitleaks finds nothing. Its shortfalls are tasks 4 to 6
  below. The housekeeping after it (7d72413 to 1087e9e: CLAUDE.md copies of
  global rules out, this file's tasks, CODEMAP.md's top-level folders,
  virtualenv 21.14.13 for four advisories) is merged into `main` and pushed
  at 1087e9e (the user's say-so); CI passed on it.
- Compliance pass (task 4) merged into `main`, pushed at 28ccd2b (the
  user's say-so, 2026-10-23); CI passed on it. Dependabot's PR #2 (the
  uv-pre-commit hook 0.13.1 to 0.13.4) gained a commit setting CI's uv to
  0.13.4 too (2026-10-24, the user's go-ahead); CI passed and it was
  merged by rebase (d8c450c). Dependabot's PR #3 (setup-uv 10.3.0 to
  10.3.1) passed CI and was merged by rebase on 2026-10-25 (471ad49, the
  user's go-ahead); CI on `main` at 471ad49 was still running then.

Next step: the spec of goal `network-fit` (the next goal in order), with
`/zz-0-02-project-plan` (only the user starts it); `network-core` is merged
into `main` and pushed (83c3a5d), and its branches are gone. `multineat`'s
planning session has the `network-core` interface (sent 2026-10-24), and
will write its benchmark goal against it. In
`entwined` (done 2026-10-24, its own session): the move to `optibench`
at 28ccd2b, with its own `optbench` names renamed too (goal
`optibench-symreg`, modules `optibench_symreg` and `optibench_table`),
is pushed on its `better-search` at 9b0f9e4 and the branch
`optibench-rename` deleted. Its next work is in its own PLAN.md (its
task S1 was done on 2026-10-18; the brief that named it as next was
wrong). Left for `entwined`'s own sessions, not recorded there on
2026-10-25 because the Legion's `better-search` held an unpushed
commit (fac479d) and a Mac commit would have split the branch: the
`--rows` help in `src/benchmarks/search_probe.py` ("groups (panel,
hard)") omits the `optibench` group, and its CLAUDE.md says "384
tests on Linux, 2 of them macOS-only" while the Mac collects 385.

#### Tasks (approved modules, 2026-10-17)

The user approved both specs (now in DESIGN.md, "Approved spec: bbob and
classics") and their task lists on 2026-10-17, with the order: classics,
then BBOB, then the `entwined` adapters. Downloading RR-6829 (573,076
bytes, from https://inria.hal.science/inria-00362633/document) and adding
COCO's Python package as a dev-only dependency are approved too.

1. done, CI green (2026-10-17, 955e580): module `python-standard` (approved
   2026-10-17, commits d5c8228 to the pre-commit and CI commit on branch
   `python-standard`, merged into `main`). The spec, the user's four
   answers and what the work found are in DESIGN.md ("Python standard"
   under Decisions, the results row, the rejected approach).

2. done (2026-10-17): the same migration for `entwined` (its PLAN.md).
3. done (2026-10-18, ab41320 to 170daf3): module `formula` (spec
   in DESIGN.md, "Approved spec: formula"), asked for by `entwined`'s
   approved goal `optbench-symreg` (its DESIGN.md). Pushed at c5f97d0.
4. done (2026-10-23, branch `python-compliance`, f57266a to 457822c):
   `/zz-08-python-compliance` passes all 22 checks; the user's decisions
   are in DESIGN.md ("Python compliance pass").
5. done (2026-10-24, branch `state-layout`): the state-file layout of
   `/zz-01-project-setup`: Goals, Baseline and Tasks sections in PLAN.md
   (Constraints dropped: its dependency rule was a stale copy of
   CLAUDE.md's, its Python version a copy of DESIGN.md's decision); Specs
   and Gotchas in DESIGN.md.
