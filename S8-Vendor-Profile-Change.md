## S8 – Vendor Profile Change Mid-Cycle

Vendor attempts to change PAN/GST/Bank details while having active transactions; system triggers re-verification before updates are approved.

```mermaid
flowchart TD

    %% --- START ---
    A([Vendor Requests Profile Change]) --> B[Vendor Edits PAN / GST / Bank Fields]
    B --> C{Active Documents Exist}

    %% --- NO ACTIVE DOCUMENTS ---
    C -->|No| D[Soft Validation in ERP]
    D --> E{Documents Valid}
    E -->|Yes| F([Profile Updated Successfully])
    F --> Z([End])
    E -->|No| G[Update Rejected – Show Reason]
    G --> Z

    %% --- ACTIVE DOCUMENTS EXIST ---
    C -->|Yes| H[System Locks Sensitive Fields]
    H --> I[Vendor Uploads Supporting Documents]

    I --> J{Compliance Check Needed}
    J -->|Yes| K[Sent to Compliance Team]
    J -->|No| L[Basic ERP Validation]

    %% --- RESULT ---
    K --> M{Approved}
    L --> M

    M -->|Yes| N([Profile Updated + Audit Log Saved])
    N --> O[Notify Procurement & Finance]
    O --> Z

    M -->|No| P[Update Rejected – Re-Submit Required Docs]
    P --> I
```