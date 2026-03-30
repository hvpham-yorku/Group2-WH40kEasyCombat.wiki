## Implemented Features (Current Progress)

### Application Startup and Bootstrap
- Loading screen during application startup
- Automatic runtime directory and bundled resource preparation
- Automatic SQLite database selection and schema initialization
- Built-in DSL rule loading during startup
- Starter CSV seed import for first-run or missing-data setup

### Army Management
- Create, update, delete, load, and favorite saved armies
- Build army bundles containing detachments, units, and wargear
- Load saved armies back into the army editor
- Import saved armies into game setup and combat flows
- Import army lists from pasted **WH40K App** export text
- Validate army state, including faction and detachment selection, point limits, warlord rules, and enhancement uniqueness

### Datasheet and Army Editing
- Search and filter unit datasheets
- Build editable army units directly from datasheet data
- Configure model counts, wargear selections, and enhancements in the army editor
- Render unit stat lines, battlefield roles, and datasheet summaries
- View datasheet details including abilities, keywords, costs, composition, and wargear
- Display melee and ranged weapon profiles in datasheet and combat-related views

### Game Setup and Mission System
- Dedicated **Game Setup** screen before battle start
- Select battle size, primary mission, and round limit
- Configure secondary missions for both players
- Support **Tactical** and **Fixed** secondary mission modes
- Swap attacker and defender army roles before starting a match
- Draw, track, complete, and abandon mission cards during gameplay
- Maintain mission session state across the battle UI

### Game Combat System
- Main battle UI for runtime game management
- Import armies for both attacker and defender sides
- Runtime battle-state management through `GameEngine` and `CombatService`
- Player turn management and active-player switching
- Phase progression across command, movement, shooting, charge, and fight
- Command Point (CP) tracking
- Victory Point (VP) tracking
- Stratagem selection and usage validation
- Battle-shock testing workflow and state updates
- Battle log display for turn events and combat results

### Auto-Battle and Combat Resolution
- Dedicated **Auto Battle** screen for attack resolution
- Support shooting, reaction shooting, and fight-phase auto-battle modes
- Weapon selection for attacking units
- Optional rule selection and attack-condition toggles
- Damage allocation and pending-damage resolution
- Casualty updates and destroyed-model tracking
- Fight order handling and fight-phase sequencing
- Reusable combat calculation services for dice, shooting, charge, and battle-shock logic

### Rule Editor and DSL / VM Rule System
- Functional **Rule Editor** for custom combat-rule definitions
- Visual rule-building support for modifiers, rerolls, and conditional effects
- VM-backed DSL compilation and execution through `RuleCompiler`, `RuleVM`, and `VMService`
- Load built-in `.rule` files from the `resources/dsl` folder
- Store, reload, import, export, and delete custom editor rules
- Apply custom rules dynamically during combat through the editor rule runtime
- Support optional rule activation and stratagem-target selection workflows

### Static Data and External Content
- Load datasheet and army aggregate data from SQLite
- Cache static data in memory for faster access
- Reload cached data after create, update, and delete operations
- Import default seed data from CSV files
- Load structured rules content from JSON files
- Load primary and secondary mission definitions from text resources
- Track last-update information on the main UI
- Fetch Warhammer Community news links for display
- Validate and import Wahapedia CSV data for data refresh workflows

### Logging and Snapshot Support
- Record battle-log entries during gameplay
- Store state snapshots and log snapshots
- Support undo-style restoration to previous saved battle states
- Maintain in-memory snapshot history for battle progression tracking

### Database Layer
- SQLite database integration
- Custom DAO system
- Annotation-based ORM-style mapping
- Transaction management
- Automatic schema generation using model annotations
- Schema initialization using SQL scripts
- Aggregate repositories for multi-table data loading
- CSV-to-SQLite import pipeline for static data seeding

### Testing
- Static data loading tests
- Combat service tests
- Game engine tests
- VM / DSL execution tests
- Auto-battle service tests
- Calculation and dice-service tests
- Mission session tests
- Rule editor and editor-rule application tests
- Battle-shock service tests
- Snapshot service tests
- Army import service tests
- Database-backed repository and service verification tests
