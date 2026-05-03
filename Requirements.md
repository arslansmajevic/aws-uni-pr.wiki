# Requirements Specification: Cloud-Native Receipt-to-Transaction Matching Application

## 1. Project Overview

### 1.1 Project Name

Receipt-to-Transaction Matching and Expense Intelligence Platform

### 1.2 Purpose

The goal of this project is to build a cloud-native application on AWS that allows users to upload photos of physical receipts, automatically extract structured expense information, categorize the expense, and match the receipt against recent bank transactions.

The system aims to reduce manual expense tracking, improve personal financial visibility, and bridge the gap between cryptic bank transaction records and detailed physical receipts.

### 1.3 Problem Statement

Most users rely on banking applications to review their spending, but bank statements often contain unclear merchant descriptions such as `SQ *MERCHANT 123`, limited metadata, and no item-level details. Physical receipts, on the other hand, contain rich information such as purchased items, tax, tips, merchant details, timestamps, and payment totals.

Manually entering receipt data into budgeting tools is tedious and error-prone. This leads to tracking fatigue, where users eventually stop maintaining accurate spending records. The application addresses this problem by automating receipt extraction, categorization, and transaction verification.

### 1.4 Target Outcome

The project shall deliver a reproducible, cloud-native AWS environment defined primarily through Infrastructure as Code using AWS CDK. The application shall allow a user to upload a receipt, extract relevant data, categorize the spending, store the results, and attempt to match the receipt to a corresponding bank transaction.

---

## 2. Scope

### 2.1 In Scope

The following capabilities are in scope for the initial version:

* Receipt image upload through a React-based web frontend.
* Secure storage of uploaded receipt images in Amazon S3.
* Event-driven receipt processing using AWS Lambda.
* Optical character recognition and document analysis using Amazon Textract.
* Merchant, category, and item interpretation using Amazon Bedrock.
* Structured storage of extracted receipt data in Amazon DynamoDB.
* Integration with a banking API such as Plaid or another provider that supports at least one target bank, for example Erste Bank.
* Matching uploaded receipts against recent bank transactions.
* Displaying extracted and matched spending data in the frontend.
* Basic dashboarding and spending visualization.
* Infrastructure provisioning using AWS CDK.
* Data privacy and security controls appropriate for sensitive financial and receipt data.

### 2.2 Out of Scope for Initial Version

The following capabilities are not required for the first implementation but may be considered for future versions:

* Native mobile applications.
* Multi-currency tax optimization.
* Accounting system integrations.
* Automated reimbursement workflows.
* Enterprise expense approval flows.
* Full financial advisory features.
* Manual bank statement upload as a replacement for banking API integration.
* Production-grade fraud detection beyond basic receipt verification checks.

---

## 3. Users and Stakeholders

### 3.1 Primary User

The primary user is an individual who wants to track personal spending more accurately by linking physical receipts with digital bank transactions.

### 3.2 Project Stakeholders

* End users uploading and reviewing receipts.
* Development team implementing the frontend, backend, and infrastructure.
* Cloud/platform team responsible for AWS account structure, deployment, monitoring, and security.
* Data privacy stakeholders responsible for ensuring appropriate handling of sensitive financial data.

---

## 4. Core Use Case

### 4.1 Receipt Upload and Transaction Matching

A user finishes a meal, shopping trip, or other purchase and takes a photo of the receipt. The user uploads the receipt through the web application. The backend stores the image, extracts relevant receipt information, categorizes the expense, and attempts to match the receipt to a recent bank transaction.

If a matching bank transaction is found, the app marks the expense as verified. If no match is found, the app stores the receipt as unmatched and allows the user or a later process to review it.

### 4.2 High-Level User Flow

1. User opens the web application.
2. User uploads a receipt image.
3. Receipt image is stored in Amazon S3.
4. S3 upload event triggers backend processing.
5. AWS Lambda invokes Amazon Textract to extract text and structure.
6. Extracted receipt data is normalized into fields such as merchant, date, total, tax, tip, and line items.
7. Extracted text and metadata are sent to Amazon Bedrock for categorization.
8. Backend fetches recent bank transactions from a banking API.
9. Backend compares receipt date, amount, and merchant information against recent transactions.
10. Match result and extracted data are stored in DynamoDB.
11. User views the processed receipt, category, and verification status in the frontend.
12. Spending data is visualized in a dashboard.

---

## 5. Functional Requirements

## 5.1 Frontend Requirements

### FR-FE-001: Web Application Hosting

The system shall provide a React-based web application hosted on AWS Amplify.

### FR-FE-002: Receipt Upload Interface

The frontend shall provide a user interface for uploading receipt images.

The upload interface should support common image formats such as JPEG and PNG.

### FR-FE-003: Live Upload Feedback

The frontend should provide upload feedback to the user, including upload progress, success state, and error state.

### FR-FE-004: Receipt Processing Status

The frontend shall display the processing status of each uploaded receipt.

Example statuses:

* Uploaded
* Processing
* Extracted
* Categorized
* Matched
* Unmatched
* Failed

### FR-FE-005: Receipt Details View

The frontend shall display extracted receipt information, including where available:

* Merchant name
* Receipt date
* Receipt time
* Total amount
* Tax amount
* Tip amount
* Currency
* Line items
* Category
* Matching transaction status

### FR-FE-006: Spending Dashboard

The frontend shall provide a dashboard for visualizing spending data.

The dashboard should include at least:

* Spending by category
* Spending over time
* Verified versus unmatched transactions
* Recent receipts

Amazon QuickSight may be used for spending visualization if appropriate for the project constraints.

---

## 5.2 Storage Requirements

### FR-ST-001: Receipt Image Storage

The system shall store uploaded receipt images in an Amazon S3 bucket.

### FR-ST-002: Structured Data Storage

The system shall store extracted receipt data, categorization results, transaction match results, and processing metadata in Amazon DynamoDB.

### FR-ST-003: Object Metadata

Each uploaded receipt image shall be associated with metadata that allows it to be linked to the corresponding processing result.

Example metadata:

* User ID
* Receipt ID
* Upload timestamp
* S3 object key
* Processing status

### FR-ST-004: Data Retention Configuration

The system shall support configurable retention policies for receipt images and extracted data.

---

## 5.3 Backend Processing Requirements

### FR-BE-001: Event-Driven Processing

The system shall process receipts using an event-driven architecture.

An upload to the configured S3 bucket shall trigger an AWS Lambda function or an event orchestration workflow.

### FR-BE-002: Receipt OCR

The backend shall use Amazon Textract to extract text and document structure from uploaded receipt images.

### FR-BE-003: Receipt Data Normalization

The backend shall normalize OCR output into a structured receipt model.

The structured model should include:

* Receipt ID
* User ID
* Merchant name
* Receipt date
* Receipt time
* Total amount
* Subtotal amount
* Tax amount
* Tip amount
* Currency
* Line items
* Raw extracted text
* Confidence scores where available

### FR-BE-004: Error Handling for OCR

The backend shall handle OCR failures gracefully and store failure information for later review.

### FR-BE-005: Categorization

The backend shall use Amazon Bedrock to categorize receipts based on merchant, extracted text, and line items.

Example categories:

* Groceries
* Dining
* Entertainment
* Transport
* Health
* Shopping
* Utilities
* Other

### FR-BE-006: LLM Output Validation

The backend shall validate and sanitize the output received from Amazon Bedrock before storing it in DynamoDB.

### FR-BE-007: Processing Idempotency

Receipt processing shall be idempotent. Re-processing the same S3 object or receipt ID should not create duplicate expense records.

### FR-BE-008: Processing Audit Trail

The backend shall store processing metadata such as timestamps, processing status, errors, model version or model identifier, and confidence-related information where applicable.

---

## 5.4 Banking API Integration Requirements

### FR-API-001: Banking API Provider

The system shall integrate with a banking transaction API provider.

The provider may be Plaid or another compatible provider that supports the target market and at least one required bank, for example Erste Bank.

### FR-API-002: Bank Account Authorization

The system shall allow users to authorize access to bank transaction data through the selected banking API provider.

### FR-API-003: Recent Transaction Retrieval

When a receipt is processed, the backend shall retrieve recent bank transactions for the user.

The initial matching window should be configurable, with a default of 24 hours before and after the receipt timestamp where available.

### FR-API-004: Transaction Matching Logic

The backend shall compare receipt data against recent bank transactions using matching criteria such as:

* Transaction amount
* Transaction date
* Merchant name or merchant similarity
* Currency
* Account identifier

### FR-API-005: Match Confidence Score

The system should calculate a match confidence score for each potential bank transaction match.

### FR-API-006: Verified Receipt Status

If a sufficiently confident match is found, the system shall mark the receipt as verified with a bank transaction.

### FR-API-007: Unmatched Receipt Handling

If no suitable match is found, the system shall mark the receipt as unmatched and store enough information to allow later review or reprocessing.

### FR-API-008: Banking API Abstraction

The backend should abstract banking provider logic behind an internal interface so the project can support Plaid or another provider without rewriting core receipt processing logic.

---

## 5.5 Receipt Verification Requirements

### FR-RV-001: QR Code Detection

The system should detect whether an uploaded receipt contains a QR code.

### FR-RV-002: QR Code Extraction

Where a QR code is present, the system should extract its content for additional validation.

### FR-RV-003: Regional Receipt Validation

The system should support a future validation mechanism for regional or EU-specific receipt verification requirements where applicable.

### FR-RV-004: Verification Result Storage

The system shall store receipt verification status separately from bank transaction matching status.

Example receipt verification statuses:

* Not checked
* QR code found
* QR code not found
* Validation passed
* Validation failed
* Validation unsupported

---

## 5.6 Reporting and Analytics Requirements

### FR-AN-001: Spending Summary

The system shall provide spending summaries by category, date range, and verification status.

### FR-AN-002: Dashboard Data Source

The system should expose dashboard-ready data from DynamoDB or a derived analytics store.

### FR-AN-003: QuickSight Integration

The system may integrate with Amazon QuickSight for visualization of spending trends and category breakdowns.

### FR-AN-004: Data Refresh

Dashboard data should refresh automatically after receipt processing completes or on a scheduled basis.

---

## 6. Non-Functional Requirements

## 6.1 Scalability

### NFR-SCA-001: Serverless Scalability

The system shall use serverless AWS services where practical to scale based on demand.

### NFR-SCA-002: Burst Upload Handling

The backend should be able to handle multiple receipt uploads in a short period without manual scaling.

### NFR-SCA-003: Decoupled Processing

The architecture should allow receipt upload, OCR, categorization, bank matching, and dashboard updates to be decoupled where beneficial.

AWS services such as Amazon EventBridge, Amazon SQS, or AWS Step Functions may be used if orchestration becomes necessary.

---

## 6.2 Availability and Reliability

### NFR-REL-001: Durable Receipt Storage

Uploaded receipt images shall be stored durably in Amazon S3.

### NFR-REL-002: Retry Handling

The backend shall implement retries or failure handling for transient errors from Textract, Bedrock, DynamoDB, and the banking API provider.

### NFR-REL-003: Dead Letter Handling

Failed processing events should be captured in a dead-letter queue or equivalent failure mechanism.

### NFR-REL-004: Partial Failure Handling

The system shall preserve partial processing results where appropriate. For example, if OCR succeeds but bank matching fails, the receipt should still be stored with an appropriate status.

---

## 6.3 Security

### NFR-SEC-001: Least Privilege IAM

All AWS resources shall use least-privilege IAM permissions.

### NFR-SEC-002: Secure S3 Access

The S3 bucket shall block public access by default.

Receipt uploads should use secure, time-limited upload mechanisms such as pre-signed URLs or authenticated frontend integration.

### NFR-SEC-003: Encryption at Rest

Receipt images, extracted data, logs containing sensitive information, and secrets shall be encrypted at rest.

### NFR-SEC-004: Encryption in Transit

All communication between frontend, backend, AWS services, and third-party APIs shall use encryption in transit.

### NFR-SEC-005: Secrets Management

Banking API credentials, Bedrock configuration values, and other sensitive configuration shall be stored in AWS Secrets Manager or AWS Systems Manager Parameter Store.

### NFR-SEC-006: Sensitive Data Minimization

The system shall minimize storage of sensitive financial data and avoid storing unnecessary banking details.

### NFR-SEC-007: Log Redaction

Application logs shall avoid storing raw bank account details, full transaction payloads, access tokens, or unnecessary personally identifiable information.

### NFR-SEC-008: Authentication and Authorization

The system shall require authenticated access for user-specific receipt and transaction data.

Amazon Cognito may be used for user authentication.

---

## 6.4 Privacy and Compliance

### NFR-PRI-001: User Consent

The system shall obtain explicit user consent before accessing bank transaction data.

### NFR-PRI-002: Data Deletion

The system shall support deletion of user receipts, extracted data, and associated bank transaction metadata.

### NFR-PRI-003: Data Export

The system should support export of user expense data in a machine-readable format.

### NFR-PRI-004: Privacy by Design

The system shall be designed to reduce unnecessary data collection and limit access to sensitive information.

### NFR-PRI-005: Regional Compliance Review

The project shall include a review of applicable privacy, banking, and receipt validation requirements for the target deployment region.

---

## 6.5 Performance

### NFR-PER-001: Upload Responsiveness

The frontend shall provide immediate feedback once a receipt upload begins and completes.

### NFR-PER-002: Asynchronous Processing

Receipt extraction, categorization, and transaction matching shall run asynchronously after upload.

### NFR-PER-003: Processing Time Target

The system should aim to complete basic extraction and categorization within a reasonable interactive timeframe for a typical receipt image.

### NFR-PER-004: Frontend Data Retrieval

The frontend shall retrieve receipt and dashboard data with low latency suitable for interactive use.

---

## 6.6 Cost Efficiency

### NFR-COST-001: Serverless First

The system shall prefer serverless services to avoid fixed infrastructure costs where possible.

### NFR-COST-002: Cost-Aware LLM Usage

The categorization workflow shall minimize LLM token usage by sending only the necessary extracted text and metadata to Amazon Bedrock.

### NFR-COST-003: Configurable Processing

The system should allow processing features such as item-level extraction, QR validation, and LLM enrichment to be enabled or disabled by configuration.

### NFR-COST-004: Cost Monitoring

The AWS environment should include cost monitoring or budget alerts for key services such as Textract, Bedrock, Lambda, S3, DynamoDB, and QuickSight.

---

## 6.7 Observability

### NFR-OBS-001: Centralized Logging

Backend services shall write logs to Amazon CloudWatch Logs.

### NFR-OBS-002: Metrics

The system shall emit metrics for key operational events.

Example metrics:

* Number of uploaded receipts
* Number of successfully processed receipts
* OCR failures
* Categorization failures
* Bank API failures
* Match success rate
* Average processing time

### NFR-OBS-003: Alerts

The system should define alerts for repeated processing failures, banking API failures, and unexpected error rates.

### NFR-OBS-004: Traceability

Each receipt shall have a unique identifier that can be traced across upload, processing, storage, and frontend display.

---

## 7. Infrastructure as Code Requirements

## 7.1 AWS CDK Requirements

### IaC-001: CDK-Based Provisioning

The AWS infrastructure shall be defined using AWS CDK.

### IaC-002: Reproducible Environments

The CDK project shall support reproducible deployment of the environment.

At minimum, the project should support separate deployment stages such as:

* Development
* Test
* Production

### IaC-003: Environment Configuration

Environment-specific configuration shall be externalized from application code.

Example configuration values:

* AWS region
* S3 bucket names
* DynamoDB table names
* Banking API provider configuration
* Bedrock model identifier
* Retention period
* Logging level

### IaC-004: Resource Naming Strategy

The CDK project shall define a consistent resource naming strategy based on project name, environment, and region.

### IaC-005: Least Privilege Policies

IAM roles and policies shall be generated through CDK with least-privilege access.

### IaC-006: Secure Defaults

CDK constructs shall configure secure defaults, including S3 public access blocking, encryption, and restricted IAM permissions.

### IaC-007: Automated Deployment

The project should support automated deployment through a CI/CD pipeline.

AWS CodePipeline, GitHub Actions, or another compatible CI/CD system may be used.

### IaC-008: Infrastructure Documentation

The CDK project shall include documentation explaining how to bootstrap, deploy, update, and destroy the environment.

---

## 7.2 Required AWS Resources

The CDK application shall provision or configure the following resources where applicable:

* AWS Amplify hosting or equivalent frontend hosting.
* Amazon S3 bucket for receipt image storage.
* AWS Lambda functions for backend processing.
* Amazon DynamoDB tables for receipt and transaction metadata.
* IAM roles and policies for Lambda, S3, Textract, Bedrock, DynamoDB, and other services.
* Amazon CloudWatch Logs and metrics.
* AWS Secrets Manager or Systems Manager Parameter Store for sensitive configuration.
* Amazon Cognito for user authentication, if selected.
* Amazon API Gateway, AWS AppSync, or equivalent API layer for frontend-backend communication.
* Amazon EventBridge, Amazon SQS, or AWS Step Functions if processing orchestration is required.
* Amazon QuickSight resources or supporting data pipeline, if dashboarding is included in the deployed environment.

---

## 8. Proposed AWS Architecture

## 8.1 Logical Components

### Frontend

* React web application.
* Hosted using AWS Amplify.
* Provides receipt upload, receipt status, detail view, and dashboard access.

### API Layer

* Exposes backend functionality to the frontend.
* May be implemented using Amazon API Gateway with Lambda or AWS AppSync.

### Storage Layer

* Amazon S3 stores original receipt images.
* Amazon DynamoDB stores structured receipt data, processing status, categorization, and matching metadata.

### Processing Layer

* AWS Lambda handles event-driven backend logic.
* Amazon Textract performs OCR and document analysis.
* Amazon Bedrock performs categorization and enrichment.
* Optional orchestration may be handled by AWS Step Functions.

### Banking Integration Layer

* Integrates with Plaid or another banking API provider.
* Retrieves recent transactions after user authorization.
* Provides normalized transaction data to the matching workflow.

### Analytics Layer

* Provides spending summaries and dashboards.
* May use Amazon QuickSight for visualization.

### Observability Layer

* Amazon CloudWatch provides logs, metrics, and alarms.

---

## 9. Data Model Requirements

## 9.1 Receipt Entity

A receipt record shall include fields similar to the following:

```json
{
  "receiptId": "string",
  "userId": "string",
  "s3ObjectKey": "string",
  "merchantName": "string",
  "receiptDate": "string",
  "receiptTime": "string",
  "currency": "string",
  "subtotalAmount": "number",
  "taxAmount": "number",
  "tipAmount": "number",
  "totalAmount": "number",
  "lineItems": [
    {
      "description": "string",
      "quantity": "number",
      "unitPrice": "number",
      "totalPrice": "number",
      "category": "string"
    }
  ],
  "category": "string",
  "processingStatus": "string",
  "verificationStatus": "string",
  "transactionMatchStatus": "string",
  "createdAt": "string",
  "updatedAt": "string"
}
```

## 9.2 Transaction Match Entity

A transaction match record shall include fields similar to the following:

```json
{
  "matchId": "string",
  "receiptId": "string",
  "userId": "string",
  "provider": "string",
  "providerTransactionId": "string",
  "transactionDate": "string",
  "transactionAmount": "number",
  "transactionCurrency": "string",
  "transactionMerchantName": "string",
  "matchConfidence": "number",
  "matchReason": "string",
  "createdAt": "string"
}
```

## 9.3 User Banking Connection Entity

A user banking connection record shall include fields similar to the following:

```json
{
  "connectionId": "string",
  "userId": "string",
  "provider": "string",
  "institutionName": "string",
  "institutionId": "string",
  "connectionStatus": "string",
  "createdAt": "string",
  "updatedAt": "string"
}
```

Sensitive tokens shall not be stored directly in DynamoDB unless explicitly encrypted and justified. Secrets should be stored in a dedicated secrets store.

---

## 10. Matching Logic Requirements

## 10.1 Matching Inputs

The matching algorithm shall use the following receipt fields where available:

* Total amount
* Currency
* Receipt date
* Receipt time
* Merchant name
* Payment method hints

The matching algorithm shall use the following bank transaction fields where available:

* Transaction amount
* Currency
* Transaction date
* Merchant name
* Transaction description
* Account identifier

## 10.2 Matching Rules

The initial matching logic should include:

* Exact or near-exact amount comparison.
* Date comparison within a configurable time window.
* Merchant name similarity comparison.
* Currency match.
* Optional confidence boost if receipt timestamp and transaction timestamp are close.

## 10.3 Match Outcomes

The matching process shall produce one of the following outcomes:

* Matched
* Possible match
* Unmatched
* Match failed

## 10.4 Manual Review Support

The system should store possible matches in a way that allows future manual review or frontend confirmation.

---

## 11. Security and Privacy Requirements for Financial Data

### SEC-001: Bank API Token Handling

Banking API tokens shall be stored securely using AWS Secrets Manager or an equivalent secure storage mechanism.

### SEC-002: Access Control

Users shall only be able to access their own receipts, extracted data, and transaction matches.

### SEC-003: Auditability

The system should maintain an audit trail for sensitive events such as:

* Bank connection authorization
* Receipt upload
* Receipt deletion
* Transaction match creation
* User data export
* User data deletion

### SEC-004: Data Masking

Frontend and logs shall mask sensitive bank account details where displayed or recorded.

### SEC-005: Third-Party Provider Review

The selected banking API provider shall be reviewed for regional bank support, data handling terms, privacy implications, and sandbox availability.

---

## 12. Deployment Requirements

### DEP-001: Local Development

The project shall provide instructions for local development of the frontend and backend components.

### DEP-002: CDK Bootstrap

The project shall document the AWS CDK bootstrap process required for deployment.

### DEP-003: Environment Deployment

The project shall support deployment to at least one AWS environment using CDK commands.

Example:

```bash
cdk deploy --context stage=dev
```

### DEP-004: CI/CD

The project should support automated validation and deployment.

The pipeline should include:

* Dependency installation
* Linting
* Unit tests
* CDK synth
* CDK diff
* Deployment approval for production
* CDK deploy

### DEP-005: Infrastructure Teardown

The project shall document how to safely destroy non-production environments.

---

## 13. Testing Requirements

### TEST-001: Unit Tests

The project shall include unit tests for core business logic, including receipt parsing, data normalization, categorization validation, and transaction matching.

### TEST-002: Infrastructure Tests

The CDK project should include infrastructure validation tests where practical.

### TEST-003: Integration Tests

The project shall include integration tests for the receipt processing workflow.

### TEST-004: Banking API Sandbox Tests

The banking API integration shall be tested using a sandbox environment before using real banking data.

### TEST-005: Sample Receipt Test Set

The project should maintain a small set of sample receipts for repeatable testing.

### TEST-006: Security Tests

The project should validate that sensitive resources are not publicly accessible and that IAM permissions are appropriately scoped.

---

## 14. Acceptance Criteria

The initial version shall be considered successful when the following criteria are met:

1. The full AWS environment can be deployed using AWS CDK.
2. A user can access the React frontend.
3. A user can upload a receipt image.
4. The receipt image is stored in S3.
5. Uploading a receipt triggers backend processing.
6. Textract extracts receipt text and relevant fields.
7. Bedrock categorizes the expense.
8. Extracted and categorized data is stored in DynamoDB.
9. The system retrieves recent bank transactions from a selected API provider or sandbox equivalent.
10. The system attempts to match a receipt to a bank transaction using amount, date, and merchant information.
11. The frontend displays receipt status, extracted fields, category, and match result.
12. Logs and metrics are available for the processing workflow.
13. Sensitive configuration is not hardcoded in source code.
14. The application enforces user-level access control for receipt and transaction data.
15. Deployment and teardown instructions are documented.

---

## 15. Open Questions and Decisions

The following items require further clarification before or during implementation:

1. Which banking API provider will be used for the first version?
2. Does the selected provider support the required target bank, such as Erste Bank, in the required region?
3. Will authentication be implemented with Amazon Cognito or another identity provider?
4. Should the dashboard be implemented directly in React or through Amazon QuickSight?
5. What receipt image formats and maximum upload sizes should be supported?
6. What data retention period should apply to original receipt images?
7. What data retention period should apply to extracted receipt data?
8. Should item-level categorization be required in the first version or only receipt-level categorization?
9. What categories should be supported initially?
10. What confidence threshold should be used for automatic transaction matching?
11. Should users be allowed to manually confirm or override matches?
12. Which regional receipt QR code validation standards are relevant to the target market?
13. Is multi-currency support required in the first version?
14. Is multi-user household or shared account support required?
15. What compliance requirements apply based on the target users and deployment region?

---

## 16. Future Enhancements

Potential future enhancements include:

* Manual correction of extracted receipt fields.
* User feedback loop for improving categorization.
* Multi-bank support.
* Multi-currency support.
* Budget goals and alerts.
* Subscription detection.
* Duplicate receipt detection.
* Receipt warranty tracking.
* Export to CSV, JSON, or accounting software.
* Advanced fraud or anomaly detection.
* Mobile app with camera integration.
* More advanced QR code or fiscal receipt validation.

---

## 17. Summary

This project will implement a serverless, event-driven AWS application for receipt extraction, categorization, and bank transaction matching. The solution will use AWS CDK to define infrastructure as code and prioritize reproducibility, security, cost efficiency, and data privacy.

The system bridges the digital-physical gap between vague bank transaction descriptions and detailed physical receipts, helping users build a more accurate and useful view of their spending behavior.
