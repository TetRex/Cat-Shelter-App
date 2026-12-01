# Screen flow

How the user moves through the app. Boxes name the decision-table rows (UI-n) they show.

```mermaid
flowchart TD
    Start(["App opens: P1 on the Shift list"]) --> Role
    Role["UI-1 Role switch: P1 to P5"] -->|sets the current user| Menu
    Menu["UI-2 Screen menu"] --> SL
    Menu --> MS
    Menu --> CT

    subgraph SL ["Shift list"]
        Sum["UI-9 Coordinator summary<br/>(P1 only)"]
        Days["UI-3 Shifts grouped by day<br/>UI-4 status label on each shift"]
        Card["UI-5 Shift opened in place<br/>UI-7 locked tasks, UI-12 cat notes,<br/>UI-14 vet trip details"]
        SignUp["UI-6 / UI-8 Sign up,<br/>or the reason it is disabled"]
        Take["UI-11 Take this shift<br/>(only on offered shifts)"]
        Days -->|tap a shift| Card
        Card --> SignUp
        Card --> Take
    end

    subgraph MS ["My shifts"]
        Own["UI-15 Own shifts by day,<br/>or 'You have no shifts this week.'"]
        OwnCard["UI-5 Shift opened in place"]
        Offer["UI-10 Offer for swap"]
        Own -->|tap a shift| OwnCard
        OwnCard --> Offer
    end

    subgraph CT ["Cats"]
        CatList["UI-13 Every cat with its notes"]
    end
```
