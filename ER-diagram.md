```mermaid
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
        int user_id FK -- users
        int seminar_id FK -- seminars
        timestamp created_at
        timestamp updated_at
        timestamp discard_at
    }
```