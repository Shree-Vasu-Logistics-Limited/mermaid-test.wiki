# BR-11 – Vendor Onboarding

Below are three visual representations of the Vendor Onboarding process,
designed for Management, Operations, and Developers:

1. High-Level Flowchart (Management View)
2. Onboarding Journey Map (Business View)
3. UX Screen Flow (Developer/UI View)

These visuals appear before the detailed FRD section.

  
### A. High-Level Onboarding Flow (Visual)

```mermaid
flowchart TD
    A[Vendor Receives Signup Link / Clicks SIGN UP Button] --> B[Enter Mobile Number]
    B --> C[OTP Verification]
    C --> D[Limited Access Mode Enabled]

    D --> E[Basic Details Entry]
    E --> F[PAN Upload]
    F --> G[GST Upload]
    G --> H[Additional KYC Documents]
    H --> I[Bank Details Entry]

    I --> J[Select Service Category]
    J --> K[System Auto-Validation (PAN/GST/IFSC)]

    K --> L[Final Submission by Vendor]
    L --> M[Request ID Generated]

    M --> N[ERP/Accounts Verification]
    N --> O{Any Issues Found?}

    O -->|Yes| P[Vendor Corrects & Re-Submits]
    P --> L

    O -->|No| Q[Vendor Code Generated]
    Q --> R[Vendor Code Synced with App]
    R --> S[Vendor App Activated]

    S --> T[Mobile Permissions Upgrade to FULL ACCESS]
