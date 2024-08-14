```mermaid

erDiagram
users ||--|{ user_seminars: ""
seminars ||--|{ user_seminars: ""

    users {
        int id PK
        string name
        boolean role
        timestamp created_at
        timestamp updated_at
        timestamp discard_at
        int seminar_id FK
    }

    seminars  {
        int id PK
        string theme
        datetime seminar_day 
        timestamp created_at
        timestamp updated_at
        timestamp discard_at
    }

    user_seminars  {
        int user_id
        int seminar_id
    }

```