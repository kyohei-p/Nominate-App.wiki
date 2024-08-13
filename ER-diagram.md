```mermaid
erDiagram
  users {
    int id PK
    string name
    string role  // 参加者(participant)または主催者(organizer)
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
