## S8 – Vendor Profile Change Mid-Cycle

Vendor updates PAN/GST/Bank details while having active PO/JO/invoices. System validates changes, locks sensitive fields, and triggers re-verification before allowing further transactions.

```mermaid
flowchart TD

    %% --- START ---
    A([Vendor Requests Profile Change]) --> B[Vendor Edits PAN/GST/Bank Fields in App]
    B --> C{Any Active PO/JO/Invoices?}

    %% --- NO ACTIVE DOCUMENTS ---
    C -->|No| D[Soft Validation in ERP]
    D --> E{Documents Valid?}
    E -->|Yes| F([Profile Updated Successfully])
    F --> Z([End])
    E -->|No| G[Rejection Shown in App + Reason]
    G --> Z

    %% --- ACTIVE DOCUMENTS EXIST ---
    C -->|Yes| H[System Locks Sensitive Fields]
    H --> I[Vendor Must Upload Supporting Documents]

    I --> J{Compliance Required? (PAN/GST/Bank)}
    J -->|Yes| K[Send to Compliance Team for Verification]
    J -->|No| L[Basic Validation by ERP]

    %% --- VALIDATION OUTCOME ---
    K --> M{Approved?}
    L --> M

    M -->|Yes| N([Profile Updated + Audit Log Saved])
    N --> O[Auto Notifications to Procurement & Finance]
    O --> Z

    M -->|No| P[Profile Update Rejected]
    P --> Q[Vendor Must Re-Submit Correct Documents]
    Q --> I
```