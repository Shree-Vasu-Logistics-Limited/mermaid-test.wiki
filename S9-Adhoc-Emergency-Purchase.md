## S9 – Adhoc Emergency Purchase

Urgent requirement raised outside normal cycle; management gives quick approval, a one time vendor is used, and the transaction is later regularised in ERP.

```mermaid
flowchart TD

    %% --- START ---
    A([Emergency Need Identified]) --> B[User Raises Emergency Indent in ERP]
    B --> C{Emergency Justified}

    C -->|No| Z([End – Redirect to Normal Process])
    C -->|Yes| D[Manager Approves Emergency Indent]

    %% --- VENDOR & APPROVAL ---
    D --> E{Existing Vendor Available}
    E -->|Yes| F[Select Approved Vendor]
    E -->|No| G[Identify New Adhoc Vendor]

    F --> H[Email or Note Approval Taken]
    G --> H

    H --> I[Emergency PO Created in ERP]
    I --> J[PO Shared to Vendor by Email or App]

    %% --- SUPPLY & GRN ---
    J --> K[Vendor Delivers Material or Service]
    K --> L[Gate Entry and Physical Check]
    L --> M{Any Damage or Shortage}

    M -->|Yes| N[Record Issue and Inform Procurement]
    N --> O[Short GRN or Rework GRN as per Policy]
    O --> P

    M -->|No| P[Full GRN Posted in ERP]

    %% --- INVOICE & PAYMENT ---
    P --> Q[Vendor Submits Invoice via App or Email]
    Q --> R[Accounts Verifies Rate and Emergency Approval]
    R --> S{Invoice OK}

    S -->|No| T[Hold Payment and Raise Query]
    T --> U([Issue Resolved and Repost Invoice])
    U --> V

    S -->|Yes| V[Payment Released as Per Terms]

    %% --- REGULARISATION ---
    V --> W[Mark Vendor as Adhoc or Create Master]
    W --> X([Close Emergency Case with Audit Trail])
    X --> Z
```