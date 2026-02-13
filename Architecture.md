**The software follows a **layered architecture****:
> > UI (FXML + Controller)
> >         ↓
> > Service Layer
> >         ↓
> > Repository Layer (DAO)
> >         ↓
> > Database (SQLite)

**Internal Components**
> > Main
> > │
> > ├── Controllers
> > │       ├── MainUIController
> > │       ├── GameUIController
> > │       ├── ArmyController
> > │       ├── RuleEditorController
> > │       ├── RulesUIController
> > │       ├── UnitAbilityController
> > │       └── WeaponEditorController
> > │
> > ├── Services
> > │       ├── CombatService
> > │       └── StaticDataService
> > │
> > ├── Repositories
> > │       ├── UnitRepository
> > │       ├── ArmyRepository
> > │       ├── WeaponRepository
> > │       └── AbilityRepository
> > │
> > ├── Database Layer
> > │       ├── Database
> > │       ├── Dao
> > │       └── Tx
> > │
> > └── Model Layer
> >         ├── Static Data
> >         └── Runtime Instance Data

**External Component**
> > Resources
> > ├── FXML views
> > ├── CSS
> > └── SQL schema

**Dependency Flow**
> > FXML → Controller → Service → Repository → DAO → SQLite