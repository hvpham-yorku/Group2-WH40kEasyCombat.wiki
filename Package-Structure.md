# Package Structure

## annotation

Custom ORM-style annotations used for automatic SQL generation.

### Key Files

- `@Table` → maps class to DB table  
- `@PK` → primary key  
- `@FK` → foreign key  
- `@Column` → column mapping  
- `@NotNull`, `@Unique`, `@Default`  

Used by:

- `SqlGenerator`  
- `JavaGenerator`  

---

## controller

Handles UI interaction logic.  
Each controller is mapped to an FXML file.

| Controller | Responsibility |
|------------|---------------|
MainUIController | application entry UI
GameUIController | combat screen logic
ArmyController | army configuration
RulesUIController | display rules
RuleEditorController | edit rules
WeaponEditorController | weapon editing
UnitAbilityController | ability management

---

## db

Low-level database infrastructure.

| File | Responsibility |
|------|---------------|
Database | DB connection management
Dao | generic CRUD operations
Tx | transaction management

---

## model

### Static Data (Database entities)

Represents persistent game data:

- Units  
- Weapons  
- Abilities  
- Factions  
- Detachments  
- Keywords  

These classes are:

- DB mapped  
- Annotation driven  

---

### Runtime Instance Data

Located in: **model.instance**

Used for the actual combat session.

| Class | Responsibility |
|-------|---------------|
BattleState | current game state
Player | player state
UnitInstance | unit in battle
Phase | turn phase tracking

---

## repository

Acts as a data access abstraction.

Each repository:

- Uses DAO  
- Converts DB data → Model  
- Provides domain-specific queries  

Example:

`UnitRepository` → load units by faction

---

## service

Contains business logic.

### CombatService

- combat resolution  
- phase transitions  
- rule application  

### StaticDataService

- loads game data from DB  
- provides cached access to UI  

---

## util

Utility tools used across the system.

| Class | Responsibility |
|-------|---------------|
FixedAspectView | responsive scaling for JavaFX
SqlGenerator | generate SQL from annotations
JavaGenerator | generate model from schema
IntListCodec | DB list conversion
StringListCodec | DB list conversion
SelectedUnitContext | shared UI state

---

# UI Structure

FXML files:

- `MainUI.fxml` → main menu  
- `GameUI.fxml` → combat screen  
- `Army.fxml` → army editor  
- `RulesUI.fxml` → rules viewer  
- `RuleEditor.fxml` → rule editing  
- `WeaponEditor.fxml` → weapon editing  
- `UnitAbility.fxml` → ability editor  

These files are loaded and controlled by their corresponding controllers.

---

# Database

## Type

SQLite

## Schema Location

resources/sql/001_schema.sql


## Features

- auto schema generation support  
- annotation-driven mapping  
- transaction management  

---

# Build & Dependency Management

Project uses **Maven**

### Key Dependencies

- JavaFX  
- SQLite 

---

# Application Entry Point

`Main.java`

### Responsibilities

- launching the JavaFX application  
- loading `MainUI.fxml`  

---

# Design Patterns Used

## Layered Architecture

Separates:

- UI  
- business logic  
- data access  

---

## Repository Pattern

Encapsulates database access.

---

## Service Pattern

Centralizes game logic.

---

## Annotation-driven ORM

Reduces boilerplate SQL.



