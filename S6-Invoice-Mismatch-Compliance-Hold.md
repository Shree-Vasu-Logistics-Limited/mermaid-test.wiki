
## S6 – Service JO (Full-Risk Journey)

A service indent is raised, vendor quotes have issues, JO is delayed or rejected, service quality problems arise, supporting documents are incorrect, and invoice/payment is delayed until corrections are completed.


```mermaid
flowchart TD

%% --- START ---
A([Service Indent Raised]) --> B[RFQ Sent to Service Vendors]

%% --- QUOTE RISKS ---
B --> C{Vendor Responds?}
C -->|No| D([RFQ Expired - ReIssue Needed])
D --> B
C -->|Yes| E[Vendor Submits Quote]

E --> F{Quote Valid?}
F -->|Invalid Quote| G([Vendor Must Revise Quote])
G --> E
F -->|Valid Quote| H[L1 Evaluation in ERP]

%% --- APPROVAL RISKS ---
H --> I{Approved?}
I -->|Not Approved| J([Indent Rework Needed])
J --> H
I -->|Approved| K[JO Generated in ERP]

%% --- JO ACCEPTANCE RISKS ---
K --> L[JO Sent to Vendor App]
L --> M{Vendor Accepts JO?}
M -->|Rejects| N([End - New Vendor Needed])
M -->|Clarification Needed| O([Procurement Clarifies])
O --> L
M -->|Accepts| P[Vendor Starts Work]

%% --- SERVICE EXECUTION RISKS ---
P --> Q{Service Completed?}
Q -->|No| R([Rework Required])
R --> P
Q -->|Yes| S[Vendor Uploads Work Proof]

%% --- ERP VERIFICATION RISKS ---
S --> T[Service Verification in ERP]
T --> U{Verification OK?}
U -->|No| V([Proof ReUpload Needed])
V --> S
U -->|Yes| W[Vendor Submits Invoice]

%% --- INVOICE VERIFICATION RISKS ---
W --> X{Invoice Correct?}
X -->|No| Y([Invoice Rejected - Revise])
Y --> W
X -->|Yes| Z[Accounts Approves Invoice]

%% --- PAYMENT ---
Z --> AA([Payment Released])
```
