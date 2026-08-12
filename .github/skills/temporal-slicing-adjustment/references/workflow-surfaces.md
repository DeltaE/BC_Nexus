# Workflow Surfaces For Temporal Slicing Adjustment

Use these files first when teaching or implementing temporal slicing adjustment in BCNexus.

## Core execution path

- `bcnexus/clews/runner.py`
  - `RunModel.__init__()` receives `clustering_attributes`.
  - `stage_build()` establishes the temporal structure.
  - `stage_scenario()` applies non-temporal overlays afterward.
  - `stage_datafile()` exports the final data bundle before preprocessing.

- `bcnexus/clews/builder.py`
  - `get_clustering_attributes()` computes temporal metadata.
  - `get_profiling_Params()` rewrites clustered profile inputs.
  - `update_storage_case_temporal_schema()` rewrites temporal CSVs.

## Workflow passthrough

- `bcnexus/stages.py`
  - Passes `hour_grouping` and `n_clusters` into `RunModel`.

- `workflow/scripts/BCNexus.py`
  - Holds `run_attributes` and local temporal validation.
  - Contains a plotting-timeslice calculation that should be checked for drift.

## Transfer rule

When porting this strategy to another framework, preserve the same sequence:

1. receive temporal controls
2. compute temporal metadata
3. rewrite temporal tables
4. rewrite clustered profiles
5. apply non-temporal scenario changes
6. export datafile
7. run preprocessing
