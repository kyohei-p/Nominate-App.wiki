```mermaid

erDiagram
users ||--o{ seminars: ""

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
```