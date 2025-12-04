```mermaid

flowchart TD

    %% Smooth PO Flow – Standard Shapes

    A([Start: Indent Approved]) --> B[RFQ Sent to Approved Vendors]
    B --> C[Vendor Submits Quote]
    C --> D{System Identifies L1 Vendor?}
    D -->|Yes| E[Procurement Reviews & Confirms L1]
    
    %% (Smooth path assumes L1 is accepted without changes)
    E --> F[ERP Auto-Generates PO]
    F --> G[PO Pushed to Vendor App]
    G --> H[Vendor Accepts / Acknowledges PO]
    H --> I[Goods / Service Delivered]
    I --> J[GRN Done in ERP]
    J --> K[Vendor Submits Invoice]
    K --> L[Accounts Verifies & Approves Invoice]
    L --> M[Payment Released to Vendor]
    M --> N([End: PO Cycle Complete])
```