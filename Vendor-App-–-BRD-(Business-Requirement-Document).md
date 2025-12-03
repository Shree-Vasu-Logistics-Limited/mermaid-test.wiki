# **Vendor App – BRD (Business Requirement Document)**

---

## **1. Introduction**
The Vendor App enables vendors to interact digitally with SVLL for onboarding, PO/JO visibility, invoice submission, payment tracking, dispute management, and profile management.

This BRD defines the business requirements needed to streamline processes and reduce manual intervention.

---

## **2. Scope**

### **In Scope**
- Vendor mobile app (Android/iOS) + Web access  
- Vendor onboarding (self-service + link-based)  
- PO/JO visibility & acknowledgement  
- Invoice submission with document upload  
- Payment status tracking  
- Dispute/Query module  
- Vendor profile management  
- Notifications (Push/SMS/Email/WhatsApp)  
- ERP integration for masters, POs, JOs, payments  

### **Out of Scope**
- Vendor scoring  
- Rate contract automation  
- Advanced analytics dashboards  

---

## **3. Stakeholders**
| Stakeholder | Role |
|------------|------|
| Vendor | Interacts with App (invoices, PO, payments) |
| Branch/Operations | Service receipt validation |
| Accounts | Validate invoices, TDS/GST, payments |
| Purchase Team | PO/JO creation |
| MDO Team | Vendor onboarding support |
| IT/ERP | API & integrations |
| Management | Approvals |

---

## **4. Business Requirements (BR-01 to BR-11)**

### **BR-01 — Vendor Login & Access Control**
- OTP login  
- Vendor code login  
- Forgot password  
- Forgot vendor code  
- Session control  
- Account lock/unlock  

---

### **BR-02 — Vendor Dashboard**
- Summary tiles  
- Pending actions  
- Notification center  

---

### **BR-03 — Purchase Orders (PO)**
- PO list  
- PO details  
- Accept/Reject PO  
- Download PO PDF  

---

### **BR-04 — Job Orders (JO)**
- JO list  
- Scope of work  
- Accept/Reject JO  

---

### **BR-05 — Invoice Submission**
- Upload documents  
- Draft & final submission  
- PO/JO mapped invoices  
- Auto-validations  

---

### **BR-06 — Payment Status**
- Real-time tracking  
- TDS/GST view  
- Payment breakdown  
- Expected date  

---

### **BR-07 — Dispute/Query Module**
- Raise queries  
- Attachments  
- SLA tracking  
- Close query  

---

### **BR-08 — Notification Engine**
- In-App  
- Push  
- SMS  
- Email  
- WhatsApp  

---

### **BR-09 — Vendor Profile**
- Basic details  
- Statutory documents  
- Bank details  
- Update requests  

---

### **BR-10 — Help & Support**
- Help articles  
- FAQs  
- Support ticketing  
- Contact options  

---

### **BR-11 — Vendor Onboarding**
- Link-based entry  
- App signup  
- Basic details  
- PAN/GST  
- Bank details  
- Document upload  
- Submission → ERP validation → Vendor code → Activation  

---

## **5. Non-Functional Requirements**
| Category | Requirement |
|---------|-------------|
| Performance | Dashboard load < 3 seconds |
| Availability | 99% uptime |
| Security | Encryption, OAuth, API gateway |
| Audit Trail | All actions logged |
| Scalability | Up to 50,000 vendors |

---

## **6. Assumptions & Dependencies**
- ERP exposes all required APIs  
- Vendor contact details are correct  
- Users follow SLAs  
- IT infra is stable  

---

## **7. Risks & Mitigations**
| Risk | Mitigation |
|------|------------|
| Low vendor adoption | Simple UI, training |
| API failures | Retry logic |
| Wrong invoice uploads | Strong validations |
| Offline PO circulation | Policy + controls |

---

