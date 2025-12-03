# VA-SF-01 – Smooth Journey (RFQ to Payment – Happy Path)

This journey describes an ideal case where:
- RFQ is sent to 3 vendors
- 2 vendors quote (App + Web link)
- 1 vendor becomes L1
- PO is auto-generated post L1 approval
- Vendor acknowledges PO
- Material is delivered
- GRN is done
- Invoice is submitted via app
- Payment is processed without any rejection or dispute

---

## 1. Executive Story

SVLL sends an RFQ to three vendors.  
Two vendors respond with quotes — one via the Vendor App, one via a Web Link.  
MDO reviews the quotes and selects L1.  
Once L1 is approved by Procurement, the ERP automatically generates the Purchase Order and pushes it to the Vendor App.

The vendor acknowledges the PO, dispatches the material, and the branch receives it physically.  
SVLL performs a GRN in ERP, at which point the vendor can submit an invoice through the Vendor App.  

Accounts verifies the invoice, and payment is processed.  
The vendor sees payment updates until final credit.


---

## 2. Business Flow Table

| Step | Actor | Action | System Behavior | Output |
|------|--------|---------|------------------|---------|
| 1 | SVLL (ERP) | Creates RFQ | Sends RFQ → App & Web Link | RFQ reached 3 vendors |
| 2 | Vendor A (App) | Views RFQ | App loads RFQ details | RFQ read |
| 3 | Vendor A | Submits quote | Sends quote to ERP | Quote stored |
| 4 | Vendor B (Web) | Submits quote | Web plugin sends to ERP | Quote stored |
| 5 | Vendor C | Does nothing | — | No quote |
| 6 | MDO | Compares quotes | L1 auto-highlighted | L1 identified |
| 7 | Procurement | Approves L1 | ERP auto-generates PO | PO created |
| 8 | ERP | Pushes PO to vendor app | Vendor receives notification | PO visible |
| 9 | Vendor A | Acknowledges PO | Timestamp stored | Permission to dispatch |
|10 | Vendor A | Dispatches material | — | Shipment done |
|11 | SVLL Branch | Does physical receipt | Enters Gate-In → GRN | GRN created |
|12 | Vendor A | Submits invoice in app | Linked to PO & GRN | Invoice submitted |
|13 | Accounts | Validates invoice | TDS/GST computed | Invoice approved |
|14 | Finance | Processes payment | Updates ERP | Payment done |
|15 | Vendor A | Sees payment status | Vendor notified | Flow complete |

---

## 3. Visual Flow (Mermaid Diagram)


```mermaid

flowchart TD

%% RFQ Stage
A[ERP: RFQ Created] --> B[RFQ Sent to 3 Vendors]
B --> C1[Vendor A (App) Quotes]
B --> C2[Vendor B (Web Link) Quotes]
B --> C3[Vendor C No Response]

%% L1 Selection
C1 --> D[L1 Comparison in ERP]
C2 --> D
D --> E[L1 Selected by MDO]
E --> F[Procurement Approves L1]

%% PO Stage
F --> G[ERP Auto-Generates PO]
G --> H[PO Pushed to Vendor App]

%% Acknowledgement & Dispatch
H --> I[Vendor A Acknowledges PO]
I --> J[Vendor Dispatches Material]

%% GRN Stage
J --> K[Branch: Material Received]
K --> L[ERP: GRN Created]

%% Invoice Stage
L --> M[Vendor Submits Invoice in App]
M --> N[Accounts Verifies Invoice]

%% Payment Stage
N --> O[Finance Processes Payment]
O --> P[Vendor Views Payment Status]
P --> Q[Journey Complete]

```


---

## 4. Business Rules (Key Points)

<!-- Paste the business rules summary here -->
