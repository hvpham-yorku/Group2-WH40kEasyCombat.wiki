# System Architecture

## Architecture Overview

The software follows a layered architecture that separates startup concerns, UI behavior, gameplay logic, rule execution, and persistence.

```text
Startup / Bootstrap
        ↓
UI (FXML + Controllers)
        ↓
ViewModel + Controller Helpers
        ↓
Manager Layer (Lightweight Runtime Utilities)
        ↓
Service Layer (Game, Mission, Rule, Auto-Battle, Data)
        ↓
Repository Layer
        ↓
DAO / Database Layer
        ↓
SQLite Database
```

This structure keeps responsibilities isolated and makes the system easier to extend, test, and maintain.

---

## Startup Flow

The current project includes a dedicated startup pipeline before the main menu is shown.

```text
Main
  ↓
Loading.fxml + LoadingController
  ↓
AppBootstrap
  ├── BundledResourceManager.ensureBundledResourcesAvailable()
  ├── Database.useApplicationDatabase()
  ├── Database.ensureSchema()
  ├── VMService.loadFolder(AppPaths.getBundledDslDirectory())
  └── CsvToSqliteImporter.importDefaultCsvSeedLike(false)
  ↓
MainUI.fxml + MainUIController
```

### Startup Responsibilities

- show a loading screen while initialization runs in the background
- prepare bundled runtime resources
- create or open the application database in the runtime data directory
- ensure the SQLite schema exists
- load built-in DSL rule files
- seed the database from CSV files when needed
- transition to the main menu after startup succeeds

---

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
│   ├── LoadingController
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
│   ├── AppBootstrap
│   ├── AppPaths
│   ├── BundledResourceManager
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

## Layer Responsibilities

### Startup / Bootstrap Layer

This layer is responsible for preparing the runtime environment before the user reaches the main menu.

Responsibilities include:

- showing a loading screen during initialization
- preparing runtime directories and bundled resources
- selecting the application database location
- ensuring the SQLite schema exists
- loading built-in DSL rule files
- importing starter CSV data when required

This layer is mainly implemented by:

- `Main`
- `LoadingController`
- `AppBootstrap`
- `AppPaths`
- `BundledResourceManager`

---

### Controller Layer

Handles all user interactions and UI logic.

Each controller is connected to an FXML view and is responsible for:

- responding to UI events
- updating UI components
- opening supporting windows and dialogs
- delegating work to helpers, managers, services, or view models

Controllers do **not** access the database directly.

---

### ViewModel + Helper Layer

This layer supports presentation logic and keeps controllers lightweight.

Responsibilities include:

- preparing domain data for display
- storing page-level UI state
- formatting mission, army, battle-shock, and stratagem rows
- centralizing repeated UI wiring and rendering logic

This layer improves separation between UI rendering and business logic.

---

### Manager Layer

Managers provide lightweight state utilities used by the UI.

Responsibilities include:

- army-building state coordination
- command point parsing and updates
- stratagem-use validation and result generation

Managers are intentionally narrow in scope. Larger battle-flow logic is handled by the service layer.

---

### Service Layer

Contains the core business logic of the application.

Responsibilities include:

- loading and caching static game data
- army creation, editing, and import workflows
- game setup and runtime battle-state coordination
- mission loading and mission-session tracking
- auto-battle attack resolution and combat calculations
- custom rule editing and DSL-based rule execution
- battle logging and snapshot history
- content update workflows for CSV data and news feeds

The service layer is split into subpackages:

- `service` for top-level orchestration and integration services
- `service.game` for runtime combat and setup workflows
- `service.mission` for mission content and session state
- `service.autobattle` for automated attack resolution
- `service.calculations` for reusable combat math
- `service.editor` for rule-editor workflows
- `service.vm` for DSL compilation and execution
- `service.ruleservice` for structured JSON rule browsing/searching

---

### Repository Layer

Provides an abstraction over database access.

Responsibilities include:

- retrieving domain objects from SQLite
- converting database rows into model objects
- performing entity-specific and bundle-level queries
- isolating SQL access from upper layers

Repositories rely on the DAO layer to execute SQL operations.

---

### Database Layer (DAO)

Handles low-level persistence concerns.

Responsibilities include:

- database connection management
- transaction handling
- generic CRUD operations
- annotation-based SQL mapping support
- schema initialization
- runtime database path management

The database is now initialized against an application data directory rather than only the project root.

---

## Model Layer

### Static Data Models

Static table-backed models live in the base `model` package.

Examples include:

- datasheets
- abilities
- factions
- stratagems
- detachments
- enhancements
- army records
- datasheet relation tables

These classes represent persistent game data stored in SQLite.

---

### Aggregate Models

Aggregate models live in `model.aggregate`.

Examples include:

- `ArmyAggregate`
- `ArmyWriteAggregate`
- `DatasheetAggregate`

These models group related database records into richer read/write structures.

---

### Runtime and Domain Support Models

Additional domain-specific model packages support live gameplay and advanced features:

- `model.instance` for live battle-state objects
- `model.combat` for combat results and pending-damage workflows
- `model.mission` for mission cards and mission resolution
- `model.editor` for custom rule definitions and active effects
- `model.snapshot` for battle-log and undo-style snapshot history

These models support gameplay and rule execution rather than simple table persistence.

---

## Utility and Infrastructure Components

The `util` package now plays a larger architectural role.

### Key responsibilities include:

- application bootstrap and runtime path management
- bundled resource extraction and synchronization
- JavaFX scene switching and responsive layout support
- CSV-to-SQLite import workflows
- SQL generation and repository code generation
- text formatting and cost parsing helpers

The `tools` package contains developer-facing setup utilities such as `SetupDatabase`.

---

## External Components

## Resources

### FXML Views

Define the structure of the JavaFX UI and are loaded by controllers.

Current views include:

- `Loading.fxml`
- `MainUI.fxml`
- `GameSetup.fxml`
- `GameUI.fxml`
- `Army.fxml`
- `ArmyImport.fxml`
- `Datasheets.fxml`
- `AutoBattle.fxml`
- `BattleShock.fxml`
- `BattleLog.fxml`
- `MissionCard.fxml`
- `EditorStratagemTarget.fxml`
- `RuleEditor.fxml`

---

### CSS

`application.css` provides shared styling for the UI.

---

### CSV Data

The `csv` directory contains seed data used to populate or refresh the SQLite database.

---

### DSL Rule Files

The `dsl` directory contains built-in `.rule` scripts loaded by the VM system during startup.

---

### Mission Files

The `mission` directory contains primary and secondary mission definitions used by the setup and mission-session services.

---

### JSON Rules Data

`WarHammer40kRules.json` stores structured rules content used by the rule-browsing subsystem.

---

### SQL Schema

`sql/001_schema.sql` stores the generated SQLite schema used by the runtime database layer.

---

## Resource Layout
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
│   ├── Loading.fxml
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

---

## Dependency Flow

### Runtime UI Flow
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

### Startup Dependency Flow
```text
Loading Screen
      ↓
AppBootstrap
      ↓
Bundled Resources + Runtime Paths
      ↓
Database Schema + Seed Data + DSL Rules
      ↓
Main Menu
```

---

## Summary

The current architecture is built around three major ideas:

- a **bootstrapped desktop runtime** that prepares resources, database state, and built-in rules before the app opens
- a **layered gameplay architecture** that separates UI, rule execution, mission flow, combat flow, and persistence
- a **hybrid content system** that combines SQLite-backed data, JSON rules, mission text files, and DSL rule scripts

This makes the project more modular and better aligned with its current feature set, especially around startup flow, custom rule execution, mission handling, and automated combat resolution.
