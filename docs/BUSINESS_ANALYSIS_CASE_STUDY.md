# CreditLedger: Business Analysis Case Study

## Project overview

CreditLedger is a lending-operations application built around a Google Apps Script and Google Sheets/Drive environment. It supports a lending lifecycle that includes customer registration, loan setup and assessment, maker-checker approval, disbursement, repayment recording, reversals, collections and journal-derived reporting.

This case study explains the business-analysis perspective behind the project. It is not a claim that the application has undergone an independent audit or that it is a regulated core-banking platform.

## 1. Business problem

Small lending operations can involve information spread across customer records, application forms, loan schedules, payment records and spreadsheets. When these activities are handled inconsistently, common operational risks include:

- Incomplete or inconsistent customer information.
- Unclear responsibility for initiating and approving transactions.
- Incorrect or inconsistent fee and repayment calculations.
- Weak traceability when a payment is corrected or reversed.
- Difficulty understanding the status of an application or loan.
- Reporting that depends on manually reconciling multiple records.

The project explores how a structured application can bring these activities into a more consistent workflow.

## 2. Users and operational responsibilities

The application distinguishes users by their operational responsibilities. At a business-process level, the key roles include:

| Role | Main responsibility |
| --- | --- |
| Applicant/customer | Supplies information required for a loan application |
| Initiator/employee | Captures customer and loan information and initiates an application or transaction |
| Approver | Reviews an initiated request and approves, returns or declines it |
| Administrator | Manages access and authorised customer-record maintenance |

The precise permissions are determined by the application's implemented access controls and deployment configuration.

## 3. Lending lifecycle

The high-level process represented by the application is:

```mermaid
flowchart TD
    A[Customer registration] --> B[Loan application]
    B --> C[Eligibility and affordability checks]
    C --> D{Meets configured rules?}
    D -- No --> E[Return or decline]
    D -- Yes --> F[Initiator submits for review]
    F --> G[Approver review]
    G --> H{Decision}
    H -- Return --> B
    H -- Decline --> E
    H -- Approve --> I[Disbursement]
    I --> J[Repayment recording]
    J --> K{Correction required?}
    K -- Yes --> L[Reversal with record]
    K -- No --> M[Loan and journal reporting]
    L --> M
```

This is a conceptual business-process view. It does not replace the detailed application logic or deployment-specific configuration.

## 4. Business rules and controls

The application has been developed around configurable lending products and operational controls, including:

- Product-specific loan categories and limits.
- Registration and processing fee handling.
- Interest, repayment and penalty calculations.
- Eligibility and affordability checks.
- Initiator and approver separation.
- Return, decline and approval decisions.
- Repayment recording and reversal handling.
- Role-based access and administrative customer-record maintenance.

Values and rules should be confirmed against the current application configuration before they are used as a policy specification. The repository is the source for the implemented behaviour; this document is a business-level explanation.

## 5. Functional requirements represented

| ID | Requirement |
| --- | --- |
| FR-01 | The system shall capture and maintain customer information. |
| FR-02 | The system shall support loan applications against configured products. |
| FR-03 | The system shall apply configured eligibility, affordability and fee rules. |
| FR-04 | The system shall allow an authorised initiator to submit a request for review. |
| FR-05 | The system shall allow an authorised approver to approve, return or decline a request. |
| FR-06 | The system shall record disbursement and repayment activity. |
| FR-07 | The system shall support controlled correction or reversal of payment records. |
| FR-08 | The system shall provide operational and journal-derived reporting. |
| FR-09 | The system shall restrict functions according to configured user permissions. |

These statements describe the intended functional scope at a high level. They should be decomposed into detailed user stories and test cases when requirements are being formally baselined.

## 6. Example acceptance criteria

**Approval workflow**

- Given an application has been submitted by an authorised initiator, an authorised approver can open it for review.
- The approver can approve, return or decline the request.
- A returned request can be corrected and resubmitted through the permitted workflow.
- A user without the required permission cannot perform the approval action.

**Repayment correction**

- A repayment is recorded against the relevant loan.
- Where correction is required, the permitted reversal process is used rather than silently overwriting the transaction.
- The resulting records remain available for review and reporting.

These are business-facing acceptance examples. Actual automated test coverage should be checked separately.

## 7. Data and information considerations

The system relies on structured records for customers, loan applications, approvals, disbursements, repayments and related financial entries. Data quality matters because errors in identity, amounts, dates, product selection or transaction status can affect downstream calculations and reporting.

Key analysis questions include:

- Which fields are mandatory at each stage?
- Which roles may create, view or amend each record?
- How are duplicate customers identified?
- How are corrections represented without losing the original transaction trail?
- Which reports must reconcile to the underlying records?
- What retention, backup and access controls apply in the deployed environment?

## 8. Verification and limitations

The repository includes application code, setup documentation and a learning notebook. The existence of these artefacts should not be confused with independent assurance.

Before a production deployment or formal business sign-off, the following should be verified in the target environment:

- End-to-end scenarios for each loan product.
- Boundary and invalid-input cases for all financial calculations.
- Maker-checker permissions and session behaviour.
- Repayment, reversal and journal reconciliation.
- Backup, recovery and data-retention arrangements.
- Access control and security configuration.
- Operational reporting against independently checked sample records.

The public repository does not contain customer records. Do not use this project as evidence that any employer's systems, data or internal processes have been accessed or integrated.

## 9. What this project demonstrates

From a Business Analysis perspective, CreditLedger provides a practical example of connecting operational needs to application behaviour:

- Breaking a lending process into stages and responsibilities.
- Identifying business rules and control points.
- Representing approval and exception paths.
- Expressing expected behaviour as functional requirements.
- Writing acceptance criteria that can guide testing.
- Considering data integrity and reporting implications.

The project is also a learning exercise in application development. It is not presented as a substitute for formal stakeholder elicitation, organisational approval or a production-system audit.

## Related project material

- [Repository overview](../README.md)
- [Installation guide](INSTALLATION.md)
- [Setup guide](SETUP.md)
- [Production readiness guide](PRODUCTION_READINESS.md)
- [Learning notebook](../notebooks/Project_Context_and_Methods.ipynb)
