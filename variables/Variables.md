## Variables created in the analysis

### Dates
| name           | type  | description                 | script              | function                  | source  | inputs        |
|----------------|-------|-----------------------------|---------------------|---------------------------|---------|---------------|
| trd_exctn_yr   | Int64 | trade execution year        | trace_clean_step_1  | trace_preprocesser        | TRACE   | trd_exctn_dt  |
| trd_exctn_qtr  | Int64 | trade execution quarter     | trace_clean_step_1  | trace_preprocesser        | TRACE   | trd_exctn_dt  |
| trd_exctn_mo   | Int64 | trade execution month       | trace_clean_step_1  | trace_preprocesser        | TRACE   | trd_exctn_dt  |
| trd_exctn_date | Date  | trade execution date        | trace_filter        | filter_days_to_settlement | TRACE   | trd_exctn_dt  |
| stlmnt_date    | Date  | trade execution date        | trace_filter        | filter_days_to_settlement | TRACE   | stlmnt_dt     |
| rating_date    | Date  | date when rating was issued | merge_trace_mergent | get_mergent_fisd_df       | MERGENT | RATING_DATE   |
| issuance_date  | Date  | issuance date               | merge_trace_mergent | compute_age_ttm           | MERGENT | OFFERING_DATE |
| maturity_date  | Date  | maturity date               | merge_trace_mergent | compute_age_ttm           | MERGENT | MATURITY      |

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
| name        | type    | description                                                              | script              | function        | source  | inputs                                                               |
| ---         | ---     | ---                                                                      | ---                 | ---             | ---     | ---                                                                  |
| usd         | Bool    | `1` if bond is dollar-denominated, `0` otherwise                         | mergent_filter      |                 | MERGENT | FOREIGN_CURRENCY                                                     |
| corp_bond   | Bool    | `1` if BOND_TYPE is a US Corporate, `0` otherwise                        | mergent_filter      |                 | MERGENT | BOND_TYPE                                                            |
| mtn         | Bool    | `1` if MTN flag is "Y", `0` otherwise                                    | mergent_filter      |                 | MERGENT | MTN                                                                  |
| subseq_data | Bool    | `1` if SUBSEQUENT_DATA flag is "Y", `0` otherwise                        | mergent_filter      |                 | MERGENT | SUBSEQUENT_DATA                                                      |
| cov_data    | Bool    | `1` if any covenant variable is non-missing, `0` otherwise               | mergent_filter      |                 | MERGENT | [Covenant variables](Covenant-Categories)                            |
| covenant    | Bool    | `1` if any covenant group variable is `true`, `0` otherwise              | mergent_filter      |                 | MERGENT | [Covenant variables](Covenant-Categories)                            |
| convertible | Bool    | `1` if any convertible variable is non-missing and not "N", `0`otherwise | mergent_filter      |                 | MERGENT | variables in the CONVERTIBLE and CONVERTIBLE_ADDITIONAL_TERMS tables |
| ig          | Bool    | `1` when bond is rated IG, `0` otherwise                                 | merge_trace_mergent | ig_classifier   | MERGENT | RATING RATING_TYPE                                                   |
| age         | Float64 | age as of trd execution date                                             | merge_trace_mergent | compute_age_ttm | MERGED  | issuance_date trd_exctn_date                                         |
| ttm         | Float64 | ttm as of trd execution date                                             | merge_trace_mergent | compute_age_ttm | MERGED  | trd_exctn_date maturity_date                                         |


### Covenant Groups 
See: [Covenant categories](Covenant-Categories)
