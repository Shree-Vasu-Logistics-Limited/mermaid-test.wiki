# BR-05 – Invoice Submission

Allows vendors to upload invoices, supporting documents, and link them with PO/JO.

---

## 1. Requirements
**Requirement ID:** BR-05  
**Objective:** Standardize invoice submission.

---

## 2. Functional Requirements

### BR-05-01 – Select PO/JO
- Search by PO/JO number  
- Show pending invoices

### BR-05-02 – Enter Invoice Details
- Invoice Number  
- Invoice Date  
- Amount  
- Tax Components  

### BR-05-03 – Upload Invoice
Allowed formats:
- PDF  
- JPG/PNG  
- Max 5 MB  

### BR-05-04 – Supporting Document Upload
- Delivery Challan  
- Material Receipt  
- E-way Bill  
- Work Completion Photos  

### BR-05-05 – Submit Invoice
System actions:
- Validate duplicates  
- Send to ERP  
- Generate App-level reference ID  
- Send vendor notification  

---

## 3. Dependencies
- ERP Purchase Bill Module  
- BR-03 / BR-04  

---

## 4. Notifications
- Invoice Submitted  
- Invoice Rejected  
- Invoice Accepted  

---

## 5. Remarks
- Duplicate invoice number auto-check from ERP  
