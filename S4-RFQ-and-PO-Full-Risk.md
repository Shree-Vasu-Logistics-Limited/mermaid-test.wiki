## S4 – Service JO (Full-Risk Journey)
A service indent is raised, RFQ is issued, vendor responds late or incorrectly, JO goes through delays, work issues occur, invoice gets rejected once, and payment is finally completed after corrections.

```mermaid
flowchart TD

    %% --- START ---
    A([Service Indent Raised]) --> B[RFQ Sent to Service Vendors]

    %% --- QUOTE PHASE RISKS ---
    B --> C{Vendor Responds?}
    C -->|No Response| D([RFQ Expired – Re-issue Required])
    C -->|Responded| E[Vendor Submits Quote]

    E --> F{Quote Valid?}
    F -->|Invalid| G([Vendor Asked to Re-Submit Quote])
    G --> E
    F -->|Valid| H[L1 Evaluation in ERP]

    %% --- JO GENERATION ---
    H --> I[JO Generated in ERP]
    I --> J[JO Sent to Vendor App]

    %% --- JO ACCEPTANCE RISKS ---
    J --> K{Vendor Accepts JO?}
    K -->|Rejects| L([End – New Vendor Required])
    K -->|Accepts| M[Vendor Starts Work]

    %% --- WORK COMPLETION RISKS ---
    M --> N{Work Completed Properly?}
    N -->|No| O([Rework Requested])
    O --> M
    N -->|Yes| P[Vendor Uploads Work Proof]

    %% --- VERIFICATION RISKS ---
    P --> Q{Verification Passed?}
    Q -->|Failed| R([Work Proof Rejected – Reupload Needed])
    R --> P
    Q -->|Passed| S[Vendor Submits Invoice]

    %% --- INVOICE APPROVAL RISKS ---
    S --> T{Invoice Correct?}
    T -->|Incorrect| U([Invoice Rejected – Correction Required])
    U --> S
    T -->|Correct| V[Accounts Approves Invoice]

    %% --- PAYMENT ---
    V --> W([Payment Released])
```
