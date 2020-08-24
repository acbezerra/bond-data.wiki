
## Payouts 
   
### 1. Dividend pmnt. restrs. 
| Variable                       | TABLE                  | Type |
|--------------------------------|------------------------|------|
| DIVIDENDS_RELATED_PAYMENTS_IS  | ISSUER RESTRICTIVE     | Bool |
| DIVIDENDS_RELATED_PAYMENTS_SUB | SUBSIDIARY RESTRICTIVE | Bool |

### 2. Share repurchase restrs 
| Variable                      | TABLE                 | Type |
|-------------------------------|-----------------------|------| 
| RESTRICTED_PAYMENTS           | ISSUER RESTRICTIVE    | Bool |
| ECONOMIC_COV_DEF              | BONDHOLDER PROTECTIVE | Bool |
| COVENANT_DEFEAS_WO_TAX_CONSEQ | BONDHOLDER PROTECTIVE | Bool |
| LEGAL_DEFEASANCE              | BONDHOLDER PROTECTIVE | Bool |
| DEFEASANCE_WO_TAX_CONSEQ      | BONDHOLDER PROTECTIVE | Bool |

## Financing Act.

### 3. Funded debt restrs
| Variable                       | TABLE                  | Type |
|--------------------------------|------------------------|------|
| FUNDED_DEBT_IS                 | ISSUER RESTRICTIVE     | Bool |
| FUNDED_DEBT_SUB                | SUBSIDIARY RESTRICTIVE | Bool |

### 4. Subordinate debt restrs
| Variable                       | TABLE                  | Type |
|--------------------------------|------------------------|------|
| SUBORDINATED_DEBT_ISSUANCE     | ISSUER RESTRICTIVE     | Bool |

### 5. Senior debt restrs 
| Variable             | TABLE              | Type |
|----------------------|--------------------|------|
| SENIOR_DEBT_ISSUANCE | ISSUER RESTRICTIVE | Bool |

### 6. Secured debt restrs 
| Variable                       | TABLE                  | Type |
|--------------------------------|------------------------|------|
| NEGATIVE_PLEDGE_COVENANT       | BONDHOLDER PROTECTIVE  | Bool |
| SUBSIDIARY_GUARANTEE           | SUBSIDIARY RESTRICTIVE | Bool |

### 7. Total leverage test 
| Variable                       | TABLE                  | Type |
|--------------------------------|------------------------|------|
| MAINTENANCE_NET_WORTH          | ISSUER RESTRICTIVE     | Bool |
| INDEBTEDNESS_IS                | ISSUER RESTRICTIVE     | Bool |
| FIXED_CHARGE_COVERAGE_IS       | ISSUER RESTRICTIVE     | Bool |
| LEVERAGE_TEST_IS               | ISSUER RESTRICTIVE     | Bool |
| NET_EARNINGS_TEST_ISSUANCE     | ISSUER RESTRICTIVE     | Bool |
| BORROWING_RESTRICTED           | SUBSIDIARY RESTRICTIVE | Bool |
| INDEBTEDNESS_SUB               | SUBSIDIARY RESTRICTIVE | Bool |
| FIXED_CHARGE_COVERAGE_SUB      | SUBSIDIARY RESTRICTIVE | Bool |
| LEVERAGE_TEST_SUB              | SUBSIDIARY RESTRICTIVE | Bool |

### 8. Sale & leaseback 
| Variable                       | TABLE                  | Type |
|--------------------------------|------------------------|------|
| SALES_LEASEBACK_IS             | ISSUER RESTRICTIVE     | Bool |
| SALES_LEASEBACK_SUB            | SUBSIDIARY RESTRICTIVE | Bool |

### 9. Stock issue restrs.
| Variable                       | TABLE                  | Type |
|--------------------------------|------------------------|------|
| STOCK_ISSUANCE_ISSUER          | ISSUER RESTRICTIVE     | Bool |
| STOCK_ISSUANCE                 | SUBSIDIARY RESTRICTIVE | Bool |
| PREFERRED_STOCK_ISSUANCE       | SUBSIDIARY RESTRICTIVE | Bool |

### 10. Rating & net wrth. trgs. 
| Variable                       | TABLE                 | Type |
|--------------------------------|-----------------------|------|
| RATING_DECLINE_TRIGGER_PUT     | BONDHOLDER PROTECTIVE | Bool |
| RATING_DECLINE_PROVISION       | BONDHOLDER PROTECTIVE | ?    |
| DECLINING_NET_WORTH            | BONDHOLDER PROTECTIVE | Bool |
| DECLINING_NET_WORTH_TRIGGER    | BONDHOLDER PROTECTIVE | ?    |
| DECLINING_NET_WORTH_PERCENTAGE | BONDHOLDER PROTECTIVE | ?    |
| DECLINING_NET_WORTH_PROVISIONS | BONDHOLDER PROTECTIVE | ?    |

### 11. Cross-default provisions
| Variable           | TABLE                 | Type |
|--------------------|-----------------------|------|
| CROSS_DEFAULT      | BONDHOLDER PROTECTIVE | Bool |
| CROSS_ACCELERATION | BONDHOLDER PROTECTIVE | Bool |


### 12. Poison Put
| Variable                      | TABLE                 | Type |
|-------------------------------|-----------------------|------|
| CHANGE_CONTROL_PUT_PROVISIONS | BONDHOLDER PROTECTIVE | Bool |
| VOTING_POWER_PERCENTAGE       | BONDHOLDER PROTECTIVE | ?    |
| VOTING_POWER_PERCENTAGE_ERP   | BONDHOLDER PROTECTIVE | ?    |


## Investments
   | Category                   | Variable                       | TABLE                  | Type |
   |----------------------------|--------------------------------|------------------------|------|
   | 13. Asset sale clause      | ASSET_SALE_CLAUSE              | BONDHOLDER PROTECTIVE  | Bool |
   | 13. Asset sale clause      | SALE_ASSETS                    | ISSUER RESTRICTIVE     | Bool |
   | 13. Asset sale clause      | LIENS_IS                       | ISSUER RESTRICTIVE     | Bool |
   | 13. Asset sale clause      | AFTER_ACQUIRED_PROPERTY_CLAUSE | BONDHOLDER PROTECTIVE  | Bool |
   | 13. Asset sale clause      | SALE_XFER_ASSETS_UNRESTRICTED  | SUBSIDIARY RESTRICTIVE | Bool |
   | 13. Asset sale clause      | LIENS_SUB                      | SUBSIDIARY RESTRICTIVE | Bool |
   |----------------------------|--------------------------------|------------------------|------|
   | 14. Invest. policy restrs. | INVESTMENTS                    | ISSUER RESTRICTIVE     | Bool |
   | 14. Invest. policy restrs. | TRANSACTION_AFFILIATES         | ISSUER RESTRICTIVE     | Bool |
   | 14. Invest. policy restrs. | STOCK_TRANSFER_SALE_DISP       | ISSUER RESTRICTIVE     | Bool |
   | 14. Invest. policy restrs. | INVESTMENTS_UNRESTRICTED_SUBS  | SUBSIDIARY RESTRICTIVE | Bool |
   | 14. Invest. policy restrs. | SUBSIDIARY_REDESIGNATION       | SUBSIDIARY RESTRICTIVE | Bool |
   |----------------------------|--------------------------------|------------------------|------|
   | 15. Merger restrictions    | CONSOLIDATION_MERGER           | ISSUER RESTRICTIVE     | Bool |
   |----------------------------|--------------------------------|------------------------|------|
