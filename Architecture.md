## The software follows a **layered architecture**:
```
UI (FXML + Controllers)
        ↓
ViewModel
        ↓
Manager Layer (Game State Management)
        ↓
Service Layer (Business Logic)
        ↓
Repository Layer
        ↓
DAO / Database Layer
        ↓
SQLite Database

```

## Internal Components
```
Main
├── Main.java
│
├── annotation
│   ├── AutoIncrement
│   ├── Check
│   ├── Column
│   ├── CompositePK
│   ├── Default
│   ├── FK
│   ├── Ignore
│   ├── NotNull
│   ├── PK
│   ├── Table
│   └── Unique
│
├── cell
│   ├── ArmyUnitCell
│   ├── GameArmyUnitCell
│   └── GameStrategyCell
│
├── controller
│   ├── ArmyController
│   ├── ArmyImportController
│   ├── DatasheetsController
│   ├── GameUIController
│   ├── MainUIController
│   ├── RuleEditorController
│   ├── UnitAbilityController
│   └── WeaponEditorController
│
├── db
│   ├── Dao
│   ├── Database
│   └── Tx
│
├── manager
│   ├── CommandPointManager
│   ├── GameStateManager
│   ├── RoundManager
│   └── StratagemUseManager
│
├── model
│   ├── Abilities
│   ├── Army
│   ├── Army_detachment
│   ├── Army_units
│   ├── Army_wargear
│   ├── Datasheets
│   ├── Datasheets_abilities
│   ├── Datasheets_detachment_abilities
│   ├── Datasheets_enhancements
│   ├── Datasheets_keywords
│   ├── Datasheets_leader
│   ├── Datasheets_models
│   ├── Datasheets_models_cost
│   ├── Datasheets_options
│   ├── Datasheets_stratagems
│   ├── Datasheets_unit_composition
│   ├── Datasheets_wargear
│   ├── Detachments
│   ├── Detachment_abilities
│   ├── Enhancements
│   ├── Factions
│   ├── Last_update
│   ├── Source
│   └── Stratagems
│
├── model.instance
│   ├── BattleState
│   ├── Phase
│   ├── Player
│   ├── UnitInstance
│   └── WeaponRow
│
├── repository
│   ├── AbilitiesRepository
│   ├── ArmyRepository
│   ├── Army_detachmentRepository
│   ├── Army_unitsRepository
│   ├── Army_wargearRepository
│   ├── DatasheetsRepository
│   ├── Datasheets_abilitiesRepository
│   ├── Datasheets_detachment_abilitiesRepository
│   ├── Datasheets_enhancementsRepository
│   ├── Datasheets_keywordsRepository
│   ├── Datasheets_leaderRepository
│   ├── Datasheets_modelsRepository
│   ├── Datasheets_models_costRepository
│   ├── Datasheets_optionsRepository
│   ├── Datasheets_stratagemsRepository
│   ├── Datasheets_unit_compositionRepository
│   ├── Datasheets_wargearRepository
│   ├── DetachmentsRepository
│   ├── Detachment_abilitiesRepository
│   ├── EnhancementsRepository
│   ├── FactionsRepository
│   ├── Last_updateRepository
│   ├── SourceRepository
│   └── StratagemsRepository
│
├── service
│   ├── ArmyBuilderManager
│   ├── ArmyCrudService
│   ├── ArmyEditorStateService
│   ├── ArmyFavoritesService
│   ├── ArmyPointService
│   ├── ArmyValidationService
│   ├── CombatService
│   ├── DatasheetsFilterService
│   ├── GameArmyImportService
│   ├── GameStrategyImportService
│   ├── StaticDataCrudService
│   └── StaticDataService
│
├── service.ruleservice
│   ├── ruleFile
│   ├── RuleMain
│   ├── ruleSearcher
│   ├── ruleSorter
│   ├── WHContent
│   ├── WHPage
│   └── WHRoot
│
├── tools
│   └── SetupDatabase
│
├── util
│   ├── CostParser
│   ├── CostTier
│   ├── CsvToSqliteImporter
│   ├── FixedAspectView
│   ├── FxReflectionHelper
│   ├── GameHtmlTextBuilder
│   ├── IntListCodec
│   ├── JavaGenerator
│   ├── SelectedUnitContext
│   ├── SqlGenerator
│   ├── StatFormatter
│   └── StringListCodec
│
└── viewmodel
    ├── ArmyControllerDataLoader
    ├── ArmyControllerPersistence
    ├── ArmyUnitVM
    ├── DatasheetsPageLoader
    ├── DatasheetsPageState
    ├── DatasheetsRenderer
    ├── DatasheetsTextFormatter
    ├── GameArmyUnitVM
    ├── GameStrategyVM
    ├── GameSubUnitVM
    ├── GameWeaponVM
    └── UnitFactorya
```


---

## Controller Layer

Handles all user interactions and UI logic.

Each controller is connected to an FXML view and is responsible for:

- responding to UI events
- updating UI components
- calling services or managers to process data

Controllers do **not access the database directly**.

---

## Manager Layer

Manages runtime game states and gameplay flow.

Responsibilities include:

- round progression
- command point tracking
- battle state management
- army runtime state management

Managers coordinate gameplay logic but do not directly interact with the database.

---

## Service Layer

Contains the core business logic of the application.

Responsibilities include:

- loading static game data
- processing game rules
- providing processed data to controllers
- coordinating between repositories and managers

Services act as the **main bridge between UI and data layers**.

---

## Repository Layer

Provides an abstraction over database access.

Responsibilities include:

- retrieving domain objects from the database
- converting database records into model objects
- performing domain-specific queries

Repositories rely on the DAO layer to execute SQL operations.

---

## Database Layer (DAO)

Handles low-level database operations such as:

- database connection management
- transaction handling
- generic CRUD operations
- annotation-based SQL mapping

This layer isolates SQL logic from the rest of the system.

---

## Model Layer

### Static Data Models

Represent persistent game data stored in the database, including:

- units
- weapons
- abilities
- factions
- keywords
- datasheets

These models are mapped to database tables using custom annotations.

---

### Runtime Instance Models

Represent the state of a running game session.

Examples include:

- player state
- army instances
- unit instances
- battle state
- combat phases

This data exists only during gameplay and is **not stored in the database**.

---

## External Components
## Resources

### FXML Views

Define the layout of the user interface and are loaded by JavaFX controllers.

Examples include:

- MainUI
- GameUI
- Army UI
- Datasheets viewer
- Rule editor
- Weapon editor

---

### CSS

Provides consistent styling for the entire application UI.

---

### CSV Data

Contains static Warhammer 40k data used to populate the database during initialization.

---

### SQL Schema

Defines the database structure and is used to initialize the SQLite database.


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
├── csv
│
├── eecs2311/group2/wh40k_easycombat
│   ├── application.css
│   ├── Army.fxml
│   ├── armyImport.fxml
│   ├── Datasheets.fxml
│   ├── GameUI.fxml
│   ├── MainUI.fxml
│   ├── RuleEditor.fxml
│   ├── UnitAbility.fxml
│   └── WeaponEditor.fxml
│
└── sql
    ├── 001_schema.sql
    └── WarHammer40kRules.json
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
FXML Views
      ↓
Controllers
      ↓
Managers / Services
      ↓
Repositories
      ↓
DAO Layer
      ↓
SQLite Database
```