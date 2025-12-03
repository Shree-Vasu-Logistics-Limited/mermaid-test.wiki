# ERP-FR-04 — Purchase Order (PO) Management

## 1. Overview
PO module automates PO creation from L1 vendor, approval and release.

---

## 2. Functional Requirements

### **FR-01 – Auto PO Creation**
Triggered immediately after L1 finalization.

Fields auto-filled:
- Vendor Code
- Items
- Qty
- L1 price  
- Taxes  
- Delivery schedule  

---

### **FR-02 – PO Review (MDO/Procurement)**
Users may:
- Edit limited fields  
- Add special terms  
- Upload manual approval copy (optional)  

---

### **FR-03 – PO Approval (If Required)**
Approval needed only if:
- PO exceeds budget threshold  
- Vendor flagged as “high-risk”  
- Exceptions added  

---

### **FR-04 – PO Release**
Vendor receives:
- App notification  
- PDF copy  
- Email copy  

Vendor must **Accept / Reject / Seek Clarification**.

---

### **FR-05 – PO Cancellation**
Allowed only if:
- Vendor hasn’t accepted  
- No GRN created  

---

### **FR-06 – PO Audit Trail**
Everything tracked:
- PO creation  
- Changes  
- Approvals  
- Release  
- Cancellation  

---

End of document.
