# TODO — Open Issues in MCell (collected 2026-11-24)

> **Status: open.** The user ended the vertex-index project (doc 08) on 2026-11-24, after step 12b,
> and asked for every issue that is not part of the VTK removal (doc 07) or of the vertex-index work
> itself to be collected here, so that later projects can pick them up. The project's planned steps
> 13-17 moved here with them (§1, §2, §3, §4.1). Each item says whether it was **planned** (agreed with
> the user as later work), **proposed** (asked, never decided) or only **found**.
>
> - **Code:** `mcell` `1bb0f809` (branch `mcell4_nanobind_vertexidx`, merged into `mcell4_nanobind` on
>   2026-11-24), `libbng` `b340b8a1`. Citations are into that code and into MCell3's code, which neither
>   project changed. "Since before the project"
>   means that the build of `0652d19b`, where the vertex-index project started, behaves the same.
> - **Who sees it:** each item names the molecules (volume, surface, or both) and the front end:
>   - Python API models (`MCell4Converter`);
>   - MDL files on MCell3's engine (`mcell file.mdl`), or on MCell4's MDL path (`mcell -mcell4`, also
>     `-mdl2datamodel4`, through `MCell3WorldConverter`). Both paths run MCell3's parser and
>     initialization first;
>   - data models (`data_model_to_pymcell`).
> - **Evidence:** doc 04 §3.7 and §6.12 (known issues, with citations), and the working records in the
>   `mcell4_nanobind_vertexidx` build root, outside any repository: `PLAN_vertex_index.md` (the
>   decisions in the user's words) and `vertex_index_spike/experiments/<folder>/` (models, runs, a
>   README each). The VTK removal's records are in the `mcell4_nanobind_novtk` root.
> - **Not here:** the coupled checkpoint/resume work, resumed on 2026-11-24, keeps its own list of
>   known code issues in the `mcell4_nanobind` root: the handover (`NEXT_SESSION_PROMPT.md` §8) and,
>   for the Python API's checkpoint problems, `PLAN_coupled_checkpoint.md`. The checkpoint problems
>   of MDL files are here, in §12, and that work's side findings, which weren't investigated, in §13.
>   The changes a resume doesn't support yet are in §14.

**At a glance:**
- **Wrong results without any message:** §1.2 (Python API only), §1.3, §1.4, §1.5, §1.6, §1.7,
  §3 (shuffle bias), §5.3, §13.5 (a cancelled reaction), §13.7 (CellBlender visualization files),
  §13.14 (diffusion values of a `Species` set after its constructor), §13.20 (values set on the
  molecule types of rules, releases, counts and surface classes), §13.23 (a custom space step next
  to a custom time step).
- **Crashes and aborts:** §1.2 and §1.4 (an abort in libbng), §1.7 (an abort in the converter),
  §6.1 (MCell3's engine), §7.2 (a parity redo).
- **Documented only, no fix planned:** §12 (checkpoints of MDL files; the user's decision of
  2026-11-25).
- **Documented, not investigated:** §13 (side findings of the checkpoint work; the user's decision of
  2026-12-01). §13.3 and §13.4 are fixed (steps 0b and 1 of the checkpoint work's stage 1,
  2026-12-03). §13.6–§13.10 were found in step 1. §13.14 and §13.15, found before step 5, are to be
  fixed later (the user's decision 16A of 2026-12-08), and so are §13.16 and §13.17, found in step 5
  (the user's decision 7A of that day's third round). §13.15, §13.17, §13.18 and §13.19 are fixed
  (the end of stage 1, 2026-12-14); §13.19–§13.22 were found that day, and §13.23 and §13.24 the
  same day, in the check of the tests. §13.25 was found on 2026-12-16, while the checkpoint page was
  planned, and §13.26–§13.28 on 2026-12-18, in stage 2 of the checkpoint work.
- **Deferred, may be supported later:** §14 (resuming a checkpoint with a different time step or
  changed geometry, the user's decision of 2026-12-01; with changed surface classes, the user's
  decision 5A of 2026-12-08).

---

## 1. Surface classes (found 2026-11-23; planned step 13)

**How it was found:**
- **The models:** 48 small models (`vertex_index_spike/experiments/step13_questions/`, README and
  `results.md` there). Each is an MDL file and the same Python API model, run through MCell3's engine,
  MCell4's MDL path and the Python API.
  - Geometry: one 0.2 um cube (vertices at ±0.1 um), with surface classes on `ALL` and on regions.
  - Molecules: either 1000 volume molecules V released at the center, or 200 surface molecules S'
    on the bottom face.
  - Counts at iterations 10/30/100 of 1 us, seed 1.
- **The baseline:** both MCell4 paths were also run with the build of `0652d19b`. 95 of the 96
  results are identical; the other one is step 6a's fix. So everything in this section predates the
  project.

### 1.1 How it works today (read in the code)

- **MCell3's initialization** checks surface classes for MDL files, on both paths:
  - **Within one class** (`check_for_conflicts_in_surface_class`, `src/init.c:4329`, called at `:568`):
    - two different properties (TRANSPARENT, REFLECTIVE, ABSORPTIVE, CLAMP) for one molecule on
      overlapping sides, that is equal marks or either mark `;`. This covers named molecules and
      `ALL_MOLECULES`, `ALL_VOLUME_MOLECULES` and `ALL_SURFACE_MOLECULES`;
    - one property given through `ALL_MOLECULES` and also through `ALL_VOLUME_MOLECULES` or
      `ALL_SURFACE_MOLECULES` (`:4371-4444`);
    - for volume molecules only, TRANSPARENT, ABSORPTIVE or CLAMP together with a reaction of the
      class (`:4931-5197`).

    Surface molecules are left out of the last check on purpose (the comment at `:4983`). REFLECTIVE
    with a reaction isn't checked at all.
  - **Between the classes of one wall** (`check_for_conflicting_surface_classes`, `src/init.c:5209-6623`):
    two different properties for one molecule on overlapping sides.
    - It is called at `:2420` for each wall with more than one class; a wall lists each class once
      (`:2316-2341`).
    - A property of one class beside a reaction of another class is never checked.
  - MCell3 gives each property a reaction of its own (`split_reaction`, `src/mcell_reactions.c:3255-3300`).
  - **A check before MCell3's initialization could see everything it needs:** MCell3's parser already
    stores each region's walls (`mdl_normalize_elements`, `src/mdlparse_util.c:3925`) and its class
    (`:6202`).
- **MCell4,** for both converters:
  - **Rules:** each property becomes a rule between the molecule and the class, at rate `DBL_GIGANTIC`
    (`libmcell/api/mcell4_converter.cpp:547-607`; on MCell4's MDL path
    `src4/mcell3_world_converter.cpp:1296-1347`).
  - **Reaction classes:** all rules of one molecule with one class go into one reaction class, which
    takes the type of the first rule added. The other rules' types are checked only by an `assert`,
    which Release builds compile out (`libbng/bng/rxn_class.cpp:404-408`).
  - **A wall's classes** are those of its regions, met once per region (`src4/rxn_utils.inl:196-258`). So a
    class that two regions bring to a wall counts twice.
  - **A volume molecule hitting a wall** (`src4/diffuse_react_event.cpp:1025-1085`):
    - any TRANSPARENT class lets it pass. The `assert` that it is the only class (`:1041`) is compiled
      out;
    - otherwise the probabilities of all matching classes are summed (`test_many_intersect`,
      `src4/rxn_utils.inl:655`). A REFLECTIVE or ABSORPTIVE rule at `DBL_GIGANTIC` swamps any reaction.
  - **A surface molecule at a region border:** the first matching class that reflects or absorbs
    decides (`src4/diffusion_utils.inl:597-627`).
  - **A surface molecule's reaction with its wall's class:** one matching class is picked, and the
    reaction time is drawn from that class's rate alone (`src4/diffuse_react_event.cpp:1749-1776`). MCell3's
    engine does the same (`test_many_unimol`, `src/react_trig.c:1148`, `src/react_cond.c:384`;
    `timeof_unimolecular`, `src/react_cond.c:33`).
  - **The Python API** checks each surface property on its own (`libmcell/api/surface_property.h:37-62`),
    never a class or a wall.

### 1.2 What MCell3 refuses runs through the Python API, and the listing order decides

**Who:** Python API models. MDL files with these conflicts stop on both paths with MCell3's error,
exit 1.

- **Volume molecules, two classes on every wall:**
  - with TRANSPARENT in either class, the molecules pass, as with TRANSPARENT alone (`x1`, `x3`, `x5`,
    `x6a`, `x6b`);
  - REFLECTIVE with ABSORPTIVE gives a mix (`x2`: 945/455/17 V left; `x2r` 946/437/7). Pure
    absorption leaves 907/301/1, pure reflection 1000.
  - a CLAMP with REFLECTIVE gives the same mix (`x4`), with no clamp emission (§1.7).
- **Volume molecules, one class:**
  - two properties: the one listed first wins (`w1` reflects, `w1r` absorbs);
  - a property with a reaction: the reaction never happens (`w3`, `w4`);
  - ABSORPTIVE through `ALL_MOLECULES` and `ALL_VOLUME_MOLECULES`: absorbs (`w2`).
- **Surface molecules:**
  - REFLECTIVE and ABSORPTIVE through two regions on the same walls: the region listed last decides
    (`s1a` absorbs, `s1b` reflects);
  - REFLECTIVE and ABSORPTIVE in one class: REFLECTIVE first reflects (`s2a`). ABSORPTIVE first
    aborts Python (`s2b`: exit 134, the `release_assert` at `libbng/bng/rxn_class.cpp:69`).
- **Planned** (4A of 2026-11-17, round 5): MCell4's own checks, for both converters. MCell4's only
  check of this kind is `CLAMP_ON_WALL_TWICE` (step 6b), which stays an error (1A of 2026-11-17,
  round 5).

### 1.3 REFLECTIVE with a reaction of a volume molecule: MCell4 loses the reaction

**Who:** volume molecules, on both MCell4 front ends. MCell3's engine runs these correctly: 358 W at
iteration 100, as without REFLECTIVE (`x9a`).

- **One class** (`x12a`), with no message on either MCell4 path:
  - MCell4's MDL path absorbs every V (907/301/1, 0 W);
  - the Python API reflects every V (0 W).

  The two rules share one reaction class, typed by whichever rule comes first (§1.1).
- **Two classes on the same walls** (`x12b`), and CellBlender's class `reflect`
  (`REFLECTIVE = ALL_MOLECULES;`) beside a reaction class (`x12c`): 0 W on both MCell4 front ends.
  The REFLECTIVE rule at `DBL_GIGANTIC` swamps the reaction in the summed probabilities.
- **Why it matters:** CellBlender puts `reflect` on compartments. A model with `reflect` and a
  reaction class on the same walls loses the reaction on MCell4, with no message. No suite model
  has this (§1.10).
- **Proposed** (2026-11-23, not decided): REFLECTIVE rules take no part in a volume molecule's
  wall-hit draw, since walls reflect anyway; the one-class form is refused.

### 1.4 A border property with a reaction of a surface molecule, in one class: wrong on MCell4

**Who:** surface molecules. MCell3's engine allows this on purpose (`src/init.c:4983`) and runs it:
27 T at iteration 100 with ABSORPTIVE (`s3a`), 119 with REFLECTIVE (`s3b`), 64 with TRANSPARENT
(`s3c`).

- **MCell4's MDL path:** all 200 S are gone by iteration 10, with 0 T.
- **The Python API:** aborts with ABSORPTIVE (exit 134 at `libbng/bng/rxn_class.cpp:69`), and never reacts
  with REFLECTIVE or TRANSPARENT.
- **What works on every path:** the reaction in a second class on the same walls (`s4a`: 25 T
  against 27 on MCell3's engine; `s4b`: 128 against 119; within noise).

### 1.5 A class that reaches a wall through two regions acts twice on MCell4

**Who:** both MCell4 front ends. MCell3's engine lists a class once per wall.

- **Volume molecules:** a reaction class on `ALL` and on a region of every wall reacts at twice the
  rate: 528 W against 358 (`x9b`). Two different reaction classes give 528 on every path (`x11`).
- **Any class:** each hit of a volume molecule draws one more random number per extra region, so
  trajectories change. With CellBlender's `reflect` on `ALL` and also on a region of every wall
  (`x13b`), MCell4 still has the 1000 V of `x13a` but at other positions; MCell3's engine gives
  identical positions.
- **Surface molecules:** no doubling, since one class is picked, but other random draws (`x9s_d`:
  127 T against 135 in `x9s_c`).
- **Clamps:** a clamp class through two regions already stops the run (`CLAMP_ON_WALL_TWICE`).
- **In the suite, 8 models** (§1.10):
  - `nutmeg4_pymcell4/0720`, the `CLAMP_ON_WALL_TWICE` error test;
  - 7 CellBlender data models whose `reflect` is on a compartment's `ALL` and on its membrane
    region:
    - `data_model_bngl/0000`-`0003`, which MCell4's sets skip;
    - `data_model_bngl/0200` and `data_model_pymcell4/1600`, which fail on MCell4 since before the
      project (§8.1);
    - `data_model_pymcell4/1500_fceri_it_100`, which passes. With `reflect` once per wall, its
      frames 1 and 100 change, but only through the random stream (`step13_questions/dm1500/`).

### 1.6 A property of one class with a reaction of another class on the same wall

**Who:** volume molecules. All three paths agree, and MCell3 doesn't check this.

- **ABSORPTIVE in one class, a reaction in another** (`x10`): absorbed, 0 W.
- **TRANSPARENT in one class, a reaction in another** (`x14`): the molecules pass, 0 W.
- **Effect:** the reaction can never happen, and the user gets no message.
- **Proposed** (2026-11-23): an error, for both converters.

### 1.7 Clamps in a Python API class's `properties` list emit nothing

**Who:** volume molecules, Python API models. Data models reach this too: `data_model_to_pymcell`
writes a class with several properties as such a list
(`utils/data_model_to_pymcell/python_generator.cpp:560-581`).

- **Why:** `convert_clamps` reads only the class's own `type` (`libmcell/api/mcell4_converter.cpp:857-886`).
- **A clamp given in `properties`** gets no clamp event, and the wall only absorbs: 907/301/1 V,
  against about 48,000 on both MDL paths (`c0_clamp_only`, `c1_clamp_and_refl_W_props`).
- **A class with a clamp type and a `properties` list** aborts: exit 134 at
  `release_assert(sc->properties.empty() && "TODO")` (`:863`; `c1_clamp_type_and_props`).
- **What works:** the clamp as the class's own type. It gives what MCell4's MDL path gives
  (`c1_clamp_py_type`).

### 1.8 Two reaction classes of one surface molecule on one wall act as one (both engines)

**Who:** surface molecules, on all three paths.

- **The run** (`x11s`): surface molecules that don't diffuse, and two reaction classes on the same walls,
  each with `S' @ sc' -> T'` at 1e4 s^-1. The result is 20/53/127 T on every path. One reaction predicts
  19/52/126; two predict 36/90/173.
- **Why:** both engines pick one class and draw the reaction time from its rate alone (§1.1).
- Volume molecules aren't affected: two reaction classes add up on every path (`x11`).

### 1.9 The marks `S'` and `S,` for surface molecules

- **Today:** for a surface molecule, a rule's mark selects the molecule's own orientation, not the
  side it comes from, on both engines (doc 04 §6.12).
- **Planned:** the user will redesign surface classes on surface molecules (2026-11-17). Until then
  this stays.

### 1.10 The scan of the suite, and the questions left open

- **The scan** (`step13_questions/`, its `tools/`): 666 tests of the sets MCell4 runs, 610 models read.
  - No model has conflicting classes on a wall or in a class, a property with a reaction on one
    wall, or a clamp in a `properties` list.
  - 8 models have a class that reaches a wall through two regions (§1.5).
  - So these remedies would change no suite outcome. The exception is `1500`'s frames in its two
    MCell4 sets.
- **Questions asked on 2026-11-23,** left open when the project ended (each with the recommendation
  made then):
  1. **What MCell4 refuses,** for both converters:
     - MCell3's rules;
     - for volume molecules, a TRANSPARENT, ABSORPTIVE or CLAMP of one class beside a reaction of
       another (§1.6);
     - for surface molecules, a border property and a reaction in one class (§1.4), with advice to
       give the reaction a class of its own.
  2. **REFLECTIVE with a reaction** of a volume molecule (§1.3): fix it, and refuse the one-class form.
  3. **Where MCell4's MDL path checks:** before MCell3's initialization, from the parsed data, through
     the call that step 12b added in `src/mcell.c`. One MCell4 function would serve both converters,
     as `create_clamp_release_events` does; Python API models would be checked at `initialize()`.
  4. **A class through two regions** (§1.5): each class acts once per wall, as on MCell3's engine.
     `1500` gets new frames in its two MCell4 sets.
  5. **Clamps in `properties`** (§1.7): support them, one `ClampSpec` per clamp property.
  6. **Two reaction classes of a surface molecule** (§1.8): a known issue of both engines, for later.
  7. **The lines:** the code `SURFACE_CLASS_CONFLICT`, one line per conflict, then one stop (a
     `ValueError` in Python, exit 1 on MCell4's MDL path). For example:
     - `Error: [SURFACE_CLASS_CONFLICT] Scene.box: 12 walls give the volume molecule V both TRANSPARENT (surface class sc1 through the region ALL) and ABSORPTIVE (surface class sc2 through the region whole)`;
     - the stop: `Error: 2 surface-class conflicts: Scene.box, surface class sc`.
  8. **Tests:** `nutmeg4_pymcell4` and `nutmeg4_mdl` models with one conflict each; `mdl` tests with
     references for both engines for 2 and 4; a `pymcell4_positive` test for 5. Three sub-steps, each
     with a full-suite gate.

---

## 2. Clamps (volume molecules)

### 2.1 An exported data model lists a clamp class once per clamp event (planned step 14)

- **Details:** doc 04 §6.12.
- **Planned** (1A of 2026-11-17, round 6): export the clamps from the model's clamp definitions (the
  `ClampSpec` list), one entry per surface class with all its properties.
- Then no clamp event is needed for a class on no wall. Today such an event exists only so that the
  export keeps the class.

### 2.2 A clamp's volume molecule can leave a watertight box (planned step 16)

- **Details:** doc 04 §3.7. Since before the project.
- **Reproducer:** test `pymcell4_positive/1700` with `cclamp_left` at 1e-4 M, visualization every 1,000
  iterations, and `cclamp_right` renamed `aclamp_right` so that it sorts first. At seed 32, molecule
  527344 reaches (−1.003533, −0.363464, −0.548987); seeds 71 and 104 do the same with the classes as
  named.
- **Planned** (2A of 2026-11-18, round 2): in a scratch build, stop when a molecule is first outside
  the box, and record its start, its first jump and the walls on its path; then fix it.

### 2.3 Barriers lower a clamp's concentration (planned, part of step 15)

- **Details:** doc 04 §3.7, "Barriers change trajectories".
- **The effect:** with a barrier of any kind every iteration, a clamp molecule's first jump is cut
  to half a step. Test 1700's bins then come out 2.5-5% below the clamps' target; with barriers every
  1,000 iterations they are within 2%.
- **Planned** (3A of 2026-11-18, round 2): find which timing the clamp's emission rate assumes, and
  compare with MCell3's engine, before changing anything.

---

## 3. The order within an iteration, and the shuffles (planned step 15)

**Details:** doc 04 §3.7, "The order within an iteration". These concern volume and surface molecules
on MCell4. The decisions are 1A and 2A of 2026-11-18, round 1.

- **New volume molecules** (from clamps, releases and reaction products) diffuse after the existing
  ones, in the order they were made. So the clamp that runs first gets the first chance at shared
  partners in every time step. **Planned:** look at it as a whole before choosing a remedy.
- **Clamps run in a fixed order:** by surface class name, then molecule, then side.
  - **Planned:** a seeded shuffle at each iteration, under five conditions that keep it
    deterministic (the plan, step 15):
    1. draw from `world->rng`, which checkpoints save;
    2. MCell's own loop, not `std::shuffle`;
    3. each swap partner drawn from 0..i;
    4. the sorted order as the start;
    5. no draw with fewer than two clamps.
  - **Form:** one event that holds every clamp, shuffles them and runs them.
- **The molecule-order shuffle is biased:** it picks each swap partner from 0..n−2 instead of 0..i. So
  two molecules are always swapped, and the last molecule never stays last.
- **`randomize_vector` has the same loop.**
  - **Fixed 2026-12-03:** it returns on fewer than two items. Before, it read far out of bounds for
    an empty list, so `Model.apply_vertex_moves()` with no moves added, and the default
    `randomize_order=True`, ended Python with a segmentation fault. Test
    `pymcell4_positive/1535_apply_vertex_moves_none_queued`.
  - **Planned:** both loops pick from 0..i, with a Python API test.
- **Effect of the plan:** every MCell4 model with two or more acting clamps, 10,000 or more
  iterations, or randomized vertex moves gets new results. Report them before replacing reference
  data.

---

## 4. Vertex moves (Python API models)

### 4.1 The wall–wall hit reported for a vertex move depends on the vertex numbering (planned step 17)

**Details:** doc 04 §6.12; the Decisions of 2026-11-18 on step 7, with the pyramid runs in
`vertex_index_spike/experiments/step7_questions/`.

- **The check** visits a moved vertex's 1-ring in ascending index order and stops at the first edge
  that crosses another object's wall or needs a redo (`src4/partition.cpp:649`).
  - The order decides which hit is reported, whether a redo cancels the move without one, and the
    draws from `aux_rng`.
  - Whether the move is cancelled doesn't depend on the order.
- **The ascending order comes from a sort** (`src4/partition.cpp:597`). It was kept in step 7 only to
  preserve the order of the code before the MeshTable. The user, 2026-11-18: "later we do not want
  to sort anything and test will eventually be changed to be insensitive to the ordering."
- **A cancelled move:** the vertices checked after it see the vertex at its old position
  (`partition.cpp:580-582`, `:626`).
- **Planned** (6A of 2026-11-18, on step 7):
  - every edge is tested, and every crossing is reported;
  - nothing is sorted;
  - two things are settled: which of the edge's two walls is reported, and how a cancelled move is
    seen by the vertices checked after it.

  The expected hits change once: ask before replacing reference data.

### 4.2 Found, to check whether intended

- **A moving face pushes every volume molecule in its way** to its new position, whatever the surface
  class, TRANSPARENT included (`collect_volume_molecules_moved_due_to_moving_wall`,
  `src4/dyn_vertex_utils.inl:191`).
  - Found on 2026-11-20 while writing `pymcell4_positive/1580`: 197 molecules ended up at the new face,
    and none were left in the added part.
- **A release at time k·dt runs in iteration k+1,** after a vertex move applied after iteration k
  (`vertex_index_spike/experiments/step11_questions/`, `release_timing/`).

---

## 5. MDL files on MCell4's MDL path (`MCell3WorldConverter`)

### 5.1 MCell4's MDL path without MCell3's initialization (planned work)

- **Details:** doc 04 §6.12, "Planned work".
- **The idea:** for `-mcell4`, the parsed structures would become an `API::Model`, initialized as a
  Python API model is. That would retire `mcell3_world_converter.cpp`.
- **The cost:** everything MCell3's initialization works out would have to come from parse-time
  data.
- **Memory** (the user, 2026-11-20, 1A: decide later): MCell4's MDL path keeps MCell3's model for the
  whole run.
  - That is about 4.4 GB of the full neuropil's 10.4 GB peak.
  - MCell4's `Wall` is 520 bytes; MCell3's `struct wall` is 248.
  - The options asked then: free MCell3's model after the conversion (in `src/mcell.c`), or measure
    the neuropil through a data model and the Python API.

### 5.2 Some values still come from MCell3's initialization

- **What:** the partition's placement and the random-number state (doc 04 §6.12).
- These go with §5.1.

### 5.3 A region other than `ALL` in a release of volume molecules becomes the whole object (7C of 2026-11-19)

- **Details:** doc 04 §6.12, with the run `two_shells_*` (`step8_questions/`).
- **The effect:** a release into one watertight shell of a two-shell object places volume molecules
  in both shells.
- **Counts:** a count of volume molecules inside such a region stops with a developer message.
- **The Python API** refuses both.
- **Possible remedies:** a clear error in the converter, or support for regions made of whole
  watertight shells on both MCell4 front ends.

### 5.4 A spherical release by a negative concentration (volume molecules)

- **Details:** doc 04 §6.12; the user, 2026-11-19: "we may change today's behavior".
- **Today:** MCell3's engine releases nothing. MCell4's MDL path stops with the misleading "tries to
  release more than INT_MAX" message. The Python API refuses such a site when it is made.
- **Possible remedies:** the Python API's clear error on MCell4's MDL path too, or removal inside the
  sphere on every path.

### 5.5 Dynamic geometry from MDL files and data models

- **Since step 8 it is refused** (volume and surface molecules):
  - an MDL file with `DYNAMIC_GEOMETRY` stops on MCell4's MDL path, with a message that points to
    MCell3's engine and to `Model.add_vertex_move`;
  - `data_model_to_pymcell` stops on an object with `"dynamic": true`.

  Before step 8, both ran with fixed geometry, with no message.
- **Possible later work:** support both through MCell4's vertex moves.

### 5.6 Visualization output: one block with a constant period from iteration 0

- **MCell4's MDL path** accepts one `VIZ_OUTPUT` block whose iterations start at 0 with a constant
  period (`src4/mcell3_world_converter.cpp:1702-1726`).
  - A list such as `[0, 1, 100]` stops with a developer message (`Conversion error: Expected ... is
    false.`).
  - MCell3's engine accepts any list.
- **The Python API** has only `every_n_timesteps` (`libmcell/api/mcell4_converter.cpp:1844`).

---

## 6. MCell3's engine (`mcell file.mdl`)

MCell3's code stays unchanged by rule, so each item here needs that rule lifted first.

### 6.1 A vertex index equal to the vertex count, or negative, crashes MCell3's engine

- **Details:** doc 04 §6.12; `vertex_index_spike/experiments/index_range/` and `step11_questions/idx/`.
- **Why:** the range test compares with `>` instead of `>=` and doesn't reject a negative index
  (`src/init.c:2092-2095`).
- **MCell4's MDL path** has stopped such a file since step 12b, before MCell3's initialization
  (`MESH_INVALID_INDICES`).

### 6.2 MCell3's engine links walls by coordinates

- **How:** `surface_net` keys each edge by its end points' coordinates (`src/wall_util.c:287-293`).
  `edge_hash` hashes the raw bytes of the coordinates (`src/edge_util.c:69-73`), but `edge_equals`
  compares them within `EPS_C` (`src/edge_util.c:34-51`).
- **So the hash and the equality disagree:**
  - copies closer than the tolerance are compared only when they land in the same bucket;
  - a cube whose walls share no vertex index links, but with vertex copies 1e-16 apart it fails
    with "BARE EDGE".
- **Pairs:** walls on one edge are linked in pairs (`src/wall_util.c:302-346`), so an even number of
  consistently oriented walls on an edge passes `is_manifold`.
- **Source:** the VTK removal's plan (`mcell4_nanobind_novtk`, "Open items",
  `vtk_removal_spike/experiments/mcell3_edges/`).
- MCell4 no longer uses any of this (doc 08).

### 6.3 MCell3's transparency setup assumes that `ALL` is an object's first region

- **The assumption:** `src/dyngeom.c:1598-1620` and `:1729-1758`; the comment at `:1751-1752` says
  "Could be unsafe".
- **It doesn't always hold:** every instantiation copies an object's regions in reverse
  (`mdl_copy_object_regions`, `src/mdlparse_util.c:3133-3150`). So `ALL` comes first only after an
  odd number of copies (`vertex_index_spike/experiments/region_order/`).
- **The effect:** MCell3 then uses the first region's volume to decide which way a transparent class
  lets volume molecules through (`insert_volume_molecule_encl_mesh`, `src/dyngeom.c:565-620`). That is
  wrong for such objects, but it matters only in MCell3's dynamic geometry.
- MCell4 finds `ALL` by name and doesn't depend on the order of regions.

---

## 7. Geometry, apart from connectivity

- **7.1 Walls that cross at an angle aren't detected** (13A of 2026-11-11). `check_for_overlapped_walls`
  finds only overlaps in one plane (doc 04 §6.12). **Planned:** a check for walls that cross.
- **7.2 A parity redo aborts the run:** if the parity ray grazes an edge closely enough to need a redo,
  a `release_assert` ends the run (doc 04 §6.12).
- **7.3 A very short shared edge** in a wall with nonzero area stops the run with "Detected malformed
  geometry object" (doc 04 §6.12).
- **7.4 Containment cycles are possible in principle:** with objects of several components, the
  "any component inside" rule could make A contain B, B contain C and C contain A, and the parent
  search would recurse without end. Not tried (doc 07 §9).
- **7.5 The order of a compartment's children** in its release region follows heap addresses, so
  data-model outputs can differ between runs (doc 04 §6.12; seen in `pymcell4/4200`, `4220` and
  `pymcell4_positive/4210`).
- **7.6 Parallel mesh checks,** if ever needed (planned work, doc 04 §6.12): split by object, and keep
  sums in a fixed order.

---

## 8. Tests, test models and tools

### 8.1 376 test runs fail since before both projects

- **What:** 87 test sources, in 18 MCell4 sets (Appendix A). All of them are `FAILED_DIFF`: the run
  ends, and an output differs from its reference.
- **Since when:** the same 376 failed at `0652d19b`; the `mcell4_nanobind` root's baseline of
  2026-10-21 had 379.
- **Not investigated.** Both projects therefore compared output files as well as statuses at every
  gate.

### 8.2 `bngl_export.toml` has never been run in these projects

- **What:** its 10 public tests run BioNetGen on the exported BNGL and compare the results exactly.
- **Why not run:** the build roots have no BioNetGen binaries.
- **Risk:** the VTK removal changed exported volumes in their 7th to 16th digit, so the references
  may need updating (doc 07 §9).

### 8.3 Test models

- **`mdl/2810_wall_overlap_2boxes_inside_one`** (todo): its note blames MCell3's initialization, but its
  object `Outer` has walls 10-18 reversed (doc 04 §6.12).
- **The full neuropil** (private `mdl/3650`, skip; benchmark B4110; `models/salk/neuropil_recon`):
  - two objects stop it on MCell4's MDL path: `d010p_sps373` (`MESH_NOT_MANIFOLD`, vertex 123) and
    `d022` (`MESH_ORPHANED_VERTICES`, vertex 17566);
  - `d000_er` has 12 shells that face inward (doc 04 §6.12);
  - a copy repaired in both places gives the outputs of `0652d19b` byte for byte
    (`vertex_index_spike/experiments/step11_neuropil/`).

### 8.4 The test runner and the suite

- **Two tests pass without any comparison:** `pymcell4/2150_default_viz_and_count_outputs_seed_2` and
  private `pymcell4/1600_presyn_molecule_escape`.
  - They keep their references under `seed_00002` and `seed_00624`.
  - The tester looks in the folder of the seed it ran (`mcell_tests/scripts/tester_base.py:227`), and
    requires no reference.
- **Known run-to-run differences:**
  - `0000_seeds_w_fail` (`log.tmp`);
  - `nutmeg_negative/0074` (`XXX`);
  - `nutmeg4_pymcell4/2760`-`2785` (checkpoint timing);
  - the child order of §7.5.
- **Time:**
  - one MCell3 run, `mdl/4202_lotka_voltera_reaction_limited_it_400_long` (315 s), sets the suite's wall
    time;
  - test 2500 writes 50,000 visualization files, which timed out on NFS;
  - 32 test sources (59 runs, 0.78 GB) write visualization output that no reference compares, 8 of
    them todo tests (`vertex_index_runs/viz_survey/`).
- **The wiki's `wiki_check.py`** indexes the whole build root and, on NFS with full-suite work folders
  in it, doesn't finish in minutes. Its audit reports 4 missing files that predate both projects:
  doc 06's pybind11 paths, and the design note's script.

### 8.5 Reference comparisons that the tester skips or loosens

- **Who:** every test whose outputs the tester compares with stored references, in `mcell_tests` and
  `mcell_tests_private`. No result of MCell is affected, only what the suite checks.
- **Decided:** recorded here (the user's decision 1A of 2026-12-14, in the second round of the check
  of the tests at the end of the checkpoint work's stage 1; `PLAN_coupled_checkpoint.md` in the
  `mcell4_nanobind` root).
- **From the code** (the `mcell_tests` repository's `scripts/`):
  - **A missing reference folder passes.** `check_reference` returns `PASSED` when the reference
    folder of the seed that ran doesn't exist and isn't required (`tester_base.py:268-273`). No
    tester requires the count references (`:300-301`), and the Python API and data-model testers
    don't require the visualization references either (`tester_pymcell4.py:114`,
    `tester_data_model.py:174`, `tester_data_model_pymcell4.py:121`). A misnamed folder, or
    references under another seed (§8.4), therefore mean no comparison and a pass.
  - **The first difference ends the comparison, and the visualization data come first.**
    `check_reference_data` returns as soon as the visualization data differ (`tester_base.py:295-297`),
    so the count data are compared only when those pass (`:299-302`). The `.gdat` references of
    `bngl/0014` (6 runs) and of `pymcell4/2410`, `2420` and `4220` are therefore never compared:
    these runs are among the 376 of §8.1 and fail with "Viz data diff failed." (gate
    `end1_tests_2026-12-14`). Step 0b updated these references
    (§13.3).
  - **The visualization data are compared as 32-bit floats.** fdiff reads each value with `stof`
    into a `float` (`fdiff/fdiff.cpp:32`, `:89`) and fails on a difference above its tolerance,
    1e-10 unless the test's `args.toml` sets another (`:34`, `:147`, `:171`; 24 `args.toml` files
    set 1e-8 to 1e-5). MCell4 writes ASCII visualization files with 9 significant digits
    (`mcell/src4/viz_output_event.cpp:206`), so the last two aren't compared. Count data and `.json`
    files are compared exactly, by `diff -b` (`data_output_diff.py:88-89`).
- **Seen (2026-12-14):** one-line edits of the references of `pymcell4_positive/2710`, `2711`,
  `2712` and `pymcell4/2400` (a count +1, a coordinate +1e-6 µm, a `.gdat` value) each made that
  test fail on that line. The three weaknesses were read in the code. In gate `end1_tests_2026-12-14`,
  `pymcell4/4220`'s `out.gdat` differs from its reference from line 535 on, and no tester message
  says so, because the test fails on its visualization data first.
- **A fix:** require the reference folders, except in tests that say they have none; compare every
  output and report every difference; read the values as `double`.

---

## 9. Platforms (from the VTK removal's macOS and Windows checks, doc 07 §6)

Every difference listed here predates the VTK removal.

- **macOS:** one CellBlender example's converter script computes a vertex with Python's `math.sin`,
  which differs in the last digit.
- **Windows:**
  - OBJ files are written with CRLF line endings, against LF references;
  - one data-model path is longer than Windows' 260 characters;
  - MCell3's log buffering splices merged stdout and stderr;
  - some tests need `bash`.

---

## 10. Differences kept on purpose

These were decided; they aren't to be "fixed" without a new decision.

- **Region borders differ between the engines** (step 6). MCell4 gives `ALL`, and a region of every
  wall, the boundary edges of a non-watertight mesh; MCell3's engine gives them none. Example:
  `mdl/2775` with surface molecules (doc 04 §6.12).
- **Barriers change trajectories,** on both engines, and the engines have different barriers (doc 04
  §3.7). Turning visualization off is no remedy: it removes barriers.
- **`CLAMP_ON_WALL_TWICE` is an error** (1A of 2026-11-17, round 5).
- **Clamps run in a fixed order:** by surface class name, then molecule, then side (1A of 2026-11-18),
  until §3's shuffle.

---

## 11. Follow-ups of the two projects

- **The VTK removal and the vertex-index work into `mcell4_dev`** (pybind11), possibly (the user,
  2026-11-05). Today both live only on the `mcell4_nanobind` line.

---

## 12. Checkpoints of MDL files (documented only; no fix planned)

> Found on 2026-11-24, while comparing how MCell3 and MCell4 checkpoint, for the checkpoint work of
> the `mcell4_nanobind` root. The comparison, with its test models and runs, is
> `COMPARISON_checkpoint_mcell3_vs_mcell4.md` in that root. **The user decided on 2026-11-25** that
> problems of MCell3's engine and of MCell4's MDL path are only documented here: they are not among
> the planned fixes. The Python API's problems found at the same time went to that root's
> `PLAN_coupled_checkpoint.md` (P1, P2).

### 12.1 `SIGUSR1` and `SIGUSR2` end an MDL run instead of saving a checkpoint

- **Who:** MDL files on MCell3's engine and on MCell4's MDL path; volume and surface molecules alike.
- **Meant:** `SIGUSR1` saves a checkpoint and continues; `SIGUSR2` saves and exits
  (`src/chkpt.c:260-282`).
- **Today:** the code that installs the handlers is inside `#ifdef _NDEBUG`
  (`src/mcell_init.c:100-105`). The build defines only `NDEBUG`, so the handlers are never installed,
  and either signal ends the run at once (run).
- **The Python API** installs its own handlers in `initialize()` (`src4/world.cpp:236-289`,
  `libmcell/api/model.cpp:557`).

### 12.2 `CHECKPOINT_INFILE` reverses the order of the release sites

- **Who:** MDL files on MCell3's engine and on MCell4's MDL path; releases of volume and surface
  molecules.
- **What:** whenever `CHECKPOINT_INFILE` is set, MCell3's initialization schedules the pending
  releases again (`src/mcell_init.c:352-361`). `reschedule_release_events` collects them into a list
  by prepending each one, which reverses them, and schedules them from that list
  (`src/init.c:1034-1080`).
- **Even on a fresh start:** in an MDL file, a missing checkpoint file means a fresh start
  (`src/mdlparse_util.c:2271-2283`), and the releases are reversed anyway. So the run before any
  checkpoint differs from the same model without `CHECKPOINT_INFILE`.
- **Run:** that first segment is identical to an uninterrupted run whose release sites are listed in
  reverse order, on both paths.

### 12.3 MCell3's engine: reaction counts start again from 0 after a resume, and the time column drifts

- **Who:** MDL files on MCell3's engine; counts of reactions (`COUNT[<reaction name>, ...]`) of volume
  or surface molecules, and every count file's time column.
- **Reaction counts:** the checkpoint doesn't save them, so after a resume they count from 0. Run:
  `rxn_ab` (A → B, volume molecules) was 315 at 20 µs and 18 at 21 µs; an uninterrupted run has 333
  at 21 µs.
- **Time column:** after a resume, the times in count files are off in the last digits:
  `2.0999999999979e-05` instead of `2.1e-05` (run). The cause wasn't traced.
- **Also:** MCell3's engine resets the schedules of volume and surface molecules on resume
  (`src/chkpt.c:1292-1300`), so a resumed run doesn't match an uninterrupted one (run: the counts of
  both kinds differ from iteration 21).

### 12.4 MCell4's MDL path can't checkpoint

- **Who:** MDL files on MCell4's MDL path (`mcell -mcell4`); volume and surface molecules alike.
- **Saving:** MCell3's parser accepts `CHECKPOINT_ITERATIONS` and `CHECKPOINT_REALTIME`, and MCell4
  then ignores them without a message: no file is written and the run doesn't stop (run).
- **Resuming:** given an existing file (one written by MCell3's engine), MCell3's initialization reads
  it. `MCell3WorldConverter` then stops with a developer message, because it expects output to start
  at time 0 (run):
  - with `VIZ_OUTPUT`: "Conversion error: Expected 'frame_data_head->viz_iteration == 0' is false."
    (`src4/mcell3_world_converter.cpp:1705`; see also §5.6);
  - without it: "Conversion error: Expected 'output_blocks->t == 0' is false."
    (`src4/mcell3_world_converter.cpp:1883`).
- **Signals and the release order:** §12.1 and §12.2.
- **Related:** §5.1 (MCell4's MDL path without MCell3's initialization).

---

## 13. Found during the checkpoint work (documented, not investigated)

> **Where they come from:** the checkpoint work of the `mcell4_nanobind` root, between 2026-11-25 and
> 2026-12-01: `NOTE_2026-11-25_schedule_checkpoint.md` and `PLAN_coupled_checkpoint.md` in that root.
>
> **The user decided on 2026-12-01** (decisions 4A and 5A) to record them here as "documented, not
> investigated". None was a planned fix, and their causes weren't traced unless an item says so.
> Later the same day, the user's criteria decision 2A made §13.4 a planned fix (phase L1a). The user's
> directive on time digits made §13.3 one too.
>
> §13.6–§13.10 were found later, on 2026-12-03, in step 1 of stage 1. They are recorded the same way.
> §13.11 was found on 2026-12-07, in step 3, §13.12 the same day, before step 4, and §13.13 in step 4.
> §13.14 and §13.15 were found on 2026-12-08, by the probes before step 5's code, and §13.16 and
> §13.17 the same day, in step 5. §13.18 was found on 2026-12-09, by the probes before step 6's code.
> §13.19–§13.21 were found on 2026-12-14, at the end of stage 1, by the probes before its changes,
> and §13.22 the same day, in its change 4. §13.23 and §13.24 were found the same day, in its check
> of the tests. §13.26–§13.28 were found on 2026-12-18, in stage 2.
>
> **Citations** are relative to `mcell/`, except those that name another repo, such as `libbng/…`.

### 13.1 Python API runs print "nanobind: leaked …" at exit

- **Who:** Python API models, and data models through `data_model_to_pymcell`. It isn't tied to
  volume or surface molecules.
- **What:** when the process ends, it prints for example "nanobind: leaked 5 instances!", "nanobind:
  leaked 1 keep_alive records!" and "nanobind: leaked 8 types!". Every Python API run of the
  checkpoint work printed it.
- **In the baseline of 2026-11-24:** 47 test logs have it. All of these tests pass. They are, each
  in the plain set and, where listed, the `_w_bngl` and `_chkpt` sets:
  - `pymcell4_positive`: 1300, 1305, 1800, 1802, 1805, 1810, 1820, 1825, 1830, 1840, 1850 and 1870 (the
    wall-hit and reaction callback tests);
  - `pymcell4`: both `1600_*` tests, 1610, 2310, 2311, 2320, 2321, 3100 and 3150;
  - `data_model_bngl`: 0010–0014 and 0200;
  - `data_model_pymcell4`: 1500 and 1600.
- **Since step 6 of the checkpoint work** (2026-12-09, `mcell4_nanobind`, `mcell` a6644e05): also
  every run of a data model whose `customization.py` defines `custom_save_checkpoint`, which the
  generated `model.py` and the checkpoint's `model.py` register (doc 04 §3.8, "The resume"). All 10
  test runs of a data model coupled to NEURON through its `customization.py` print it, and none
  did on 2026-12-03.
- **Probe** (2026-12-09): after
  `initialize()`, a checkpoint function with the model as its context, one that refers to the model,
  and a reaction callback with a dict as its context each give "leaked 19 instances", and a run
  without a registered function gives no report. All three functions are lambdas of the probe's
  script, whose module holds the model.
- **Probes** (2026-12-16; decision 8A of the checkpoint page's outline):
  - **The probe of the checkpoint page's example:** a function of `customization.py` registered
    with a dict as its context gives no report. A lambda defined in `model.py`, whose module holds
    the model, with a dict as its context gives it, and so does a function registered with the
    model as its context.
  - **The bindings:** a reaction callback whose context refers to the model keeps that context, and
    so the model, alive after `del` and `gc.collect()`. That happens on this branch and on the
    pybind11 build of `mcell4_dev` (`1d47c148`, in that root), and only this branch prints the
    report. With a context that doesn't refer to the model, both builds free it.
  - **The example of the checkpoint page**
    (`libmcell/documentation/features/checkpoint_and_resume.rst`): each of its runs prints the
    report; in the resume it is 48 lines on stderr.
- **Which reference keeps them alive:** the model keeps each registered function and its context in
  C++ (`libmcell/api/model.h:331`; `libmcell/api/callbacks.h:71-72`, `:95-96`, `:105-107`), where
  Python's garbage collector can't see them. When the function's context, or the module whose
  globals the function uses, refers back to the model, the collector can't free that cycle: the
  model and everything it holds stay alive until the process ends, and nanobind lists them at exit.
  A script that builds several models in one process keeps each such model in memory until it ends,
  on both branches.
- **Decided:** fixed later, as a change of its own (the user's decision 5A of the second round of
  2026-12-09, after step 6's gate). On 2026-12-16 the user placed the fix after the
  checkpoint-and-resume work is finished, and left the report out of the checkpoint page (decision 4
  of the page's outline: "since we will fix this bug after finishing checkpoint-and-resume
  implementation, we do not put it on the doc page. The runtime error can stay until the fix goes
  in.").
- **Since when:** the message comes from nanobind, so it can only appear since the move to nanobind
  (`82963b0e`, 2026-06-30). The pybind11 build of `mcell4_dev` keeps the same objects alive without
  a message (the probe of the bindings, above), so only the report came with nanobind.

### 13.2 The species-cleanup event uses the reaction-class-cleanup ordering index

- **Who:** MCell4 on every front end; the order of events within an iteration (doc 04 §3.7).
- **What:** `SpeciesCleanupEvent` is created with `EVENT_TYPE_INDEX_RXN_CLASS_CLEANUP` (400)
  (`src4/species_cleanup_event.h:29`), although `EVENT_TYPE_INDEX_SPECIES_CLEANUP` (410) is defined for
  it (`src4/base_event.h:46-47`).
- **Unused:** neither 410 nor `EVENT_TYPE_INDEX_BARRIER` (980, `src4/base_event.h:55`) is used anywhere
  in `src4/` or `libmcell/`.
- **Effect:** if both cleanups fall in the same iteration, they run in the order they were scheduled
  instead of by index. Whether that matters wasn't checked.

### 13.3 MCell4's `.dat` count files write the time with 6 significant digits

- **Who:** MCell4's count output to `.dat` files, on every front end. It affects counts of volume
  molecules, of surface molecules and of reactions alike.
- **What:** `CountValue::write_as_dat` writes the time with the stream's default precision, 6 significant
  digits (`src4/count_buffer.cpp:30-32`).
  - `.gdat` files use 9 digits: `scientific` with `setprecision(GDAT_COLUMN_WIDTH - 6)`, where
    `GDAT_COLUMN_WIDTH` is 14 (`src4/count_buffer.cpp:25,41`; read, not run).
  - MCell3's engine writes the time with 15 digits (`%.15g`, `src/react_output.c:831`), integer values
    with `%d` and other values with `%.9g` (`src/react_output.c:836-840`).
- **Run (2026-11-30, `q1_digits/digits.py`):** the run started at 1 s with a 1 µs time step.
  - The rows for 1.000000 s to 1.000004 s all read `1`, and the next row reads `1.00001`.
  - So once a run passes roughly 10⁵ to 10⁶ time steps (depending on the time step), neighbouring
    rows can show the same time. Only their order tells them apart.
- **Fixed 2026-12-03 (step 0b):** `.dat` files write both columns with up to 15 significant digits, as
  `%.15g`, and `.gdat` files with 15, as `%.14e`, in 20-character columns. The digits come from
  `std::to_chars` (`src4/count_buffer.cpp`). The references of private `mdl/3640` (55 files) and the
  `.gdat` references of `bngl/0014` and `pymcell4/2400`, `2410`, `2420` and `4220` were updated.
- **Status (2026-12-01): planned, as step 0b of stage 1** in that root's `PLAN_coupled_checkpoint.md`.
  - **The user's directive:** "instead of using 6 digits for time, use as many as necessary based on evidence".
  - **Evidence** (runs of 2026-12-01):
    - over 216,000 rows (8 time steps, up to about 10⁹ iterations), only 15 significant digits wrote every
      N·Δt exactly. 17 digits shows binary noise, such as `9.9999999999999995e-07` for 1 µs;
    - in the 2026-11-24 baseline, 15-digit times change no MCell4 count file.
  - **The value column** has 6 digits too: a count of 1,234,567 is written as `1.23457e+06`.
  - **Decided later the same day:** the value column gets 15 digits too, and so do `.gdat` files.
    - `.dat`: both columns as `%.15g`, e.g. the row `1 1.23457e+06` becomes `1.000001 1234567`.
    - `.gdat`: `GDAT_COLUMN_WIDTH` 20 instead of 14, so 15 significant digits in wider columns.
    - This updates the references of private test `mdl/3640` (53 files), and the `.gdat` references of
      `bngl/0014` and `pymcell4/2400`, `2410`, `2420` and `4220`.

### 13.4 After a resume, a checkpoint differs from the uninterrupted run's in the last bit of some positions

- **Who:** Python API models, and data models through it; volume and surface molecules.
- **Run (2026-11-30):** a model of 1,000 volume molecules A (A -> B) and 300 surface molecules S
  (S -> T) on a 1 µm cube, with 100 volume molecules C released at iteration 20, scheduled
  checkpoints at iterations 20 and 21 and ran 40 iterations; it saved `it_20` and `it_21`. Resuming
  from `it_20` saved `it_21` again. Comparing the two `it_21` checkpoints:
  - **Count files:** all six are identical from 20 µs to 40 µs.
  - **Positions:** those of 236 volume molecules and 52 surface molecules differ in the last bit, by at
    most 2.2·10⁻¹⁶ µm.
  - **`model.py`:** the resumed run's copy repeats the previous resume's `initial_*` values in its
    `Config`, which are overridden a few lines later.
- **Possible cause, not confirmed:** `initial_time` is written with the stream's default 6 significant
  digits (`libmcell/api/python_exporter.cpp:198` in `mcell` `2096fed9`, before step 1; `gen_assign`,
  `libmcell/api/python_export_utils.h:204-207`).
  - The value 20 × 10⁻⁶ s is the double 1.9999999999999998·10⁻⁵, written as `2e-05`.
  - `2e-05` is a different double, which reads back as 20.000000000000004 time steps.
  - The molecules' times are written with 17 digits (`1.99999999999999982e-05`) and read back as
    exactly 20.
  - Whether this offset causes the position differences wasn't traced.
- **Why it matters:** phase L1a of `PLAN_coupled_checkpoint.md` aims at a byte-identical resume.
- **Status (2026-12-01): planned, in phase L1a.**
  - The user's criteria decision 2A makes the molecules and the RNG state of later checkpoints part of
    what a resumed run must reproduce byte for byte.
  - So L1a traces the cause, fixes it, and adds a test.
- **Status (2026-12-03): fixed in step 1 of stage 1.**
  - A checkpoint's state is now in `simulation_state.bin` (doc 04 §3.8). It keeps positions and times
    bit for bit, in internal units and iterations, and the iteration as an integer. Nothing is
    converted to µm or seconds and back.
  - The checkpoint's `model.py` no longer carries `initial_iteration` or `initial_time`:
    `Model.load_checkpoint` sets them from the state file.
  - Which of the two conversions caused the differences wasn't separated.
  - **Tests:** `pymcell4_positive/2710`–`2715` require the resumed run's later checkpoints to equal
    the uninterrupted run's byte for byte, with volume and surface molecules.

### 13.5 A unimolecular reaction cancelled by its callback is still counted, and its reactant is removed

- **Who:** Python API models with a reaction callback that returns True to cancel the reaction. It was
  run with a unimolecular reaction of volume molecules (A → B).
- **Documented:** "If True is returned, the reaction is cancelled, reactants are kept and products are
  removed" (`libmcell/definition/model.yaml:369-370`).
- **Run (2026-12-01, `q_rxn19/cancel.py`):** a callback cancelled every A → B reaction.
  - B stayed at 0, so the products were removed.
  - A fell from 1,000 to 698 at 19 µs and 465 at 40 µs, exactly as without cancelling, so the reactant
    was removed too.
  - `rxn_ab` counted the cancelled reactions: 302 at 19 µs and 535 at 40 µs.
- **From the code:**
  - **The count:** `outcome_products_random` increments the reaction count
    (`src4/diffuse_react_event.cpp:2530-2539`) before it calls the callback, and a cancel doesn't undo
    it (`:2936-2958`). This holds for every kind of reaction (read; run only for a unimolecular one).
  - **The reactant:** `outcome_unimolecular` ignores the flags that keep the reactants (`ignoredA`,
    `ignoredB`, `:3009`) and removes the molecule anyway (`:3023-3030`).
- **Since when:** cancelling was added in `443c3e65` (2021-09-22).
- **Tests:** `pymcell4_positive/1802_vol_rxn_callback_w_cancellation` cancels every second reaction of
  a bimolecular reaction of volume molecules. It checks the number of callbacks and the visualization
  output, not the counts.

### 13.6 `SpeciesContainer::add` marks the species before a removable one as removable (libbng)

- **Who:** MCell4 runs that create species, e.g. BNGL models; the Python API and MCell4's MDL path.
  Volume and surface molecules alike.
- **From the code:** `SpeciesContainer::add` sets the flag on `species.back()`
  (`libbng/bng/species_container.cpp:45-47`) before it appends the new species (`:69`). So the species
  added before a removable one becomes removable, and the new one doesn't.
- **Seen (2026-12-03):** the checkpoint of iteration 40 of test
  `pymcell4_positive/2713_resume_exact_bngl_species_ids` lists the seed species `B(a,d)` as
  removable. The newest species, `A(b!1,c~1).B(a!1,d)` (ID 14), created during the run, isn't.
- **Possible effects, not investigated:** species cleanup may remove a species that the model
  defines, and keeps species it could remove.
- **Checkpoints:** the restore sets each species' flags as saved, so a resumed run keeps the flags
  the saving run had (doc 04 §3.8).
- **Decided (the user, 2026-12-04, decision 3A):** fixed later, as its own change with its own gate,
  because the fix changes which species cleanup removes in BNGL runs.

### 13.7 CellBlender visualization files leave out species whose ID is at or above the number of species

- **Who:** MCell4, both the Python API and MCell4's MDL path; volume and surface molecules. Runs in
  which species cleanup removed species.
- **From the code:** `VizOutputEvent::output_cellblender_molecules` groups the molecules by species ID
  (`src4/viz_output_event.cpp:231-243`). Then it writes the species with IDs from 0 to `get_count()` − 1,
  the number of species in the container (`:250`). Species cleanup removes species and doesn't reuse
  their IDs, so species with higher IDs are left out.
- **Seen (2026-12-03):** at iteration 40 of test 2713's model the species IDs were 0–5, 10, 13 and 14.
  `Scene.cellbin.040.dat` has no molecules of species 10.
- **ASCII visualization** writes every molecule in the container's order, with its species name
  (`:180-218`), and isn't affected.
- **Since when:** not traced.

### 13.8 A debug dump of a release prints the partition ID as the wall index

- `dump_cumm_area_and_pwall_index_pairs` prints `area_wall.second.first` both as `partition_id` and as
  `wall_index` (`src4/release_event.cpp:52-54`). Only this debug output is affected.

### 13.9 `Model.load_bngl` refuses a BNGL file with a named reversible rule

- **Who:** Python API models that load a BNGL file whose reversible rule has a name, e.g.
  `bind: A(b) + B(a) <-> A(b!1).B(a!1) kon, koff`.
- **Run (2026-12-03):** `load_bngl` raises "ValueError: Adding object of object of ReactionRule with name
  'bind' and canonical name 'A(b!1).B(a!1) -> A(b) + B(a)' caused an error, object with the same name is
  already present but it is different." The same file without the name loads, as two one-way rules
  without names.
- **From the message:** the reversible rule becomes two one-way rules with the same name, and the second
  is refused as a different object with a name already present (`libmcell/api/api_utils.h:102-106`).
  Where the two rules are made wasn't traced.
- **The wording** "object of object of" comes from the message's prefix plus `name_in_msg`, which starts
  with "object of" too (`:79`, `:104`), since `24a631af` (2020-11-21).
- **Status (2026-12-14):** the wording is fixed at the end of stage 1 (§13.19, the user's decision
  4A of 2026-12-14): the message says "object of" once and shows both rules, the forward rule
  `bind` with the reactants `A(b)` and `B(a)`, and the reverse one, of the same name, with the
  reactant `A(b!1).B(a!1)` (`libmcell/api/api_utils.h:101-109`). The refusal is still open. The
  citations above are those of the code before that change.
- **Tests:** no `.bngl` file in `mcell_tests/tests` has a named reversible rule.

### 13.10 The sort by subpartition reads the species of defunct molecules, and one of its asserts is inverted

- **Who:** MCell4 runs with `Config.sort_molecules` set (off by default; `libmcell/api/mcell4_converter.cpp:288`,
  `src4/world.cpp:367`). Volume and surface molecules.
- **From the code (not run):**
  - `SortMolsBySubpartEvent::step` takes the species of every molecule of the partition, defunct ones too
    (`src4/sort_mols_by_subpart_event.cpp:76-77`). Species cleanup may have removed a defunct molecule's
    species.
  - The assert `molecule_id_to_index_mapping.size() < m.id` (`:94`) is the wrong way round, so a debug
    build would stop at the first molecule. Release builds compile it out.
- **Since when:** not traced.

### 13.11 After a reaction callback raises, a script that catches the error and continues gets no diffusion or reactions

- **Who:** Python API models in which a function called during `Model.run_iterations` raises, for
  example a reaction callback, run by a script that catches the error and calls
  `Model.run_iterations` again or `Model.end_simulation`; fresh runs and resumes. Seen with volume
  molecules; from the code, surface molecules too, since the same event diffuses both
  (`src4/diffuse_react_event.cpp:270`, `:278`). Wall-hit callbacks weren't tried.
- **Decided:** recorded here, to be fixed later in a change of its own (the user's decision 4A of
  2026-12-18, in L3b's text round of the checkpoint work's stage 2).
- **What:** the exception ends `run_iterations`. After it, molecules no longer diffuse or react, and
  nothing says so: `run_iterations(20)` returns 20, but the count of B stays at 1 and an A molecule
  doesn't move. Counts and visualization output go on, with the molecules as they were. At exit,
  nanobind reports leaked instances (§13.1). Run on 2026-12-07, `mcell` 568805c4: 100 A -> B in a
  closed 1 um box, a callback that raises once.
- **From the code:** `Scheduler::handle_next_event` takes the event out of the calendar
  (`src4/scheduler.cpp:398`) and runs it (`:417-418`). When its `step()` raises, the event is neither
  put back into the calendar, as it is after a step that ends normally (`:437-443`), nor deleted
  (`:420-429`), so the diffusion and reaction event is lost. Since step 3 (decision 6A of the third
  round, 2026-12-07), the same code clears the event being executed and deletes a checkpoint save
  that raised, whose requests the save has ended; any other event is lost, as before. The error also
  stops the event in the middle of its step: in the iteration of the error, some molecules have
  moved and others haven't.
- **Seen again (2026-12-18):** volume molecules only, `a -> b` with 200 `a` in a 1 µm box, calls of
  10 iterations and a last one of 5. A reaction callback raises in iteration 15; the model catches
  the error, calls `Model.run_iterations` twice more and then `Model.end_simulation()`. The count of
  `a` stays 176 from 15 µs to the end, 30 µs; the same model without the error goes on to 152.
- **With `Config.checkpoint_at_run_iterations_end`:** a checkpoint request taken up between calls
  after such an error can go to an iteration where no call ends (§13.26).
- **A fix** needs a decision of its own. Putting the event back doesn't continue the run as if no
  error had happened, because the iteration of the error is half done; one way is to refuse further
  calls of `Model.run_iterations` after such an error, with a message.
- **Since when:** `event->step()` has run without handling an error since MCell4's event loop
  (`b2309c53`, 2019-02-14); the `catch` that stage 1 added (`568805c4`, 2026-12-07) deletes only a
  checkpoint save's event.

### 13.12 A reaction callback can call `Model.run_iterations` and `Model.end_simulation`

- **Who:** Python API models whose reaction callback calls `Model.run_iterations` or
  `Model.end_simulation`. Tested with volume molecules only; wall-hit callbacks and surface molecules
  weren't tried.
- **Decided:** recorded, documented and not fixed (the user's decision 7A of 2026-12-07, before step
  4 of stage 1, when step 4 refused these calls from checkpoint functions). A fix comes later, as its
  own change with its own gate.
- **What** (runs on 2026-12-07, `mcell` 263cce9f: 100 A -> B in a closed 1 um box, seed 1, the call
  made from the callback of a reaction in iteration 10):
  - **`run_iterations(1)`** runs one iteration inside the reaction's event and returns 1; the outer
    `run_iterations(40)` goes on and returns 40, with a count file of 41 rows.
  - **After it, `save_checkpoint()` no longer waits for the next iteration.** Called from a reaction
    callback in iteration 15, it saved `it_15` at once, in the middle of the iteration, without the
    line "Saving scheduled checkpoint". Without the nested call, the same request was saved at the
    start of iteration 16 (`it_16`).
  - **`end_simulation()`** ends the simulation inside the reaction's event: "Iteration 11, simulation
    finished successfully", and the run report says the run finished. The outer `run_iterations(40)`
    still runs iterations 11 to 39 and returns 40, but the count file has the rows of iterations 0 to
    10 only. The script's own `end_simulation()` afterwards does nothing.
  - **Refused already:** `initialize()` ("Model.initialize() can be called only once") and
    `load_checkpoint()` ("Model.load_checkpoint() cannot be called after model is initialized.").
- **From the code:**
  - `Model::run_iterations` (`libmcell/api/model.cpp:699-725`) doesn't check whether iterations are
    running. Its flag `iterations_running`, which makes `save_checkpoint` wait for the next iteration
    (`:1222-1231`), is set and cleared by an RAII object, so the nested call clears it when it returns,
    while the outer call still runs.
  - `World::end_simulation` (`src4/world.cpp:671-729`) runs `run_n_iterations(1, true)`, closes the
    count files (`flush_and_close_buffers`), writes the run report's end and sets `simulation_ended`.
    Nothing tells the outer `run_n_iterations`, which goes on. `Model::end_simulation` also removes
    MCell's handlers of the checkpoint signals (`libmcell/api/model.cpp:737`); signals during the
    remaining iterations weren't tried.
- **Since when:** not traced; both calls are older than the checkpoint work.

### 13.13 A wall-hit callback's context changes its reference count without the GIL

- **Who:** Python API models with a wall-hit callback (`Model.register_mol_wall_hit_callback`, which
  reports hits of volume molecules) whose `context` another Python thread uses while
  `run_iterations` runs. Found by reading the code in step 4 of stage 1 (2026-12-07); not run.
- **Decided:** recorded here, and fixed later in its own step (the user's decision 2A of the second
  round of 2026-12-07, after step 4's gate).
- **What:** `Callbacks::do_individual_mol_wall_hit_callback` takes its `MolWallHitCallbackInfo` by
  value (`libmcell/api/callbacks.h:260-261`). Its caller makes the copy, the callback and its
  `context`, an `nb::object` (`libmcell/api/callbacks.cpp:114`, `:119`), before the function takes
  the GIL (`:129`), and the copy is destroyed after the GIL is released. `run_iterations` runs the
  simulation with the GIL released (`libmcell/api/model.cpp:719`), so other Python threads run
  meanwhile.
  - nanobind's function wrapper takes the GIL for its copy and its destructor
    (`libs/nanobind/include/nanobind/stl/function.h:29-48`), so the callback itself is safe.
  - `nb::object`'s copy constructor and destructor don't
    (`libs/nanobind/include/nanobind/nb_types.h:243-245`). With `NDEBUG`, as MCell is built, they are
    a plain `Py_XINCREF` and `Py_XDECREF` (`:212-228`), so an update of the context's reference count
    can be lost while another thread changes it, and the context can be freed too early or never.
    Without `NDEBUG`, nanobind checks the GIL there and stops the process
    (`libs/nanobind/src/common.cpp:1170-1176`).
  - The reaction callback takes its info by reference (`libmcell/api/callbacks.cpp:157`), and step
    4's checkpoint function copies its list with the GIL held (`:197-211`).
- **Since when:** not traced; the parameter by value is older than the checkpoint work.

### 13.14 A `Species` ignores its diffusion values when they are set after its constructor

- **Who:** Python API models that set `diffusion_constant_3d`, `diffusion_constant_2d`,
  `custom_time_step` or `custom_space_step` on a simple `Species` (one made from a name) after
  creating it, before `initialize()`: on a fresh model and on a resume alike. Run with volume
  molecules; surface molecules take the same path (read, not run).
- **Decided:** recorded here, and fixed later as its own change (the user's decision 16A of
  2026-12-08, before step 5 of stage 1). Until then, the docs say to set D on a resume through
  `ElementaryMoleculeType`.
- **Runs (2026-12-08, `mcell` a5aa159c):**
  - **Fresh model:** `Species('p', diffusion_constant_3d = 0)`, 20 volume molecules released in a
    1 µm box, then `p.diffusion_constant_3d = 1e-6` before `initialize()`. None of the 20 moved in 5
    iterations, and the run reports 0 diffusion calls. No message says that the value was ignored.
  - **Resume:** the same set on a checkpoint's species `p`, whose volume molecules were parked at the
    save, left all 50 in place. The same value set on the species' `ElementaryMoleculeType`
    (`Model.find_elementary_molecule_type('p')`) does reach the run.
- **From the code:**
  - the constructor of a simple species makes its `ElementaryMoleculeType` from the species' values
    (`libmcell/api/species.h:122-134`). Only `set_name` makes it again (`:45-50`);
  - `MCell4Converter::convert_species` first takes D from the species (`libmcell/api/mcell4_converter.cpp:459`,
    `:463`), but `finalize_species` (`:528`) computes D again from the molecule type
    (`libbng/bng/species.cpp:258-262`), which still holds the constructor's value.
- **Since when:** the molecule type is made in the constructor since `47e493b8` (2020-04-22, "Added
  support for simple species").

### 13.15 Every resume prints a negative "Simulation CPU time without iteration 0"

- **Who:** MCell4 runs that start after iteration 0: resumes from a checkpoint, on the Python API.
  Only stdout is affected; no output file.
- **Decided:** recorded here, and fixed later as its own change (the user's decision 16A of
  2026-12-08).
- **Seen (2026-12-08):** every resume of that day's probes printed, at its end, e.g. "Simulation CPU
  time without iteration 0 = -9.40577e+07 (user) and -9.40587e+07 (system)". The value differed from
  run to run.
- **From the code** (`mcell` a6644e05, before the fix): `it1_start_time` is set only when iteration
  1 follows iteration 0 (`src4/world.cpp:498-502`), and nothing else initializes it.
  `World::end_simulation` prints the difference anyway (`:700-702`). The flag `it1_start_time_set`,
  set at `:499`, is never read.
- **Since when:** `0734be05` (2020-12-07, "Added reporting of simulation time without iteration 0").
- **Status (2026-12-14): fixed at the end of stage 1** (the user's decision 1B of 2026-12-14, in that
  root's `PLAN_coupled_checkpoint.md`):
  - The value was read from an uninitialized variable: valgrind reported "Conditional jump or move
    depends on uninitialised value(s)" in `World::end_simulation`, from the heap allocation of
    `new World` in `Model::initialize`.
  - `end_simulation()` prints the line only when `it1_start_time_set` is set
    (`src4/world.cpp:711-715`), as MCell3's engine does (`src/mcell_run.c:810-818`).
  - It also prints MCell3's "Initialization CPU time" (`src4/world.cpp:703-705`): the process's CPU
    time from its start to `World::start_simulation_cpu_time` (`:416-419`), where "Simulation CPU
    time" starts. `init_simulation` calls it (`:391`), which ends the initialization of MCell4's MDL
    path, and `Model.initialize()` calls it again at its end (`libmcell/api/model.cpp:577`). So a
    resume's `load_checkpoint()` and restore of the molecules count as initialization, as in MCell3
    (`src/mcell_init.c:400`); before, the restore counted as simulation.
  - **Test:** `nutmeg4_pymcell4/2794`: a run that saves at iteration 1 and stops at 5, and both
    checkpoints resumed. Three lines of each of the first two kinds, two "without iteration 0"
    lines, and no negative value.

### 13.16 A reversible rule's `rev_name` names its forward reaction, and its reverse reaction has no name

- **Who:** Python API models with a reversible `ReactionRule`, of volume or surface molecules: the
  names of its two BNG reactions. For a reversible intermembrane surface reaction, also the flags
  of its reverse reaction (read, not run).
- **Decided:** recorded here, and fixed later as its own change (the user's decision 7A of the third
  round of 2026-12-08, after step 5's gate).
- **Seen (2026-12-08, the build of step 5's third round):** a rule `c_d` with `rev_name = 'd_c'`,
  volume molecules c ⇄ d, exported with `Model.export_data_model()` after `initialize()`: the data
  model names the reaction c → d `d_c`, and d → c has the name ''.
- **From the code** (`libmcell/api/mcell4_converter.cpp`, `MCell4Converter::convert_rxns`):
  - the forward reaction gets `ReactionRule.name` (`:747-753`). The reverse reaction's block then
    sets `rxn.name = r->rev_name`, the forward reaction's name again, or `rxn.set_automatic_name`
    when `rev_name` is unset (`:774-779`); `rxn_rev.name` is never set;
  - in the same block, a reversible intermembrane surface reaction calls
    `rxn.set_is_intermembrane_surf_rxn()` and sets `rxn`'s reactant orientations to none (`:763-767`),
    as `:734-740` already did for the forward reaction; `rxn_rev` gets neither;
  - the names are read by the data model export (`src4/bng_data_to_datamodel_converter.cpp:238`)
    and by that of a count of a reaction, which requires one
    (`src4/mol_or_rxn_count_event.cpp:208-209`).
- **Since when:** the names since `d9f3d8b5` (2020-06-02, "Added name for rxns in rev direction, fixed
  conversion"), the intermembrane block since `e262948d` (2020-12-15, "Preparation for intermembrane
  surf-surf reactions").

### 13.17 A `Species` made from `elementary_molecules` without a name is exported as `name = 'unset'`

- **Who:** Python API models with a `Species` made from `elementary_molecules` and no `name`; run
  with volume molecules. Their checkpoints can't be resumed through their own `model.py`.
- **Decided:** recorded here, and fixed later as its own change (the user's decision 7A of the third
  round of 2026-12-08, after step 5's gate).
- **Seen (2026-12-08, the build of step 5's third round):** `Species(elementary_molecules =
  [A.inst()])`, released in a 1 µm box: its `name` is `'unset'` before and after `initialize()`, and
  `Model.save_checkpoint` writes `species_unset = m.Species(name = 'unset')` into the checkpoint's
  `subsystem.py`. Running the checkpoint's `model.py` stops there: "ValueError: Exactly one of name
  or elementary_molecules must be set for Species."
- **From the code** (`mcell` 80adbada, before the fix): `Species::export_to_python` writes only the
  name (`libmcell/api/species.cpp:80-86`), and its `assert(is_set(name))` (`:82`) is not in release
  builds. `'unset'` is the API's text for an unset string (`STR_UNSET`,
  `libmcell/api/api_common.h:57`), so the constructor of the exported line finds neither a name nor
  molecules.
- **The dropped `compartment_name`** (found 2026-12-14, before the fix; the user's decision 3A of
  that day's first round): the export didn't write `compartment_name` either, so a species whose
  name doesn't hold its compartment lost it. `Species(name = 'A', compartment_name = 'CP')`, as a
  declaration or as a simple species with D, released into the compartment's box (volume
  molecules): the checkpoint's own `model.py` stops at `initialize()` with "RuntimeError:
  Compartment for release site relA was not set."
- **Since when:** `eb328e72` (2020-12-28, "Added BaseExportClass to define export interface and
  polished subsystem export, …").
- **Status (2026-12-14): fixed at the end of stage 1** (the user's decisions 2A and 3A of 2026-12-14,
  in that root's `PLAN_coupled_checkpoint.md`):
  - `Species::export_to_python` writes a species without a name under its BNGL string
    (`to_bngl_str()`), as its `name` and in its variable name, e.g.
    `species_C_ps_b_bond_1_pe__D_ps_c_bond_1_pe_ = m.Species(name = 'C(b!1).D(c!1)')`. The running
    model's object keeps its unset name (`libmcell/api/species.cpp:75`).
  - It writes `compartment_name` when it is set (`:89-91`). Where the name holds a compartment too,
    e.g. `A@CP`, the two are the same: the constructor refuses different ones
    (`libmcell/api/complex.cpp:155-159`).
  - A species made by `Complex.as_species()`, whose name stays unset (§13.21), is written the same
    way.
  - **Test:** `pymcell4_positive/2737`: species without a name, `A` with `compartment_name` (volume
    molecules), `S` (surface molecules), the complex `C(b!1).D(c!1)` and `F` from `as_species()`
    (volume molecules), and the named `E` with `compartment_name` (volume molecules). Stopped at
    iteration 5 and resumed through the checkpoint's own `model.py`, the run writes the
    uninterrupted run's 39 count, visualization and checkpoint files byte for byte, and its last
    frame and counts match the references. On the build before the fix it fails with the
    `ValueError` above; with the `compartment_name` line disabled, with "RuntimeError: Compartment
    for release site rel_a was not set."

### 13.18 On a resume, a diffusion value set on a species' own molecule type raises `ValueError`

- **Who:** resumed models of the Python API, and of data models converted without BNGL, that set a
  diffusion value through `model.find_species('a').elementary_molecules[0].elementary_molecule_type`
  before `initialize()`; seen with volume molecules. A checkpoint of a data model exported with
  BNGL (`-b`) holds no species (`subsystem_species = []`, e.g. that of test
  `data_model/3520_calbindin_vdccs`), so the route doesn't exist there (corrected on 2026-12-14;
  this line said "Python API and data models alike").
- **Decided:** recorded here (the user's decision 18A of 2026-12-09, before step 6's code).
- **Seen (2026-12-09, `mcell` c0254ae7):** copies of test `data_model_pymcell4/0840`'s checkpoint
  `it_05` (10 volume molecules A), whose `model.py` changes D after `load_checkpoint()`:
  - `diffusion_constant_3d = 0` set on the species' own molecule type: `initialize()`
    raises "ValueError: Adding object of ElementaryMoleculeType with name 'A' and canonical name 'A'
    caused an error, object with the same canonical name is already present but it is different",
    with the existing type's `diffusion_constant_3d=1e-06` and the new one's 0;
  - the same through `model.find_elementary_molecule_type('A')`: applied, 0 of 10 molecules
    moved;
  - no change: 10 of 10 moved.
- **From the code** (`mcell` 494ca974, before the fix): the checkpoint's `subsystem.py` defines A
  twice: as `Species(name = 'A')`, whose constructor makes the species' own molecule type, and as
  `ElementaryMoleculeType(name = 'A', diffusion_constant_3d = …)` in the subsystem's list.
  `Subsystem::unify_and_register_elementary_molecule_types` (`libmcell/api/subsystem.cpp:68-136`)
  puts the list's type into the species when both have the same contents (`:87-101`) or when the
  species' type has no numerical value set (`:103-119`). A diffusion value set on the species' type
  makes it neither, so the function adds it to the list (`:133`), and
  `append_to_vec_canonical_name` refuses a second 'A' with other contents
  (`libmcell/api/api_utils.h:84-90`).
- **Before the fix (2026-12-09):** the templates of `custom_resume_and_run` (step 6, decision 10A)
  and, since decision 2A of the second round of 2026-12-09, of `custom_init_and_run` set D through
  `model.find_elementary_molecule_type('a')`, which returns the list's type. Since that decision it
  also finds, before `initialize()`, the molecule type of a simple species that isn't in the list
  yet (`libmcell/api/subsystem.cpp:44-65`), as in a fresh run of a data model exported without
  BNGL (doc 04 §3.8, "The resume"). Setting a value on the species' own molecule type still raises
  the error above on a resume: probe of 2026-12-09 on that round's build (test 0860's model
  converted without BNGL, stopped at iteration 5 and resumed through `custom_resume_and_run`): a
  value set on the species' own molecule type raises it at `initialize()`; with D = 0 set through
  `find_elementary_molecule_type('A')`, 0 of 57 volume molecules A moved; without a change, 57 of
  57 moved.
- **Since when:** `eb328e72` (2020-12-28), which brought `unify_and_register_elementary_molecule_types`.
- **Status (2026-12-14): fixed at the end of stage 1** (the user's decision 3A of the second round of
  2026-12-14, in that root's `PLAN_coupled_checkpoint.md`):
  - `Model.load_checkpoint()` points each species' molecule type that has no values set at the
    list's molecule type of that name when that one has values
    (`Subsystem::link_species_to_listed_elementary_molecule_types`,
    `libmcell/api/subsystem.cpp:171-194`), after the load's checks and before the marks of what the
    resumed model keeps (`libmcell/api/model.cpp:1399-1400`). It is the half of `initialize()`'s
    rule by name that keeps the list's type whole (`subsystem.cpp:138-145`); the list doesn't
    change.
  - A checkpoint writes its species by name (§13.17), and the parse of a name gives molecule types
    without values, so every species of a checkpoint gets the list's types. A value set through
    the species' molecule type is then set on the list's type, the one that
    `find_elementary_molecule_type` returns, and `initialize()` finds that object in the list
    (`:108-111`).
  - **Test:** `pymcell4_positive/2738`: 50 volume molecules A and 30 surface molecules S, stopped at
    iteration 5 and resumed three ways through `custom_resume_and_run`: D = 0 set through the
    species' molecule types, the same through `find_elementary_molecule_type`, no change. The first
    two give the same 25 count, visualization and checkpoint files, in which no molecule moves
    after iteration 5; the third gives the uninterrupted run's files byte for byte. On the build
    before the fix, the first case stops at `initialize()` with the `ValueError` above (D 1e-06
    against 0); with D = 1e-7 for A in the first case, the comparison of the first two fails; with
    D = 1e-6 in the second case, the check that nothing moves fails.

### 13.19 `initialize()` replaces a molecule type with components by a species' type without them

- **Who:** Python API models, fresh runs and resumes, whose list holds a molecule type with
  components and no numerical value set, e.g. from a BNGL file without `MCELL_DIFFUSION_CONSTANT_*`
  parameters, and that also define a simple species of that name with a value,
  `Species('A', diffusion_constant_3d = …)`; volume or surface molecules. Data models converted with
  BNGL (`-b`) aren't affected: their `subsystem.py` sets every molecule type's diffusion constant
  before `custom_config` runs (`utils/data_model_to_pymcell/bngl_generator.cpp:139-156`).
- **Decided:** fixed at the end of stage 1, as its own change after §13.18 (the user's decision 4A
  of 2026-12-14, in that root's `PLAN_coupled_checkpoint.md`).
- **Seen (2026-12-14, `mcell` a6644e05):** two probe models: a BNGL file with
  `A(b)`, `B(a)` and `A(b) + B(a) -> A(b!1).B(a!1)`, the diffusion constant of B set through
  `find_elementary_molecule_type`, plus `Species('A', diffusion_constant_3d = 1e-6)`; volume
  molecules:
  - 200 A and 200 B(a) in a 0.3 µm box: no error, and no complex in 20 iterations. After
    `initialize()` the list's A has no component. With the diffusion constant of A set through
    `find_elementary_molecule_type` instead: 2 complexes;
  - with a release of `A(b)`: `initialize()` stops with "ReleaseSite 'rel_0': complex 'A(b)' must
    be fully qualified (all components must be present and their state set)."
- **From the code** (`mcell` 8ac34f5e, before the fix):
  `Subsystem::unify_and_register_elementary_molecule_types` replaces the list's type by the
  species' own type when the list's type has no numerical value set and the species' type has one
  (`libmcell/api/subsystem.cpp:121-127`), whatever their components; a simple species' own type
  has none.
- **Also** (`mcell` 8ac34f5e, before the fix): when two definitions have the same name and
  different canonical names, which happens
  when their components differ, the error "Adding object of object of ElementaryMoleculeType with
  name 'A' and canonical name 'A' caused an error, object with the same name is already present
  but it is different." (`libmcell/api/api_utils.h:103-105`) shows neither definition. The other
  two forms show both (`:50-55`, `:86-90`).
- **Since when:** the replacement since `6bfa479d` (2021-01-27, "Parsing BNGL name directly in
  Complex ctor independently on subsystem"); the message since `24a631af` (2020-11-21).
- **Status (2026-12-14): fixed at the end of stage 1** (the user's decision 4A of 2026-12-14, in
  that root's `PLAN_coupled_checkpoint.md`):
  - `unify_and_register_elementary_molecule_types` replaces the list's type by a species' type only
    when both have the same components, which their canonical names compare
    (`libmcell/api/subsystem.cpp:150-155`): a canonical name holds the name and the sorted
    components with their sorted states (`libmcell/api/elementary_molecule_type.cpp:89-97`).
  - Otherwise `initialize()` raises a `ValueError` (`get_components_differ_message`,
    `subsystem.cpp:70-89`). For test 2795's model, its first line is "Molecule type 'A' is defined
    twice with different components: as A(b) in elementary_molecule_types, with no diffusion
    constant or other value set, and as A in Species 'A', with values set. Model.initialize()
    cannot use the species' definition, because the components of 'A' would change. Set the
    values through Model.find_elementary_molecule_type('A') instead, which returns the molecule
    type in elementary_molecule_types."; both definitions follow, as `to_str()` prints them.
  - A list type without components and without values is still replaced by a simple species' type
    with values: BNGL `A` and `Species('A', diffusion_constant_3d = 1e-6)`, 20 of 20 volume
    molecules moved. The route that the message names, D set through
    `find_elementary_molecule_type` and a release of `A(b)`: 20 of 20 moved.
  - The one-line form says "object of" once and shows both definitions, as the form for the same
    canonical name does (`libmcell/api/api_utils.h:101-109`). It is also the message of §13.9.
  - **Test:** `nutmeg4_pymcell4/2795`: that model, whose error isn't caught (exit code 1, the
    message and both definitions in stderr), and, before it, a second molecule type `A` without
    the component `b` added to another model (the one-line form, printed into stdout); 18 checks.
    The exit code is checked explicitly: `includes = ["exit_code_1"]` adds no check, because
    `tester_nutmeg.py` compares that list with a string (`mcell_tests/scripts/tester_nutmeg.py:360`).
    On the build before the fix, the test fails at its second check (the old one-line form); its
    18 checks applied to that build's output with the tester's rule: 16 fail.

### 13.20 Values set on the molecule types of rules, releases, counts and surface classes are ignored without a message

- **Who:** Python API models, fresh runs and resumes; volume or surface molecules.
- **Decided:** recorded here, and fixed after stage 1 (the user's decision 5A of 2026-12-14).
- **Seen (2026-12-14, `mcell` a6644e05):** the list's A has the diffusion constant
  1e-6; volume molecules:
  - 9e-6 set on the molecule type of a reaction rule's reactant,
    `r.reactants[0].elementary_molecules[0].elementary_molecule_type`, or 7e-6 on that of a
    release's `Complex('A')`: no message, and the run uses 1e-6;
  - a second `ElementaryMoleculeType('A', diffusion_constant_3d = 2e-6)`, never added to the model,
    used in a rule and in a release: no message, and the run uses 1e-6.
- **From the code:** every object made from a BNGL string gets molecule types of its own:
  `Complex::postprocess_in_ctor` parses the string in a `BNGData` of its own
  (`libmcell/api/complex.cpp:141-152`), and `Complex::construct_from_bng_cplx` makes a new
  `ElementaryMoleculeType` for each molecule (`:58-59`), for the rules of BNGL files too. Only the
  species' types are reconciled with the list's (§13.18, §13.19). The conversion of rules, releases,
  counts and surface classes finds the type by its name and reads no value of the copy
  (`libmcell/api/bng_converter.cpp:106-171`; `BNGData::find_or_add_elem_mol_type`,
  `libbng/bng/bng_data.cpp:137-150`). It doesn't compare components either (the "TODO LATER" at
  `libbng/bng/bng_data.cpp:138-139`).
- **A fix:** the conversion could refuse a copy whose values that are set differ from those of the
  model's type of that name. Components can't be compared the same way, because a rule's pattern
  may list fewer of them.

### 13.21 `Complex.as_species()` leaves the name unset, against its documentation

- **Who:** Python API models that make a species from a complex without a name; volume or surface
  molecules.
- **Decided:** recorded here, and fixed after stage 1 (the user's decision 6A of 2026-12-14). A
  checkpoint of such a species resumes since the fix of §13.17, which writes it under its BNGL
  string.
- **Seen (2026-12-14, `mcell` a6644e05):**
  `m.Complex(elementary_molecules = [A.inst()]).as_species().name` is `'unset'`, while
  `to_bngl_str()` gives `'A'`. A complex with a name gives a species with that name.
- **From the code:** the documentation says "'name' is set to value returned by 'to_bngl_str()'"
  (`libmcell/definition/subsystem.yaml:291-296`). The constructor `Species(Complex&)` passes
  `to_bngl_str()` to `GenSpecies`, then resets every attribute and copies only the complex's
  `name`, `elementary_molecules` and `orientation` (`libmcell/api/species.h:31-43`).
- **Tests:** none calls `as_species()`.
- **Since when:** `429a3c97` (2020-10-05, "Added ComplexInstance.as_species …"), which resets the
  attributes and copies the complex's attributes.

### 13.22 `includes = ["exit_code_1"]` in a test's `test_description.toml` adds no check

- **Who:** the tests that `tester_nutmeg.py` runs, of `mcell_tests` and `mcell_tests_private`, whose
  `test_description.toml` has the line: their exit code is checked only by a check of their own.
  No result of MCell is affected, only what the suite checks.
- **Decided:** recorded here (the user, 2026-12-14, after change 4 of the end of stage 1: "record
  exit_code_1 in the TODO").
- **Seen (2026-12-14):** `nutmeg4_pymcell4/2110_description_check_bngl` has the line and its own
  check of exit code 0, and passes (gate `end1_c3_2026-12-14`).
  In `mcell_tests/tests`, 154 `test_description.toml` files have the line: 135 without their own
  check of exit code 1, whose exit code is therefore not checked, and 21 with a check of exit code
  0; in `mcell_tests_private/tests`, 2, both without. Test `nutmeg4_pymcell4/2795` checks its exit
  code 1 by a check of its own for this reason (§13.19).
- **From the code:** `TestDescriptionParser` adds the check of exit code 1 only when
  `top_dict['includes'] == 'exit_code_1'` (the `mcell_tests` repository's
  `scripts/tester_nutmeg.py:358-364`); the `toml` package (`:18`) reads `["exit_code_1"]` as a
  list, which never equals that string.
- **A fix:** test whether the list holds `'exit_code_1'`. The 21 tests with a check of exit code 0
  would then have two checks that contradict each other and fail, unless the line goes; each of
  the 137 others must be run to see whether it exits with 1.
- **Since when:** `034efae4` (2019-09-09, "All nutmeg_negative tests pass now.") in `mcell_tests`.

### 13.23 An `ElementaryMoleculeType` with both a custom time step and a custom space step uses the time step, without a message

- **Who:** Python API models, fresh runs and resumes; volume or surface molecules. A resume changes
  these values on the species' own molecule type (that root's `DESIGN_checkpoint_api.md` §4.2; a
  `Species` ignores them once made, §13.14), so a resume that replaces a custom time step by a
  custom space step meets it.
- **Decided:** recorded here (the user's decision 2A of 2026-12-14, in the second round of the check
  of the tests at the end of stage 1). A fix, such as a refusal like `Species`'s, is to be discussed
  later.
- **Seen (2026-12-14, `mcell` 43905b00):** the model of test
  `pymcell4_positive/2739`, whose volume molecules L and surface molecules S have a custom time step
  of 5 iterations, resumed from its checkpoint at iteration 33 and stopped at a checkpoint at
  iteration 44 (the last count before it is at 40):
  - a custom space step set on each molecule type as well (0.042 µm for L, 0.0105 µm for S): every
    L and S not at a pending reaction has its next step at 45, as with the time step alone, where
    the space steps alone give 46.927 and 47.019 (`both_set`);
  - the time step set to 0 instead of `m.FLT_UNSET`, and the space steps: they are at 44, at the
    model's time step, and the space steps are ignored again (`time_step_0`).

  2739 sets the time step to `m.FLT_UNSET` before it sets the space step; without that line, its
  check fails (L at 45).
- **From the code:** the conversion passes the custom time step when it is set, and the custom
  space step only otherwise (`libmcell/api/bng_converter.cpp:131-135`). Every value but `FLT_UNSET`
  counts as set, 0 too (`libmcell/api/api_common.h:94-96`), and libbng reads 0 as "not set", so the
  molecule type gets the model's time step (`libbng/bng/elem_mol_type.cpp:101-123`). `Species`
  refuses both (`libmcell/api/species.h:117-120`); `ElementaryMoleculeType` has no such check. The
  documentation of both attributes says to set only one (`libmcell/definition/subsystem.yaml:135-147`);
  that of `custom_time_step` names `custom_time_step` where it means `custom_space_step` (`:140`, and
  `:363` for `Species`).
- **Since when:** not traced; the conversion moved to `BNGConverter` in `6ff7a88f` (2021-01-28).

### 13.24 The memory limit ends the process from the timer's thread

- **Who:** Python API models that set `Config.memory_limit_gb`, fresh runs and resumes; volume and
  surface molecules alike. Only the Python API sets the limit
  (`libmcell/api/mcell4_converter.cpp:416`).
- **Decided:** recorded here (the user's decision 3A of 2026-12-14, in the second round of the check
  of the tests at the end of stage 1).
- **From the code:** `World::init_simulation` starts the check (`src4/world.cpp:406`). A
  `CppTime::Timer` thread runs it at once and then every 30 s (`src4/memory_limit_checker.cpp:28`,
  `:60-61`, `:98`). Over the limit, unless a count event is running (`:82-85`), it calls
  `World::fatal_error` (`:87-90`) in that thread. `fatal_error` prints the message, flushes and
  closes the count buffers, and calls `exit(1)` (`src4/world.cpp:664-668`), while the main thread
  goes on with its iteration or with the Python script. A running count event puts the exit off to
  the next check, 30 s later, and sets the flag `over_limit` (`:92-94`), whose reader
  `is_over_memory_limit()` (`src4/memory_limit_checker.h:40-42`) has no caller.
- **Seen (2026-12-14):** test `pymcell4_positive/2733`'s case `memory_limit` (`memory_limit_gb = 0`
  set on a resume) ends with exit code 1 and "error: Memory limit of 0 GB reached, …" on stderr. The
  test waits 10 s right after `initialize()`, before it reads the model, because the exit can come
  at any point of the main thread's work. `nutmeg4_pymcell4/0200_memory_limit` (a limit of 1 GB)
  passes (gate `end1_tests_2026-12-14`).
- **A fix:** the timer thread only sets the flag, and the main loop checks it at the start of each
  step and ends the run there, as it does for a checkpoint signal (`check_checkpointing_signal`,
  `src4/world.cpp:484`).
- **Since when:** `997a8e79` (2020-12-08, "Added periodic memory limit checking").

### 13.25 Every model without a bimolecular volume reaction is warned that `use_expanded_list` is off, which MCell4 did itself

- **Who:** MCell4 on all three front ends, in fresh runs and resumes: Python API models, data models
  (`data_model_to_pymcell`) and MDL files on MCell4's MDL path (`mcell -mcell4`), whenever no
  reaction has two volume molecules as its reactants. It isn't tied to checkpoints. MCell3's engine
  (`mcell file.mdl`) doesn't print it.
- **What:** such a run prints, before its first iteration, "Warning: configuration
  'use_expanded_list' (ACCURATE_3D_REACTIONS) set to false is compatible with MCell3 only in simple
  cases without volume reactions and usually MCell4 produces different results. …". The model set
  nothing; MCell4 turned the option off itself.
- **Decided:** recorded here, nothing fixed (the user's decision 9A of 2026-12-16, on the outline of
  the checkpoint page at the end of stage 1).
- **From the code:** the Python API's conversion turns the option on
  (`libmcell/api/mcell4_converter.cpp:408-409`, "this option in MCell3 was removed in MCell4") and,
  after the reactions, off again when there is no bimolecular volume reaction, as an optimization
  (`:86-95`). For MDL files, MCell3's initialization does the same (`src/init.c:584-607`), and
  MCell4's MDL path copies its value (`src4/mcell3_world_converter.cpp:333`). `World::init_simulation`
  prints the warning whenever the option is off (`src4/world.cpp:396-403`), so it can't tell this
  optimization from an MDL file that sets `ACCURATE_3D_REACTIONS = FALSE` (`src/mdlparse.y:1074`),
  the case the warning was written for.
- **What the option does:** when on, each wall is also listed in the subpartitions within the
  reaction radius (`src4/geometry_utils.inl:140-142`), the search for a volume molecule's reaction
  partners also covers the neighbouring subpartitions (`src4/collision_utils_subparts.inl:191-196`,
  `:281-286`, `:292-297`), and `exact_disk` doesn't treat subpartition boundaries as walls
  (`src4/exact_disk_utils.inl:1114-1115`). Whether turning it off changes the results of a model
  without bimolecular volume reactions wasn't checked.
- **Seen** (2026-12-16): with the Python API, a model with `a -> b` prints it and one with
  `a + a -> b` doesn't; MCell4's MDL path does the same, and MCell3's engine prints it for neither.
  Every run of the probe of the checkpoint page's example prints it (its only reaction is `a -> b`).
- **Since when:** the warning since `86fef945` (2020-10-01; added in `83f4c129`, 2020-07-15, and
  removed in `b8310652`, 2020-09-30); the conversion's optimization at least since `d42253e8`
  (2020-07-03).

### 13.26 With `Config.checkpoint_at_run_iterations_end`, a request taken up between calls after an error in a callback goes to an iteration where no call ends

- **Who:** Python API models that set `Config.checkpoint_at_run_iterations_end` (stage 2), go on
  after an error in a callback (§13.11), and between calls ask for a checkpoint whose iteration MCell
  chooses, such as `Model.schedule_checkpoint(0)`. Seen with volume molecules.
- **Decided:** left as it is and recorded here, with §13.11, whose fix it belongs with (the user's
  decision 3A of 2026-12-18, in L3b's text round of the checkpoint work's stage 2).
- **What:** such an error leaves the call in the middle of an iteration. A request whose iteration
  MCell chooses, made between calls, is saved at the end of the next call, when that call takes it
  up. Anything that reads the scheduler between calls takes it up first, and then it goes to the
  first iteration that hasn't started, which is no call's end: `Model.export_viz_data_model()` in the
  run below; from the code, also a checkpoint save (`libmcell/api/python_exporter.cpp:394-396`) and
  the data model and BNGL exports (`src4/bng_data_to_datamodel_converter.cpp:166`,
  `src4/bngl_exporter.cpp:328`).
- **From the code:** the rule is the last case of `Scheduler::get_first_open_run_iterations_time`
  (`src4/scheduler.cpp:333-336`).
- **Seen (2026-12-18):** the run of §13.11's "Seen again" (the error in iteration 15, in a call of
  10 iterations), with `Model.schedule_checkpoint(0)` right after the error: saved at 25, the end of
  the next call; with `Model.export_viz_data_model()` between the request and that call: saved at
  16.
- **Since when:** the switch came with stage 2 of the checkpoint work (2026-12-18).

### 13.27 Names change width when a resume extends a run past a power of ten

- **Who:** Python API models that resume a checkpoint with a `config.total_iterations` of more
  digits than the run that saved it, and data models through `custom_resume_and_run` in
  `customization.py`; volume and surface molecules alike, since only names change. A total of fewer
  digits changes the width too.
- **Decided:** recorded here (the user's decision 4A of 2026-12-18, in the checkpoint work's
  stage 2). With decisions 2A and 3A of the same day, `Model.run_iterations` refuses a call that
  would end after `config.total_iterations`, which can't change after `Model.initialize()`, so a
  model that runs longer after a resume sets a larger total before `initialize()`.
- **What:** the iteration in the names of visualization files, checkpoint folders and geometry and
  data-model exports is padded with zeros to as many digits as the total has. A resumed run pads to
  its own total, in the folders of the run that saved the checkpoint. Test
  `pymcell4_positive/2742_run_iterations_refused_past_total_iterations` stops a run of 30 at 20 and
  resumes it with 120: the frames are `Scene.ascii.00.dat` to `Scene.ascii.15.dat`, then
  `Scene.ascii.020.dat` to `Scene.ascii.120.dat`, and the checkpoint folders `it_20` and `it_095`.
  Sorted as text, as `ls` sorts them, the frames are out of order: `Scene.ascii.00.dat`,
  `Scene.ascii.020.dat`, …, `Scene.ascii.05.dat`.
- **From the code:** `VizOutputEvent::iterations_to_string` pads the iteration to the digits of the
  total it is given (`src4/viz_output_event.cpp:70-81`); `std::setw` pads but never cuts. Frames take
  the total that `initialize()` copies into `World` (`libmcell/api/mcell4_converter.cpp:252`,
  `src4/viz_output_event.cpp:136`), and so do data-model exports (`src4/world.cpp:869`). Checkpoint
  folders take `config.total_iterations` (`libmcell/api/checkpoint_signals.cpp:150-154`,
  `libmcell/api/model.cpp:1240-1243`), and so do geometry exports (`libmcell/api/model.cpp:756-759`).
  Decision 3A makes the two totals the same value. Before it, a model could set
  `config.total_iterations` after `initialize()`: checkpoint folders then followed the new value and
  frames the old one.
- **MCell's own readers parse the number,** so both widths work for them: a resume's search for the
  frames from its checkpoint's iteration on (`src4/viz_output_event.cpp:110-117`) and
  `run_utils.get_last_checkpoint_dir` (`libmcell/api/run_utils.cpp:46-62`).
- **Seen (2026-12-18):** volume molecules only, in a 1 µm box, frames every 5 iterations. With 20
  molecules that only diffuse, a run of 80 stopped at 80 and resumed with 120 wrote
  `Scene.ascii.75.dat`, then `Scene.ascii.080.dat`, and the checkpoint folders `it_80`, `it_095` and
  `it_100`. With test 2742's model, a run of 1000 stopped at 20 and resumed with 30 wrote
  `Scene.ascii.0015.dat`, then `Scene.ascii.20.dat`, and the checkpoint folders `it_0020` and
  `it_25`.
- **A fix** needs a decision of its own. A resume could keep the width of the run that saved the
  checkpoint, stored in it; its names would still grow by a digit past the next power of ten.
- **Since when:** frames have been padded to the total's digits since MCell4's visualization output
  (`dbe4f222`, 2019-02-20); checkpoint folders since `50c35428` (2021-01-05).

### 13.28 `Model.end_simulation()` without a call of `run_iterations` before it runs the whole iteration

- **Who:** Python API models, and data models through `customization.py`, that call
  `Model.end_simulation()` after `Model.initialize()` with no call of `Model.run_iterations` in
  between: a model that only initializes and ends, a resume whose `custom_resume_and_run` calls only
  `end_simulation()`, or a run whose calls were all refused. Volume and surface molecules alike. Not
  MCell4's MDL path (`mcell -mcell4`), which runs its iterations before it ends
  (`src4/world.cpp:743-746`).
- **Decided:** recorded here (the user's decision 3A of 2026-12-18, after the check of the tests in
  the checkpoint work's stage 2).
- **What:** `end_simulation()` should run the current iteration only up to its visualization
  output, so that the counts and frames of the last iteration are written (`src4/world.cpp:680-685`).
  Without a call before it, it runs the whole iteration, with its diffusion and reactions and the
  callbacks they call, and reports one iteration more: "Iteration 1, simulation finished
  successfully" in a fresh run, "Iteration 21" in a resume from `it_20`. The counts and frames it
  writes are those of the current iteration, as they should be.
- **From the code:** `end_simulation()` calls `run_n_iterations(1, true)`, which stops after the
  visualization output when it meets an end check (`EVENT_TYPE_INDEX_SIMULATION_END_CHECK`, right
  after the visualization output in an iteration, `src4/base_event.h:39`, `:44`;
  `src4/world.cpp:566-583`). Each call of `run_n_iterations` schedules its end check at the iteration
  where it ends (`:486-495`) and returns before that iteration starts (`:513-516`), so the next call,
  usually `end_simulation()`'s, meets that check in its first iteration, which the assertion at
  `:574-576` expects. `end_simulation()`'s own end check is one iteration later. Without an earlier
  call nothing stops the current iteration, and the loop ends when the next iteration starts.
- **Seen (2026-12-18):** volume molecules only, 200 `A -> B` in a 1 µm box (test 2742's model).
  `initialize()`, then `end_simulation()`: "Iteration 1", and a reaction callback was called twice,
  at 0.71 µs and 0.84 µs. With `run_iterations(0)` between them: "Iteration 0" and no reaction. Both
  wrote `Scene.ascii.00.dat` and the count line of 0. A resume from `it_20` that calls only
  `end_simulation()` reported "Iteration 21".
- **A fix** needs a decision of its own: for example, `end_simulation()` could schedule its end check
  at the current iteration when no call left one there. A call of `run_iterations(0)` before
  `end_simulation()` avoids the issue today.
- **Since when:** the end check was added in `4ac63244` (2020-09-05), for the stop after the last
  visualization output that `1d3db02a` (2020-02-29) introduced; `end_simulation()` has had its present
  form since `9a113edd` (2021-01-07). Older builds weren't run.

---

## 14. Checkpoints: changes a resume doesn't support yet (deferred)

> **The user decided on 2026-12-01** (criteria decision 4A, in the checkpoint work of the
> `mcell4_nanobind` root):
> - **For now:** the time step and the geometry stay the same across a checkpoint and its resume.
>   Surface classes do too, since the user's decision 5A of 2026-12-08 (§14.3).
> - **Later:** the user may want to support these changes, so they are recorded here.
>
> **Background,** in that root:
> - **The requirement:** `Checkpoint_and_Resume_in_MCell4.md` says that the user may change the model
>   before a resume continues.
> - **The first version:** in `DESIGN_checkpoint_api.md`, `load_checkpoint` refuses a different time
>   step, changed geometry, and geometry moved during the run. It refuses them even when other changes
>   are allowed (§2.2, §3.1, §4.2; decision 2 of 2026-10-21 in `PLAN_coupled_checkpoint.md`).
>
> Nothing here is designed yet. Citations are relative to `mcell/`.

### 14.1 Resuming with a different time step

- **Who:** Python API models, and data models through them; volume and surface molecules alike.
- **What a checkpoint holds today** (since step 1 of stage 1, 2026-12-03; doc 04 §3.8):
  - the iteration number, the time in seconds, and the time step (`src4/checkpoint_state.hpp:171-174`);
  - each molecule's times, in iterations (`:246-250`).
- **A different time step is refused** at `initialize()`: "Checkpoint file … does not match the
  model, its time step is … s and the model's is … s." (`libmcell/api/mcell4_converter.cpp:2066-2069`;
  test `pymcell4_positive/2716_load_checkpoint_refusals`, case `other_time_step`).
- **Checkpoints of the older format** (`simulation_state.py`) keep each molecule's times in seconds,
  divided by the current time step on load (`libmcell/api/mcell4_converter.cpp:1970-1981`).
  - **Not checked:** what resuming one of them does when the time step in its files was edited.
- **MCell3's engine** allowed a new time step:
  - it saves every time in seconds, so that the schedule survives the change (`src/chkpt.c:1209-1226`);
  - it recomputes release times from seconds (`src/init.c:1019-1080`).
- **To settle in the design:**
  - how iteration numbers continue: checkpoint folder names, the periods of counts and visualization
    output, `schedule_checkpoint`;
  - how the molecules' schedules are set under the new time step.

### 14.2 Resuming with changed geometry, or with geometry moved during the run

- **Who:** Python API models, and data models through them. Surface molecules sit on walls; volume
  molecules can end up on the other side of a changed wall.
- **What a checkpoint holds today:**
  - **Geometry:** as it is at the save, including vertex moves already applied. They update the API's
    vertex lists (`libmcell/api/model.cpp:965-971`).
  - **Surface molecules:** restored onto the saved wall and grid tile, so they need the same walls.
    Since step 1 the wall is saved as its geometry object and its index in the object
    (`libmcell/api/mcell4_converter.cpp:2379-2409`). Checkpoints of the older format give the wall
    index (`:1999-2009`).
  - **Not saved:** vertex moves added but not yet applied (that root's
    `COMPARISON_checkpoint_mcell3_vs_mcell4.md`, table 3).
- **MCell3's engine** placed surface molecules again by position, within a tolerance. It dropped the
  ones it couldn't place, with a warning (`src/chkpt.c:1370-1380`).
- **The first version** refuses both cases (`DESIGN_checkpoint_api.md` §2.2). Since step 1 of stage 1
  (2026-12-03):
  - `Model.load_checkpoint` refuses a checkpoint saved after vertices were moved during the run
    (`libmcell/api/model.cpp:1382-1385`; test `pymcell4_positive/2716`, case `vertices_moved`);
  - `initialize()` refuses another number of geometry objects, an object the model doesn't have, and
    another number of walls in an object (`libmcell/api/mcell4_converter.cpp:2203-2223`);
  - since step 5 (2026-12-08, decisions 1A and 3A), the setters refuse changed geometry from
    `load_checkpoint()` until `initialize()`, and `initialize()` refuses geometry changed in place
    after `load_checkpoint()` by a checksum (doc 04 §3.8). Geometry changed before
    `load_checkpoint()`, in edited checkpoint files, is refused since step 6 (2026-12-09):
    `load_checkpoint()` checks the checksums of the five Python files, `geometry.py` among them
    (doc 04 §3.8).
- **To settle in the design:**
  - where surface molecules go on a changed mesh: by position, as MCell3 did, or by region;
  - volume molecules left on the wrong side of a moved or added wall;
  - counts by region;
  - the mesh checks at initialization (doc 04 §6).

### 14.3 Resuming with changed surface classes

- **Who:** Python API models, and data models through them. Surface classes act on volume and
  surface molecules alike.
- **Decided** (the user's decision 5A of 2026-12-08, before step 5 of stage 1): a resumed model
  refuses new and changed surface classes, from `Model.load_checkpoint()` until `initialize()`:
  `Model.add_surface_class`, replacing `Model.surface_classes`, the setters of `SurfaceClass` and
  `SurfaceProperty` (so also a concentration clamp's concentration), and an edit in place, which
  `initialize()` finds by a checksum taken at `load_checkpoint()`. Later support is recorded here.
- **Why they are tied to the restored state:**
  - a surface class is a species, and its rules are numbered before the model's
    (`libmcell/api/mcell4_converter.cpp:607`, then `:783-786`). So adding a surface class, or a
    property, renumbers every rule, and the saved positions in variable-rate tables are found by rule
    number (`:2275-2280`);
  - a surface molecule's unimolecular reaction time also includes the reactions with its wall's
    surface class (`src4/rxn_utils.inl:719-722`), so restored surface molecules on a changed wall
    would keep times drawn without them;
  - a clamp's concentration goes into the clamp events at initialization
    (`libmcell/api/mcell4_converter.cpp:874`).
- **Seen (2026-12-08, `mcell` a5aa159c, before step 5):** a new surface class, also assigned to the
  box, was refused by the restore, with a message about species: "… does not match the model, it does
  not have the model's species sc" (`libmcell/api/mcell4_converter.cpp:2053-2054` at a5aa159c). Since
  step 5, `Model.add_surface_class` refuses it first (doc 04 §3.8).
- **To settle in the design:**
  - matching the saved variable-rate positions to rules by object instead of by number;
  - new reaction times for the restored surface molecules on the walls whose surface class changed;
  - clamps whose concentration changes.

---

## Appendix A. The 376 failing runs (gate `step12b2`, `mcell` `1bb0f809`)

**All are `FAILED_DIFF`, all in MCell4 sets:**
- `bngl_pymcell4`, `bngl_pymcell4_export`: 39 each;
- `bngl_data_model_pymcell4`, `bngl_data_model_pymcell4_w_bngl`: 38 each;
- `bngl_data_model_pymcell4_chkpt`, `bngl_data_model_pymcell4_w_bngl_chkpt`: 30 each;
- `mdl`, `mdl_data_model_pymcell4`, `mdl_data_model_pymcell4_w_bngl`, `data_model_converter`: 25 each;
- `pymcell4`: 17;
- `mdl_data_model_pymcell4_chkpt`, `mdl_data_model_pymcell4_w_bngl_chkpt`: 13 each;
- `data_model_pymcell4`, `data_model_pymcell4_w_bngl`: 6 each;
- `data_model`: 3;
- `data_model_pymcell4_chkpt`, `data_model_pymcell4_w_bngl_chkpt`: 2 each.

Each set's name ends in `_mcell4`. The full list is in `vertex_index_runs/step12b2.log`.

**The 87 test sources:**
- **`bngl/` (32):**
  - `0010`, `0011`, `0012`, `0014`, `0015`;
  - `0100`, `0200`, `0300`, `0320`, `0321`, `0600`;
  - `1010`, `1011`, `1020`, `1021`, `1022`, `1030`, `1040`, `1050`, `1060`, `1070`, `1075`,
    `1090`, `1110`, `1120`;
  - `1300`, `1310`, `1311`, `1320`;
  - `2050`, `2060`, `2500`.
- **`mdl/` (22):**
  - `0320`, `0321`, `0322`, `0323`, `0350`, `0435`;
  - `0500`, `0501`, `0505`;
  - `1450`, `2042`, `2500`, `2540`;
  - `2620_conc_clamp_react_it_50`, `2670_flux_clamp_react_it_50`;
  - `3012`, `4005`;
  - `4200`, `4201`, `4202`, `4210`, `4211`.
- **`pymcell4/` (13):**
  - `1250`, `1720`, `2000`, `2100`;
  - `2410`, `2420`;
  - `2500`, `2505`, `2507`;
  - `2700`, `2701`;
  - `4200`, `4220`.
- **`pymcell4_positive/`:** `1802`, `4210`.
- **`tutorial/`:** `0060`, `0070`.
- **`data_model/`:** `0200`, `0210`, `2810`.
- **`data_model_bngl/`:** `0200`.
- **`data_model_pymcell4/`:** `1600`.
- **`mcell_tests_private`:**
  - `bngl/`: `3000`, `3001`, `3005`, `3010`, `3210`, `3215`, `3220`;
  - `data_model_bngl/`: `3055`;
  - `mdl/`: `1500`, `1510`, `3050`.
