- [Bond Protective](#bond-protective-table)
- [Convertible](#convertible-table)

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

