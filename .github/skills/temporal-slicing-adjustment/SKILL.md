---
name: temporal-slicing-adjustment
description: 'Unified temporal slicing adjustment skill for BCNexus and similar OSeMOSYS or CLEWs workflows. Use when tracing or changing hour_grouping, n_clusters, TIMESLICE generation, representative-day clustering, temporal schema rewrites, clustered profile rewrites, workflow phase ordering, repo-specific BCNexus control paths, or how to port this strategy into another modelling framework.'
argument-hint: 'Describe the temporal slicing change, workflow entry point, or modelling framework you need guidance for.'
user-invocable: true
---

# Temporal Slicing Adjustment

Use this skill when an agent needs one source of truth for both:
- the repo-specific BCNexus implementation path
- the general OSeMOSYS or CLEWs workflow strategy that can be transplanted elsewhere

## Scope
- Repo-specific anchor: BCNexus.
- Transfer target: other OSeMOSYS or CLEWs workflows.
- Primary job: show where temporal slicing belongs in the workflow, how temporal tables are rewritten, and what a user must change to make the strategy flexible.

## Current Storage-Structure Limitation
This skill's repo-specific storage guidance is currently grounded in the storage structures used by BCNexus and the storage formulations documented by Delta E for temporally aggregated OSeMOSYS workflows.

Directly supported storage structures:
- Kotzur
- Niet

If the target workflow has other storage algorithms or custom storage formulations, the agent must ask about them explicitly and treat the storage-specific parts of the plan as partially uncertain unless the user provides the relevant structure.

Reference repositories:
- BCNexus: https://github.com/DeltaE/BC_Nexus
- Storage in OSeMOSYS: https://github.com/DeltaE/storage-in-OSeMOSYS

## How Agents Should Use This Skill
- If the task is inside BCNexus, start with the repo-specific control path and file anchors in this skill and its reference note.
- If the task is in another modelling framework, treat BCNexus as the worked example and then translate the same ordering into the target workflow.
- Keep these two layers separate in the answer: what is BCNexus-specific, and what is generally required in an OSeMOSYS or CLEWs workflow.

## Start Here
- `bcnexus/clews/runner.py`
- `bcnexus/clews/builder.py`
- `bcnexus/stages.py`
- `workflow/scripts/BCNexus.py`

See [workflow surfaces](./references/workflow-surfaces.md) for the concrete control points.

## Repo-Specific Control Path
In BCNexus, temporal slicing adjustment follows this path:

1. A caller passes `clustering_attributes` into `RunModel`.
2. `RunModel` initializes `BuildModel` with those attributes.
3. `BuildModel.get_clustering_attributes()` computes temporal metadata such as:
   - `blocks_per_day = 24 // hour_grouping`
   - `timeslices`
   - `daytypes`
   - `year_split`
   - `day_split`
4. `BuildModel.get_profiling_Params()` rewrites clustered demand and capacity-factor profiles.
5. `BuildModel.update_storage_case_temporal_schema()` rewrites the temporal CSV layer.
6. Only after that does `RunModel.stage_scenario()` apply non-temporal scenario overlays.
7. Only after both temporal shaping and scenario overlay does `RunModel.stage_datafile()` create the final datafile and hand it to preprocessing.

## Repo-Specific Versus Framework-General Rules

### Repo-specific in BCNexus
- `clustering_attributes` is the input contract the workflow already uses.
- `RunModel`, `BuildModel`, `stage_build()`, `stage_scenario()`, and `stage_datafile()` are the controlling execution surfaces.
- `get_profiling_Params()` and `update_storage_case_temporal_schema()` are the concrete rewrite steps for clustered profiles and temporal CSVs.
- `run_dir()` derives output branch names from the effective `TIMESLICE.csv` row count.
- The concrete storage-oriented temporal rewrites described here are aligned to the Niet and Kotzur structures used in BCNexus.

### General for OSeMOSYS or CLEWs workflows
- A workflow must have one source of truth for temporal metadata.
- The agent must first determine whether temporal slicing is a base-workflow step or a scenario axis.
- The agent must also determine whether the workflow has one storage algorithm or multiple storage algorithms.
- If multiple storage algorithms exist, the agent must ask whether the timeslice strategy is shared across them or whether each algorithm has its own temporal-storage mapping.
- If temporal slicing is not a scenario axis, temporal shaping usually happens before non-temporal scenario overlays.
- If temporal slicing is a scenario axis, the workflow may need separate temporal branches per scenario family before export and preprocessing.
- The solver-facing temporal tables must be rewritten from that metadata.
- Time-series inputs that depend on timeslices must be re-aggregated against the same structure.
- Datafile export and preprocessing must happen only after temporal and non-temporal shaping are complete.

## Workflow Position
This job belongs:
- after the base model inputs or templates exist
- before non-temporal scenario shifts
- before final datafile export
- before the preprocessing script runs on the exported model/data files

If someone inserts temporal slicing later than that, downstream tables can drift from the temporal structure the solver actually sees.

This default ordering applies when temporal slicing is a shared workflow step. The agent must not assume that for every framework. Some models treat temporal slicing as part of scenario branching itself. In that case, the agent should ask whether:
- temporal slicing varies by scenario
- scenario logic changes temporal structure, storage structure, or both
- temporal slicing should be computed before scenario overlay, after scenario overlay, or within each scenario branch

The correct entry point depends on those answers.

## What `update_storage_case_temporal_schema()` Does
Treat this method as the point where abstract clustering choices become solver-facing input tables.

It rewrites or rebuilds:
- `TIMESLICE.csv`
- `DAYTYPE.csv`
- `YearSplit.csv`
- storage chronology tables such as `DAYSCRO.csv`, `Conversionld.csv`, and `Conversionldc.csv` for Kotzur

The method relies on temporal metadata already computed from clustering, especially:
- representative days
- chronological sequence
- timeslice count
- day split and year split

## Procedure

### 1. Identify the entry point
Find where temporal settings enter the workflow.

In BCNexus, common entry points are:
- direct `RunModel(...)` construction
- `bcnexus/stages.py`
- `workflow/scripts/BCNexus.py`

Before choosing the entry point in another framework, ask:
- Is temporal slicing global for all runs, or scenario-specific?
- Is temporal slicing one of the scenario axes?
- Does scenario application change the temporal tables themselves, or only non-temporal values?
- Are there multiple storage algorithms in the workflow?
- If yes, do they share one temporal slicing path or require algorithm-specific temporal-storage rewrites?

Use the answers to decide whether the temporal entry point belongs:
- upstream of scenario application
- inside each scenario branch
- or downstream of a scenario selection step that determines temporal structure

### 2. Validate the temporal contract
Require at minimum:
- `clustering_attributes` is a dict
- `hour_grouping` is a positive integer
- `n_clusters` is a positive integer
- `24 % hour_grouping == 0` unless the framework intentionally supports uneven day partitioning

### 3. Compute temporal metadata before scenario overlays
The controlling logic should derive the effective temporal structure first.

At minimum compute:
- blocks per day
- representative periods
- effective timeslice count
- day split
- year split

### 4. Rewrite temporal tables
Materialize the temporal structure into the model input representation.

For CSV-based workflows this usually means rewriting tables like:
- `TIMESLICE`
- `DAYTYPE`
- `YearSplit`
- storage chronology mappings

If the workflow has multiple storage algorithms, identify whether each one needs a different set of storage chronology or conversion tables. The BCNexus-specific examples in this skill are only directly validated for Niet/Kotzur-style structures.

### 5. Rewrite clustered profiles
If the framework uses hourly demand, capacity-factor, inflow, or similar time series, aggregate them onto the new temporal structure before export.

### 6. Apply non-temporal scenario edits
Only after temporal tables exist should the workflow apply technology, demand, emissions, or other scenario overlays that are not themselves defining the temporal structure.

If scenario logic does define the temporal structure, revise this rule: the temporal rewrite must happen at the point where that scenario branch is known, and before export/preprocessing for that branch.

### 7. Export final model data and preprocess
Only after the temporal and scenario layers are both finalized should the workflow generate the final model input package and run preprocessing.

## If The Workflow Is Not Object-Oriented
Implement the same strategy as a linear pipeline.

Recommended step split:
1. `read_temporal_config()`
2. `compute_temporal_metadata()`
3. `rewrite_temporal_tables()`
4. `rewrite_clustered_profiles()`
5. `apply_scenario_overrides()`
6. `export_final_datafile()`
7. `run_preprocessing()`

The key rule is ordering, not class structure.

If temporal slicing is scenario-specific, adapt the linear pipeline to branch-aware ordering such as:
1. `read_scenario_and_temporal_config()`
2. `select_or_build_scenario_branch()`
3. `compute_temporal_metadata_for_branch()`
4. `rewrite_temporal_tables_for_branch()`
5. `rewrite_clustered_profiles_for_branch()`
6. `apply_remaining_non_temporal_overrides()`
7. `export_final_datafile()`
8. `run_preprocessing()`

## What To Tell Another Agent
Tell the agent to use this skill in two passes:

1. Repo-specific pass
   - Identify whether the target is BCNexus.
   - If yes, trace the actual file and stage boundaries in this repository.

2. Framework-general pass
   - Abstract the workflow into temporal metadata computation, temporal table rewriting, clustered profile rewriting, scenario overlay, export, and preprocessing.
   - Explicitly decide whether temporal slicing is before scenario overlay, after scenario overlay, or part of the scenario branch itself.
   - Explicitly ask whether multiple storage algorithms exist and whether the storage-specific temporal rewrites are shared or algorithm-specific.
   - Re-express those steps in the target framework's structure.

The response should clearly label which guidance is specific to BCNexus and which guidance is portable to other OSeMOSYS or CLEWs implementations.

## Quality Checks
- Does the workflow have one clear source of truth for effective timeslices?
- Did the agent explicitly determine whether temporal slicing is a shared workflow step or a scenario axis?
- Did the agent explicitly determine whether storage handling is single-algorithm or multi-algorithm?
- If storage algorithms extend beyond Niet/Kotzur, did the plan clearly mark the storage-specific uncertainty or ask for more structure?
- Are temporal tables rewritten at the correct point relative to scenario application for this specific framework?
- Are clustered profiles rebuilt against the same temporal structure?
- Does export happen only after both temporal and non-temporal edits are complete?
- Do plotting and output paths use the effective timeslice count, not a stale hard-coded number?

## Suggested Output
Return:

### Repo-Specific Guidance
- The exact BCNexus files, stages, or functions involved when the target is this repository.

### Framework-General Guidance
- The portable OSeMOSYS or CLEWs workflow rules that should be preserved in another codebase.

### Workflow Position
- Where temporal slicing belongs in the target workflow.

### Control Path
- Which functions, scripts, or stages compute and materialize the temporal structure.

### Required Changes
- The minimum implementation steps to add flexible temporal slicing.

### Validation
- The narrowest checks that prove the workflow is wired correctly.