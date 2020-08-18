Welcome to the bond-data wiki!

# Repo Structure
```
bond-data
├── data
│   ├── MERGED
│   ├── MERGENT
│   └── TRACE
│       ├── filtered
│       ├── pre-processed
│       ├── processed
│       └── raw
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
| rpt_side_cpcty | String (Categorical) | Reporting side capacity, whether buyer (B) or seller (S) | trace_filter | filter_agency_trades | TRACE | buy_cpcty_cd sell_cpcty_cd |
| trd_exctn_date | Date | trade execution date | trace_filter | filter_days_to_settlement | TRACE | trd_exctn_dt |
| stlmnt_date | Date | trade execution date | trace_filter | filter_days_to_settlement | TRACE | stlmnt_dt |
| rating_date | Date | date when rating was issued | merge_trace_mergent | get_mergent_fisd_df | MERGENT | RATING_DATE |
| ig | Bool | indicator variable: equals 1 when bond is rated IG | merge_trace_mergent | ig_classifier | MERGENT | RATING RATING_TYPE |

# Parallelization
Scripts that must be run once for every quarterly file can be parallelized. 
- The correspoding shell scripts will add the jobs to the queue on a cluster system.
- User must adjust the number of virtual processors and amount of memory required per node to match the system's capabilities.

# TRACE Data
- Raw files are quarterly files stored in ./data/TRACE/raw
- TRACE data is cleaned in 3 steps, adapted from (REFERENCE)

## TRACE Cleanup - Step 1
1. Deletes TRACE transaction records with missing cusips;
2. Splits data files into cancelled, reversed and original trade records dataframes by year/quarter;
3. Saves files in `./data/TRACE/pre-processed/` dir.

Script: trace_clean_step_1.jl

Parallel jobs: see [Parallelization](#parallelization)

## TRACE Cleanup - Step 2
Done to ensure cancellations and reversals reported in subsequent quarters can be matched.
1. Loads quarterly files produced in the TRACE Cleanup Step 1;
2. Groups the quarterly records of cancelled and reversed trades by year;
3. Saves cancelled and reversed dataframes' yearly files in `./data/TRACE/pre-processed/` dir.

Script: trace_clean_step_2.jl

## TRACE Cleanup - Step 3
1. Removes cancelled trades and their corresponding original reports;
2. Removes reversals with missing `original message sequence number`;
3. Removes reversals and their corresponding original reports.
4. Saves processed files in `./data/TRACE/processed/` dir.

Script: trace_clean_step_3.jl

Parallel jobs: see [Parallelization](#parallelization)

## TRACE Filter
For each processed quarterly file:
1. Optionally removes non-commissioned agency trades. (default: no)
2. Removes the buyer-side reports of interdealer trades (avoids double-counting);
3. Optionally removes the following types of reports (default: yes):
   1. Trades executed on an when-issued basis;
   2. Trades executed under special conditions;
   3. Reports where the price is a weighted-average price;
   4. AGU/Locked-in trades;
   5. Trades of non-corporate securities.
4. Removes reports of trades with non-standard period of settlement:
   - Approximately 97% of the trades were settled within 5/6 days from execution in 2013;
   - Script removes all reports of trades with a period of settlement greater than 6 days.
5. Saves filtered dataframes in `./data/TRACE/filtered/` dir.

Script: trace_filter.jl

Parallel jobs: see [Parallelization](#parallelization)

# Merging TRACE and MERGENT FISD datasets
For each quarter in the TRACE dataset:

## Merge the Bond Issue and Ratings datasets from MERGENT FISD
1. Loads the MERGENT Bond Issue dataset in `./data/MERGENT` dir.;
    - Removes non-perpetual bonds with missing maturity date;
    - Removes bonds with maturity prior to 2011-12-31.
2. Loads the MERGENT Ratings dataset in `./data/MERGENT` dir.;
    - Optionally, keeps only the entries with a rating from Moody's or S&P; (default: yes)
3. Merges the Ratings and Bond Issue dataframes by matching entries on the "BOND_ID" variable;
    - Optionally, computes the rate of success. (default: yes)
4. Optionally compares stats of the pre- and post-filter MERGENT datasets; (default: yes)
    - \# observations (rows) before and after filtering ratings;
    - \# unique CUSIPs before and after filtering ratings;
    - \% observations with missing rating type data.

## Merge TRACE and Mergent dataframes

### Step 1 - Create Index 
1. Loads the filtered TRACE dataframes;
2. Constructs index of matches:
    1. Works with subsets of the dataframes:
        - From TRACE: `cusip_id`, `trd_exctn_date`
        - From MERGENT: `COMPLETE_CUSIP`, `rating_date` and `RATING_TYPE`
    2. Merges the sub-datasets on CUSIP;
    3. For each cusip and trade execution date, keeps only the most recent rating date;
        - When there is more than one rating type per rating date (Moody's and S&P), keeps only the Moody's rating.

### Step 2 - Run diagnostics
1. Computes merge stats:
    - TRACE/MERGENT matched CUSIPs ratio;
    - Conditional success rate: conditional on the initial matching by cusip, computes the share of (cusip, trade_exctn_date) pairs for which rating data are avaiable.

### Step 3 - Merge TRACE and MERGENT Datasets
1. Merges index with trace dataframe on `CUSIP` and `trade execution date`;
2. Merges the resulting dataframe with the MERGENT dataframe on `CUSIP`, `rating date` and `rating type`;
3. Classifies bonds as IG or HY.
4. Saves merged quarterly dataframes in `./data/MERGED/` dir.


Script: merge_trace_mergent.jl

Parallel jobs: see [Parallelization](#parallelization)