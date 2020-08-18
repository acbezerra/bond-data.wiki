Welcome to the bond-data wiki!

# Repo Structure
```
bond-data
├── data
│   ├── MERGED
│   ├── MERGENT
│   └── TRACE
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
# TRACE Data
- Raw files are quarterly files stored in ./data/TRACE
- TRACE data is cleaned in 3 steps, adapted from (REFERENCE)

# Variables
| name | type | description | script | function | source | inputs |
| --- | --- | --- | --- | --- | --- | --- |
| trd_exctn_yr | Int64 | trade execution year | trace_clean_step_1 | trace_preprocesser | TRACE | trd_exctn_dt |
| trd_exctn_mo | Int64 | trade execution month | trace_clean_step_1 | trace_preprocesser | TRACE | trd_exctn_dt |

## Step 1 - trace_clean_step_1.jl
1. Deletes TRACE transaction records with missing cusips;
2. Splits data files into cancelled, reversed and original trade records dataframes by year/quarter.