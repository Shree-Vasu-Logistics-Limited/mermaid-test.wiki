## S5 – Goods PO (Full-Risk Journey)
A goods indent is raised, RFQ faces response and validation issues, PO is delayed or rejected once, delivery has shortages, invoice does not match GRN, and payment is held until corrections are completed.

```mermaid
flowchart TD

    %% --- START ---
    A([Goods Indent Raised]) --> B[RFQ Sent to Vendors]

    %% --- VENDOR QUOTE RISKS ---
    B --> C{Vendor Responds?}
    C -->|No Response| D([RFQ Expired – Reissue Needed])
    D --> B
    C -->|Responded| E[Vendor Submits Quote]

    E --> F{Quote Valid?}
    F -->|Invalid Rate or Tax| G([Ask Vendor To Correct Quote])
    G --> E
    F -->|Valid| H[L1 Evaluation In ERP]

    %% --- BUDGET / APPROVAL RISKS ---
    H --> I{Within Budget And Approved?}
    I -->|No| J([Indent On Hold Or Revised])
    J --> H
    I -->|Yes| K[PO Generated In ERP]

    %% --- PO ISSUE AND ACCEPTANCE RISKS ---
    K --> L[PO Sent To Vendor App]
    L --> M{PO Accepted By Vendor?}
    M -->|Rejects| N([End – New Vendor Needed])
    M -->|Accepts| O[Vendor Prepares Shipment]

    %% --- DELIVERY / GRN RISKS ---
    O --> P[Goods Delivered To Location]
    P --> Q[GRN Done In ERP]

    Q --> R{Any Shortage Or Damage?}
    R -->|Yes| S([Discrepancy Recorded – Debit Note Or Replacement])
    S --> T[Revised GRN Updated]
    T --> U[Vendor Submits Invoice]
    R -->|No| U[Vendor Submits Invoice]

    %% --- INVOICE VERIFICATION RISKS ---
    U --> V{Invoice Matches PO And GRN?}
    V -->|No| W([Invoice Rejected – Vendor To Revise])
    W --> U
    V -->|Yes| X[Accounts Approves Invoice]

    %% --- PAYMENT ---
    X --> Y([Payment Released])
```
