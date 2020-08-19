Below is a list of variables created in the analysis.

| name | type | description | script | function | source | inputs |
| --- | --- | --- | --- | --- | --- | --- |
| rpt_side_cpcty | String (Categorical) | Reporting side capacity, whether buyer (B) or seller (S) | trace_filter | filter_agency_trades | TRACE | buy_cpcty_cd sell_cpcty_cd |
| ig | Bool | indicator variable: equals 1 when bond is rated IG | merge_trace_mergent | ig_classifier | MERGENT | RATING RATING_TYPE |


## Dates
| name | type | description | script | function | source | inputs |
| --- | --- | --- | --- | --- | --- | --- |
| trd_exctn_yr | Int64 | trade execution year | trace_clean_step_1 | trace_preprocesser | TRACE | trd_exctn_dt |
| trd_exctn_mo | Int64 | trade execution month | trace_clean_step_1 | trace_preprocesser | TRACE | trd_exctn_dt |
| trd_exctn_date | Date | trade execution date | trace_filter | filter_days_to_settlement | TRACE | trd_exctn_dt |
| stlmnt_date | Date | trade execution date | trace_filter | filter_days_to_settlement | TRACE | stlmnt_dt |
| rating_date | Date | date when rating was issued | merge_trace_mergent | get_mergent_fisd_df | MERGENT | RATING_DATE |
| issuance_date | Date | issuance date | merge_trace_mergent | compute_age_ttm | MERGENT | OFFERING_DATE |
| maturity_date | Date | maturity date | merge_trace_mergent | compute_age_ttm | MERGENT | MATURITY |

## Bond Characteristics
| name | type | description | script | function | source | inputs |
| --- | --- | --- | --- | --- | --- | --- |
| age | Date | age as of trd execution date | merge_trace_mergent | compute_age_ttm | MERGED | issuance_date trd_exctn_date  |
| age | Date | ttm as of trd execution date | merge_trace_mergent | compute_age_ttm | MERGED | trd_exctn_date maturity_date |
