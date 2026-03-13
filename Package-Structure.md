# Package Structure

## aggregate

Aggregate classes combine related domain data from multiple tables into higher-level read/write models.

### Key Files

- `ArmyAggregate` → groups a saved army with its detachments, units, and wargear  
- `ArmyWriteAggregate` → write model used when creating or updating an army bundle  
- `DatasheetAggregate` → groups a datasheet with related models, wargear, abilities, keywords, options, costs, and other linked records  

Used by:

- `ArmyCrudService`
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
MainUIController | main menu navigation and screen switching
GameUIController | combat screen logic, round flow, CP updates, and stratagem usage
ArmyController | army editor, save/load flow, faction and detachment selection
ArmyImportController | import a saved army into the combat screen
DatasheetsController | display datasheets, filtering, and unit details
RuleEditorController | rule editing screen shell and navigation
WeaponEditorController | weapon editing screen shell and navigation
UnitAbilityController | unit ability editing screen shell and navigation

Controllers communicate with the **service, manager, and helper layers**, not the database directly.

---

## controller.helper

Provides shared controller-side helpers to reduce duplicated UI setup and loading logic.

| Helper | Responsibility |
|--------|---------------|
ArmyControllerDataHelper | load factions, detachments, enhancements, saved armies, and unit tree data for the army editor
ArmyEditorControllerHelper | reset editor state and apply loaded army data into the UI
DatasheetsPageControllerHelper | load master datasheet data and apply page filters
DatasheetsRenderHelper | render datasheet details, text blocks, and weapon tables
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

Handles runtime game-state coordination and editor-side state operations.

| Manager | Responsibility |
|--------|---------------|
ArmyBuilderManager | add/remove/sort army units, calculate points, validate army state, and manage warlord/enhancement rules
CommandPointManager | parse, add, spend, and validate command points
RoundManager | manage round progression and CP changes for both sides
StratagemUseManager | validate stratagem usage and build the result shown in combat UI

Managers coordinate gameplay and in-memory state during an editor or combat session.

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

### Runtime Instance Data

Located in: **model.instance**

Used during a running combat session.

| Class | Responsibility |
|------|---------------|
BattleState | current battle state, active player, round, phase, and score data
ArmyInstance | runtime representation of an army in battle
Player | player identity used in battle-state operations
UnitInstance | runtime unit instance in combat
UnitModelInstance | per-model runtime data inside a unit
Phase | battle phase tracking
WeaponProfile | runtime weapon profile used in combat and datasheet rendering
StratagemInstance | runtime stratagem data used by the combat UI

This data exists only during gameplay.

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

Contains core business logic of the application.

Examples:

| Service | Responsibility |
|-------|---------------|
CombatService | manage live battle state, rounds, phases, armies, CP, and VP
ArmyCrudService | create, update, delete, and favorite army bundles
ArmyEditorService | build write bundles, load saved armies, and transform datasheets into editable army units
GameArmyImportService | convert saved armies into runtime combat view models and load available stratagems
StaticDataService | load, cache, reload, and expose datasheet and army aggregate data from SQLite

Services act as the bridge between controllers and repositories.

---

## service.ruleservice

Handles parsing and processing of rule files.

Key classes include:

- `RuleMain`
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
GameArmyImportVM | packaged imported army data for the combat screen
GameArmyUnitVM | unit display model during combat
GameStrategyVM | stratagem display model during combat

ViewModels separate UI representation from database models.

---

## util

Utility tools used across the system.

| Class | Responsibility |
|------|---------------|
FixedAspectView | aspect-ratio-preserving JavaFX scene switching
CsvToSqliteImporter | import CSV seed data into SQLite
GameHtmlTextBuilder | build formatted HTML-like UI text
CostParser | parse datasheet point-cost tiers
CostTier | structured cost tier data used by army-building logic
SqlGenerator | generate SQL schema from annotated model classes
JavaGenerator | generate repository CRUD boilerplate from model classes
IntListCodec | encode/decode integer lists
StringListCodec | encode/decode string lists
StatFormatter | build formatted unit stat lines
FxReflectionHelper | JavaFX reflection helper utilities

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
MainUI.fxml | main menu
GameUI.fxml | combat interface
Army.fxml | army editor
ArmyImport.fxml | army import dialog
Datasheets.fxml | datasheet viewer
RuleEditor.fxml | rule editing interface
WeaponEditor.fxml | weapon editing interface
UnitAbility.fxml | ability editing interface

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
- Jackson Databind
- JUnit 5

---

# Application Entry Point

`Main.java`

### Responsibilities

- generating the SQL schema file
- executing SQL scripts from `src/main/resources/sql/`
- importing default CSV seed data into SQLite
- launching the JavaFX application
- loading `MainUI.fxml`
- applying `application.css`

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