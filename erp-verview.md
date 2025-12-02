# ERP Procurement System – Overview

The ERP module handles the internal procurement lifecycle used by SVLL teams.

## What the ERP Covers

- Requisitions (Google Form / FMS intake)
- Indent creation
- RFQ creation & comparison
- Vendor selection
- PO/JO creation
- GRN (Goods Receipt)
- Invoice entry
- Payment verification
- Accounts validation

## High-Level ERP Flow

```mermaid
flowchart TD
    A[FMS / Requisition] --> B[Indent Creation]
    B --> C[RFQ Creation]
    C --> D[Vendor Selection]
    D --> E[PO / JO Creation]
    E --> F[GRN]
    F --> G[Invoice Entry]
    G --> H[Accounts Validation]
    H --> I[Payment Processing]
