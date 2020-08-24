   | Restrictions on | Category                       | Variable                         | TABLE                    | Type   | Values   |
   |-----------------|--------------------------------|----------------------------------|--------------------------|--------|----------|
   | Payouts         | 1. Dividend pmnt. restrs.      | DIVIDENDS_RELATED_PAYMENTS_IS    | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 1. Dividend pmnt. restrs.      | DIVIDENDS_RELATED_PAYMENTS_SUB   | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 2. Share repurchase restrs     | RESTRICTED_PAYMENTS              | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 2. Share repurchase restrs     | ECONOMIC_COV_DEF                 | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 2. Share repurchase restrs     | COVENANT_DEFEAS_WO_TAX_CONSEQ    | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 2. Share repurchase restrs     | LEGAL_DEFEASANCE                 | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 2. Share repurchase restrs     | DEFEASANCE_WO_TAX_CONSEQ         | BONDHOLDER PROTECTIVE    | Bool   |          |
   |-----------------|--------------------------------|----------------------------------|--------------------------|--------|----------|
   | Financing Act.  | 3. Funded debt restrs          | FUNDED_DEBT_IS                   | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 3. Funded debt restrs          | FUNDED_DEBT_SUB                  | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 4. Subordinate debt restrs     | SUBORDINATED_DEBT_ISSUANCE       | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 5. Senior debt restrs          | SENIOR_DEBT_ISSUANCE             | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 6. Secured debt restrs         | NEGATIVE_PLEDGE_COVENANT         | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 6. Secured debt restrs         | SUBSIDIARY_GUARANTEE             | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 7. Total leverage test         | MAINTENANCE_NET_WORTH            | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 7. Total leverage test         | INDEBTEDNESS_IS                  | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 7. Total leverage test         | FIXED_CHARGE_COVERAGE_IS         | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 7. Total leverage test         | LEVERAGE_TEST_IS                 | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 7. Total leverage test         | NET_EARNINGS_TEST_ISSUANCE       | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 7. Total leverage test         | BORROWING_RESTRICTED             | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | 7. Total leverage test         | INDEBTEDNESS_SUB                 | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | 7. Total leverage test         | FIXED_CHARGE_COVERAGE_SUB        | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | 7. Total leverage test         | LEVERAGE_TEST_SUB                | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 8. Sale & leaseback            | SALES_LEASEBACK_IS               | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 8. Sale & leaseback            | SALES_LEASEBACK_SUB              | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 9. Stock issue restrs.         | STOCK_ISSUANCE_ISSUER            | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 9. Stock issue restrs.         | STOCK_ISSUANCE                   | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | 9. Stock issue restrs.         | PREFERRED_STOCK_ISSUANCE         | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 10. Rating & net wrth. trgs.   | RATING_DECLINE_TRIGGER_PUT       | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 10. Rating & net wrth. trgs.   | RATING_DECLINE_PROVISION         | BONDHOLDER PROTECTIVE    | ?      |          |
   |                 | 10. Rating & net wrth. trgs.   | DECLINING_NET_WORTH              | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 10. Rating & net wrth. trgs.   | DECLINING_NET_WORTH_TRIGGER      | BONDHOLDER PROTECTIVE    | ?      |          |
   |                 | 10. Rating & net wrth. trgs.   | DECLINING_NET_WORTH_PERCENTAGE   | BONDHOLDER PROTECTIVE    | ?      |          |
   |                 | 10. Rating & net wrth. trgs.   | DECLINING_NET_WORTH_PROVISIONS   | BONDHOLDER PROTECTIVE    | ?      |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 11. Cross-default provisions   | CROSS_DEFAULT                    | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 11. Cross-default provisions   | CROSS_ACCELERATION               | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 12. Poison put                 | CHANGE_CONTROL_PUT_PROVISIONS    | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 12. Poison put                 | VOTING_POWER_PERCENTAGE          | BONDHOLDER PROTECTIVE    | ?      |          |
   |                 | 12. Poison put                 | VOTING_POWER_PERCENTAGE_ERP      | BONDHOLDER PROTECTIVE    | ?      |          |
   |-----------------|--------------------------------|----------------------------------|--------------------------|--------|----------|
   | Investments     | 13. Asset sale clause          | ASSET_SALE_CLAUSE                | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 13. Asset sale clause          | SALE_ASSETS                      | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 13. Asset sale clause          | LIENS_IS                         | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 13. Asset sale clause          | AFTER_ACQUIRED_PROPERTY_CLAUSE   | BONDHOLDER PROTECTIVE    | Bool   |          |
   |                 | 13. Asset sale clause          | SALE_XFER_ASSETS_UNRESTRICTED    | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | 13. Asset sale clause          | LIENS_SUB                        | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 14. Invest. policy restrs.     | INVESTMENTS                      | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 14. Invest. policy restrs.     | TRANSACTION_AFFILIATES           | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 14. Invest. policy restrs.     | STOCK_TRANSFER_SALE_DISP         | ISSUER RESTRICTIVE       | Bool   |          |
   |                 | 14. Invest. policy restrs.     | INVESTMENTS_UNRESTRICTED_SUBS    | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | 14. Invest. policy restrs.     | SUBSIDIARY_REDESIGNATION         | SUBSIDIARY RESTRICTIVE   | Bool   |          |
   |                 | ------------------------------ | -------------------------------- | ------------------------ | ------ | -------- |
   |                 | 15. Merger restrictions        | CONSOLIDATION_MERGER             | ISSUER RESTRICTIVE       | Bool   |          |
   |-----------------|--------------------------------|----------------------------------|--------------------------|--------|----------|

