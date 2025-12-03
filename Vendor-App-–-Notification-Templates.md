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
