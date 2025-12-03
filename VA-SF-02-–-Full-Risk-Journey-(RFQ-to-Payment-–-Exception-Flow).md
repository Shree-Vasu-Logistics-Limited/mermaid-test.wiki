
This diagram covers:

- Vendor not opening RFQ  
- Vendor opening late (after reminders)  
- Incomplete/invalid quotes → rejection → resubmission  
- L1 not approved → negotiation / re-RFQ  
- PO not acknowledged → reminders → possible cancellation  
- GRN mistakes → disputes → corrections  
- Wrong / incomplete invoice → rejection → resubmission  
- Payment delay → vendor query → finance investigation → final payment  



```mermaid
flowchart TD
    A([RFQ sent to vendors]) --> B{Vendor opens RFQ?}

    B -->|No| B1[Reminder sent]
    B1 --> B2{Still no response?}
    B2 -->|Yes| B3([RFQ closed for this vendor])
    B2 -->|No| C[Vendor opens RFQ]
    B -->|Yes| C

    C --> D[Vendor submits quote]
    D --> E{Quote complete and valid?}
    E -->|No| E1[Quote rejected with reason]
    E1 --> E2[Vendor edits and resubmits quote]
    E2 --> D
    E -->|Yes| F[[L1 comparison in ERP]]

    F --> G{Vendor is L1?}
    G -->|No| G1([End - vendor not selected])
    G -->|Yes| H([Vendor selected as L1])

    H --> I{MDO approves L1?}
    I -->|No| I1[Negotiation or re-RFQ]
    I1 --> F
    I -->|Yes| J[[ERP generates PO]]

    J --> K[/Vendor receives PO/]
    K --> L{PO acknowledged?}
    L -->|No| L1[Reminders and follow-up]
    L1 --> L2{PO still not acknowledged?}
    L2 -->|Yes| L3([PO cancelled or reassigned])
    L2 -->|No| L
    L -->|Yes| M([Order confirmed])

    M --> N[[Material delivered]]
    N --> O[/GRN performed/]
    O --> P{GRN correct?}
    P -->|No| P1[GRN dispute raised]
    P1 --> P2[Operations corrects GRN]
    P2 --> O
    P -->|Yes| Q[(GRN recorded in ERP)]

    Q --> R[/Vendor uploads invoice/]
    R --> S{Invoice valid and complete?}
    S -->|No| S1[Invoice rejected with reasons]
    S1 --> S2[Vendor corrects and resubmits invoice]
    S2 --> R
    S -->|Yes| T[[Accounts verifies invoice]]

    T --> U{Payment on time?}
    U -->|No| U1[Vendor raises payment query]
    U1 --> U2[[Finance investigates and resolves]]
    U2 --> V((Payment released))
    U -->|Yes| V

    V --> W[/Vendor sees payment status/]
    W --> X([End - risk journey completed])
```
