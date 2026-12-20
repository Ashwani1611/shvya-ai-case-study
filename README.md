# SHVYA AI | Backend engineering case study

SHVYA AI is a sales CRM that helps teams manage leads, respond to WhatsApp conversations, and schedule follow-ups in one workspace. I designed, built, and deployed the backend.

## What I built

- **Multi-tenant CRM.** Modelled organizations, teams, pipelines, and leads in PostgreSQL and implemented organization-scoped access controls.
- **Messaging and booking.** Integrated the Meta WhatsApp Business API for inbound and outbound messaging and Google Calendar for meeting bookings.
- **Background processing.** Used Celery and Redis to process asynchronous work and schedule lead follow-ups.
- **Knowledge retrieval.** Used PostgreSQL and pgvector to support semantic search.
- **Deployment.** Containerized the application with Docker, managed database migrations, and integrated Amazon S3 for media storage.

## Architecture

This diagram shows the main responsibilities in an example lead follow-up.

```mermaid
flowchart LR
    WhatsApp["WhatsApp Business API"] --> CRM["Django CRM"]
    Team["Sales team"] --> CRM
    CRM --> Records[("PostgreSQL · organization-scoped CRM data")]
    CRM --> Queue[("Redis · job queue")]
    Queue --> Worker["Celery workers"]
    Worker --> Records
    Worker --> WhatsApp
    CRM --> Calendar["Google Calendar"]
```

## Example workflow

1. A prospect messages a business. The backend validates the incoming provider event and resolves the organization that owns the messaging account.
2. The CRM records the conversation against the lead in that organization's workspace.
3. Background work handles qualification and follow-up scheduling. Retry handling and deduplication help avoid processing the same inbound message twice.
4. A sales team member can review the conversation in the CRM and use the calendar integration to schedule a meeting.

## Engineering decisions

| Decision | Why |
| --- | --- |
| Keep PostgreSQL authoritative for CRM records | The dashboard, API, and workers can use the same record of lead and conversation state. |
| Queue background work with Celery and Redis | Acknowledging inbound events stays separate from slower provider calls and scheduled follow-ups. |
| Keep semantic search in PostgreSQL with pgvector | Retrieval can use the relational data and organization scope alongside vector search. |

**Stack** · Python, Django, Django REST Framework, PostgreSQL, pgvector, Celery, Redis, Docker, and Amazon S3.

[GitHub profile](https://github.com/Ashwani1611) · [LinkedIn](https://www.linkedin.com/in/ashwani-kumar-52b453139/)
