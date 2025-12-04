```mermaid
flowchart TD

%% START
A[Indent or Requirement Created] --> B[Procurement Reviews Requirement]

%% RFQ PROCESS
B --> C[RFQ Sent to Approved Vendors]
C --> D[Vendor Submits Quote]
D --> E[System Identifies L1 Vendor]

%% APPROVAL
E --> F[Procurement Approves L1 Quote]

%% PO CREATION
F --> G[ERP Generates Purchase Order]
G --> H[PO Sent to Vendor App]

%% VENDOR ACTION
H --> I[Vendor Accepts PO]

%% GRN
I --> J[Goods Delivered]
J --> K[GRN Created in ERP]

%% INVOICE
K --> L[Vendor Submits Invoice]
L --> M[ERP Validates Invoice]

%% PAYMENT
M --> N[Finance Processes Payment]
N --> O[Payment Completed]
```