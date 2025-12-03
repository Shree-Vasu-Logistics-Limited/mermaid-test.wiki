# BR-01 – Login & Access Control

The Login & Access Control module manages secure authentication for all vendors.  
It supports multiple login methods based on vendor onboarding status and enforces  
session security, permission control, and ERP-based account restrictions.

---

## 1. Requirement Details

**Requirement ID:** BR-01  
**Module:** Vendor App  
**Sub-Module:** Login, Authentication, Access Rules  
**Objective:** To ensure secure vendor login and granular access control based on onboarding status.

---

## 2. Functional Requirements

### **BR-01-01 – Login Screen**
- Display login options:  
  - “Login via Mobile Number (OTP)”  
  - “Login using Vendor Code”  
  - “Login using Link”  
  - “Forgot Password”  
  - “Forgot Vendor Code”
- Show last update message from server (maintenance, downtime, alerts)

---

### **BR-01-02 – Mobile Number Login (OTP)**
**User Actions**
- Enter mobile number  
- Request OTP  
- Submit OTP

**System Actions**
- Validate mobile number format  
- Generate OTP (server-side)  
- Send via SMS + WhatsApp  
- Allow retry after 60 seconds  
- Maximum 3 OTP attempts  
- Post-login: check vendor status  
  - Not Onboarded → redirect to BR-11 flow  
  - In Progress → show “Onboarding Status” screen  
  - Approved → allow dashboard access

**Validations**
- 10-digit mobile only  
- OTP must match server value  
- Expiry: 5 minutes  

---

### **BR-01-03 – Vendor Code Login**
**User Actions**
- Enter Vendor Code  
- Enter Mobile Number  
- Request OTP  
- Login

**System Actions**
- Verify Vendor Code from ERP  
- Validate linked mobile number  
- Send OTP  
- Allow login only if vendor status = Approved  

**Validations**
- Vendor Code format (ERP rules)  
- Mobile number match with ERP master

---

### **BR-01-04 – Link-Based Login**
Used when vendor receives onboarding link or RFQ link.

**System Actions**
- Auto-read vendor mobile → request OTP  
- Authenticate with mobile OTP  
- Restrict access to onboarding only  
- Vendor cannot access invoices/PO/JO in this mode  

---

### **BR-01-05 – Forgot Password**
**User Actions**
- Enter Vendor Code + Mobile  
- Trigger reset

**System Actions**
- Validate ERP vendor record  
- Send reset link (SMS/Email/WhatsApp)  
- Auto-expiry in 15 minutes  
- Force new password rules (min 8 chars)

---

### **BR-01-06 – Forgot Vendor Code**
**User Actions**
- Enter mobile number  
- Request retrieval

**System Actions**
- Search ERP Vendor Master  
- If multiple vendors linked → ask to “Select Company”  
- Send Vendor Code via SMS/WhatsApp/Email  

---

### **BR-01-07 – Change Password**
**User Actions**
- Enter old password  
- Enter new password  
- Confirm password  

**Validations**
- Minimum 8 chars  
- At least 1 number  
- Must be different from last password

---

### **BR-01-08 – Session Management**
- Auto logout after 15 mins idle  
- Logout on app close  
- No “Keep me logged in”  
- On reopen: OTP-based re-authentication  

---

### **BR-01-09 – Account Lock / Suspension Handling**
**Triggers**
- 3 failed OTP attempts  
- ERP flag: Vendor Suspended

**System Behavior**
- Show message: “Your account is locked. Contact SVLL Support.”  
- No login possible  
- Unlock only through ERP

---

### **BR-01-10 – Permission Control (Limited → Full Access)**
**Before Vendor Code Activation**
- Only OTP Login allowed  
- Limited access:
  - Cannot upload documents  
  - Cannot submit invoices  
  - Cannot raise disputes  
  - Can only view onboarding status  

**After Vendor Code Activation**
- System prompts for mandatory permissions:
  - Camera  
  - Storage/Gallery  
  - File Upload  
- Grants full access to all modules

---

## 3. Dependencies
- ERP Vendor Master  
- OTP Gateway (SMS/WhatsApp)  
- Device Permission Manager  
- Notification Engine  
- API Layer for authentication  

---

## 4. Notifications Used
- OTP Sent  
- OTP Failed  
- Login Success  
- Login Failed  
- Password Reset Sent  
- Vendor Code Sent  

---

## 5. Remarks
- Designed to minimize vendor effort while ensuring maximum security  
- Ensures correct onboarding flow without exposing core app features too early  
- Protects ERP data through status-based access rules
