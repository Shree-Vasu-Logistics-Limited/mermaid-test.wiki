# ERP-FR-07 — Purchase Invoice / Bill Entry

## 1. Overview
System records vendor invoices linked to PO/JO/GRN.

---

## 2. Functional Requirements

### **FR-01 – Invoice Entry**
Fields:
- Vendor  
- PO/JO/GRN link  
- Amount  
- Tax  
- Attachments  

---

### **FR-02 – Duplicate Invoice Check**
Vendor + Invoice No + Date → must be unique.

---

### **FR-03 – Variance Check**
Checks mismatch between:
- Invoice vs PO  
- Invoice vs GRN  

Supports tolerance rules.

---

### **FR-04 – Invoice Rejection**
Reasons:
- Wrong amount  
- Missing documents  
- Incorrect vendor  

---

### **FR-05 – Invoice Approval**
Workflow:
User → MDO → Accounts

---

### **FR-06 – Invoice Audit Trail**
Full visibility of:
- Entry  
- Approvals  
- Rejections  

---

End of document.
