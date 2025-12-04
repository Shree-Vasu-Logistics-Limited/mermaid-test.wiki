## S2 – Standard Goods PO (Smooth Journey)
Indent is approved in ERP, RFQ is sent, vendor becomes L1, PO is generated and accepted, goods are delivered, GRN and invoice are completed, and payment is released smoothly.

```mermaid
flowchart TD

    A([Indent Approved in ERP]) --> B[RFQ Sent to Shortlisted Vendors]
    B --> C[Vendor Submits Quote via App or Link]
    C --> D[L1 Evaluation and Approval in ERP]
    D --> E[Purchase Order Generated in ERP]

    E --> F[PO Sent to Vendor App]
    F --> G{PO Accepted by Vendor?}

    G -->|No| H([End – PO Not Accepted])
    G -->|Yes| I[Goods Delivered to SVLL Location]

    I --> J[GRN Completed in ERP]
    J --> K[Invoice Submitted by Vendor via App]
    K --> L[Accounts Verifies and Approves Invoice]
    L --> M([Payment Released to Vendor])
```
