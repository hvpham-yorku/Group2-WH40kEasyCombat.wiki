# Package Structure

## model.aggregate

Aggregate classes combine related domain data from multiple tables into higher-level read/write models.

### Key Files

- `ArmyAggregate` → groups a saved army with its detachments, units, and wargear  
- `ArmyWriteAggregate` → write model used when creating or updating an army bundle  
- `DatasheetAggregate` → groups a datasheet with related models, wargear, abilities, keywords, options, costs, and other linked records  

Used by:

- `ArmyBundleService`
- `ArmyEditorService`
- `GameArmyImportService`
- `StaticDataService`

These classes reduce repeated multi-table query logic and simplify service-layer orchestration.

---

## annotation

Custom ORM-style annotations used for automatic SQL generation and database mapping.

### Key Files

- `@Table` → maps a class to a database table  
- `@PK` → primary key definition  
- `@FK` → foreign key definition  
- `@Column` → column mapping  
- `@NotNull`, `@Unique`, `@Default` → column constraints  
- `@CompositePK` → composite primary keys  
- `@AutoIncrement` → auto-increment integer primary key  
- `@Check` → SQL check constraint  
- `@Ignore` → excludes fields from SQL generation  

Used by:

- `SqlGenerator`
- `JavaGenerator`

These utilities automatically generate SQL schema and repository boilerplate.

---

## cell

Custom JavaFX cell renderers used to display complex UI data in lists.

| Cell | Responsibility |
|------|---------------|
ArmyUnitCell | render army units in the army editor
GameArmyUnitCell | render imported battle units during combat
GameStrategyCell | render stratagem cards in the combat screen

These classes keep display formatting out of controllers.

---

## controller

Handles UI interaction logic.  
Each controller corresponds to an FXML view.

| Controller | Responsibility |
|------------|---------------|
MainUIController | main menu navigation, update tools, and news display
GameSetupController | pre-battle setup, mission selection, army selection, and round configuration
GameUIController | main combat screen logic, mission flow, CP/VP tracking, and stratagem usage
ArmyController | army editor, save/load flow, faction and detachment selection
ArmyImportController | import a saved army into setup or combat flows
DatasheetsController | display datasheets, filtering, and unit details
AutoBattleController | auto-battle attack resolution UI
BattleShockController | battle-shock test dialog and result handling
BattleLogController | battle log display and refresh
MissionCardController | mission card display and resolution
RuleEditorController | custom rule editing interface
EditorStratagemTargetController | select a target unit for rule/stratagem application

Controllers communicate with the **service, manager, viewmodel, and helper layers**, not the database directly.

---

## controller.helper

Provides shared controller-side helpers to reduce duplicated UI setup and loading logic.

| Helper | Responsibility |
|--------|---------------|
ArmyControllerDataHelper | load factions, detachments, enhancements, saved armies, and unit tree data for the army editor
ArmyEditorControllerHelper | reset editor state and apply loaded army data into the UI
ArmyImportApplyHelper | apply imported army data into setup or battle screens
ArmyImportDialogHelper | open and manage army import dialogs
ArmyImportSummaryFormatter | format import results and warning summaries
DatasheetsPageControllerHelper | load master datasheet data and apply page filters
DatasheetsRenderHelper | render datasheet details, text blocks, and weapon tables
GameUISetupHelper | initialize battle UI state and setup data
GameUITurnHelper | handle turn and phase transitions
GameUIStrategyHelper | handle stratagem UI interactions
GameUIMissionHelper | manage mission-table interactions
GameUIPrimaryMissionHelper | handle primary mission display and resolution support
GameUIScoreHelper | update scoring and labels in the combat UI
GameUIDiceHelper | shared dice and roll-display helpers
GameUIWindowHelper | open battle-related dialogs and utility windows
AutoBattleViewHelper | prepare auto-battle UI lists and selectors
AutoBattleOptionalRuleHelper | manage optional combat rule selections
AutoBattleLogFormatter | format auto-battle result output
MissionCardRenderHelper | render mission card appearance and content
RuleEditorFormMapper | map between editor form state and rule definitions
RuleEditorVisualBuilderHelper | support the visual rule-building workflow
DialogHelper | shared info, warning, error, and confirmation dialogs

These helpers keep controllers smaller and easier to maintain.

---

## db

Low-level database infrastructure.

| File | Responsibility |
|------|---------------|
Database | connection management, schema generation, SQL execution, and repository code generation hooks
Dao | generic CRUD operations
Tx | transaction management

This layer isolates SQL execution from the rest of the application.

---

## manager

Handles lightweight runtime coordination and editor-side state operations.

| Manager | Responsibility |
|--------|---------------|
ArmyBuilderManager | add/remove/sort army units, calculate points, validate army state, and manage warlord/enhancement rules
CommandPointManager | parse, add, spend, and validate command points
StratagemUseManager | validate stratagem usage and build the result shown in combat UI

Managers provide focused gameplay utilities, while larger game-flow logic is handled in the service layer.

---

## model

### Static Data (Database entities)

Represents persistent game data stored in the database:

- Datasheets
- Abilities
- Factions
- Stratagems
- Detachments
- Enhancements
- Army records
- Datasheet relations such as keywords, models, wargear, options, and abilities

These classes are:

- mapped to database tables
- annotation-driven

---

### Runtime and Domain Subpackages

The `model` package is extended by several specialized subpackages:

- `model.aggregate` → higher-level bundled read/write models
- `model.instance` → live battle-state objects used during gameplay
- `model.combat` → attack resolution, pending damage, and combat result models
- `model.mission` → mission cards, mission types, and mission resolution data
- `model.editor` → custom rule-editor definitions and effect models
- `model.snapshot` → battle log and state snapshot models

---

## model.instance

Used during a running combat session.

| Class | Responsibility |
|------|---------------|
BattleState | current battle state, active player, round, phase, CP, VP, and battle flags
ArmyInstance | runtime representation of an army in battle
Player | player identity used in battle-state operations
UnitInstance | runtime unit instance in combat
UnitModelInstance | per-model runtime data inside a unit
UnitAbilityProfile | runtime ability profile data for units
Phase | battle phase tracking
GameSetupConfig | selected battle setup and mission configuration
WeaponProfile | runtime weapon profile used in combat and datasheet rendering
StratagemInstance | runtime stratagem data used by the combat UI

This data exists only during gameplay.

---

## model.combat

Contains combat-resolution models used by the game engine and auto-battle systems.

Examples include:

- `AttackResult`
- `AutoBattleResolution`
- `BattleShockTestResult`
- `CasualtyUpdate`
- `FightPhaseState`
- `PendingDamage`
- `PendingDamageStepResult`
- `PhaseAdvanceResult`
- `ResolvedAttack`

These classes capture the results of attacks, phase advancement, and damage allocation.

---

## model.mission

Contains mission-related domain models.

Examples include:

- `MissionCard`
- `MissionDecision`
- `MissionResolution`
- `MissionType`
- `SecondaryMissionMode`

These classes are used by the setup screen, mission deck/session services, and combat mission UI.

---

## model.editor

Contains rule-editor domain models.

Examples include:

- `EditorRuleDefinition`
- `EditorRuleType`
- `EditorRulePhase`
- `EditorRuleAttackType`
- `EditorRuleTargetRole`
- `EditorRuleDuration`
- `EditorRuleModifiers`
- `EditorActiveEffect`
- `EditorRerollType`
- `RuleEditorListItem`

These classes describe custom combat rules and their runtime effects.

---

## model.snapshot

Contains snapshot models used for logging and undo-like history.

Examples include:

- `ISnapshot`
- `LogSnapshot`
- `StateSnapshot`
- `SnapshotType`

These models support battle logging and reversible state history.

---

## repository

Acts as a data access abstraction layer.

Repositories:

- use `Dao` for SQL execution
- convert database records → model objects
- provide entity-specific and aggregate queries
- isolate database access from service logic

Examples:

- `ArmyRepository`
- `DatasheetsRepository`
- `AbilitiesRepository`
- `FactionsRepository`
- `StratagemsRepository`
- `ArmyBundleRepository`
- `DatasheetBundleRepository`
- `FactionLookupRepository`

Repositories isolate database access from business logic.

---

## service

Contains top-level business and integration services.

Examples:

| Service | Responsibility |
|-------|---------------|
ArmyBundleService | create, update, delete, and favorite army bundles
ArmyEditorService | build write bundles, load saved armies, and transform datasheets into editable army units
ArmyWh40kAppImportService | import army lists from pasted WH40K App export text
StaticDataService | load, cache, reload, and expose datasheet and army aggregate data from SQLite
BattleLogService | collect and format battle log entries
SnapshotService | store battle state and log snapshots
WahapediaCsvUpdateService | validate and import updated Wahapedia CSV data
WarhammerCommunityNewsService | fetch and parse Warhammer Community news links

These services act as the bridge between controllers, repositories, and specialized service subpackages.

---

## service.game

Contains core game-flow services.

| Service | Responsibility |
|--------|---------------|
GameEngine | central battle orchestration and runtime combat coordination
CombatService | manage live battle state, rounds, phases, armies, CP, and VP
GameArmyImportService | convert saved armies into runtime combat view models
GameSetupService | store current game setup configuration
BattleShockService | evaluate and apply battle-shock tests
ArmyListStateService | helper logic for unit-state and army-list updates during battle

---

## service.mission

Handles mission loading and mission-session state.

| Service | Responsibility |
|--------|---------------|
MissionService | load primary and secondary mission definitions from resource files
MissionSessionService | manage mission decks, active objectives, draws, abandon flow, and resolution state during battle

---

## service.autobattle

Handles automated combat resolution and supporting battle-flow helpers.

| Service | Responsibility |
|--------|---------------|
AutoBattleService | resolve attacks and combat actions in the auto-battle screen
AutoBattler | low-level attack simulation support
AutoBattleMode | mode definitions for shooting, reaction shooting, and fight actions
AttackKeywordContext | runtime context for attack-related conditions
FightPhaseOrderService | determine fight sequencing
FightStep | fight-step state representation
PendingDamageSession | track unresolved damage allocation
WeaponKeywordsService | process weapon keyword behavior

---

## service.calculations

Contains reusable combat calculation logic.

Examples include:

- `DiceService`
- `ShootingCalculations`
- `ChargePhaseCalculations`
- `BattleShockCalculations`
- `UnitStrengthCalculations`

These classes support dice rolling and battle math across combat features.

---

## service.editor

Handles custom rule editing and rule-application workflows.

| Service | Responsibility |
|--------|---------------|
RuleEditorService | manage rule definitions, validation, persistence, and VM synchronization
EditorRuleApplicationService | execute matching custom rules and convert outputs into combat modifiers
EditorEffectRuntimeService | manage active rule effects during gameplay
EditorRuleFileStore | import/export and persist custom rules
VisualVmScriptBuilder | generate DSL scripts from visual rule-editor configuration
VmRuleLibraryService | expose built-in VM rule scripts from the resource folder

---

## service.vm

Implements the DSL / VM rule engine used by the rule editor.

Examples include:

- `VMService`
- `RuleCompiler`
- `RuleVM`
- `RuleService`
- `DefaultRuleService`
- `RuleContext`
- `ExecutionContext`
- `RuleResult`
- `CompiledRule`
- `Instruction`
- `OpCode`
- `DicePool`
- `DSLException`

This package compiles `.rule` scripts and executes them against a runtime context.

---

## service.vm.expr

Contains expression-tree classes used by the DSL parser and VM.

Examples include:

- `ArithmeticExpr`
- `ComparisonExpr`
- `LogicalExpr`
- `UnaryExpr`
- `VarExpr`
- `PropertyExpr`
- `ConstExpr`
- `Expression`

These classes support arithmetic, logical evaluation, and property access inside DSL rules.

---

## service.ruleservice

Handles parsing and processing of structured rule files.

Key classes include:

- `ruleFile`
- `ruleSearcher`
- `ruleSorter`
- `WHContent`
- `WHPage`
- `WHRoot`

These classes load and organize rules from JSON rule data.

---

## viewmodel

Provides view-specific data models for the UI.

Examples:

| ViewModel | Responsibility |
|----------|---------------|
ArmyUnitVM | editable army unit representation in the army builder
ArmySavedRowVM | row model for saved armies in table views
ArmyUnitTreeRowVM | tree row model for unit selection in the army editor
ArmyEditorLoadVM | packaged data used when loading an existing army into the editor
DatasheetListItemVM | list item model for datasheet search results
DatasheetsPageState | stores datasheet page state, master data maps, and filtered results
GameArmyImportVM | packaged imported army data for setup and combat screens
GameArmyUnitVM | unit display model during combat
GameStrategyVM | stratagem display model during combat
MissionEntryVM | mission row model for mission tracking tables
BattleShockUnitVM | row model for battle-shock test dialogs

ViewModels separate UI representation from database models.

---

## util

Utility tools used across the system.

| Class | Responsibility |
|------|---------------|
FixedAspectView | responsive and aspect-ratio-aware JavaFX scene switching
CsvToSqliteImporter | import CSV seed data into SQLite
GameHtmlTextBuilder | build formatted HTML-like UI text
CostParser | parse datasheet point-cost tiers
CostTier | structured cost tier data used by army-building logic
SqlGenerator | generate SQL schema from annotated model classes
JavaGenerator | generate repository CRUD boilerplate from model classes
IntListCodec | encode/decode integer lists
StringListCodec | encode/decode string lists
StatFormatter | build formatted unit stat lines

---

## tools

Helper tools used for system setup.

| Tool | Responsibility |
|----|---------------|
SetupDatabase | generate schema files, execute SQL scripts, and generate repository CRUD code

---

# UI Structure

FXML UI files define the layout of the application interface.

| FXML File | Responsibility |
|----------|---------------|
MainUI.fxml | main menu, update tools, and news display
GameSetup.fxml | pre-battle setup screen
GameUI.fxml | combat interface
Army.fxml | army editor
ArmyImport.fxml | army import dialog
Datasheets.fxml | datasheet viewer
AutoBattle.fxml | auto-battle resolution interface
BattleShock.fxml | battle-shock testing dialog
BattleLog.fxml | battle log viewer
MissionCard.fxml | mission card display and resolution dialog
EditorStratagemTarget.fxml | stratagem target selection dialog
RuleEditor.fxml | custom rule editing interface

These files are loaded and controlled by their corresponding controllers.

---

# Database

## Type

SQLite

## Schema Location
`src/main/resources/sql/001_schema.sql`

## Features

- annotation-driven ORM mapping
- automatic schema generation support
- generic CRUD support through `Dao`
- transaction management
- foreign-key enforcement and SQLite PRAGMA initialization
- persistent storage for game data
- CSV seed import support

---

# Build & Dependency Management

Project uses **Maven**.

### Key Dependencies

- Java 21
- JavaFX Controls
- JavaFX FXML
- SQLite JDBC
- Jackson Core / Annotations / Databind
- JUnit 5

---

# Application Entry Point

`Main.java`

### Responsibilities

- generating the SQL schema file
- executing SQL scripts from `src/main/resources/sql/`
- loading built-in DSL rules from `src/main/resources/dsl/`
- importing default CSV seed data into SQLite
- launching the JavaFX application
- loading `MainUI.fxml`
- displaying the main window through `FixedAspectView`

---

# Design Patterns Used

## Layered Architecture

Separates the system into:

- UI layer
- view model / helper layer
- business logic layer
- data access layer

This improves maintainability and modularity.

---

## Repository Pattern

Encapsulates database access and separates persistence logic from business logic.

---

## Service Pattern

Centralizes application logic and coordinates system operations.

---

## ViewModel Pattern

Separates UI-facing presentation data from database entities and runtime domain objects.

---

## Aggregate-based Data Loading

Uses aggregate objects such as `ArmyAggregate` and `DatasheetAggregate` to bundle related records into higher-level domain structures.

---

## Annotation-driven ORM

Custom annotations automatically map Java classes to database tables and support SQL generation with reduced boilerplate.

---

## DSL / Rule Engine Pattern

The project includes a VM-backed DSL rule system that compiles custom scripts into executable instructions and applies them dynamically during combat.

---

## Snapshot-based History Tracking

Battle logs and state snapshots are recorded through snapshot models and services to support logging and reversible state history.
