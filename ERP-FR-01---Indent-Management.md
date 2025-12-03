# ERP-FR-01 — Indent Management (Functional Requirement Document)

## 1. Overview
Indent module allows departments & MDO team to create, validate, approve, and manage requirement requests (material/service).  
It supports both:
- FMS → Indent conversion  
- Direct Indent creation from ERP

---

## 2. Functional Requirements

### **FR-01 – FMS Requisition Intake**
The system allows importing FMS-approved requisitions into ERP as Indents.

**Details:**
- Validate mandatory fields (Item, Qty, Location, Justification)
- Auto-assign Indent Number
- Duplicate request check  
- Link back to FMS Request ID

---

### **FR-02 – Direct Indent Creation**
User manually creates Indent within ERP.

**Fields:**  
Indent Type, Category, Items, Qty, Location, Priority, Reason.

**Validations:**  
Mandatory fields, numeric checks, file attachment rules.

---

### **FR-03 – Indent Category Selection**
User must select **Vendor Type Category** to ensure correct RFQ vendor suggestions later.

**Categories:** Goods / Service / Transport / Professional / One-time Vendor.

---

### **FR-04 – Indent Validation**
System validates:
- Item Master availability  
- Unit of measure  
- Approval matrix mapping  
- Cross-location duplication  
- Budget availability  

---

### **FR-05 – Indent Approval Workflow**
Role-based workflow.

**Stages:**  
Initiator → Dept Head → MDO → Procurement → Final Approver

**Features:**  
- Approve / Reject / Send Back / Comment  
- Auto-timestamps  
- SLA tracking  
- Email / App notifications  

---

### **FR-06 – Indent Modification**
Allowed **only before approval**.

Modification Rules:
- Track changes  
- Version control (v1, v2, v3…)  
- Capture “Modified By” & “Modified Reason”

---

### **FR-07 – Indent Rejection / Hold / Release**
Approvers may:
- Reject (mandatory reason)  
- Put on Hold  
- Release from Hold  

---

### **FR-08 – Indent Cancellation**
Allowed only if:
- No RFQ created  
- No approval in progress  

Audit log required.

---

### **FR-09 – Indent Audit Trail**
Track full lifecycle:
- Created  
- Modified  
- Approved  
- Rejected  
- Converted to RFQ  

---

### **FR-10 – Indent → RFQ Trigger**
System auto-enables RFQ creation after approval.

Conditions:
- Vendor Type Category must be selected  
- Indent cannot be edited post-trigger

---

### **FR-11 – Indent Notifications**
Notifications for:
- Creation  
- Approval  
- Rejection  
- Hold  
- Release  
- RFQ Triggered  

---

End of document.
