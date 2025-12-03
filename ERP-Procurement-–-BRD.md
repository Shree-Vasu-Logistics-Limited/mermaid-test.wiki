# ERP Procurement – BRD (Business Requirements Document)

This section defines the complete Business Requirements for the **Procurement & Vendor Management** module inside ERP.  
It covers the end-to-end purchase lifecycle and forms the foundation for Vendor App integration.

---

## 📌 Purpose of This BRD
The objective of this BRD is to clearly document:

- What the ERP Procurement module must do
- How each process should function
- What business rules must be enforced
- What data must flow to/from Vendor App
- What must be prevented through validations & controls
- What the expected outcomes are from each module

This BRD ensures alignment between:
- **Business Team (MDO, Purchase, Operations, Accounts)**
- **ERP Team**
- **Vendor App Development Team**
- **Management**

---

# 🔷 ERP Procurement Modules Covered in BRD

The ERP Procurement BRD consists of 8 major modules:

### **ERP-BR-01 — Indent Management**
Deals with:
- Requisition intake (FMS & Direct)
- Indent creation
- Category selection
- Approval workflow
- Modifications, rejections, cancellations
- RFQ triggers

👉 *Open BRD:*  
**[ERP-BR-01 — Indent Management](ERP-BR-01---Indent-Management)**

---

### **ERP-BR-02 — Vendor Master**
Deals with:
- Vendor categorization (Goods / Services / Transport / Ad-hoc / Professional)
- Industry/service mapping
- Document compliance
- Activation/deactivation
- Sync to Vendor App

👉 *Open BRD:*  
**[ERP-BR-02 — Vendor Master](ERP-BR-02---Vendor-Master)**

---

### **ERP-BR-03 — RFQ Management**
Deals with:
- RFQ creation inside ERP
- Vendor selection (App vendors + web-link vendors)
- Sending RFQs to Vendor App
- Quote collection tracking
- L1 evaluation & approval
- Negotiation rules

👉 *Open BRD:*  
**[ERP-BR-03 — RFQ Management](ERP-BR-03---RFQ-Management)**

---

### **ERP-BR-04 — Purchase Order (PO) Management**
Deals with:
- PO creation & numbering
- Auto-PO from L1 (if configured)
- PO modification rules
- PO rejection logic
- Sync to Vendor App
- Compliance checks (GST, Vendor Code, Category)

👉 *Open BRD:*  
**[ERP-BR-04 — PO Management](ERP-BR-04---PO-Management)**

---

### **ERP-BR-05 — Job Order (JO) Management**
Deals with:
- JO creation for service vendors
- Work scope definition
- JO acceptance workflow
- Job completion linking with GRN

👉 *Open BRD:*  
**[ERP-BR-05 — JO Management](ERP-BR-05---JO-Management)**

---

### **ERP-BR-06 — GRN (Goods Receipt Note)**
Deals with:
- Material receipt at gate
- GRN entry
- Quantity/quality mismatch logic
- Linking to PO
- Vendor notification (via Vendor App)

👉 *Open BRD:*  
**[ERP-BR-06 — GRN](ERP-BR-06---GRN)**

---

### **ERP-BR-07 — Purchase Bill / Invoice Entry**
Deals with:
- Invoice entry by MDO/Accounts
- Validations (PO, JO, GRN, GST, TDS)
- Invoice rejection reasons
- Vendor re-upload flow (via Vendor App)

👉 *Open BRD:*  
**[ERP-BR-07 — Invoice Entry](ERP-BR-07---Invoice-Entry)**

---

### **ERP-BR-08 — Payment Processing**
Deals with:
- Payment approval workflow
- Ledger posting
- Vendor-wise outstanding
- Sync to Vendor App (payment status)

👉 *Open BRD:*  
**[ERP-BR-08 — Payment Management](ERP-BR-08---Payment-Management)**

---

# 🔷 Additional BRD-Level Elements Included

Each module BRD includes:
- Business Need  
- Problem Statement  
- Actors & Responsibilities  
- Preconditions  
- Postconditions  
- Standard Flow  
- Exception Flow  
- Dependencies  
- Constraints  
- Out-of-Scope items  
- Business Rules  
- Expected Outcomes  

---

# 🔷 Visual Summary (Mermaid Diagram)

```mermaid
flowchart LR
    A[Requisition Intake] --> B[Indent Creation & Approval]
    B --> C[RFQ Creation]
    C --> D[Vendor Quotes Received]
    D --> E[L1 Selection & Approval]
    E --> F[PO/JO Creation]
    F --> G[GRN / Job Completion]
    G --> H[Invoice Entry & Validation]
    H --> I[Accounts Verification]
    I --> J[Payment Release]
    J --> K[Sync Payment Status to Vendor App]
