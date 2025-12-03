# Vendor App – Main Modules

The Vendor App is structured into 10 functional modules, covering onboarding,
PO/JO visibility, invoice processing, payment tracking, dispute handling, and
vendor support.

Each module below directly maps to the Business Requirements (BR-01 to BR-10).

---

## 1. BR-01 – Vendor Login & Access Control
Functions:
- Mobile OTP Login
- Login via Link (no vendor code)
- Login with Vendor Code (post approval)
- Forgot Password / Forgot Vendor Code
- Multi-device session control
- Mobile permissions handling (Camera, Storage, Notifications)

---

## 2. BR-02 – Vendor Dashboard
Functions:
- Display action tiles (PO Pending, JO Pending, Invoices Submitted, Payments, Disputes)
- Alerts for overdue PO acknowledgement
- Quick counters & status overview
- Pending tasks + documents required

---

## 3. BR-03 – Purchase Order View & Acknowledgment
Functions:
- PO List (Open / Partially Delivered / Closed)
- PO Line Item view
- Terms & Conditions view
- PO Acknowledge / Reject (with reason)
- Download PO as PDF
- Raise clarification before accepting

---

## 4. BR-04 – Job Order (Service Orders)
Functions:
- View JO details (Scope, Rate Card, Work Order terms)
- Accept / Reject JO
- Upload work completion proof
- Raise query on incorrect JO

---

## 5. BR-05 – Invoice Submission
Functions:
- Auto-pick PO / JO for which invoice can be submitted
- Enter invoice number, date, amount
- Upload invoice PDF / image
- Upload E-way Bill (optional)
- Validation on duplicate invoices
- Draft → Submit workflow

---

## 6. BR-06 – Payment Status Tracking
Functions:
- View payment stages:
  - Invoice Received
  - Under Verification
  - Approved
  - Payment Scheduled
  - Paid
- Bank reference number display
- Expected payment date
- TDS/GST deduction summary

---

## 7. BR-07 – Dispute / Query Module
Functions:
- Raise dispute for any:
  - PO
  - JO
  - Invoice
  - Payment
- Attach supporting documents
- Track dispute status
- Chat-style message thread (optional)
- Escalation triggers to branch/MDO/Accounts

---

## 8. BR-08 – Notifications Center
Notifications through:
- Push
- In-App Alerts
- Email
- WhatsApp (optional)

Key events:
- PO assigned
- JO assigned
- Invoice rejected
- Payment released
- Dispute update
- Profile incomplete

---

## 9. BR-09 – Vendor Profile Management
Functions:
- View PAN, GST, Bank details
- Upload revised documents
- Add multiple service categories
- Edit email / mobile
- KYC resubmission workflow
- ERP-validated fields (read-only)

---

## 10. BR-10 – Help & Support
Functions:
- Raise ticket for technical issues
- FAQs
- Contact purchase/branch teams
- App usage guide
- Ticket tracking

---

## Module-to-BRD Mapping Table

| Module | Description | BRD Reference |
|--------|-------------|----------------|
| Login & Access | OTP, Code, Permissions | BR-01 |
| Dashboard | Vendor homepage | BR-02 |
| PO Management | View & Acknowledge POs | BR-03 |
| JO Management | Service Workflows | BR-04 |
| Invoice Submission | Digital invoice upload | BR-05 |
| Payment Tracking | Payment visibility | BR-06 |
| Disputes | Raise/track issues | BR-07 |
| Notifications | Alerts & updates | BR-08 |
| Profile | Vendor KYC & details | BR-09 |
| Support | Helpdesk | BR-10 |

---


## Next Steps
Continue to:
**Vendor App – FRD (Functional Requirement Document)**
for detailed screen-level requirements and system behavior.
