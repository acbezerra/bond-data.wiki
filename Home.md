Welcome to the bond-data wiki!

# Repo Structure
```
bond-data
├── data
│   ├── MERGED
│   ├── MERGENT
│   └── TRACE
│   │   ├── filtered
│   │   ├── pre-processed
│   │   ├── processed
│   │   ├── raw
│   │   └── zip-files
├── data-scripts
│   ├── merge_trace_mergent.jl
│   ├── merge_trace_mergent.sh
│   ├── trace_clean_step_1.jl
│   ├── trace_clean_step_1.sh
│   ├── trace_clean_step_2.jl
│   ├── trace_clean_step_3.jl
│   ├── trace_clean_step_3.sh
│   ├── trace_filter.jl
│   └── trace_filter.sh
├── module
│   ├── data_module.jl
│   └── trace_mergent_cols.jl
├── module_loader.sh
└── corp_bond_data.jl
```
# Variables
| name | type | description | script | function | source | inputs |
| --- | --- | --- | --- | --- | --- | --- |
| trd_exctn_yr | Int64 | trade execution year | trace_clean_step_1 | trace_preprocesser | TRACE | trd_exctn_dt |
| trd_exctn_mo | Int64 | trade execution month | trace_clean_step_1 | trace_preprocesser | TRACE | trd_exctn_dt |

# TRACE Data
- Raw files are quarterly files stored in ./data/TRACE/raw
- TRACE data is cleaned in 3 steps, adapted from (REFERENCE)

## TRACE Cleanup - Step 1
1. Deletes TRACE transaction records with missing cusips;
2. Splits data files into cancelled, reversed and original trade records dataframes by year/quarter;
3. Saves files to ./data/TRACE/pre-processed/ dir.

Script: trace_clean_step_1.jl
- The script must be run once for every raw quarterly file. 
- This is automated by the trace_clean_step_1.sh, which will add the jobs to the queue on a cluster system.
  - Allows for parallelization;
  - User must adjust the number of virtual processors and amount of memory required per node to match the system's capabilities.

## TRACE Cleanup - Step 2
Done to ensure cancellations and reversals reported in subsequent quarters can be matched.
1. Loads quarterly files produced in the TRACE Cleanup Step 1;
2. Groups the quarterly records of cancelled and reversed trades by year;
3. Saves cancelled and reversed dataframes' yearly files in ./data/TRACE/pre-processed/ dir.

Script: trace_clean_step_2.jl

## TRACE Cleanup - Step 3


Script: trace_clean_step_3.jl
- The script must be run once for every raw quarterly file. 
- This is automated by the trace_clean_step_3.sh, which will add the jobs to the queue on a cluster system.
  - Allows for parallelization;
  - User must adjust the number of virtual processors and amount of memory required per node to match the system's capabilities.