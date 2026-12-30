# Making Tax Digital for Income Tax API Changelog

This page contains a log of the latest changes for [Making Tax Digital for Income Tax APIs](https://developer.service.hmrc.gov.uk/api-documentation/docs/api?filter=income-tax-mtd). For information about planned changes to these APIs, see the [Making Tax Digital for Income Tax roadmap](https://developer.service.hmrc.gov.uk/roadmaps/mtd-itsa-vendors-roadmap/).

[Get notified about changes to these APIs](notifications/get-notified.md)

## Support and reporting issues

If you need support with our APIs, or you want to report an issue, please contact our Software Developers Support Team using this [support form](https://developer.service.hmrc.gov.uk/developer/support).

## Mapping APIs to Self Assessment tax return forms

Parameters in some Making Tax Digital for Income Tax APIs map to box numbers in [Self Assessment tax return forms (GOV.UK)](https://www.gov.uk/self-assessment-tax-return-forms). For more information, see [Mapping CSV files](mapping/mapping-csv-files.md).

## Changelog

**Note:** The date shown is the date that the change was released to Sandbox or Production.

---
### TBC

#### Self Assessment Test Support API

Existing version 1.0 updated in Sandbox with the following changes:

##### Added

The following endpoint has been created for tax years 2026-27 onwards:

- Create or Amend Test Coding Out Underpayments and Debt Amounts

---

### 29 December 2026

#### Retirement of API versions

The below API versions, which had previously been deprecated, have now been retired and are no longer available in Sandbox or Production.

- Individuals Capital Gains Income API v2.0
- Individuals Reliefs API v2.0
---

### 23 December 2026

#### Deprecation of API versions

The below API versions are deprecated in Sandbox and Production and will no longer accept new subscriptions. Existing subscriptions will continue to work.

- Individual Calculations API v8.0

---

### 15 December 2026

#### Individuals Capital Gains Income API

Existing version 3.0 updated in Production with the following changes:

**Changes for tax years 2026-27 onwards**

##### Added

Create and Amend CGT Residential Property Disposals (non-PPD):

- Add a new enum value `INC` to `disposals[].claimOrElectionCodes`

Retrieve CGT Residential Property Disposals (non-PPD):

- Add a new enum value `INC` to `customerAddedDisposals{}.disposals[].{}.claimOrElectionCodes`

Create and Amend Other Capital Gains and Disposals:

- Add a new enum value `INC` to `cryptoassets[].{}.claimOrElectionCodes`
- Add a new enum value `INC` to `otherGains[].{}.claimOrElectionCodes`
- Add a new enum value `INC` to `unlistedShares[].claimOrElectionCodes`

Retrieve Other Capital Gains and Disposals:

- Add a new enum value `INC` to `cryptoassets[].{}.claimOrElectionCodes`
- Add a new enum value `INC` to `otherGains[].{}.claimOrElectionCodes`
- Add a new enum value `INC` to `unlistedShares[].claimOrElectionCodes`

##### Removed

Create and Amend Other Capital Gains and Disposals:

- Remove optional `nonStandardGains` object from the request body

Retrieve Other Capital Gains and Disposals:

- Remove optional `nonStandardGains` object from the response body

##### Changed

Create and Amend Other Capital Gains and Disposals:

- Update `adjustments.adjustmentAmount` to allow negative values

Retrieve Other Capital Gains and Disposals:

- Update `adjustments.adjustmentAmount` to allow negative values

**Changes for tax year 2025-26**

##### Changed

Create and Amend Other Capital Gains and Disposals:

- Update `adjustments.adjustmentAmount` to allow negative values

Retrieve Other Capital Gains and Disposals:

- Update `adjustments.adjustmentAmount` to allow negative values

#### Self Assessment Accounts API

Existing version 4.0 updated in Production with the following changes:

##### Added

Retrieve History of a Self Assessment Charge by Charge Reference:

- Add a new optional field `chargeClassification` to `chargeHistoryDetails`

Retrieve History of a Self Assessment Charge by Transaction ID:

- Add a new optional field `chargeClassification` to `chargeHistoryDetails`

Retrieve History of a Self Assessment Charge:

- Add a new optional field `chargeClassification` to `chargeHistoryDetails`

Retrieve Self Assessment Balance and Transactions:

- Add a new optional field `chargeClassification` to `documentDetails`

#### Individual Calculations API

New API version 9.0 added in Production with the following changes:

**Change for tax years 2025-26 onwards**

##### Added

Retrieve a Self Assessment Tax Calculation:

- Add new enum value `enquiry-amendment` to `metadata.calculationReason`

**Changes for tax years 2026-27 onwards**

##### Added

Retrieve a Self Assessment Tax Calculation:

- Add a new optional array `customerServiceMessages` to `messages`
- Add new optional fields `taxRefundedOrSetOff` and `totalTaxAndNicsDue` to `calculation.taxCalculation`
- Add new optional fields `taxRefundedOrSetOffAmount`, `totalTaxAndNicsDue`, `taxNicsDueThisPeriod` and `totalTaxAndNicsDueThisPeriod` to `calculation.previousCalculation`
- Add new optional fields `taxRefundedOrSetOffAmount` and `totalTaxAndNicsAmount` to `calculation.endOfYearEstimate`
- Add a new optional field `taxTakenOffOtherIncome` to `calculation.taxDeductedAtSource`
- Add new optional objects `additionalIncome` and `benefitFromPreOwnedAssets` to `calculation.otherIncome`
- Add new enum values `auto-correction`, `manual-correction`, `marriage-allowance`, `class2-national-insurance`, `devolved-residency` and `customer-rejection-of-a-correction` to `metadata.calculationReason`

#### Individuals Tax Liability Adjustments API

Existing version 1.0 updated in Production with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve Tax Liability Adjustments:

- Add a new optional object `taxRefundedOrSetOff`

Create or Amend Tax Liability Adjustments:

- Add a new optional object `taxRefundedOrSetOff`

#### Self Employment Business API

Existing version 5.0 updated in Production with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve a Self-Employment Annual Submission:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `allowances`

Create and Amend Self-Employment Annual Submission:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `allowances`

#### Property Business API

Existing version 6.0 updated in Production with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve a UK Property Business Annual Submission:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `ukProperty.allowances`

Create and Amend a UK Property Business Annual Submission:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `ukProperty.allowances`

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Production with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve a UK Property Business Source Adjustable Summary:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `adjustableSummaryCalculation.deductions`
- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `adjustedSummaryCalculation.deductions`

Retrieve a Self-Employment Business Source Adjustable Summary:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `adjustableSummaryCalculation.deductions`
- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `adjustedSummaryCalculation.deductions`

#### Individuals Other Income API

New API version 3.0 added in Production with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve Other Income:

- Add a new optional array `benefitFromPreOwnedAssets` to `otherIncome`
- Add a new optional object `additionalIncome` to `otherIncome`

Create and Amend Other Income:

- Add a new optional array `benefitFromPreOwnedAssets` to `otherIncome`
- Add a new optional object `additionalIncome` to `otherIncome`
- Add new errors `FORMAT_TYPE_OF_ASSET`, `RULE_TAX_DEDUCTED_EXCEEDS_AMOUNT_BEFORE_TAX` and `RULE_INCORRECT_BUSINESS_CEASED_DATE`

##### Changed

Create and Amend Other Income:

- Change success code from `200` to `204`
- Restrict the minimum supported tax year to `2025-26`

Delete Other Income:

- Restrict the minimum supported tax year to `2025-26`

##### Removed

Retrieve Other Income:

- Remove the optional array `businessReceipts`
- Remove error `RULE_REQUEST_CANNOT_BE_FULFILLED`

Create and Amend Other Income:

- Remove the optional array `businessReceipts`
- Remove errors `RULE_DATE_RANGE_INVALID` and `RULE_REQUEST_CANNOT_BE_FULFILLED`

Delete Other Income:

- Remove error `RULE_REQUEST_CANNOT_BE_FULFILLED`

---

### 14 December 2026

#### Business Income Source Summary API

Existing version 3.0 updated in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve a Business Income Source Summary (BISS):

- Add new optional fields `loss.adjusted` and `foreignTaxPaid`

#### Business Source Adjustable Summary API

Existing version 7.0 updated in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve a Foreign Property Business Source Adjustable Summary:

- Add new optional fields `adjustedLoss`, `adjustedProfit` and `foreignTaxPaid` at summary, country and property levels within both `adjustableSummaryCalculation` and `adjustedSummaryCalculation`

#### Individual Calculations API

Existing version 9.0 updated in Sandbox with the following changes:

##### Added

**Changes for tax years 2026-27 onwards**

The following endpoints have been created:

- Create or Amend Provisional Figures Information
- Retrieve Provisional Figures Information
- Delete Provisional Figures Information
- Retrieve a Self Assessment Tax Liability Summary

Retrieve a Self Assessment Tax Calculation:

- Add a new optional object `debt` to `calculation.codedOutUnderpayments`
- Add a new optional field `debtCodedOut` to `calculation.taxCalculation`

**Changes for tax years 2027-28 onwards**

Retrieve a Self Assessment Tax Calculation:

- Add a new optional field `shareOfTaxableProfit` to `calculation.partnerIncome.listOfPartnerIncome[].ukPropertyIncome`
- Add a new optional object `property` to `calculation.taxCalculation.incomeTax`

##### Changed

**Changes for tax years 2026-27 onwards**

Retrieve a Self Assessment Tax Calculation:

- Reduce the maximum character limit from 5000 to 500 for `messages.customerServiceMessages[].text`

#### Individuals Capital Gains Income API

Existing version 3.0 updated in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Add a new optional field `supplementaryInformation` for the following endpoints:

- Create and Amend Other Capital Gains and Disposals
- Retrieve Other Capital Gains and Disposals

#### Individuals Disclosures API

Existing version 2.0 updated in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Add a new optional field `taxAvoidance[].supplementaryInformation` for the following endpoints:

- Create and Amend Disclosures
- Retrieve Disclosures

#### Self Assessment Accounts API

Existing version 4.0 updated in Sandbox with the following changes:

##### Added

Retrieve ITSA Penalties:

- Add new optional fields `accrualsPaused`, `chargeClassification`, `parentChargeInformalStandover` and `penaltyChargeInformalStandover` to `latePaymentPenalty.details[]`
- Add new optional objects `timeToPayForPenaltyCharges` and `timeToPayForParentCharges` to `latePaymentPenalty.details[]`
- Add a new optional field `penaltyChargeInformalStandover` to `lateSubmissionPenalty.summary`

#### Supplementary Information API

New API version 1.0 added in Sandbox with the following changes:

##### Added

The following endpoints have been created for tax years 2026-27 onwards:

- Create or Amend Supplementary Information
- Retrieve Supplementary Information
- Delete Supplementary Information

---

### 11 December 2026

#### Business Source Adjustable Summary API

Existing version 7.0 updated in Sandbox with the following changes for tax years 2025-26 onwards:

##### Changed

Enhance the `STATEFUL` Gov-Test-Scenario to support simulation of the following additional errors:

Submit Self-Employment Accounting Adjustments:

- `RULE_SUMMARY_STATUS_SUPERSEDED`
- `RULE_SUMMARY_STATUS_INVALID`
- `RULE_ALREADY_ADJUSTED`
- `RULE_TRADING_INCOME_ALLOWANCE_CLAIMED`
- `RULE_OVER_CONSOLIDATED_EXPENSES_THRESHOLD`
- `RULE_RESULTING_VALUE_NOT_PERMITTED`

Submit UK Property Accounting Adjustments:

- `RULE_SUMMARY_STATUS_SUPERSEDED`
- `RULE_SUMMARY_STATUS_INVALID`
- `RULE_ALREADY_ADJUSTED`
- `RULE_PROPERTY_INCOME_ALLOWANCE_CLAIMED`
- `RULE_OVER_CONSOLIDATED_EXPENSES_THRESHOLD`
- `RULE_RESULTING_VALUE_NOT_PERMITTED`

Submit Foreign Property Accounting Adjustments:

- `RULE_SUMMARY_STATUS_SUPERSEDED`
- `RULE_SUMMARY_STATUS_INVALID`
- `RULE_ALREADY_ADJUSTED`
- `RULE_PROPERTY_INCOME_ALLOWANCE_CLAIMED`
- `RULE_OVER_CONSOLIDATED_EXPENSES_THRESHOLD`
- `RULE_RESULTING_VALUE_NOT_PERMITTED`

##### Fixed

Fix the `STATEFUL` Gov-Test-Scenario to return the correct `summaryStatus` (`valid`, `invalid` or `superseded`) based on the state of the BSAS for the following endpoints:

- Retrieve a Self-Employment Business Source Adjustable Summary
- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business Source Adjustable Summary
- List Business Source Adjustable Summaries

---

### 9 November 2026

#### Individual Calculations API

Existing version 9.0 updated in Sandbox with the following change for tax year 2025-26:

##### Added

Retrieve a Self Assessment Tax Calculation:

- Add new enum value `enquiry-amendment` to `metadata.calculationReason`

---

### 30 October 2026

#### Self Assessment Accounts API

Existing version 4.0 updated in Sandbox with the following change:

##### Added

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`; otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error for the following endpoint:

- Create or Amend Coding Out Underpayments and Debt Amounts

---

### 28 October 2026

#### Individuals Employments Income API

Existing version 2.0 updated in Sandbox with the following changes:

##### Added

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`; otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error for the following endpoints:

- Add a Custom Employment
- Amend a Custom Employment
- Create and Amend Employment Financial Details
- Create and Amend Non-PAYE Employment Income
- Ignore Employment
- Unignore Employment

##### Changed

The error `RULE_TAX_YEAR_NOT_ENDED` can now be returned without using Gov-Test-Scenario for the following endpoints:

- Add a Custom Employment
- Amend a Custom Employment
- Create and Amend Employment Financial Details
- Create and Amend Non-PAYE Employment Income
- Ignore Employment
- Unignore Employment

###### Removed

The `TAX_YEAR_NOT_ENDED` Gov-Test-Scenario has been removed as it is no longer required to simulate the error for the following endpoints:

- Add a Custom Employment
- Amend a Custom Employment
- Create and Amend Employment Financial Details
- Create and Amend Non-PAYE Employment Income
- Ignore Employment
- Unignore Employment

---

### 22 October 2026

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox and Production with the following changes:

##### Added

Add a new error `RULE_RESIDENTIAL_FINANCIAL_COST_NOT_ALLOWED` for tax years 2026–27 onwards for the following endpoints: (Note: The previous log incorrectly stated that the values submitted through the field `residentialFinancialCost` are accepted. The field is deprecated for tax years 2026-27 onwards and will return the stated error if supplied in the request body.)

- Submit UK Property Accounting Adjustments
- Submit Foreign Property Accounting Adjustments

---

### 16 October 2026

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox and Production with the following changes:

##### Changed

**Changes for tax years 2026-27 onwards**

Submit UK Property Accounting Adjustments:

- Deprecate the field `residentialFinancialCost`. This field is deprecated and will be removed in a future release. ~~Values submitted through this field are accepted but are not reflected in summary calculations, where this value is returned as 0.~~ (Note: This change was added in error and should not have been included.)

Retrieve a UK Property Business Source Adjustable Summary:

- Deprecate the field `residentialFinancialCost`. This field is deprecated and will be removed in a future release. Residential financial costs are treated as a tax relief rather than an expense and are therefore returned as 0 in summary calculations.
- Deprecate the field `broughtFwdResidentialFinancialCost`. This field is deprecated and will be removed in a future release. Brought forward residential financial costs are not returned in summary calculations.

**Changes for tax years 2020-21 to 2025-26**

Submit UK Property Accounting Adjustments:

- Update the `residentialFinancialCost` field description in the API documentation with the note `Values submitted through this field are accepted but are not reflected in summary calculations, where this value is returned as 0.`

Retrieve a UK Property Business Source Adjustable Summary:

- Update the `residentialFinancialCost` field description in the API documentation with the note `Residential financial costs are treated as a tax relief rather than an expense and are therefore returned as 0 in summary calculations.`
- Deprecate the field `broughtFwdResidentialFinancialCost`. This field is deprecated and will be removed in a future release. Brought forward residential financial costs are not returned in summary calculations.

---

### 13 October 2026

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox and Production with the following changes:

##### Changed

**Changes for tax years 2026-27 onwards**

Submit Foreign Property Accounting Adjustments:

- Deprecate the field `residentialFinancialCost`. This field is deprecated and will be removed in a future release. ~~Values submitted through this field are accepted but are not reflected in summary calculations, where this value is returned as 0~~. (Note: This change was added in error and should not have been included.)

Retrieve a Foreign Property Business Source Adjustable Summary:

- Deprecate the field `residentialFinancialCost`. This field is deprecated and will be removed in a future release. Residential financial costs are treated as a tax relief rather than an expense and are therefore returned as 0 in summary calculations.
- Deprecate the field `broughtFwdResidentialFinancialCost`. This field is deprecated and will be removed in a future release. Brought forward residential financial costs are not returned in summary calculations.

**Changes for tax years 2025-26 and before**

Submit Foreign Property Accounting Adjustments:

- Update the `residentialFinancialCost` field description in the API documentation with the note `Values submitted through this field are accepted but are not reflected in summary calculations, where this value is returned as 0.`

Retrieve a Foreign Property Business Source Adjustable Summary:

- Update the `residentialFinancialCost` field description in the API documentation with the note `Residential financial costs are treated as a tax relief rather than an expense and are therefore returned as 0 in summary calculations.`
- Deprecate the field `broughtFwdResidentialFinancialCost`. This field is deprecated and will be removed in a future release. Brought forward residential financial costs are not returned in summary calculations.

#### Self Employment Business API

Existing version 5.0 updated in Sandbox & Production with the following changes:

##### Removed

Remove deprecated optional field `adjustments.overlapReliefUsed` for the following endpoints:

- Create and Amend Self-Employment Annual Submission
- Retrieve a Self-Employment Annual Submission

The error `RULE_OVERLAP_RELIEF_USED_NOT_ALLOWED` has been removed for the following endpoint:

- Create and Amend Self-Employment Annual Submission

---

### 12 October 2026

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox & Production with the following changes:

##### Removed

Retrieve a Self-Employment Business Source Adjustable Summary:

- Remove deprecated optional fields `adjustableSummaryCalculation.accountingAdjustments.overlapReliefUsed` and `adjustedSummaryCalculation.accountingAdjustments.overlapReliefUsed` from the response body for tax years 2024-25 onwards

---

### 9 October 2026

#### Individuals Expenses API

Existing version 3.0 updated in Sandbox with the following changes:

##### Added

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`; otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error for the following endpoints:

- Create and Amend Employment Expenses
- Ignore Employment Expenses

##### Changed

The error `RULE_TAX_YEAR_NOT_ENDED` can now be returned without using Gov-Test-Scenario for the following endpoints:

- Create and Amend Employment Expenses
- Ignore Employment Expenses

##### Removed

The `TAX_YEAR_NOT_ENDED` Gov-Test-Scenario has been removed as it is no longer required to simulate the error for the following endpoints:

- Create and Amend Employment Expenses
- Ignore Employment Expenses

---

### 7 October 2026

#### Individuals State Benefits API

Existing version 2.0 updated in Sandbox with the following changes:

##### Added

Amend State Benefits Amount:

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`; otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error.

##### Changed

The following error can now be returned without using Gov-Test-Scenario:

Amend State Benefits Amount:

- `RULE_TAX_YEAR_NOT_ENDED`

##### Removed

The following Gov-Test-Scenario has been removed as it is no longer required to simulate the error listed above:

Amend State Benefits Amount:

- `TAX_YEAR_NOT_ENDED`

---

### 2 October 2026

#### Individuals Capital Gains Income API

Existing version 3.0 updated in Sandbox with the following changes:

##### Changed

The following errors can now be returned without using Gov-Test-Scenarios:

Create and Amend CGT Residential Property Disposals (non-PPD):

- `RULE_DISPOSAL_DATE`
- `RULE_ACQUISITION_DATE_AFTER_DISPOSAL_DATE`

##### Removed

The following Gov-Test-Scenarios have been removed as they are no longer required to simulate the errors listed above:

Create and Amend CGT Residential Property Disposals (non-PPD):

- `INVALID_DISPOSAL_DATE`
- `ACQUISITION_DATE_AFTER_DISPOSAL_DATE`

---

### 1 October 2026

#### Individuals Capital Gains Income API

Existing version 3.0 updated in Sandbox with the following changes:

##### Added

Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD):

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`; otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error.

##### Changed

The following errors can now be returned without using Gov-Test-Scenarios:

Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD):

- `RULE_TAX_YEAR_NOT_ENDED`
- `RULE_DUPLICATED_PPD_SUBMISSION_ID`

##### Removed

The following Gov-Test-Scenarios have been removed as they are no longer required to simulate the errors listed above:

Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD):

- `TAX_YEAR_NOT_ENDED`
- `DUPLICATED_PPD_SUBMISSION_ID`

---

### 29 September 2026

#### Individuals State Benefits API

Existing version 2.0 updated in Sandbox with the following changes:

##### Added

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`; otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error for the following endpoints:

- Ignore State Benefit
- Unignore State Benefit

##### Changed

The error `RULE_TAX_YEAR_NOT_ENDED` can now be returned without using Gov-Test-Scenario for the following endpoints:

- Ignore State Benefit
- Unignore State Benefit

##### Removed

The `TAX_YEAR_NOT_ENDED` Gov-Test-Scenario has been removed as it is no longer required to simulate the error for the following endpoints:

- Ignore State Benefit
- Unignore State Benefit

---

### 28 September 2026

#### Individuals State Benefits API

Existing version 2.0 updated in Sandbox with the following changes:

##### Added

Create State Benefit:

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`; otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error.

##### Changed

The following errors can now be returned without using Gov-Test-Scenarios:

Create State Benefit:

- `RULE_END_DATE_BEFORE_TAX_YEAR_START`
- `RULE_START_DATE_AFTER_TAX_YEAR_END`
- `RULE_TAX_YEAR_NOT_ENDED`

Amend State Benefit:

- `RULE_START_DATE_AFTER_TAX_YEAR_END`
- `RULE_END_DATE_BEFORE_TAX_YEAR_START`

##### Removed

The following Gov-Test-Scenarios have been removed as they are no longer required to simulate the errors listed above:

Create State Benefit:

- `END_DATE_BEFORE_TAX_YEAR_START`
- `START_DATE_AFTER_TAX_YEAR_END`
- `TAX_YEAR_NOT_ENDED`

Amend State Benefit:

- `START_DATE_AFTER_TAX_YEAR_END`
- `END_DATE_BEFORE_TAX_YEAR_START`

---

### 16 September 2026

#### Business Details API

Existing version 2.0 updated in Sandbox and Production with the following changes:

##### Removed

Retrieve Business Details:

- Remove the optional field `yearOfMigration`

---

### 15 September 2026

#### Self Employment Business API

Existing version 5.0 updated in Production with the following changes:

##### Added

The following endpoints have new schemas for tax year 2026–27 onwards, with a new optional `adjustmentToProfitsForClass4` field added to the `adjustments` object:

- Create and Amend Self-Employment Annual Submission
- Retrieve a Self-Employment Annual Submission

#### Individuals Charges API

Existing version 3.0 updated in Production with the following changes:

##### Added

The following endpoints have been created for tax years 2026-27 onwards:

- Retrieve Winter Fuel Payment
- Create or Amend Winter Fuel Payment
- Delete Winter Fuel Payment

#### Individual Calculations API

Existing version 8.0 updated in Production for tax years 2026-27 onwards with the following changes:

##### Added

Retrieve a Self Assessment Tax Calculation:

- Add a new optional field `winterFuelPaymentCharge` to `calculation.taxCalculation.incomeTax`

#### Self Assessment Accounts API

Existing version 4.0 updated in Production with the following changes:

##### Added

The following endpoint has been created:

- Retrieve ITSA Penalties

Existing version 4.0 updated in Sandbox and Production with the following changes:

##### Added

Retrieve Self Assessment Balance and Transactions:

- Add a new optional field `dunningLock` to `financialDetails[].items[].locks`

---

### 14 September 2026

#### Self Assessment Accounts API

Existing version 4.0 updated in Sandbox with the following changes:

##### Added

Retrieve Self Assessment Balance and Transactions:

- Add a new optional field `totalFormalAndInformalStandovers` to `balanceDetails` 
- Add new optional fields `chargeClassification`, `totalStandoverAmount` and `collectableAmount` to `documentDetails`

Retrieve History of a Self Assessment Charge by Charge Reference:

- Add a new optional field `chargeClassification` to `chargeHistoryDetails` 

Retrieve History of a Self Assessment Charge by Transaction ID:

- Add a new optional field `chargeClassification` to `chargeHistoryDetails`

Retrieve History of a Self Assessment Charge:

- Add a new optional field `chargeClassification` to `chargeHistoryDetails`

#### Individual Calculations API

New API version 9.0 added in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve a Self Assessment Tax Calculation:

- Add a new optional array `customerServiceMessages` to `messages` 
- Add new optional fields `taxRefundedOrSetOff` and `totalTaxAndNicsDue` to `calculation.taxCalculation`
- Add new optional fields `taxRefundedOrSetOffAmount`, `totalTaxAndNicsDue`, `taxNicsDueThisPeriod` and `totalTaxAndNicsDueThisPeriod` to `calculation.previousCalculation`
- Add new optional fields `taxRefundedOrSetOffAmount` and `totalTaxAndNicsAmount` to `calculation.endOfYearEstimate`
- Add a new optional field `taxTakenOffOtherIncome` to `calculation.taxDeductedAtSource`
- Add new optional objects `additionalIncome` and `benefitFromPreOwnedAssets` to `calculation.otherIncome`
- Add new enum values `enquiry-amendment`, `auto-correction`, `manual-correction`, `marriage-allowance`, `class2-national-insurance`, `devolved-residency` and `customer-rejection-of-a-correction` to `metadata.calculationReason`

#### Individuals Tax Liability Adjustments API

Existing version 1.0 updated in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve Tax Liability Adjustments:

- Add a new optional object `taxRefundedOrSetOff` 

Create or Amend Tax Liability Adjustments:

- Add a new optional object `taxRefundedOrSetOff` 

#### Self Employment Business API

Existing version 5.0 updated in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve a Self-Employment Annual Submission:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `allowances`

Create and Amend Self-Employment Annual Submission:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `allowances`

#### Property Business API

Existing version 6.0 updated in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve a UK Property Business Annual Submission:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `ukProperty.allowances`

Create and Amend a UK Property Business Annual Submission:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `ukProperty.allowances`

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve a UK Property Business Source Adjustable Summary:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `adjustableSummaryCalculation.deductions` 
- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `adjustedSummaryCalculation.deductions`

Retrieve a Self-Employment Business Source Adjustable Summary:

- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `adjustableSummaryCalculation.deductions` 
- Add a new optional field `firstYearAllowanceOnPlantAndMachinery` to `adjustedSummaryCalculation.deductions` 
#### Individuals Other Income API

New API version 3.0 added in Sandbox with the following changes for tax years 2026-27 onwards:

##### Added

Retrieve Other Income:

- Add a new optional array `benefitFromPreOwnedAssets` to `otherIncome`
- Add a new optional object `additionalIncome` to `otherIncome`

Create and Amend Other Income:

- Add a new optional array `benefitFromPreOwnedAssets` to `otherIncome`
- Add a new optional object `additionalIncome` to `otherIncome`
- Add new errors `FORMAT_TYPE_OF_ASSET`, `RULE_TAX_DEDUCTED_EXCEEDS_AMOUNT_BEFORE_TAX` and `RULE_INCORRECT_BUSINESS_CEASED_DATE`

##### Changed

Create and Amend Other Income:

- Change success code from `200` to `204`
- Restrict the minimum supported tax year to `2025-26`

Delete Other Income:

- Restrict the minimum supported tax year to `2025-26`

##### Removed

Retrieve Other Income:

- Remove the optional array `businessReceipts`
- Remove error `RULE_REQUEST_CANNOT_BE_FULFILLED`
- Remove Gov-Test-Scenarios `DYNAMIC` and `REQUEST_CANNOT_BE_FULFILLED`

Create and Amend Other Income:

- Remove the optional array `businessReceipts`
- Remove errors `RULE_DATE_RANGE_INVALID` and `RULE_REQUEST_CANNOT_BE_FULFILLED`
- Remove Gov-Test-Scenario `REQUEST_CANNOT_BE_FULFILLED`

Delete Other Income:

- Remove error `RULE_REQUEST_CANNOT_BE_FULFILLED`
- Remove Gov-Test-Scenario `REQUEST_CANNOT_BE_FULFILLED`

---

### 1 September 2026

#### Individual Calculations API

Existing version 8.0 updated in Sandbox with the following changes:

##### Changed

The following error can now be returned without using Gov-Test-Scenarios:

Submit a Self Assessment Final Declaration:

- `RULE_TAX_YEAR_NOT_SUPPORTED`

##### Removed

The following Gov-Test-Scenario has been removed as it is no longer required to simulate the error listed above:

Submit a Self Assessment Final Declaration:

- `TAX_YEAR_NOT_SUPPORTED`

---

### 26 August 2026

#### CIS Deductions API

Existing version 3.0 updated in Sandbox with the following changes:

##### Changed

The following errors can now be returned without using Gov-Test-Scenarios:

Retrieve CIS Deductions for Subcontractor:

- `RULE_TAX_YEAR_NOT_SUPPORTED`
- `RULE_TAX_YEAR_RANGE_INVALID`

##### Removed

The following Gov-Test-Scenarios have been removed as they are no longer required to simulate the errors listed above:

Retrieve CIS Deductions for Subcontractor:

- `TAX_YEAR_NOT_SUPPORTED`
- `TAX_YEAR_RANGE_INVALID`

---

### 17 August 2026

#### Self Employment Business API

##### Changed

Existing version 5.0 updated in Sandbox and Production with the following changes:

**Changes for tax years 2025–26 and before**

Create and Amend Self-Employment Annual Submission:

Deprecate the field `nonFinancials.businessDetailsChangedRecently`. This field is now optional in the request body and will be removed from the documentation in a future release. It should no longer be provided in requests.

Retrieve a Self-Employment Annual Submission:

Deprecate the field `nonFinancials.businessDetailsChangedRecently`. This field will be removed in a future release. If not present in the response body, the value defaults to `false`.

##### Removed

Existing version 5.0 updated in Sandbox with the following changes:

**Changes for tax years 2026–27 onwards**

Remove the field `nonFinancials.businessDetailsChangedRecently` from the following endpoints:

- Create and Amend Self-Employment Annual Submission
- Retrieve a Self-Employment Annual Submission

---

### 13 August 2026

#### CIS Deductions API

Existing version 3.0 updated in Sandbox with the following changes:

##### Added

Create CIS Deductions for Subcontractor:

- Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`;
  otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error.

##### Changed

The following errors can now be returned without using Gov-Test-Scenarios:

Create CIS Deductions for Subcontractor:

- `RULE_UNALIGNED_DEDUCTIONS_PERIOD`
- `RULE_DEDUCTIONS_DATE_RANGE_INVALID`
- `RULE_TAX_YEAR_NOT_ENDED`
- `RULE_DUPLICATE_PERIOD`

Amend CIS Deductions for Subcontractor:

- `RULE_TAX_YEAR_NOT_SUPPORTED`
- `RULE_DEDUCTIONS_DATE_RANGE_INVALID`
- `RULE_DUPLICATE_PERIOD`

##### Removed

The following Gov-Test-Scenarios have been removed as they are no longer required to simulate the errors listed above:

Create CIS Deductions for Subcontractor:

- `UNALIGNED_DEDUCTIONS_PERIOD`
- `DEDUCTIONS_DATE_RANGE_INVALID`
- `TAX_YEAR_NOT_ENDED`
- `DUPLICATE_PERIOD`

Amend CIS Deductions for Subcontractor:

- `TAX_YEAR_NOT_SUPPORTED`
- `DEDUCTIONS_DATE_RANGE_INVALID`
- `DUPLICATE_PERIOD`

---

### 7 August 2026

#### Self Assessment Test Support API

Existing version 1.0 updated in Sandbox with the following change:

##### Added

Create a Test Business:

- Add a new `tradingType` field to the request body for self-employment businesses.

---

### 3 August 2026

#### Individuals Capital Gains Income API

Existing version 3.0 updated in Sandbox for tax years 2026-27 onwards with the following changes:

##### Added

Create and Amend CGT Residential Property Disposals (non-PPD):

- Add a new enum value `INC` to `disposals[].claimOrElectionCodes`

Retrieve CGT Residential Property Disposals (non-PPD):

- Add a new enum value `INC` to `customerAddedDisposals{}.disposals[].{}.claimOrElectionCodes`

Create and Amend Other Capital Gains and Disposals:

- Add a new enum value `INC` to `cryptoassets[].{}.claimOrElectionCodes`
- Add a new enum value `INC` to `otherGains[].{}.claimOrElectionCodes`
- Add a new enum value `INC` to `unlistedShares[].claimOrElectionCodes`

Retrieve Other Capital Gains and Disposals:

- Add a new enum value `INC` to `cryptoassets[].{}.claimOrElectionCodes`
- Add a new enum value `INC` to `otherGains[].{}.claimOrElectionCodes`
- Add a new enum value `INC` to `unlistedShares[].claimOrElectionCodes`

##### Removed

Create and Amend Other Capital Gains and Disposals:

- Remove optional `nonStandardGains` object from the request body

Retrieve Other Capital Gains and Disposals:

- Remove optional `nonStandardGains` object from the response body

##### Changed

Create and Amend Other Capital Gains and Disposals:

- Update `adjustments.adjustmentAmount` to allow negative values

Retrieve Other Capital Gains and Disposals:

- Update `adjustments.adjustmentAmount` to allow negative values

Existing version 3.0 updated in Sandbox for tax year 2025-26 with the following changes:

##### Changed

Create and Amend Other Capital Gains and Disposals:

- Update `adjustments.adjustmentAmount` to allow negative values

Retrieve Other Capital Gains and Disposals:

- Update `adjustments.adjustmentAmount` to allow negative values

---

### 27 July 2026

#### Business Details API

Existing version 2.0 updated in Sandbox and Production with the following changes:

##### Added

Add a new optional field `tradingType` to the response body for the following endpoints:

- Retrieve Business Details
- List All Businesses

---

### 10 July 2026

#### Individuals Other Income API

The following change is now available in Sandbox and Production.

##### Added

Add a new error `RULE_TAX_YEAR_FOR_VERSION_NOT_SUPPORTED` restricting requests to only support tax years up to 2025-26 for version 2.0 for the following endpoints:
- Create and Amend Other Income
- Retrieve Other Income
- Delete Other Income

Version 3.0 which is in development must be used for tax years 2026-27 onwards.

---

### 18 June 2026


#### Individual Calculations API

Existing version 8.0 updated in Sandbox & Production with the following changes:

##### Removed

Retrieve a Self Assessment Tax Calculation
- Removed deprecated enum value `Non Digital` from `inputs.personalInformation.itsaStatus` for tax year 2026–27.
- Removed incorrect enum value `Digitally Exempt` from `inputs.personalInformation.itsaStatus` for tax year 2025–26.

#### Self Assessment Individual Details API

Existing version 7.0 updated in Sandbox & Production with the following changes:

##### Removed

Retrieve ITSA Status

- Remove deprecated enum value `Non Digital` from `itsaStatuses[].itsaStatusDetails[].status`.

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox & Production with the following changes:

##### Removed

Retrieve a Self-Employment Business Source Adjustable Summary

- Remove deprecated optional fields `adjustableSummaryCalculation.additions.outstandingBusinessIncome` and `adjustedSummaryCalculation.additions.outstandingBusinessIncome` from the response body for tax years 2025-26 onwards

---

### 16 June 2026

#### Individual Calculations API

Existing version 8.0 updated in Production for tax years 2026-27 onwards with the following changes:

##### Added

Retrieve a Self Assessment Tax Calculation:

- Add a new enum value `plan5` to `inputs.personalInformation.studentLoanPlan[].planType` and `calculation.studentLoans.[].planType`
- Add new optional fields `nic2Amount` and `nic4Amount` to `calculation.taxCalculation.nics`
- Add a new optional field `adjustmentToProfitsForClass4` to `calculation.taxCalculation.nics.class4Nics`
- Add a new enum value `partner-income` to `inputs.incomeSources.nonBusinessIncomeSources[].incomeSourceType` and `calculation.endOfYearEstimate.incomeSource[].incomeSourceType`
- Add a new optional object `partnerIncome` to `calculation` and `calculation.reliefs.residentialFinanceCosts`
- Add a new optional field `taxTakenOffPartnerIncome` to `calculation.taxDeductedAtSource`
- Add a new optional field `totalPartnershipLossesBroughtForward` to `calculation.allowancesAndDeductions`

##### Removed

Retrieve a Self Assessment Tax Calculation:

- Remove enum values `new-claim-event`, `new-loss-event`, `updated-claim-event` and `updated-loss-event` from `metadata.calculationReason`
- Remove optional arrays `claims` and `lossesBroughtForward` from `inputs`
- Remove optional object `lossesAndClaims` from `calculation`
- Remove optional fields `totalClass4LossesAvailable,` `totalClass4LossesCarriedForward` and `totalClass4LossesUsed` from `calculation.taxCalculation.nics.class4Nics`
- Remove optional fields `nic2NetOfDeductions` and `nic4NetOfDeductions` from `calculation.taxCalculation.nics`
- Remove optional fields `broughtForwardCarrySidewaysIncomeTaxLossesUsed`, `broughtForwardClass4LossesUsed`,
  `carrySidewaysClass4LossesUsed`, `carrySidewaysIncomeTaxLossesUsed`, `class4Loss`, `totalBroughtForwardClass4Losses`,
  `totalClass4LossesCarriedForward` and `totalIncomeTaxLossesCarriedForward` from `calculation.businessProfitAndLoss`

#### Individual Losses API

New API version 7.0 added in Production with the following changes:

##### Added

The following endpoints have been created for tax years 2026-27 onwards:

- Retrieve Losses and Claims
- Create or Amend Losses and Claims
- Delete Losses and Claims

#### Individuals Partner Income API

New API version 1.0 added in Production with the following changes:

##### Added

The following endpoints have been created for tax years 2026-27 onwards:

- List All Partner Income Submissions
- Create or Amend Partner Income
- Retrieve Partner Income
- Delete Partner Income

#### Individuals Tax Liability Adjustments API

New API version 1.0 added in Production with the following changes:

##### Added

The following endpoints have been created for tax years 2026-27 onwards:

- Retrieve Tax Liability Adjustments
- Create or Amend Tax Liability Adjustments
- Delete Tax Liability Adjustments

#### Business Details API

Existing version 2.0 updated in Sandbox and Production with the following changes:

##### Removed

Update Accounting Type:

- Remove the `RULE_TAX_YEAR_NOT_ENDED` error to allow in-year submissions

---

### 15 June 2026

#### Self Employment Business API

Existing version 5.0 updated in Sandbox with the following changes:

##### Added

The following endpoints have new schemas for tax year 2026–27 onwards, with a new optional `adjustmentToProfitsForClass4` field added to the `adjustments` object:

- Create and Amend Self-Employment Annual Submission
- Retrieve a Self-Employment Annual Submission

#### Individuals Charges API

Existing version 3.0 updated in Sandbox with the following changes:

##### Added

The following endpoints have been created for tax years 2026-27 onwards:

- Retrieve Winter Fuel Payment
- Create or Amend Winter Fuel Payment
- Delete Winter Fuel Payment

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`;
otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error.

#### Individual Calculations API

Existing version 8.0 updated in Sandbox for tax years 2026-27 onwards with the following changes:

##### Added

Retrieve a Self Assessment Tax Calculation:

- Add a new optional field `winterFuelPaymentCharge` to `calculation.taxCalculation.incomeTax`

#### Self Assessment Accounts API

Existing version 4.0 updated in Sandbox with the following changes:

##### Added

The following endpoint has been created:

- Retrieve ITSA Penalties

---

### 8 June 2026

#### Individuals Employments Income API

Existing version 2.0 updated in Sandbox and Production with the following changes:

##### Changed

Retrieve an Employment and its Financial Details:

Update `source` field description to document removal of `latest` enum value from response body in a future release.

##### Removed

Retrieve Non-PAYE Employment Income:

The enum value `latest` has been removed as a possible value for the `source` field in the response body, but it remains a valid value for the `source` request query parameter.

The API's functionality in Production is unchanged, as `latest` was not intended to be a valid value for the `source` field and is not returned in responses. The documentation has been updated accordingly.

---

~~### 3 Jun 2026~~
~~#### Individuals Employments Income API~~

~~Existing version 2.0 updated in Sandbox and Production with the following changes:~~

~~##### Removed~~

~~Retrieve an Employment and its Financial Details~~

~~The enum value `latest` has been removed as a possible value for the `source` field in the response body, but it remains a valid value for the `source` request query parameter.~~

~~The API's functionality in Production is unchanged, as `latest` was not intended to be a valid value for the `source` field and is not returned in responses. The documentation has been updated accordingly.~~


~~Retrieve Non-PAYE Employment Income~~

~~The enum value `latest` has been removed as a possible value for the `source` field in the response body, but it remains a valid value for the `source` request query parameter.~~

~~The API's functionality in Production is unchanged, as `latest` was not intended to be a valid value for the `source` field and is not returned in responses. The documentation has been updated accordingly.~~

(Note: This change was added in error and should not have been included.)

---

### 1 June 2026

#### Individuals Expenses API

Existing version 3.0 updated in Sandbox and Production with the following changes:

##### Removed

Retrieve Employment Expenses:

The enum value `latest` has been removed as a possible value for the `source` field in the response body, but it remains a valid value for the `source` request query parameter.

The API's functionality in Production is unchanged, as `latest` was not intended to be a valid value for the `source` field and is not returned in responses. The documentation has been updated accordingly.

---

### 20 May 2026

#### Individuals Other Income API

Existing version 2.0 updated in Sandbox with the following changes:

##### Changed

`RULE_UNALIGNED_CESSATION_TAX_YEAR` can now be returned without using Gov-Test-Scenario `UNALIGNED_CESSATION_TAX_YEAR` for the following endpoint:

- Create and Amend Other Income

##### Removed

Gov-Test-Scenario `UNALIGNED_CESSATION_TAX_YEAR` is no longer required to simulate `RULE_UNALIGNED_CESSATION_TAX_YEAR` for the following endpoint:

- Create and Amend Other Income

---

### 15 May 2026

#### Self Assessment Individual Details API

Existing version 2.0 updated in Sandbox and Production with the following changes:

##### Added

- Add a new error `CLIENT_NOT_MTD_ENROLLED` for cases where the submitted NINO is not enrolled for MTD

Existing version 2.0 updated in Sandbox with the following changes:

##### Added

- Add a new Gov-Test-Scenario `NOT_ENROLLED` to simulate scenarios where the submitted NINO is not enrolled for MTD

---

### 12 May 2026

#### Property Business API

Existing version 6.0 updated in Sandbox with the following changes:

##### Changed

`RULE_DUPLICATE_COUNTRY_CODE` can now be returned without using Gov-Test-Scenario `DUPLICATE_COUNTRY_CODE` for the following endpoints:

- Create and Amend a Foreign Property Annual Submission
- Create or Amend a Foreign Property Cumulative Period Summary

##### Removed

Gov-Test-Scenario `DUPLICATE_COUNTRY_CODE` is no longer required to simulate `RULE_DUPLICATE_COUNTRY_CODE` for the following endpoints:

- Create and Amend a Foreign Property Annual Submission
- Create or Amend a Foreign Property Cumulative Period Summary

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox and Production with the following changes:

##### Added

Trigger a Business Source Adjustable Summary:

- Add a new error `RULE_ACCOUNTING_PERIOD_NOT_ALIGNED` for cases where the submitted accounting period does not align to a complete tax year
- Update the documentation to include this error

No additional validation is introduced. The new error and documentation updates provide more informative feedback for an existing validation rule.

#### Self Employment Business API

Existing version 5.0 updated in Sandbox and Production with the following changes:

##### Changed

Create and Amend Self-Employment Annual Submission:

* Deprecate optional field `adjustments.overlapReliefUsed` from the request body for tax years 2024-25 onwards
* Add a new error `RULE_OVERLAP_RELIEF_USED_NOT_ALLOWED` for tax years 2024-25 onwards

Retrieve a Self-Employment Annual Submission:

* Deprecate optional field `adjustments.overlapReliefUsed` from the response body for tax years 2024-25 onwards

---

### 11 May 2026

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox and Production with the following changes:

##### Changed

Retrieve a Self-Employment Business Source Adjustable Summary:

Deprecate the following optional fields from the response body for tax years 2024-25 onwards:

- `adjustableSummaryCalculation.accountingAdjustments.overlapReliefUsed`
- `adjustedSummaryCalculation.accountingAdjustments.overlapReliefUsed`

---

### 1 May 2026

#### Retirement of API versions

The below API versions, which had previously been deprecated, have now been retired and are no longer available in Sandbox or Production.

- Individual Calculations API v7.0
- Business Details API v1.0

### CIS Deductions API

Existing version 3.0 updated in Sandbox and Production with the following changes:

##### Added

Create CIS Deductions for Subcontractor:

- Add new error `FORMAT_CONTRACTOR_NAME`
- The documentation has also been updated to clarify the expected format of `contractorName` in the request body. Note that there is no additional validation being applied, the new error and documentation changes were added to provide more informative feedback to users regarding the pre-existing validation.

---

### 29 April 2026

#### Individual Calculations API

Existing version 8.0 updated in Sandbox for tax years 2026-27 onwards with the following changes:

##### Added

Retrieve a Self Assessment Tax Calculation:

- Add a new enum value `partner-income` to `calculation.endOfYearEstimate.incomeSource[].incomeSourceType`

---

### 24 April 2026

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox and Production with the following changes:

##### Changed

Retrieve a Self-Employment Business Source Adjustable Summary:

Deprecate the following optional fields from the response body for all tax years
(these fields are deprecated and will be reinstated in a future release):

- `adjustableSummaryCalculation.accountingAdjustments.averagingAdjustment`
- `adjustedSummaryCalculation.accountingAdjustments.averagingAdjustment`

---

### 22 April 2026

#### Self Employment Business API

Existing version 5.0 updated in Sandbox and Production with the following changes:

##### Changed

Deprecated field `adjustments.averagingAdjustment` for the following endpoints:

- Create and Amend Self-Employment Annual Submission
- Retrieve a Self-Employment Annual Submission

---

### 16 April 2026

#### Deprecation of API versions

The below API versions are deprecated in Sandbox and Production and will no longer accept new subscriptions. Existing subscriptions will continue to work.

- Individuals Capital Gains Income API v2.0
- Individuals Reliefs API v2.0

---

### 7 April 2026

#### Self Assessment Individual Details API

Existing version 2.0 updated in Sandbox and Production with the following changes:

##### Added

Retrieve ITSA Status:

The following enum values have been added to `itsaStatuses[].itsaStatusDetails[].statusReason`:

- `Capacitor`
- `Residence and remittance`
- `Ministers of religion`
- `Lloyds underwriters`
- `Blind persons allowance`
- `Married couples allowance`
- `Return not considered`

---

### 2 April 2026

#### Individuals Other Income API

Existing version 2.0 updated in Sandbox and Production with the following changes:

##### Added

Create and Amend Other Income:

Add new errors `FORMAT_CUSTOMER_REFERENCE`, `FORMAT_BUSINESS_NAME`, `FORMAT_BUSINESS_DESCRIPTION` and `FORMAT_INCOME_SOURCE` for tax years 2023–24 onwards

The documentation has also been updated to clarify the expected format of the following fields within the `postCessationReceipts[]` array in the request body for tax years 2023–24 onwards:  
- `customerReference`
- `businessName`
- `businessDescription`
- `incomeSource`

Note that there is no additional validation being applied, the new errors and documentation changes were added to provide more informative feedback to users regarding the pre-existing validation

---

### 24 March 2026

#### Self Assessment Individual Details API

Existing version 2.0 updated in Production with the following changes:

##### Added

Enum value: `Digitally Exempt` for `itsaStatuses[].itsaStatusDetails[].status`

##### Changed

Deprecated enum value: `Non Digital` for `itsaStatuses[].itsaStatusDetails[].status`

#### Individual Calculations API

Existing version 8.0 updated in Production with the following changes:

##### Added

Added new tax year specific schemas for tax years 2026-27 onwards for the following endpoint:

- Retrieve a Self Assessment Tax Calculation

Existing versions 7.0 & 8.0 updated in Production with the following changes:

##### Added

Retrieve a Self Assessment Tax Calculation:

Enum value: `Digitally Exempt` for `inputs.personalInformation.itsaStatus`

##### Changed

Retrieve a Self Assessment Tax Calculation:

The minimum value has been set to -99999999999.99 for tax years 2025-26 onwards for the following fields:
- `calculation.endOfYearEstimate.cgtAmount`
- `calculation.endOfYearEstimate.incomeTaxNicAndCgtAmount`
- `calculation.taxCalculation.totalIncomeTaxAndNicsAndCgt`

Deprecated enum value: `Non Digital` for `inputs.personalInformation.itsaStatus`

#### Property Business API

Existing version 6.0 updated in Production with the following changes:

##### Added

The following endpoints have been added for tax years 2026-27 onwards:

- Create Foreign Property Details
- Retrieve Foreign Property Details
- Update Foreign Property Details

The following endpoints have new schemas for tax year 2026–27 onwards:

- Create and Amend a Foreign Property Annual Submission
- Retrieve a Foreign Property Annual Submission
- Create and Amend a Foreign Property Cumulative Period Summary
- Retrieve a Foreign Property Cumulative Period Summary

Add a new query parameter `propertyId` for tax years 2026–27 onwards for the following endpoints:

- Retrieve a Foreign Property Annual Submission
- Retrieve a Foreign Property Cumulative Period Summary

Add a new error `FORMAT_PROPERTY_ID` for tax years 2026–27 onwards for the following endpoints:

- Create and Amend a Foreign Property Annual Submission
- Retrieve a Foreign Property Annual Submission
- Create and Amend a Foreign Property Cumulative Period Summary
- Retrieve a Foreign Property Cumulative Period Summary

Add a new error `RULE_PROPERTY_ID_MISMATCH` for tax years 2026–27 onwards for the following endpoints:

- Create and Amend a Foreign Property Annual Submission
- Create and Amend a Foreign Property Cumulative Period Summary

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Production with the following changes:

##### Added

The following endpoints have new schemas for tax year 2026–27 onwards:

- Retrieve a Foreign Property Business Source Adjustable Summary
- Submit Foreign Property Accounting Adjustments

Add new errors `FORMAT_PROPERTY_ID`, `RULE_PROPERTY_ID_MISMATCH` and `DUPLICATE_PROPERTY_ID` for tax years 2026–27 onwards for the following endpoint:

- Submit Foreign Property Accounting Adjustments

#### Individuals State Benefits API

Existing version 2.0 updated in Production with the following changes:

##### Added

Amend State Benefit Amounts:

Add a new error `RULE_TAX_DEDUCTION_NOT_ALLOWED` for tax years 2024-25 onwards

#### Individuals Capital Gains Income API

New API version 3.0 added in Production with the following changes:

##### Added

The following endpoints have been created for all supported tax years to replace the 'Retrieve All CGT Residential Property Disposals and Overrides' endpoint:
- Retrieve 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Retrieve CGT Residential Property Disposals (non-PPD)

These endpoints return data separately for payment for property disposal (PPD) and non payment for property disposal (non-PPD).

The following endpoints have new schemas for tax year 2025–26 onwards:
- Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Retrieve 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Create and Amend CGT Residential Property Disposals (non-PPD)
- Retrieve CGT Residential Property Disposals (non-PPD)
- Create and Amend Other Capital Gains and Disposals
- Retrieve Other Capital Gains and Disposals

##### Removed
The 'Retrieve All CGT Residential Property Disposals and Overrides' endpoint, which returned both PPD and non-PPD data, has been removed and replaced by the following endpoints:

- Retrieve 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Retrieve CGT Residential Property Disposals (non-PPD)

---

### 23 March 2026

#### Individual Calculations API

Existing version 8.0 updated in Sandbox for tax years 2026-27 onwards with the following changes:

##### Added

Retrieve a Self Assessment Tax Calculation:

- Add a new enum value `plan5` to `inputs.personalInformation.studentLoanPlan[].planType` and `calculation.studentLoans.[].planType`
- Add new optional fields `nic2Amount` and `nic4Amount` to `calculation.taxCalculation.nics`
- Add a new optional field `adjustmentToProfitsForClass4` to `calculation.taxCalculation.nics.class4Nics`
- Add a new enum value `partner-income` to `inputs.incomeSources.nonBusinessIncomeSources[].incomeSourceType`
- Add a new optional object `partnerIncome` to `calculation` and `calculation.reliefs.residentialFinanceCosts`
- Add a new optional field `taxTakenOffPartnerIncome` to `calculation.taxDeductedAtSource`
- Add a new optional field `totalPartnershipLossesBroughtForward` to `calculation.allowancesAndDeductions`

##### Removed

Retrieve a Self Assessment Tax Calculation:

- Remove enum values `new-claim-event`, `new-loss-event`, `updated-claim-event` and `updated-loss-event` from `metadata.calculationReason`
- Remove optional arrays `claims` and `lossesBroughtForward` from `inputs`
- Remove optional object `lossesAndClaims` from `calculation`
- Remove optional fields `totalClass4LossesAvailable,` `totalClass4LossesCarriedForward` and `totalClass4LossesUsed` from `calculation.taxCalculation.nics.class4Nics`
- Remove optional fields `nic2NetOfDeductions` and `nic4NetOfDeductions` from `calculation.taxCalculation.nics`
- Remove optional fields `broughtForwardCarrySidewaysIncomeTaxLossesUsed`, `broughtForwardClass4LossesUsed`,
`carrySidewaysClass4LossesUsed`, `carrySidewaysIncomeTaxLossesUsed`, `class4Loss`, `totalBroughtForwardClass4Losses`,
`totalClass4LossesCarriedForward` and `totalIncomeTaxLossesCarriedForward` from `calculation.businessProfitAndLoss`

#### Individual Losses API

New API version 7.0 added in Sandbox with the following changes:

##### Added

The following endpoints have been created for tax years 2026-27 onwards:

- Retrieve Losses and Claims
- Create or Amend Losses and Claims
- Delete Losses and Claims

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`;
otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error.

#### Individuals Partner Income API

New API version 1.0 added in Sandbox with the following changes:

##### Added

The following endpoints have been created for tax years 2026-27 onwards:

- List All Partner Income Submissions
- Create or Amend Partner Income
- Retrieve Partner Income
- Delete Partner Income

#### Individuals Tax Liability Adjustments API

New API version 1.0 added in Sandbox with the following changes:

##### Added

The following endpoints have been created for tax years 2026-27 onwards:

- Retrieve Tax Liability Adjustments
- Create or Amend Tax Liability Adjustments
- Delete Tax Liability Adjustments

Add a new optional header `suspend-temporal-validations` (Sandbox only) to allow in-year submissions when set to `true`;
otherwise, in-year submissions return `RULE_TAX_YEAR_NOT_ENDED` error.

---

### 2 March 2026

#### Individuals Dividends Income API

Existing version 2.0 updated in Sandbox with the following change:

##### Changed

Changed the default Gov-Test-Scenario Header Value from `DELETE` to `N/A - DEFAULT` for the following endpoint:

- Delete a UK Dividends Income Annual Summary


#### Individuals Reliefs API

Existing versions 2.0 and 3.0 updated in Sandbox with the following changes:

##### Changed

Changed the default Gov-Test-Scenario Header Value from `DELETE` to `N/A - DEFAULT` for the following endpoint:

- Delete Charitable Giving Tax Relief

---

### 2 February 2026

#### Business Details API

Existing versions 1.0 and 2.0 updated in Sandbox and Production with the following changes:

##### Removed

Remove the deprecated field `accountingType` for the following endpoint:

- Retrieve Business Details

To retrieve an accounting type, use the `Retrieve Accounting Type` endpoint available in version 2.0.
To update an accounting type, use the `Update Accounting Type` endpoint available in version 2.0.

---

### 29 January 2026

#### Individuals Capital Gains Income API

The following change is now available to existing versions 2.0 and 3.0 in Sandbox and Production.

##### Added

Added a new error `RULE_INCORRECT_NON_STANDARD_GAINS` restricting requests to supply at least one of `carriedInterestGain`, `attributedGains` or `otherGains` when a `nonStandardGains` is supplied for tax years 2024-25 and before for the following endpoint:
 - Create and Amend Other Capital Gains and Disposals
---

### 22 January 2026

#### Individuals Losses API

The following change is now available in Sandbox and Production.

##### Added

Add a new error `RULE_TAX_YEAR_FOR_VERSION_NOT_SUPPORTED` restricting requests to only support tax years up to 2025-26 for version 6.0 for the following endpoints:
- Create a Brought Forward Loss
- Amend a Brought Forward Loss Amount
- List Brought Forward Losses
- Delete a Brought Forward Loss
- Create a Loss Claim
- List Loss Claims
- Delete a Loss Claim
- Amend a Loss Claim Type
- Amend Loss Claims Order

Version 7.0 which is in development must be used for tax years 2026-27 onwards.

---

### 21 January 2026

#### Business Source Adjustable Summary (BSAS) API

##### Documentation update

The following changes are now available in Sandbox and Production.

##### Fixed

Remove the field `electricChargePointAllowance` for tax years 2025-26 onwards for the following endpoints:

- Retrieve a Self-Employment Business Source Adjustable Summary
- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business Source Adjustable Summary

---

### 9 January 2026

#### Retirement of API versions

The below API versions, which had previously been deprecated, have now been retired and are no longer available in Sandbox or Production.

- Business Source Adjustable Summary (BSAS) API v6.0
- CIS Deductions API v2.0
- Individual Calculations API v6.0
- Individual Losses API v4.0 and v5.0
- Individuals Capital Gains Income API v1.0
- Individuals Charges API v2.0
- Individuals Disclosures API v1.0
- Individuals Dividends Income API v1.0
- Individuals Employments Income API v1.0
- Individuals Expenses API v2.0
- Individuals Foreign Income API v1.0
- Individuals Insurance Policies Income API v1.0
- Individuals Other Income API v1.0
- Individuals Pensions Income API v1.0
- Individuals Reliefs API v1.0
- Individuals Savings Income API v1.0
- Individuals State Benefits API v1.0
- Other Deductions API v1.0
- Property Business API v5.0
- Self Assessment Accounts API v3.0
- Self Employment Business API v4.0

---

### 8 January 2026

#### Business Details API

Existing version 2.0 updated in Sandbox and Production with the following change.

##### Removed

Remove HATEOAS links from all endpoints.

#### Self Assessment Test Support API

Existing version 1.0 updated in Sandbox with the following change.

##### Removed

Remove HATEOAS links from all endpoints.

---

### 16 December 2025

#### Individuals Employments Income API

Existing version 2.0 updated in Production with the following changes:

##### Added

The following endpoints have been added for tax years 2025-26 onwards:

- Create or Amend Student Loan Benefits in Kind
- Retrieve Student Loan Benefits In Kind
- Delete Student Loan Benefits in Kind

#### Business Details API

Existing version 2.0 updated in Production with the following changes:

##### Added

The following endpoint has been created with no minimum tax year restriction:

- Retrieve Late Accounting Date Rule Election

The following endpoints have been added for tax years 2025-26 onwards:

- Withdrawal of Late Accounting Date Rule Disapplication
- Disapply Late Accounting Date Rule

##### Removed

Retrieve Accounting Type endpoint:

Remove the minimum tax year restriction which triggered the error `RULE_TAX_YEAR_NOT_SUPPORTED`.

#### Individuals Reliefs API

New API version 3.0 added in Production with the following changes:

##### Removed

Create and Amend Relief Investments:

The optional array `socialEnterpriseInvestment` has been removed from the request body for tax years 2025-26 onwards

Retrieve Relief Investments:

The optional array `socialEnterpriseInvestment` has been removed from the response body for tax years 2025-26 onwards

##### Changed

Create and Amend Relief Investments:

The following fields in the request body schema are now mandatory for tax years 2025-26 onwards:

- `vctSubscription[].name`
- `vctSubscription[].dateOfInvestment`
- `eisSubscription[].name`
- `eisSubscription[].knowledgeIntensive`
- `eisSubscription[].dateOfInvestment`
- `seedEnterpriseInvestment[].companyName`
- `seedEnterpriseInvestment[].dateOfInvestment`

The following field in the request body schema is now optional for tax years 2025-26 onwards:

- `vctSubscription[].uniqueInvestmentRef`

Retrieve Relief Investments:

The following fields in the response body schema are now mandatory for tax years 2025-26 onwards:

- `vctSubscription[].name`
- `vctSubscription[].dateOfInvestment`
- `eisSubscription[].name`
- `eisSubscription[].knowledgeIntensive`
- `eisSubscription[].dateOfInvestment`
- `seedEnterpriseInvestment[].companyName`
- `seedEnterpriseInvestment[].dateOfInvestment`

The following field in the response body schema is now optional for tax years 2025-26 onwards:

- `vctSubscription[].uniqueInvestmentRef`

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Production with the following changes:

##### Added

Retrieve a Self-Employment Business Source Adjustable Summary:

Add the following optional fields to the response body for tax years 2025-26 onwards:

- `adjustableSummaryCalculation.adjustedProfit`
- `adjustedSummaryCalculation.adjustedProfit`
- `adjustableSummaryCalculation.outstandingBusinessIncome`
- `adjustedSummaryCalculation.outstandingBusinessIncome`

#### Business Income Source Summary (BISS) API

Existing version 3.0 updated in Production with the following changes:

##### Added

Retrieve a Business Income Source Summary:

Add the following optional fields to the response body for tax years 2025-26 onwards:

- `profit.adjusted`
- `outstandingBusinessIncome`

#### Self Assessment Accounts API

Existing versions 3.0 and 4.0 updated in Production with the following changes:

#### Added

Add new field `changeTimestamp` in the `chargeHistoryDetails` array in the response body for the following endpoints:

- Retrieve History of a Self Assessment Charge
- Retrieve History of a Self Assessment Charge by Transaction ID
- Retrieve History of a Self Assessment Charge by Charge Reference

Deprecated field `changeDate` to be replaced by the new field `changeTimestamp` in the `chargeHistoryDetails` array for the mentioned endpoints.

Existing version 4.0 updated in Production with the following changes:

##### Added

Add new optional field `codedOutStatus` to the array `items` inside the array `financialDetails` to the response body for the following endpoint:

- Retrieve Self Assessment Balance and Transactions

#### Individual Calculations API

Existing versions 7.0 and 8.0 updated in Production with the following changes:

#### Changed

Retrieve a Self Assessment Tax Calculation:

Deprecations in the response body for tax years 2025–26 onwards:
- Field: `calculation.reliefs.reliefsClaimed[].reliefsClaimedDetail.socialEnterpriseName`
- Enum value: `social-enterprise-investment` for `calculation.reliefs.reliefsClaimed[].type`

Existing version 8.0 updated in Production with the following change:

##### Added

Retrieve a Self Assessment Tax Calculation endpoint:

Add two new optional fields, `calculation.businessProfitAndLoss.adjustedProfit` and `calculation.businessProfitAndLoss.outstandingBusinessIncome`
to the response body for tax years 2025-26 onwards.

---

### 15 December 2025

#### Individual Calculations API

All versions updated in Sandbox with the following changes:

Retrieve a Self Assessment Tax Calculation:

##### Added

Enum value: `Digitally Exempt` for inputs{}.personalInformation{}.itsaStatus

##### Changed

Deprecated enum value: `Non Digital` for inputs{}.personalInformation{}.itsaStatus

Existing version 8.0 updated in Sandbox with the following changes:

##### Added

Added new tax year specific schemas for tax years 2026-27 onwards for the following endpoint:

Retrieve a Self Assessment Tax Calculation

#### Self Assessment Individual Details API

Existing version 2.0 updated in Sandbox with the following changes:

##### Added

Enum value: `Digitally Exempt` for itsaStatuses[].itsaStatusDetails[].status

##### Changed

Deprecated enum value: `Non Digital` for itsaStatuses[].itsaStatusDetails[].status

#### Property Business API

Existing version 6.0 updated in Sandbox with the following changes:

##### Added

The following endpoints have been added for tax years 2026-27 onwards:

- Create Foreign Property Details
- Retrieve Foreign Property Details
- Update Foreign Property Details

The following endpoints have new schemas for tax year 2026–27 onwards:

- Create and Amend a Foreign Property Annual Submission
- Retrieve a Foreign Property Annual Submission
- Create and Amend a Foreign Property Cumulative Period Summary
- Retrieve a Foreign Property Cumulative Period Summary

Add a new query parameter `propertyId` for tax years 2026–27 onwards for the following endpoints:

- Retrieve a Foreign Property Annual Submission
- Retrieve a Foreign Property Cumulative Period Summary

Add a new error `FORMAT_PROPERTY_ID` for tax years 2026–27 onwards for the following endpoints:

- Create and Amend a Foreign Property Annual Submission
- Retrieve a Foreign Property Annual Submission
- Create and Amend a Foreign Property Cumulative Period Summary
- Retrieve a Foreign Property Cumulative Period Summary

Add a new error `RULE_PROPERTY_ID_MISMATCH` and the Gov-Test-Scenario `PROPERTY_ID_MISMATCH` for tax years 2026–27 onwards for the following endpoints:

- Create and Amend a Foreign Property Annual Submission
- Create and Amend a Foreign Property Cumulative Period Summary

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox with the following changes:

##### Added

The following endpoints have new schemas for tax year 2026–27 onwards:

- Retrieve a Foreign Property Business Source Adjustable Summary
- Submit Foreign Property Accounting Adjustments

Add new errors `FORMAT_PROPERTY_ID`, `RULE_PROPERTY_ID_MISMATCH`, `DUPLICATE_PROPERTY_ID` 
and the Gov-Test-Scenario `PROPERTY_ID_MISMATCH` for tax years 2026–27 onwards for the following endpoint:

- Submit Foreign Property Accounting Adjustments

#### Individuals State Benefits API

Version 2.0 updated in Sandbox with the following changes:

##### Added

Amend State Benefit Amounts:

Add a new error `RULE_TAX_DEDUCTION_NOT_ALLOWED` the Gov-Test-Scenario `TAX_DEDUCTION_NOT_ALLOWED` for tax years 2024-25 onwards 

#### Obligations API

Existing version 3.0 updated in Sandbox with the following changes:

##### Added

Add documentation response body example reflecting the aligned due date changes for tax years 2026–27 onwards for the following endpoint:

- Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations

##### Changed

Update Sandbox due dates for `CUMULATIVE` and `DYNAMIC` scenarios to align with quarterly changes for tax years 2026–27 onwards for the following endpoint:

- Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations

---

### 10 December 2025

#### Individual Calculations API

Existing versions 7.0 and 8.0 updated in Sandbox & Production with the following changes:

Retrieve a Self Assessment Tax Calculation:

##### Added

- Add new optional fields `incomeTaxChargedOnTransitionProfits` and `incomeTaxChargedAfterTransitionProfits` within `calculation.taxCalculation.incomeTax`

---

### 11 November 2025

#### Individual Calculations API

Existing versions 7.0 & 8.0 updated in Sandbox with the following changes for tax years 2025-26 onwards:

##### Changed

Retrieve a Self Assessment Tax Calculation:

The minimum value has been set to -99999999999.99 for the following fields:
- calculation/endOfYearEstimate/cgtAmount
- calculation/endOfYearEstimate/incomeTaxNicAndCgtAmount
- calculation/taxCalculation/totalIncomeTaxAndNicsAndCgt

#### Individuals Capital Gains Income API

New API version 3.0 added in Sandbox with the following changes:

##### Added

The following endpoints have been created for all supported tax years to replace the 'Retrieve All CGT Residential Property Disposals and Overrides' endpoint:
- Retrieve 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Retrieve CGT Residential Property Disposals (non-PPD)

These endpoints return data separately for payment for property disposal (PPD) and non payment for property disposal (non-PPD).

The following endpoints have new schemas for tax year 2025–26 onwards:
- Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Retrieve 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Create and Amend CGT Residential Property Disposals (non-PPD)
- Retrieve CGT Residential Property Disposals (non-PPD)
- Create and Amend Other Capital Gains and Disposals
- Retrieve Other Capital Gains and Disposals

##### Changed

Change success code from `200` to `204` for the following endpoints:
(Note: This change was previously omitted and has now been added for completeness.)
- Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Create and Amend CGT Residential Property Disposals (non-PPD)
- Create and Amend Other Capital Gains and Disposals

##### Removed
The 'Retrieve All CGT Residential Property Disposals and Overrides' endpoint, which returned both PPD and non-PPD data, has been removed and replaced by the following endpoints:

- Retrieve CGT Residential Property Disposals (non-PPD)
- Retrieve 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)

---

### 30 October 2025

#### Individual Calculations API

All versions updated in Sandbox and Production with the following changes:

##### Added

Trigger a Self Assessment Tax Calculation:

- Add a new error `RULE_INCOME_SOURCES_INVALID` for tax years 2023-24 onwards 

---

### 28 October 2025

#### Retirement of API versions

The below API versions, which had previously been deprecated, have now been retired and are no longer available in Sandbox or Production.

- Obligations API v2.0
- Property Business API v4.0
- Business Income Source Summary (BISS) API v2.0
- Business Source Adjustable Summary (BSAS) API v5.0
- Self Employment Business API v3.0

---

### 27 October 2025

#### Individuals Reliefs API

All versions updated in Sandbox and Production with the following changes:

##### Removed

Create and Amend Charitable Giving Tax Relief:

- The optional object `nonUkCharities` has been removed from the request body for tax years 2025-26 onwards

---
### 24 October 2025

#### Individuals Reliefs API

All versions updated in Sandbox and Production with the following changes:

##### Removed

Retrieve Charitable Giving Tax Relief:

- The optional object `nonUkCharities` has been removed from the response body for tax years 2025-26 onwards

---

### 16 October 2025

#### Deprecation of API versions

The below API versions are deprecated in Sandbox and Production and will no longer accept new subscriptions. Existing subscriptions will continue to work.

- Business Details API v1.0
- Individual Calculations API v7.0

---
### 1 October 2025

#### Individuals Capital Gains Income API

Existing version 2.0 updated in Sandbox and Production with the following changes:

##### Removed

Remove error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for the following endpoints:

- Create and Amend CGT Residential Property Disposals (non-PPD)
- Delete CGT Residential Property Disposals (non-PPD)
- Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Delete 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Create and Amend Other Capital Gains and Disposals
- Delete Other Capital Gains and Disposals

---

### 29 September 2025

#### Individuals Capital Gains Income API

All versions updated in Sandbox and Production with the following changes:

##### Changed

The following endpoints have been restricted to tax years up to and including 2024-25:

- Retrieve All CGT Residential Property Disposals and Overrides
- Create and Amend CGT Residential Property Disposals (non-PPD)
- Delete CGT Residential Property Disposals (non-PPD)
- Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Delete 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Retrieve Other Capital Gains and Disposals
- Create and Amend Other Capital Gains and Disposals
- Delete Other Capital Gains and Disposals

---

### 25 September 2025

#### Individual Calculations API

Version 5.0 of this API, which had previously been deprecated, has now been retired and is no longer available in Sandbox or Production. The documentation for version 5.0 has also been removed.

---

### 22 September 2025

#### Business Source Adjustable Summary (BSAS) API

All versions updated in Sandbox and Production with the following changes:

##### Changed

Update validation for `residentialFinancialCost` in the request body to allow negative numbers for all tax years for the following endpoints:

- Submit UK Property Accounting Adjustments
- Submit Foreign Property Accounting Adjustments

---

### 15 September 2025

#### Business Details API

New API version 2.0 added in Production with the following changes:

##### Added

The following endpoint has been created with no minimum tax year restriction:
- Retrieve Accounting Type

The following endpoints have been created for tax years 2025-26 onwards:
- Update Accounting Type
- Retrieve Periods of Account
- Create or Update Periods of Account

Create and Amend Quarterly Period Type for a Business:
- Add a new error `RULE_REQUEST_CANNOT_BE_FULFILLED`

##### Changed

Retrieve Business Details:
- `accountingPeriods` array in the response body is now optional

Existing version 2.0 updated in Sandbox with the following changes:

##### Added

The following endpoint has been created with no minimum tax year restriction:
- Retrieve Late Accounting Date Rule Election

The following endpoints have been added for tax years 2025-26 onwards:
- Withdrawal of Late Accounting Date Rule Disapplication
- Disapply Late Accounting Date Rule

All versions updated in Sandbox and Production with the following change:

##### Changed

Retrieve Business Details:
- The `accountingType` field in the response body has been deprecated

#### Individual Calculations API

All versions updated in Production for tax years 2024–25 onwards with the following change:

##### Changed

Retrieve a Self Assessment Tax Calculation:
- Update `payrollId` regex to set character limit to 35 and allow `#`

Existing version 7.0 updated in Production for tax years 2025-26 onwards with the following changes:

##### Added

Retrieve a Self Assessment Tax Calculation:
- Add a new object `highIncomeChildBenefitCharge` within the calculation object
- Add a new field `highIncomeBenefitCharge` within `calculation.taxCalculation.incomeTax`

New API version 8.0 added in Production with the following changes:

##### Added

Retrieve a Self Assessment Tax Calculation for tax years 2025-26 onwards:
- Add a new object `highIncomeChildBenefitCharge` within the calculation object
- Add a new field `highIncomeBenefitCharge` within `calculation.taxCalculation.incomeTax`

##### Removed

Remove 'List Self Assessment Tax Calculations Old' endpoint where taxYear is a query parameter rather than path parameter.

Existing versions 7.0 and 8.0 updated in Sandbox with the following changes:

##### Changed

Retrieve a Self Assessment Tax Calculation:

Deprecations in the response body for tax years 2025–26 onwards:
- Field: `calculation.reliefs.reliefsClaimed[].reliefsClaimedDetail[].socialEnterpriseName`
- Enum value: `social-enterprise-investment` for `calculation.reliefs.reliefsClaimed[].type`

All versions updated in Sandbox and Production with the following change:

##### Changed

Retrieve a Self Assessment Tax Calculation:

Updated documentation to remove the regex pattern and add minimum and maximum string length to the description of the following field:

- `inputs.constructionIndustryScheme[].contractorName`

#### Individuals Employments Income API

All versions updated in Production with the following changes:

##### Changed

Add a Custom Employment:
- Update `payrollId` regex to allow `#`
- Update `payrollId` description to state that up to 38 characters are allowed, but only 35 will be retained during submission

Amend a Custom Employment:
- Update `payrollId` regex to allow `#`
- Update `payrollId` description to state that up to 38 characters are allowed, but only 35 will be retained during submission

Retrieve an Employment:
- Update `payrollId` regex to set character limit to 35 and allow `#`

Retrieve an Employment and its Financial Details:
- Update `payrollId` regex for tax years 2024–25 onwards to set character limit to 35 and allow `#`

Existing version 2.0 updated in Sandbox with the following changes:

##### Added

The following endpoints have been added for tax years 2025-26 onwards:
- Create or Amend Student Loan Benefits in Kind
- Retrieve Student Loan Benefits In Kind
- Delete Student Loan Benefits in Kind

#### Individuals Charges API

Existing version 3.0 updated in Production with the following changes:

##### Added

The following endpoints have been created for tax years 2025-26 onwards:
- Create or Amend High Income Child Benefit Charge Submission
- Retrieve High Income Child Benefit Charge Submission
- Delete High Income Child Benefit Charge Submission

#### Individuals Dividends Income API

Existing version 2.0 updated in Production with the following changes:

##### Added

The following endpoints have been created for tax years 2025-26 onwards:
- Create or Amend Additional Directorship and Dividend Information
- Retrieve Additional Directorship and Dividend Information
- Delete Additional Directorship and Dividend Information

#### Individuals Savings Income API

Existing version 2.0 updated in Production with the following change:

##### Added

The following endpoint has been created:
- Update a UK Savings Account Name

#### Individuals Reliefs API

New API version 3.0 added in Sandbox with the following changes:

##### Removed

Create and Amend Relief Investments:
- The optional array `socialEnterpriseInvestment` has been removed from the request body for tax years 2025-26 onwards

Retrieve Relief Investments:
- The optional array `socialEnterpriseInvestment` has been removed from the response body for tax years 2025-26 onwards

##### Changed

Create and Amend Relief Investments:

The following fields in the request body schema are now mandatory for TY 25-26 onwards:

- `vctSubscription[].name`
- `vctSubscription[].dateOfInvestment`
- `eisSubscription[].name`
- `eisSubscription[].knowledgeIntensive`
- `eisSubscription[].dateOfInvestment`
- `seedEnterpriseInvestment[].companyName`
- `seedEnterpriseInvestment[].dateOfInvestment`

The following field in the request body schema is now optional for TY 25-26 onwards:

- `vctSubscription[].uniqueInvestmentRef`

Retrieve Relief Investments:

The following fields in the response body schema are now mandatory for TY 25-26 onwards:

- `vctSubscription[].name`
- `vctSubscription[].dateOfInvestment`
- `eisSubscription[].name`
- `eisSubscription[].knowledgeIntensive`
- `eisSubscription[].dateOfInvestment`
- `seedEnterpriseInvestment[].companyName`
- `seedEnterpriseInvestment[].dateOfInvestment`

The following field in the response body schema is now optional for TY 25-26 onwards:

- `vctSubscription[].uniqueInvestmentRef`

Existing versions 1.0 and 2.0 have been updated in Sandbox and Production with the following changes:

Tax years after 2024-25 are no longer supported for the following endpoints:

- Retrieve Relief Investments
- Create and Amend Relief Investments

#### CIS Deductions API

All versions updated in Sandbox and Production with the following changes:

##### Changed

Retrieve CIS Deductions for Subcontractor:

Updated documentation to add minimum and maximum string length to the description of the following field:

- `cisDeductions[].contractorName`

---

### 3 September 2025

#### Self Assessment Accounts API

Existing versions 3.0 and 4.0 updated in Sandbox with the following changes:

#### Added


Add new field `chargeDetails.changeTimestamp` to the `chargeHistoryDetails` array in the response body for the following endpoints:

- Retrieve History of a Self Assessment Charge
- Retrieve History of a Self Assessment Charge by Transaction ID
- Retrieve History of a Self Assessment Charge by Charge Reference

Deprecated field `chargeDetails.changeDate` to be replaced by the new field `chargeDetails.changeTimestamp` for the mentioned endpoints.

---

### 2 September 2025

#### Self Assessment Accounts API

Existing version 4.0 updated in Sandbox with the following changes:

##### Added

Add new optional field `codedOutStatus` to the array `items` inside the array `financialDetails` to the response body for the following endpoint:

- Retrieve Self Assessment Balance and Transactions

---

### 20 August 2025

#### Obligations API

All versions updated in Sandbox and Production:

##### Removed

Retrieve Income Tax (Self Assessment) End of Period Statement Obligations:

Endpoint and Documentation removed from Obligations API.

---

### 18 August 2025

#### Business Income Source Summary (BISS) API

Existing version 3.0 updated in Sandbox with the following changes:

##### Added

Retrieve a Business Income Source Summary:

Add the following optional fields to the response body for tax years 2025-26 onwards:

- `profit.adjusted`
- `outstandingBusinessIncome`

---

### 15 August 2025

#### Business Source Adjustable Summary (BSAS) API

Existing version 7.0 updated in Sandbox with the following changes:

##### Added

Retrieve a Self-Employment Business Source Adjustable Summary:

Add the following optional fields to the response body for tax years 2025-26 onwards:

- `adjustableSummaryCalculation.adjustedProfit`
- `adjustedSummaryCalculation.adjustedProfit`
- `adjustableSummaryCalculation.outstandingBusinessIncome`
- `adjustedSummaryCalculation.outstandingBusinessIncome`

##### Changed

Retrieve a Self-Employment Business Source Adjustable Summary:

Deprecate the following optional fields from the response body for tax years 2025-26 onwards 
(these fields are deprecated and will be removed in a future release):

- `adjustableSummaryCalculation.additions.outstandingBusinessIncome`
- `adjustedSummaryCalculation.additions.outstandingBusinessIncome`

~~##### Removed
Retrieve a Self-Employment Business Source Adjustable Summary:
Remove the following optional fields from the response body for tax years 2025-26 onwards:
`adjustableSummaryCalculation.additions.outstandingBusinessIncome` and  `adjustedSummaryCalculation.additions.outstandingBusinessIncome`~~
(Note: These fields are deprecated, not yet removed, and remain supported until a future release.)

---

### 11 August 2025

#### Business Details API

Existing version 2.0 updated in Sandbox with the following change:

##### Removed

Retrieve Accounting Type endpoint:

Remove the minimum tax year restriction which triggered the error `RULE_TAX_YEAR_NOT_SUPPORTED`.

#### Individual Calculations API

Existing version 8.0 updated in Sandbox with the following change:

##### Added

Retrieve a Self Assessment Tax Calculation endpoint:

Add two new optional fields, `calculation.businessProfitAndLoss.adjustedProfit` and `calculation.businessProfitAndLoss.outstandingBusinessIncome`
to the response body for tax years 2025-26 onwards.

---

### 8 July 2025

#### Business Details API

Existing version 2.0 updated in Sandbox with the following change:

##### Changed

Retrieve Business Details endpoint: 

`accountingPeriods` array in the response body is now optional.

---

### 19 June 2025

#### Deprecation of API versions

The below API versions are deprecated in Sandbox and Production and will no longer accept new subscriptions. Existing subscriptions will continue to work.

- CIS Deductions API v2.0
- Individual Losses API v5.0
- Individuals Capital Gains Income API v1.0
- Individuals Charges API v2.0
- Individuals Disclosures API v1.0
- Individuals Dividends Income API v1.0
- Individuals Employments Income API v1.0
- Individuals Expenses API v2.0
- Individuals Foreign Income API v1.0
- Individuals Insurance Policies Income API v1.0
- Individuals Other Income API v1.0
- Individuals Pensions Income API v1.0
- Individuals Reliefs API v1.0
- Individuals Savings Income API v1.0
- Individuals State Benefits API v1.0
- Other Deductions API v1.0
- Property Business API v5.0
- Self Assessment Accounts API v3.0
- Business Source Adjustable Summary API v6.0
- Self Employment Business API v4.0

---

### 16 June 2025

#### Business Details API

New API version 2.0 added in Sandbox with the following changes:

##### Added

The following endpoints have been created for tax years 2025-26 onwards:
- Retrieve Accounting Type
- Update Accounting Type
- Retrieve Periods of Account
- Create or Update Periods of Account

Add a new error `RULE_REQUEST_CANNOT_BE_FULFILLED` for the following endpoint:
- Create and Amend Quarterly Period Type for a Business

##### Changed

Update the warning note in the documentation to state that the 'Create and Amend Quarterly Period Type for a Business' endpoint
will return a `RULE_REQUEST_CANNOT_BE_FULFILLED` error response if an invalid tax year or business ID is provided.

#### Business Source Adjustable Summary API

New API version 7.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Trigger a Business Source Adjustable Summary
- Submit Self-Employment Accounting Adjustments
- Submit UK Property Accounting Adjustments
- Submit Foreign Property Accounting Adjustments

Add a new field `zeroAdjustments` in the `adjustments` object of the response body for tax years 2024-25 onwards for the following endpoints:

- Retrieve a Self-Employment Business Source Adjustable Summary
- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business Source Adjustable Summary

Add a new Gov-Test-Scenario `SELF_EMPLOYMENT_ZERO_ADJUSTMENTS` for tax years 2024-25 onwards for the following endpoint:

- Retrieve a Self-Employment Business Source Adjustable Summary

Add a new Gov-Test-Scenario `UK_PROPERTY_ZERO_ADJUSTMENTS` for tax years 2024-25 onwards for the following endpoint:

- Retrieve a UK Property Business Source Adjustable Summary

Add a new Gov-Test-Scenario `FOREIGN_PROPERTY_ZERO_ADJUSTMENTS` for tax years 2024-25 onwards for the following endpoint:

- Retrieve a Foreign Property Business Source Adjustable Summary

Add a new array `countryLevelDetail` in the response body within the `adjustments` object for tax years 2025-26 onwards for the following endpoint:

- Retrieve a Foreign Property Business Source Adjustable Summary

Add a new field `zeroAdjustments` in the request body for tax years 2024-25 onwards for the following endpoint:

- Submit Self-Employment Accounting Adjustments

Add a new field `zeroAdjustments` in the request body within the `furnishedHolidayLet` object for tax year 2024-25 only and
within the `ukProperty` object for tax years 2024-25 onwards for the following endpoint:

- Submit UK Property Accounting Adjustments

Add a new field `zeroAdjustments` in the request body within the `foreignFhlEea` object for tax year 2024-25 only and
within the `foreignProperty` object for tax years 2024-25 onwards for the following endpoint:

- Submit Foreign Property Accounting Adjustments

Add a new array `countryLevelDetail` in the request body within the `foreignProperty` object for tax years 2024-25 onwards for the following endpoint:

- Submit Foreign Property Accounting Adjustments

Add new errors `RULE_ZERO_ADJUSTMENTS_INVALID` and `RULE_BOTH_ADJUSTMENTS_SUPPLIED` for tax years 2024-25 onwards for the following endpoints:

- Submit Self-Employment Accounting Adjustments
- Submit UK Property Accounting Adjustments
- Submit Foreign Property Accounting Adjustments

##### Changed

Change the `adjustments` array to an object for tax years 2025-26 onwards for the following endpoint:

- Retrieve a Foreign Property Business Source Adjustable Summary

Change the `foreignProperty` array to an object for tax years 2024-25 onwards for the following endpoint:

- Submit Foreign Property Accounting Adjustments

Change the fields in the response body within `adjustableSummaryCalculation.expenses`, `adjustments.expenses`, and
`adjustedSummaryCalculation.expenses` by removing the word *Allowable* for all tax years in the following endpoint:

- Retrieve a Self-Employment Business Source Adjustable Summary

Change the fields in the request body within `expenses` object by removing the word *Allowable* for all tax years in the following endpoint:

- Submit Self-Employment Accounting Adjustments

#### Individuals Expenses API

New API version 3.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Employment Expenses
- Create and Amend Employment Expenses
- Ignore Employment Expenses
- Create and Amend Other Expenses
- Delete Other Expenses

##### Changed

Change success code from `200` to `204` for the following endpoints:

- Create and Amend Employment Expenses
- Ignore Employment Expenses
- Create and Amend Other Expenses

##### Removed

Remove HATEOAS links from all endpoints.

#### Self Assessment Accounts API

New API version 4.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create or Amend Coding Out Underpayments and Debt Amounts
- Delete Coding Out Underpayments and Debt Amounts

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create or Amend Coding Out Underpayments and Debt Amounts

##### Removed

Removed HATEOAS links from all endpoints.

#### Individuals Employments Income API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Employment Financial Details
- Amend a Custom Employment
- Delete Employment Financial Details
- Add a Custom Employment
- Delete a Custom Employment
- Unignore Employment
- Delete non-PAYE Employment Income
- Delete Other Employment Income
- Create and Amend Non-PAYE Employment Income
- Create and Amend Other Employment Income
- Ignore Employment

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create and Amend Non-PAYE Employment Income

#### Individuals Disclosures API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Disclosures
- Create and Amend Disclosures

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create and Amend Disclosures

##### Removed

Removed HATEOAS links from all endpoints.

#### Individuals Dividends Income API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Dividends Income
- Delete Dividends Income
- Create and Amend a UK Dividends Income Annual Summary
- Delete a UK Dividends Income Annual Summary

#### Individuals Insurance Policies Income API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Insurance Policies Income
- Delete Insurance Policies Income

#### Individuals Foreign Income API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Foreign Income
- Create and Amend Foreign Income

#### Individuals Charges API

New API version 3.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Pension Charges
- Create and Amend Pension Charges

#### Individuals Reliefs API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Charitable Giving Tax Relief
- Delete Foreign Reliefs
- Create and Amend Foreign Reliefs
- Delete Other Reliefs
- Create and Amend Other Reliefs
- Delete Relief Investments
- Create and Amend Relief Investments
- Delete Pensions Reliefs
- Create and Amend Pensions Reliefs
- Create and Amend Charitable Giving Tax Relief

##### Changed

Change success code from `200` to `204` for the following endpoints:

- Create and Amend Charitable Giving Tax Relief
- Create and Amend Foreign Reliefs
- Create and Amend Other Reliefs
- Create and Amend Pensions Reliefs
- Create and Amend Relief Investments

##### Removed

Removed HATEOAS links from all endpoints.

#### Individuals Savings Income API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Savings Income
- Delete Savings Income
- Create and Amend a UK Savings Account Annual Summary

#### CIS Deductions API

New API version 3.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Amend CIS Deductions for Subcontractor
- Create CIS Deductions for Subcontractor
- Delete CIS Deductions for Subcontractor

##### Changed

Change `taxYear` from a query parameter to a path parameter for the following endpoint:

- Delete CIS Deductions for Subcontractor

##### Removed

Removed HATEOAS links from all endpoints.

#### Individuals Other Income API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Other Income
- Delete Other Income

#### Individuals Capital Gains Income API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete CGT Residential Property Disposals (non-PPD)
- Delete 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Delete Other Capital Gains and Disposals
- Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Create and Amend CGT Residential Property Disposals (non-PPD)
- Create and Amend Other Capital Gains and Disposals

#### Individuals State Benefits API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create State Benefit
- Delete State Benefit Amounts
- Delete State Benefit
- Unignore State Benefit
- Amend State Benefit Amounts
- Amend State Benefit
- Ignore State Benefit

#### Individuals Pensions Income API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Pensions Income
- Create and Amend Pensions Income

#### Other Deductions API

New API version 2.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Deductions
- Create and Amend Deductions

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create and Amend Deductions

##### Removed

Removed HATEOAS links from all endpoints.

#### Property Business API

New API version 6.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete a Property Annual Submission
- Create and Amend a Foreign Property Annual Submission
- Create and Amend a UK Property Business Annual Submission

#### Individual Losses API

New API version 6.0 added in Production with the following changes:

##### Added

Added a tax year URL path parameter for the following endpoints:

- Create a Brought Forward Loss
- Amend a Brought Forward Loss Amount
- Delete a Brought Forward Loss
- Amend a Loss Claim Type
- Delete a Loss Claim

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create a Brought Forward Loss
- Amend a Brought Forward Loss Amount
- Delete a Brought Forward Loss
- Create a Loss Claim
- Amend a Loss Claim Type
- Delete a Loss Claim
- Amend Loss Claims Order

#### Self Employment Business API

New API version 5.0 added in Production with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Self-Employment Annual Submission
- Delete a Self-Employment Annual Submission

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create and Amend a Self-Employment Cumulative Period Summary

---

### 13 June 2025

#### Individual Calculations API

New API version 8.0 added in Sandbox with the following changes:

##### Added

The following change is now available in Sandbox for version 8.0

Add a new `highIncomeChildBenefitCharge` object within the calculation object and a new `highIncomeBenefitCharge` field within `calculation.taxCalculation.incomeTax` for tax years 2025–26 onwards for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

##### Removed

Removed 'List Self Assessment Tax Calculations Old' endpoint where taxYear is a query parameter rather than path parameter.

#### Individuals Savings Income API

The following change is now available in Sandbox for version 2.0

##### Added

The following endpoint has been created:
- Update a UK Savings Account Name

---

### 12 June 2024

### Individual Calculations API

#### Deprecation of API versions

The below API versions are deprecated in Sandbox and Production and will no longer accept new subscriptions. Existing subscriptions will continue to work.

- Individual Calculations API v6.0

---

### 4 June 2025

#### Individuals Charges API

The following change is now available in Sandbox for versions 3.0

##### Added

The following endpoints have been created for tax years 2025-26 onwards:
- Create or Amend High Income Child Benefit Charge Submission
- Retrieve High Income Child Benefit Charge Submission
- Delete High Income Child Benefit Charge Submission

#### Individual Calculations API

The following change is now available in Sandbox for versions 7.0

##### Added

Add a new `highIncomeChildBenefitCharge` object within the calculation object and a new `highIncomeBenefitCharge` field within `calculation.taxCalculation.incomeTax` for tax years 2025–26 onwards for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

#### Individuals Dividends Income API

The following change is now available in Sandbox for versions 2.0

##### Added

The following endpoints have been created for tax years 2025-26 onwards:
- Create or Amend Additional Directorship and Dividend Information
- Retrieve Additional Directorship and Dividend Information
- Delete Additional Directorship and Dividend Information

---

### 30 May 2025

#### Property Business API

The following change is now available in Sandbox for versions 5.0 and 6.0.

##### Changed

Update `STATEFUL` Gov-Test-Scenario and description to reflect enhanced functionality based on ITSA status and income source simulated via specific business IDs.
The description also clarifies that support is limited to standard cumulative quarterly updates where no `commencementDate` is present.
This update applies to the following endpoints:
- Create or Amend a UK Property Cumulative Period Summary
- Create or Amend a Foreign Property Cumulative Period Summary

#### Self Employment Business API

The following change is now available in Sandbox for versions 4.0 and 5.0.

##### Changed

Update `STATEFUL` Gov-Test-Scenario and description to reflect enhanced functionality based on ITSA status and income source simulated via specific business IDs.
The description also clarifies that support is limited to standard cumulative quarterly updates where no `commencementDate` is present.
This update applies to the following endpoint:
- Create or Amend a Self-Employment Cumulative Period Summary

#### Business Source Adjustable Summary API

The following change is now available in Sandbox for versions 6.0 and 7.0.

##### Fixed

Fix `STATEFUL` Gov-Test-Scenario to support cumulative submissions for tax years 2025-26 onwards for the following endpoint:
- Trigger a Business Source Adjustable Summary

---

### 28 May 2025

#### Individual Employments Income API

#### Retrieve Other Employment Income & Create and Amend Other Employment Income

The below fields have been changed from mandatory to optional in version 2.0

- shareOption.optionNotExercisedButConsiderationReceived
- shareOption.classOfSharesAcquired
- lumpSums.taxableLumpSumsAndCertainIncome.taxTakenOffInEmployment
- lumpSums.benefitFromEmployerFinancedRetirementScheme.taxTakenOffInEmployment
- lumpSums.redundancyCompensationPaymentsOverExemption.taxTakenOffInEmployment

The below fields have been changed from optional to mandatory in version 2.0

- lumpSums.redundancyCompensationPaymentsUnderExemption.amount

---

### 27 May 2025

#### Deprecation of API versions

The below API versions are deprecated in Sandbox and Production and will no longer accept new subscriptions. Existing subscriptions will continue to work.

- Individual Losses API v4.0

---

### 13 May 2025

#### Individual Calculations API

The following change is now available in Sandbox and Production version 5.0 and 6.0.

##### Added

Add a new error `RULE_TAX_YEAR_FOR_VERSION_NOT_SUPPORTED` restricting requests to only support tax years up to 2024-25 for version 5.0 and 6.0. Version 7.0 must be used for tax years 2025-26 onwards for the following endpoints:

- Trigger a Self Assessment Tax Calculation
- Retrieve a Self Assessment Tax Calculation
- List Self Assessment Tax Calculations
- Submit a Self Assessment Final Declaration

---

### 28 April 2025

#### Self Assessment Accounts API

##### Removed

The `INCONSISTENT_QUERY_PARAMS` and `INVALID_DATE_RANGE` Gov-Test-Scenarios are no longer available in the Sandbox for the '[Retrieve Self Assessment Balance and Transactions](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-accounts-api/4.0/oas/page#tag/Payments-and-Liabilities/paths/~1accounts~1self-assessment~1%7Bnino%7D~1balance-and-transactions/get)' endpoint.

The errors that these test scenarios represented can now be triggered in the sandbox.

The `INCONSISTENT_QUERY_PARAMS` error can be triggered in the following scenarios:

- providing values for `fromDate` and `toDate`, or `docNumber` (or all 3), whilst `onlyOpenItems` is true
- providing no values for `fromDate` and `toDate`, or `docNumber` (or none of them), whilst `onlyOpenItems` is false (omitting the `onlyOpenItems` parameter will default its value to false)

The `INVALID_DATE_RANGE` error can be triggered by providing values for `fromDate` and `toDate` which are more than 732 days apart

---

### 24 April 2025

#### Deprecation of API versions

The below API versions are deprecated in Sandbox and Production and will no longer accept new subscriptions. Existing subscriptions will continue to work.

- Self Employment Business API v3.0
- Property Business API v4.0
- Business Source Adjustable Summary API v5.0
- Business Income Source Summary API v2.0
- Obligations API v2.0

#### Business Income Source Summary API

The following changes are now available in Sandbox and Production for all versions.

##### Added

Deprecated endpoints return the following response headers:
- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

For more details, see the [service guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/documentation/how-to-integrate.html#indicating-deprecation-in-headers).

---

### 23 April 2025

#### Self Assessment Individual Details API

The following change is now available in Sandbox for API version 2.0.

##### Added
Add enum values `MTD ITSA Opt-In` and `Digitally Exempt` to the `statusReason` field for the following endpoint:
- Retrieve ITSA Status

#### Self Assessment Test Support API

The following change is now available in Sandbox for API version 1.0.

##### Added
Add enum values `MTD ITSA Opt-In` and `Digitally Exempt` to the `statusReason` field for the following endpoint:
- Create and Amend Test ITSA Status

---

### 14 April 2025

#### Self Employment Business API

API version 4.0 is now available in Production, with the following changes.

##### Added
The following endpoints have been created for tax years 2025-26 onwards:
- Retrieve a Self-Employment Cumulative Period Summary
- Create and Amend a Self-Employment Cumulative Period Summary

##### Removed
Removed `allowances.electricChargePointAllowance` field for tax year 2025-26 onwards from the following:
- Request body in Create and Amend Self-Employment Annual Submission
- Response body in Retrieve a Self-Employment Annual Submission

Removed HATEOAS links from all endpoints.

##### Changed
Changed success code from 200 to 204 for the following endpoints:
- Amend a Self-Employment Period Summary
- Create and Amend Self-Employment Annual Submission

Changed `taxYear` from a query parameter to a path parameter for the following endpoints:
- Retrieve a Self-Employment Period Summary
- Amend a Self-Employment Period Summary
- List Self-Employment Period Summaries

The following endpoints no longer accept data for tax years 2025-26 onwards:
- Create a Self-Employment Period Summary
- Amend a Self-Employment Period Summary
- Retrieve a Self-Employment Period Summary
- List Self-Employment Period Summaries

#### Property Business API

API version 5.0 is now available in Production, with the following changes.

##### Added
The following endpoints have been created for tax years 2025-26 onwards:
- Create and Amend a UK Property Cumulative Period Summary
- Create and Amend a Foreign Property Cumulative Period Summary
- Retrieve a UK Property Cumulative Period Summary
- Retrieve a Foreign Property Cumulative Period Summary

##### Changed
Rename `costOfReplacingDomesticGoods` field to `costOfReplacingDomesticItems` for the following endpoints:
- Create and Amend a UK Property Business Annual Submission
- Retrieve a UK Property Business Annual Submission

Rename `foreignNonFhlProperty` array to `foreignProperty` for all tax years for the following endpoints:
- Create and Amend a Foreign Property Annual Submission
- Retrieve a Foreign Property Annual Submission

Rename object `ukNonFhlProperty` to `ukProperty` for all tax years for the following endpoints:
- Create and Amend a UK Property Business Annual Submission
- Retrieve a UK Property Business Annual Submission

Change `ukProperty` object to be mandatory for tax year 2025-26 onwards for the following endpoints:
- Create and Amend a UK Property Business Annual Submission
- Retrieve a UK Property Business Annual Submission

Change `foreignProperty` array to be mandatory for tax year 2025-26 onwards for the following endpoints:
- Create and Amend a Foreign Property Annual Submission
- Retrieve a Foreign Property Annual Submission

The following endpoints no longer accept data for tax years 2025-26 onwards:
- Create a Foreign Property Income & Expenses Period Summary
- Amend a Foreign Property Income & Expenses Period Summary
- Retrieve a Foreign Property Income & Expenses Period Summary
- Create a UK Property Income & Expenses Period Summary
- Amend a UK Property Income & Expenses Period Summary
- Retrieve a UK Property Income & Expenses Period Summary
- List Property Income and Expenses Period Summaries

##### Removed
Removed `allowances.electricChargePointAllowance` field for tax year 2025-26 onwards from the following:
- Request body in Create and Amend a UK Property Business Annual Submission and Create and Amend a Foreign Property Annual Submission
- Response body in Retrieve a UK Property Business Annual Submission and Retrieve a Foreign Property Annual Submission

Removed the object `ukFhlProperty` for tax year 2025-26 onwards for the following endpoint:
- Create and Amend a UK Property Business Annual Submission

Removed the object `foreignFhlEea` for tax year 2025-26 onwards for the following endpoint:
- Create and Amend a Foreign Property Annual Submission

Removed all FHL & Non-FHL related fields for the following endpoint:
- Retrieve a UK Property Business Annual Submission

Removed all FHL-EEA & Non-FHL related fields for the following endpoint:
- Retrieve a Foreign Property Annual Submission

#### Individual Calculations API

API version 7.0 is now available in Production, with the following changes.

##### Added
The following endpoint has been created where taxYear is a path parameter rather than query parameter:
- List Self Assessment Tax Calculations

Added optional fields `metadata.finalisationTimestamp` and `metadata.confirmationTimestamp` for tax year 2025-26 onwards for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

Added calculation type parameter with possible values `in-year` and `intent-to-finalise` for all tax years for the following endpoints:
- Trigger a Self Assessment Tax Calculation
- List Self Assessment Tax Calculations

Added calculation type parameter with possible value `final-declaration` for all tax years for the following endpoints:
- List Self Assessment Tax Calculations
- Submit a Self Assessment Final Declaration

Added calculation type parameter with possible value `intent-to-amend` for tax year 2025-26 onwards for the following endpoints:
- Trigger a Self Assessment Tax Calculation
- List Self Assessment Tax Calculations

Added calculation type parameter with possible value `confirm-amendment` for tax year 2025-26 onwards for the following endpoints:
- List Self Assessment Tax Calculations
- Submit a Self Assessment Final Declaration

Added new tax year specific schemas for tax years 2022-23 or before, 2023-24 and 2024-25, and 2025-26 onwards for the following endpoint:
- List Self Assessment Tax Calculations

Add a new error `FORMAT_CALCULATION_TYPE` for the following endpoints:
- List Self Assessment Tax Calculations
- Submit a Self Assessment Final Declaration

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` for the following endpoint:
- Submit a Self Assessment Final Declaration

Added errors 
`RULE_OUTSIDE_AMENDMENT_WINDOW`, 
`RULE_DECLARATION_NOT_RECEIVED`, 
`RULE_PREMATURE_FINALISATION` and
`FORMAT_CALCULATION_TYPE`
for the following endpoint:
- Trigger a Self Assessment Tax Calculation

Added error `RULE_CALCULATION_TYPE_NOT_ALLOWED` when a calculation type does not apply to the tax year requested for the following endpoint:
- Trigger a Self Assessment Tax Calculation
- List Self Assessment Tax Calculations

##### Changed
Changed `finalDeclaration` query parameter to `calculationType` path parameter for the following endpoint:
- Trigger a Self Assessment Tax Calculation

Changed `submissionPeriods` to `submissionPeriod`, its type to object and `periodId` to `submissionId` for tax years 2025-26 onwards for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

Rename `incomeSourceType` enum value `uk-property-non-fhl` to `uk-property` for all tax years for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

Updated CalculationType enum to:
"IY" => `in-year`,
"IF" => `intent-to-finalise`,
"IA" => `intent-to-amend`,
"DF" => `declare-finalisation`,
"CA" => `confirm-amendment`
for tax year 2025-26 onwards for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

##### Removed
Removed fields
`metadata.intentToSubmitFinalDeclaration`,
`metadata.finalDeclaration`,
`metadata.finalDeclarationTimestamp`,
`calculation.businessProfitAndLoss.lossForCSFHL`,
`calculation.incomeSummaryTotals.totalFHLPropertyProfit` and
`calculation.incomeSummaryTotals.totalEeaFhlProfit`
from the response for tax year 2025-26 onwards for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

Removed the enum values
`foreign-property-fhl-eea` and `uk-property-fhl` from `incomeSourceType`,
and `carry-sideways-fhl` from `claimType` for tax year 2025-26 onwards for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

Removed fields
`calculation.endOfYearEstimate.incomeSource.finalised`,
`inputs.incomeSources.businessIncomeSources.finalisationTimestamp` and
`inputs.incomeSources.businessIncomeSources.finalised`
from the response for all tax years for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

#### Business Source Adjustable Summary (BSAS) API

API version 6.0 is now available in Production, with the following changes.

##### Added
Added object `ukProperty` for tax year 2025-26 onwards for the following endpoint:
- Submit UK Property Accounting Adjustments

##### Changed
Renamed `nonFurnishedHolidayLet` to `ukProperty` for tax years before 2025-26 for the following endpoint:
- Submit UK Property Accounting Adjustments

Renamed array `nonFurnishedHolidayLet` to `foreignProperty` for all tax years for the following endpoint:
- Submit Foreign Property Accounting Adjustments

Rename `typeOfBusiness` enum value `uk-property-non-fhl` to `uk-property` for tax years before 2025-26 for the following endpoints:
- Trigger a Business Source Adjustable Summary
- List Business Source Adjustable Summaries
- Retrieve a UK Property Business Source Adjustable Summary

Change enum values in request query parameters and response for field `typeOfBusiness` to `self-employment`, `foreign-property` and `uk-property` for tax year 2025-26 onwards for the following endpoint:
- List Business Source Adjustable Summaries

Changed array `submissionPeriods` to object `submissionPeriod` and removed `periodId` field for tax year 2025-26 onwards for the following endpoints:
- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business Source Adjustable Summary
- Retrieve a Self-Employment Business Source Adjustable Summary

Renamed error `RULE_PERIODIC_DATA_INCOMPLETE` to `RULE_OBLIGATIONS_NOT_MET` for the following endpoint:
- Trigger a Business Source Adjustable Summary

##### Removed
`nonFurnishedHolidayLet` and `furnishedHolidayLet` objects removed for tax year 2025-26 onwards for the following endpoint:
- Submit UK Property Accounting Adjustments

Error `RULE_BOTH_PROPERTIES_SUPPLIED` removed for tax year 2025-26 onwards for the following endpoints:
- Submit UK Property Accounting Adjustments
- Submit Foreign Property Accounting Adjustments

Removed object `foreignFhlEea` for tax year 2025-26 onwards for the following endpoint:
- Submit Foreign Property Accounting Adjustments

Removed `inputs.typeOfBusiness` field for tax year 2025-26 onwards for the following endpoints:
- Retrieve a UK Property Business Source Adjustable Summary (BSAS)
- Retrieve a Foreign Property Business Source Adjustable Summary (BSAS)

Removed `typeOfBusiness` enum values `uk-property-fhl` and `foreign-property-fhl-eea` for tax year 2025-26 onwards for the following endpoint:
- Trigger a Business Source Adjustable Summary

Remove field `summaryCalculation.deductions.electricChargePointAllowance` for tax year 2025-26 onwards for the following endpoints:
- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business Source Adjustable Summary
- Retrieve a Self-Employment Business Source Adjustable Summary

#### Business Income Source Summary (BISS) API

API version 3.0 is now available in Production, with the following changes.

##### Changed
Changed `uk-property-non-fhl` enum value to `uk-property` for all tax years for the following endpoint:
- Retrieve a Business Income Source Summary (BISS)

##### Removed
Remove `typeOfBusiness` enum values `uk-property-fhl` and `foreign-property-fhl-eea` for tax year 2025-26 onwards for the following endpoint:
- Retrieve a Business Income Source Summary (BISS)

#### Individuals Losses API

API version 5.0 is now available in Production, with the following changes.

##### Added
Added error `RULE_BFL_NOT_SUPPORTED_FOR_FHL_PROPERTIES` for the following endpoint:
- Create a Brought Forward Loss

Added error `RULE_CSFHL_CLAIM_NOT_SUPPORTED` for tax year 2025-26 onwards for the following endpoints:
- Create a Loss Claim
- Amend a Loss Claim Type

##### Changed
Update `uk-property-non-fhl` enum values to `uk-property` for all tax years for the following endpoints:
- Create a Brought Forward Loss
- Amend a Brought Forward Loss Amount
- Retrieve a Brought Forward Loss
- List Brought Forward Losses
- Create a Loss Claim
- Amend a Loss Claim Type
- Retrieve a Loss Claim
- List Loss Claims

#### Obligations API

API version 3.0 is now available in Production, with the following change.

##### Changed
Query parameter `status` now accepts `fulfilled` and `open` instead of `Fulfilled` and `Open` for the following endpoints:
- Retrieve Income Tax (Self Assessment) End of Period Statement Obligations
- Retrieve Income Tax (Self Assessment) Final Declaration Obligations
- Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations

---

### 9 April 2025

#### Individual Calculations API
##### Documentation update

The following change is now available in Sandbox version 7.0.

##### Added

Add a cautionary note to the description advising against the use of the following endpoint:

- List Self Assessment Tax Calculations Old

---

### 7 April 2025

#### Individual Calculations API
##### Documentation update

The following changes are now available in Sandbox and Production.

##### Fixed

Change response body enum values in the type field of the `calculation.reliefs.reliefsClaimed` array to the following:

`vctSubscriptions` to `vct-subscriptions`
`eisSubscriptions` to `eis-subscriptions`
`communityInvestment` to `community-investment`
`seedEnterpriseInvestment` to `seed-enterprise-investment`
`socialEnterpriseInvestment` to `social-enterprise-investment`
`maintenancePayments` to `maintenance-payments`
`deficiencyRelief` to `deficiency-relief`
`nonDeductibleLoanInterest` to `non-deductible-loan-interests`
`qualifyingDistributionRedemptionOfSharesAndSecurities` to `qualifying-distribution-redemption-of-shares-and-securities`

for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

---

### 28 March 2025

#### Business Source Adjustable Summary API

New API version 7.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Trigger a Business Source Adjustable Summary
- Submit Self-Employment Accounting Adjustments
- Submit UK Property Accounting Adjustments
- Submit Foreign Property Accounting Adjustments

Add a new field `zeroAdjustments` in the `adjustments` object of the response body for tax years 2024-25 onwards for the following endpoints:

- Retrieve a Self-Employment Business Source Adjustable Summary
- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business Source Adjustable Summary

Add a new Gov-Test-Scenario `SELF_EMPLOYMENT_ZERO_ADJUSTMENTS` for tax years 2024-25 onwards for the following endpoint:

- Retrieve a Self-Employment Business Source Adjustable Summary

Add a new Gov-Test-Scenario `UK_PROPERTY_ZERO_ADJUSTMENTS` for tax years 2024-25 onwards for the following endpoint:

- Retrieve a UK Property Business Source Adjustable Summary

Add a new Gov-Test-Scenario `FOREIGN_PROPERTY_ZERO_ADJUSTMENTS` for tax years 2024-25 onwards for the following endpoint:

- Retrieve a Foreign Property Business Source Adjustable Summary

Add a new array `countryLevelDetail` in the response body within the `adjustments` object for tax years 2025-26 onwards for the following endpoint:

- Retrieve a Foreign Property Business Source Adjustable Summary

Add a new field `zeroAdjustments` in the request body for tax years 2024-25 onwards for the following endpoint:

- Submit Self-Employment Accounting Adjustments

Add a new field `zeroAdjustments` in the request body within the `furnishedHolidayLet` object for tax year 2024-25 only and
within the `ukProperty` object for tax years 2024-25 onwards for the following endpoint:

- Submit UK Property Accounting Adjustments

Add a new field `zeroAdjustments` in the request body within the `foreignFhlEea` object for tax year 2024-25 only and
within the `foreignProperty` object for tax years 2024-25 onwards for the following endpoint:

- Submit Foreign Property Accounting Adjustments

Add a new array `countryLevelDetail` in the request body within the `foreignProperty` object for tax years 2024-25 onwards for the following endpoint:

- Submit Foreign Property Accounting Adjustments

Add new errors `RULE_ZERO_ADJUSTMENTS_INVALID` and `RULE_BOTH_ADJUSTMENTS_SUPPLIED` for tax years 2024-25 onwards for the following endpoints:

- Submit Self-Employment Accounting Adjustments
- Submit UK Property Accounting Adjustments
- Submit Foreign Property Accounting Adjustments

##### Changed

Change the `adjustments` array to an object for tax years 2025-26 onwards for the following endpoint:

- Retrieve a Foreign Property Business Source Adjustable Summary

Change the `foreignProperty` array to an object for tax years 2024-25 onwards for the following endpoint:

- Submit Foreign Property Accounting Adjustments

Change the fields in the response body within `adjustableSummaryCalculation.expenses`, `adjustments.expenses`, and 
`adjustedSummaryCalculation.expenses` by removing the word *Allowable* for all tax years in the following endpoint: 

- Retrieve a Self-Employment Business Source Adjustable Summary

Change the fields in the request body within `expenses` object by removing the word *Allowable* for all tax years in the following endpoint:

- Submit Self-Employment Accounting Adjustments

---

### 24 March 2025

#### Individuals Expenses API

New API version 3.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Employment Expenses
- Create and Amend Employment Expenses
- Ignore Employment Expenses
- Create and Amend Other Expenses
- Delete Other Expenses

##### Changed

Change success code from `200` to `204` for the following endpoints:

- Create and Amend Employment Expenses
- Ignore Employment Expenses
- Create and Amend Other Expenses

##### Removed

Remove HATEOAS links from all endpoints.

#### Self Assessment Accounts API

New API version 4.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create or Amend Coding Out Underpayments and Debt Amounts
- Delete Coding Out Underpayments and Debt Amounts

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create or Amend Coding Out Underpayments and Debt Amounts

##### Removed

Removed HATEOAS links from all endpoints.

#### Individuals Employments Income API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Employment Financial Details
- Amend a Custom Employment
- Delete Employment Financial Details
- Add a Custom Employment
- Delete a Custom Employment
- Unignore Employment
- Delete non-PAYE Employment Income
- Delete Other Employment Income
- Create and Amend Non-PAYE Employment Income
- Create and Amend Other Employment Income
- Ignore Employment

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create and Amend Non-PAYE Employment Income

#### Individuals Disclosures API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Disclosures
- Create and Amend Disclosures

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create and Amend Disclosures

##### Removed

Removed HATEOAS links from all endpoints.

#### Individuals Dividends Income API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Dividends Income
- Delete Dividends Income
- Create and Amend a UK Dividends Income Annual Summary
- Delete a UK Dividends Income Annual Summary

#### Individuals Insurance Policies Income API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Insurance Policies Income
- Delete Insurance Policies Income

#### Individuals Foreign Income API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Foreign Income
- Create and Amend Foreign Income

#### Individuals Charges API

New API version 3.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Pension Charges
- Create and Amend Pension Charges

#### Individuals Reliefs API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Charitable Giving Tax Relief
- Delete Foreign Reliefs
- Create and Amend Foreign Reliefs
- Delete Other Reliefs
- Create and Amend Other Reliefs
- Delete Relief Investments
- Create and Amend Relief Investments
- Delete Pensions Reliefs
- Create and Amend Pensions Reliefs
- Create and Amend Charitable Giving Tax Relief

##### Changed

Change success code from `200` to `204` for the following endpoints:

- Create and Amend Charitable Giving Tax Relief
- Create and Amend Foreign Reliefs
- Create and Amend Other Reliefs
- Create and Amend Pensions Reliefs
- Create and Amend Relief Investments

##### Removed

Removed HATEOAS links from all endpoints.

#### Individuals Savings Income API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Savings Income
- Delete Savings Income
- Create and Amend a UK Savings Account Annual Summary

#### CIS Deductions API

New API version 3.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Amend CIS Deductions for Subcontractor
- Create CIS Deductions for Subcontractor
- Delete CIS Deductions for Subcontractor

##### Changed

Change `taxYear` from a query parameter to a path parameter for the following endpoint:

- Delete CIS Deductions for Subcontractor

##### Removed

Removed HATEOAS links from all endpoints.

#### Individuals Other Income API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Other Income
- Delete Other Income

#### Individuals Capital Gains Income API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete CGT Residential Property Disposals (non-PPD)
- Delete 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Delete Other Capital Gains and Disposals
- Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)
- Create and Amend CGT Residential Property Disposals (non-PPD)
- Create and Amend Other Capital Gains and Disposals

#### Individuals State Benefits API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create State Benefit
- Delete State Benefit Amounts
- Delete State Benefit
- Unignore State Benefit
- Amend State Benefit Amounts
- Amend State Benefit
- Ignore State Benefit

#### Individuals Pensions Income API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Pensions Income
- Create and Amend Pensions Income

#### Other Deductions API

New API version 2.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete Deductions
- Create and Amend Deductions

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create and Amend Deductions

##### Removed

Removed HATEOAS links from all endpoints.

#### Property Business API

New API version 6.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Delete a Property Annual Submission
- Create and Amend a Foreign Property Annual Submission
- Create and Amend a UK Property Business Annual Submission

#### Individual Losses API

New API version 6.0 added in Sandbox with the following changes:

##### Added

Added a tax year URL path parameter for the following endpoints:

- Create a Brought Forward Loss
- Amend a Brought Forward Loss Amount
- Delete a Brought Forward Loss
- Amend a Loss Claim Type
- Delete a Loss Claim

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create a Brought Forward Loss
- Amend a Brought Forward Loss Amount
- Delete a Brought Forward Loss
- Create a Loss Claim
- Amend a Loss Claim Type
- Delete a Loss Claim
- Amend Loss Claims Order

#### Self Employment Business API

New API version 5.0 added in Sandbox with the following changes:

##### Added

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` and the Gov-Test-Scenario `OUTSIDE_AMENDMENT_WINDOW` for tax years 2025-26 onwards for the following endpoints:

- Create and Amend Self-Employment Annual Submission
- Delete a Self-Employment Annual Submission

##### Changed

Change success code from `200` to `204` for the following endpoint:

- Create and Amend a Self-Employment Cumulative Period Summary

---
### 18 March 2025

#### Individuals Employments Income API
#### Documentation update

The following changes are now available in Sandbox and Production.

##### Fixed

Remove `404 - Not Found` error from documentation for the following endpoint:
- Add a Custom Employment

---

### 12 March 2025

#### Individuals Employments Income API
#### Documentation update

The following change is now available in Sandbox and Production.

##### Changed

Update the datetime format to YYYY-MM-DDThh:mm:ss:SSSZ for `dateIgnored`, `submittedOn` and `customerAdded` fields in the following endpoints:
- List Employments
- Retrieve an Employment
- Retrieve an Employment and its Financial Details
- Retrieve Other Employment Income

#### Other Deductions API
#### Documentation update

The following change is now available in Sandbox and Production.

##### Changed

Change success code from `200` to `204` in the documentation for the following endpoint:
- Delete Deductions

#### Individuals Expenses API
#### Documentation update

The following change is now available in Sandbox and Production.

##### Changed

Remove `404 NOT_FOUND` from the documentation for the following endpoint:
- Create and Amend Other Expenses

---

### 11 March 2025

#### Self Assessment Accounts API

Existing API version 3.0 updated with the following change.

##### Changed
`fromDate` and `toDate` query parameters to be inclusive for the following endpoints:
 - List Self Assessment Payments & Allocation Details
 - Retrieve Self Assessment Balance and Transactions

---

### 9 January 2025

#### Self Assessment Individual Details API

Version 1.0 of this API, which had previously been deprecated, has now been retired and is no longer available in Sandbox or Production. The documentation for version 1.0 has also been removed.

---

### 8 January 2025

#### Deprecation of API versions

The below API versions are deprecated in Sandbox and Production and will no longer accept new subscriptions. Existing subscriptions will continue to work.

- Individual Calculations API v5.0

---

### 7 January 2025

#### Business Source Adjustable Summary (BSAS) API

Version 4.0 of this API, which had previously been deprecated, has now been retired and is no longer available in Sandbox or Production. The documentation for version 4.0 has also been removed.

#### Individuals Income Received API

Version 2.0 of this API, which had previously been deprecated, has now been retired and is no longer available in Sandbox or Production.

---

### 6 January 2025

#### Property Business API
Version 3.0 of this API, which had previously been deprecated, has now been retired and is no longer available in Sandbox or Production. The documentation for version 3.0 has also been removed.

---

### 17 December 2024

#### Individual Calculations API

New API version 6.0 added in Production with the following changes.

Retrieve a Self Assessment Tax Calculation endpoint:

##### Added

The `advanced-rate` value representing the Scottish Advanced Rate tax band was added to the Retrieve a Self Assessment Tax Calculation endpoint for tax year 2024-25 onwards in the following places:
  - `calculation.taxCalculation.incomeTax.payPensionsProfit.taxBands.name`
  - `calculation.pensionSavingsTaxCharges.pensionSavingsTaxChargesDetail.pensionContributionsInExcessOfTheAnnualAllowance.pensionBands.name`
  - `calculation.taxCalculation.incomeTax.lumpSums.taxBands.name`

#### Removed

The following object was removed from the Retrieve a Self Assessment Tax Calculation endpoint for tax year 2024-25 onwards:

- `calculation.pensionSavingsTaxCharges.pensionSavingsTaxChargesDetail.excessOfLifeTimeAllowance`

---

### 11 December 2024

#### Self Employment Business API

API version 4.0 is now available in Sandbox, with the following change.

##### Added
The following endpoints have been created for tax years 2025-26 onwards:
- Retrieve a Self-Employment Cumulative Period Summary
- Create and Amend a Self-Employment Cumulative Period Summary

##### Removed
Removed `allowances.electricChargePointAllowance` field for tax year 2025-26 onwards from the following:
- Request body in Create and Amend Self-Employment Annual Submission
- Response body in Retrieve a Self-Employment Annual Submission
(Note: Previously, only the removal from the request body in Create and Amend Self-Employment Annual Submission was stated.
This update now includes the removal from the response body in Retrieve a Self-Employment Annual Submission.)

Removed HATEOAS links from all endpoints.

##### Changed
Changed success code from 200 to 204 for the following endpoints:
- Amend a Self-Employment Period Summary
- Create and Amend Self-Employment Annual Submission

Changed `taxYear` from a query parameter to a path parameter for the following endpoints:
- Retrieve a Self-Employment Period Summary
- Amend a Self-Employment Period Summary
- List Self-Employment Period Summaries

The following endpoints no longer accept data for tax years 2025-26 onwards:
(Note: This change was previously omitted and has now been added for completeness.)
- Create a Self-Employment Period Summary
- Amend a Self-Employment Period Summary
- Retrieve a Self-Employment Period Summary
- List Self-Employment Period Summaries

#### Property Business API

API version 5.0 is now available in Sandbox, with the following change.

##### Added
The following endpoints have been created for tax years 2025-26 onwards:
- Create and Amend a UK Property Cumulative Period Summary
- Create and Amend a Foreign Property Cumulative Period Summary
- Retrieve a UK Property Cumulative Period Summary
- Retrieve a Foreign Property Cumulative Period Summary

Added `UK_ALL_OTHER_ALLOWANCES` and `UK_PROPERTY_ALLOWANCE` Gov-Test-Scenarios for the following endpoint:
- Retrieve a UK Property Business Annual Submission

Add Gov-Test-Scenarios `FOREIGN_ALL_OTHER_ALLOWANCES` and `FOREIGN_PROPERTY_ALLOWANCE` for the following endpoint:
- Retrieve a Foreign Property Annual Submission

##### Changed
Rename `costOfReplacingDomesticGoods` field to `costOfReplacingDomesticItems` for the following endpoints:
- Create and Amend a UK Property Business Annual Submission
- Retrieve a UK Property Business Annual Submission

Rename `foreignNonFhlProperty` array to `foreignProperty` for all tax years for the following endpoints:
(Note: The previous log incorrectly referred to `foreignNonFhlProperty` as an object and stated that the change applied only to tax years before 2025-26.
The change applies to all tax years and the correct type is array. This has now been corrected.)
- ~~Retrieve a Foreign Property Income & Expenses Period Summary~~ (Note: This endpoint was added in error and should not have been included.) 
- Create and Amend a Foreign Property Annual Submission
- Retrieve a Foreign Property Annual Submission (Note: This endpoint was previously omitted and has now been added for completeness.)

Rename object `ukNonFhlProperty` to `ukProperty` for all tax years for the following endpoints:
(Note: The previous log incorrectly stated that the change applied only to tax year 2025-26. The change applies to all tax years and has now been corrected.)
- Create and Amend a UK Property Business Annual Submission
- Retrieve a UK Property Business Annual Submission (Note: This endpoint was previously omitted and has now been added for completeness.)

Change `ukProperty` object to be mandatory for tax year 2025-26 onwards for the following endpoints:
- Create and Amend a UK Property Business Annual Submission
- Retrieve a UK Property Business Annual Submission

Change `foreignProperty` array to be mandatory for tax year 2025-26 onwards for the following endpoints:
- Create and Amend a Foreign Property Annual Submission
- Retrieve a Foreign Property Annual Submission

The following endpoints no longer accept data for tax years 2025-26 onwards:
- Create a Foreign Property Income & Expenses Period Summary
- Amend a Foreign Property Income & Expenses Period Summary
- Retrieve a Foreign Property Income & Expenses Period Summary
- Create a UK Property Income & Expenses Period Summary (Note: This endpoint was previously omitted and has now been added for completeness.)
- Amend a UK Property Income & Expenses Period Summary (Note: This endpoint was previously omitted and has now been added for completeness.)
- Retrieve a UK Property Income & Expenses Period Summary (Note: This endpoint was previously omitted and has now been added for completeness.)
- List Property Income and Expenses Period Summaries (Note: This endpoint was previously omitted and has now been added for completeness.)

~~Renamed Gov-Test-Scenario `UK_PROPERTY` to `UK_PROPERTY_FHL_NON_FHL` for the following endpoint:~~
~~- Retrieve a UK Property Business Annual Submission~~ (Note: This change was added in error and should not have been included.)

##### Removed
Removed `allowances.electricChargePointAllowance` field for tax year 2025-26 onwards from the following:
- Request body in Create and Amend a UK Property Business Annual Submission and Create and Amend a Foreign Property Annual Submission
- Response body in Retrieve a UK Property Business Annual Submission and Retrieve a Foreign Property Annual Submission
(Note: Previously, only the removal from the request body in Create and Amend a UK Property Business Annual Submission and Create and Amend a Foreign Property Annual Submission was stated.
This update now includes the removal from the response body in Retrieve a UK Property Business Annual Submission and Retrieve a Foreign Property Annual Submission.)

Removed the object `ukFhlProperty` for tax year 2025-26 onwards for the following endpoint:
- Create and Amend a UK Property Business Annual Submission

Removed the object `foreignFhlEea` for tax year 2025-26 onwards for the following endpoint:
- ~~Submit Foreign Property Accounting Adjustments~~ (Note: This endpoint was added in error and should not have been included.)
- Create and Amend a Foreign Property Annual Submission

Removed all FHL & Non-FHL related fields for the following endpoint:
- Retrieve a UK Property Business Annual Submission

Removed all FHL-EEA & Non-FHL related fields for the following endpoint:
- Retrieve a Foreign Property Annual Submission

Removed `FOREIGN_NON_FHL_ALL_OTHER_ALLOWANCES` and `FOREIGN_NON_FHL_PROPERTY_ALLOWANCE` Gov-Test-Scenarios for the following endpoint:
- ~~Retrieve a Foreign Property Income & Expenses Period Summary~~ (Note: This endpoint was added in error and should not have been included.)
- Retrieve a Foreign Property Annual Submission

Removed `UK_NON_FHL_ALL_OTHER_ALLOWANCES` and `UK_NON_FHL_PROPERTY_ALLOWANCE` Gov-Test-Scenarios for the following endpoint:
(Note: This change was previously omitted and has now been added for completeness.)
- Retrieve a UK Property Business Annual Submission

#### Individual Calculations API

API version 7.0 is now available in Sandbox, with the following change.

##### Added
The following endpoint has been created where taxYear is a path parameter rather than query parameter:
- List Self Assessment Tax Calculations

Added optional fields `metadata.finalisationTimestamp` and `metadata.confirmationTimestamp` for tax year 2025-26 onwards for the following endpoint:
(Note: The previous log did not specify the tax year. This update clarifies that the fields apply from tax year 2025-26 onwards.)
- Retrieve a Self Assessment Tax Calculation

Added calculation type parameter with possible values `in-year` and `intent-to-finalise` for all tax years for the following endpoints:
(Note: The previous log did not specify the tax year. This update clarifies that the values apply for all tax years.)
- Trigger a Self Assessment Tax Calculation
- List Self Assessment Tax Calculations

Added calculation type parameter with possible value `final-declaration` for all tax years for the following endpoints:
(Note: This change was previously omitted and has now been added for completeness.)
- List Self Assessment Tax Calculations
- Submit a Self Assessment Final Declaration

Added calculation type parameter with possible value `intent-to-amend` for tax year 2025-26 onwards for the following endpoints:
- Trigger a Self Assessment Tax Calculation
- List Self Assessment Tax Calculations

Added calculation type parameter with possible value `confirm-amendment` for tax year 2025-26 onwards for the following endpoints:
(Note: This change was previously omitted and has now been added for completeness.)
- List Self Assessment Tax Calculations
- Submit a Self Assessment Final Declaration

Added new tax year specific schemas for tax years 2022-23 or before, 2023-24 and 2024-25, and 2025-26 onwards for the following endpoint:
(Note: The previous log only mentioned tax year 2023-24 onwards. This update includes the relevant tax years: 2022-23 or before, 2023-24 and 2024-25, and 2025-26 onwards.)
- List Self Assessment Tax Calculations

Add a new error `FORMAT_CALCULATION_TYPE` for the following endpoints:
(Note: This change was previously omitted and has now been added for completeness.)
- List Self Assessment Tax Calculations
- Submit a Self Assessment Final Declaration

Add a new error `RULE_OUTSIDE_AMENDMENT_WINDOW` for the following endpoint:
(Note: This change was previously omitted and has now been added for completeness.)
- Submit a Self Assessment Final Declaration

Added errors 
`RULE_OUTSIDE_AMENDMENT_WINDOW`, 
`RULE_DECLARATION_NOT_RECEIVED`, 
~~INVALID_CALCULATION_TYPE~~,
`RULE_PREMATURE_FINALISATION` and
`FORMAT_CALCULATION_TYPE`
for the following endpoint:
(Note: The previous log incorrectly stated `INVALID_CALCULATION_TYPE` and omitted `RULE_PREMATURE_FINALISATION`. These updates have now been made.)
- Trigger a Self Assessment Tax Calculation

Added error `RULE_CALCULATION_TYPE_NOT_ALLOWED` when a calculation type does not apply to the tax year requested for the following endpoint:
- Trigger a Self Assessment Tax Calculation
- List Self Assessment Tax Calculations

##### Changed
Changed `finalDeclaration` query parameter to `calculationType` path parameter for the following endpoint:
(Note: This change was previously omitted and has now been added for completeness.)
- Trigger a Self Assessment Tax Calculation

Changed `submissionPeriods` to `submissionPeriod`, its type to object and `periodId` to `submissionId` for tax years 2025-26 onwards for the following endpoint:
- Retrieve a Self Assessment Tax Calculation

Rename `incomeSourceType` enum value `uk-property-non-fhl` to `uk-property` for all tax years for the following endpoint:
(Note: This change was previously omitted and has now been added for completeness.)
- Retrieve a Self Assessment Tax Calculation

Updated CalculationType enum to:
"IY" => `in-year`,
"IF" => `intent-to-finalise`,
"IA" => `intent-to-amend`,
"DF" => `declare-finalisation`,
"CA" => `confirm-amendment`
for tax year 2025-26 onwards for the following endpoint:
(Note: The previous log did not specify the tax year. This update clarifies that the values apply from tax year 2025-26 onwards.)
- Retrieve a Self Assessment Tax Calculation

##### Removed
Removed fields
`metadata.intentToSubmitFinalDeclaration`,
`metadata.finalDeclaration`,
`metadata.finalDeclarationTimestamp`,
`calculation.businessProfitAndLoss.lossForCSFHL`,
`calculation.incomeSummaryTotals.totalFHLPropertyProfit` and
`calculation.incomeSummaryTotals.totalEeaFhlProfit`
from the response for tax year 2025-26 onwards for the following endpoint:
(Note: The previous log omitted `lossForCSFHL`, `totalFHLPropertyProfit`, and `totalEeaFhlProfit` and did not specify the tax year.
This update corrects both omissions.)
- Retrieve a Self Assessment Tax Calculation

Removed the enum values
`foreign-property-fhl-eea` and `uk-property-fhl` from `incomeSourceType`,
and `carry-sideways-fhl` from `claimType` for tax year 2025-26 onwards for the following endpoint:
(Note: This change was previously omitted and has now been added for completeness.)
- Retrieve a Self Assessment Tax Calculation

Removed fields
`calculation.endOfYearEstimate.incomeSource.finalised`,
`inputs.incomeSources.businessIncomeSources.finalisationTimestamp` and
`inputs.incomeSources.businessIncomeSources.finalised`
from the response for all tax years for the following endpoint:
(Note: This change was previously omitted and has now been added for completeness.)
- Retrieve a Self Assessment Tax Calculation

#### Business Source Adjustable Summary (BSAS) API

API version 6.0 is now available in Sandbox, with the following change.

##### Added
Added object `ukProperty` for tax year 2025-26 onwards for the following endpoint:
- Submit UK Property Accounting Adjustments

##### Changed
Renamed `nonFurnishedHolidayLet` to `ukProperty` for tax years before 2025-26 for the following endpoint:
- Submit UK Property Accounting Adjustments

Renamed array `nonFurnishedHolidayLet` to `foreignProperty` for all tax years for the following endpoint:
(Note: The previous log incorrectly referred to `nonFurnishedHolidayLet` as an object and stated that the change applied only to tax years before 2025-26.
The change applies to all tax years and the correct type is array. This has now been corrected.)
- Submit Foreign Property Accounting Adjustments

Rename `typeOfBusiness` enum value `uk-property-non-fhl` to `uk-property` for tax years before 2025-26 for the following endpoints:
- Trigger a Business Source Adjustable Summary
- List Business Source Adjustable Summaries
- Retrieve a UK Property Business Source Adjustable Summary (Note: This endpoint was previously omitted and has now been added for completeness.)

Change enum values in request query parameters and response for field `typeOfBusiness` to `self-employment`, `foreign-property` and `uk-property` for tax year 2025-26 onwards for the following endpoint:
- List Business Source Adjustable Summaries

Changed array `submissionPeriods` to object `submissionPeriod` and removed `periodId` field for tax year 2025-26 onwards for the following endpoints:
- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business Source Adjustable Summary
- Retrieve a Self-Employment Business Source Adjustable Summary

Renamed error `RULE_PERIODIC_DATA_INCOMPLETE` to `RULE_OBLIGATIONS_NOT_MET` for the following endpoint:
- Trigger a Business Source Adjustable Summary

##### Removed
`nonFurnishedHolidayLet` and `furnishedHolidayLet` objects removed for tax year 2025-26 onwards for the following endpoint:
- Submit UK Property Accounting Adjustments

Error `RULE_BOTH_PROPERTIES_SUPPLIED` removed for tax year 2025-26 onwards for the following endpoints:
- Submit UK Property Accounting Adjustments
- Submit Foreign Property Accounting Adjustments

Removed all `NON_FHL` Gov-Test-Scenarios for the following endpoints:
- Submit UK Property Accounting Adjustments
- Retrieve a Foreign Property Business Source Adjustable Summary (BSAS)
- Trigger a Business Source Adjustable Summary
- List Business Source Adjustable Summaries
- Retrieve a UK Property Business Source Adjustable Summary (Note: This endpoint was previously omitted and has now been added for completeness.)

Removed object `foreignFhlEea` for tax year 2025-26 onwards for the following endpoint:
- Submit Foreign Property Accounting Adjustments

Removed `inputs.typeOfBusiness` field for tax year 2025-26 onwards for the following endpoints:
- Retrieve a UK Property Business Source Adjustable Summary (BSAS)
- Retrieve a Foreign Property Business Source Adjustable Summary (BSAS)

Removed `typeOfBusiness` enum values `uk-property-fhl` and `foreign-property-fhl-eea` for tax year 2025-26 onwards for the following endpoint:
(Note: This change was previously omitted and has now been added for completeness.)
- Trigger a Business Source Adjustable Summary

Remove field `summaryCalculation.deductions.electricChargePointAllowance` for tax year 2025-26 onwards for the following endpoints:
- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business Source Adjustable Summary
- Retrieve a Self-Employment Business Source Adjustable Summary

#### Business Income Source Summary (BISS) API

API version 3.0 is now available in Sandbox, with the following change.

~~##### Added~~
~~Added error `REQUESTED_TAX_YEAR_NOT_SUPPORTED` for tax year 2025-26 for the following endpoint:~~
~~- Retrieve a Business Income Source Summary~~ (Note: This change was added in error and should not have been included.)
##### Changed
Changed `uk-property-non-fhl` enum value to `uk-property` for all tax years for the following endpoint:
- Retrieve a Business Income Source Summary (BISS)

~~Renamed error `INVALID_INCOMESOURCE_ID` to `INVALID_INCOME_SOURCE_ID` for tax year 2025-26 for the following endpoint:~~
~~- Retrieve a Business Income Source Summary~~ (Note: This change was added in error and should not have been included.)
##### Removed
Remove `typeOfBusiness` enum values `uk-property-fhl` and `foreign-property-fhl-eea` for tax year 2025-26 onwards for the following endpoint:
- Retrieve a Business Income Source Summary (BISS)

#### Individuals Losses API

API version 5.0 is now available in Sandbox, with the following change.

##### Added
Added error `RULE_BFL_NOT_SUPPORTED_FOR_FHL_PROPERTIES` and Gov-Test-Scenario `BFL_NOT_SUPPORTED_FOR_FHL_PROPERTIES` for the following endpoint:
- Create a Brought Forward Loss

Added error `RULE_CSFHL_CLAIM_NOT_SUPPORTED` and Gov-Test-Scenario `CSFHL_CLAIM_NOT_SUPPORTED` for tax year 2025-26 onwards for the following endpoints:
- Create a Loss Claim
- Amend a Loss Claim Type

##### Changed
Update `uk-property-non-fhl` enum values to `uk-property` for all tax years for the following endpoints:
- Create a Brought Forward Loss
- Amend a Brought Forward Loss Amount
- Retrieve a Brought Forward Loss
- List Brought Forward Losses
- Create a Loss Claim
- Amend a Loss Claim Type
- Retrieve a Loss Claim
- List Loss Claims

Update Gov-Test-Scenario `UK_PROPERTY_NON_FHL` to `UK_PROPERTY` for the following endpoint:
- Amend a Brought Forward Loss Amount

Update Gov-Test-Scenario `UK_PROPERTY` to `UK_PROPERTY_FHL` for the following endpoint:
- Retrieve a Brought Forward Loss

Update all `NON_FHL` Gov-Test-Scenarios to `UK` Gov-Test-Scenarios for the following endpoint:
(Note: This change was previously omitted and has now been added for completeness.)
- Amend a Loss Claim Type

##### Removed
Remove FHL data from static and dynamic responses for tax year 2025-26 onwards, while retaining FHL data in the dynamic responses for earlier tax years for the following endpoints:
- List Brought Forward Losses
- List Loss Claims

#### Obligations API

API version 3.0 is now available in Sandbox, with the following change.

##### Added
Add `CUMULATIVE` Gov-Test-Scenario for the following endpoint:
- Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations

##### Changed
Query parameter `status` now accepts `fulfilled` and `open` instead of `Fulfilled` and `Open` for the following endpoints:
- Retrieve Income Tax (Self Assessment) End of Period Statement Obligations
- Retrieve Income Tax (Self Assessment) Final Declaration Obligations
- Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations

Update Sandbox data with cumulative dates to reflect changes in quarterly responses for tax years 2025-26 onwards for the following endpoint:
- Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations

---

### 7 November 2024

#### CIS Deductions API

Version 1.0 of this API, which had previously been deprecated, has now been retired and is no longer available in Sandbox or Production. The documentation for version 1.0 has also been removed.

#### Self Assessment Accounts API

Version 2.0 of this API, which had previously been deprecated, has now been retired and is no longer available in Sandbox or Production. The documentation for version 2.0 has also been removed.

### 1 October 2024

#### Self Employment Business API

Existing API version 3.0 updated with the following change.

##### Removed

Remove HATEOAS links for List Self-Employment Period Summaries endpoint. HATEOAS links are no longer returned in List Self-Employment Period Summaries responses.

---

### 24 September 2024

#### Individual Calculations API

API version 6.0 is now available in Sandbox, with the following change.

##### Removed

The following object was removed from the Retrieve a Self Assessment Tax Calculation endpoint, from tax year 2024-25 onwards:

- `excessOfLifeTimeAllowance`

---

### 17 September 2024

#### Individuals Charges API

The following changes are now available in Sandbox and Production for all versions.

##### Added

Deprecated endpoints return the following response headers:
- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

For more details, see the [service guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/documentation/how-to-integrate.html#indicating-deprecation-in-headers).

#### Self Assessment Accounts API

The following changes are now available in Production for v3.0.

##### Added

The following endpoints have been created:
- Retrieve History of a Self Assessment Charge by Transaction ID 
- Retrieve History of a Self Assessment Charge by Charge Reference 

Retrieve Self Assessment Balance and Transactions:
- Add new optional field `documentDetails.poaRelevantAmount` to the API response.

Retrieve History of a Self Assessment Charge:
- Add new optional field `poaAdjustmentReason` to the API response.

##### Changed   

Reduced the length of the `documentId` field to 12 characters for the following endpoints:
- Retrieve Self Assessment Balance and Transactions
- Retrieve History of a Self Assessment Charge by Transaction ID

#### Deprecation of Individuals Business End of Period Statement API

Because all versions of Individuals Business End of Period Statement are now deprecated in Sandbox and Production, it no longer appears on the list of APIs unless you are signed in to the Developer Hub and have an active subscription. You can still [view the API documentation directly](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-business-eops-api/3.0).

#### Self Assessment BISS API

The following change is now available in Sandbox and Production for v2.0.

##### Changed

Retrieve a Business Income Source Summary
- Error `RULE_TAX_YEAR_NOT_SUPPORTED` is returned for requests submitted for tax years 2025-26 or later.

---

### 13 September 2024
#### Individuals Savings Income API

The following change is now available in Sandbox and Production for v1.0.

##### Fixed

List All UK Savings Accounts:
- `accountName` field in the response body is now optional.

---

### 4 September 2024
#### Individuals Reliefs API

The following change is now available in Sandbox and Production for v1.0.

##### Fixed

Retrieve Relief Investments:
- `eisSubscriptionItems.knowledgeIntensive` field in the response body is now optional.

Create and Amend Relief Investments:
- `eisSubscriptionItems.knowledgeIntensive` field in the request body is now optional.

---

### 3 September 2024
#### Individuals Charges API

The following change is now available in Sandbox for v2.0.

##### Fixed

Create and Amend Pension Charges:
- `pensionSavingsTaxCharges` object in the request body can no longer be submitted for tax years 2024-25 onwards, and error `RULE_INCORRECT_OR_EMPTY_BODY_SUBMITTED` is returned when requests for tax years 2024-25 onwards include this object.

Retrieve Pension Charges:
- `pensionSavingsTaxCharges` object can no longer be retrieved in the response body for tax years 2024-25 onwards.

---

### 2 September 2024

#### Property Business API

The following change is now available in Sandbox and Production for v4.0.

##### Changed

The following endpoints no longer accept data for tax years 2025-26 onwards:

- Create and Amend a Foreign Property Annual Submission
- Retrieve a Foreign Property Annual Submission
- Create a Foreign Property Income & Expenses Period Summary
- Amend a Foreign Property Income & Expenses Period Summary
- Retrieve a Foreign Property Income & Expenses Period Summary
- List Property Income & Expenses Period Summaries
- Create and Amend a UK Property Annual Submission
- Retrieve a UK Property Annual Submission
- Create a UK Property Income & Expenses Period Summary
- Amend a UK Property Income & Expenses Period Summary
- Retrieve a UK Property Income & Expenses Period Summary

---

### 30 August 2024

####  Business Source Adjustable Summary API

The following change is now available in Sandbox and Production for v4.0 and v5.0.

##### Changed

For all endpoints:

- Error RULE_TAX_YEAR_NOT_SUPPORTED is returned for requests submitted for tax years 2025-26 or later.

---

### 21 August 2024

#### Individual Calculations API

The following change is now available in Sandbox and Production for v5.0.

##### Fixed

Retrieve a Self Assessment Tax Calculation:

- Fixed case-sensitive enum value `No Status` in the `itsaStatus` field in example response.

---

### 19 August 2024

#### Individuals Capital Gains Income API

The following change is now available in Sandbox and Production for v1.0.

##### Fixed

Create and Amend Other Capital Gains and Disposals:

- Fixed missing FORMAT_VALUE validation for all `nonStandardGains` and `losses` fields as well as for the `adjustments` field.
- Fixed missing RULE_INCORRECT_OR_EMPTY_BODY_SUBMITTED validation - now at least one of `nonStandardGains.carriedInterestGain`, `nonStandardGains.attributedGains` or `nonStandardGains.otherGains` must be provided.

#### Self Assessment Accounts API

The following change is now available in Sandbox for v3.0.

##### Added

Retrieve Self Assessment Balance and Transactions:

- Add new optional field `documentDetails.poaRelevantAmount` to the API response.

---

### 13 August 2024

#### Empty JSON body issue (Individuals Income Received, Individuals Dividends Income, Individuals Reliefs)

The below endpoints for the given APIs have the following bug fix.

##### Fixed

Under certain conditions, an empty JSON body was incorrectly returned for the following endpoints:

Individuals Income Received API:

- Retrieve a UK Dividends Income Annual Summary

Individuals Dividends Income API:

- Retrieve a UK Dividends Income Annual Summary

Individuals Reliefs API: 

- Retrieve Charitable Giving Tax Relief

---

### 7 August 2024

#### Self Assessment Accounts API

The following change is now available in Sandbox for v3.0.

##### Changed

Retrieve History of a Self Assessment Charge:
- `chargeReference` query parameter has been removed from endpoint

The following endpoints have been created:
- Retrieve History of a Self Assessment Charge by Transaction ID
- Retrieve History of a Self Assessment Charge by Charge Reference

---

### 5 August 2024

#### Property Business API

The following change is now available in Sandbox and Production for v4.0.

##### Changed

The following endpoint no longer accepts data for tax years 2025-26 onwards:

- List Property Income & Expenses Period Summaries

---

### 30 July 2024

#### Updated error code (all APIs)

All API versions and endpoints have the following bug fix.

##### Fixed

Under certain conditions a `400 FORMAT_NINO` error response could be incorrectly returned instead of a `403 CLIENT_OR_AGENT_NOT_AUTHORISED` error response.

#### Business Details API

The following change is now available in Production for v1.0.

##### Added

Add warning to documentation that the Create and Amend Quarterly Period Type for a Business endpoint is incorrectly returning a `500 INTERNAL_SERVER_ERROR` response when an incorrect tax year or business ID is submitted.

This is a known issue which will be fixed in a future release.

---

### 24 July 2024

#### Self Employment Business API

The following change is now available in Sandbox and Production for v3.0.

##### Changed

The following endpoints no longer accept data for tax years 2025-26 onwards:

- Create a Self-Employment Period Summary
- Amend a Self-Employment Period Summary
- Retrieve a Self-Employment Period Summary
- List Self-Employment Period Summaries

#### Self Assessment Accounts API

The following change is now available in Sandbox and Production for all versions.

##### Changed

Retrieve History of a Self Assessment Charge endpoint:

- Change the format of `chargeReference` query parameter to 14 characters (from 12) 

---

### 22 July 2024

#### Self Assessment tax return form mapping CSV files

##### Changed

Update `sa103f_mapping_v2.csv` file to `v3` to use `""` for empty values at the end of rows, remove whitespace that was causing an issue with GitHub rendering

---

### 10 July 2024

#### Business Source Adjustable Summary

The following change is now available in Sandbox for all versions.

##### Changed

Remove requirement for an annual submission to trigger a Business Source Adjustable Summary. Previously, both an annual submission and period summaries made from the Property Business or Self Employment Business APIs were required. An annual submission is no longer required.

This change affects the following endpoint:

- Trigger a Business Source Adjustable Summary

---

### 8 July 2024

#### Property Business

The following change is now available in Sandbox and Production for v4.0.

##### Changed

The following endpoints no longer accept data for tax years 2025-26 onwards:

- Create a UK Property Income & Expenses Period Summary
- Amend a UK Property Income & Expenses Period Summary
- Retrieve a UK Property Income & Expenses Period Summary

#### Self Assessment tax return form mapping CSV files

##### Changed

Update `sa103f_mapping_v1.csv` file to `v2` because of changes to some box numbers in the SA103F tax return form for tax year 2024-25.

---

### 28 June 2024

#### Deprecation of API versions

The below API versions are deprecated in Sandbox and Production and will no longer accept new subscriptions. Existing subscriptions will continue to work.

- Business Source Adjustable Summary v4.0
- Property Business v3.0
- Self Assessment Individual Details v1.0
- Individuals Income Received v2.0

Because all versions of Individuals Income Received are now deprecated, it no longer appears on the [list of APIs](https://developer.service.hmrc.gov.uk/api-documentation/docs/api?filter=income-tax-mtd) unless you are signed in to the Developer Hub and have an active subscription. You can still [view the API documentation directly](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/2.0).

Note: our 18 June update incorrectly stated that Self Employment Business v3.0 would be deprecated - we apologise for the error.

---

### 25 June 2024

#### Business Details

The following change is now available in Sandbox.

##### Added

For Retrieve Business Details endpoint:

 - Return `quarterlyTypeChoice` object in all static and dynamic responses when testing with `Gov-Test-Scenario` headers.

#### Self Assessment Accounts

The following change is now available in Sandbox for v2.0 and v3.0. 

##### Added

Retrieve History of a Self Assessment Charge endpoint:

- Add a new `chargeReference` query parameter to pass a charge reference number.
- Add a new error FORMAT_CHARGE_REFERENCE when the format of the supplied charge reference is not valid.

##### Changed 

- Reduce the allowed length of transactionId parameter to 12 characters.

---

### 24 June 2024

#### Documentation update

The following change is now available in Sandbox and Production.

##### Changed

Updated "Stateful" section on the API landing page to correct version numbers for:
- Individuals Dividends Income
- Individuals Employments Income
- Individuals Pensions Income
- Individuals Other Income
- Individuals Savings Income

---

### 18 June 2024

#### Self Employment Business

The following change is now available in Sandbox and Production for v3.0. (Note: a previous version of this log incorrectly stated that the change was for v4.0.)

##### Added

Create and Amend Self-Employment Annual Submission endpoint:

 - Added a new 400 error code and two new optional fields `transitionProfitAmount` and `transitionProfitAccelerationAmount` in `annualAdjustmentsType` object.

#### Individual Calculations

The following changes are now available in Sandbox and Production for v5.0.

##### Added

Retrieve a Self Assessment Tax Calculation endpoint:

- Added two new optional fields `transitionProfitAmount` and `transitionProfitAccelerationAmount` in `annualAdjustmentsType` object.

##### Changed

Retrieve a Self Assessment Tax Calculation endpoint:

- Updated fields within `transitionProfit` object to accept whole numbers only.

- `calculation.transitionProfit` fields can return only integers from 0 to 99999999999 (applies to tax years 2024-25 or later).


#### Support for negative property income expenses

The following change is now available for the following APIs in Sandbox and Production.

##### Changed

Change fields within `expenses` objects to support negative values for the following endpoints: 

- Property Business v4.0
  - Foreign Property Income & Expenses Period Summary endpoint
- Self Assessment Business Source Adjustable Summary v5.0
  - UK Property Income & Expenses Period Summary endpoint
  - UK Property Accounting Adjustments endpoint

#### Self Assessment Individual Details

The following change is now available in Sandbox and Production for v2.0.

##### Added 

Get ITSA Status endpoint:

- New value for enum `status` so that in the event a customer has opted out of MTD they can select `No Status`.

#### Self Assessment Accounts

The following change is now available in Sandbox and Production for v3.0:

##### Changed

Retrieve Self Assessment Balance and Transactions endpoint:

- `documentDueDate` field is now optional.

#### Property Business

The following changes are now available in Sandbox and Production for v4.0 for the following endpoints: 

- Create a UK Property Income & Expenses Period Summary
- Amend a UK Property Income & Expenses Period Summary
- Retrieve a UK Property Income & Expenses Period Summary
- Create a Foreign Property Income & Expenses Period Summary
- Amend a Foreign Property Income & Expenses Period Summary
- Retrieve a Foreign Property Income & Expenses Period Summary

##### Changed

- Endpoints now support combining `rentARoom` and `amountClaimed` values with a `consolidatedExpenses` value.

##### Added

- `residentialFinancialCost` and `broughtFwdResidentialFinancialCost` fields 
that enable customers to submit residential finance costs
and brought-forward residential finance costs.

##### Removed

- Remove HATEOAS links.


#### New APIs

Individuals Income Received API has been split into the following APIs in Production and Sandbox:
- Individuals Foreign Income v1.0
- Individuals Insurance Policies Income v1.0
- Individuals Pensions Income v1.0
- Individuals Dividends Income v1.0
- Individuals Savings Income v1.0
- Individuals Capital Gains Income v1.0
- Individuals Other Income v1.0
- Individuals Employments Income v1.0

with all APIs containing the following improvements:
- Removal of HATEOAS links
- Update of enum value names for consistency
- Addition of a new generic error


#### Deprecated

Please note the following API versions will be deprecated at the beginning of July 2024 
and will retire after six months as per HMRC API Life Cycle & Deprecation Standards:

- ~~Self Employment Business v3.0~~ (Note: this API was added in error and will not be deprecated in July.)
- Property Business v3.0
- Self Assessment Individual Details v1.0

---

### 13 June 2024

#### Self Assessment Assist API

The following change is now available in Sandbox and Production.

##### Changed
Internal report generation `links` object now returns a list of tuple objects, consisting of titles and urls. 
- `"title": "[ITSA Guidance, Income Source Guidance]",
  "url": "[www.itsa.gov.uk, www.itsa/incomesources.gov.uk]"` corrected to `{
  "title": "ITSA Guidance",
  "url": "www.itsa.gov.uk"
  },
  {
  "title": "Income Source Guidance",
  "url": "www.itsa/incomesources.gov.uk"
  }`

--- 

### 12 June 2024

#### Property Business API

The following changes are now available in Sandbox and Production for all versions.

##### Added

Deprecated endpoints return the following response headers:
- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

For more details, see the [service guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/documentation/how-to-integrate.html#indicating-deprecation-in-headers).

#### Individuals Charges API

Existing version 2.0 updated in Sandbox and Production with the following change.

##### Changed

Update the API documentation with a warning that `lumpSumBenefitTakenInExcessOfLifetimeAllowance`and`benefitInExcessOfLifetimeAllowance` objects within the Create and Amend Pension Charges endpoint are obsolete.

---
### 11 June 2024

#### Individuals Employments Income API

Existing version 1.0 updated in Sandbox with the following changes.

##### Fixed

Fix incorrect FORMAT_VALUE errors for Create and Amend Other Employment Income endpoint. The paths returned in FORMAT_VALUE errors for some fields under `lumpSums` were incorrectly suffixed with “Item”:

- `benefitFromEmployerFinancedRetirementSchemeItem` path element corrected to `benefitFromEmployerFinancedRetirementScheme`
- `redundancyCompensationPaymentsOverExemptionItem` path element corrected to `redundancyCompensationPaymentsOverExemption`
- `redundancyCompensationPaymentsUnderExemptionItem` path element corrected to `redundancyCompensationPaymentsUnderExemption`

#### Self Employment Business API

The following changes are now available in Sandbox and Production for all versions.

##### Added

Deprecated endpoints return the following response headers:
- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

For more details, see the [service guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/documentation/how-to-integrate.html#indicating-deprecation-in-headers).

#### Self Assessment Test Support API

Existing version 1.0 updated in Sandbox with the following change.

##### Changed

Update the API documentation to include details of the `quarterlyTypeChoice` object within the Create a Test Business endpoint.

---

### 6 June 2024

#### Self Assessment Individual Details API

The following changes are now available in Sandbox and Production for all versions.

##### Added

Deprecated endpoints return the following response headers:
- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

For more details, see the [service guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/documentation/how-to-integrate.html#indicating-deprecation-in-headers).

---

### 5 June 2024

#### CIS Deductions API

The following changes are now available in Sandbox for all versions.

##### Fixed

INVALID_REQUEST is no longer incorrectly returned when the following endpoints are used:
* Retrieve CIS Deductions for Subcontractor
* Amend CIS Deductions for Subcontractor
* Delete CIS Deductions for Subcontractor

---

### 4 June 2024

#### Property Business API

The following changes are now available in Sandbox and Production for all versions.

##### Changed

Update the `consolidatedExpenses` field description in API documentation to clarify that it relates to *allowable* expenses. Endpoints affected:

* Create a UK Property Income & Expenses Period Summary
* Retrieve a UK Property Income & Expenses Period Summary
* Amend a UK Property Income & Expenses Period Summary
* Create a Foreign Property Income & Expenses Period Summary
* Retrieve a Foreign Property Income & Expenses Period Summary
* Amend a Foreign Property Income & Expenses Period Summary

#### Self-Employment Business API

The following changes are now available in Sandbox and Production for all versions.

##### Changed

Update the `consolidatedExpenses` field description in API documentation to clarify that it relates to *allowable* expenses. Endpoints affected:

* Retrieve a Self-Employment Period Summary
* Create a Self-Employment Period Summary
* Amend a Self-Employment Period Summary

---

### 29 May 2024

#### Business Source Adjustable Summary API

The following changes are now available in Sandbox.

##### Changed

In versions 3.0 and above of these endpoints:

- Submit Self-Employment Accounting Adjustments
- Submit UK Property Accounting Adjustments
- Submit Foreign Property Accounting Adjustments

RULE_TYPE_OF_BUSINESS_INCORRECT is now returned when using the STATEFUL Gov-Test-Scenario and the `calculationID` supplied relates to a different type of business.

---
### 24 May 2024

#### Business Source Adjustable Summary API

The following changes are now available in Sandbox and Production for all endpoints and versions.

##### Fixed

Under certain conditions a 400 FORMAT_NINO error response could be incorrectly returned instead of a 403 CLIENT_OR_AGENT_NOT_AUTHORISED error response.

---

### 17 May 2024

#### Business Source Adjustable Summary API

New API version 5.0 added in Sandbox with the following changes.

##### Changed

For these endpoints:

- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business Source Adjustable Summary
  - Add support for negative values to `totalExpenses` field and all fields in `expenses` object except for `residentialFinancialCost` and `broughtFwdResidentialFinancialCost` fields.


- Submit Foreign Property Accounting Adjustments
- Submit UK Property Accounting Adjustments
  - Add support for negative values to all fields in `expenses` object except for `residentialFinancialCost` field.

---

### 15 May 2024 

#### Property Business API

Existing API version 4.0 (currently in Sandbox only) updated with the following changes.

##### Changed

Remove all remaining HATEOAS links. HATEOAS links are no longer returned in API responses from version 4.0 onwards.

#### Individuals Other Income API 

Existing API version 1.0 updated in Sandbox with the following changes.

##### Fixed

Create and Amend Other Income endpoint:

- Add missing validation for the following `postCessationReceipts` fields in the `TY 2023-24 or later` schema as per the API documentation:
  - `amount`
  - `taxYearIncomeToBeTaxed`
- Amend API documentation to add missing `FORMAT_DATE` error.

---

### 14 May 2024

####  Individual Calculations API

Existing API version 5.0 updated with the following changes.

##### Changed

Retrieve a Self Assessment Tax Calculation endpoint:

- Sandbox and Production: Add support for negative values to `calculation.foreignPropertyIncome.totalExpenses` field
- Sandbox only: In `TY 2024-25 or later` schema, change the following `calculation.transitionProfit` fields to return only integers from 0 to 99999999999 (previously returned values to 2 decimal places):
  - `totalTaxableTransitionProfit`
  - `transitionProfitDetail.totalTransitionProfit`
  - `transitionProfitDetail.remainingBroughtForwardIncomeTaxLosses`
  - `transitionProfitDetail.broughtForwardIncomeTaxLossesUsed`
  - `transitionProfitDetail.transitionProfitsAfterIncomeTaxLossDeductions`

---


## Previous updates

[Archive of previous changelog updates](https://github.com/hmrc/income-tax-mtd-changelog/wiki)

## License

This code is open source software licensed under
the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0.html).
