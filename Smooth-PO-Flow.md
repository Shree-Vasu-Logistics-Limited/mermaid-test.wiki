# Smooth PO Flow (Procurement)

```mermaid
flowchart TD

%% --- START ---
A([Indent / Requirement Created]) --> B[Procurement Reviews Requirement]

%% --- RFQ PROCESS ---
B --> C[RFQ Sent to Approved Vendors]
C --> D[Vendor Submits Quote]
D --> E[System Auto-Identifies L1 Vendor]

%% --- APPROVAL (SMOOTH) ---
E --> F[Procurement Approves L1 Quote]

%% --- PO CREATION ---
F --> G[ERP Auto-Generates PO]
G --> H[PO Pushed to Vendor App]

%% --- VENDOR ACTION ---
H --> I[Vendor Accepts PO]

%% --- GRN PROCESS ---
I --> J[Goods Delivered]
J --> K[GRN Created in ERP]

%% --- INVOICE PROCESS ---
K --> L[Vendor Submits Invoice (App/Web)]
L --> M[ERP Validates Invoice Against PO & GRN]

%% --- PAYMENT RELEASE ---
M --> N[Finance Processes Payment]
N --> O([Payment Completed])
```