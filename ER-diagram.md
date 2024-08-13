```mermaid
users ||--o{ seminars : "1人のユーザーは複数の勉強会に参加する"
seminars ||--o{ users : "1つの勉強会には複数のユーザーが参加する"

erDiagram
  users {
    int id PK
    string name
    boolean role
    timestamp created_at
    timestamp updated_at
    timestamp discard_at
  }

  seminars  {
    int id PK
    string theme
    datetime seminar_day 
    timestamp created_at
    timestamp updated_at
    timestamp discard_at
  }

  user_seminars {
    int id PK
    int user_id FK
    int seminar_id FK
    timestamp created_at
    timestamp updated_at
    timestamp discard_at
  }
```
