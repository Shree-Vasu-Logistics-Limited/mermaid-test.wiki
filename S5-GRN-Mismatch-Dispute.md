## S5 – GRN Mismatch & Damage Dispute

Vendor delivers goods but GRN shows shortages, damages, or mismatched quantities, leading to a dispute and re-verification process.

```mermaid
flowchart TD

    %% --- DELIVERY & GRN ---
    A([Goods Delivered]) --> B[GRN Created in ERP]

    B --> C{Any Mismatch?}
    C -->|No| D([END – GRN Clean & Approved])
    C -->|Yes| E[Shortage / Damage / Wrong Item Found]

    %% --- DISPUTE RAISED ---
    E --> F[Vendor Notified in App]
    F --> G{Does Vendor Agree?}

    G -->|Yes| H[Vendor Uploads Evidence / Clarification]
    H --> I[Re-Verification by Warehouse]
    I --> J{Mismatch Resolved?}

    J -->|Yes| K[GRN Updated & Approved]
    J -->|No| L[Revised GRN + Debit Note Issued]
    L --> M([END – Final Settlement])

    %% --- IF VENDOR DOES NOT AGREE ---
    G -->|No| N[Dispute Escalated to Procurement]
    N --> O{Final Decision?}
    O -->|Vendor Liable| L
    O -->|SVLL Liable| K

```
