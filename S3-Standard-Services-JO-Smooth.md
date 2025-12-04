## S3 – Standard Services JO (Smooth Journey)
Service indent is approved, JO is created and sent to vendor, vendor completes work, submits proof, ERP verifies service completion, invoice is approved, and payment is released.

```mermaid
flowchart TD

    A([Service Indent Approved]) --> B[RFQ Sent to Service Vendors]
    B --> C[Vendor Submits Service Quote]
    C --> D[L1 Evaluation in ERP]
    D --> E[Job Order (JO) Generated]

    E --> F[JO Sent to Vendor App]
    F --> G{JO Accepted by Vendor?}

    G -->|No| H([End – JO Not Accepted])
    G -->|Yes| I[Service Work Completed]

    I --> J[Vendor Uploads Work Proof in App]
    J --> K[Service Verification in ERP]
    K --> L[Invoice Submitted by Vendor]
    L --> M[Accounts Verifies & Approves Invoice]
    M --> N([Payment Released])
```
