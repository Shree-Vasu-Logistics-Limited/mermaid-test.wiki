# BR-11 – Vendor Onboarding

Below are three visual representations of the Vendor Onboarding process,
designed for Management, Operations, and Developers:

1. High-Level Flowchart (Management View)
2. Onboarding Journey Map (Business View)
3. UX Screen Flow (Developer/UI View)


## A. High-Level Onboarding Flow (Visual)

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
