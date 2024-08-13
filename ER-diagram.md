```mermaid
erDiagram
  users {
    int id PK
    string name
    boolean role
    timestamp created_at
    timestamp updated_at
    timestamp discard_at
    int theme_id FK
  }
```