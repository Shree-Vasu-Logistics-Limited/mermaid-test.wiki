### Vendor Types (VT)

| Option Group | Option Code | Vendor Type | Industry / Service Category | Description | Used In Modules | Editable | Remarks |
|--------------|--------------|-------------|------------------------------|-------------|------------------|----------|----------|
| Vendor Type | VT-01 | Goods Vendor | – | Supplies physical materials/items | BR-03, BR-05, RFQ | No | PO-based flows |
| Vendor Type | VT-02 | Service Vendor | – | Provides services (AMC, repairs, manpower, transport, etc.) | BR-04, BR-05 | No | JO-based flows |
| Vendor Type | VT-03 | Ad-Hoc / One-Time Vendor | – | Temporary vendor for small purchases | RFQ, BR-03 | No | Web-link RFQ |

### Industry / Service Categories (SC)

| Option Group | Option Code | Vendor Type | Industry / Service Category | Description | Used In Modules | Editable | Remarks |
|--------------|--------------|-------------|------------------------------|-------------|------------------|----------|----------|
| Service Category | SC-01 | Goods Vendor | Electrical Equipment | Cables, lighting, electrical materials | RFQ, PO | No | — |
| Service Category | SC-02 | Goods Vendor | Civil & Construction | Cement, bricks, fabrication items | RFQ, PO | No | — |
| Service Category | SC-03 | Goods Vendor | Packaging Materials | Boxes, tapes, packing materials | RFQ, PO | No | E-com vendors |
| Service Category | SC-04 | Service Vendor | Transport / Logistics | Vehicle hire, movement services | RFQ, JO, Invoice | No | — |
| Service Category | SC-05 | Service Vendor | Facility Management | Security, housekeeping, manpower | RFQ, JO | No | AMC vendors |
| Service Category | SC-06 | Service Vendor | Repair & Maintenance | AC repair, electrical, plumbing | RFQ, JO | No | — |
| Service Category | SC-07 | Service Vendor | IT & Technology | AMC, CCTV, software services | RFQ, JO | No | — |
| Service Category | SC-08 | Goods Vendor | Stationery & Office Supplies | Stationery, consumables | RFQ, PO | No | — |
| Service Category | SC-09 | Service Vendor | Consultancy / Professional | Audit, legal, design, consulting | JO | No | — |
| Service Category | SC-10 | Goods Vendor | General Consumables | Miscellaneous purchase items | RFQ, PO | No | For broad coverage |

### RFQ Response Types (RFQ-R)

| Option Group | Option Code | Vendor Type | Industry / Service Category | Description | Used In Modules | Editable | Remarks |
|--------------|--------------|-------------|------------------------------|-------------|------------------|----------|----------|
| RFQ Response | RFQ-R01 | All | – | Vendor accepts RFQ and will quote | RFQ | No | — |
| RFQ Response | RFQ-R02 | All | – | Vendor rejects RFQ | RFQ | No | — |
| RFQ Response | RFQ-R03 | All | – | Vendor not quoting | RFQ | No | — |
| RFQ Response | RFQ-R04 | All | – | Partial quote submitted | RFQ | No | — |
| RFQ Response | RFQ-R05 | All | – | Conditional quote submitted | RFQ | No | Vendor wants terms |

### PO Response Types (PO-R)

| Option Group | Option Code | Vendor Type | Industry / Service Category | Description | Used In Modules | Editable | Remarks |
|--------------|--------------|-------------|------------------------------|-------------|------------------|----------|----------|
| PO Response | PO-R01 | Goods Vendor | – | PO Acknowledged | BR-03 | No | Mandatory |
| PO Response | PO-R02 | Goods Vendor | – | PO Rejected | BR-03 | No | Must give reason |
| PO Response | PO-R03 | Goods Vendor | – | Request PO Amendment | BR-03 | No | Optional |

### JO Response Types (JO-R)

| Option Group | Option Code | Vendor Type | Industry / Service Category | Description | Used In Modules | Editable | Remarks |
|--------------|--------------|-------------|------------------------------|-------------|------------------|----------|----------|
| JO Response | JO-R01 | Service Vendor | – | JO Acknowledged | BR-04 | No | Mandatory |
| JO Response | JO-R02 | Service Vendor | – | JO Rejected | BR-04 | No | With reason |
| JO Response | JO-R03 | Service Vendor | – | Request JO Amendment | BR-04 | No | Optional |

### Invoice Document Types (IDT)

| Option Group | Option Code | Vendor Type | Industry / Service Category | Description | Used In Modules | Editable | Remarks |
|--------------|--------------|-------------|------------------------------|-------------|------------------|----------|----------|
| Invoice Docs | IDT-01 | All | – | Invoice PDF | BR-05 | No | Mandatory |
| Invoice Docs | IDT-02 | All | – | Work Completion Proof | BR-04, BR-05 | No | Services only |
| Invoice Docs | IDT-03 | All | – | Delivery Challan | BR-03, BR-05 | No | Goods |
| Invoice Docs | IDT-04 | All | – | E-Way Bill | BR-05 | No | If applicable |
| Invoice Docs | IDT-05 | All | – | Additional Documents | BR-05 | Yes | Optional |

### Help Desk / Ticket Status Types (HS)

| Option Group | Option Code | Vendor Type | Industry / Service Category | Description | Used In Modules | Editable | Remarks |
|--------------|--------------|-------------|------------------------------|-------------|------------------|----------|----------|
| Ticket Status | HS-01 | All | – | Open | BR-10 | No | — |
| Ticket Status | HS-02 | All | – | In Progress | BR-10 | No | — |
| Ticket Status | HS-03 | All | – | Waiting for Vendor | BR-10 | No | — |
| Ticket Status | HS-04 | All | – | Resolved | BR-10 | No | — |

### Dispute Types (DSP)

| Option Group | Option Code | Vendor Type | Industry / Service Category | Description | Used In Modules | Editable | Remarks |
|--------------|--------------|-------------|------------------------------|-------------|------------------|----------|----------|
| Dispute | DSP-01 | All | – | PO Dispute | BR-07 | No | Wrong quantity/rate |
| Dispute | DSP-02 | All | – | JO Dispute | BR-07 | No | Service scope issue |
| Dispute | DSP-03 | All | – | Invoice Dispute | BR-07 | No | Wrong amount |
| Dispute | DSP-04 | All | – | Payment Delay Dispute | BR-07 | No | Status clarification |

### Ticket Status (TS)

| Option Group | Option Code | Vendor Type | Option Value | Description | Used In Modules | Editable (Yes/No) | Remarks |
|--------------|--------------|-------------|--------------|-------------|------------------|---------------------|----------|
| Ticket Status | TS-01 | – | Open | Ticket/dispute has been created and is pending action. | BR-07, BR-10 | No | Initial default status |
| Ticket Status | TS-02 | – | In Progress | Issue is currently being worked on by the internal team. | BR-07, BR-10 | No | For MDO/IT/Accounts workflow |
| Ticket Status | TS-03 | – | Waiting for Vendor | Internal team requires vendor response or documents. | BR-07, BR-10 | No | Stops SLA timer if implemented |
| Ticket Status | TS-04 | – | Resolved | Ticket/dispute is fully resolved and closed. | BR-07, BR-10 | No | Final closure state |
| Ticket Status | TS-05 | – | Reopened | Vendor reopened a previously resolved ticket. | BR-07, BR-10 | Yes | Optional feature |

### Dispute Type (DTY)

| Option Group | Option Code | Vendor Type | Option Value | Description | Used In Modules | Editable (Yes/No) | Remarks |
|--------------|--------------|-------------|--------------|-------------|------------------|---------------------|----------|
| Dispute Type | DTY-01 | – | PO Dispute | Dispute related to PO terms, quantities, rates, or items. | BR-07 | No | PO-related issues |
| Dispute Type | DTY-02 | – | JO Dispute | Dispute related to Job Order scope, work done, or terms. | BR-07 | No | For service vendors |
| Dispute Type | DTY-03 | – | Invoice Dispute | Dispute about invoice rejection, mismatch, or deductions. | BR-07 | No | Invoice issues |
| Dispute Type | DTY-04 | – | Payment Dispute | Dispute on delayed, missing, or short payment. | BR-07 | No | Payment reconciliation |
| Dispute Type | DTY-99 | – | Other Dispute | Any dispute not covered in the standard types. | BR-07 | Yes | Catch-all |

