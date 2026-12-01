# Shift swap

Scenario S3 from `docs/scenarios.md`: Jere (P2) hands his Wednesday morning shift to Raili (P3) inside the app, without a WhatsApp message (Pr2). The rules are `offerSwap` and `takeSwap` in `logic/shifts.ts`.

```mermaid
sequenceDiagram
    actor Jere as Jere (P2)
    participant App
    actor Raili as Raili (P3)

    Jere->>App: My shifts, open Wednesday morning, tap "Offer for swap"
    App-->>Jere: Shift shows "Swap offered" (R8)
    Raili->>App: Shift list, open Wednesday morning
    App-->>Raili: "2 of 3", "Swap offered" and a "Take this shift" button
    Raili->>App: Tap "Take this shift"
    App-->>Raili: Status "Your shift", "Swap offered" removed (R9)
    App-->>Jere: Wednesday morning is gone from My shifts
```
