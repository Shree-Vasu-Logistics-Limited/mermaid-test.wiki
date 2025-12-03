# BR-03 – PO View & Acknowledgement

Allows vendors to view Purchase Orders issued from ERP, acknowledge receipt,
download PDF, and raise queries.

---

## 1. Requirements
**Module:** Vendor App  
**Requirement ID:** BR-03  
**Objective:** Provide PO visibility and confirmation.

---

## 2. Functional Requirements

### BR-03-01 – PO List View
- Filters:
  - Pending
  - Acknowledged
  - Completed
  - Cancelled

### BR-03-02 – PO Details Screen
- PO Number
- Client
- Date
- Material/Service Description
- Quantity/Rate
- Taxes
- Terms & Conditions

### BR-03-03 – Acknowledge PO
**User Actions**
- Click “Acknowledge”

**System Actions**
- Record timestamp
- Sync with ERP
- Send confirmation notification

### BR-03-04 – Download PO Copy
- PDF download  
- Auto-cache copy  

### BR-03-05 – Raise PO Query
- Attach screenshot/file
- Auto-link with BR-07

---

## 3. Dependencies
- ERP PO Master  
- BR-07 Query Module  

---

## 4. Notifications Used
- PO Assigned  
- PO Acknowledged  

---

## 5. Remarks
- Vendors cannot edit PO  
