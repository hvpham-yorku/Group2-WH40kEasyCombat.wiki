## Implemented Features (Current Progress)

### Army Management
- Create, update, delete, and favorite saved armies
- Build army bundles containing detachments, units, and wargear
- Load saved armies back into the army editor
- Import saved armies into the combat screen
- Validate army state, including point limits, warlord rules, and enhancement uniqueness

### Unit & Weapon Management
- Build editable army units from datasheet data
- Configure model counts, wargear selections, and enhancements in the army editor
- Display melee and ranged weapon profiles in datasheet and combat views
- Render unit stat lines and unit role information
- Rule, weapon, and ability editor screens are present, but some editing actions are currently **partially implemented / temporarily disabled** after schema changes

### Game Combat System
- Game UI for battle management
- Import armies for both Blue and Red sides
- Runtime battle-state management through `CombatService`
- Player turn and active-army switching
- Command Point (CP) tracking
- Round progression and CP updates for both sides
- Stratagem selection and usage validation

### Datasheet Viewing
- Search and filter unit datasheets
- View datasheet details including abilities, keywords, costs, composition, and wargear
- Display melee and ranged weapon tables
- Render formatted text blocks for rules and descriptions

### Static Data Service
- Load datasheet and army aggregate data from SQLite
- Cache static data in memory for faster access
- Reload cached data after create, update, and delete operations
- Import default seed data from CSV files
- Load structured rules content from JSON files through the rule service

### Database Layer
- SQLite database integration
- Custom DAO system
- Annotation-based ORM-style mapping
- Transaction management
- Automatic schema generation using model annotations
- Schema initialization using SQL scripts
- Aggregate repositories for multi-table data loading

### Testing
- Static data loading tests
- Database-backed test setup for repository and service verification
- Persistence and bundle-loading verification tests
- Some older repository and validation tests exist but are currently being migrated after schema updates