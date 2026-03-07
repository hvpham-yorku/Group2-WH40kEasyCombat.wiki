# Package Structure

## annotation

Custom ORM-style annotations used for automatic SQL generation and database mapping.

### Key Files

- `@Table` → maps a class to a database table  
- `@PK` → primary key definition  
- `@FK` → foreign key definition  
- `@Column` → column mapping  
- `@NotNull`, `@Unique`, `@Default` → column constraints  
- `@CompositePK` → composite primary keys  

Used by:

- `SqlGenerator`
- `JavaGenerator`

These utilities automatically generate SQL schema and reduce boilerplate database code.

---

## controller

Handles UI interaction logic.  
Each controller corresponds to an FXML view.

| Controller | Responsibility |
|------------|---------------|
MainUIController | application entry UI
GameUIController | combat screen logic
ArmyController | army editor and management
ArmyImportController | import army data
DatasheetsController | display datasheets and unit data
RuleEditorController | edit rules
WeaponEditorController | weapon editing
UnitAbilityController | ability management

Controllers communicate with the **service and manager layers**, not the database directly.

---

## db

Low-level database infrastructure.

| File | Responsibility |
|------|---------------|
Database | database connection management
Dao | generic CRUD operations
Tx | transaction management

This layer isolates SQL execution from the rest of the application.

---

## manager

Handles runtime game state management.

| Manager | Responsibility |
|--------|---------------|
CommandPointManager | command point tracking
GameStateManager | global battle state management
RoundManager | round progression
StratagemUseManager | stratagem usage tracking

Managers coordinate gameplay state during a combat session.

---

## model

### Static Data (Database entities)

Represents persistent game data stored in the database:

- Datasheets
- Weapons
- Abilities
- Factions
- Stratagems
- Detachments
- Enhancements

These classes are:

- mapped to database tables
- annotation-driven

---

### Runtime Instance Data

Located in: **model.instance**

Used during a running combat session.

| Class | Responsibility |
|------|---------------|
BattleState | current game state
Player | player state
UnitInstance | unit instance in battle
Phase | turn phase tracking
WeaponRow | weapon display data for combat

This data exists only during gameplay.

---

## repository

Acts as a data access abstraction layer.

Repositories:

- use DAO for SQL execution
- convert database records → model objects
- provide domain-specific queries

Examples:

- `ArmyRepository`
- `DatasheetsRepository`
- `AbilitiesRepository`
- `FactionsRepository`
- `StratagemsRepository`

Repositories isolate database access from business logic.

---

## service

Contains core business logic of the application.

Examples:

| Service | Responsibility |
|-------|---------------|
CombatService | combat calculations and battle logic
ArmyCrudService | army creation and persistence
ArmyPointService | army points calculation
ArmyValidationService | validate army configurations
DatasheetsFilterService | filter and search datasheets
StaticDataService | load static game data
StaticDataCrudService | manage persistent game data

Services act as the bridge between controllers and repositories.

---

## service.ruleservice

Handles parsing and processing of rule files.

Key classes include:

- `RuleMain`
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
ArmyUnitVM | army unit UI representation
GameArmyUnitVM | unit display during combat
GameStrategyVM | stratagem UI data
GameWeaponVM | weapon UI representation
DatasheetsRenderer | render datasheet content
DatasheetsPageLoader | load datasheet pages

ViewModels separate UI representation from database models.

---

## util

Utility tools used across the system.

| Class | Responsibility |
|------|---------------|
FixedAspectView | responsive scaling for JavaFX UI
CsvToSqliteImporter | import CSV data into SQLite
GameHtmlTextBuilder | build formatted text for UI
CostParser | parse unit point costs
SqlGenerator | generate SQL schema
JavaGenerator | generate model classes
IntListCodec | encode/decode integer lists
StringListCodec | encode/decode string lists
StatFormatter | format game statistics
SelectedUnitContext | shared UI selection state

---

## tools

Helper tools used for system setup.

| Tool | Responsibility |
|----|---------------|
SetupDatabase | initialize and prepare the SQLite database

---

# UI Structure

FXML UI files define the layout of the application interface.

| FXML File | Responsibility |
|----------|---------------|
MainUI.fxml | main menu
GameUI.fxml | combat interface
Army.fxml | army editor
armyImport.fxml | army import screen
Datasheets.fxml | datasheet viewer
RuleEditor.fxml | rule editing interface
WeaponEditor.fxml | weapon editing
UnitAbility.fxml | ability editor

These files are loaded and controlled by their corresponding controllers.

---

# Database

## Type

SQLite

## Schema Location
`src/main/resources/sql/001_schema.sq`


## Features

- annotation-driven ORM mapping
- automatic schema generation support
- transaction management
- persistent storage for game data

---

# Build & Dependency Management

Project uses **Maven**.

### Key Dependencies

- JavaFX
- SQLite JDBC

---

# Application Entry Point

`Main.java`

### Responsibilities

- launching the JavaFX application
- initializing the database
- loading `MainUI.fxml`

---

# Design Patterns Used

## Layered Architecture

Separates the system into:

- UI layer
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

## Annotation-driven ORM

Custom annotations automatically map Java classes to database tables and reduce SQL boilerplate.