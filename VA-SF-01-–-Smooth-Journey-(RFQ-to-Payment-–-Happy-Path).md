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

    %% Vendor receives RFQ
    A[RFQ Sent to Vendors] --> B[Vendor Opens RFQ]

    %% Three vendors - A, B, C
    B --> C1[Vendor A Quotes (App)]
    B --> C2[Vendor B Quotes (Web Link)]
    B --> C3[Vendor C No Response]

    %% L1 Vendor Selected
    C1 --> D[L1 Vendor Identified]
    C2 --> D
    C3 --> D

    %% PO Generation
    D --> E[PO Auto-Created in ERP]
    E --> F[Vendor Receives PO in App]

    %% PO Acknowledgment
    F --> G[Vendor Acknowledges PO]

    %% Delivery & GRN
    G --> H[Vendor Delivers Material]
    H --> I[GRN Done in ERP]

    %% Invoice Submission
    I --> J[Vendor Uploads Invoice in App]

    %% Payment
    J --> K[Invoice Verified in ERP]
    K --> L[Payment Released]
```


---

## 4. Business Rules (Key Points)

<!-- Paste the business rules summary here -->
