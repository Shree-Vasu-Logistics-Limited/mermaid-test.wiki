# ERP-FR-08 — Payment Processing

## 1. Overview
Manages vendor payment lifecycle from invoice approval to payout.

---

## 2. Functional Requirements

### **FR-01 – Payment Due List**
System shows:
- Pending invoices  
- Due date  
- Vendor priority  
- Risk flags  

---

### **FR-02 – Payment Batch Creation**
Generate batch based on:
- Due date  
- Vendor type  
- Total outstanding  

---

### **FR-03 – Bank File Generation**
Auto-generate NEFT/RTGS bank upload file.

---

### **FR-04 – Payment Posting**
After bank confirmation:
- Mark invoice as paid  
- Update Vendor App payment status  

---

### **FR-05 – Deduction Handling**
TDS, shortage, penalties auto-calculated.

---

### **FR-06 – Payment Audit Trail**
Tracks full cycle:
- Batch  
- Bank file  
- Posting  
- Vendor notification  

---

End of document.
