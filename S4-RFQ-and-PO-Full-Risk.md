## S4 – RFQ + PO (Full-Risk Journey)

Vendor may not respond, quotes may be invalid, approvals may fail, and PO acceptance may require clarifications.

```mermaid
flowchart TD

    %% --- START ---
    A([Indent Raised]) --> B[RFQ Sent to Vendors]

    %% --- VENDOR RESPONSE RISKS ---
    B --> C{Did Vendor Respond?}
    C -->|No| D[RFQ Reminder / Re-Issue Needed]
    D --> B
    C -->|Yes| E[Vendor Submits Quote]

    %% --- QUOTE VALIDATION RISKS ---
    E --> F{Is Quote Valid?}
    F -->|No| G[Invalid Rate/Tax/Scope → Clarification Needed]
    G --> E
    F -->|Yes| H[L1 Auto-Identified]

    %% --- APPROVAL RISKS ---
    H --> I{Approval Clean?}
    I -->|No| J[Manual Approval Required]
    J --> K{Approved?}
    K -->|No| L[RFQ Cancelled → Restart]
    K -->|Yes| M[Proceed to PO]
    I -->|Yes| M

    %% --- PO STAGE RISKS ---
    M --> N[PO Generated in ERP]
    N --> O{PO Accepted by Vendor?}
    O -->|No| P[Vendor Rejects / Needs Clarification]
    P --> O
    O -->|Yes| Q([END – PO Accepted])

```
