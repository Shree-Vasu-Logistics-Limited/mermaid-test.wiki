## S1 – Vendor Onboarding → First PO (Short Summary)
New vendor registers, ERP verifies documents, vendor is activated, RFQ is sent, vendor quotes, L1 is selected, and the first PO is issued and accepted.


```mermaid
flowchart TD

    A([Vendor Signup Initiated]) --> B[ERP Verifies Documents]
    B --> C{Documents Valid?}

    C -->|No| D[Correction Sent to Vendor]
    D --> A

    C -->|Yes| E[Vendor Code Created in ERP]
    E --> F[Vendor Category Mapped]
    F --> G[RFQ Sent to Vendor]

    G --> H[Vendor Submits Quote]
    H --> I[L1 Evaluation in ERP]
    I --> J{Vendor L1?}

    J -->|No| K([End – Vendor Not Selected])
    J -->|Yes| L[PO Generated in ERP]

    L --> M[PO Sent to Vendor App]
    M --> N{PO Accepted?}

    N -->|No| O([End – PO Rejected])
    N -->|Yes| P([First PO Successfully Activated])
```
