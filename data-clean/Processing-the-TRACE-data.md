- Raw files are quarterly files stored in ./data/TRACE/raw
- TRACE data is cleaned in 3 steps, adapted from (REFERENCE)

## TRACE Cleanup - Step 1
1. Deletes TRACE transaction records with missing cusips;
2. Splits data files into cancelled, reversed and original trade records dataframes by year/quarter;
3. Saves files in `./data/TRACE/pre-processed/` dir.

Script: trace_clean_step_1.jl

Parallel jobs: see [Parallelization](Parallelization)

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

Parallel jobs: see [Parallelization](Parallelization)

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

Parallel jobs: see [Parallelization](Parallelization)
