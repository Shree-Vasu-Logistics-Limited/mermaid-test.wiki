## S7 – Payment Delay & Escalation

Invoice is approved in ERP, but payment is delayed; system tracks delay, notifies vendor, and escalates to finance and management.

```mermaid
flowchart TD

    %% --- START ---
    A([Invoice Approved in ERP]) --> B[Payment Due Date Calculated]
    B --> C[Waiting Till Due Date]

    %% --- DUE DATE CHECK ---
    C --> D{Payment processed}
    D -->|Yes| E([Payment Released])
    E --> F[Status Paid Shown in Vendor App]
    F --> Z([End])

    D -->|No| G[Payment Not Released]

    %% --- INITIAL DELAY HANDLING ---
    G --> H{Grace period exceeded}
    H -->|No| I[Show In App: Payment In Process]
    I --> Z

    H -->|Yes| J[System Marks Payment As Delayed]
    J --> K[Notification To Vendor About Delay]
    K --> L{Vendor raises query in App}
    L -->|No| M[Auto Reminder To Accounts Team]
    M --> Z

    L -->|Yes| N[Ticket Created In ERP Support Queue]
    N --> O[Accounts Team Updates Reason Or ETA]
    O --> P{Payment released after follow up}
    P -->|Yes| E
    P -->|No| Q[Escalation Email To Finance Head And Management]
    Q --> R[Manual Intervention And Priority Processing]
    R --> P
```