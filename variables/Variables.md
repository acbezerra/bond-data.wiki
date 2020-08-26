## MERGENT variables
See: [MERGENT variables converted to Boolean](MERGENT-variables-converted-to-Boolean)


# Dollar-Denominated US Corporate Bonds with Missing Covenant Data
Data computed for MERGENT FISD sample of bonds maturing after December 2011. 

| Sample                                                           | Total        | Missing Covenant Data | \%          | Missing Subsequent Data | \%                    |
| ------:                                                          | -----------: | ------------------:   | ----------: | -----------:            | --------------------: |
| All (USD) US Corporate Bonds                                     | 138,833      | 117,182               | 84.41       | 28,084                  | 20.23                 |
| Excluding MTNs                                                   | 33,502       | 21,533                | 64.27       | 10,306                  | 30.76                 |
| Excluding MTNs and bonds w/ missing covenant data                | 11,969       | 11,969                | 100.00      | 5,540                   | 46.29                 |
| Excluding MTNs and bonds w/ missing covenant AND subsequent data | 27,962       | 6,429                 | 22.99       | 4,766                   | 17.04                 |


## Variables created in the analysis

### Dates
 name           | type  | description                 | script              | function                  | source  | inputs 
 -------------- | ----- | --------------------------- | ------------------- | ------------------------- | ------- | ------------
 trd_exctn_yr   | Int64 | trade execution year        | trace_clean_step_1  | trace_preprocesser        | TRACE   | trd_exctn_dt
 trd_exctn_mo   | Int64 | trade execution month       | trace_clean_step_1  | trace_preprocesser        | TRACE   | trd_exctn_dt
 trd_exctn_date | Date  | trade execution date        | trace_filter        | filter_days_to_settlement | TRACE   | trd_exctn_dt
 stlmnt_date    | Date  | trade execution date        | trace_filter        | filter_days_to_settlement | TRACE   | stlmnt_dt
 rating_date    | Date  | date when rating was issued | merge_trace_mergent | get_mergent_fisd_df       | MERGENT | RATING_DATE
 issuance_date  | Date  | issuance date               | merge_trace_mergent | compute_age_ttm           | MERGENT | OFFERING_DATE
 maturity_date  | Date  | maturity date               | merge_trace_mergent | compute_age_ttm           | MERGENT | MATURITY

### Trades Characteristics
 name | type | description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | script | function | source | inputs
 --- | --- | --- | --- | --- | --- | ---
 rpt_side_cpcty | String (Categorical) | Reporting side capacity, whether buyer (B) or seller (S) | trace_filter | filter_agency_trades | TRACE | buy_cpcty_cd sell_cpcty_cd
 volg1 | Bool | trade size in `[0, 100k)`  | merge_trace_mergent | compute_trade_size_cats | TRACE | entrd_vol_qt
 volg2 | Bool | trade size in `[100k, 1M)` | merge_trace_mergent | compute_trade_size_cats | TRACE | entrd_vol_qt
 volg3 | Bool | trade size in `[1M, 5M)`   | merge_trace_mergent | compute_trade_size_cats | TRACE | entrd_vol_qt
 volg4 | Bool | trade size in `[5M, 10M)`  | merge_trace_mergent | compute_trade_size_cats | TRACE | entrd_vol_qt
 volg5 | Bool | trade size in `[10M, 25M)` | merge_trace_mergent | compute_trade_size_cats | TRACE | entrd_vol_qt
 volg6 | Bool | trade size `>= 25M`        | merge_trace_mergent | compute_trade_size_cats | TRACE | entrd_vol_qt

### Bond Characteristics
| name | type | description | script | function | source | inputs |
| --- | --- | --- | --- | --- | --- | --- |
| ig | Bool | indicator variable: equals 1 when bond is rated IG | merge_trace_mergent | ig_classifier | MERGENT | RATING RATING_TYPE |
| age | Float64 | age as of trd execution date | merge_trace_mergent | compute_age_ttm | MERGED | issuance_date trd_exctn_date |
| ttm | Float64 | ttm as of trd execution date | merge_trace_mergent | compute_age_ttm | MERGED | trd_exctn_date maturity_date |
