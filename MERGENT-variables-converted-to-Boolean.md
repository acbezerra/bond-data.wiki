- [Bond Protective](#bond-protective-table)
- [Convertible](#convertible-table)
- [Coupon Info](#coupon-info-table)
- [Issue](#issue-table)

## BOND PROTECTIVE Table
| name                           | type | description | script            | function       | source  | inputs                         |
|--------------------------------|------|-------------|-------------------|----------------|---------|--------------------------------|
| NEGATIVE_PLEDGE_COVENANT       | Bool |             | mergent_filter.jl | bool_converter | MERGENT | NEGATIVE_PLEDGE_COVENANT       |
| COVENANT_DEFEAS_WO_TAX_CONSEQ  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | COVENANT_DEFEAS_WO_TAX_CONSEQ  |
| LEGAL_DEFEASANCE               | Bool |             | mergent_filter.jl | bool_converter | MERGENT | LEGAL_DEFEASANCE               |
| DEFEASANCE_WO_TAX_CONSEQ       | Bool |             | mergent_filter.jl | bool_converter | MERGENT | DEFEASANCE_WO_TAX_CONSEQ       |
| CROSS_DEFAULT                  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CROSS_DEFAULT                  |
| CROSS_ACCELERATION             | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CROSS_ACCELERATION             |
| CHANGE_CONTROL_PUT_PROVISIONS  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CHANGE_CONTROL_PUT_PROVISIONS  |
| RATING_DECLINE_TRIGGER_PUT     | Bool |             | mergent_filter.jl | bool_converter | MERGENT | RATING_DECLINE_TRIGGER_PUT     |
| DECLINING_NET_WORTH            | Bool |             | mergent_filter.jl | bool_converter | MERGENT | DECLINING_NET_WORTH            |
| AFTER_ACQUIRED_PROPERTY_CLAUSE | Bool |             | mergent_filter.jl | bool_converter | MERGENT | AFTER_ACQUIRED_PROPERTY_CLAUSE |
| ECONOMIC_COV_DEF               | Bool |             | mergent_filter.jl | bool_converter | MERGENT | ECONOMIC_COV_DEF               |
| ASSET_SALE_CLAUSE              | Bool |             | mergent_filter.jl | bool_converter | MERGENT | ASSET_SALE_CLAUSE              |


## CONVERTIBLE Table
| name                   | type | description | script            | function       | source  | inputs                 |
|------------------------|------|-------------|-------------------|----------------|---------|------------------------|
| DILUTION_PROTECTION    | Bool |             | mergent_filter.jl | bool_converter | MERGENT | DILUTION_PROTECTION    |
| CONV_REDEMP_EXCEPTION  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CONV_REDEMP_EXCEPTION  |
| CONDITIONAL_CONV_TERMS | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CONDITIONAL_CONV_TERMS |
| SOFT_CALL_MAKE_WHOLE   | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SOFT_CALL_MAKE_WHOLE   |
| PEPS                   | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PEPS                   |
| PERCS                  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PERCS                  |
| CONVERT_ON_CAL         | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CONVERT_ON_CAL         |


## COUPON INFO Table
| name        | type | description | script            | function       | source  | inputs      |
|-------------|------|-------------|-------------------|----------------|---------|-------------|
| PAY_IN_KIND | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PAY_IN_KIND |


## ISSUE Table
| name                | type | description | script            | function       | source  | inputs              |
|---------------------|------|-------------|-------------------|----------------|---------|---------------------|
| MATURITY            | Bool |             | mergent_filter.jl | bool_converter | MERGENT | DILUTION_PROTECTION |
| SECURITY_PLEDGE     | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SECURITY_PLEDGE     |
| ENHANCEMENT         | Bool |             | mergent_filter.jl | bool_converter | MERGENT | ENHANCEMENT         |
| CONVERTIBLE         | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CONVERTIBLE         |
| ASSET_BACKED        | Bool |             | mergent_filter.jl | bool_converter | MERGENT | ASSET_BACKED        |
| RULE_144A           | Bool |             | mergent_filter.jl | bool_converter | MERGENT | RULE_144A           |
| COVENANTS           | Bool |             | mergent_filter.jl | bool_converter | MERGENT | COVENANTS           |
| DEFEASANCE_TYPE     | Bool |             | mergent_filter.jl | bool_converter | MERGENT | DEFEASANCE_TYPE     |
| REDEEMABLE          | Bool |             | mergent_filter.jl | bool_converter | MERGENT | REDEEMABLE          |
| REFUND_PROTECTION   | Bool |             | mergent_filter.jl | bool_converter | MERGENT | REFUND_PROTECTION   |
| PUTABLE             | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PUTABLE             |
| PRIVATE_PLACEMENT   | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PRIVATE_PLACEMENT   |
| PERPETUAL           | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PERPETUAL           |
| EXCHANGEABLE        | Bool |             | mergent_filter.jl | bool_converter | MERGENT | EXCHANGEABLE        |
| FUNGIBLE            | Bool |             | mergent_filter.jl | bool_converter | MERGENT | FUNGIBLE            |
| REGISTRATION_RIGHTS | Bool |             | mergent_filter.jl | bool_converter | MERGENT | REGISTRATION_RIGHTS |
| PREFERRED_SECURIT   | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PREFERRED_SECURIT   | 
