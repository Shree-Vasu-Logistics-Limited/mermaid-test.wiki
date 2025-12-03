### RFQ Notifications

| Event / Trigger | Notification ID | Channel | Type | Subject (Email) | Message Template | Variables | Sent To | Trigger Point | Remarks |
|-----------------|-----------------|---------|-------|------------------|------------------|-----------|----------|----------------|----------|
| New RFQ Released (App Vendor) | RFQ-01 | Push / In-App / Email / WhatsApp | Action Required | New RFQ Available | A new RFQ {{RFQ_No}} has been issued. Please review and quote before {{Due_Date}}. | RFQ_No, Due_Date | Vendor | When ERP releases RFQ | For registered vendors |
| New RFQ Released (Web Link Vendor) | RFQ-02 | SMS / WhatsApp / Email | Action Required | RFQ Link | You have been invited to quote for RFQ {{RFQ_No}}. Click here to submit: {{RFQ_Link}} | RFQ_No, RFQ_Link | Vendor | ERP releases RFQ | For non-registered vendors |
| RFQ Reminder – 24 hours left | RFQ-03 | Push / WhatsApp | Warning | RFQ Reminder | RFQ {{RFQ_No}} will close in 24 hours. Submit your quote before {{Due_Date}}. | RFQ_No, Due_Date | Vendor | T-24 hours | Automated |
| RFQ Last Hour Reminder | RFQ-04 | Push | Warning | RFQ Closing Soon | RFQ {{RFQ_No}} is closing soon. Submit your quote immediately. | RFQ_No | Vendor | T-1 hour | Automated |
| Quote Submission Successful | RFQ-05 | Push / Email | Info | Quote Submitted | Your quote for RFQ {{RFQ_No}} has been submitted successfully. | RFQ_No | Vendor | Quote submission | Confirmation |
| Quote Submission Failed / Missing Fields | RFQ-06 | In-App | Error | Quote Submission Failed | Your quote for RFQ {{RFQ_No}} could not be submitted. Reason: {{Error_Reason}} | RFQ_No, Error_Reason | Vendor | Submission error | Validation failures |
| Vendor Did Not Quote (RFQ Closed) | RFQ-07 | Email / WhatsApp | Info | RFQ Closed | RFQ {{RFQ_No}} is now closed. You did not submit a quote for this RFQ. | RFQ_No | Vendor | RFQ expiry | Optional |
| L1 Result (Vendor Selected as L1) | RFQ-08 | Push / Email | Info | L1 Awarded | You have been selected as L1 vendor for RFQ {{RFQ_No}}. PO will be issued shortly. | RFQ_No | Vendor | After MDO approval | Important |
| Vendor Not Selected (L1 not awarded) | RFQ-09 | Email | Info | RFQ Result | RFQ {{RFQ_No}} has been awarded to another vendor. Thank you for participating. | RFQ_No | Vendor | After L1 award | Optional |

### Login & Access Notifications (BR-01)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger Point | Remarks |
|-------|-----|---------|------|----------|----------|-----------|----------|----------------|----------|
| Successful Login | LG-01 | In-App | Info | Login Successful | You have logged in successfully. | — | Vendor | On login | — |
| Failed Login Attempt | LG-02 | Push | Warning | Login Failed | Incorrect password or vendor code. | — | Vendor | On failure | After 3 attempts → lock |
| Account Locked | LG-03 | Email / SMS | Warning | Account Locked | Your account is locked due to multiple failed attempts. | — | Vendor | After 3 failed attempts | Reset required |
| Password Reset OTP | LG-04 | SMS / Email | Action | OTP for Reset | Your OTP is {{OTP}}. Valid for 10 minutes. | OTP | Vendor | Forgot password | Mandatory |
| Vendor Code Recovery | LG-05 | Email | Info | Vendor Code | Your vendor code is {{Vendor_Code}}. | Vendor_Code | Vendor | On request | — |
| New Device Login | LG-06 | Email / WhatsApp | Alert | New Device Login | Your vendor account logged in from a new device. | Device_Info | Vendor | On new device | Security |

### Dashboard Notifications (BR-02)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger | Remarks |
|-------|-----|---------|------|----------|----------|-----------|----------|----------|----------|
| New Pending PO | DB-01 | In-App | Info | New PO | You have a new Purchase Order pending action. | PO_No | Vendor | PO push | — |
| New Pending JO | DB-02 | In-App | Info | New JO | You have a new Job Order pending acknowledgement. | JO_No | Vendor | JO push | — |
| Invoice Pending Action | DB-03 | In-App | Action | Invoice Pending | You have invoices pending submission. | Count | Vendor | Daily scan | Optional |
| Payment Updates | DB-04 | In-App | Info | Payment Update | Your recent payments have been updated. | — | Vendor | Payment change | Summary |

### Purchase Order Notifications (BR-03)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger | Remarks |
|-------|-----|---------|------|----------|----------|-----------|----------|----------|----------|
| PO Released | PO-01 | Push / Email | Action | New PO | A new PO {{PO_No}} has been issued. | PO_No | Vendor | ERP PO creation | Critical |
| PO Acknowledgement Pending | PO-02 | Push | Warning | Acknowledge PO | Please acknowledge PO {{PO_No}}. | PO_No | Vendor | After PO release | Mandatory |
| PO Acknowledged | PO-03 | Email / In-App | Info | PO Acknowledged | You acknowledged PO {{PO_No}}. | PO_No | Vendor | On acknowledgement | — |
| PO Not Acknowledged (Reminder) | PO-04 | Push / WhatsApp | Warning | PO Reminder | PO {{PO_No}} pending acknowledgement. | PO_No | Vendor | T+24 hrs | Auto |
| PO Cancelled | PO-05 | Email | Warning | PO Cancelled | PO {{PO_No}} has been cancelled. | PO_No | Vendor | Cancellation | — |
| PO Amendment | PO-06 | Email | Info | PO Updated | PO {{PO_No}} has been updated. | PO_No | Vendor | Amended | Version control |

### Job Order Notifications (BR-04)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger | Remarks |
|-------|------|---------|------|----------|----------|-----------|----------|----------|----------|
| JO Released | JO-01 | Push / Email | Action | New JO | A new JO {{JO_No}} is assigned. | JO_No | Vendor | ERP JO creation | Service vendors |
| JO Acknowledgement Pending | JO-02 | Push | Warning | Acknowledge JO | Please acknowledge JO {{JO_No}}. | JO_No | Vendor | After release | Mandatory |
| JO Acknowledged | JO-03 | In-App | Info | JO Acknowledged | You acknowledged JO {{JO_No}}. | JO_No | Vendor | On Ack | — |
| Work Completion Request | JO-04 | In-App | Action | Upload Work Proof | Upload completion proof for JO {{JO_No}}. | JO_No | Vendor | Task completed | — |
| JO Closure | JO-05 | Email | Info | JO Closed | Job Order {{JO_No}} is closed. | JO_No | Vendor | After approval | — |

### Invoice Submission Notifications (BR-05)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger | Remarks |
|--------|-------|---------|------|----------|----------|-----------|----------|----------|----------|
| Invoice Submitted | INV-01 | Push / Email | Info | Invoice Submitted | Invoice {{Inv_No}} submitted for PO {{PO_No}}. | Inv_No, PO_No | Vendor | Submission | — |
| Invoice Pending Submission | INV-02 | In-App | Action | Submit Invoice | Invoice pending for PO {{PO_No}}. | PO_No | Vendor | After GRN | Reminder |
| Invoice Rejected | INV-03 | Email / Push | Error | Invoice Rejected | Invoice {{Inv_No}} rejected. Reason: {{Reason}} | Inv_No, Reason | Vendor | Validation failure | Must resubmit |
| Invoice Approved | INV-04 | Email | Info | Invoice Approved | Invoice {{Inv_No}} approved for payment. | Inv_No | Vendor | Approval | — |

### Payment Status Notifications (BR-06)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger | Remarks |
|--------|-------|---------|------|----------|----------|-----------|----------|----------|----------|
| Payment Initiated | PAY-01 | Email / In-App | Info | Payment Processing | Payment for invoice {{Inv_No}} is being processed. | Inv_No | Vendor | After accounts | — |
| Payment Released | PAY-02 | Email / Push | Info | Payment Released | Payment for {{Inv_No}} of amount {{Amount}} released. | Inv_No, Amount | Vendor | Release | Critical |
| Payment Delayed | PAY-03 | Email | Warning | Payment Delay | Payment for {{Inv_No}} is delayed. | Inv_No | Vendor | Exception | Optional |

### Dispute & Query Notifications (BR-07)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger | Remarks |
|--------|-------|---------|------|----------|----------|-----------|----------|----------|----------|
| Dispute Raised | DSP-01 | In-App | Info | Dispute Raised | Your dispute {{Ticket_No}} has been registered. | Ticket_No | Vendor | Dispute creation | — |
| Dispute Updated | DSP-02 | Email / Push | Info | Dispute Update | Your dispute {{Ticket_No}} has been updated. | Ticket_No | Vendor | Status Update | — |
| Dispute Resolved | DSP-03 | Email | Info | Dispute Resolved | Your dispute {{Ticket_No}} is resolved. | Ticket_No | Vendor | Resolution | — |

### Vendor Profile Notifications (BR-09)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger | Remarks |
|--------|-------|---------|------|----------|----------|-----------|----------|----------|----------|
| Profile Updated | VP-01 | In-App | Info | Profile Updated | Your profile details were updated. | — | Vendor | Update | — |
| KYC Expiry Reminder | VP-02 | Email / Push | Warning | Document Expiry | Your {{Doc_Type}} will expire on {{Expiry_Date}}. | Doc_Type, Expiry_Date | Vendor | 30/15/3 days | Auto |
| Bank Change Request Approved | VP-03 | Email | Info | Bank Change Approved | Your bank update request is approved. | — | Vendor | Approval | — |
| Bank Change Rejected | VP-04 | Email | Error | Bank Change Rejected | Your bank update request was rejected. Reason: {{Reason}} | Reason | Vendor | Rejection | — |


### Help & Support Notifications (BR-10)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger | Remarks |
|--------|-------|---------|------|----------|----------|-----------|----------|----------|----------|
| Support Ticket Created | HS-01 | Email / In-App | Info | Support Ticket | Ticket {{Ticket_No}} created. Team will respond shortly. | Ticket_No | Vendor | Ticket creation | — |
| Support Ticket Updated | HS-02 | Email / Push | Info | Ticket Update | Ticket {{Ticket_No}} updated: {{Status}}. | Ticket_No, Status | Vendor | Updates | — |
| Ticket Resolved | HS-03 | Email | Info | Ticket Resolved | Ticket {{Ticket_No}} resolved. | Ticket_No | Vendor | Resolution | — |

### Generic In-App Notifications (BR-08)

| Event | ID | Channel | Type | Subject | Message | Variables | Sent To | Trigger | Remarks |
|--------|-------|---------|------|----------|----------|-----------|----------|----------|----------|
| New Announcement | NC-01 | In-App | Info | Announcement | {{Message}} | Message | Vendor | Admin Push | — |
| App Update Required | NC-02 | Push | Warning | Update App | A new version of the app is available. | — | Vendor | Version check | — |
| Reminder: Pending Tasks | NC-03 | In-App | Action | Pending Tasks | You have pending tasks to complete. | Count | Vendor | Daily scan | — |
