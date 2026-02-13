## The software follows a **layered architecture**:
```
UI (FXML + Controller)
       ↓
Service Layer
       ↓
Repository Layer (DAO)
       ↓
Database (SQLite)
```

## Internal Components
```
Main
├── Controllers
│   ├── MainUIController
│   ├── GameUIController
│   ├── ArmyController
│   ├── RuleEditorController
│   ├── RulesUIController
│   ├── UnitAbilityController
│   └── WeaponEditorController
│
├── Services
│   ├── CombatService
│   └── StaticDataService
│
├── Repositories
│   ├── UnitRepository
│   ├── ArmyRepository
│   ├── WeaponRepository
│   └── AbilityRepository
│
├── Database Layer
│   ├── Database
│   ├── Dao
│   └── Tx
│
└── Model Layer
    ├── Static Data
    └── Runtime Instance Data
```

## Controller Layer

Handles all user interactions and UI logic.  
Each controller is connected to an FXML view and communicates with the service layer instead of directly accessing the database.

---

## Service Layer

Contains the core business logic of the application.  
It processes game rules, manages combat flow, and provides data to the UI.

---

## Repository Layer

Provides an abstraction over data access.  
It converts database records into model objects and offers domain-specific queries.

---

## Database Layer (DAO)

Handles low-level database operations such as:

- connection management  
- transactions  
- generic CRUD operations  

This layer isolates SQL logic from the rest of the system.

---

## Model Layer

### Static Data

Represents persistent game data stored in the database, such as:

- units  
- weapons  
- abilities  
- factions  
- keywords  

These classes are mapped to database tables using custom annotations.

### Runtime Instance Data

Represents the state of a running game session, including:

- battle state  
- player  
- unit instances  
- game phases  

This data exists only during gameplay and is not directly stored in the database.

## External Component
```
Resources
├── FXML views
├── CSS
└── SQL schema
```

## Resources
## FXML Views

Define the layout of the user interface and are loaded by JavaFX controllers.

## CSS

Provides consistent styling for the entire application.

## SQL Schema

Defines the database structure and is used during database initialization.

## Dependency Flow
```
> > FXML → Controller → Service → Repository → DAO → SQLite
```