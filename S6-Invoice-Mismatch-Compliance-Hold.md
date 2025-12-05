## S6 – Invoice Mismatch / Compliance Hold

Vendor submits invoice, but mismatches or compliance gaps trigger holds until corrected.

```mermaid
flowchart TD

    %% --- INVOICE SUBMISSION ---
    A([Vendor Submits Invoice in App]) --> B[Invoice Received in ERP]

    %% --- BASIC VALIDATION ---
    B --> C{Invoice Data Valid}
    C -->|No| D[Invoice Rejected – Wrong Amount / Qty / Rate]
    D --> E([Vendor Revises & Resubmits Invoice])
    E --> B

    %% --- COMPLIANCE CHECKS ---
    C -->|Yes| F{Compliance Issue}

    F -->|Yes| G[Invoice On Hold – Compliance Missing]
    G --> H[Vendor Notified in App]
    H --> I([Vendor Uploads Required Compliance Docs])
    I --> J[Compliance Re-Verification]
    J --> K{Cleared}
    K -->|No| G
    K -->|Yes| L[Invoice Approved]

    %% --- NO COMPLIANCE ISSUE ---
    F -->|No| L

    L --> M([Added to Payment Queue])
```
