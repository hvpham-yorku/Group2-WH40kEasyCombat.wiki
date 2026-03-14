## The software follows a **layered architecture**:
```text
UI (FXML + Controllers)
        ↓
ViewModel / UI Support
        ↓
Manager Layer (Runtime State Coordination)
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
```text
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
├── controller.helper
│   ├── ArmyControllerDataHelper
│   ├── ArmyEditorControllerHelper
│   ├── DatasheetsPageControllerHelper
│   ├── DatasheetsRenderHelper
│   └── DialogHelper
│
├── db
│   ├── Dao
│   ├── Database
│   └── Tx
│
├── manager
│   ├── ArmyBuilderManager
│   ├── CommandPointManager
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
├── model.aggregate
│   ├── ArmyAggregate
│   ├── ArmyWriteAggregate
│   └── DatasheetAggregate
|
├── model.instance
│   ├── ArmyInstance
│   ├── BattleState
│   ├── Phase
│   ├── Player
│   ├── StratagemInstance
│   ├── UnitInstance
│   ├── UnitModelInstance
│   └── WeaponProfile
│
├── repository
│   ├── AbilitiesRepository
│   ├── ArmyBundleRepository
│   ├── ArmyRepository
│   ├── Army_detachmentRepository
│   ├── Army_unitsRepository
│   ├── Army_wargearRepository
│   ├── DatasheetBundleRepository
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
│   ├── FactionLookupRepository
│   ├── FactionsRepository
│   ├── Last_updateRepository
│   ├── SourceRepository
│   └── StratagemsRepository
│
├── service
│   ├── ArmyBundleService
│   ├── ArmyEditorService
│   ├── CombatService
│   ├── GameArmyImportService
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
│   ├── SqlGenerator
│   ├── StatFormatter
│   └── StringListCodec
│
└── viewmodel
    ├── ArmyEditorLoadVM
    ├── ArmySavedRowVM
    ├── ArmyUnitTreeRowVM
    ├── ArmyUnitVM
    ├── DatasheetListItemVM
    ├── DatasheetsPageState
    ├── GameArmyImportVM
    ├── GameArmyUnitVM
    └── GameStrategyVM
```

---

## Controller Layer

Handles all user interactions and UI logic.

Each controller is connected to an FXML view and is responsible for:

- responding to UI events
- updating UI components
- delegating work to services, managers, or view models

Controllers do **not** access the database directly.

---

## ViewModel Layer

Provides UI-facing data models and presentation helpers.

Responsibilities include:

- preparing domain data for display
- storing page-level UI state
- reducing controller complexity
- supporting JavaFX rendering and list/table presentation

This layer helps separate presentation logic from business logic.

---

## Manager Layer

Manages runtime game state and gameplay flow.

Responsibilities include:

- army-building state coordination
- round progression
- command point tracking
- stratagem usage tracking

Managers coordinate live gameplay behavior but do not directly interact with the database.

---

## Service Layer

Contains the core business logic of the application.

Responsibilities include:

- loading static game data
- importing and transforming army data
- processing combat-related logic
- coordinating between repositories and managers

Services act as the **main bridge between the UI layer and the data layer**.

---

## Repository Layer

Provides an abstraction over database access.

Responsibilities include:

- retrieving domain objects from the database
- converting database rows into model objects
- performing table-specific and aggregate queries
- isolating query logic from upper layers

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
- datasheets
- abilities
- factions
- detachments
- stratagems
- wargear
- army records

These models are mapped to database tables using custom annotations.

---

### Runtime Instance Models

Represent the state of a running game session.

Examples include:

- battle state
- player state
- army instances
- unit instances
- stratagem instances
- combat phases and weapon profiles

This data exists only during gameplay and is **not stored directly in the database**.

---

## Supporting Components

### Annotation Package

Defines custom annotations used for object-relational mapping and schema generation.

Examples include:

- primary key definitions
- foreign key constraints
- nullability rules
- uniqueness constraints
- table and column metadata

---

### Aggregate Package

Provides grouped domain objects that combine data from multiple repositories.

This helps simplify complex reads and writes that span several related tables.

---

### Utility Package

Contains reusable helpers for parsing, formatting, JavaFX support, SQL generation, and CSV-to-database import workflows.

---

### Tools Package

Contains setup and developer support utilities, such as database initialization.

---

## External Components

## Resources

### FXML Views

Define the layout of the user interface and are loaded by JavaFX controllers.

Examples include:

- MainUI
- GameUI
- Army
- ArmyImport
- Datasheets
- RuleEditor
- UnitAbility
- WeaponEditor

---

### CSS

Provides consistent styling for the entire application UI.

---

### CSV Data

Contains static Warhammer 40k data used to populate the database during initialization.

---

### JSON Rules Data

Stores structured game rules used by the rule-processing subsystem.

---

## External Component
```text
Resources
├── csv
│   ├── Abilities.csv
│   ├── Army.csv
│   ├── Army_detachment.csv
│   ├── Army_units.csv
│   ├── Army_wargear.csv
│   ├── Datasheets.csv
│   ├── Datasheets_abilities.csv
│   ├── Datasheets_detachment_abilities.csv
│   ├── Datasheets_enhancements.csv
│   ├── Datasheets_keywords.csv
│   ├── Datasheets_leader.csv
│   ├── Datasheets_models.csv
│   ├── Datasheets_models_cost.csv
│   ├── Datasheets_options.csv
│   ├── Datasheets_stratagems.csv
│   ├── Datasheets_unit_composition.csv
│   ├── Datasheets_wargear.csv
│   ├── Detachments.csv
│   ├── Detachment_abilities.csv
│   ├── Enhancements.csv
│   ├── Factions.csv
│   ├── Last_update.csv
│   ├── Source.csv
│   └── Stratagems.csv
│
├── eecs2311/group2/wh40k_easycombat
│   ├── application.css
│   ├── Army.fxml
│   ├── ArmyImport.fxml
│   ├── Datasheets.fxml
│   ├── GameUI.fxml
│   ├── MainUI.fxml
│   ├── RuleEditor.fxml
│   ├── UnitAbility.fxml
│   └── WeaponEditor.fxml
│
└── WarHammer40kRules.json
```

## Dependency Flow
```text
FXML Views
      ↓
Controllers
      ↓
ViewModels / UI Helpers
      ↓
Managers / Services
      ↓
Repositories
      ↓
DAO Layer
      ↓
SQLite Database
```