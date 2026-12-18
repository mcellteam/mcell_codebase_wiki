# MCell Core and Dependencies

> Developer reference for the MCell simulator core: the two engine generations
> (`src/` = MCell3, `src4/` = MCell4), the MCell4 main loop and core objects, and
> how the C++ engine consumes its two external dependencies (libbng, NFsim), plus the geometry
> code: the mesh checks, connectivity from vertex indices, and the in-tree geometry analysis that
> replaced VTK (§6).
>
> Companion documents (written by other agents):
> - `01_libbng.md` — internals of the BNG library (`BNG::` namespace).
> - `02_nfsim.md` / `03_nfsimCInterface.md` — internals of NFsim and its C wrapper.
> - The Python API layer (`libmcell/`, code-generated bindings) is documented separately.
>
> This document describes the dependencies **from the MCell side** — how `src4` and
> `src` *call into* them — and does not re-derive their internals.

---

## 1. Two-Engine Architecture

MCell ("Monte Carlo Cell") is a 3D spatial, particle-based reaction-diffusion
simulator. The tree contains **two generations of engine** that coexist and are
linked together:

| | **MCell3 (legacy)** | **MCell4 (current)** |
|---|---|---|
| Directory | `mcell/src/` | `mcell/src4/` |
| Language | C, compiled as C++ (`-std=gnu++17`) | Modern C++17 (the geometry `.cpp` files of §6 are C++23) |
| Driven by | MDL text files (flex/bison parser) | Python API / BNGL (via libbng) |
| Master state | `struct volume` (god-struct, `src/mcell_structs.h:1052`) | `class World` (`src4/world.h:58`) |
| Species/rxn storage | hand-rolled hash tables in `volume` | delegated to `BNG::BNGEngine` |
| Network-free rxns | NFsim (`src/*_nfsim.c`) | **not used** |
| Build artifact | the `mcell` executable | the `mcell.so` Python module (`mcell4_so`) and also the executable's run engine |

### 1.1 How they relate

The two engines are **not** independent simulators that you pick between at the
top. In the current design:

- **MCell3 is the MDL front-end.** When you run the `mcell` executable on an `.mdl`
  file, MCell3 parses it (flex/bison) and fully initializes its `struct volume`.
- **MCell4 is the execution engine.** The fully-built `volume` struct is then
  *converted* into an MCell4 `World` and the MCell4 engine runs the actual
  simulation.

The bridge between the two lives in `src4/`:

| File | Role |
|---|---|
| `src4/mcell3_world_converter.h/.cpp` | `class MCell3WorldConverter` — reads the MCell3 `volume` struct and builds an equivalent MCell4 `World` object graph (`mcell3_world_converter.h:39`). |
| `src4/mcell4_iface_for_mcell3.h/.cpp` | Thin **C-callable shim** so the legacy C code in `src/mcell.c` can hand off to the C++ MCell4 engine. Holds the single global converter `g_converter` (`mcell4_iface_for_mcell3.cpp:17`). The header only includes `mcell_structs_shared.h` so it is includable from C. |

`mcell4_iface_for_mcell3.h` exposes five functions (`mcell4_iface_for_mcell3.h:20-24`):

```c
void mcell4_check_vertex_indices(struct volume* s);                  // before MCell3's initialization (§6.2)
bool mcell4_convert_mcell3_volume(struct volume* s);                 // volume -> World
bool mcell4_run_simulation(bool dump_initial_state, bool dump_with_geometry=false);
void mcell4_convert_to_data_model(bool only_for_viz);                // World -> data_model.json
void mcell4_delete_world();
```

### 1.2 The MCell3WorldConverter pipeline

MCell4's MDL path is an MDL file run with `mcell -mcell4` (also `-mdl2datamodel4`). On it,
`main` (`src/mcell.c`) runs MCell3's parser (`:68`); then MCell4's check of every wall's vertex
indices (`mcell4_check_vertex_indices`, `:73-75`, which calls
`MCell3WorldConverter::check_vertex_indices_before_mcell3_init`, `mcell3_world_converter.cpp:528`;
§6.2); then MCell3's initialization (`src/mcell.c:83`); and then the converter (`:99`). MCell3's
engine (an MDL file run without `-mcell4`) runs the parser and the initialization, and none of
MCell4's code.

`MCell3WorldConverter::convert(volume* s)` (`mcell3_world_converter.cpp:103`) runs an
ordered pipeline that reads MCell3 structs and creates MCell4 objects:

| Step | Method | What it creates or checks |
|---|---|---|
| 0 | the `DYNAMIC_GEOMETRY` stop (`:108-112`) | stops when MCell3's parser scheduled dynamic geometry, which MCell4 doesn't support (§6.6) |
| 1 | `convert_simulation_setup` (`:213`) | fills `SimulationConfig` (units, RNG seed, partition bounds) |
| 2 | `convert_species` (`:941`) | BNG species via `World::get_all_species()` |
| 3 | `create_initial_surface_region_release_event` (`:119`) | initial surface molecule release |
| 4 | `convert_rxns` (`:1370`) | BNG reaction rules; it collects the clamps (`add_clamp`, `:1150`) |
| 5 | `add_partition` (`:126`) | the single initial `Partition` (`PARTITION_ID_INITIAL`) |
| 6 | `convert_geometry_objects` (`:561`) | first the mesh checks of every object (`check_polygonal_objects`, §6.2); then `GeometryObject`, `Wall`, `Region`, linked from each object's `MeshTable` (§6.4) |
| 7 | `convert_release_events` (`:1476`) | `ReleaseEvent`s, with their walls, areas and boxes computed by MCell4 (§6.6) |
| 8 | `convert_viz_output_events` (`:1665`) | `VizOutputEvent` |
| 9 | `convert_mol_or_rxn_count_events` (`:1875`) | `MolOrRxnCountEvent` |
| 10 | `create_clamp_events` (`:2055`) | the `ClampReleaseEvent`s, built by the function the Python API's converter uses too (§6.6) |
| 11 | `MeshUtils::check_usage` (`:143-146`) | the usage errors (§6.3) |

**What MCell4 takes from MCell3.**
- **From MCell3's parser:** on MCell4's MDL path, MCell3's parser and initialization run before the
  converter (`src/mcell.c:68`, `:83`; §8.1). The converter reads the parsed model: each object's
  walls as parsed, with one MCell4 vertex per MCell3 vertex, and the regions, reactions, releases
  and counts.
- **Computed by MCell4,** as for Python API models (§6): the mesh checks, the wall constants and
  links, the region borders, the walls, areas and boxes of releases, and the walls of clamps.
- **Still from MCell3's initialization:** the partition's placement and the random-number state
  (§6.12).
- **Where MCell3's parser or initialization stops a model** on MCell4's MDL path, MCell4 never sees
  it (§6.2). MCell4's check of the vertex indices runs before MCell3's initialization, which
  would read the vertices through them.

The converter keeps **ID-mapping tables** (`mcell3_world_converter.h:106-158`) — MCell3
species-id ↔ MCell4 species-id, `vector3*` ↔ partition vertex index, `wall*` ↔ wall
index, `region*` ↔ region index — so cross-references between the two object models
stay consistent during translation.

### 1.3 Which engine each artifact uses

- The **`mcell` executable** (`add_executable(mcell ...)`, `mcell/CMakeLists.txt:518-524`) is
  built from the MCell3 C sources + the MDL bison/flex outputs, and links the
  shared `MCell::mcell4` static engine library. Default MDL runs flow
  MCell3-parse → convert → MCell4-run.
- The **`mcell4_so` Python module** (`nanobind_add_module(mcell4_so ...)`,
  `mcell/CMakeLists.txt:497`, entry `libmcell/api/exports.cpp`, import name `mcell`) is
  the pure MCell4 path: the Python API builds an MCell4 `World` directly via
  `libmcell`, with **no** MCell3/MDL involved.
- Both link the common static engine library **`mcell4`**
  (`add_library(${PROJECT_NAME} STATIC ...)`, `src4/CMakeLists.txt:135-138`, aliased
  `MCell::mcell4`).

---

## 2. Directory Trees

### 2.1 `src4/` (MCell4 — modern C++17 engine)

```
src4/
├── world.{h,cpp}                  # central World object; init + main loop
├── partition.{h,cpp}              # spatial subdivision (partition -> subparts)
├── scheduler.{h,cpp}              # Calendar/Bucket time-ordered event queue
├── base_event.{h,cpp}             # BaseEvent abstract class + event_type_index ordering
│   ── Events ──
├── diffuse_react_event.{h,cpp}    # THE per-timestep diffusion + reaction event
├── release_event.{h,cpp}          # molecule release sites
├── clamp_release_event.{h,cpp}    # concentration clamp release
├── viz_output_event.{h,cpp}       # visualization output (CellBlender/.dat)
├── mol_or_rxn_count_event.{h,cpp} # observables (COUNT) output
├── defragmentation_event.{h,cpp}  # compact molecule arrays
├── mol_order_shuffle_event.{h,cpp}# shuffle molecule order (reproducibility)
├── sort_mols_by_subpart_event.{h,cpp}
├── rxn_class_cleanup_event.{h,cpp}, species_cleanup_event.{h,cpp}
├── run_n_iterations_end_event.h, custom_function_call_event.h
│   ── Core data ──
├── molecule.{h,cpp}               # Molecule (vol or surf, tagged union)
├── geometry.{h,cpp}               # GeometryObject, Wall, Region, Edge, Grid
├── wall.{h,cpp}, wall_overlap.{h,cpp}, region_expr.{h,cpp}, region_utils.{h,cpp}
├── grid_position.{h,cpp}          # surface grid tile geometry
├── collision_structs.{h,cpp}      # Collision result records
├── count_buffer.{h,cpp}           # buffered .dat/.gdat output, 15 significant digits (std::to_chars)
├── simulation_config.{h,cpp}      # SimulationConfig : public BNG::BNGConfig
├── simulation_stats.{h,cpp}, memory_limit_checker.{h,cpp}
│   ── Hot-path header-included code (see §3.4) ──
├── collision_utils.inl, collision_utils_subparts.inl
├── diffusion_utils.inl, exact_disk_utils.inl
├── geometry_utils.inl, wall_utils.inl, grid_utils.inl, dyn_vertex_utils.inl
├── rxn_utils.inl
│   ── Geometry (§6; the .cpp files are C++23) ──
├── predicates.{hpp,cpp}           # Shewchuk's exact orientation predicates
├── geometry_analysis.{hpp,cpp}    # mesh algorithms: volume, facing, containment, OBJ writer
├── mesh_table.{hpp,cpp}           # MeshTable: connectivity from vertex indices; the mesh checks
├── mesh_utils.{hpp,cpp}           # geometry report, usage errors, meshes of geometry objects
├── counted_volume_utils.{h,cpp}   # counted volumes, containment mapping, OBJ export
│   ── Checkpoints (§3.8; the .cpp files are C++23) ──
├── checkpoint_state.{hpp,cpp}     # simulation_state.bin: layout, writer, reader
├── checkpoint_files.{hpp,cpp}     # saving a checkpoint folder, disk syncs, the count files of a resume
├── xxh64.{hpp,cpp}                # XXH64, the checksums of a checkpoint's files
│   ── Dependency glue / export ──
├── bng_data_to_datamodel_converter.{h,cpp}, bngl_exporter.{h,cpp}
│   ── MCell3<->MCell4 bridge ──
├── mcell3_world_converter.{h,cpp}
└── mcell4_iface_for_mcell3.{h,cpp}
```

### 2.2 `src/` (MCell3 — legacy C-as-C++ engine)

```
src/
├── mcell.c                        # executable main()
├── argparse.{c,h}                 # CLI parsing into the volume struct
│   ── MDL parser (flex/bison) ──
├── mdlparse.y, mdllex.l           # MDL grammar + lexer
├── mdlparse_util.{c,h}, mdlparse_aux.h
├── dyngeom_parse.y, dyngeom_lex.l # dynamic-geometry-only MDL subset parser
│   ── Engine ──
├── init.c                         # build runnable state from parsed model
├── diffuse.c, diffuse_trimol.c, diffuse_util.{c,h}, diffuse.h  # per-timestep movement
├── react_cond.c, react_outc.c, react_outc_trimol.c, react_output.c  # reactions
├── grid_util.{c,h}, edge_util.{c,h}, wall_util.c  # geometry helpers
├── count_util.{c,h}, chkpt.{c,h}  # counting / checkpointing
│   ── Public C API helpers ──
├── mcell_init.{c,h}, mcell_run.{c,h}, mcell_reactions.{c,h}
├── mcell_objects.{c,h}, mcell_release.{c,h}, mcell_species.{c,h}
├── mcell_viz.{c,h}, mcell_react_out.{c,h}, mcell_surfclass.{c,h}
├── mcell_dyngeom.{c,h}
│   ── NFsim integration (MCell3 only) ──
├── nfsim_func.{c,h}, react_nfsim.h
├── react_trig_nfsim.c, react_outc_nfsim.c, react_util_nfsim.c
│   ── Central structs / shared ──
├── mcell_structs.h                # struct volume + all engine structs
├── mcell_structs_shared.h         # small subset shared with src4 (C++)
└── ...                            # mem_util, sym_table, vector, rng, isaac64, etc.
```

---

## 3. MCell4 Engine Core (`src4/`)

### 3.1 `World` — the central object

`class World` (`world.h:58`) owns the entire simulation state. Key members:

| Member | Type | Purpose |
|---|---|---|
| `config` | `SimulationConfig` | all configuration constants (`world.h:278`) |
| `bng_engine` | `BNG::BNGEngine` | **owns all species + reactions** (delegated to libbng, `world.h:280`) |
| `stats` | `SimulationStats` | iteration counter + counters (`world.h:282`) |
| `scheduler` | `Scheduler` | time-ordered event calendar (`world.h:287`) |
| `partitions` | `PartitionVector` | spatial partitions (`world.h:296`) |
| `count_buffers` | `CountBufferVector` | buffered observable output (`world.h:298`) |
| `rng` | `rng_state` | single RNG state for the whole simulation (`world.h:293`) |
| `callbacks` | `API::Callbacks&` | Python callback hooks (`world.h:285`) |

Two run entry points:

- **MDL mode:** `init_and_run_simulation()` (`world.cpp:732`) → `init_simulation()`, then
  `report_run_start()`, which adds "Simulation started" or "Simulation resumed from a checkpoint"
  to the run report (`world.cpp:422-434`), then `run_n_iterations(total_iterations, true)`
  (`world.cpp:736-743`). Called by the executable via `mcell4_run_simulation`.
- **Python mode:** `Model.initialize()` calls `init_simulation(start_time)` (`world.cpp:292`) once,
  and `report_run_start()` when nothing can refuse the model any more (§3.8). Then
  `run_n_iterations(num_iterations, ...)` (`world.cpp:442`) may be called repeatedly,
  finally `end_simulation()` (`world.cpp` ~`:671`). `Model.run_iterations` refuses a call that
  would end after the total that `initialize()` copied into World, and a number of iterations that
  is negative or not a number, before it changes anything (`get_iterations_to_run`,
  `libmcell/api/model.cpp:677-696`, called at `:703`; decision 2A of 2026-12-18, in stage 2 of the
  checkpoint work; test `pymcell4_positive/2742_run_iterations_refused_past_total_iterations`).
  `config.total_iterations` can't change after `initialize()` (3A), so a run names its files with
  one width; a resume with a total of another number of digits doesn't (TODO §13.27).
- **CPU time:** `end_simulation()` prints the CPU time of the whole process, user and system,
  from `getrusage(RUSAGE_SELF)` (`world.cpp:698-715`). It counts every thread, so the Python
  callbacks and a simulator coupled in the same process count too. Three lines, as MCell3's engine
  prints them (`mcell_run.c:798-818`):
  - "Initialization CPU time", from the start of the process to `start_simulation_cpu_time()`
    (`world.cpp:416-419`). `init_simulation()` calls it (`world.cpp:391`), which ends the
    initialization in MDL mode; `Model.initialize()` calls it again at its end
    (`model.cpp:577`), so a resume's `load_checkpoint()` and restore count as initialization;
  - "Simulation CPU time", from there to the end;
  - "Simulation CPU time without iteration 0", from the start of iteration 1 (`world.cpp:503-507`),
    only when the run ran iteration 1 from its start, so not on a resume from a checkpoint saved
    after it (TODO §13.15).

### 3.2 `Partition` — spatial subdivision

`class Partition` (`partition.h`) is the spatial container. The simulation volume is
divided into one or more **partitions** (an axis-aligned lattice; in MDL mode there is
typically a single initial partition `PARTITION_ID_INITIAL`). Each partition is further
divided into a 3D grid of **subparts** (subpartitions): `num_subparts ==
num_subparts_per_partition_edge^3` (`simulation_config.h:73-75`).

Subparts are the spatial-hashing unit used to find reaction partners cheaply:

- `SubpartReactantsSet` (`partition.h:44`) — per-subpart sets of molecule IDs indexed by
  species, so bimolecular collision search only looks at molecules in nearby subparts.
- `WallsInSubpart` (`partition.h:38`) — `uint_set<wall_index_t>`, the walls overlapping
  each subpart, for fast ray–wall collision.

The partition also owns the molecule array, the geometry objects (`GeometryObject`,
`Wall`, `Region`), and the surface grids. `World::get_partition_index(pos)`
(`world.h:129`) finds which partition contains a point; `add_partition()` (`world.h:141`)
appends a new lattice partition.

### 3.3 The Scheduler and the event system

The scheduler (`scheduler.h`) is a **time-ordered calendar**:

- `Calendar` (`scheduler.h:50`) holds a `std::deque<Bucket>` (`scheduler.h:47`). Each
  `Bucket` (`scheduler.h:32`) covers `BUCKET_TIME_INTERVAL == 1` internal time unit and
  holds a `std::list<BaseEvent*>` (`scheduler.h:43`). Bucketing keeps inserts/pops
  cheap while preserving floating-point time precision.
- `Scheduler::handle_next_event()` (`scheduler.cpp:393`) pops the next event, optionally
  computes its barrier-limited time step, calls `event->step()`, then either reschedules
  it (`update_event_time_for_next_scheduled_time()`) or deletes it. When `step()` raises, the
  error goes to the caller of `run_iterations`; the event no longer counts as the one being
  executed, and a checkpoint save that raised is deleted (`scheduler.cpp:416-430`; decision 6A of
  the third round of 2026-12-07).
- Events can also be scheduled **asynchronously** (`schedule_event_asynchronously`,
  `scheduler.h:150`; `scheduler.cpp:267-273`) from callbacks and other threads. Each such thread,
  and the simulation thread that takes the events, locks the queue's `std::mutex` with its own
  `std::lock_guard`; an atomic flag says without the mutex whether the queue may hold events
  (`scheduler.h:258-264`). The events are merged in before any query
  (`schedule_events_from_async_queue`, `scheduler.h:225`; `scheduler.cpp:276-311`), also right
  before `handle_next_event` pops an event (`:396`). Only checkpoint saves use this
  (`src4/world.cpp:197`).
  - An event whose time is in an iteration that has already started, or in an earlier one, gets
    the start of the first iteration that hasn't started (`scheduler.cpp:283-298`), and with
    `Config.checkpoint_at_run_iterations_end` a checkpoint save gets where a call of
    `run_iterations` starts or ends (§3.8); inserting it into a past bucket would abort (`Calendar::insert`, `scheduler.cpp:93`). An iteration has
    started once an event of it other than a checkpoint save has run:
    `last_started_iteration_time` (`scheduler.h:239-243`) is set in `handle_next_event` before the
    event runs, so that its callbacks see it (`scheduler.cpp:411-414`), and for a run's first
    iteration in `skip_events_up_to_time` (`:465`).
  - **Event groups** (`begin_event_group`, `take_event_group_members`, `end_event_group`;
    `scheduler.h:162-175`, `scheduler.cpp:352-380`): the first checkpoint save of an iteration
    takes the iteration's other saves out of the calendar (`Calendar::pop_events_at_front`,
    `scheduler.cpp:129`) and serves them (§3.8). While it runs, a save for its iteration taken from
    the queue joins it instead of the calendar (`:299-304`). When the simulation continues after the
    group, its iteration counts as started (`:375-377`), so a later request for it gets the next
    iteration. A save that raises ends its group itself, without starting the iteration (§3.8).

All events derive from `BaseEvent` (`base_event.h:63`). The abstract interface:
`step()` (the work), `update_event_time_for_next_scheduled_time()` (periodic
rescheduling via `periodicity_interval`), and the **barrier protocol**
(`is_barrier()` / `may_be_blocked_by_barrier_and_needs_set_time_step()`).

**Event ordering within a single time** is given by `type_index` constants
(`base_event.h:30-56`) — lower runs first. The deliberate holes leave room for
external events:

| `type_index` | Event | Constant |
|---|---|---|
| 0 | start-iteration checkpoint check | `EVENT_TYPE_INDEX_CALL_START_ITERATION_CHECKPOINT` |
| 200 | release | `EVENT_TYPE_INDEX_RELEASE` |
| 290 | mol/rxn count (observables) | `EVENT_TYPE_INDEX_MOL_OR_RXN_COUNT` |
| 300 | viz output | `EVENT_TYPE_INDEX_VIZ_OUTPUT` |
| 301 | simulation-end check | `EVENT_TYPE_INDEX_SIMULATION_END_CHECK` |
| 400 | rxn class cleanup | `EVENT_TYPE_INDEX_RXN_CLASS_CLEANUP` |
| 410 | species cleanup | `EVENT_TYPE_INDEX_SPECIES_CLEANUP` |
| 420 | sort mols by subpart | `EVENT_TYPE_INDEX_SORT_MOLS_BY_SUBPART` |
| 490 | clamp release | `EVENT_TYPE_INDEX_CLAMP_RELEASE` |
| **500** | **diffuse & react** (spans the whole timestep) | `EVENT_TYPE_INDEX_DIFFUSE_REACT` |
| 900 | defragmentation | `EVENT_TYPE_INDEX_DEFRAGMENTATION` |
| 910 | mol shuffle | `EVENT_TYPE_INDEX_MOL_SHUFFLE` |
| 980 | barrier | `EVENT_TYPE_INDEX_BARRIER` |
| 990 | end-iteration call | `EVENT_TYPE_INDEX_CALL_END_ITERATION` |

The critical ordering rule: **counts and viz output (290/300) run *before* diffuse&react
(500)** within an iteration, for MCell3 compatibility — observables reflect the state at
the *start* of the timestep. `DiffuseReactEvent` is the only event that "spans" a time
step; it is barrier-limited so it cannot diffuse past the next count/viz/release event.

The concrete event classes:

| Event class | File | What it does |
|---|---|---|
| `DiffuseReactEvent` | `diffuse_react_event.{h,cpp}` | the heart of the simulation (§3.5) |
| `ReleaseEvent` | `release_event.{h,cpp}` | inject molecules at release sites |
| `ClampReleaseEvent` | `clamp_release_event.{h,cpp}` | concentration-clamp surface release |
| `VizOutputEvent` | `viz_output_event.{h,cpp}` | write CellBlender/.dat viz frames |
| `MolOrRxnCountEvent` | `mol_or_rxn_count_event.{h,cpp}` | evaluate COUNT observable expressions |
| `DefragmentationEvent` | `defragmentation_event.{h,cpp}` | compact molecule storage |
| `MolOrderShuffleEvent` | `mol_order_shuffle_event.{h,cpp}` | randomize molecule iteration order |
| `SortMolsBySubpartEvent` | `sort_mols_by_subpart_event.{h,cpp}` | cache locality optimization |
| `RxnClassCleanupEvent` / `SpeciesCleanupEvent` | `rxn_class_cleanup_event.*` / `species_cleanup_event.*` | reclaim unused BNG rxn classes/species (network-free growth control) |
| `RunNIterationsEndEvent` | `run_n_iterations_end_event.h` | marker/barrier ending a `run_n_iterations` call |
| `CustomFunctionCallEvent` | `custom_function_call_event.h` | Python callback at a scheduled time |

**The first time of a periodic event** (defragmentation, the two cleanups, the molecule-order
shuffle, the sort) comes from `get_event_start_time` (`world.cpp:161-176`; called at `:340`, `:347`,
`:354`, `:361`, `:373`):
- **A run from iteration 0** has the first one after one period.
- **A run resumed at iteration i** has one at i when i is a multiple of the period, and otherwise
  at the next multiple. The run that saved the checkpoint saved it at the start of iteration i,
  before that iteration's periodic events ran (§3.8).
- Until 2026-12-03 every run had its first one a full period after its start, so a resume at a
  multiple of the period skipped one.

### 3.4 `Molecule`, geometry, `SimulationConfig`

- **`Molecule`** (`molecule.h:52`) is a single struct for both kinds of particle. A
  `molecule_flag_t` (`molecule.h:30`) bit distinguishes volume vs surface; `is_vol()`
  / `is_surf()` (`molecule.h:212/220`) gate access to a tagged union (`molecule.h:146/159`)
  holding either a 3D position (volume mol) or a wall+grid-tile location (surface mol).
- **Geometry** (`geometry.h`): `GeometryObject` (a mesh), `Wall` (a triangle),
  `Region` (a named subset of walls), `Edge`, `Grid` (surface tessellation). Region set
  logic is expressed by `RegionExpr` (`region_expr.h`).
- **`SimulationConfig`** (`simulation_config.h:32`) — `class SimulationConfig : public
  BNG::BNGConfig`. It *inherits* libbng's configuration and adds MCell-specific spatial
  parameters: partition/subpart geometry, radial diffusion-step lookup tables
  (`radial_2d_step`/`radial_3d_step`, `simulation_config.h:81-82`), cleanup
  periodicities, memory limit, etc. `init()` (`simulation_config.h:118`) chains to
  `BNGConfig::init()` then builds the subpart edge length and radial step tables.

### 3.5 The simulation main loop

`World::run_n_iterations()` (`world.cpp:442`) is the loop:

```
do {
  check_checkpointing_signal();                       // world.cpp:457
  double time = scheduler.get_next_event_time();      // world.cpp:471
  current_iteration = time_to_iteration(time);        // world.cpp:474
  if (current_iteration >= first + num_iterations) break;
  ... periodic count-buffer flush / progress report ...
  EventExecutionInfo info = scheduler.handle_next_event();  // world.cpp:507  <-- runs one event
  ... report progress ...
  if ((terminate && info.type_index == SIMULATION_END_CHECK) || info.return_from_run_iterations) break;  // world.cpp:541-546
} while (true);
```

The second exit is a checkpoint save that doesn't continue the run (`world.cpp:191`).

So the loop is purely **event-driven**: it does not itself "do" diffusion. It just keeps
pulling the next-earliest event off the scheduler and calling `step()`. An "iteration" is
one internal time unit; within it the ordered events fire (release → count → viz →
end-check → ... → diffuse&react → cleanup).

**Inside `DiffuseReactEvent::step()`** (`diffuse_react_event.cpp`, ~114 KB — the largest
file in `src4`) the actual physics happens for that timestep:

1. **Diffusion** — each molecule gets a Brownian displacement (3D for volume mols, 2D
   along the surface for surface mols), sampled from the radial step lookup tables.
2. **Ray tracing** — the displacement is traced through subparts and against walls,
   handling subpart crossings, wall reflection/transparency/absorption, and periodic
   boundaries.
3. **Reaction** — along the path, candidate bimolecular partners are gathered from the
   nearby `SubpartReactantsSet`, the reaction probability is computed (exact-disk
   method), and reactions fire; unimolecular reactions are scheduled by lifetime.
   New molecules created mid-timestep are handled via `DiffuseAction`
   (`diffuse_react_event.h:72`) with their remaining timestep.

### 3.6 The `.inl` files (header-included hot-path code)

The diffusion/reaction inner loops are split into `.inl` files that are
`#include`d *directly into* the `.cpp` translation units that need them (not compiled
separately). This lets the compiler **inline** these hot functions across what would
otherwise be a translation-unit boundary, with no link-time call overhead — important
because these run millions of times per simulation.

| `.inl` file | Contents | Included by (examples) |
|---|---|---|
| `collision_utils.inl` (56 KB) | molecule/wall/subpart collision detection | `diffuse_react_event.cpp:41`, `geometry.cpp:30`, `partition.cpp:22`, `wall.cpp:30`, `release_event.cpp:31` |
| `collision_utils_subparts.inl` | subpart-crossing collision helpers | (via collision_utils) |
| `diffusion_utils.inl` | Brownian step sampling, displacement | `diffuse_react_event.cpp:43` |
| `exact_disk_utils.inl` (35 KB) | exact-disk bimolecular reaction probability | `diffuse_react_event.cpp:42` |
| `geometry_utils.inl` | wall bounding boxes, point/wall geometry | many (`geometry.cpp:29`, `release_event.cpp:30`, `viz_output_event.cpp:36`, ...) |
| `grid_utils.inl` (77 KB) | surface-grid tile lookups / neighbor walks | `diffuse_react_event.cpp:45`, `grid_position.cpp:18`, `release_event.cpp:32` |
| `wall_utils.inl` | wall neighbor / surface-mol helpers | `diffuse_react_event.cpp:46`, `partition.cpp:23`, `region_utils.cpp:21` |
| `rxn_utils.inl` | reaction-class lookup / outcome helpers | `diffuse_react_event.cpp:44`, `region_utils.cpp:20` |
| `dyn_vertex_utils.inl` | dynamic-geometry vertex moves | `partition.cpp:21` |

The `.h` companions (`collision_utils.h`? no — note these are `.inl` with matching
small `geometry_utils.h`, `wall_utils.h` declaring the namespaced free functions)
declare the function signatures; the `.inl` carries the bodies.

### 3.7 Known issues of the engine

The known issues of the geometry code are in §6.12. These concern the engine as a whole; each was
found during the vertex-index project (doc 08) and predates it.

- **Barriers change trajectories** (by design).
  - **What's a barrier** (`is_barrier`): counts (`mol_or_rxn_count_event.h:208`), visualization
    output (`viz_output_event.h:45`), releases (`release_event.h:142`), and the end of each
    `run_iterations` call (`run_n_iterations_end_event.h:38-40`).
  - **How a jump ends:** the scheduler asks only when the next barrier is, whatever its kind
    (`Calendar::get_time_up_to_next_barrier`, `scheduler.cpp:228`). A volume or surface
    molecule's jump ends there (`diffuse_react_event.cpp:172`).
    - So only the set of barrier times matters: an output at times that already have a barrier
      changes nothing.
    - Turning visualization off is no remedy: it removes barriers, and so changes results.
  - **Which molecules change:** on MCell4, only volume and surface molecules whose step would
    cross the barrier: those that start off the iteration grid (reaction products, clamp
    molecules) or have a time step longer than one iteration. MCell4 always takes single steps,
    since its multi-step diffusion is switched off (`ENABLE_SAFE_DIFFUSION_STEP` commented out,
    `diffusion_utils.inl:40`).
  - **MCell3's engine has other barriers:** the next release, volume output and visualization
    output (`src/mcell_run.c:541-555`). Counts are no barrier there.
    - Every volume and surface molecule's step ends at the barrier.
    - A volume molecule may also take several time steps in one jump when the barrier is more
      than two time steps away (`safe_diffusion_step`, `src/diffuse.c:5062-5067`).
    - So on MCell3, fewer visualization frames change trajectories even when counts run every
      iteration.
  - **Clamps:** a clamp's volume molecules start at the half step
    (`clamp_release_event.cpp:230`). With a barrier every iteration their first jump is cut to
    half a step, and the clamp's concentration comes out lower.
    - In test `pymcell4_positive/1700` with its left clamp at 1e-4 M, bins 0-3 of the five lie
      2.5-5% below the linear profile between the clamps with a barrier every iteration, and
      within 2% of it with barriers every 1,000 iterations.
    - Planned: find which timing the clamp's emission rate assumes, and compare with MCell3,
      before changing anything.
- **The order within an iteration.**
  - **New volume molecules** diffuse after the existing ones, in the order they were made
    (`diffuse_react_event.cpp:76-122`). This covers clamps, releases and reaction products. So when
    the volume molecules of two clamps compete in the same time step for the same partners, the
    clamp that runs first gets the first chance every time step.
  - **The clamps' order:** clamps run by surface class name, then molecule name, then side (§6.6).
  - **The molecule-order shuffle** of volume and surface molecules
    (`Partition::shuffle_schedulable_molecule_ids`, `partition.cpp:946`, every 10,000 iterations
    by default) picks each swap partner from 0..n−2 (`(n-1) * rand`, `:959`) instead of 0..i.
    - So its orders aren't equally likely: two molecules are always swapped, and the last molecule
      never stays last.
  - **`randomize_vector`** (`partition.cpp:141`), which orders vertex moves (`:174`, `:211`), has
    the same loop.
    - It returns on fewer than two items (`:143-147`), since 2026-12-03. Before, an empty list made
      `n-1` wrap around (unsigned), and the loop read far out of bounds: `Model.apply_vertex_moves()`
      with no moves added, and the default `randomize_order=True`
      (`libmcell/definition/model.yaml:246`), ended Python with a segmentation fault. Test
      `pymcell4_positive/1535_apply_vertex_moves_none_queued`.
  - Planned:
    - at each iteration, a seeded shuffle of the clamps from `world->rng`, MCell's own loop, the
      sorted order as the start, no draw with fewer than two clamps;
    - both shuffle loops picking from 0..i (`randomize_vector` already returns on fewer than two
      items);
    - a review of the order of new volume molecules.

    Every MCell4 model with two or more acting clamps, 10,000 or more iterations, or randomized
    vertex moves then gets new results.
- **A clamp's volume molecule can leave a watertight box.**
  - **Seen in** test `pymcell4_positive/1700` with its left clamp at 1e-4 M and visualization every
    1,000 iterations: 3 of 480 runs stop with "Molecule … escaped the simulation area".
  - **Reproducible:** seed 32 gives the same molecule at the same position every time. The build
    from before the project gives the identical escape.
  - **The mechanism isn't known.**
    - A clamp's first jump has a part along the wall's plane (`pick_clamped_displacement`,
      `diffusion_utils.inl:336`).
    - So a clamp's volume molecule released near an edge of the clamped face is carried toward the
      adjacent face at once.
  - **MCell3's engine** allows unlimited space, so a leak there would go unreported.
  - Planned: find where and how it leaves the box, then fix it.

### 3.8 Checkpoints of Python API models (`simulation_state.bin`)

Python API models, and data models through them, save and resume checkpoints this way since
2026-12-03 (step 1 of stage 1 in the build root's `PLAN_coupled_checkpoint.md`). MDL files are
different: MCell3's engine checkpoints through `src/chkpt.c`, and MCell4's MDL path can't checkpoint
(`TODO_open_issues.md` §12). The user's description is the page
`mcell/libmcell/documentation/features/checkpoint_and_resume.rst` (2026-12-16, `mcell` 6c1d8b96),
listed in `features/features.rst`.

- **A checkpoint** is a folder, `checkpoints/seed_<SEED>/it_<ITERATION>` by default
  (`Model.schedule_checkpoint`, `Model.save_checkpoint`).
  - **The definitions:** `subsystem.py`, `geometry.py`, `instantiation.py`, `observables.py` and
    `model.py` (`PythonExporter::save_checkpoint`, `libmcell/api/python_exporter.cpp:57-87`).
    - A species is written by its name, as a declaration that the resumed model parses; one made
      from `elementary_molecules` without a name is written under its BNGL string; its
      `compartment_name` is written when it is set (`Species::export_to_python`,
      `libmcell/api/species.cpp:50-95`; since the end of stage 1, 2026-12-14, TODO §13.17).
  - **The state:** `simulation_state.bin`, written last because it holds the checksums of the five
    Python files (`:84-86`).
  - **The folder gets its name only when it is complete** (since step 3 of stage 1, 2026-12-07,
    decisions 1A and 9B; `save_checkpoint_folder`, `src4/checkpoint_files.cpp:238-290`):
    1. `.tmp_<name>` and `.old_<name>` next to the folder, left by a save that crashed or that
       could not delete `.old_<name>`, are deleted;
    2. the files are written into `.tmp_<name>`, so the save's "Generating file" lines name it;
    3. each file, and the folder, is written to the disk (`fsync`; `sync_tree`, `:129-147`);
    4. an existing folder of that name is renamed to `.old_<name>`, `.tmp_<name>` gets the name, and
       their parent folder is synced;
    5. `.old_<name>` is deleted. When it cannot be, the save is done all the same: a warning says so
       and that the next save into the folder deletes it first, and fails if it still cannot
       (`:280-289`; decision 4A of the third round of 2026-12-07; in `save_checkpoint`'s
       documentation since decision 1A of the fourth round,
       `libmcell/definition/model.yaml:524-526`). The rename of step 4 changes only the parent
       folder, while the delete needs write permission on `.old_<name>` itself: a write-protected
       checkpoint in a writable parent is moved but not deleted. On NFS, a file that a process of
       the same machine holds open is renamed to `.nfs<number>` until it is closed, so the folder
       isn't empty; MCell's own `CheckpointStateReader` holds `simulation_state.bin` open from
       `load_checkpoint()` to the end of `initialize()` (`libmcell/api/model.cpp:540`). Runs of
       2026-12-07 reproduced both cases.

    So a crash of the process or of the machine leaves under the name the previous checkpoint or
    the new one, complete. `run_utils.get_last_checkpoint_dir` takes only folders whose names start
    with `it_` (`libmcell/api/run_utils.cpp:47`), never a temporary one. Then the save prints
    "Saved checkpoint in iteration <N> into <folder>" (`save_checkpoint_into`,
    `libmcell/api/checkpoint_signals.cpp:225-242`).
  - **What a save may replace** (decision 7A): the default folder always; a `custom_dir` only when
    it is empty or holds an MCell checkpoint (`simulation_state.bin`, or the older format's
    `simulation_state.py`) and isn't, and doesn't contain, the current working directory
    (`get_checkpoint_folder_state`, `checkpoint_files.cpp:191-235`). Otherwise
    `check_checkpoint_custom_dir` (`checkpoint_signals.cpp:178-192`) raises `RuntimeError`: at the
    call of `Model.save_checkpoint` or `Model.schedule_checkpoint` (`libmcell/api/model.cpp:1217-1219`,
    `:1283-1285`), and again at the save (`checkpoint_signals.cpp:228-231`), where the folders of
    all requests for the iteration are checked before any of them is saved (`:363-368`).
  - **The count files at a save:** `World::flush_and_sync_buffers` (`src4/world.cpp:640-649`)
    writes the rows that the count buffers hold into their files and syncs each file: once for all
    checkpoints of an iteration (`checkpoint_signals.cpp:289-291`), and before an immediate
    `Model.save_checkpoint` (`model.cpp:1246`). After `end_simulation` closed the files it only syncs
    them, since flushing a closed buffer opens its file again, and a file not opened for appending
    would be emptied. The state file then records each count file's size, 0 for a file that doesn't
    exist (`python_exporter.cpp:371-373`).
- **The state file's layout** (`src4/checkpoint_state.hpp:15-48`):
  - a header: the magic `MCELLCKP`, the format version (3, `:63-66`; version 2, of step 3, added the
    sizes of the count files, version 3, of step 6, the number of checkpoint functions and the
    checkpoint requests not saved yet), a byte-order mark, and MCell's version;
  - the run: iteration, time, time step, length unit, seed;
  - both random generators: `World::rng` and the partition's `aux_rng`, which the molecule-order
    shuffle draws from;
  - the next molecule ID, and the order in which molecules are simulated
    (`schedulable_molecule_ids`), which may still list defunct molecules;
  - the pairs of surface molecules that `Model.pair_molecules` made, each pair twice, as the
    partition's map holds them (`CheckpointState::paired_molecules`, `checkpoint_state.hpp:188-191`;
    `Partition::paired_molecules`, `src4/partition.h:1215`);
  - tables: the species with their IDs and flags, and the next species ID
    (`checkpoint_state.hpp:89-102`); the geometry objects, by name and number of walls; the counted
    volumes, each as the set of geometry objects that contain it; the positions in variable-rate
    tables; the counts, with the reaction totals and the sizes of their files (`CheckpointCount`,
    `checkpoint_state.hpp:121-135`);
  - whether vertices were moved during the run, and the numbers of registered reaction, wall-hit and
    checkpoint functions (`libmcell/api/callbacks.h:172-186`, `:193-197`;
    `CheckpointState::num_rxn_callbacks` and the next two, `checkpoint_state.hpp:211-219`), since a
    checkpoint can't save Python functions;
  - the checkpoint requests not saved yet, in the order of the scheduler's calendar
    (`CheckpointPendingRequest`, `checkpoint_state.hpp:137-154`): each one's iteration, the
    iteration it asked for, its trigger, `continue_simulation`, and its custom folder, if any;
  - the size and XXH64 hash of each of the five Python files;
  - every molecule of the partition, volume and surface molecules and defunct ones, as fixed records
    of 84 bytes (`CheckpointMolecule`, `checkpoint_state.hpp:231-263`; `checkpoint_state.cpp:37`);
  - a trailer: the XXH64 hash of all bytes before it.
- **Values are exact:** doubles bit for bit as they are in memory, times in iterations, positions in
  internal length units, in the byte order of the platform that saved them.
- **The writer and the reader:** `CheckpointStateWriter` (`checkpoint_state.hpp:266-287`) and
  `CheckpointStateReader` (`:290-322`).
  - The reader refuses a file that isn't a state file, another byte order, another format version
    (step 1's version 1 too), and a length that doesn't match the number of molecules
    (`checkpoint_state.cpp:351-489`).
  - It reads the tables at once and the molecules in parts (`read_molecules`, `checkpoint_state.hpp:312-314`). The
    restore reads 65,536 at a time (`libmcell/api/mcell4_converter.cpp:2304`). So resuming 1,000,000
    volume molecules needs about the memory of the run that saved them (test
    `checkpoint_memory/0010_resume_1M_vol_mols`).
  - `check_trailer` (`checkpoint_state.hpp:298-300`, `checkpoint_state.cpp:492-519`) reads the
    whole file again and refuses it when the hash of its bytes before the trailer isn't the one in
    the trailer: "Checkpoint file ... is damaged, its contents do not match the checksum saved with
    it." `Model.load_checkpoint` calls it (since step 6, decision 7A of 2026-12-09; below).
- **XXH64** is in-tree: the streaming `Xxh64` and the one-shot `xxh64` (`src4/xxh64.hpp:30-50`), in the
  library `mcell_xxh64` (§6.10). `xxh64_test` checks it against xxHash's published test vectors
  (test set `xxh64` of `mcell_tests/test_configs/external.toml`).
- **When a checkpoint is saved** (since step 2 of stage 1, 2026-12-04; the rules are in
  `schedule_checkpoint`'s documentation, `libmcell/definition/model.yaml:540-664`):
  - `Model.schedule_checkpoint(N)` (`libmcell/api/model.cpp:1255-1293`) queues a
    `CustomFunctionCallEvent` that calls `save_checkpoint_func` at the start of iteration N, through
    the scheduler's queue for other threads (`World::schedule_checkpoint_event`,
    `src4/world.cpp:201-220`, and `schedule_checkpoint_event_at_time`, `:181-198`). N = 0, and the
    signals (`check_checkpointing_signal`, `:236-289`), ask for the current iteration + 1, read when
    the request is made (`:208-213`); with `Config.checkpoint_at_run_iterations_end`, for the
    simulation's start time, which has passed, so that the scheduler chooses the iteration when it
    takes the request up (`:214-218`; below).
  - A request whose iteration has already started when the loop takes it, from a callback or from
    another thread, is saved at the start of the first iteration that hasn't started (§3.3), under
    that iteration's number. The save then warns (`libmcell/api/checkpoint_signals.cpp:318-325`) if
    the request named its iteration: the context holds the iteration asked for, 0 for N = 0, the
    signals and `save_checkpoint()` (`CheckpointSaveEventContext::requested_iteration`,
    `checkpoint_signals.h:35-38`).
  - **The requests for one iteration are saved together** at its start (decision 1A of the fifth
    round of 2026-12-04; `save_checkpoint_func`, `checkpoint_signals.cpp:250-384`). The first save
    event of the iteration begins an event group (§3.3) and takes the iteration's other requests:
    those in the calendar and those taken from the queue while it saves. It saves each folder once,
    in the order of the requests; the same folder written another way (relative, absolute, `./`, a
    trailing separator) gives the same key (`get_checkpoint_folder_key`, `:162-175`). When requests
    for one folder disagree on `continue_simulation`, it warns (`:352-361`). The simulation stops
    after all the saves if any request asked it to (`:379-383`). So no request for the iteration is
    saved with these checkpoints as one not saved yet. While they are saved, the
    iteration hasn't started (§3.3, `end_event_group`), so another thread's request for it, or its
    `save_checkpoint()`, joins them, while N = 0 asks for the next iteration (in the documentation
    since decision 3B of the sixth round, `model.yaml:629-631`). A save that raises an error ends
    the requests of the iteration not saved yet and the group (`EndGroupOnError`, `checkpoint_signals.cpp:269-287`), and
    `handle_next_event` drops its event (§3.3): `run_iterations` raises the error at the start of
    the iteration, and a script that catches it can call `run_iterations` again, which runs the
    iteration from its start (decision 6A of the third round of 2026-12-07; in the documentation
    since decision 1A of the fourth round, `model.yaml:572-575`). Before, the group stayed open and
    the next scheduled save aborted the process (`scheduler.cpp:353`).
  - `Model.save_checkpoint()` saves at once between calls of `run_iterations`. During an iteration,
    from a callback or another thread, and from another thread while a checkpoint function runs
    (below), it queues a save that continues the simulation, at the start of the first iteration
    that hasn't started (`model.cpp:1222-1231`;
    `World::schedule_checkpoint_event_at_next_iteration_start`, `world.cpp:223-227`).
    "During an iteration" is `Model::iterations_running` (`model.h:326-329`), which `run_iterations`
    sets before it releases the GIL and clears after it holds it again (`model.cpp:709-715`). A thread
    holds the GIL while it calls `save_checkpoint`, so it can't see the flag false while
    `run_iterations` runs.
  - **With `Config.checkpoint_at_run_iterations_end`** (stage 2, L3b, 2026-12-18; the rules are in
    its documentation, `libmcell/definition/simulation_setup.yaml:245-267`, and in
    `schedule_checkpoint`'s, `model.yaml:587-591`, `:619-624`, `:632-637`): for a model coupled to
    another simulator, which exchanges data with MCell between calls of `run_iterations`, the
    checkpoints whose iteration MCell chooses are saved where a call ends, an exchange point. These
    are N = 0, the signals, `save_checkpoint()` during an iteration, and a request whose iteration
    had started.
    - Each call of `run_n_iterations` gives the scheduler the iterations where it starts and ends
      (`begin_run_iterations`, `src4/world.cpp:451-455`), and a guard gives it the one where the
      call returned, also when an error leaves the call (`end_run_iterations`, `:456-464`;
      `scheduler.cpp:340-349`).
    - These requests ask for a time that has passed, so `schedule_events_from_async_queue` moves
      them (`scheduler.cpp:289-296`) to `get_first_open_run_iterations_time` (`:314-337`): before a
      call starts, and between calls, the iteration where it starts or the last one returned, which
      the next call saves first; during a call, its end, which the next call saves before anything
      else, or `end_simulation()`; between calls after an error left the last call in the middle of
      an iteration, the first iteration that hasn't started (TODO §13.26). While a call saves the
      checkpoints of its first iteration, that iteration isn't open for a request taken up
      meanwhile, which goes to the call's end (`:315-321`).
    - A request for a later iteration, and `save_checkpoint()` between calls, save as without the
      switch.
    - World's copy (`src4/simulation_config.h:110-112`) is set by `initialize()`
      (`libmcell/api/mcell4_converter.cpp:420`) and goes to the scheduler (`src4/world.cpp:322`).
      The generated setter refuses the value after `initialize()`, and a checkpoint's `model.py`
      sets it when it is True (`libmcell/generated/gen_config.cpp:403-404`).
    - Tests `pymcell4_positive/2740_checkpoint_at_run_iterations_end` and
      `pymcell4_positive/2741_resume_exact_hybrid_clock_exchange_every_10`.
- **The checkpoint function** (since step 4 of stage 1, 2026-12-07, decisions 1A–8B; the rules are in
  the documentation of `Model.register_checkpoint_callback`, `libmcell/definition/model.yaml:389-431`,
  of `CheckpointInfo`, `callbacks.yaml:3-45`, and of `CheckpointTrigger`, `constants.yaml:325-348`):
  - `Model.register_checkpoint_callback(function, context)` (`libmcell/api/model.cpp:1125-1131`) appends
    to `Callbacks::checkpoint_callbacks` (`libmcell/api/callbacks.h:227`, `callbacks.cpp:189-194`),
    also before `initialize()`, since no ids are involved. Each call adds an entry, also for a
    function registered before.
  - **When:** for each folder saved, `save_checkpoint_into` (`checkpoint_signals.cpp:225-242`) calls
    the functions in step 2 of the folder save, after `PythonExporter` has written MCell's files into
    `.tmp_<name>`. Step 3 syncs their files with MCell's, so they belong to the same complete
    checkpoint.
  - **`CheckpointInfo`** (`libmcell/api/checkpoint_info.h`), filled by `do_checkpoint_callbacks`
    (`checkpoint_signals.cpp:197-222`): `dir`, the temporary folder; `iteration`; `time`, the
    iteration times the time step, as the state file computes it; `continue_simulation` of this
    folder (decision 2A); and `triggers`, one per request that the save serves, in the order the
    simulation took them up (decision 1A).
    - Each request's context holds its trigger (`CheckpointSaveEventContext::trigger`,
      `checkpoint_signals.h:43-45`), set by `create_checkpoint_save_event_context`
      (`model.cpp:1188-1206`) and by `World::check_checkpointing_signal` (`src4/world.cpp:242-244`,
      `:251`, `:256`, `:261`, `:282`).
    - `save_checkpoint_func` collects the triggers per folder (`checkpoint_signals.cpp:341`) and
      passes them, with `!folder.stops`, to the save (`:372-373`). An immediate
      `Model.save_checkpoint()` passes `[SAVE_CHECKPOINT]` and True (`model.cpp:1247-1249`).
  - **The calls:** `Callbacks::do_checkpoint_callbacks` (`callbacks.cpp:197-230`) takes the GIL.
    `run_iterations` has released it for the scheduled saves (`model.cpp:719`), while
    `save_checkpoint` between calls and `end_simulation` hold it already (nanobind's
    `gil_scoped_acquire` is `PyGILState_Ensure`). It returns when no function is registered, so a run
    without one calls no Python code. Otherwise it copies the list and calls the copy in order, so a
    function registered by a function is called from the next folder saved on (decision 5A). While
    they run, `running_checkpoint_callbacks` holds their thread and iteration (`callbacks.h:229-234`,
    read through `:205-223`).
  - **Refused while a function runs** (decisions 5A and 6A), each with a `RuntimeError`:
    `run_iterations` and `end_simulation` from any thread
    (`Model::error_if_checkpoint_callback_running`, `model.h:211-218`, called at `model.cpp:700` and
    `:729`); from the function's thread, `save_checkpoint` (`:1213-1216`) and `schedule_checkpoint` for
    the iteration being saved (`:1273-1281`). Another thread's `save_checkpoint()` is queued, as during
    an iteration (`:1222-1231`): during the scheduled saves of iteration N, which hasn't started
    (§3.3), it joins N's saves; during an immediate save, it is saved when the next
    `run_iterations` starts (test `nutmeg4_pymcell4/2791`).
  - **An error** (decision 4A): `do_checkpoint_callbacks` prints a warning and lets the exception
    pass unchanged (`checkpoint_signals.cpp:210-221`). The folder keeps its temporary name, which a
    resume ignores and the next save into the folder deletes (step 1 of the folder save), and the
    error takes the path of the other errors of a save: the iteration's requests not saved yet are
    dropped (`EndGroupOnError`), and `run_iterations`, `save_checkpoint` or `end_simulation` raises
    it.
  - **A resume registers its functions again:** a checkpoint can't save them. Since step 6 the state
    file counts the checkpoint functions too, and MCell warns when a resumed model has fewer of a
    kind than the model that saved it (below, "The resume").
  - **The enum's C++ names:** `SIGUSR1`, `SIGUSR2` and `SIGALRM` are macros of `<signal.h>`, so these
    values of `CheckpointTrigger` are `SIGUSR1_`, `SIGUSR2_` and `SIGALRM_` in C++ (doc 05 §1.5);
    Python keeps the names.
  - **Tests:** `pymcell4_positive/2730` (each trigger, several triggers for one folder,
    `continue_simulation` per folder, a registration from a function, the functions' files in the
    final folders), `2731` (an exact resume whose reaction-callback context a function saved),
    `nutmeg4_pymcell4/2791` (the refusals and their messages, another thread's saves) and `2792`
    (the warning, also from `end_simulation`; the `.tmp_` folder kept and deleted by the next save).
- **The save** (`PythonExporter::write_simulation_state`, `python_exporter.cpp:279-467`) runs at the
  start of an iteration: the checkpoint event has `type_index` 0 (§3.3).
  - **Reaction totals** are saved for counts of a single reaction term, without the count's multiplier
    (`MolOrRxnCountEvent::get_single_count_value_without_multiplier`,
    `src4/mol_or_rxn_count_event.cpp:731-738`). A count whose expression has reaction terms among
    others can't be saved (`export_observables`, `python_exporter.cpp:145-167`).
  - **The exported `Config`** leaves out what a resume sets: `initial_iteration`, `initial_time`,
    `initial_rng_state` and `append_to_count_output_data` (`:208-219`). So a resumed run saves the
    same `model.py` as the run that wasn't interrupted.
  - **The checkpoint's `model.py`** sets `append_to_count_output_data` (`:246-251`) and ends with
    one `# ---- resume simulation ----` section (`:253-257`), the code of
    `get_checkpoint_resume_code()` (`python_export_constants.cpp:96-154`): it loads the checkpoint
    from its own folder and resumes through the model's `customization.py` (since step 6 of stage 1,
    2026-12-09; "The resume", below).
  - **The requests not saved yet** go into the state file, no longer into `model.py` as
    `schedule_checkpoint` calls (decision 2A of 2026-12-09). The save takes them from the
    scheduler's calendar (`python_exporter.cpp:390-414`), after `get_all_events_with_type_index` has
    moved the requests that other threads queued into it (`src4/scheduler.h:203-208`). A request for
    the iteration being saved is gone from the calendar by then, as `save_checkpoint_func` took it
    (above).
- **The load:** `Model.load_checkpoint(dir)` (`libmcell/api/model.cpp:1352-1403`), before
  `initialize()`.
  - It refuses a call after `initialize()`, a second call, a folder without `simulation_state.bin`
    (pointing to the checkpoint's own `model.py` when the folder has the older format's
    `simulation_state.py`), and a checkpoint saved after vertices were moved during the run.
  - It reads the header and the tables. Since step 6 (decisions 7A and 8A of 2026-12-09) it then
    checks the trailer (`check_trailer`, above) and the sizes and checksums of the five Python files
    (`model.cpp:1377-1380`). `check_checkpoint_python_files` (`:1317-1349`) refuses a changed or
    missing file, naming all of them, sorted, a missing one with "(missing)": "Checkpoint ... was
    modified after it was saved, changed files: .... A modified checkpoint cannot be resumed, undo
    the edits. Any change to the resumed model must be made in customization.py, through
    custom_resume_and_run."
    - Through the checkpoint's own `model.py`, an edited file has run its code before the check,
      and a missing module stops that `model.py` at its imports with Python's
      `ModuleNotFoundError`, before `load_checkpoint`; "(missing)" reaches only a script that calls
      `load_checkpoint` itself (test `pymcell4_positive/2716`).
  - It sets `config.initial_iteration` and `config.initial_time`, keeps the folder as it was given
    (`Model::checkpoint_dir`, `libmcell/api/model.h:271-272`), for the messages of `initialize()`,
    and keeps the saved numbers of callbacks for the warning of "The resume" (`model.cpp:1394-1397`).
  - Since the end of stage 1 (2026-12-14, TODO §13.18) it then points each species' molecule type
    that has no values set at the list's molecule type of that name when that one has values
    (`Subsystem::link_species_to_listed_elementary_molecule_types`,
    `libmcell/api/subsystem.cpp:171-194`, called at `model.cpp:1399-1400`): the half of
    `initialize()`'s rule by name that keeps the list's type whole (`subsystem.cpp:138-145`). A
    checkpoint writes its species by name, and the parse of a name gives molecule types without
    values, so a value set through `model.find_species('a').elementary_molecules[0].elementary_molecule_type`
    before `initialize()` is set on the list's type, as one set through
    `find_elementary_molecule_type` is (test `pymcell4_positive/2738`).
  - Since step 5 of stage 1 (2026-12-08) it then records the model as it finds it
    (`record_model_at_load_checkpoint`, `model.cpp:1560-1582`; `Model::CheckpointModelRecord`,
    `model.h:291-315`) and marks the objects that a resumed model keeps
    (`mark_objects_kept_from_checkpoint`, `model.cpp:1585-1680`); see the next item.
  - `initialize()` refuses changes to those two values, and the older format's
    `Model.checkpointed_molecules` or `Config.initial_rng_state` together with a loaded checkpoint
    (`model.cpp:478-490`).
  - After `World::init_simulation`, `MCell4Converter::convert_after_init` restores the state, then
    applies the changes made before `initialize()` (`model.cpp:536`;
    `mcell4_converter.cpp:1905-1920`). Then `initialize()` makes again the checkpoint requests not
    saved yet (`model.cpp:537-539`; `schedule_checkpoint_requests_not_saved_yet`, `:1296-1314`;
    `World::schedule_checkpoint_event_not_saved_yet`, `src4/world.cpp:230-233`), on every resume, a
    default folder named for the resumed run's seed, and closes the file (`model.cpp:540`).
- **The resume** (since step 6 of stage 1, 2026-12-09, decisions 1A–6A of that day; DESIGN §8.3).
  The checkpoint's own `model.py` does it all, imported by the model's `model.py` as module `model`
  (`get_resume_from_checkpoint_code`, `python_export_constants.cpp:54-85`, unchanged) or run as a
  script from the model's folder. The documentation says so since decision 14A:
  `load_checkpoint`'s (`libmcell/definition/model.yaml:677-687`, `:738-741`),
  `schedule_checkpoint`'s (`:577-585`) and `CheckpointTrigger`'s (`constants.yaml:326-329`).
  Under `if __name__ != '__mp_main__':` it calls `load_checkpoint` and then takes the model's
  `customization`:
  - imported, the module that the importing `model.py` imported (`sys.modules`); run, the
    `customization.py` of the folder it is run from, imported after the checkpoint's own modules.
    The current folder then goes back at the end of `sys.path`, so that the hooks, and processes
    they start with `spawn`, can import the model's modules: the worker of test
    `data_model_pymcell4/0840` imports `customization` through it.
  - `custom_config` isn't run, with a warning on stderr (5A); the checkpoint's files hold its changes.
  - With `custom_resume_and_run`, it registers `custom_save_checkpoint` when that is defined, through
    a lambda that passes `(model, info)` (`get_register_custom_save_checkpoint`, `:87-93`), and calls
    `custom_resume_and_run(model, checkpoint_dir)`, which calls `initialize()` and runs.
  - Without it, it calls `initialize()`, `run_iterations(total_iterations - initial_iteration)` and
    `end_simulation()`; when `custom_init_and_run` is defined, after a warning on stderr that its run
    loop, callbacks and coupled simulators aren't resumed (4A).
  - **The callbacks' warning** (6A): when the resumed model first runs iterations or saves a
    checkpoint (`model.cpp:704-707`, `:1220`), `warn_about_callbacks_not_registered_again`
    (`:627-656`; `model.h:275-285`) warns once for each kind of callback with fewer functions
    registered than the saved model had.
  - **A fresh run** of a data model's `model.py` registers `custom_save_checkpoint` too, before
    `custom_init_and_run` or `initialize()` (`utils/data_model_to_pymcell/mcell4_generator.cpp:1386-1391`),
    so that every checkpoint of the run has its files (3A).
  - **The `customization.py` templates** (decisions 10A–13A): `get_template_custom_init_and_run`
    and `get_template_custom_resume_and_run` (`python_export_constants.cpp:187-272`),
    `TEMPLATE_CUSTOM_CONFIG` and `TEMPLATE_CUSTOM_SAVE_CHECKPOINT`
    (`libmcell/api/python_export_constants.h:171-201`), written by `generate_customization_template`
    (`mcell4_generator.cpp:1456-1459`) only when the folder has no `customization.py`. Both
    templates set D through `model.find_elementary_molecule_type('a')` (`python_export_constants.cpp:203-206`,
    `:242-245`; the fresh-run one since decision 2A of the second round of 2026-12-09). On a
    resume, a change through the species' own molecule type made `initialize()` raise `ValueError`
    until the end of stage 1, when `load_checkpoint()` began to give the species the list's types
    ("The load", above; TODO §13.18). The template of `custom_save_checkpoint` says that `info` is
    an `m.CheckpointInfo` and names its items (1A of that round,
    `python_export_constants.h:194-195`).
  - **`find_elementary_molecule_type`** (`Subsystem`, which `Model` inherits; since 2A of that round):
    the list's molecule type of that name, else one of that name among the molecule types of the
    simple species (`libmcell/api/subsystem.cpp:44-65`), which `initialize()` adds to the list
    (`unify_and_register_elementary_molecule_types`, `:94-168`); else `None`. It matches the
    molecule type's name, not the species' name: a species `C@CP` (a simple name with a
    compartment) is found under `C`. A complex species, e.g. `B(s)`, isn't searched. Exported
    without BNGL, a molecule without components is a
    `Species(name = 'A', diffusion_constant_3d = …)` in `subsystem.py`
    (`utils/data_model_to_pymcell/python_generator.cpp:385-420`), so before `initialize()` the
    list doesn't hold its type; exported with BNGL (`-b`, as CellBlender exports), the list holds
    the types loaded from `model.bngl`, and `find_species('A')` returns `None` until `initialize()`
    (found in step 6). `find_elementary_molecule_type('A')` finds A both ways now (test
    `data_model_pymcell4/0860`). Documented in `libmcell/definition/subsystem.yaml:662-667`.
    Since the end of stage 1 (2026-12-14, TODO §13.19), `initialize()` replaces a list type
    without values by a species' type with values only when both have the same components;
    otherwise it raises a `ValueError` that shows both definitions and says to set the values
    through this method (`subsystem.cpp:150-155`, test `nutmeg4_pymcell4/2795`). Before, a simple
    species `Species('A', diffusion_constant_3d = …)` replaced a list type `A(b)` from a BNGL file
    without `MCELL_DIFFUSION_CONSTANT_3D_A`, and the component `b` was lost without a message.
  - A resumed script that asks again for a request that `initialize()` made again has it twice: the
    folder is saved once, with both triggers, and the earlier checkpoints record both requests.
    `schedule_checkpoint`'s documentation says so since decision 4A of that round
    (`model.yaml:580-582`).
- **What a resumed model may change** (since step 5 of stage 1, 2026-12-08, decisions 1A–16A of that
  day). The model may be changed between `load_checkpoint()` and `initialize()`, and the changes apply
  from the checkpoint's iteration T. `load_checkpoint()` must come right after the model was built
  from the checkpoint's files, as their `model.py` calls it: what the model has then counts as the
  checkpoint's, except a rate (8B, below). `load_checkpoint`'s documentation says so since decision
  1A of the third round (`libmcell/definition/model.yaml:672-677`); a script that builds the model
  itself must call it the same way.
  - **Kept, refused by the setters from `load_checkpoint()` until `initialize()`** (decisions 1A, 2A
    and 5A): the time step, the surface grid density, the geometry, the surface classes, the species
    names, and the reactants and the reversibility of the checkpoint's rules.
    - `BaseDataClass` has two marks (`libmcell/api/base_data_class.h:82-106`).
      `kept_from_checkpoint` is set on objects that are kept as a whole: their generated setters
      refuse every value, since `gen.py` writes that check after the `initialized` one
      (`libmcell/definition/gen.py:528-531`). `in_loaded_checkpoint` is set on objects whose
      hand-written setters refuse only some values: `Config.time_step` and `.surface_grid_density`
      (`libmcell/api/api_config.h:64-77`); `Species.name`, `.elementary_molecules` and
      `.compartment_name` (`libmcell/api/species.h:45-65`); `ElementaryMoleculeType.name` and
      `.components` (`libmcell/api/elementary_molecule_type.h:53-65`); a rule's `reactants`, and a
      `rev_rate` that would make it reversible or irreversible, which would add or remove a BNG
      rule and renumber the next ones (`libmcell/api/reaction_rule.cpp:176-206`).
    - Kept as a whole: the geometry objects and their regions, with their surface classes, initial
      surface releases and colors; the surface classes with their properties; the component types
      of the molecule types, and the elementary molecules and components of the species.
      `GeometryObject.translate` (`libmcell/api/geometry_object.cpp:81-85`) and the `Color`
      setters, which don't call the generated ones (`libmcell/api/color.h:27-63`), check the mark
      themselves.
    - `Model` is not a `BaseDataClass`. It refuses replacing `config`, `geometry_objects` or
      `surface_classes` (`model.h:185-241`), `add_geometry_object` and `add_surface_class`
      (`model.cpp:1813-1833`), and `add_instantiation` or `add_subsystem` that bring geometry
      objects or surface classes (`:81-104`).
    - The messages name the value, then give the rule (`MSG_RESUMED_MODEL_KEEPS`,
      `base_data_class.h:22-26`): "Value 'time_step' of Config cannot be set after
      Model.load_checkpoint(). A resumed model keeps the checkpoint's time step, geometry, surface
      classes, surface grid density and species names." The refusals for rules give advice
      instead: set the rate to 0 and add a new rule.
    - `initialize()` clears the marks once it has set the objects initialized
      (`clear_checkpoint_marks`, `model.cpp:1683-1690`, at `:530`). The setters then refuse with
      the messages of a model that loaded no checkpoint; objects that the model doesn't use, and
      so aren't set initialized, such as a surface class that no geometry names, behave as on a
      fresh model.
  - **Edits in place** (decision 3A), such as `vertex_list[0] = …`, `properties.append(…)` or
    `reactants[0] = …`, call no setter. `load_checkpoint()` records an XXH64 checksum
    (`MCell::Xxh64`, `src4/xxh64.hpp`) of each geometry object (vertices, walls, and regions with
    their walls and surface classes; the initial surface releases of the object and of its regions,
    which `initial_surface_releases.append(…)` changes, since decision 4A of the third round), of
    each surface class (its pattern with the orientation, type, concentration and properties), and
    of each rule's reactants (`KeptValuesHash` and the checksum functions, `model.cpp:1433-1554`).
    `initialize()` compares them by position (`check_kept_values_for_resume`, `:1767-1798`, at
    `:492`): "The geometry of GeometryObject box was changed after Model.load_checkpoint(). A resumed
    model keeps …". It compares the model with itself at `load_checkpoint()`, not with the
    checkpoint, so the format doesn't change. Another number of geometry objects or surface classes
    is refused by the restore.
  - **Rules** (9A): the checkpoint's rules stay, in their order, and new rules come after them
    (`check_reaction_rules_for_resume`, `model.cpp:1732-1764`, at `:491`), because the restore finds
    saved variable rates by BNG rule number, and a reaction class orders its pathways by it. Products
    may change: nothing restored depends on them. Each new unimolecular rule redraws the unimolecular
    reaction times of the restored molecules it applies to (`World::reset_unimol_rxn_times`).
  - **Rates** (8B): a rule's rate in the checkpoint is its value before the first set before
    `initialize()`, whether that set came before or after `load_checkpoint()`
    (`ReactionRule::get_fwd_rate_before_sets` and the others, `libmcell/api/reaction_rule.h:138-156`);
    the checkpoint's files set rates only in constructors. `convert_rxns` builds the checkpoint's
    rules with those values (`mcell4_converter.cpp:690-699`), so that the restore finds them as the
    saved run left them. After the restore, `apply_rate_changes_and_new_rules` (`:2500-2528`) sets
    the new rates as a set after `initialize()` does, through `update_rxn_rate`, and redraws the
    restored molecules' unimolecular reaction times when a unimolecular rate changes. A new table of
    variable rates, or a fixed rate instead of one, goes through libbng's `replace_variable_rates`
    (doc 01 §7), with the table's position after T (`apply_fwd_rate_change`, `:2541-2562`); the times
    are redrawn also when only a later entry changes, because they were drawn up to the table's next
    entry. A rate changed this way gives the files of an uninterrupted run that sets it between
    `run_iterations` calls at T (test `2732`). A `rev_rate` set before `load_checkpoint()` that makes
    a rule reversible or irreversible, which only a script that builds the model itself can set,
    would build the rule without its reverse reaction or with it. Before anything is converted,
    `initialize()` refuses it (decision 3A of the third round; `check_reaction_rules_for_resume`,
    `model.cpp:1750-1763`): "ReactionRule a_to_b was made reversible after it was created. A resumed
    model builds the checkpoint's reaction rules with the rates they were created with, as the
    checkpoint's files create them. Create it with its reverse rate." Before, such a resume was
    accepted without the reverse reaction.
  - **New and changed species, release sites and visualization outputs** (10B): the species that
    `load_checkpoint()` didn't find in the model, and the release sites and visualization outputs that
    it didn't find or that name other species than they did then, are converted after the restore
    (`MCell4Converter::convert_deferred_objects`, `mcell4_converter.cpp:2583-2597`; the lists,
    `mcell4_converter.h:206-212`). So a new species gets an ID after the saved ones, and a species
    that the saved run created is found by its name. Their events skip their times before T one by
    one (`schedule_event_from_resume_time`, `:2558-2573`), as `Scheduler::skip_events_up_to_time`
    skipped those of the events converted before. A change that leaves a species of the checkpoint
    undefined is still refused by the restore, e.g. in test `2713`'s model a change of the release
    site that alone defines `A(b,c~0)`.
  - **Counts** (9A): counts past the checkpoint's are new; they count from zero and their files start
    at T. One that would write a file of the checkpoint's counts is refused before anything is
    written (`model.cpp:369-391`).
  - **Diffusion** (11A, 16A): D, the custom time step and the custom space step stay settable,
    through `ElementaryMoleculeType`, since a `Species` ignores them after its constructor (TODO
    §13.14). A molecule type with both steps set uses the time step, without a message
    (`libmcell/api/bng_converter.cpp:131-135`), so a change from a custom time step to a custom space
    step sets `custom_time_step = m.FLT_UNSET` first (TODO §13.23; test `2739`). A molecule whose
    species couldn't diffuse at the save (`CheckpointMolecule::NOT_DIFFUSING_AT_SAVE`) takes its
    first step at T when it can now (`mcell4_converter.cpp:2333-2339`). Molecules that need to be
    scheduled now but aren't in the saved order join it after the saved ones, in ID order, with T as
    their next step time, as new molecules join it during a run; the ones that no longer need it
    leave it (`:2414-2450`).
  - **`Config`** (6A, 7A): new partition sizes apply, since the restore computes each volume
    molecule's subpartition from its position; a volume molecule outside the new partition is
    refused, as leaving the partition is fatal during a run. The other physics fields apply from T.
- **The outputs of a resumed run** (since step 3 of stage 1, 2026-12-07, decisions 2A, 6A and 8A;
  `check_outputs_for_resume` and `change_outputs_for_resume`, `model.cpp:328-467`; the rules are in
  `load_checkpoint`'s documentation, `model.yaml:665-741`). The run that saved the checkpoint, at
  iteration T, may have gone on after it and crashed, stopped or finished, in the same folder.
  - **Before anything is written** (`model.cpp:494`), `initialize()` refuses a count file shorter
    than at the save, whose rows before T are incomplete. It collects the count files longer than
    at the save, and the frames of iterations T and later
    (`VizOutputEvent::find_files_from_iteration`, `src4/viz_output_event.cpp:89-124`). If there are
    any and the seed's run report says that the run finished, it refuses too: resuming would
    overwrite that run's results. "Finished" means that the report's last "Simulation …" line ends
    with "all iterations were finished." (`run_report_says_finished`, `model.cpp:158-173`;
    `RUN_REPORT_FINISHED`, `src4/simulation_config.h:20`). A resume with another seed follows the
    item "Another seed" below instead.
  - **After the state was restored** (`model.cpp:542-546`) nothing can refuse the model any more:
    the longer count files are cut back to their sizes at the save, the frames of iterations T and
    later are deleted, and `World::report_run_start` adds "Simulation resumed from a checkpoint" to
    the run report. So a refused resume, also one refused by the restore, leaves the run report,
    the count files and the frames as they were (test `pymcell4_positive/2724`, case
    `mismatch_changes_nothing`).
  - **The count files are appended to** on a resume, whatever `Config.append_to_count_output_data`
    is (`mcell4_converter.cpp:1707-1710`). A count file opened for appending is opened at its first
    flush, not when its buffer is created (`open_count_buffer_at_creation`, `world.cpp:599-607`), so
    that `initialize()` can still cut it. A count file that doesn't exist is created then and
    starts at T, and a new or empty `.gdat` file gets its header (`CountBuffer::open`,
    `src4/count_buffer.cpp:133-166`). Without a checkpoint, a file not opened for appending is
    still created when its buffer is.
  - **Limitation:** only the sizes of count files are compared. A count file that another run wrote
    again after the save, at least as long, isn't detected.
  - **Another seed** (since step 5, 2026-12-08, decisions 13A, 14A and 15B, and 5B and 6A of
    their third round; `check_outputs_for_new_seed`, `model.cpp:202-325`): the resumed run writes
    the checkpoint's outputs into the new seed's folders.
    - Before anything is written, `initialize()` replaces the folder `seed_00001` by `seed_00002` in
      the file names of the checkpoint's counts and the prefixes of its visualization outputs
      (`replace_seed_dir_name`, `src4/simulation_config.cpp:205-224`). It changes the API objects
      (`rename_outputs_for_new_seed`, `model.cpp:443-451`), so later checkpoints save the new names.
    - It refuses a count that would still write a file of the checkpoint's seed; a visualization
      output that would write frames with a prefix of the checkpoint's seed (`model.cpp:263-265`),
      i.e. one of the checkpoint's whose prefix has no seed folder, such as `./viz/Scene`, and so
      keeps its name, or a new one that names such a prefix ("… cannot be resumed with seed 2: a
      visualization output writes frames with the prefix ./viz/Scene, which holds results of seed 1.
      Give it another VizOutput.output_files_prefix."); a count file of that seed shorter than at
      the save; and any results of the new seed: its run report, a file of its counts, a frame of
      its visualization outputs, or a folder in its checkpoints folder ("… cannot be resumed with
      seed 2: seed 2 already has results in …. Resuming would overwrite them. Move them away, or
      resume with another Config.seed."). The prefixes of the checkpoint's seed are those that
      `load_checkpoint()` finds, the default one of that seed when unset
      (`CheckpointModelRecord::viz_prefixes`, `libmcell/api/model.h:302`). The files of the
      checkpoint's seed are never changed.
    - After the restore, each count file of the checkpoint gets the bytes it had at the save copied
      from the checkpoint seed's file (`copy_file_start`, `src4/checkpoint_files.cpp:328-351`); one
      that is missing starts at T. `initialize()` prints "Checkpoint …, saved with seed 1, is
      resumed with seed 2: the random number generators start from seed 2, as in a run from the
      start." The random generators are not restored (below), and the restored volume and surface
      molecules' unimolecular reaction times, which the saved run drew, are drawn again, each at
      the molecule's next step, so that runs resumed from one checkpoint with different seeds are
      independent (`World::reset_unimol_rxn_times_of_all_molecules`, `src4/world.cpp:819-827`,
      called by `restore_checkpoint_state`, `mcell4_converter.cpp:2097`). As for a changed rate, a
      molecule that can't diffuse and waits for its reaction gets T as its next step time
      (`World::reset_unimol_rxn_time`, `src4/world.cpp:830-847`).
    - The run report and the later checkpoints are the new seed's, through `Config.seed`.
- **The restore** (`MCell4Converter::restore_checkpoint_state`, `mcell4_converter.cpp:2062-2099`), in
  this order:
  1. **The time step and the length unit** must be the model's.
  2. **Species** (`:2105-2194`). Saved IDs must name the model's species. Species that
     initialization created but the saved run's species cleanup removed are removed again. Species
     created during the run are added with their IDs (`SpeciesContainer::set_next_species_id`,
     doc 01 §7). Then the next species ID and each species' flags (removable, instantiated) are set
     as saved. IDs order some outputs, e.g. visualization files.
  3. **Geometry objects** by name, with their numbers of walls (`:2197-2231`). **Counted volumes** in
     their saved order, so that they get the same indices (`:2236-2252`).
  4. **Variable rates** (`restore_checkpoint_rates`, `:2255-2286`): each checkpoint rule's position
     in its table and the rate in force (`RxnRule::restore_variable_rate_state`, doc 01 §7).
  5. **Molecules** (`:2289-2465`).
     - Volume molecules keep their saved counted volume, since computing it again from the position
       can give another volume close to a wall. Their subpartition is computed from the position,
       with the model's partition sizes, and their compartment must be the saved one (since step 5,
       6A).
     - Surface molecules go onto their saved wall (its object, and its index in the object) and
       tile.
     - Defunct molecules are added as they were (`Partition::add_defunct_molecule_from_checkpoint`,
       `src4/partition.h:1107-1118`).
     - Last come the saved order and the next molecule ID (`restore_molecule_order_from_checkpoint`,
       `:1123-1130`), and the pairs of surface molecules as they were, also those of defunct
       molecules (`restore_paired_molecules_from_checkpoint`, `:1132-1136`;
       `mcell4_converter.cpp:2452-2464`). Vertex moves after the resume use them: a moved wall
       that holds a paired molecule moves the wall of its partner too
       (`Partition::apply_vertex_moves_per_object`, `src4/partition.cpp:349-354`).
  6. **Reaction totals** (`mcell4_converter.cpp:2471-2498`), matched by position in `Model.counts`, go into
     `initial_reactions_count`, which counting adds (`src4/mol_or_rxn_count_event.cpp:555-556`).
     Each saved count's file is compared in the folder of the resumed run's seed (`:2474-2480`);
     counts past the saved ones are new.
  7. **Both random generators**, last, so that adding molecules can't draw from them; only when the
     seed is the checkpoint's (`:2085-2091`).
  - Then `convert_after_init` applies the rates set before `initialize()` and converts the new and
    changed objects (above).
  - **Errors:** a model that differs from the checkpoint gets "Checkpoint file … does not match the
    model, …" (`checkpoint_mismatch`, `mcell4_converter.cpp:2020-2022`). A file that contradicts itself gets "… is
    damaged, …" (`checkpoint_damaged`, `:2026-2028`).
- **A resume is exact:** the resumed run writes the uninterrupted run's count, visualization and
  checkpoint files byte for byte. Since step 3 its checkpoints record the sizes of its count files,
  so they equal the uninterrupted run's when the resumed run's folder holds the count files of the
  run that saved the checkpoint, as they were at the save or longer. A count file that the folder
  doesn't hold is written from the checkpoint's iteration on (test `2725`, case `missing_10`).
  Each of these was needed for that:
  - the order of the molecules and `aux_rng`;
  - the next molecule ID, so that defunct molecules' IDs aren't given again;
  - the positions in variable-rate tables, and libbng's fix for times past a table's last entry
    (doc 01 §7);
  - positions and times in internal units, bit for bit (`TODO_open_issues.md` §13.4);
  - species with their IDs and flags;
  - the first periodic events at the resume (§3.3);
  - the pairs of surface molecules, for vertex moves after the resume.
- **Clamps:** a volume molecule's `previous_wall_index` is saved when it is set.
  - A clamp's volume molecule gets it at its release (`src4/clamp_release_event.cpp:229-235`) and
    loses it at its first diffusion, in the same iteration (`src4/diffusion_utils.inl:381-386`). So no
    clamp's molecule has it at a save.
  - A volume molecule that crosses into a compartment gets it too (`src4/diffuse_react_event.cpp:3084`),
    and nothing reads it there.
- **Tests:**
  - `pymcell4_positive/2710`–`2715` run a model without interruption, run it again until it stops at a
    checkpoint, and resume that run from the checkpoint. The resumed run's count, visualization and
    checkpoint files must equal the uninterrupted run's. They cover volume and surface molecules with
    shuffles (`2710`), molecule IDs (`2711`), a rate changed between `run_iterations` calls (`2712`),
    BNGL species IDs (`2713`), a concentration clamp (`2714`), and variable rates past the last entry
    (`2715`).
  - `pymcell4_positive/2739_resume_exact_molecules_past_t_custom_steps` (decisions 1A and 2A of
    2026-12-14) has volume and surface molecules of species whose custom time step is 5 iterations,
    and counts and frames every 20 iterations:
    - its checkpoint at T = 33, inside one `run_iterations` call, holds them past T, as the molecule
      records of `simulation_state.bin` show: at 35, or at their pending unimolecular reaction if it
      comes first; the resume through the checkpoint's `model.py` is still byte-identical;
    - the same run split at 33 by two `run_iterations` calls saves no molecule past T, its resume is
      byte-identical to it, and its frames after T differ;
    - three resumes through `load_checkpoint` set nothing, a custom time step or a custom space step
      on the molecule types of the two species, and stop at a checkpoint of iteration 44; every
      molecule of the two species must be at its next step for the time step in force.
  - `pymcell4_positive/2717_resume_exact_paired_mols_vertex_moves` pairs two surface molecules on two
    boxes and moves vertices after the resume, so it resumes through `load_checkpoint` in its own
    model instead of the checkpoint's `model.py`. The resumed run must also give the uninterrupted
    run's vertex positions.
  - `pymcell4_positive/2718_resume_exact_save_checkpoint_during_iteration` and
    `2719_resume_exact_schedule_checkpoint_started_iteration` ask for checkpoints during iterations 20
    and 30: from a reaction callback, and from a `threading.Timer` thread that the callback waits for.
    2718 calls `save_checkpoint()`, 2719 `schedule_checkpoint` for the running iteration. The
    checkpoints must be saved at the start of iterations 21 and 31. Runs resumed from them through
    `load_checkpoint`, with the same callback, in folders that hold a copy of the uninterrupted
    run's count files, which the resume cuts back, must give the uninterrupted run's count files,
    frames and later checkpoints. Since step 6 only the uninterrupted run asks for the checkpoint
    of iteration 40 before the run; a resumed run gets that request from `initialize()`.
    `nutmeg4_pymcell4/2790_schedule_checkpoint_started_iteration_warning` checks the warning.
  - `pymcell4_positive/2720_resume_exact_pending_stop_custom_dir` resumes, through the checkpoint's own
    `model.py`, a checkpoint that holds a pending stop request with a `custom_dir`; since step 6
    the request is in the state file, and `initialize()` makes it again.
    It and 2722 resume in folders that hold a copy of the uninterrupted run's count files, as
    2718 and 2719 do.
    `2721_schedule_checkpoint_iteration_0_at_iteration_end` asks with iteration 0, and with SIGUSR1,
    from another thread while the simulation waits in the Ctrl-C check of iteration K: saved at
    K + 1, also for the run's last iteration. `2722_schedule_checkpoint_same_iteration_together`
    checks that the requests for one iteration are saved together: each folder once, the warning
    word for word, byte-identical resumes through each checkpoint's `model.py`. Since step 6 the
    checkpoints of iteration 20 must save only the request for iteration 30 (their
    `simulation_state.bin` equals that of a run that asked only for 20 and 30), and the resumed
    runs must not save them again.
    `2723_schedule_checkpoint_from_thread_many_requests` makes up to 20,000 requests from another
    thread while `run_iterations` runs; none may fail. 2721 and 2722 hand the GIL to their second
    thread through CPython's forced switching, so the request is made in the chosen iteration
    whatever the CPU load.
  - `pymcell4_positive/2716_load_checkpoint_refusals` checks the refusals of `load_checkpoint` and
    the restore, and their messages, in 22 cases, each in its own folder; since step 6 also a state
    file of format version 2, a damaged state file, edited Python files and a missing one.
  - The resume through `customization.py` (step 6):
    - `data_model_pymcell4/0850_customization_resume_cases`, converted with and without BNGL (`-b`):
      the three cases of DESIGN §8.3, and `custom_resume_and_run` without `custom_init_and_run`,
      each resumed from a copy of a run that stopped at iteration 5 and had asked for a continuing
      checkpoint at 8. Each must write the uninterrupted run's count files and frames byte for
      byte, save `it_08` and print its expected warnings and no others. With
      `custom_resume_and_run` it must make the uninterrupted run's 43 reaction callback calls and
      81 mol-wall-hit callback calls (decision 3A of 2026-12-14; the volume molecules are released
      0.05 µm below a face of the cube, so that they hit it before and after the checkpoint), and
      only then is `custom_save_checkpoint` called for `it_08`.
    - `nutmeg4_pymcell4/2793_resume_warnings` checks the warnings of `custom_config`,
      `custom_init_and_run` and the callbacks, from a checkpoint's `model.py` run as a script, in
      four cases: each line and their number.
    - `pymcell4_positive/2736_resume_exact_hybrid_circadian_clock` runs the hybrid circadian clock
      with its run loop in `custom_init_and_run` and `custom_resume_and_run` and its ODE state saved
      by `custom_save_checkpoint`; stopped at iteration 5000 and resumed, it must write the
      uninterrupted run's count files, `R.dat` and checkpoint `it_6500` byte for byte.
    - `data_model_pymcell4/0840_customization_spawn_after_resume`: since step 6 its
      `custom_resume_and_run` starts the spawned worker.
    - `data_model_pymcell4/0860_customization_find_elementary_molecule_type`, converted with and
      without BNGL (`-b`; second round of step 6, decision 2A): before `initialize()`,
      `custom_init_and_run` finds the molecule types of A and B and sets D = 0 on A's; all volume
      molecules A that are left must be at the origin, where they are released, and some
      molecules B must have moved. Its count files are the same both ways.
  - `pymcell4_positive/2724_resume_output_refusals` checks the refusals of steps 3 and 5 in 16 cases:
    a finished run's longer count files, its frames, or both; a shorter count file; with another
    seed, a count that writes a file of the checkpoint's seed, a visualization output that writes
    frames with a prefix of the checkpoint's seed (the checkpoint's own without a seed folder, or a
    new one), results that the new seed already has, and a shorter count file; a resume refused by
    the restore, which must change nothing; and
    `custom_dir` folders that aren't checkpoints, at the call and at the save, or that are or
    contain the current working directory.
  - `pymcell4_positive/2725_resume_exact_after_kill` kills a run with SIGKILL in iteration 15, after
    checkpoints of iterations 10 and 13 that continued it. Resumes from each, in copies of its
    folder, must give the uninterrupted run's `.dat` and `.gdat` count files and frames; deleted
    count files come back from iteration 10 on, a `.gdat` file with its header; and a resume that
    stops at iteration 12 must leave only the rows and frames of iterations 0 to 12.
  - `pymcell4_positive/2726_checkpoint_folder_replaced` saves into folders that exist (the default
    folder with a file of its own, the leftovers of a killed save, an empty `custom_dir`, a
    `custom_dir` with a checkpoint) through `save_checkpoint` between and during iterations,
    `schedule_checkpoint` and SIGUSR1. It checks the "Saving" and "Saved" lines, that the files are
    generated under the temporary name, and that no temporary folder is left.
    `nutmeg4_pymcell4/2750_schedule_checkpoint_sync` checks the two lines of its three saves.
  - `pymcell4_positive/2727_checkpoint_old_folder_kept` saves over write-protected checkpoints
    (Linux, not as root): each save warns, word for word, prints its "Saved" line and keeps the old
    folder as `.old_<name>`; the next save fails before it writes anything; once the leftovers are
    writable, the next save deletes them.
  - `pymcell4_positive/2728_schedule_checkpoint_error_then_continue` makes the scheduled saves of
    iteration 5 fail (a `custom_dir` that stopped being a checkpoint folder after the call), catches
    the error and continues: nothing of iteration 5 is saved, iteration 8's checkpoint is, and the
    count files equal those of a run without checkpoints.
  - Changes on a resume (step 5), with volume and surface molecules:
    - `pymcell4_positive/2732_resume_exact_rates_changed_on_resume` sets rates between
      `load_checkpoint()` and `initialize()` (or before `load_checkpoint()`): unimolecular,
      bimolecular, surface and reverse rates, a rate set to its own value, a rate set twice, and a
      table whose entry is in force at T. Each resumed run must give the count files and frames of
      an uninterrupted run that sets the same rate between `run_iterations` calls at T, and its
      checkpoint of a later iteration, byte for byte (the table's case not the checkpoint, whose
      model differs).
    - `pymcell4_positive/2733_resume_changes_applied_on_resume` checks, in 23 cases, changes that no
      uninterrupted run can make at T: D through `ElementaryMoleculeType` for molecules that were
      parked or waiting at the save, D = 0, new rules, a new species, release sites added or changed
      (also one whose time is before T), a new visualization output, new counts (also one whose
      file an earlier resume left), a table with a later entry, a fixed rate instead of a table,
      new partition sizes, and the other physics fields of `Config`. Since 2026-12-14 (decision 2A)
      also:
      - a checkpoint's visualization output changed to name new volume and surface species;
      - notifications and warnings: the reports on, the iteration report and the lines of changed
        probabilities off, and the warning of a bimolecular probability above 0.5 on;
      - run control: `total_iterations`, `continue_after_sigalrm` with a SIGALRM, and
        `memory_limit_gb`, which ends the run with exit code 1, from the check's own thread (TODO
        §13.24);
      - `release_molecules()` after `initialize()`.

      Custom time and space steps are in 2739: 2733's counts of every iteration are barriers,
      which cut longer steps.
    - `pymcell4_positive/2734_resume_kept_values_refused` checks 47 refusals, word for word: of the
      setters, of edits in place through the checksums (also initial surface releases appended to
      a geometry object and to a region), of the checkpoint's rules removed, replaced
      or moved, of a `rev_rate` set before `load_checkpoint()` that made a rule reversible or
      irreversible, of a new count that writes a file of the checkpoint's counts, and of a volume
      molecule outside a smaller partition. Changes that stay allowed must be accepted, and after
      `initialize()` the setters must refuse with the messages of a model that loaded no
      checkpoint.
    - `pymcell4_positive/2735_resume_other_seed` resumes with seed 2: the printed line, the new
      names in the API objects, the rows of seed 1 before T at the start of seed 2's count files
      (also when a file of seed 1 is missing), the frames from T on, seed 1's files unchanged, seed
      2's run report and later checkpoint, and two resumes that give the same files. The reaction
      times drawn again: the counts of diffusing volume molecules, of volume molecules that don't
      diffuse and of surface molecules equal seed 1's at T and differ after it, and some of the
      volume molecules that don't diffuse react in the iteration of T. Since step 6 the resumed
      runs stop at iteration 15, the stop that `initialize()` makes again, in seed 2's
      `checkpoints/seed_00002/it_15`.
  - `checkpoint_memory/0010_resume_1M_vol_mols` checks the memory, in its own test config
    `checkpoint_memory.toml`.

---

## 4. How MCell4 Uses libbng

MCell4 **delegates all species and reaction storage and chemistry to libbng**. The
integration boundary is clean: `World` owns one `BNG::BNGEngine`, and
`SimulationConfig` *is a* `BNG::BNGConfig`.

| MCell-side construct | libbng type | Where |
|---|---|---|
| `World::bng_engine` | `BNG::BNGEngine` | `world.h:280` |
| `SimulationConfig` | `: public BNG::BNGConfig` | `simulation_config.h:32` |
| `World::get_all_species()` | `BNG::SpeciesContainer&` | `world.h:195` → `bng_engine.get_all_species()` |
| `World::get_all_rxns()` | `BNG::RxnContainer&` | `world.h:198` → `bng_engine.get_all_rxns()` |
| BNGL/compartment data | `bng_engine.get_data()` → `BNG::BNGData` | `partition.cpp:901` |

The call surface MCell4 actually uses:

- **`SpeciesContainer`** — `get_all_species().get(species_id)` returns a `BNG::Species`
  (`world.cpp:837`); `.get_count()` (`world.cpp:313`) and `.dump()` (`world.cpp:766`).
  Used everywhere the engine needs a species' diffusion constant, mass, flags, etc.
- **`RxnContainer`** — `get_all_rxns().get(rxn_rule_id)` returns a `BNG::RxnRule`
  (`world.cpp:797`); `.dump()` (`world.cpp:767`). The reaction-utility `.inl`
  (`rxn_utils.inl`) consults BNG rxn classes during diffusion to decide outcomes.
- **`BNGData`** — `bng_engine.get_data().get_compartment(id)` returns a
  `BNG::Compartment` (`partition.cpp:901,907`), used for compartment hierarchy /
  region containment. `.dump()` (`world.cpp:765`).
- **`BNGConfig`** — `SimulationConfig::init()` calls `BNGConfig::init()`
  (`simulation_config.h:119`); final warnings via
  `bng_engine.get_config().print_final_warnings()` (`world.cpp:718`).
- **BNGL parsing** (`parse_bngl_file`) and BNGL export (`bngl_exporter.cpp`,
  `bng_data_to_datamodel_converter.cpp`) are driven from MCell through the BNG engine
  on the Python/BNGL path.

The MCell3 converter also funnels through BNG: `convert_species`/`convert_rxns`
(`mcell3_world_converter.cpp:941/1370`) create the BNG species and rxn rules from the
legacy `volume` data, so by the time MCell4 runs, *all* chemistry lives in the BNG
engine regardless of whether the model came from MDL or Python.

---

## 5. How MCell Uses NFsim

**NFsim (network-free simulator) is an MCell3-only feature.** It provides *network-free
reaction handling*: instead of enumerating a fixed reaction network at init time,
molecules carry a graph/pattern (a Nauty-canonicalized string), and the reactions a
molecule can undergo are **looked up on demand** by querying the external NFsim engine.
This is what makes rule-based models with combinatorially huge state spaces tractable.

### 5.1 MCell4 (`src4`) does **not** use NFsim

Confirmed by search: the only `nfsim` occurrences in `src4/` are (a) commented-out
field references in the converter (`mcell3_world_converter.cpp:1205-1207`), (b) the
nfsimCInterface include path in `src4/CMakeLists.txt:150` (carried for the shared link),
and (c) a `nfsim_export` *naming* flag in the BNGL exporter (`bngl_exporter.cpp:43`) that
only affects how rates are *labeled* when exporting BNGL for an external NF run. The
MCell4 engine itself performs no NFsim queries. Network-free behavior in MCell4 is
instead handled by libbng's own on-the-fly species/rxn generation.

### 5.2 MCell3 NFsim integration

NFsim is activated by the `-rules <file>` CLI flag (`argparse.c:286`, sets `nfsim_flag`),
which calls `setupNFSim_c` at the end of arg parsing (`argparse.c:410`). The integration
uses the **nfsimCInterface C API** (header `nfsim_c.h`, included at `argparse.c:32`),
not C++ NFsim directly.

| File | Role | NFsim C-API calls |
|---|---|---|
| `nfsim_func.c/.h` | Function-pointer dispatch so molecules pull spatial params (diffusion const, space/time step, flags) from *either* standard species fields *or* NFsim graph data, based on the `EXTERNAL_SPECIES` flag. `initialize_diffusion_function` (`:22`), `initialize_rxn_diffusion_functions` (`:43`). Plus a graph-pattern→`graph_data` hashmap (`:147-155`). | — |
| `react_trig_nfsim.c` | Reaction **triggering** — decides which reactions can fire by querying NFsim. `trigger_bimolecular_nfsim` (`:183`), `pick_unimolecular_reaction_nfsim` (`:431`), `adjust_rates_nfsim` (`:265`). Heavy use of `mapvector`/`queryOptions` result structs. | `initAndQueryByNumReactant_c` (`:159,232,460`) |
| `react_outc_nfsim.c` | Reaction **outcomes/firing** — applies results, creates products, derives diffusion data. `prepare_reaction_nfsim` (`:203`), `outcome_nfsim` (`:757`), `calculate_nfsim_diffusion_derived_data` (`:614`). | `constructNauty_c`, `initAndQuerySystemStatus_c`, `initAndQueryByNumReactant_c`, `extractSpeciesCompartmentFromNauty_c`, `getCompartmentInformation_c` |
| `react_util_nfsim.c` | `calculate_reactant_orientation` (`:7`) — derives orientation from NFsim compartment info. | `extractSpeciesCompartmentFromNauty_c`, `getCompartmentInformation_c`, `freeCompartmentInformation_c` |
| `react_nfsim.h` | Shared prototypes; pulls `queryOptions`/`queryResults`/`compartmentStruct` types from `nfsim_c.h`. | — |

**NFsim C-API functions consumed by MCell3:** `setupNFSim_c` (init),
`initAndQueryByNumReactant_c`, `initAndQuerySystemStatus_c`, `constructNauty_c`,
`extractSpeciesCompartmentFromNauty_c`, `getCompartmentInformation_c`,
`freeCompartmentInformation_c` (all from `nfsim_c.h`). The deeper internals of these are
documented in `02_nfsim.md` / `03_nfsimCInterface.md`.

---

## 6. Geometry: Mesh Checks, Connectivity, Counted Volumes, Compartments, OBJ Export (self-contained reference)

> This section stands alone as MCell's geometry reference: how MCell4 checks the mesh of each
> geometry object, links its walls, keeps what it learned for the run, and uses it. It describes
> the code at `mcell` `1bb0f809`; the line citations are to that commit.
>
> - **The VTK removal** (doc 07) replaced VTK with the in-tree geometry analysis of §6.7.
> - **The vertex-index project** (doc 08; branch `mcell4_nanobind_vertexidx`) made the file's
>   connectivity authoritative: MDL `ELEMENT_CONNECTIONS` and the Python API's `wall_list`.
>   - MCell4 takes each wall's neighbours only from the walls' vertex indices, never from their
>     coordinates.
>   - It never repairs a mesh: nothing is merged, reordered or reoriented. It only reports:
>     errors stop the run, warnings don't.
>   - MCell3's engine is unchanged, and so is MCell3's code, but for one call that MCell4's MDL
>     path makes in `src/mcell.c` (§1.2).
>
> An MDL file takes one of two paths: **MCell3's engine** (`mcell file.mdl`) or **MCell4's MDL
> path** (`mcell -mcell4 file.mdl`, also `-mdl2datamodel4`). Both run MCell3's parser and MCell3's
> initialization; on MCell4's MDL path `MCell3WorldConverter` then builds MCell4's model.

### 6.1 Where the code is

Five file pairs in `src4/` hold the geometry code. The rest of MCell calls them.

| Files | Namespace | Role |
|---|---|---|
| `src4/predicates.{hpp,cpp}` | `MCell::Predicates` | Shewchuk's adaptive exact `orient2d` and `orient3d` (`src4/predicates.hpp:24`, `:30`), ported from his public-domain C implementation. The sign is always exact: zero only for exactly collinear or coplanar points. `exactinit()` runs once, when the library is loaded (`src4/predicates.cpp:377`). |
| `src4/geometry_analysis.{hpp,cpp}` | `MCell::GeometryAnalysis` | The algorithms on plain meshes (§6.7): volume and area, the parts that face the wrong way, containment, the OBJ writer. Points are `std::array<double, 3>` and triangles are index triples (`geometry_analysis.hpp:38-39`). It includes no MCell header. |
| `src4/mesh_table.{hpp,cpp}` | `MCell::MeshUtils` | The `MeshTable`, an object's connectivity built from its walls' vertex indices, and every check of one mesh (§6.2). Also each object's block of the geometry report, and its terminal lines (§6.3). It includes only `geometry_analysis.hpp`. |
| `src4/mesh_utils.{hpp,cpp}` | `MCell::MeshUtils` | MCell's side of it: the report file (`GeometryReport`, `mesh_utils.hpp:50`), the usage errors (`UsageErrors`, `check_usage`, `check_release_usage`, `:94-134`), and the meshes of `GeometryObject`s for `GeometryAnalysis` (`get_mesh`, `get_unmerged_mesh`, `:74`, `:80`). |
| `src4/counted_volume_utils.{h,cpp}` | `MCell::CountedVolumeUtils` | Counted volumes, the containment mapping (shared with compartments), the parent search, the BNGL export volume and the OBJ export. Called `vtk_utils` / `VtkUtils` before the VTK removal. |

The engine code that uses them:
- **`src4/geometry.{h,cpp}`:**
  - `GeometryObject` keeps its mesh check for the run, and with it the coordinate facts and the
    per-vertex lists (§6.5). `link_walls` links the walls (§6.4).
  - `Region::init_border_edges` gives a region its borders.
  - `Geometry::update_moved_walls` applies vertex moves.
- **The converters**, which run the checks and stop the run:
  - `MCell4Converter` for Python API models (`libmcell/api/mcell4_converter.cpp`);
  - `MCell3WorldConverter` for MCell4's MDL path (`src4/mcell3_world_converter.cpp`), with its
    check of the vertex indices before MCell3's initialization (§6.2).
- **`src4/release_event.cpp`, `src4/clamp_release_event.{h,cpp}`:** the walls, areas and boxes of
  releases and clamps (§6.6).
- **`libmcell/api/introspection.cpp`, `libmcell/api/model.cpp`:** the Python API's getters, its
  releases after initialization and the OBJ export.
- **`utils/data_model_to_pymcell/`:** the same checks on a data model's lists (§6.6).
- **`utils/mesh_utils_test/`:** the test program of the checks (§6.11).

`predicates.cpp`, `geometry_analysis.cpp` and `mesh_table.cpp` form the static library
`MCell::geometry` (§6.10). It depends on nothing else in MCell, so `data_model_to_pymcell` and
`mesh_utils_test` can link it on their own.

### 6.2 The mesh checks

**When.** Every geometry object is checked once, at initialization, before any wall is linked
and before anything uses the mesh.

| Front end | Where | Input |
|---|---|---|
| Python API | `Model.initialize()` → `MCell4Converter::convert_before_init` (`mcell4_converter.cpp:67`) → `check_geometry_objects` (`:74`, `:928`), after `convert_simulation_setup`, which sets the seed and the length unit | `MeshUtils::check_lists` (`mesh_table.hpp:365`) on `vertex_list`, `wall_list` and the surface regions' wall indices, as they are at `initialize()`. Changes made through setters after the constructor are checked too. |
| MCell4's MDL path: an MDL file run with `mcell -mcell4` (also `-mdl2datamodel4`) | MCell3's parser runs first (`src/mcell.c:68`). Then MCell4 checks every wall's vertex indices (`check_vertex_indices_before_mcell3_init`, `mcell3_world_converter.cpp:528`, called at `src/mcell.c:74`; below), and MCell3's initialization runs (`:83`). Then `MCell3WorldConverter::convert_geometry_objects` (`mcell3_world_converter.cpp:561`) starts with `check_polygonal_objects` (`:482`, `:567`). | Before MCell3's initialization, pass 0 on the walls MCell3's parser stored (`polygon_object::element`). Then `MeshUtils::check_parsed_walls` (`mesh_table.hpp:375`) on the same walls; the converter adds one MCell4 vertex per MCell3 vertex, in order (`mcell3_world_converter.cpp:862`). |
| `data_model_to_pymcell` | the volume of a BNGL compartment (§6.6) | `MeshUtils::check_mesh` (`data_model_geometry.cpp:51`) on the data model's lists |

MCell3's engine (an MDL file run without `-mcell4`) runs none of these checks.

**The `MeshTable`** (`mesh_table.hpp:105`) holds one object's connectivity as arrays.
- **Ids** are 0-based positions in the object's lists, as in the file. Entry `i = 3w + k` is
  side `k` of wall `w`: the walk from the wall's vertex `k` to its vertex `(k + 1) % 3`.
  `Wall::nb_walls[k]` lies across that side (`mesh_table.hpp:22-26`).
- **An edge** is a pair of vertices `lo < hi`. Edges are numbered in the order the entries first
  use them.
- **Arrays:**
  - per entry: `edge_of` and `sign_of`, which is +1 when the entry runs from `lo` to `hi`;
  - per edge: `lo`, `hi`, `wall_count`, `entry0`, `entry1`;
  - per vertex: `walls_per_vertex`, `edges_per_vertex`.
- **`neighbor(i)`** (`:132`) is the entry across entry `i` when its edge has exactly two walls.
- **`build_mesh_table`** (`mesh_table.cpp:185`) builds it:
  - it counts the walls per vertex;
  - pass 1 puts each entry in the bucket of its edge's end with fewer walls (ties: `lo`), then
    takes prefix sums (`:198-212`);
  - pass 2 numbers the edges in the order of first appearance and fills the rest (`:215-251`).
- **Origin:** the table is the C++ form of the sparse matrices `d0`, `d1` and `A20` of the
  prototype `coboundary.py` (`mesh_table.hpp:28-30`). The prototype is kept outside the
  repositories; its results are the test program's expected values (§6.11).

**The checks of one object, in order** (`check_mesh`, `mesh_table.cpp:603`):

| # | Check | Finds | Kind | If it fails |
|---|---|---|---|---|
| 1 | Equal coordinates (`find_equal_coordinates`, `mesh_table.cpp:545`) | groups of vertices with exactly equal coordinates (0.0 equals -0.0; NaN equals nothing), on the coordinates as the model gives them; skipped when a vertex doesn't have three coordinates | warning | nothing is skipped: connectivity comes from the indices |
| 2 | Pass 0 (`check_indices`, `mesh_table.cpp:170`) | a wall with an index below 0 or not below the vertex count; a wall that uses one vertex twice; too many vertices or walls for 32-bit ids. `check_lists` adds vertices without three coordinates, walls without three indices, and wall indices of a surface region out of range. | error | without valid indices there is no table, so 3-9 don't run. A bad region index doesn't stop them. |
| 3 | Zero-area walls (`find_zero_area_walls`, `is_zero_area`, `mesh_table.cpp:504`) | walls whose area is at most 1e-12 internal units squared, or NaN: the test of `Wall::initialize_wall_constants` (`src4/wall.cpp:306`) | error | nothing is skipped |
| 4 | Orphaned vertices (`find_orphaned_vertices`, `mesh_table.cpp:535`) | vertices that no checked wall uses | error | nothing is skipped |
| 5 | Walls with the same three vertices (`find_duplicate_walls`, `mesh_table.cpp:276`) | groups of such walls, in any order of the vertices | error | nothing is skipped |
| 6 | 1.1 Manifold mesh (`find_non_manifold`, `mesh_table.cpp:332`) | edges with three or more walls, and the vertices where the walls don't form one fan | error | 7-9 don't run |
| 7 | 1.2 Consistently oriented (`find_inconsistent_edges`, `mesh_table.cpp:395`) | edges of two walls that both run along the edge in the same direction | error | 8-9 don't run |
| 8 | 1.3 Watertight (`find_boundary_edges`, `mesh_table.cpp:405`) | boundary edges, which have only one wall | warning: a non-watertight mesh is fine to simulate; only some uses need a watertight object (§6.3) | nothing is skipped |
| 9 | Shells (`find_shells`, `mesh_table.cpp:415`, `GeometryAnalysis::judge_parts`) | the shells, their areas, the signed volumes of the watertight ones, and the shells that face the wrong way | listed in the report; an error only through a usage error (§6.3) | – |

- **The non-manifold vertices.** The code keeps three lists in `NonManifold`
  (`mesh_table.hpp:162-174`), each vertex under the first that applies:
  - `edge_vertices`: the ends of the edges with three or more walls;
  - `bowtie_vertices` (`:165`): two or more open fans, that is `edges_per_vertex` minus
    `walls_per_vertex` is at least 2;
  - `pinched_vertices` (`:166`): a closed fan and two or more fans in all. Closed fans come from a
    union-find over the walls' corners, joined at each edge of two walls (`mesh_table.cpp:346-381`).

  The lists are kept apart only so that the test program can compare each with the prototype. The
  report and the terminal give every non-manifold vertex once, in one list, unclassified
  (`NonManifold::vertices`, `mesh_table.hpp:173`).
- **The object's area** is always computed. Its signed volume, summed over its shells, is computed
  only when the object is watertight, and each shell's only when that shell is watertight
  (`mesh_table.cpp:671-697`; §6.8).
- **The checks run serially.** On the full neuropil (1,763 objects, 3,990,190 walls) the MDL
  converter's checks take 1.7 s of CPU.

**MDL `REMOVE_ELEMENTS`.** MCell3 marks the walls it removed in `polygon_object::side_removed`
(`mcell3_world_converter.cpp:454`): its parser the walls of `REMOVE_ELEMENTS`, its initialization
the zero-area walls it dropped; only the area tells them apart.
- `check_parsed_walls` (`mesh_table.cpp:752`) checks a removed wall with zero area, so that it is
  reported, and a removed wall with a vertex index out of range, which pass 0 reports (`:772`). It
  leaves out the others as `REMOVE_ELEMENTS` walls. On MCell4's MDL path the check before MCell3's
  initialization already stops a file with such an index (below).
- The report keeps the file's wall ids and adds the line `Removed by REMOVE_ELEMENTS: 1 (wall 0)`.
  A vertex that only removed walls use is orphaned (check 4).
- MCell4 simulates only the kept walls. The converter checks that table wall `j` is the file's
  wall `file_wall_ids[j]` (`mcell3_world_converter.cpp:898`).
- Accepted cost: a wall that the file removes and that also has zero area stops the run as a
  zero-area wall. MCell3's engine never measures such walls.

**MDL files on MCell4's MDL path: what runs before the converter.** MCell3's parser, MCell4's
check of the vertex indices, then MCell3's initialization. Where MCell3's parser or
initialization stops a file, the user sees MCell3's message and gets no geometry report.
- **Pass 0:**
  - MCell3's parser refuses vertices without three coordinates, walls without three indices, and
    wall indices of a surface region or of `REMOVE_ELEMENTS` out of range. A negative one too: it
    reads them as unsigned, so its message shows -1 as 4294967295 ("Region element specifier ...
    refers to sides 4294967295...4294967295").
  - **MCell4's check before MCell3's initialization** (`check_vertex_indices_before_mcell3_init`,
    `mcell3_world_converter.cpp:528`) runs pass 0 on every wall of every instantiated polygonal
    object as the parser stored it, also on the walls that `REMOVE_ELEMENTS` removes, with the
    file's ids. MCell3's initialization would read each wall's vertices through its indices
    (`src/init.c:2098`).
    - If an index is below 0 or not below the object's vertex count
      (`mcell3_world_converter.cpp:537-539`), it writes the geometry report with a block for each
      object with an index problem (a wall that uses a vertex twice included), prints their
      `MESH_INVALID_INDICES` lines and stops once (`:557`). The other objects get no block: the run
      ends before their checks.
    - Otherwise it writes nothing, and the converter checks every object.
  - A wall that uses one vertex twice is then the only pass-0 case left for the converter.
    MCell3's initialization drops it as degenerate ("Degenerate polygon found and automatically
    removed"), and `check_parsed_walls` reports it.
  - On MCell3's engine none of MCell4's checks run: MCell3's initialization stops an index above
    the vertex count (`src/init.c:2092-2095`) and crashes on one equal to the count or below 0
    (§6.12).
- **Uses of volume molecules:** MCell3's initialization, which MCell4's MDL path runs too, links
  walls by coordinates and stops counted objects and release regions that it finds
  non-watertight by its own rules:
  - "Cannot count molecules or events inside non-manifold object region" (`src/count_util.c:1438`);
  - "Cannot release a 3D molecule inside the unclosed region" (`src/init.c:3599`, `:3629`).

  So on MCell4's MDL path a counted object or release region reaches MCell4's usage errors only
  when MCell3's initialization finds it watertight: for example a cube whose faces each have their
  own four vertices, watertight by its coordinates and non-watertight by its vertex indices.

### 6.3 The geometry report, the terminal lines and the one stop

**The report**, `reports/geometry_report_<seed in 5 digits>.txt`
(`SimulationConfig::get_geometry_report_file_name`, `simulation_config.cpp:45`):
- **Header:** `Geometry report, <date>`, written by `BNG::initialize_report_file`
  (`libbng/bng/bng_config.cpp:134`), as for MCell's other reports.
- **Blocks:** it is always written, with one block per object in the order the converter checks
  them (`write_report_block`, `mesh_table.cpp:789`).
- **Ids:** every list of ids gives its count and says what the ids are. Walls have the file's ids
  (`REMOVE_ELEMENTS`).
- **Units and the usage errors:** areas are in um^2 and volumes in um^3; coordinates are written
  as given. The usage errors (below) add nothing to the report.

The stored report of `nutmeg4_mdl/0240_mesh_errors_error`, an MDL file with one object per error,
on MCell4's MDL path:

```
Geometry report, 2026-11-20 13:52:53

Object Scene.repeated: 8 vertices, 12 walls
  Walls that use a vertex twice: 1 (wall 5)
  Manifold mesh: not checked
  Consistently oriented: not checked
  Watertight: not checked
Object Scene.duplicate: 3 vertices, 2 walls, 3 edges
  Walls with the same three vertices: 1 group
    walls 0 1
  Manifold mesh: True
  Consistently oriented: True
  Watertight: True
  Shells: 1, area 1 um^2, signed volume 0 um^3
Object Scene.zero: 5 vertices, 3 walls, 7 edges
  Zero-area walls: 1 (wall 2)
  Manifold mesh: True
  Consistently oriented: True
  Watertight: False (5 boundary edges)
  Shells: 1, area 4 um^2
Object Scene.book: 5 vertices, 3 walls, 7 edges
  Manifold mesh: False
    edges with 3 or more walls: 1
      edge 0-1: walls 0 1 2
    non-manifold vertices: 2 (vertices 0 1)
  Consistently oriented: not checked
  Watertight: not checked
Object Scene.bowtie: 5 vertices, 2 walls, 6 edges
  Manifold mesh: False
    non-manifold vertices: 1 (vertex 0)
  Consistently oriented: not checked
  Watertight: not checked
Object Scene.flipped: 8 vertices, 12 walls, 18 edges
  Manifold mesh: True
  Consistently oriented: False
    walls 0 and 4, edge 0-2
    walls 1 and 4, edge 2-6
    walls 4 and 10, edge 0-6
  Watertight: not checked
```

Blocks of the other lines, from `nutmeg4_mdl/0250_mesh_warnings` and
`0210_usage_errors_inside_out_and_non_watertight_error`:

```
Object Scene.touching: 8 vertices, 8 walls, 12 edges
  Vertices with equal coordinates: 1 group
    vertices 0 4 at (5, 0, 0)
  Manifold mesh: True
  Consistently oriented: True
  Watertight: True
  Shells: 2, area 4.732050808 um^2, signed volume 0.3333333333 um^3
Object Scene.inside_out: 8 vertices, 12 walls, 18 edges
  Manifold mesh: True
  Consistently oriented: True
  Watertight: True
  Shells: 1, area 24 um^2, signed volume -8 um^3
  Shells facing the wrong way: 1
    shell 0: 12 walls from wall 0, signed volume -8 um^3
```

The other report lines are `Removed by REMOVE_ELEMENTS: ...`, `Orphaned vertices (used by no wall):
...`, `Too many vertices or walls to check`, `Vertices that don't have three coordinates: ...`,
`Walls that don't have three vertex indices: ...`, `Walls with a vertex index out of range: ...` and
`Surface regions with a wall index out of range: ...` with one line per region
(`mesh_table.cpp:801-853`). `mcell_tests/tests/utils_tests/mesh_utils/reports/` has a block for each.

**The terminal lines** (`problem_lines`, `mesh_table.cpp:947`; `format_problem_line`, `:1028`):
- **Format:** one line per object and problem, printed through `mcell_error_raw` to MCell's error
  stream. Every error line comes first: the objects in report order, each object's problems in the
  block's order. Then every warning (`GeometryReport::finish`, `mesh_utils.cpp:83-95`).
- **Parsing:** scripts can parse the lines with `^(Error|Warning): \[([A-Z_]+)\] (\S+): (.*)$`.
- **Object names:** the name is the object's name as MCell has it: `Scene.box` for MDL files, the
  object's own name for Python API models.
- **Shells that face the wrong way** get no terminal line. The report lists them.

The lines of `0240` above, with the one stop:

```
Error: [MESH_INVALID_INDICES] Scene.repeated: 1 wall that uses a vertex twice; see reports/geometry_report_00001.txt
Error: [MESH_DUPLICATE_WALLS] Scene.duplicate: 1 group of walls with the same three vertices; see reports/geometry_report_00001.txt
Error: [MESH_ZERO_AREA_WALLS] Scene.zero: 1 wall with zero area; see reports/geometry_report_00001.txt
Error: [MESH_NOT_MANIFOLD] Scene.book: 1 edge with 3 or more walls, 2 non-manifold vertices; see reports/geometry_report_00001.txt
Error: [MESH_NOT_MANIFOLD] Scene.bowtie: 1 non-manifold vertex, where groups of walls touch only at a vertex; see reports/geometry_report_00001.txt
Error: [MESH_INCONSISTENT_ORIENTATION] Scene.flipped: 3 pairs of walls run along their shared edge in the same direction; see reports/geometry_report_00001.txt
Warning: [MESH_NOT_WATERTIGHT] Scene.zero: 5 boundary edges; see reports/geometry_report_00001.txt
Error: 6 geometry objects have errors: Scene.repeated, Scene.duplicate, Scene.zero, Scene.book, Scene.bowtie, Scene.flipped; see reports/geometry_report_00001.txt
```

**The one stop.** Once every object is checked, a model with errors stops once, naming every
object with errors (`stop_message`, `mesh_table.cpp:1047`). Warnings don't stop the run.
- **Python API:** a `ValueError` with that text (`mcell4_converter.cpp:957`).
- **MCell4's MDL path, also `-mdl2datamodel4`:** `mcell_error` prints `Error: ...` and the run
  ends with exit code 1 (`mcell3_world_converter.cpp:489`). `-mdl2datamodel4` then writes no data
  model.
- **The check of the vertex indices before MCell3's initialization** (§6.2) stops the same way
  (`:557`), with the same lines and stop. Its report holds only the objects with an index problem.

**The usage errors** concern volume molecules only. Surface molecules are released onto walls and
counted on walls, which needs no inside.
- **When:** once the releases and counts are converted, `MeshUtils::check_usage`
  (`mesh_utils.cpp:248`) checks how the model uses each object. It runs at the end of both
  converters (`mcell4_converter.cpp:121`, `mcell3_world_converter.cpp:143`).
- **Format:** each use gives one line, `Error: [CODE] <object>: <use>, but <problem>; see <report>`,
  where `<report>` is the report's path. After every line comes one stop:
  `2 geometry objects have usage errors: ...` (`usage_stop_message`, `mesh_table.cpp:1051`), as a
  `ValueError` or with exit code 1. The objects come in the partition's order; for each, its counts,
  its compartment, then its releases in the scheduler's order.
- **The two codes:**
  - **`REGION_NOT_WATERTIGHT`:** a non-watertight object is counted inside, is a compartment, or is
    an object of the region of a release of volume molecules. The release can be by number, by
    concentration, or a removal by a negative number.
  - **`MESH_INSIDE_OUT`:** an object has a shell that faces the wrong way, and the model counts
    inside it, or it is a compartment, or a release of volume molecules by concentration goes into
    that object alone. Such a release takes its number from the object's signed volume. A volume
    molecule that crosses a wall of a counted object takes the side the wall faces, so every
    crossing of an inside-out object is counted the wrong way round.
- **Compartments** (Python API) are checked for watertightness first, in
  `MCell4Converter::check_compartments_watertight` (`mcell4_converter.cpp:1127`, called at `:1168`).
  The lines are the same and the stop is their own; the compartment tree needs watertight meshes.
- **`Model.release_molecules`** checks its release the same way (`check_release_usage`,
  `model.cpp:808`). It raises a `ValueError` and releases nothing.

The lines of `nutmeg4_mdl/0210`: an inside-out cube that the model counts inside and releases
into by concentration, and a cube whose faces each have their own four vertices, with three
releases and a count. The two warnings come from the mesh checks, which print before the usage
errors:

```
Warning: [MESH_DUPLICATE_VERTICES] Scene.unshared: 8 groups of vertices with equal coordinates; see reports/geometry_report_00001.txt
Warning: [MESH_NOT_WATERTIGHT] Scene.unshared: 24 boundary edges; see reports/geometry_report_00001.txt
Error: [MESH_INSIDE_OUT] Scene.inside_out: the model counts inside this object, but 1 shell faces the wrong way; see reports/geometry_report_00001.txt
Error: [MESH_INSIDE_OUT] Scene.inside_out: release site Scene.rel_conc releases volume molecules into this object by concentration, but 1 shell faces the wrong way; see reports/geometry_report_00001.txt
Error: [REGION_NOT_WATERTIGHT] Scene.unshared: the model counts inside this object, but it is non-watertight (24 boundary edges); see reports/geometry_report_00001.txt
Error: [REGION_NOT_WATERTIGHT] Scene.unshared: release site Scene.rel_number releases volume molecules into this object, but it is non-watertight (24 boundary edges); see reports/geometry_report_00001.txt
Error: [REGION_NOT_WATERTIGHT] Scene.unshared: release site Scene.rel_remove removes volume molecules from this object, but it is non-watertight (24 boundary edges); see reports/geometry_report_00001.txt
Error: 2 geometry objects have usage errors: Scene.inside_out, Scene.unshared; see reports/geometry_report_00001.txt
```

### 6.4 Wall links and region borders

**Wall links.** Both converters call `GeometryObject::link_walls(p, table)` (`geometry.cpp:60`)
once an object's walls exist (`mcell4_converter.cpp:1007`, `mcell3_world_converter.cpp:904`).
- **An edge with two walls** links the wall of its first entry, the forward wall, with the wall of
  its second entry, the backward wall:
  - each wall's `nb_walls` names the other;
  - both get one `Edge`, with `edge_num_used_for_init` set to the first entry's side and its
    constants from `Edge::reinit_edge_constants`.

  Entries follow the order of the model's walls, so the first wall that uses an edge is its forward
  wall. That is also the order in which walls were once linked by coordinates.
- **A boundary edge** keeps no neighbour and an uninitialized edge.
  `nutmeg4_pymcell4/2860_validate_volumetric_mesh` depends on this ("Wall side 10: neighbor wall
  with index 0 not found.", `geometry.cpp:281`).
- **No edge has three or more walls** here: such meshes stop at check 6.
- **Wall order:** an object's walls are created one after another, so table wall `j` is
  `wall_indices[j]` (`geometry.cpp:63`).
- **Wall constants:** MCell4 computes every wall's constants with
  `Wall::initialize_wall_constants`, on MCell4's MDL path too (`mcell3_world_converter.cpp:662`).

**Region borders.** `Region::init_border_edges(obj, table)` (`geometry.cpp:589`) applies one rule
to every region, `ALL` included, for both converters.
- Side `k` of a wall of the region is a border when its edge has exactly one wall in the region:
  a boundary edge of the mesh, or an edge whose other wall is outside the region.
- So a region has no border only when none of its edges has a wall outside it: the whole of a
  watertight mesh, or whole watertight shells of an object.
- MCell3's engine gives no borders to `ALL`, or to a region that holds every wall (§6.12).

**Who reads the borders: surface molecules only.** A volume molecule meets a surface class only when
it hits a wall.
- **The crossing:** `WallUtils::is_wall_edge_region_border` (`wall_utils.inl:126`) is called when a
  surface molecule of a species with surface-class rules crosses a wall's side
  (`diffusion_utils.inl:659`, `:698`). `GeometryObject::get_neighbor_side` (`geometry.cpp:49`) gives
  the side of the wall across, from the table (`diffusion_utils.inl:695`).
- **The grid's tile checks** use region membership, not borders.
- **What a surface class does at a border:**
  - REFLECTIVE reflects;
  - ABSORPTIVE absorbs;
  - TRANSPARENT lets the surface molecule pass.

  `RxnUtils::is_absorptive_at_region_border` (`rxn_utils.inl:48`) decides. A surface-class rule
  absorbs at a border only when it is neither TRANSPARENT nor REFLECTIVE and has the absorptive
  shape. It is used at `diffusion_utils.inl:621`, `wall_utils.inl:375` and `region_utils.cpp:32`.
- **A rule's orientation mark** (`S'`, `S,`) selects the surface molecule's own orientation, not
  the side it comes from.

### 6.5 What each object keeps for the run

**The kept check.** Each `GeometryObject` keeps the converter's `MeshCheck` as `mesh_check`
(`geometry.h:136`), with `first_vertex_index` (`:140`), the partition's index of its vertex 0.
- **Partition indices:** object vertex `v` is partition vertex `first_vertex_index + v`, and table
  wall `j` is `wall_indices[j]`.
- **When it's set:** the converters set it with `set_mesh_check` (`geometry.cpp:116`) once the
  walls are linked and the regions have their borders (`mcell4_converter.cpp:1067`,
  `mcell3_world_converter.cpp:910`).
- **Index facts never change** during a run, since vertex moves change only coordinates: the table,
  the flags `manifold()`, `consistently_oriented()` and `watertight()` (`mesh_table.hpp:335-343`),
  the boundary edges and the shells.

**Coordinate facts.** `get_area` and `get_signed_volume` (`geometry.cpp:176`, `:184`) return the
check's values until a vertex of the object moves.
- **After a vertex move:** `Geometry::update_moved_walls` marks the facts out of date
  (`geometry.cpp:1000`).
- **The next call recomputes them** as `check_mesh` computed them (`update_coordinate_facts`,
  `:157`):
  - every vertex of the object in order, at its current position, and the walls in order, with
    their vertices from the table (`get_mesh_as_given`, `:135`);
  - then `volume_and_area` for a watertight object and `surface_area` for any other.
- **The signed volume** is a `std::optional<double>`, empty for a non-watertight object. No code
  computes a signed volume for a non-watertight mesh or shell.

**Per-vertex lists**, built from the table on first use (`geometry.cpp:192`, `:202`):
- `get_walls_of_vertex`: the walls that use a vertex, ascending;
- `get_neighbors_of_vertex`: its 1-ring, the other ends of its edges in edge order.

`get_wall_for_vertex_pair` (`:98`) returns the first wall, in wall order, that uses both vertices.

**Who reads the kept facts:**

| Reader | What it reads |
|---|---|
| Counted volumes, compartments (§6.6) | the flags, asserted: the usage errors stopped anything else (`counted_volume_utils.cpp:58`, `compartment_utils.cpp:46-47`) |
| Usage errors (§6.3) | the flags, the boundary edges, the shells that face the wrong way |
| Releases of volume molecules by concentration into one object | the signed volume (`release_event.cpp:866`) |
| BNGL export | the volume (`get_geometry_object_volume`, `counted_volume_utils.cpp:347`) and the area (`bngl_exporter.cpp:99-105`, `:208-217`) |
| `Model.get_object_area`, `get_object_volume` | the area, the flags and the signed volume (`introspection.cpp:236`, `:249-262`) |
| OBJ export | `get_mesh_as_given` (`counted_volume_utils.cpp:371`) |
| Vertex moves | the walls of the moved vertex (`partition.cpp:249`, `:505`), its 1-ring (`:594`) and the wall of a vertex pair (`:632`) |
| `Model.get_vertex_unit_normal` | the walls of the vertex (`introspection.cpp:198`) |
| The corner-tile search of surface molecules | the walls of each shared vertex (`wall_utils.inl:91`) |
| Region-border crossings of surface molecules | the side across (`diffusion_utils.inl:695`) |

**Memory.** On the full neuropil (3,990,190 walls), the converted model holds 156 MB more than
before the project, about 39 bytes per wall. That covers the kept checks and the release walls that
MCell4 computes itself. The run peaks at 10.46 GB, against 10.33 GB before the project.

### 6.6 What MCell does with it

1. **Counted-volume hierarchy** (volume molecules).
   - **The entry point:** counting volume molecules inside objects needs, for each counted object,
     the counted volume that a volume molecule enters and the one it returns to.
     `World::init_counted_volumes` (`src4/world.cpp:147`) calls
     `CountedVolumeUtils::initialize_counted_volumes` (`counted_volume_utils.cpp:308`).
   - **The steps:**
     - it makes a `Solid` of each counted object from `get_unmerged_mesh`: the walls as given, with
       their points numbered in the order the walls first use them and nothing merged
       (`prepare_counted_object_solids`, `:49`);
     - it classifies every pair of objects with `GeometryAnalysis::containment`
       (`compute_containement_mapping`, `:75`);
     - it sets each object's `counted_volume_index_inside` and `_outside`
       (`define_counted_volumes`, `:252`):
       - an object that intersects another counted object gets `COUNTED_VOLUME_INDEX_INTERSECTS` on
         both sides, so the counted volume of a volume molecule that crosses one of its walls is
         computed from the molecule's position;
       - any other object takes its inside index from its parents. Its outside index comes from its
         direct parent: the parent on the longest containment path (`get_direct_parent_info`,
         `:151`), with the path lengths cached in a `PathLengthCache`.
   - **Intersecting counted objects:** in such models, a volume molecule released inside an object
     copies its counted volume from the nearest waypoint when no counted wall lies between.
     - Waypoints are computed at initialization. After the first vertex move, the counted volume is
       always computed from the walls' current positions (`collision_utils.inl:1565-1569`).
   - **Identical counted objects** give "Identical counted objects are not supported yet, error for
     <A> and <B>." (`counted_volume_utils.cpp:111-112`, printed as a warning), then the run stops
     with "Processing of counted volumes failed, terminating." (`world.cpp:152`).
   - **Non-watertight and inside-out counted objects** never get this far: the usage errors stop them.
2. **Compartments** (BNGL compartments in the Python API, volume and surface molecules).
   - `MCell4Converter::convert_compartments` (`mcell4_converter.cpp:1153`) first runs
     `check_compartments_watertight` (§6.3).
   - Then `set_parent_and_children_compartments` (`compartment_utils.cpp:85`) finds each
     compartment's parent with the same containment mapping and parent search. It works on the
     meshes in the internal units the simulation will use.
   - Compartments that intersect, or a compartment with several parents, raise a `RuntimeError`.
3. **Releases into and onto regions.** Both converters compute each release's walls, areas and box
   themselves: Python API models at `mcell4_converter.cpp:1374` and `:1499`, MCell4's MDL path at
   `mcell3_world_converter.cpp:1545` and `:1597`.
   - **Volume molecules** released into a region are placed by parity, with the inside test of each
     object (`collision_utils.inl:1484`), within the box of the region expression.
     - By concentration into one object, the number comes from the object's signed volume
       (`num_vol_mols_from_conc`, `release_event.cpp:857`).
     - Into an expression, the number comes from the box's volume.
     - A negative number from a concentration removes volume molecules, truncated toward zero as on
       MCell3's engine (`check_max_release_count`, `:523`).
   - **Surface molecules** released onto a region use its walls and their cumulative areas
     (`initialize_walls_for_release`, `:457`).
     - By density, the number comes from the total area.
     - A negative density removes surface molecules, also truncated toward zero.
   - **After vertex moves** (Python API models only):
     - `Geometry::update_moved_walls` increments the partition's count of vertex moves
       (`Partition::get_vertex_moves_count`, `partition.h:919`; `geometry.cpp:1007`).
     - A release into or onto a region recomputes its box and its walls' cumulative areas when the
       count has changed since it last computed them (`update_region_data_after_vertex_moves`,
       `release_event.cpp:497`, called at `:1301`).
     - The regions of moved objects drop their box, walls per subpartition and waypoints
       (`geometry.cpp:1011-1016`, `Region::set_coordinates_changed`, `geometry.h:374`), and
       rebuild them at their next use.
     - A release at time k·dt runs in iteration k+1, after a vertex move applied after iteration k.
   - **MCell4's MDL path** takes the whole object for a region other than `ALL` in a release of
     volume molecules (§6.12).
4. **Clamps** (volume molecules). One function builds the clamp events for both converters:
   `create_clamp_release_events` (`clamp_release_event.cpp:268`; contract at
   `clamp_release_event.h:86-98`), called at `mcell4_converter.cpp:878` and
   `mcell3_world_converter.cpp:2056`.
   - **The events:** one per clamp (surface class, volume molecule, side), over every wall that
     carries the class through one of its regions. Each wall is used once, in wall order.
   - **Their order:** by class name, then molecule name, then side, whatever order the converter
     gives.
   - **A wall clamped more than once** for the same molecule and side stops the run, as a
     `ValueError` or with exit code 1. The text: `[CLAMP_ON_WALL_TWICE] Scene.box1: 2 walls are
     clamped more than once for the volume molecule V (surface class clamp_sc through the regions
     ALL and top)`.
5. **The BNGL export** writes each compartment's volume and area from the kept facts
   (`bngl_exporter.cpp:99-105`, `:208-217`).
   - A non-watertight compartment gives "Compartment object <name> is not watertight and its volume
     cannot be computed." (`:101`, `:210`).
6. **`data_model_to_pymcell`.**
   - **BNGL compartments:** for each one, `compute_volume_and_area` (`data_model_geometry.cpp:28`,
     called at `bngl_generator.cpp:236`) checks the data model's lists with `check_mesh`.
     - It refuses a mesh with one of these messages:
       - "Triangle point index N is out of range.";
       - "Geometry object X has invalid vertex indices, could not compute volume.";
       - "Non-manifold mesh is not allowed, error for X.";
       - "Geometry object X is not watertight, could not compute volume."
         (`data_model_geometry.cpp:56-70`).

       The orientation isn't checked there.
     - The converter then prints "Warning: could not compute volume of a geometry object: ...". It
       writes the message as a comment in `model.bngl` and uses volume 1
       (`bngl_generator.cpp:239-243`).
   - **Dynamic objects:** before writing any file, `check_dynamic_objects`
     (`mcell4_generator.cpp:58`) stops on an object with `"dynamic": true`. The text: "Error: geometry
     object Cube is dynamic, which MCell4 doesn't support; run this model on MCell3's engine, or move
     vertices through the Python API (Model.add_vertex_move)."
7. **The getters** (Python API).
   - **What they return:** `Model.get_object_area(object)` and `Model.get_object_volume(object)`
     (`introspection.cpp:228`, `:240`) return um^2 and um^3, at the walls' current positions.
   - **The volume is signed:** it is negative for an inside-out object, and a cavity is subtracted.
   - **A non-watertight object:** the volume getter raises `ValueError: Geometry object
     <name> is non-watertight (4 boundary edges), so it has no volume; see <report>`. The area is
     defined for every object.
   - **Before `initialize()`, or with `None`,** both getters raise the errors of the other geometry
     getters.
8. **The OBJ export** (Python API).
   - **The path:** `Model.export_geometry` (`model.cpp:747`) calls `World::export_geometry_to_obj`
     (`world.cpp:850`), which calls `export_geometry_objects_to_obj` (`counted_volume_utils.cpp:359`).
   - **What it writes:** each object as given, every vertex of its `vertex_list` in that order, at
     its current position, in um. The faces are its walls in `wall_list` order, with the model's
     indices.
   - **The files:** `GeometryAnalysis::write_obj` writes one named object per geometry object, each
     with a white material of opacity 0.25. The first line of each file is `# Wavefront OBJ file
     written by MCell` or `# Wavefront MTL file written by MCell`.
   - **A failed write** prints "Could not write geometry to <prefix>.obj and <prefix>.mtl.", and the
     run continues (`:381`).
9. **Vertex moves exist only in Python API models** (`Model.add_vertex_move`).
   - **MCell4's MDL path:** `MCell3WorldConverter` stops an MDL file with `DYNAMIC_GEOMETRY`, also for
     `-mdl2datamodel4` (`mcell3_world_converter.cpp:108-112`). The text: "MCell4 doesn't support
     DYNAMIC_GEOMETRY; run this model on MCell3's engine (without -mcell4), or move vertices through
     the Python API (Model.add_vertex_move)."
   - **Wall-wall collisions of a move** are checked from the per-vertex lists (§6.5, §6.12).

### 6.7 `GeometryAnalysis`: function → what it does → used by

| Function | What it does | Used by |
|---|---|---|
| `unmerged_mesh` (`geometry_analysis.hpp:50`) | The triangles as given, their points numbered in the order the triangles first use them. Nothing is merged or dropped; unused points are left out. | counted volumes and compartments, through `MeshUtils::get_unmerged_mesh` |
| `find_inside_out_parts` (`geometry_analysis.hpp:65`) | The connected components that face the wrong way for their nesting. | the test program's cross-check only |
| `judge_parts` (`geometry_analysis.hpp:81`) | Which way each given part faces, by the same rule: a part must face outward when an even number of the other watertight parts enclose it, inward (a cavity) when an odd number does. Only watertight, consistently oriented parts whose sign is certain are judged. | `check_mesh` (the shells) |
| `volume_and_area` (`geometry_analysis.hpp:99`) | Signed volume and area, computed as the simulation computes them (§6.8). For watertight triangles only. | `check_mesh`, `GeometryObject::update_coordinate_facts`, `data_model_to_pymcell` |
| `surface_area` (`geometry_analysis.hpp:103`) | The area of `volume_and_area` alone, the same terms in the same order, so the same bits. | `check_mesh` and `update_coordinate_facts` for non-watertight meshes and shells |
| `triangles_intersect` (`geometry_analysis.hpp:106`) | Tells exactly whether two triangles share a point. It uses Guigue–Devillers on the predicates (`geometry_analysis.cpp:369`). | `containment` |
| `Solid` (`geometry_analysis.hpp:128`) | A mesh prepared for containment tests: a bounding-volume hierarchy of its triangles, plus its connected components. | counted volumes, compartments, `judge_parts` |
| `point_in_solid` (`geometry_analysis.hpp:118`) | Returns `Outside`, `Inside`, `OnSurface` or `Undecided`. An exact on-surface test comes first; then the parity of the crossings along a ray decides. A ray that grazes an edge or a vertex is replaced by one in another direction (`geometry_analysis.cpp:826-828`). | `judge_parts`; `containment` through the same code |
| `containment` (`geometry_analysis.hpp:125`) | Returns `Disjoint`, `Identical`, `Intersect`, `FirstInSecond` or `SecondInFirst` (`geometry_analysis.cpp:1176`; the rule is in §6.8). | counted volumes, compartments |
| `number_to_string` (`geometry_analysis.hpp:147`) | The shortest text that reads back as the same double (`std::to_chars`), in `vtkNumberToString`'s notation. | the OBJ export, the report's coordinates |
| `write_obj` (`geometry_analysis.hpp:161`) | Writes `<prefix>.obj` and `<prefix>.mtl` in the layout of MCell's former patched `vtkOBJExporter`. The coordinates are written as doubles, and the first line of each file names MCell. | the OBJ export |

### 6.8 Definitions that matter

- **Connectivity comes from the vertex indices only.** Two walls are neighbours when they use the
  same two vertex indices for a side; equal coordinates never join walls. A cube whose faces each
  have their own four vertices is therefore non-watertight (24 boundary edges), with a warning for
  8 groups of equal coordinates.
- **Manifold mesh:** no edge has three or more walls, and at every vertex the walls form a single
  fan, which goes all the way around the vertex or, at the mesh's boundary, doesn't.
- **Consistently oriented:** the two walls of every edge run along it in opposite directions.
- **Watertight:** every edge has exactly two walls; with check 6 passed, no edge has only one.
  - The words are "watertight" and "non-watertight", never "closed" or "open", in MCell4's
    messages, the report and these docs.
  - A non-watertight surface is fine to simulate. Only counting inside it, using it as a
    compartment, or releasing volume molecules into it has no meaning.
- **Shells** are walls joined through edges of two walls. Once check 6 passes, they are exactly the
  connected pieces.
- **Facing.** Walls follow the right-hand rule, so their normals point outward and a watertight
  shell that faces outward has a positive signed volume.
  - A shell must face outward when an even number of the object's other shells enclose it, and
    inward (a cavity) when an odd number does.
  - An inside-out object has a negative signed volume.
- **Volume and area.**
  - **The volume:** the sum of the signed volumes of the tetrahedra that join each wall to a
    reference point d, the center of the walls' bounding box (`geometry_analysis.cpp:1106-1119`).
    The term is (a − d)·((b − d)×(c − d))/6, the determinant written out in six terms after
    O'Rourke (`:1127-1135`). The walls are used as given and in order. It is the 3D form of the
    shoelace formula.
  - **For a watertight mesh** the tetrahedra cover the enclosed solid once and cancel everywhere
    else, so the sum doesn't depend on d. For a non-watertight mesh it does, so MCell never
    computes it there.
  - **The area:** the sum of `0.5 |(b − a) × (c − a)|` over the walls, the expression of
    `Wall::initialize_wall_constants` (`src4/wall.cpp:304`).
  - **One function for every use:** `volume_and_area` serves the checks, the kept facts,
    releases, the BNGL export, the getters and `data_model_to_pymcell`.
- **Zero area:** at most 1e-12 internal units squared (`EPS`, `libbng/bng/shared_defines.h:87`),
  or NaN. This is the test of `Wall::initialize_wall_constants` (`src4/wall.cpp:306`); MCell3's
  test is the same.
- **Precision.** Computation and output use double everywhere.
  - Every decision (touching, inside) takes its signs from the exact predicates.
  - Decisions are therefore exact as long as no intermediate product underflows or overflows:
    coordinate differences between about 1e-80 and 1e80, or zero (`geometry_analysis.hpp:22-24`).
- **Containment rule** (the same as the former VTK code):
  - Surfaces that touch or cross are `Identical` when their point lists are equal, and `Intersect`
    otherwise (`geometry_analysis.cpp:1183`).
    - The point lists come from `unmerged_mesh`, so two copies count as identical only when they
      list the same points in the same order of first use.
  - Otherwise the first solid is inside the second when any of its connected components is inside.
    One point decides for each component, since the surfaces don't touch.
  - Failing that, the same test runs the other way round. If neither holds, the solids are
    `Disjoint`.
- **No floating-point contraction** in the geometry library (§6.10).
  - Fused multiply-add breaks the predicates' error-free arithmetic, and it would change the
    volume's last bits from one platform to another.
  - All of MCell is compiled without contraction, so exported volumes, and simulations, are the
    same on ARM64 as on x86-64.

### 6.9 Errors and warnings that users see

**The checks of each mesh** (§6.2, §6.3) apply to:
- Python API models, at `initialize()`, including data model → Python;
- MDL files on MCell4's MDL path (`mcell -mcell4`, `-mdl2datamodel4`): the vertex indices before
  MCell3's initialization, the rest for whatever MCell3's parser and initialization let through
  (§6.2).

Errors stop the run once all objects are checked; warnings don't.

| Code | Kind | Text (singular form) | Notes |
|---|---|---|---|
| `MESH_INVALID_INDICES` | error | `1 wall with a vertex index out of range`, `1 wall that uses a vertex twice`, `1 vertex that doesn't have three coordinates`, `1 wall that doesn't have three vertex indices`, `1 surface region with a wall index out of range`, joined with ", " in one line; or `too many vertices or walls to check` | MCell4's MDL path: a vertex index out of range, in any wall, stops the run before MCell3's initialization; a wall that uses a vertex twice is reported by the converter (§6.2) |
| `MESH_ORPHANED_VERTICES` | error | `1 orphaned vertex, used by no wall` | with `REMOVE_ELEMENTS`, also a vertex that only removed walls use |
| `MESH_DUPLICATE_WALLS` | error | `1 group of walls with the same three vertices` | |
| `MESH_ZERO_AREA_WALLS` | error | `1 wall with zero area` | MCell4's MDL path: also the walls MCell3's initialization dropped as degenerate |
| `MESH_NOT_MANIFOLD` | error | `1 edge with 3 or more walls, 2 non-manifold vertices`; with vertices only, `1 non-manifold vertex, where groups of walls touch only at a vertex` | |
| `MESH_INCONSISTENT_ORIENTATION` | error | `1 pair of walls runs along its shared edge in the same direction` | |
| `MESH_DUPLICATE_VERTICES` | warning | `1 group of vertices with equal coordinates` | |
| `MESH_NOT_WATERTIGHT` | warning | `1 boundary edge` | |
| (the stop) | error | `2 geometry objects have errors: Scene.fin, Scene.flipped; see <report>` | `ValueError` in Python; exit code 1 on MCell4's MDL path |

The plural forms are `2 walls with ...`, `2 pairs of walls run along their shared edge in the same
direction`, `4 boundary edges`, and so on (`mesh_table.cpp:947-1026`).

**Usage errors** (§6.3), for volume molecules, apply to Python API models and to MDL files on
MCell4's MDL path. `Model.release_molecules` checks its own release.

| Code | Text |
|---|---|
| `REGION_NOT_WATERTIGHT` | `<object>: the model counts inside this object, but it is non-watertight (4 boundary edges)`; `this object is a compartment, but ...`; `release site <name> releases volume molecules into this object, but ...`; `... removes volume molecules from this object, but ...` |
| `MESH_INSIDE_OUT` | `<object>: the model counts inside this object, but 1 shell faces the wrong way`; `this object is a compartment, but 2 shells face the wrong way`; `release site <name> releases volume molecules into this object by concentration, but ...` |
| (the stop) | `2 geometry objects have usage errors: Scene.box, CP; see <report>` |

**Other errors:**

| Case | Message | Front end |
|---|---|---|
| a wall clamped twice (§6.6) | `[CLAMP_ON_WALL_TWICE] ...` | both |
| MDL `DYNAMIC_GEOMETRY` | `Error: MCell4 doesn't support DYNAMIC_GEOMETRY; ...` (§6.6) | MCell4's MDL path (`-mcell4`, `-mdl2datamodel4`) |
| a dynamic object in a data model | `Error: geometry object Cube is dynamic, which MCell4 doesn't support; ...` | `data_model_to_pymcell` |
| `Model.get_object_volume` of a non-watertight object | `ValueError: Geometry object <name> is non-watertight (4 boundary edges), so it has no volume; see ...` | Python API |
| two identical counted objects | "Identical counted objects are not supported yet, error for <A> and <B>." (printed as a warning), then "Processing of counted volumes failed, terminating." | both |
| BNGL compartments that intersect, or with several parents | `RuntimeError` (`compartment_utils.cpp:100`, `:109`, `:131`) | Python API |
| two walls whose shared edge is extremely short | "Detected malformed geometry object" (`src4/wall.cpp:115-117`, `:178`, `:200`); also after a vertex move | both |
| a release or count of volume molecules on a surface region | "Cannot release volume molecule onto a surface region ." / "Cannot count volume molecules or reactions on a surface region ." (`mcell4_converter.cpp:1293`, `:1296`) | Python API |
| a vertex or wall index below 0, or not below the object's count, passed to `get_vertex`, `get_vertex_unit_normal`, `add_vertex_move`, `get_wall`, `get_wall_unit_normal`, `get_wall_color` or `set_wall_color` | `RuntimeError: Vertex index -1 is out of range for vertex_list of box.`; `RuntimeError: Wall index -1 is out of range for wall_list of box.` (`libmcell/api/geometry_object.h:79-91`) | Python API |

**Other messages** (the run goes on):
- The BNGL export: "Compartment object <name> is not watertight and its volume cannot be computed."
  (§6.6).
- `data_model_to_pymcell`, for a BNGL compartment whose mesh it refuses: "Warning: could not compute
  volume of a geometry object: ..." (§6.6).
- A failed OBJ write: "Could not write geometry to <prefix>.obj and <prefix>.mtl."
- On MCell4's MDL path, MCell3's own messages come first wherever MCell3's parser or
  initialization stops a file (§6.2).

### 6.10 Build

- **The library** (`src4/CMakeLists.txt:44-139`).
  - `GEOMETRY_SOURCE_FILES` (`src4/CMakeLists.txt:47-51`: `predicates.cpp`,
    `geometry_analysis.cpp`, `mesh_table.cpp`) make up the static library `mcell_geometry`, alias
    `MCell::geometry` (`:119-123`).
  - `mcell4` links it publicly, with `MCell::xxh64`, the checksum library of checkpoints (§3.8)
    (`:139`).
  - Linked privately by:
    - `libmcell` (`libmcell/CMakeLists.txt:158`);
    - `data_model_to_pymcell` (`utils/data_model_to_pymcell/CMakeLists.txt:28`);
    - the test program `mesh_utils_test` (`utils/mesh_utils_test/CMakeLists.txt:23-25`), added by
      `utils/CMakeLists.txt:6`.
- **The checksum library** `mcell_xxh64`, alias `MCell::xxh64` (`src4/CMakeLists.txt:125-133`): `xxh64.cpp`
  alone, so that its test program `xxh64_test` can link it alone
  (`utils/xxh64_test/CMakeLists.txt:23-25`, added by `utils/CMakeLists.txt:7`).
- **Per-file flags:**
  - **C++23:** the geometry library's files are compiled as C++23 (`MCELL_CXX23`,
    `src4/CMakeLists.txt:58-62`): `-std=gnu++2b`, or `/std:c++latest` under an MSVC-style front
    end.
    - The rest of MCell is C++17, and the new headers (`.hpp`) stay valid C++17.
    - `mesh_utils_test.cpp` gets the same flag in its own `CMakeLists.txt`.
    - So do the checkpoint files `checkpoint_state.cpp` and `checkpoint_files.cpp`
      (`src4/CMakeLists.txt:95-98`) and `xxh64.cpp`
      (`src4/CMakeLists.txt:133`), and `xxh64_test.cpp` (`utils/xxh64_test/CMakeLists.txt:16-21`).
  - **No contraction:** the geometry library's files are compiled without floating-point
    contraction (`MCELL_NO_FP_CONTRACTION`, `src4/CMakeLists.txt:71-79`): `-ffp-contract=off`;
    `/fp:precise` for MSVC; `/clang:-ffp-contract=off` for clang-cl, which contracts even with
    `/fp:precise`.
  - **glm's warning:** `mesh_utils.cpp` is C++23 and includes glm through MCell's headers, so glm's
    deprecated-volatile warning is switched off for it (`MCELL_CXX23_GLM`,
    `src4/CMakeLists.txt:85-93`).
  - **All of MCell** is compiled without contraction since `0652d19b`.
    - `mcell_project_options` passes `-ffp-contract=off` (`/clang:-ffp-contract=off` for
      clang-cl) to every first-party and bundled target (`mcell/CMakeLists.txt:132-140`).
    - On x86-64 the code doesn't change. On ARM64 it makes MCell compute as on x86-64: the macOS
      full-suite check found 30 test runs that failed only there because of contraction
      (doc 07 §8).
  - **Two engine files** were switched off on their own before that, and still are
    (`src4/CMakeLists.txt:100-117`). The macOS check found both (doc 07 §8):
    - `bngl_exporter.cpp`: a compartment's exported volume is its volume times `length_unit^3`
      minus its children's volumes, one multiply-subtract;
    - `diffuse_react_event.cpp`: the tile-neighbor search across a shared edge (`grid_utils.inl`)
      places tiles from the edge's length and compares the positions exactly.
- **Platform floor:** GCC 11+, MSVC 2022, or Xcode 15+ on macOS 13.3+. This comes from
  `std::to_chars` for double, `std::ranges` and `std::bit_cast`. MCell sets no
  `CMAKE_OSX_DEPLOYMENT_TARGET`.
- **No VTK anywhere.** There is no `find_package(VTK)`, no `${VTK_LIBRARIES}` and no
  `vtk_module_autoinit`. `mcell_tools` (branch `mcell4_nanobind`) has no VTK build step (doc 05).

### 6.11 Tests that exercise it

**The test program** `bin/mesh_utils_test` (source `mcell/utils/mesh_utils_test/`) checks the code
of `mesh_table.hpp`. Its data is in `mcell_tests/tests/utils_tests/mesh_utils/` (README there).
- **How it runs:** the set `mesh_utils` of `mcell_tests/test_configs/external.toml` runs it
  (`TesterExternal`).
- **Size:** 137 connectivity meshes, 30 report meshes and 3,534 checks, in 0.06 s.
- **The connectivity meshes** carry the expected results of the prototype `coboundary.py`, of
  SciPy and of NumPy. They were computed once, outside the repositories; the test never runs
  Python.
- **The report meshes** each have a hand-checked report block and terminal lines, one per error or
  warning. Six of them combine non-manifold edges and vertices.
- **Cross-checks:**
  - every area against the sum of the walls' areas, bit for bit;
  - the wrong-facing shells against `find_inside_out_parts` on `unmerged_mesh`;
  - the orphaned vertices against the vertices that no wall of the file uses;
  - the singular and plural form of every line, and the stops.

**Model tests** (`mcell_tests/tests/`):

| What | Tests | Molecules |
|---|---|---|
| Mesh errors and warnings: every line, the stop, the exit code, the report lines | `nutmeg4_mdl/0240_mesh_errors_error`, `0250_mesh_warnings`, `0260_mdl2datamodel4_mesh_error`; `nutmeg4_pymcell4/0780_mesh_errors_error` (with setters), `0790_mesh_warnings` | none |
| Orphaned vertices (with `REMOVE_ELEMENTS` in the MDL test) | `nutmeg4_mdl/0230_orphaned_vertices_error`, `nutmeg4_pymcell4/0770_orphaned_vertices_error` | none |
| Vertex indices out of range on MCell4's MDL path, stopped before MCell3's initialization, also in a wall that `REMOVE_ELEMENTS` removes | `nutmeg4_mdl/0270_vertex_index_out_of_range_error` | none |
| Usage errors | `nutmeg4_mdl/0210_usage_errors_inside_out_and_non_watertight_error`; `nutmeg4_pymcell4/0730_usage_errors_inside_out_and_non_watertight_error`, `0740_compartment_not_watertight_error`, `0750_release_molecules_usage_error` | volume |
| Dynamic geometry stops | `nutmeg4_mdl/0220_dynamic_geometry_error`, `nutmeg4_pymcell4/0760_data_model_dynamic_object_error` | volume |
| A data model's broken compartment mesh, BNGL mode | `nutmeg4_pymcell4/0800_data_model_compartment_mesh_error` | volume and surface |
| `REMOVE_ELEMENTS`, a region after the removed walls | `mdl/1340_remove_elements_surf_mols_on_region_vol_mols_from_point_it_100` | surface, and volume from a point source |
| Region borders on non-watertight meshes | `mdl/2775_surf_absorptive_borders_non_watertight`, `2776`-`2779` | surface |
| TRANSPARENT at region borders | `mdl/2785`-`2787` | surface |
| Clamps | `mdl/2690_conc_clamp_two_separate_regions`, `2691_flux_clamp_two_separate_regions`; `nutmeg4_mdl/0200_clamp_on_wall_twice_error`, `nutmeg4_pymcell4/0720_clamp_on_wall_twice_error` | volume |
| Removals by a negative concentration or density | `mdl/0390_negative_vol_conc_release_it_10` (volume), `mdl/1330_surf_mol_on_cube_negative_density_release_it_10` (surface) | volume; surface |
| Releases after vertex moves | `pymcell4_positive/1560_release_into_moved_object_vol_mols`, `1570_release_onto_moved_region_surf_mols` | volume; surface |
| Counts after a move, intersecting counted objects | `pymcell4_positive/1580_count_in_intersecting_objects_after_vertex_move` | volume |
| Counts in intersecting objects with a parent | `pymcell4_positive/2610_count_in_intersecting_objects_w_parent` | volume |
| The getters | `pymcell4_positive/1350_get_object_area_volume`; `1340_get_vertex` (argument errors) | none |
| Vertex and wall indices out of range in the getters, `set_wall_color` and `add_vertex_move` | `pymcell4_positive/1360_index_argument_errors` | none |
| OBJ export, byte for byte | `pymcell4_positive/3100_export_geometry_obj`, `3120_dyn_geom_export_geometry_obj` | none |
| A boundary edge keeps no neighbour | `nutmeg4_pymcell4/2860_validate_volumetric_mesh` | none |
| Errors after vertex moves (`src4/wall.cpp`) | `nutmeg4_pymcell4/1600_message_dyn_geom_obj_degenerate`, `3150_dyn_vert_wall_area_0` | none |

- **The BNGL export tests** (`test_configs/bngl_to_pymcell4_export.toml`) write each volume into
  `exported.bngl` with 17 digits, then run the exported model again.
- **Every model that MCell4 converts** writes a geometry report, so the suite's other MCell4 tests
  run the checks too.
- **`mdl/2810_wall_overlap_2boxes_inside_one`** (todo) stops with `MESH_INCONSISTENT_ORIENTATION`
  (§6.12).

### 6.12 Known issues

Issues of the engine that aren't about geometry, such as barriers and the order within an
iteration, are in §3.7. Every open issue, these and the others found during the VTK removal and the
vertex-index project, is listed for later projects in `TODO_open_issues.md`.

**MDL files** (each item names the path: MCell3's engine, or MCell4's MDL path through
`MCell3WorldConverter`):
- **On MCell3's engine, a vertex index equal to the vertex count, or negative, still crashes.**
  - MCell3's initialization compares with `>` instead of `>=` and doesn't reject a negative index
    (`src/init.c:2092-2095`). `init_tri_wall` then reads past the vertex array, or `vertices[-1]`
    (`src/init.c:2098`).
  - MCell3's code stays unchanged. On MCell4's MDL path, MCell4's check before MCell3's
    initialization stops such a file with `MESH_INVALID_INDICES` (§6.2).
- **On MCell4's MDL path, a region other than `ALL` in a release of volume molecules becomes the
  whole object.**
  - Where: `mcell3_world_converter.cpp:1425-1427`, `:1444-1446`.
  - Example: a release into `Scene.box[r]`, with `r` one watertight shell of a two-shell object,
    places volume molecules in both shells. MCell3's engine places them only in `r`. A release by
    concentration takes the whole object's volume.
  - A count of volume molecules inside such a region stops with a developer message
    (`Conversion error: Expected 'ends_with(reg_name, ",ALL")' is false.`, `:1970`).
  - The Python API refuses both.
  - No suite test has either case.
  - Planned: a clear error in the converter, as the Python API gives, or support for regions made
    of whole watertight shells on MCell4's MDL path and for Python API models alike.
- **A spherical release by a negative concentration** (volume molecules):
  - MCell3's engine releases nothing;
  - on MCell4's MDL path, MCell4 stops at that release with the misleading "tries to release more
    than INT_MAX" message
    (`check_max_release_count`, `release_event.cpp:523`);
  - the Python API refuses such a site when it's made ("Negative release value of concentration
    may be set only when region is set.", `libmcell/api/release_site.h:101`).

  Possible changes: the Python API's clear error on MCell4's MDL path too, or removal inside the
  sphere for both.
- **On MCell4's MDL path, some values still come from MCell3's initialization:** the partition's
  placement (`mcell3_world_converter.cpp:229-329`) and the random-number state (`:225`). Planned:
  MCell4's MDL path without MCell3's initialization (below).
- **The two engines' region borders differ** (by design; §6.4).
  - MCell3's engine gives no borders to `ALL`, or to a region that holds every wall
    (`src/init.c:2353-2354`, `:2373-2374`). MCell4 gives them the boundary edges of a
    non-watertight mesh.
  - So an ABSORPTIVE rule for a surface molecule on such a region gives different results:
    `mdl/2775` keeps 1000 surface molecules on MCell3's engine and 704 on MCell4's MDL path.
- **Conflicting surface classes on one wall** are checked only by MCell3's initialization
  (`check_for_conflicting_surface_classes`, `src/init.c:5209`), which both paths for MDL files run.
  An example is a CLAMP with a TRANSPARENT, REFLECTIVE or ABSORPTIVE rule for the same molecule. So
  an MDL file gets MCell3's errors on both paths, and Python API models get none. Planned: MCell4's
  own checks for both converters (a wall clamped twice already stops, §6.6).
  - MCell4 also gives wrong results, with no message, for some combinations that MCell3's engine
    runs correctly. Examples: REFLECTIVE beside a reaction of a volume molecule; a border property
    and a reaction of a surface molecule in one class; a class that reaches a wall through two
    regions; a clamp in a Python API class's `properties` list. Runs and causes:
    `TODO_open_issues.md` §1.

**Geometry and its uses:**
- **Walls that cross at an angle aren't detected.** `check_for_overlapped_walls`
  (`wall_overlap.cpp:326`) finds only overlaps of walls in the same plane. Planned: a check for walls that cross.
- **If the parity ray grazes an edge closely enough to need a redo, the run aborts.** Where:
  `release_assert` at `collision_utils.inl:1539`; the comment at `:1524` calls it a known issue.
- **A wall with nonzero area but an extremely short shared edge** stops the run with "Detected
  malformed geometry object" (`src4/wall.cpp:178`, `:200`).
- **The wall–wall hit reported for a vertex move depends on the vertex numbering** (Python API).
  - The check visits a moved vertex's 1-ring in ascending index order: the table's list, sorted at
    `partition.cpp:597` only to keep the order of the code before the table.
  - It stops at the first edge that crosses another object's wall or needs a redo
    (`partition.cpp:649`). So the numbering decides which hit is reported, whether a redo cancels
    the move without one, and the draws from `aux_rng`.
  - Whether the move is cancelled doesn't depend on the order.
  - Planned: every edge tested, every crossing reported, nothing sorted. It will also settle which
    of the edge's two walls is reported, and how a cancelled move is seen by the vertices checked
    after it.
- **The order of a compartment's children** in its release region follows heap addresses
  (`libmcell/api/geometry_object.h:26`, `instantiation.cpp:209-211`). So the data-model output can
  differ between runs; seen in `pymcell4/4200`, `pymcell4/4220` and `pymcell4_positive/4210`.
- **An exported data model lists a clamp class once per clamp event**
  (`ClampReleaseEvent::to_data_model`, `clamp_release_event.cpp:48`).
  - The exporter of reaction rules skips clamp rules (`bng_data_to_datamodel_converter.cpp:387`).
  - So a class with two clamp rules is exported as two entries of the same name.
  - A clamp whose class is on no wall still gets an event, only so that the export keeps the class.
  - Planned: the clamps exported from the model's clamp definitions, one entry per class, and no
    event without walls.

**In test and benchmark models:**
- **The full neuropil stops on MCell4's MDL path.** Private `mdl/3650` (skip), benchmark B4110 and
  `models/salk/neuropil_recon` share its geometry. Two objects stop it:
  - `MESH_NOT_MANIFOLD` for `d010p_sps373` (vertex 123);
  - `MESH_ORPHANED_VERTICES` for `d022` (vertex 17566).

  A copy repaired in both places gives, byte for byte, the outputs of MCell from before the
  project (`0652d19b`).
- **`mdl/2810_wall_overlap_2boxes_inside_one` (todo, skipped on MCell3's engine) gives the wrong
  cause.** Its `todo` note blames MCell3's initialization for the converter's crash on MCell4's MDL
  path, but its object `Outer` has walls 10-18 reversed (7 inconsistent edges). On MCell4's MDL
  path MCell4 now stops it with `MESH_INCONSISTENT_ORIENTATION`.
- **`d000_er` in the neuropil models** has 12 shells that face inward and lie inside no other shell
  (11 tetrahedra and one 22-wall piece).
  - The report lists them.
  - There is no usage error: `d000_er` isn't counted and isn't a compartment, and its only volume
    use is a release by concentration into an expression, which takes its number from the box.
  - Its oriented surface molecules face reversed on those pieces, as on MCell3's engine.

**Planned work that isn't an issue:**
- **MCell4's MDL path without MCell3's initialization.**
  - Parsing and initialization are separate calls (`src/mcell.c:68`, `:83`). For `-mcell4`, the
    parsed structures would become an `API::Model`, initialized as a Python API model is, which
    would retire `mcell3_world_converter.cpp`.
  - The cost: everything MCell3's initialization works out would have to come from parse-time
    data.
  - Memory: MCell4's MDL path keeps MCell3's model through the whole run, since nothing frees it
    before `mcell4_run_simulation` (`src/mcell.c:98-112`). That is about 4.4 GB of the full
    neuropil's 10.4 GB peak. MCell4's `Wall` is 520 bytes, MCell3's `struct wall` 248.
- **Parallel checks**, if ever needed: split by object, and keep sums in a fixed order.
- **Surface classes on surface molecules:** the interpretation of `S'` and `S,` stays (the mark
  selects the surface molecule's own orientation) until it is redesigned.

---

## 7. The MCell3 Legacy Path (`src/`)

### 7.1 MDL parser (flex/bison)

**MDL = Model Description Language**, MCell3's declarative text input. An MDL file defines
species, reactions, geometry (meshes/objects), surface classes, release sites, viz
output, reaction-data output (COUNT/TRIGGER), and run control (iterations, time step,
partitions, checkpointing).

- `mdlparse.y` (bison, ~2793 lines) — a `%pure-parser` with name-prefix `mdl`, a ~50-member
  `%union` (`mdlparse.y:72-137`), ~390 tokens, start symbol `mdl_format`
  (`mdlparse.y:617`). Top-level entry `mdlparse_init(struct volume *vol)`
  (`mdlparse.y:2707`); per-file driver `mdlparse_file()` (`mdlparse.y:2627`, handles
  `INCLUDE_FILE` recursion).
- `mdllex.l` (flex, ~390 lines) — reentrant lexer (`%option reentrant prefix="mdl"`),
  hundreds of keyword→token rules with aliases (e.g. `D_3D`/`DIFFUSION_CONSTANT_3D`).
- `dyngeom_parse.y` / `dyngeom_lex.l` — a **stripped-down geometry-only** MDL parser
  (prefix `dg`, ~16 tokens) used to re-read mesh geometry at runtime for *dynamic
  geometry*; it understands only objects/vertices/regions/transforms/partitions/includes.

### 7.2 `init.c` and `diffuse.c`

- **`init.c`** (~6805 lines) turns the parsed model into runnable state: reaction
  network, species, geometry (vertices/walls/regions), partitions, molecule placement,
  counters, viz/output, checkpoints. The *orchestrating driver* is
  `mcell_init_simulation()` (`mcell_init.c:185`), which calls init.c building blocks via
  `CHECKED_CALL`: `init_species` (`init.c:543`), `init_vertices_walls` (`:617`),
  `init_regions` (`:709`), `init_partitions` (`:1394`), `instance_obj` (`:1617`,
  recursive object instantiation), `init_surf_mols` (`:2526`), `init_releases` (`:3832`),
  `check_for_overlapped_walls` (`:6733`).
- **`diffuse.c`** (~5321 lines) is the MCell3 per-timestep movement engine. The
  workhorse is `run_timestep()` (`diffuse.c:3784`): it pulls molecules from
  `schedule_next(local->timer)` and dispatches volume mols → `diffuse_3D`
  (`diffuse.c:2967`) and surface mols → `diffuse_2D` (`:3374`) +
  `react_2D_all_neighbors` (`:3553`). Support: `pick_displacement` (`:322`), `ray_trace`
  (`:963`), `exact_disk` (`:1365`, bimolecular probability), the
  `collide_and_react_with_*` family (`:4215`+), `reflect_or_periodic_bc` (`:4689`).
  (Note: this engine only runs when MCell4 is *not* selected.)

### 7.3 The `mcell_*.c` public API helpers

These provide a structured C API over the parser/engine (mostly returning
`MCELL_STATUS`, 0 = success). They are what the MDL parser actions and the legacy
SWIG/pymcell layer call.

| File | Purpose | Key functions |
|---|---|---|
| `mcell_init.c` | state bring-up / config | `mcell_create`, `mcell_init_state` (`:156`), `mcell_init_simulation` (`:185`), `mcell_init_output` (`:396`), `mcell_set_partition`, `mcell_set_iterations`, `mcell_set_time_step` |
| `mcell_run.c` | run loop | `mcell_run_simulation` (`:339`), `mcell_run_iteration` (`:442`), `mcell_flush_data`, `mcell_print_final_statistics` |
| `mcell_reactions.c` | reactions | `mcell_add_reaction` (`:565`), `mcell_add_surface_reaction` (`:870`), `mcell_add_clamp`, `mcell_change_reaction_rate`, `mcell_create_reaction_rates` |
| `mcell_objects.c` | geometry | `mcell_create_poly_object` (`:172`), `mcell_create_instance_object`, `mcell_create_region` (`:1174`), vertex/connection/region list builders |
| `mcell_release.c` | release sites | `mcell_create_geometrical_release_site` (`:161`), `mcell_create_region_release`, `mcell_new_release_pattern` |
| `mcell_species.c` | species | `mcell_create_species` (`:47`), `mcell_add_to_species_list` |
| `mcell_viz.c` | viz output | `mcell_create_viz_output` (`:47`), `mcell_set_molecule_viz_state` |
| `mcell_react_out.c` | COUNT/TRIGGER output | `mcell_create_count` (`:200`), `mcell_new_output_request`, `mcell_get_counter_value` |
| `mcell_surfclass.c` | surface classes | `mcell_create_surf_class` (`:63`), `mcell_assign_surf_class_to_region` |

### 7.4 Central data structures

- `mcell_structs_shared.h` (~74 lines) — the dependency-light subset shared with `src4`
  C++ code: constants, direction bit flags, reaction-outcome sentinels
  (`RX_DESTROY`=0/`RX_A_OK`=1, `MAX_MATCHING_RXNS`=64), `enum viz_mode_t`. No struct
  definitions.
- `mcell_structs.h` (~86 KB) — the central god-header. Highlights:
  - **`struct volume`** (`:1052`) — master global state (partitions/subvolumes,
    geometry, reaction & species hashes, schedulers + per-partition storage, symbol
    tables, object trees `root_object`/`root_instance`, RNG, CLI args incl. the
    `use_mcell4`/`mdl2datamodel4`/`dump_mcell4` interop flags at `:1313-1377`).
  - **Molecules** (C-as-OOP shared layout): `abstract_molecule` (`:708`),
    `volume_molecule` (`:731`), `surface_molecule` (`:760`), `species` (`:549`).
  - **Reactions:** `rxn` (`:586`), `pathway` (`:645`), `product` (`:665`).
  - **Geometry:** `wall` (`:827`), `edge` (`:812`), `surface_grid` (`:885`),
    `geom_object` (`:1862`), `region` (`:1824`), `waypoint` (`:916`).
  - **Releases:** `release_site_obj` (`:1461`), `release_pattern` (`:1493`).
  - **Counting:** `output_block` (`:1644`), `output_set` (`:1667`), `counter` (`:1011`).

### 7.5 How MCell3 results feed MCell4

Already covered in §1.2: the parsed/initialized `volume` struct is passed to
`mcell4_convert_mcell3_volume` → `MCell3WorldConverter::convert` → MCell4 `World`, which
then runs via `mcell4_run_simulation` → `World::init_and_run_simulation`. MCell3 is the
*front-end*; MCell4 is the *engine*.

---

## 8. Entry Points

### 8.1 The `mcell` executable — `src/mcell.c`

`main()` (`mcell.c:33`) is short and linear:

1. `mcell_create()` (`:37`) — allocate the `MCELL_STATE` (= `struct volume`).
2. `mcell_argparse(argc, argv, state)` (`:41`) — parse CLI (wraps `argparse_init`).
3. `mcell_init_state` (`:56`), then `parse_input(state)` (`:68`) — **run the MDL parser**.
   On MCell4's MDL path (`-mcell4`, `-mdl2datamodel4`), `mcell4_check_vertex_indices(state)`
   (`:73-75`) then checks every wall's vertex indices and stops on one out of range (§6.2).
4. `mcell_init_simulation` (`:83`), checkpoint reads, `mcell_init_output` (`:91`).
5. **Engine branch** (`:98`):
   ```c
   if (state->use_mcell4 || state->mdl2datamodel4) {
       mcell4_convert_mcell3_volume(state);          // :99  -> build MCell4 World
       if (mdl2datamodel4) mcell4_convert_to_data_model(...);  // :104  export JSON & exit
       else mcell4_run_simulation(...);              // :109 -> run MCell4 engine
       mcell4_delete_world();                        // :112
   } else {
       mcell_run_simulation(state);                  // :115 -> legacy MCell3 engine
       mcell_print_stats();
   }
   ```

So **the executable chooses the engine purely from flags on the `volume` struct**:
default → MCell3 (`mcell_run_simulation`); `-mcell4`/`-n` → MCell4 converter + run;
`-mdl2datamodel4[viz]`/`-u`/`-a` → MCell4 converter that only exports a JSON data model
and exits.

### 8.2 `argparse.c`

`argparse_init(int argc, char *const argv[], struct volume *vol)` (`argparse.c:142`)
parses with `getopt_long_only` over `long_options[]` (`:50-72`), writing results directly
into the `volume` struct. Engine-selecting flags: `-mcell4`/`-n` → `vol->use_mcell4=1`
(`:347`); `-mdl2datamodel4`/`-u` and `-mdl2datamodel4viz`/`-a` → `vol->mdl2datamodel4`
(`:363/:368`); `-dump_mcell3`/`-dump_mcell4`/`-dump_mcell4_with_geometry` (`:351/:355/:359`);
`-rules`/`-r` → NFsim mode (`:286`, later `setupNFSim_c` at `:410`). The leftover
positional argument is the MDL filename (`:381-406`).

### 8.3 The `mcell4_so` Python module

`NB_MODULE(mcell, m)` is defined in `libmcell/api/bindings.cpp:177`; the module's
import name is **`mcell`**. The CMake target is `mcell4_so`
(`nanobind_add_module(mcell4_so ... libmcell/api/exports.cpp)`,
`mcell/CMakeLists.txt:497`), with its output name forced to `mcell` and suffix `.so`/`.pyd`
(`:573-579`). This module links `MCell::libmcell` + `nanobind-static` + `MCell::mcell4`
(the same engine the executable uses, with `MCell::geometry`, §6.10) plus BNG/JsonCpp/Nauty (`:563-569`). The binding details
(`define_pybinding_*`, code-generated wrappers) are covered by the libmcell document — for
this reference it is enough to note that `mcell4_so` is the Python entry point and drives
the *same* MCell4 `World` engine, just constructed directly from the Python API instead of
from an MDL file.

### 8.4 Summary: executable vs module

```
                ┌─────────────────────────────┐
  mcell.mdl ──► │ mcell EXECUTABLE             │
                │  MDL parse (MCell3, src/)    │
                │  -> struct volume            │
                │  -> mcell3_world_converter   │──┐
                └─────────────────────────────┘  │
                                                  ▼
                                       ┌──────────────────────┐
                                       │  MCell4 World engine │
                                       │  (src4/, MCell::mcell4)│
                                       │  scheduler + events  │
                                       │  + BNG::BNGEngine    │
                                       └──────────────────────┘
                                                  ▲
                ┌─────────────────────────────┐  │
  model.py ───► │ mcell.so  (mcell4_so)       │──┘
                │  Python API (libmcell/)     │
                │  builds World directly      │
                └─────────────────────────────┘
```

Both front-ends converge on the single shared MCell4 engine library `MCell::mcell4`. The
executable additionally carries the MCell3 MDL machinery and NFsim; the Python module
does not run NFsim and never touches MDL.
