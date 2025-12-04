```mermaid
flowchart TD

%% --- START ---
A([Goods Delivered]) --> B[Store Team Creates GRN]

%% --- GRN VALIDATION ---
B --> C{GRN OK?}
C -->|No| D([Discrepancy Found])
D --> E{Issue Type?}

E -->|Shortage| F([Shortage Recorded])
E -->|Damage| G([Damage Recorded])
E -->|Wrong Item| H([Wrong Item Reported])

F --> I([Vendor Notified])
G --> I
H --> I

%% --- RESOLUTION LOOP ---
I --> J{Resolved?}
J -->|No| I
J -->|Yes| K([GRN Updated & Approved])

%% --- INVOICE SUBMISSION BLOCK ---
C -->|Yes| L[Vendor Allowed to Submit Invoice]
K --> L

%% --- FINAL INVOICE FLOW ---
L --> M[Vendor Submits Invoice]
M --> N[Accounts Verifies Invoice]
N --> O([Payment Released])
```
