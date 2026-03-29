## The software follows a **layered architecture**:
```text
UI (FXML + Controllers)
        ↓
ViewModel + Controller Helpers
        ↓
Manager Layer (Lightweight State Utilities)
        ↓
Service Layer (Game, Mission, Rule, Auto-Battle, Data)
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
├── module-info.java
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
│   ├── AutoBattleController
│   ├── BattleLogController
│   ├── BattleShockController
│   ├── DatasheetsController
│   ├── EditorStratagemTargetController
│   ├── GameSetupController
│   ├── GameUIController
│   ├── MainUIController
│   ├── MissionCardController
│   └── RuleEditorController
│
├── controller.helper
│   ├── ArmyControllerDataHelper
│   ├── ArmyEditorControllerHelper
│   ├── ArmyImportApplyHelper
│   ├── ArmyImportDialogHelper
│   ├── ArmyImportSummaryFormatter
│   ├── AutoBattleLogFormatter
│   ├── AutoBattleOptionalRuleHelper
│   ├── AutoBattleViewHelper
│   ├── DatasheetsPageControllerHelper
│   ├── DatasheetsRenderHelper
│   ├── DialogHelper
│   ├── GameUIDiceHelper
│   ├── GameUIMissionHelper
│   ├── GameUIPrimaryMissionHelper
│   ├── GameUIScoreHelper
│   ├── GameUISetupHelper
│   ├── GameUIStrategyHelper
│   ├── GameUITurnHelper
│   ├── GameUIWindowHelper
│   ├── MissionCardRenderHelper
│   ├── RuleEditorFormMapper
│   └── RuleEditorVisualBuilderHelper
│
├── db
│   ├── Dao
│   ├── Database
│   └── Tx
│
├── manager
│   ├── ArmyBuilderManager
│   ├── CommandPointManager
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
│
├── model.combat
│   ├── AttackResult
│   ├── AutoBattleResolution
│   ├── BattleShockTestResult
│   ├── CasualtyUpdate
│   ├── FightPhaseState
│   ├── PendingDamage
│   ├── PendingDamageStepResult
│   ├── PhaseAdvanceResult
│   └── ResolvedAttack
│
├── model.editor
│   ├── EditorActiveEffect
│   ├── EditorRerollType
│   ├── EditorRuleAttackType
│   ├── EditorRuleDefinition
│   ├── EditorRuleDuration
│   ├── EditorRuleModifiers
│   ├── EditorRulePhase
│   ├── EditorRuleTargetRole
│   ├── EditorRuleType
│   └── RuleEditorListItem
│
├── model.instance
│   ├── ArmyInstance
│   ├── BattleState
│   ├── GameSetupConfig
│   ├── Phase
│   ├── Player
│   ├── StratagemInstance
│   ├── UnitAbilityProfile
│   ├── UnitInstance
│   ├── UnitModelInstance
│   └── WeaponProfile
│
├── model.mission
│   ├── MissionCard
│   ├── MissionDecision
│   ├── MissionResolution
│   ├── MissionType
│   └── SecondaryMissionMode
│
├── model.snapshot
│   ├── ISnapshot
│   ├── LogSnapshot
│   ├── SnapshotType
│   └── StateSnapshot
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
│   ├── ArmyWh40kAppImportService
│   ├── BattleLogService
│   ├── SnapshotService
│   ├── StaticDataService
│   ├── WahapediaCsvUpdateService
│   └── WarhammerCommunityNewsService
│
├── service.autobattle
│   ├── AttackKeywordContext
│   ├── AutoBattler
│   ├── AutoBattleMode
│   ├── AutoBattleService
│   ├── FightPhaseOrderService
│   ├── FightStep
│   ├── PendingDamageSession
│   └── WeaponKeywordsService
│
├── service.calculations
│   ├── BattleShockCalculations
│   ├── ChargePhaseCalculations
│   ├── DiceService
│   ├── ShootingCalculations
│   └── UnitStrengthCalculations
│
├── service.editor
│   ├── EditorEffectRuntimeService
│   ├── EditorRuleApplicationService
│   ├── EditorRuleFileStore
│   ├── RuleEditorService
│   ├── VisualVmScriptBuilder
│   └── VmRuleLibraryService
│
├── service.game
│   ├── ArmyListStateService
│   ├── BattleShockService
│   ├── CombatService
│   ├── GameArmyImportService
│   ├── GameEngine
│   └── GameSetupService
│
├── service.mission
│   ├── MissionService
│   └── MissionSessionService
│
├── service.ruleservice
│   ├── ruleFile
│   ├── ruleSearcher
│   ├── ruleSorter
│   ├── WHContent
│   ├── WHPage
│   └── WHRoot
│
├── service.vm
│   ├── CompiledRule
│   ├── DefaultRuleService
│   ├── DicePool
│   ├── DSLException
│   ├── ExecutionContext
│   ├── ExpressionParser
│   ├── Instruction
│   ├── OpCode
│   ├── RuleCompiler
│   ├── RuleContext
│   ├── RuleResult
│   ├── RuleService
│   ├── RuleVM
│   └── VMService
│
├── service.vm.expr
│   ├── ArithmeticExpr
│   ├── BaseBinaryExpr
│   ├── ComparisonExpr
│   ├── ConstExpr
│   ├── Expression
│   ├── LogicalExpr
│   ├── PropertyExpr
│   ├── UnaryExpr
│   └── VarExpr
│
├── tools
│   └── SetupDatabase
│
├── util
│   ├── CostParser
│   ├── CostTier
│   ├── CsvToSqliteImporter
│   ├── FixedAspectView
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
    ├── BattleShockUnitVM
    ├── DatasheetListItemVM
    ├── DatasheetsPageState
    ├── GameArmyImportVM
    ├── GameArmyUnitVM
    ├── GameStrategyVM
    └── MissionEntryVM
```

---

## Controller Layer

Handles all user interactions and UI logic.

Each controller is connected to an FXML view and is responsible for:

- responding to UI events
- updating UI components
- coordinating dialogs, setup screens, and battle subviews
- delegating work to helpers, managers, services, or view models

Controllers do **not** access the database directly.

---

## ViewModel Layer

Provides UI-facing data models and presentation helpers.

Responsibilities include:

- preparing army, mission, stratagem, and battle-shock data for display
- storing page-level UI state
- reducing controller complexity
- supporting JavaFX list, table, and dialog rendering

This layer helps separate presentation logic from domain and persistence logic.

---

## Manager Layer

Provides lightweight state and validation utilities used by the UI layer.

Responsibilities include:

- army-builder state coordination
- command point parsing and updates
- stratagem-use validation and result generation

Managers handle focused runtime utilities, while most turn, mission, and combat flow is coordinated in the service layer.

---

## Service Layer

Contains the core business logic of the application.

Responsibilities include:

- loading and caching static game data
- creating, updating, and deleting army bundles
- importing armies into game runtime models
- coordinating combat, battle-shock, missions, scoring, and battle setup
- resolving auto-battle attacks and combat calculations
- managing rule editing, visual rule building, and VM-backed custom rules
- handling snapshots, battle logs, and external data update workflows

Services act as the **main bridge between the UI layer and the data layer**.

---

## Repository Layer

Provides an abstraction over database access.

Responsibilities include:

- retrieving domain objects from the database
- converting database rows into model objects
- performing table-specific and aggregate queries
- supporting both single-entity and bundle-level reads/writes

Repositories rely on the DAO layer to execute SQL operations.

---

## Database Layer (DAO)

Handles low-level database operations such as:

- database connection management
- transaction handling
- generic CRUD operations
- annotation-based SQL mapping
- schema generation and SQL execution support

This layer isolates SQL logic from the rest of the system.

---

## Model Layer

### Static Data Models

Represent persistent game data stored in the database, including:

- datasheets
- abilities
- factions
- detachments
- stratagems
- enhancements
- wargear
- army records and related join tables

These models are mapped to database tables using custom annotations.

---

### Aggregate Models

Located in: **model.aggregate**

These models combine related records into richer structures such as:

- complete army bundles
- write bundles for persistence operations
- datasheet bundles with costs, keywords, abilities, wargear, and options

They simplify complex reads and writes across multiple repositories.

---

### Runtime and Domain Support Models

The project also includes specialized runtime/domain models in:

- **model.instance** for live game state
- **model.combat** for attack resolution and phase results
- **model.mission** for mission cards and mission outcomes
- **model.editor** for custom rule-editor definitions
- **model.snapshot** for battle log and state snapshots

This data supports gameplay and rule execution and is not stored in the same way as the base static data tables.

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

### Utility Package

Contains reusable helpers for parsing, formatting, UI support, SQL generation, and CSV-to-database import workflows.

---

### Tools Package

Contains setup and developer support utilities, such as database initialization and repository code generation.

---

## External Components

## Resources

### FXML Views

Define the layout of the user interface and are loaded by JavaFX controllers.

Examples include:

- MainUI
- GameSetup
- GameUI
- Army
- ArmyImport
- Datasheets
- RuleEditor
- MissionCard
- BattleLog
- BattleShock
- AutoBattle
- EditorStratagemTarget

---

### CSS

Provides consistent styling for the application UI.

---

### CSV Data

Contains static Warhammer 40k data used to populate the database during initialization.

---

### Mission Data

Stores primary and secondary mission definitions used by the mission system.

---

### DSL Rule Files

Contain VM-executable custom rule scripts loaded at startup.

---

### JSON Rules Data

Stores structured rule content used by the rule-processing subsystem.

---

### SQL Schema

Stores the generated database schema used to initialize the SQLite database.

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
├── dsl
│   └── dsl_basic_roll.rule
│
├── eecs2311/group2/wh40k_easycombat
│   ├── application.css
│   ├── Army.fxml
│   ├── ArmyImport.fxml
│   ├── AutoBattle.fxml
│   ├── BattleLog.fxml
│   ├── BattleShock.fxml
│   ├── Datasheets.fxml
│   ├── EditorStratagemTarget.fxml
│   ├── GameSetup.fxml
│   ├── GameUI.fxml
│   ├── MainUI.fxml
│   ├── MissionCard.fxml
│   └── RuleEditor.fxml
│
├── mission
│   ├── PrimaryMission.txt
│   └── SecondaryMission.txt
│
├── sql
│   └── 001_schema.sql
│
└── WarHammer40kRules.json
```

## Dependency Flow
```text
FXML Views
      ↓
Controllers
      ↓
ViewModels / Controller Helpers
      ↓
Managers / Services
      ↓
Repositories
      ↓
DAO Layer
      ↓
SQLite Database
```