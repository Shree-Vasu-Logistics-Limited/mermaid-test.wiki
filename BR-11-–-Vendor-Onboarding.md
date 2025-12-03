# BR-11 – Vendor Onboarding

Below are three visual representations of the Vendor Onboarding process,
designed for Management, Operations, and Developers:

1. High-Level Flowchart (Management View)
2. Onboarding Journey Map (Business View)
3. UX Screen Flow (Developer/UI View)

These visuals appear before the detailed FRD section.


```mermaid
flowchart TD

A[Signup Link / App Signup] --> B[Enter Mobile Number]
B --> C[OTP Verification]
C --> D[Limited Access Enabled]

D --> E[Basic Details]
E --> F[PAN Upload]
F --> G[GST Upload]
G --> H[Additional KYC]
H --> I[Bank Details]

I --> J[Service Category Selection]
J --> K[Auto-Validation]

K --> L[Final Submission]
L --> M[Request ID Generated]

M --> N[ERP/Accounts Verification]
N --> O[Resubmission if Required]

O --> P[Vendor Code Generation]
P --> Q[Vendor Code Sync]

Q --> R[Activation Notification]
R --> S[Login Activated]

  
## B. Vendor Onboarding Journey Map (Business Perspective)

| Stage | User Action | System Action | Output | Access Level |
|-------|-------------|----------------|--------|---------------|
| **1. Entry Stage** | Click signup link / SIGN UP button | Validate link | Signup screen | Limited |
| **2. Mobile Verification** | Enter mobile number | Send OTP via SMS/WhatsApp | OTP screen | Limited |
| **3. Authentication** | Enter OTP | Verify OTP + create session | Logged in | Limited |
| **4. Basic Information** | Enter name, business details | Save draft | Draft saved | Limited |
| **5. PAN Upload** | Enter PAN + upload document | OCR + PAN validation | PAN accepted/rejected | Limited |
| **6. GST Upload** | Enter GST + upload certificate | Validate GSTIN | GST accepted/rejected | Limited |
| **7. KYC Documents** | Upload required KYC documents | Verify format/size | Stored in system | Limited |
| **8. Bank Details** | Enter bank + upload cheque | Validate IFSC | Bank accepted | Limited |
| **9. Service Category** | Select service category | Auto-map required documents | Category saved | Limited |
| **10. Review & Submit** | Confirm all data | Freeze submission | Request ID created | Limited |
| **11. ERP Verification** | — | ERP/MDO verifies | Approve/Reject | ERP Role |
| **12. Resubmission Loop** | Fix issues | Re-submit | Updated request | Limited |
| **13. Vendor Code Issued** | — | ERP generates vendor code | Vendor Code sent | Full Access |
| **14. Activation** | Login using Vendor Code | Permission popup | Full Access granted | Full Access |



## D. UX Screen Flow (For Developers / UI-UX Team)

```mermaid
flowchart LR
    Start((Signup)) --> Mobile[Mobile Number Entry]
    Mobile --> OTP[OTP Verification]
    OTP --> LimitedDashboard[Limited Access Dashboard]

    LimitedDashboard --> Basic[Basic Details Screen]
    Basic --> PAN[PAN Upload Screen]
    PAN --> GST[GST Upload Screen]
    GST --> KYC[Additional KYC Upload Screen]
    KYC --> Bank[Bank Details Screen]
    Bank --> Category[Service Category Selection]

    Category --> Review[Review & Final Submit Screen]
    Review --> ERPCheck[ERP Verification Screen]

    ERPCheck -->|Approved| VCode[Vendor Code Activation Screen]
    ERPCheck -->|Rejected| Corrections[Correction & Resubmission Screen]

    VCode --> Permissions[Permissions Request Screen]
    Permissions --> FullDashboard[Full Vendor Dashboard]

