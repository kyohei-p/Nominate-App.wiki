
erDiagram
  users {
    bigint id PK
    string name
    boolean role
    timestamp created_at
    timestamp updated_at
    timestamp discard_at
    bigint theme_id FK
  }