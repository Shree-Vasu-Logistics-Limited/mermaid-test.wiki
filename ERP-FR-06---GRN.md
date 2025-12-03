# ERP-FR-06 — GRN (Goods Receipt Note) Management

## 1. Overview
GRN ensures material receipt validation before invoice processing.

---

## 2. Functional Requirements

### **FR-01 – GRN Creation**
Fields:
- PO reference  
- Items  
- Qty received  
- Shortage/damage  
- Challan upload  

---

### **FR-02 – Quality/Quantity Check**
System records:
- Damaged qty  
- Excess qty  
- Replacement required  

Triggers dispute module if needed.

---

### **FR-03 – GRN Approval**
Required when:
- Variance detected  
- High-value items  

---

### **FR-04 – GRN Locking**
After approval, GRN cannot be edited.

---

### **FR-05 – GRN Audit Trail**
Tracks:
- Received by  
- Checked by  
- Approved by  

---

End of document.
