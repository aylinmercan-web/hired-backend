# Hired Backend

Spring Boot backend for [Hired](https://github.com/aylinmercan-web/hired), an interview preparation app with 325 questions, timed mock interviews and coding exercises.

The frontend currently keeps progress in the browser. This backend adds user accounts and stores progress in a PostgreSQL database, so it is kept across devices.

**Status:** in progress · [Project board](https://github.com/users/aylinmercan-web/projects/4)

## Tech stack

| Area | Tools |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 4, Spring Web MVC, Spring Data JPA, Bean Validation |
| Database | PostgreSQL on Supabase |
| Migrations | Flyway |
| Monitoring | Spring Boot Actuator (`/actuator/health`) |

## Database

8 tables. Every record belongs to a user.

```mermaid
erDiagram
    users ||--o{ user_progress : "studies"
    users ||--o{ asked_reports : "reports"
    users ||--o{ answer_evaluations : "gets"
    users ||--o{ study_days : "logs"
    users ||--o{ consents : "gives"
    users ||--o{ job_preps : "plans"
    users |o--o{ questions : "owns (own questions)"
    questions ||--o{ user_progress : ""
    questions ||--o{ asked_reports : ""
    questions ||--o{ answer_evaluations : ""

    users {
        uuid id PK
        string email UK
        string password_hash
        string auth_provider
        string role
    }
    questions {
        string id PK
        uuid owner_id FK "null for built-in questions"
        string topic
        string type
        int frequency
        text question_text
        text answer_text
        string source
    }
    user_progress {
        uuid id PK
        uuid user_id FK
        string question_id FK
        int interval_step
        timestamp next_due
        int review_count
        int last_rating
        timestamp updated_at
    }
    asked_reports {
        uuid id PK
        uuid user_id FK
        string question_id FK
        string company_name
        timestamp asked_at
    }
    answer_evaluations {
        uuid id PK
        uuid user_id FK
        string question_id FK
        text answer_text
        int score
        text feedback
        timestamp created_at
    }
    study_days {
        uuid user_id PK, FK
        date day PK
        int review_count
    }
    consents {
        uuid id PK
        uuid user_id FK
        string type
        string text_version
        timestamp granted_at
        timestamp revoked_at
    }
    job_preps {
        uuid id PK
        uuid user_id FK
        string title
        text job_text
        text skills_required
        text skills_matched
        date interview_date
        timestamp created_at
    }
```

A designed version of the diagram is in [docs/er-diagram.png](docs/er-diagram.png).

## Running locally

1. Copy `.env.example` to `.env` and fill in your database connection details. `.env` is ignored by Git, so your password never reaches GitHub.
2. Run the app:

```bash
./mvnw spring-boot:run      # macOS / Linux
mvnw.cmd spring-boot:run     # Windows
```

3. Check the connection at http://localhost:8080/actuator/health. It should return `{"status":"UP"}`.

## Author

**Aylin Mercan**: Language instructor and junior developer
[LinkedIn](https://www.linkedin.com/in/aylin-mercan-7ab5a9249) · [GitHub](https://github.com/aylinmercan-web)
