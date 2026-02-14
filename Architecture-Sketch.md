```
                ┌────────────────────┐
                │      JavaFX UI     │
                │  (FXML + Controller)
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │      Service        │
                │ Combat / StaticData │
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │    Repository       │
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │        DAO          │
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │      SQLite DB      │
                └────────────────────┘
```
<img width="3535" height="3849" alt="system architecture" src="https://github.com/user-attachments/assets/c774a76c-3156-40e8-8557-633d9d68d8e0" />
