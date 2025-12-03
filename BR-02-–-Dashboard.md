# BR-02 – Vendor Dashboard

The Vendor Dashboard provides a consolidated view of key vendor information,
including pending actions, status summaries, document alerts, and activity insights.

---

## 1. Requirement Details
**Module:** Vendor App  
**Requirement ID:** BR-02  
**Sub-Module:** Dashboard & Quick Actions  
**Objective:** Provide a quick, organized summary of vendor activities.

---

## 2. Functional Requirements

### BR-02-01 – Dashboard Overview
- Show key widgets:
  - Pending POs
  - Pending JOs
  - Invoices Submitted
  - Payments Released
  - Dispute/Query Status
  - Onboarding Completion % (if BR-11 not completed)

### BR-02-02 – Quick Actions
- “Submit Invoice”
- “View PO”
- “View JO”
- “Raise Query”
- “Update Profile”

### BR-02-03 – Alerts & Notifications Panel
- Show unread notifications count
- Show high-priority alerts first

### BR-02-04 – Status Summary Section
- PO/JO Pending → count  
- Payments → Summary per month  
- Disputes → Open/Closed  

### BR-02-05 – Onboarding Incomplete Banner
If vendor onboarding incomplete:
- Sticky banner  
- Redirect to onboarding checklist  

---

## 3. Dependencies
- BR-03, BR-04, BR-05, BR-06, BR-07, BR-09  
- Notification Templates  
- ERP Sync Engine  

---

## 4. Notifications Used
- Dashboard summary notifications  
- Pending approvals  
- Payment updates  

---

## 5. Remarks
- Dashboard auto-refresh every 30 seconds  
