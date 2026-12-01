# Data model

The types in `types.ts` and how the hard-coded demo data in `data/` connects them. Links are stored as ids (for example `volunteerIds` on a shift).

```mermaid
erDiagram
    VOLUNTEER }o--o{ SHIFT : "signs up for"
    SHIFT }o--|{ TASK : "has"
    SHIFT }o--o{ CAT : "lists"
    SHIFT ||--o| VET_TRIP : "may have"
    VET_TRIP }o--|| CAT : "carries"
    VET_TRIP }o--|| CLINIC : "goes to"

    VOLUNTEER {
        string id
        string name
        string personaId "P1 to P5, demo users only"
        string role "coordinator or volunteer"
        boolean canGiveMedication
    }
    SHIFT {
        string id
        string type "morning, evening, adoptionVisit, vetTrip"
        string date "YYYY-MM-DD"
        string start "HH:MM"
        string end "HH:MM"
        number capacity
        string swapOfferedBy "volunteer id, only while offered"
    }
    TASK {
        string id
        string title
        boolean requiresMedicationTraining
    }
    CAT {
        string id
        string name
        list notes
    }
    VET_TRIP {
        string catId
        string carrier
        string clinicId
    }
    CLINIC {
        string id
        string name
        string address
        string phone
    }
```
