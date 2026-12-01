# Traceability

How each problem from the case leads to requirements (R), and how each requirement is shown in the app (UI), tested and documented with a screenshot. IDs come from `docs/scope.md`, `docs/functions.md`, `docs/requirements.md` and `docs/decision-table.md`.

## Problems and personas to requirements

```mermaid
flowchart LR
    Pr1["Pr1 Empty shifts<br/>noticed the day before"]
    Pr2["Pr2 Swaps lost in<br/>WhatsApp messages"]
    Pr3["Pr3 Two people on one shift,<br/>nobody on another"]
    Pr4["Pr4 New volunteers take<br/>untrained tasks"]
    Pr5["Pr5 Cat notes on paper"]
    Pr6["Pr6 Driver lacks clinic<br/>address or carrier"]
    P3["P3 Large text,<br/>does not like apps"]
    Demo["No login<br/>(prototype)"]

    Pr1 --> R2["R2 Status in text"]
    Pr1 --> R7["R7 Coordinator summary"]
    Pr2 --> R8["R8 Offer for swap"]
    Pr2 --> R9["R9 Take an offered shift"]
    Pr3 --> R1["R1 Week grouped by day"]
    Pr3 --> R2
    Pr3 --> R3["R3 Sign up"]
    Pr3 --> R4["R4 Full shift blocked"]
    Pr3 --> R7
    Pr4 --> R5["R5 Medication task locked"]
    Pr4 --> R6["R6 Trained volunteer first"]
    Pr5 --> R10["R10 Cat notes"]
    Pr6 --> R11["R11 Vet trip details"]
    P3 --> R12["R12 My shifts"]
    P3 --> R13["R13 Large text, big targets"]
    P3 --> R14["R14 Never colour alone"]
    Demo --> R15["R15 Role switch"]
```

## Full chain

| R | Requirement (short) | Problem | Kano | F | UI | Test | Screenshot |
|---|---------------------|---------|------|---|----|------|------------|
| R1 | Week grouped by day, 24-hour times | Pr3 | K1 (M) | F1 | UI-2, UI-3, UI-5 | R1 | [02](../screenshots/02-shift-list-statuses.png) |
| R2 | Status shown as text | Pr1, Pr3 | K2 (M) | F2 | UI-4 | R2 | [02](../screenshots/02-shift-list-statuses.png), [04](../screenshots/04-sign-up-after.png) |
| R3 | Sign up for a shift | Pr3 | K3 (M) | F3 | UI-6 | R3 | [03](../screenshots/03-sign-up-before.png), [04](../screenshots/04-sign-up-after.png) |
| R4 | Full shift: sign up disabled with reason | Pr3 | K3 (M) | F3 | UI-6 | R4 | [05](../screenshots/05-shift-full.png) |
| R5 | Medication task locked for untrained users | Pr4 | K4 (M) | F4 | UI-7 | R5 | [06](../screenshots/06-medication-locked.png) |
| R6 | Trained volunteer must sign up first | Pr4 | K3, K4 (M) | F3, F4 | UI-8 | R6 | [07](../screenshots/07-trained-first.png) |
| R7 | Coordinator sees shifts that need people | Pr1, Pr3 | K7 (P) | F5 | UI-9 | R7 | [01](../screenshots/01-coordinator-summary.png) |
| R8 | Offer a shift for a swap | Pr2 | K8 (P) | F6 | UI-10, UI-11 | R8 | [08](../screenshots/08-offer-swap.png) |
| R9 | Take an offered shift | Pr2 | K9 (P) | F7 | UI-11 | R9 | [09](../screenshots/09-take-swap.png) |
| R10 | Cat notes on shifts and in the cat list | Pr5 | K10 (P) | F8 | UI-2, UI-12, UI-13 | R10 | [06](../screenshots/06-medication-locked.png), [12](../screenshots/12-cats.png) |
| R11 | Vet trip details for the driver | Pr6 | K5 (M) | F9 | UI-14 | R11 | [10](../screenshots/10-vet-trip.png) |
| R12 | My shifts in date order | P3, P4 | K11 (P) | F10 | UI-2, UI-15 | R12 | [11](../screenshots/11-my-shifts-large-text.png) |
| R13 | Large text and big touch targets | P3 | K6 (M) | all | UI-2, UI-3, UI-5, UI-9 | R13 | [11](../screenshots/11-my-shifts-large-text.png) |
| R14 | Never a status by colour alone | P3 | K2 (M) | F2 | UI-4 | R14 | [13](../screenshots/13-grayscale.png) |
| R15 | Role switch shows the app as each user | (prototype) | K16 | F11 | UI-1 | R15 | [01](../screenshots/01-coordinator-summary.png) |

The Test column refers to the row with the same R in [test-table.md](../test-table.md).
