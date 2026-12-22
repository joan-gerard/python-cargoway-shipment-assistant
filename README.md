# Cargoway Shipment Assistant

A support assistant for Cargoway Logistics, a fictional parcel and freight client. Customers sign in with a code sent by email, ask where a shipment is, and get answers grounded in the client's ERP and policy documents.

I'm building this as my Forward Deployed Engineer practice project. The starting materials and problem framing come from [Dmytro Vasyliev](https://www.dvasyliev.com/)'s Udemy course [Forward Deployed Engineer Bootcamp: Ship AI for Real Clients](https://www.udemy.com/course/forward-deployed-engineer-bootcamp-ship-ai-for-real-clients/). The code in this repo is my own work as I take the pilot from discovery to a running assistant.

## What it covers

- **Shipment status** — look up a customer's own shipments in the legacy ERP
- **Policy questions** — answer from Cargoway's delivery documents, with the source named
- **Late-delivery refunds** — draft a refund for staff approval; the assistant never moves money on its own
- **Human hand-off** — pass hard or unhappy conversations to a person with a short summary

Client constraints I work with: the ERP has no API, the help desk is rate-limited, carrier data arrives as a nightly CSV, and every refund still needs a staff member.

## Current status

The repo starts with the client materials: discovery notes, ERP schema, mock systems, policies, chat UI, and eval fixtures. The FastAPI app lives in `app/` and is filled in as the pilot is built.

## Prerequisites

- Python 3.13
- [uv](https://docs.astral.sh/uv/)
- [Docker](https://www.docker.com/)

## Local setup

Install Python dependencies:

```bash
uv sync
```

Start the client's mock systems (ERP database, help desk, payments, carrier files, local mail):

```bash
docker compose up -d
```

| Service | URL |
|---|---|
| ERP (Postgres) | `localhost:5434` |
| Mocks | [http://localhost:8100](http://localhost:8100) |
| Local mailbox | [http://localhost:8025](http://localhost:8025) |

Once the FastAPI app is in place, start it with:

```bash
uv run uvicorn app.main:app --port 8000
```

When the assistant needs model keys, copy the example env file, add your OpenAI and Anthropic keys, and never commit the real file:

```bash
cp .env.example .env
uv run --env-file .env uvicorn app.main:app --port 8000
```

Open [http://localhost:8000](http://localhost:8000). After email sign-in is wired up, a demo customer is `emily@example.com`; the code arrives in the local mailbox.

## Repo layout

| Path | Purpose |
|---|---|
| `app/` | FastAPI application |
| `docs/` | Discovery notes, roadmap, and handover templates |
| `data/` | Policies, personas, conversations, and the assistant guide |
| `erp/` | Legacy ERP schema and seed data |
| `mocks/` | Help desk, payments, and carrier file mocks |
| `static/`, `templates/` | Chat UI, approvals, and pilot dashboard |
| `tests/` | Eval fixtures |
| `langfuse/` | Optional local tracing stack |
| `aws/`, `scripts/` | Deploy templates and cleanup helpers |
