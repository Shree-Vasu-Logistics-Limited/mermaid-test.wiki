## S6 – Invoice Mismatch / Compliance Hold

Vendor submits invoice, but mismatches or compliance gaps (GST, PAN, bank, rates, quantities) trigger verification holds before the invoice can be approved.

```mermaid
flowchart TD

    %% --- INVOICE SUBMISSION ---
    A([Vendor Submits Invoice in App]) --> B[Invoice Received in ERP]

    %% --- BASIC VALIDATION ---
    B --> C{Invoice Data Valid?}
    C -->|No| D[Invoice Rejected – Wrong Amount/Qty/Rate]
    D --> E([Vendor Revises & Resubmits Invoice])
    E --> B

    %% --- COMPLIANCE CHECKS ---
    C -->|Yes| F{Any Compliance Issue? (PAN/GST/Bank/Others)}

    F -->|Yes| G[Invoice Put On Hold – Compliance Missing]
    G --> H[Vendor Notified in App]
    H --> I([Vendor Updates Required Compliance Docs])
    I --> J[Compliance Re-Verification]
    J --> K{Cleared?}
    K -->|No| G
    K -->|Yes| L[Invoice Approved]

    %% --- IF NO COMPLIANCE ISSUE ---
    F -->|No| L

    L --> M([Payment Queue – Ready for Processing])

```
