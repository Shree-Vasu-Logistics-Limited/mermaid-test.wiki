```mermaid

flowchart TD

    %% --- START ---
    A([Start: Indent Created]) --> B[Procurement Reviews Requirement]

    %% --- RFQ STAGE ---
    B --> C[RFQ Sent to Approved Vendors]
    C --> D{Vendor Responds?}

    %% Vendor does NOT respond
    D -->|No Response| E[Vendor Ignored RFQ]
    E --> F{Other Vendors Responded?}
    F -->|No| Z1([End: RFQ Failed – Restart Needed])
    F -->|Yes| G[Evaluate Available Quotes]

    %% Vendor Responds
    D -->|Responded| H[Vendor Submits Quote]

    %% Quote Type Handling
    H --> I{Quote Type}
    I -->|Full Quote| J[System Price Comparison]
    I -->|Partial Quote| K[Procurement Requests Missing Items]
    K --> L{Vendor Submits Remaining Quote?}
    L -->|No| M[Proceed with Partial Evaluation]
    L -->|Yes| J

    %% Quote validation issues
    H --> I1{Any Errors in Quote?}
    I1 -->|Yes – Wrong Rate/Tax| I2[Procurement Requests Correction]
    I2 --> H
    I1 -->|No| J

    %% L1 Calculation
    J --> N{System Identifies L1 Vendor?}
    N -->|No| Z2([End: No Valid Quotes – Restart RFQ])
    N -->|Yes| O[Procurement Reviews L1]

    %% L1 Challenge / Dispute
    O --> P{L1 Accepted?}
    P -->|No| Q[Vendor Challenges / Negotiation Required]
    Q --> O

    %% Manual approval
    P -->|Yes| R{Amount > Approval Limit?}
    R -->|Yes| S[Manager/MD Approval Required]
    S --> T{Approved?}
    T -->|No| Z3([End: Requirement Rejected])
    T -->|Yes| U[Proceed to PO Creation]

    R -->|No| U

    %% PO Creation
    U --> V[ERP Generates PO Draft]

    %% PO Errors Found
    V --> W{PO Correct?}
    W -->|No| X[Procurement Edits PO & Reissues]
    X --> V
    W -->|Yes| Y[PO Released]

    %% Vendor Acknowledgement Issues
    Y --> AA[PO Sent to Vendor App]
    AA --> AB{Vendor Accepts PO?}

    AB -->|Rejects| AC[Vendor Rejects PO]
    AC --> AD{Reassignment Needed?}
    AD -->|Yes| AE[Assign PO to Next Best Vendor]
    AE --> AF([Restart at PO Creation])
    AD -->|No| Z4([End: Procurement Must Re-Initiate])

    AB -->|Requests Clarification| AG[Vendor Seeks Clarification]
    AG --> Y

    AB -->|Accepts| AH[Vendor Acknowledges PO]

    %% Delivery Problems
    AH --> AI[Vendor Delivers Goods/Service]
    AI --> AJ{Delivery Correct?}
    AJ -->|Short/Damaged| AK[Dispute Raised – QC Required]
    AK --> AL{Approver Decision}
    AL -->|Reject Delivery| AM[Vendor Must Re-Deliver]
    AM --> AI
    AL -->|Accept with Penalty| AN[GRN with Adjustments]

    AJ -->|Correct| AO[GRN Completed]

    %% Invoice Issues
    AO --> AP[Vendor Submits Invoice]
    AP --> AQ{Invoice Matches PO & GRN?}
    AQ -->|Mismatch| AR[Finance Requests Correction]
    AR --> AP

    AQ -->|Matches| AS[Invoice Approved]

    %% Payment Issues
    AS --> AT{Any Compliance Holds?}
    AT -->|Yes| AU[Payment On Hold – Compliance Pending]
    AU --> AT
    AT -->|No| AV[Payment Released]

    AV --> AW([End: PO Cycle Completed Successfully])
```