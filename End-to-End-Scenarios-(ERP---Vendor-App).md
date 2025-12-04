## 📌 End-to-End Scenarios (ERP + Vendor App)

Process Journeys Across Both Systems

The Vendor App and ERP do not work as isolated systems. In real operations, every purchase cycle—from raising a requirement to final payment—involves multiple handshakes between:

ERP Procurement Modules (Indent, RFQ, PO, JO, GRN, Invoice, Payment)
Vendor App Modules (Onboarding, PO/JO, Invoice Submission, Queries, Profile, Notifications)
To understand how the entire ecosystem works, we have defined a set of End-to-End Scenarios that represent real operational journeys.
Each scenario captures:

The business trigger
How data and actions move between ERP ↔ Vendor App
All possible smooth paths and risk paths
Decision points, exceptions, rejections, rework
What the vendor experiences and what internal teams perform

These flows help in:

Understanding actual ground-level operations
Visualizing how the App and ERP integrate
Identifying bottlenecks, manual touchpoints, and automation opportunities
Demonstrating to management how the proposed system improves efficiency
Ensuring developers have a clear sequential blueprint of each journey

Scenarios Included

The following scenarios cover all major business cases for SVLL procurement:


  - [S1 – Vendor Onboarding → First PO](./S1-Vendor-Onboarding-to-First-PO)
  - [S2 – Standard Goods PO (Smooth Journey)](./S2-Standard-Goods-PO-Smooth)
  - [S3 – Standard Services JO (Smooth Journey)](./S3-Standard-Services-JO-Smooth)
  - [S4 – RFQ + PO Full Risk Journey](./S4-RFQ-and-PO-Full-Risk)
  - [S5 – GRN Mismatch & Damage Dispute](./S5-GRN-Mismatch-Dispute)
  - [S6 – Invoice Mismatch / Compliance Hold](./S6-Invoice-Mismatch-Compliance-Hold)
  - [S7 – Payment Delay & Escalation](./S7-Payment-Delay-Escalation)
  - [S8 – Vendor Profile Change Mid-Cycle](./S8-Vendor-Profile-Change)
  - [S9 – Ad-Hoc / Emergency Purchase](./S9-Adhoc-Emergency-Purchase)
  - [S10 – System / App Failure Fallback](./S10-System-or-App-Failure)

Each scenario resides as its own page with a Mermaid flowchart, explaining both:

ERP lane (internal operations)
Vendor App lane (vendor-facing actions)

in a single integrated diagram.