# Sign-up rules

What the app shows when a user opens a shift in the Shift list. The rules are the pure functions `getSignUpBlock` and `isTaskLocked` in `logic/shifts.ts`.

```mermaid
flowchart TD
    Open["User opens a shift"] --> OnIt{"Is the user already<br/>on this shift?"}
    OnIt -->|Yes| Yours["No button<br/>Status: 'Your shift'"]
    OnIt -->|No| Full{"Is the shift full?"}
    Full -->|Yes| BlockFull["Sign up disabled<br/>'This shift is full.' (R4)"]
    Full -->|No| Trained{"User not trained, AND the shift<br/>has a medication task, AND no<br/>trained volunteer is on it?"}
    Trained -->|Yes| BlockTrained["Sign up disabled<br/>'A trained volunteer must sign up first.' (R6)"]
    Trained -->|No| Allowed["Sign up enabled (R3)"]
    Allowed -->|tap Sign up| Added["User added to the shift<br/>Status: 'Your shift'"]
```

Independently of signing up, every task that needs medication training is shown with the text "Locked: Only trained volunteers can give medication." for a user who is not trained (R5).

```mermaid
flowchart LR
    Task["Task in an open shift"] --> Med{"Needs medication training<br/>AND user not trained?"}
    Med -->|Yes| Locked["Task shown with<br/>'Locked: Only trained volunteers<br/>can give medication.' (R5)"]
    Med -->|No| Plain["Task shown normally"]
```
