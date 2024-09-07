```mermaid

erDiagram
users ||--|{ user_seminars: ""
seminars ||--|{ user_seminars: ""

    users {
        int id PK
        string name
        string email
        string password
        boolean role
        datetime created_at
        datetime updated_at
    }

    seminars  {
        int id PK
        string theme
        datetime seminar_day 
        datetime created_at
        datetime updated_at
    }

    user_seminars  {
        int user_id
        int seminar_id
    }

```