- [Bond Protective](#bond-protective)
- [Convertible](#convertible)
- [Coupon Info](#coupon-info)
- [Issue](#issue)
- [Issuer](#issuer)
- [Issuer Restrictive](#issuer-restrictive)
- [Rating](#rating)
- [Subs Restrictive](#subs-restrictive)

## BOND PROTECTIVE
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


## CONVERTIBLE
| name                   | type | description | script            | function       | source  | inputs                 |
|------------------------|------|-------------|-------------------|----------------|---------|------------------------|
| DILUTION_PROTECTION    | Bool |             | mergent_filter.jl | bool_converter | MERGENT | DILUTION_PROTECTION    |
| CONV_REDEMP_EXCEPTION  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CONV_REDEMP_EXCEPTION  |
| CONDITIONAL_CONV_TERMS | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CONDITIONAL_CONV_TERMS |
| SOFT_CALL_MAKE_WHOLE   | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SOFT_CALL_MAKE_WHOLE   |
| PEPS                   | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PEPS                   |
| PERCS                  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PERCS                  |
| CONVERT_ON_CALL        | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CONVERT_ON_CALL         |


## COUPON INFO
| name        | type | description | script            | function       | source  | inputs      |
|-------------|------|-------------|-------------------|----------------|---------|-------------|
| PAY_IN_KIND | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PAY_IN_KIND |


## ISSUE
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
| PREFERRED_SECURITY  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PREFERRED_SECURITY  |

## ISSUER 
| name          | type | description | script            | function       | source  | inputs        |
|---------------|------|-------------|-------------------|----------------|---------|---------------|
| IN_BANKRUPTCY | Bool |             | mergent_filter.jl | bool_converter | MERGENT | IN_BANKRUPTCY |

## ISSUER RESTRICTIVE 
| name                          | type | description | script            | function       | source  | inputs                        |
|-------------------------------|------|-------------|-------------------|----------------|---------|-------------------------------|
| CONSOLIDATION_MERGER          | Bool |             | mergent_filter.jl | bool_converter | MERGENT | CONSOLIDATION_MERGER          |
| DIVIDENDS_RELATED_PAYMENTS_IS | Bool |             | mergent_filter.jl | bool_converter | MERGENT | DIVIDENDS_RELATED_PAYMENTS_IS |
| FUNDED_DEBT_IS                | Bool |             | mergent_filter.jl | bool_converter | MERGENT | FUNDED_DEBT_IS                |
| INDEBTEDNESS_IS               | Bool |             | mergent_filter.jl | bool_converter | MERGENT | INDEBTEDNESS_IS               |
| INVESTMENTS                   | Bool |             | mergent_filter.jl | bool_converter | MERGENT | INVESTMENTS                   |
| LIENS_IS                      | Bool |             | mergent_filter.jl | bool_converter | MERGENT | LIENS_IS                      |
| MAINTENANCE_NET_WORTH         | Bool |             | mergent_filter.jl | bool_converter | MERGENT | MAINTENANCE_NET_WORTH         |
| RESTRICTED_PAYMENTS           | Bool |             | mergent_filter.jl | bool_converter | MERGENT | RESTRICTED_PAYMENTS           |
| SALES_LEASEBACK_IS            | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SALES_LEASEBACK_IS            |
| SALE_ASSETS                   | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SALE_ASSETS                   |
| SENIOR_DEBT_ISSUANCE          | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SENIOR_DEBT_ISSUANCE          |
| STOCK_ISSUANCE_ISSUER         | Bool |             | mergent_filter.jl | bool_converter | MERGENT | STOCK_ISSUANCE_ISSUER         |
| STOCK_TRANSFER_SALE_DISP      | Bool |             | mergent_filter.jl | bool_converter | MERGENT | STOCK_TRANSFER_SALE_DISP      |
| SUBORDINATED_DEBT_ISSUANCE    | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SUBORDINATED_DEBT_ISSUANCE    |
| TRANSACTION_AFFILIATES        | Bool |             | mergent_filter.jl | bool_converter | MERGENT | TRANSACTION_AFFILIATES        |
| NET_EARNINGS_TEST_ISSUANCE    | Bool |             | mergent_filter.jl | bool_converter | MERGENT | NET_EARNINGS_TEST_ISSUANCE    |
| FIXED_CHARGE_COVERAGE_IS      | Bool |             | mergent_filter.jl | bool_converter | MERGENT | FIXED_CHARGE_COVERAGE_IS      |
| LEVERAGE_TEST_IS              | Bool |             | mergent_filter.jl | bool_converter | MERGENT | LEVERAGE_TEST_IS              |

## RATING 
| name            | type | description | script            | function       | source  | inputs          |
|-----------------|------|-------------|-------------------|----------------|---------|-----------------|
| INVESTMENT_GRAD | Bool |             | mergent_filter.jl | bool_converter | MERGENT | INVESTMENT_GRAD |

## SUBS RESTRICTIVE
| name                           | type | description | script            | function       | source  | inputs                         |
|--------------------------------|------|-------------|-------------------|----------------|---------|--------------------------------|
| COVENANT                       | Bool |             | mergent_filter.jl | bool_converter | MERGENT | COVENANT                       |
| DIVIDENDS_RELATED_PAYMENTS_SUB | Bool |             | mergent_filter.jl | bool_converter | MERGENT | DIVIDENDS_RELATED_PAYMENTS_SUB |
| BORROWING_RESTRICTED           | Bool |             | mergent_filter.jl | bool_converter | MERGENT | BORROWING_RESTRICTED           |
| FUNDED_DEBT_SUB                | Bool |             | mergent_filter.jl | bool_converter | MERGENT | FUNDED_DEBT_SUB                |
| INDEBTEDNESS_SUB               | Bool |             | mergent_filter.jl | bool_converter | MERGENT | INDEBTEDNESS_SUB               |
| STOCK_ISSUANCE                 | Bool |             | mergent_filter.jl | bool_converter | MERGENT | STOCK_ISSUANCE                 |
| PREFERRED_STOCK_ISSUANCE       | Bool |             | mergent_filter.jl | bool_converter | MERGENT | PREFERRED_STOCK_ISSUANCE       |
| INVESTMENTS_UNRESTRICTED_SUBS  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | INVESTMENTS_UNRESTRICTED_SUBS  |
| SALE_XFER_ASSETS_UNRESTRICTED  | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SALE_XFER_ASSETS_UNRESTRICTED  |
| SUBSIDIARY_REDESIGNATION       | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SUBSIDIARY_REDESIGNATION       |
| SUBSIDIARY_GUARANTEE           | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SUBSIDIARY_GUARANTEE           |
| SALES_LEASEBACK_SUB            | Bool |             | mergent_filter.jl | bool_converter | MERGENT | SALES_LEASEBACK_SUB            |
| LIENS_SUB                      | Bool |             | mergent_filter.jl | bool_converter | MERGENT | LIENS_SUB                      |
| FIXED_CHARGE_COVERAGE_SUB      | Bool |             | mergent_filter.jl | bool_converter | MERGENT | FIXED_CHARGE_COVERAGE_SUB      |
| LEVERAGE_TEST_SUB              | Bool |             | mergent_filter.jl | bool_converter | MERGENT | LEVERAGE_TEST_SUB              |