Welcome to the bond-data wiki!

1. [Repo structure](Repo-Structure)
2. [List of variables created in the analysis](List-of-Variables)
3. [A note on parallelization](Parallelization)
4. [Processing the TRACE data](Processing-the-TRACE-data)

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

Parallel jobs: see [Parallelization](Parallelization)