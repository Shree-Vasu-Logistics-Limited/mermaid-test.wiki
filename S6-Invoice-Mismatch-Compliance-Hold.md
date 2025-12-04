## S6 – Service JO (Full-Risk Journey)

A service indent is raised, vendor quotes have issues, JO is delayed or rejected, service quality problems arise, supporting documents are incorrect, and invoice/payment is delayed until corrections are completed.

```mermaid
flowchart TD

    %% --- START ---
    A([Service Indent Raised]) --> B[RFQ Sent to Service Vendors]

    %% --- QUOTE RISKS ---
    B --> C{Vendor Responds?}
    C -->|No| D([RFQ Expired – Re-Issue Needed])
    D --> B
    C -->|Yes| E[Vendor Submits Service Quote]

    E --> F{Quote Valid?}
    F -->|Invalid (Rate/Scope Missing)| G([Vendor Asked To Revise Quote])
    G --> E
    F -->|Valid| H[L1 Evaluation in ERP]

    %% --- APPROVAL RISKS ---
    H --> I{Approved By Procurement?}
    I -->|No (Scope / Budget Issue)| J([Indent Re-work Required])
    J --> H
    I -->|Yes| K[JO Generated in ERP]

    %% --- JO ACCEPTANCE RISKS ---
    K --> L[JO Sent to Vendor App]
    L --> M{Vendor Accepts JO?}
    M -->|Rejects| N([End – Allocate New Vendor])
    M -->|Needs Clarification| O([Procurement Clarifies Scope])
    O --> L
    M -->|Accepts| P[Vendor Starts Work]

    %% --- SERVICE EXECUTION RISKS ---
    P --> Q{Service Completed Properly?}
    Q -->|No| R([Quality Issue – Rework Required])
    R --> P
    Q -->|Yes| S[Vendor Uploads Work Proof]

    %% --- ERP VERIFICATION RISKS ---
    S --> T[Service Verification in ERP]
    T --> U{Verification Passed?}
    U -->|No| V([Vendor Must Re-Upload Correct Proof])
    V --> S
    U -->|Yes| W[Vendor Submits Invoice]

    %% --- INVOICE VERIFICATION RISKS ---
    W --> X{Invoice Correct? (Tax/Scope/JO Match)}
    X -->|No| Y([Invoice Rejected – Vendor Revises])
    Y --> W
    X -->|Yes| Z[Accounts Approves Invoice]

    %% --- PAYMENT ---
    Z --> AA([Payment Released])
```
