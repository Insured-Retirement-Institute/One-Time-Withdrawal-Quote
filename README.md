
# IRI One-Time Withdrawal Quote API

## Overview
This document defines the **One-Time Withdrawal Quote** transaction as part of the broader IRI Digital First transformation effort. The transaction supports quote requests related to withdrawal eligibility, available amounts, tax considerations, and supporting data required prior to performing a withdrawal transaction (Partial Withdrawal, Full Surrender, or One-Time RMD).

The initiative modernizes legacy XML/SOAP-based In-Force Transactions (IFT) into RESTful APIs for secure, scalable, and interoperable processing. It leverages industry standards and provides a unified approach for carriers, distributors, and solution providers.

---

## Business Case
### Problem Statement
- Legacy quote processes depend on aging XML/SOAP interfaces that lack modern integration patterns.
- There is no standardized industry-wide quote format, leading to inconsistent integrations.
- Modern REST APIs enable real-time data access, reduced friction, and faster integration.

### Objectives
- Provide a consistent quote mechanism for all one-time withdrawal scenarios.
- Enable pre-transaction validation to reduce downstream failures.
- Improve integration velocity and support modern security standards.
- Deliver predictable JSON response structures aligned with Digital First architecture.

### Key Features
- RESTful API with JSON input/output.
- Unified request schema with correlationId and firm/participant identifiers.
- Standardized response structures: available amounts, charges, tax guidance, supporting documents.
- Alignment with IRI OpenAPI 3.1.x documentation.
- Conditional validation based on withdrawal type.
- Data Dictionary for field-level definitions and code lists.

---

## Supported Quotes Types
One-Time Withdrawal Quote supports eligibility and informational checks across:

### 1. Partial Withdrawal Eligibility quote
Used to determine:
- Available amounts
- Fund-level withdrawable values
- Pending transactions
- Charges or restrictions

### 2. Full Surrender Quote
Provides:
- Total surrender value
- Applicable charges
- Taxable implications
- Required forms or review indicators

### 3. One-Time RMD Quote
Determines:
- RMD tax year requirements
- RMD eligible amounts
- Prior year-end contract values
- RMD calculation methods supported by the carrier

---

## Schema Overview
The schema generally includes:

- **Root Attributes:** status, errors, policyNumber, effectiveDate, cusip, freeWithdrawalAmount, tenPercentOfPurchasePayments, freeAmountGain, freeAmountPremium
- **transactionAmount:** appliedAmount, taxableAmount, totalChargeAmount, totalTaxWithheldAmount, netPaymentAmount, disbursementType
- **Parties:** individual/entity identity, relationships, paymentForm, allocationPercentage, bank, address
- **RMD Info Fields:** rmdTaxYear, rmdPriorYearEndValue, rmdSpouseDoB, rmdRequestedAmount, rmdAgeAtDistribution, rmdCalculationMethod
- **Charges & Fees:** chargeType, chargeCategory, isChargeWaived, chargeWaiverReason, chargeAmount, loanDeduction
- **Tax Qualification fields:** isTefraApplicable, isTemraApplicable, tefraValue, temraValue, isIrc72qPenaltyApplied, taxablePortionRule (LIFO/FIFO)
- **payeesOrBeneficiaries:** taxId, paymentForm, allocationPercentage, disbursementAmount


Each quote response delivers structured information supporting the corresponding withdrawal workflow.

---

# Response Schema Overview

All API operations—across synchronous and asynchronous processing models—adhere to a unified **Error schema**. This ensures consistent error handling, predictable integration behavior, and standardized troubleshooting across all transaction types.

## Success Response Expectations

### Synchronous APIs
- Return **HTTP 200** for successful, completed processing.
---

## Standard Error Schema

Every error response includes:

- An HTTP status code in the **400–599** range
- A structured and validated **error code**
- A **timestamp** indicating when the error occurred
- A developer-focused **technical message** (`message`)
- An optional **userMessage** suitable for display in client applications
- A **correlationId** for cross-system tracing
- Optional **retry guidance** (`isRetryable`)
- A structured collection of **validation errors** (`validationErrors`)

---

# Key Fields

| Field | Description |
|----------|----------|
| **httpStatus** | Numeric HTTP status code (400–599). |
| **code** | Structured machine-readable error identifier in the format `domain.category.subcategory`. |
| **correlationId** | Correlation identifier used for end-to-end request tracing across systems. |
| **message** | Developer-facing explanation of the error intended for troubleshooting and support. |
| **userMessage** | Optional end-user-friendly message suitable for display in portals or consumer-facing applications. |
| **timestamp** | UTC timestamp indicating when the error was detected. |
| **isRetryable** | Indicates whether resubmitting the same request may succeed. |
| **validationErrors** | Optional collection of field-level or business-rule validation failures. |

---

# ValidationError Structure

When validation or business-rule failures occur, the response may include one or more entries in `validationErrors`.

| Field | Description |
|----------|----------|
| **code** | Machine-readable identifier for the specific validation failure. |
| **message** | Developer-facing description of the validation issue. |
| **userMessage** | Optional end-user-friendly validation message. |
| **path** | JSON Pointer identifying the request field associated with the validation issue. |

---

## Purpose & Benefits

This standardized error structure ensures:
- A **predictable experience** across all APIs (synchronous + asynchronous)
- Clear differentiation between **developer diagnostics** and **user‑safe messages**
- Enhanced **traceability** for carriers, distributors, and integrators
- Support for granular **validation feedback** and complex business rule logic
- Easier **monitoring, logging, and cross‑system troubleshooting**

---

## OpenAPI Specs
Unified Swagger documentation for this quote endpoint is available in the `openapi-specs/` folder.

---

## Change Submissions and Reporting Issues
- Use the **Issues** tab of the repository to report bugs or enhancement requests.
- **Security issues** should be reported directly to Katherine Dease at **kdease@irionline.org**.
- Follow the standards governance workflow on the main page for contribution guidelines.


---

## Code of Conduct
Refer to the repository’s **Code of Conduct** and **Style Guide** for contribution standards.

---

## How to Contribute
- Fork the repository and submit pull requests.
- Report issues using the **Issues** tab.
- Join working groups: **hpikus@irionline.org**.

---

## Business Owners
- **Carrier Business Owner:** digitalfirst@brighthousefinancial.com
- **Distributor Business Owner:** [contact]
- **Solution Provider Business Owner:** [contact]

---

## Versioning
- Uses semantic versioning for all updates.
- Changes must be documented through commit messages and changelogs.

v3.0.0 Highlights
 
- **Error Handling Standardization:** Replaced the error model with the new IRI standardized error structure.
- **Document Processing Support:** Added support for Forms metadata, including the new `forms` array and reusable `Form` schema for attachment-related processing.
- **Producer Validation Enhancements:** Added producer information as a required component and standardized producer validation through the reusable `Producer` schema.
- **RMD Enhancements:** Introduced dedicated request and response models for RMD processing and enhanced validation/documentation for RMD transaction handling.
- **Charge Model Refactoring:** Split charge processing into dedicated request and response schemas to improve separation of request and calculated response data.
- **Allocation Rule Simplification:** Standardized allocation processing using `PRORATA`, `SPECIFIED_FUNDS`, and `DEFAULT` options with enhanced conditional validation.
- **Enum Standardization:** Standardized enum values across the API using consistent `UPPER_SNAKE_CASE` naming conventions.
- **Payee and Party Enhancements:** Enhanced party and payee structures with reusable identity, relationship, address, and bank account models.
- **Tax Withholding Validation Improvements:** Added conditional validation for withholding calculations, tax jurisdictions, and withholding selection methods.
- **Payment Form Standardization:** Introduced reusable `PaymentForm` schema and standardized payment method values.
- **Documentation Improvements:** Added comprehensive schema descriptions, examples, conditional validation rules, and business-rule documentation across requests and responses.
 
