# ERP Overview – Procurement & Vendor Management

The Procurement & Vendor Management module inside ERP defines the core backend engine that drives the Vendor App and all purchasing operations across the organization. This system covers the complete procurement lifecycle starting from requisition creation to final vendor payment.

This module acts as the *Single Source of Truth* for:
- Vendor Master  
- Indents (Internal Purchase Requests)  
- RFQ Distribution  
- PO/JO Creation  
- GRN  
- Invoice Entry  
- Payment Processing  

The Vendor App interacts with ERP at multiple stages, but ERP remains the final authority for all approvals, budgets, financial data, and audit trails.

---

## 🔷 1. Procurement Lifecycle (High-Level)
The ERP procurement cycle includes the following steps:

1. **Requisition Intake**
   - From FMS (Google Sheet) OR  
   - Direct Indent creation in ERP  

2. **Indent Validation & Approval**
   - Category selection  
   - Approval routing  
   - Validations  
   - Audit trails  

3. **RFQ Creation & Distribution**
   - Vendor shortlisting  
   - Sending RFQ to App Vendors / Web-Link Vendors  
   - Collecting quotes  

4. **L1 Selection & Negotiation**
   - Comparison sheet  
   - Manual/Optional negotiation  
   - Final approval  

5. **PO/JO Creation**
   - Auto-PO based on L1  
   - Optional manual approval  
   - Vendor App receives PO/JO  

6. **Goods Receipt Note (GRN)**
   - Physical receipt  
   - ERP GRN entry  
   - Vendor App notifies vendor  

7. **Invoice Entry (Purchase Bill Entry)**
   - Vendor submits invoice via App  
   - ERP operator validates & records  

8. **Accounts Verification**
   - Finance checks TDS/GST/amounts  
   - Approves or rejects  

9. **Payment Release**
   - ERP triggers payment  
   - Vendor app shows payment status  

---

## 🔷 2. What ERP Controls (Backend Responsibilities)

ERP will handle:

- Budget checks  
- Approver matrix  
- Vendor master categorization  
- Document compliance  
- L1 selection logic  
- PO/JO numbering & versioning  
- GRN logic & stock updates  
- Invoice posting into finance  
- Payment release & ledger posting  
- Audit logging  

Vendor App is dependent on ERP for:
- PO/JO data  
- GRN status  
- Invoice verification results  
- Payment status  
- Vendor master sync  

---

## 🔷 3. Relationship Between ERP & Vendor App

| Process Step | ERP Role | Vendor App Role |
|--------------|----------|------------------|
| RFQ Creation | Creates RFQ, selects vendors | Receives RFQ (App/Web Link) |
| Quote Collection | Receives quotes | Submits quotes |
| L1 Selection | Performs comparison | Receives result |
| PO/JO Creation | Creates & pushes PO/JO | Vendor acknowledges |
| GRN | Done in ERP | Vendor notified |
| Invoice Entry | Data entry + validation | Invoice upload |
| Payment | Processed in ERP | Vendor sees status |

ERP = Brain of procurement  
Vendor App = User interface for vendor  

---

## 🔷 4. ERP Modules Covered in This Document

The ERP Procurement module will be broken down into the following BRDs:

### **ERP-BR-01 — Indent Management**
- Direct indent creation  
- Category selection  
- Approval workflow  
- Audit trail  
- RFQ triggers  

### **ERP-BR-02 — Vendor Master**
- Vendor categorization  
- Goods/Service mapping  
- Compliance document management  
- Status & activation rules  

### **ERP-BR-03 — RFQ Management**
- Create RFQ  
- Select vendors (App & Link)  
- Track submissions  
- L1 selection  

### **ERP-BR-04 — Purchase Order (PO) Management**
- PO creation  
- PO approval rules  
- Version control  
- Sync to Vendor App  

### **ERP-BR-05 — Job Order (JO) Management**
- JO creation for service vendors  
- Acceptance rules  
- Supporting documents  

### **ERP-BR-06 — GRN Management**
- Goods receipt  
- Service completion confirmation  
- ERP validations  

### **ERP-BR-07 — Invoice / Purchase Bill Entry**
- Invoice posting  
- Amount validation  
- Document checks  
- Rejection & re-upload flow  

### **ERP-BR-08 — Accounts Verification & Payment**
- TDS/GST verification  
- Payment release  
- Ledger entry  
- Sync to Vendor App  

---

## 🔷 5. Data Synchronization Map

ERP sends:
- Vendor Codes  
- PO/JO details  
- GRN result  
- Payment status  

Vendor App sends:
- Quotes  
- PO/JO acceptance  
- Invoices  
- Profile updates  
- Disputes  

---

## 🔷 6. Governance & Controls in ERP

ERP ensures:
- Audit trails  
- Double validation  
- Financial discipline  
- Role-based access  
- Prevention of unauthorized purchases  
- Traceability of every action  

---

## 🔷 7. Why This Document Exists

This ERP Overview ensures:
- Vendor App and ERP remain aligned  
- Developers understand backend dependencies  
- Business teams know where each process lives  
- No future confusion on responsibilities  
- Clear mapping for Interfaces & API integration  

---

## 🔵 **Next Steps**
Proceed to:

1. **ERP-BR-01 — Indent Management (BRD)**  
2. **ERP-BR-02 — Vendor Master (BRD)**  
3. **ERP-BR-03 — RFQ Management (BRD)**  

