# ERP-FR-02 — Vendor Master (Functional Requirement Document)

## 1. Overview
Vendor Master ensures a clean, structured vendor database with correct classification, documents, and compliance records.

---

## 2. Functional Requirements

### **FR-01 – Vendor Category Mapping**
Each vendor MUST be mapped to:
- Vendor Type (Goods / Service / Transport / Professional / Ad-hoc)
- Sub-category (Electrical, Civil, Security, IT, etc.)

Used for:
- RFQ vendor suggestions  
- PO/JO creation validation  

---

### **FR-02 – Unified Vendor Profile**
Fields:
- Basic Info  
- Contact Details  
- GST / PAN  
- Bank Details  
- Compliance Docs  
- Service Categories  
- Locations Served  

---

### **FR-03 – Compliance Document Tracking**
Supported Documents:
PF, ESIC, PASARA, PT, MSME, ISO, Insurance, etc.

System checks:
- Mandatory per vendor type
- Expiry date alerts
- Missing documents

---

### **FR-04 – Vendor Code Creation**
ERP auto-generates vendor code after:
- All mandatory documents uploaded
- Verified by Accounts/Procurement

---

### **FR-05 – Vendor Code Sync**
Real-time sync with:
- Vendor App  
- Payment Modules  
- RFQ/PO modules  

---

### **FR-06 – Vendor Deactivation / Blacklist**
Rules:
- Misconduct / performance issues  
- Auto-disable from RFQ/PO  
- History log maintained  

---

### **FR-07 – Vendor Re-Activation**
Allowed only with senior approval.  
Audit required.

---

### **FR-08 – Vendor Audit Trail**
Track all changes to vendor profile:
- Bank updates  
- GST changes  
- Document uploads  
- Activation/Deactivation  

---

End of document.
