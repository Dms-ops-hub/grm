# Architecture

## In one paragraph

The website is a React app served as static files. It talks to one FastAPI server. The server stores everything in Supabase (database, sign-in and file storage), uses a language model hosted by Groq to classify complaints and answer questions, and searches a small set of policy documents that ship with the code. A background loop inside the same server checks deadlines every few minutes and moves late complaints up a level.

## System overview

```mermaid
flowchart LR
  U["Complainant"] --> W["Website<br/>React + Vite"]
  S["Department staff"] --> W
  W -->|"sign-in, file uploads"| SB[("Supabase<br/>Postgres, Auth, Storage")]
  W -->|"API calls with login token"| API["FastAPI server<br/>backend/main.py"]
  API --> SB
  API --> AG["Chat agent<br/>LangGraph"]
  AG --> LLM["Groq language model"]
  AG --> RAG["Policy search<br/>keyword + meaning"]
  RAG --> IDX[("Policy index<br/>rag/chroma_final")]
  RAG --> EMB["Embedding service"]
  API --> TR["Google Translate"]
  API --> MAIL["Brevo or SMTP email"]
  API --> SMS["Twilio SMS"]
  LOOP["Deadline monitor<br/>every 5 minutes"] --> SB
  API -.starts.-> LOOP
```

## Code map

| Path | What it does |
|---|---|
| `backend/main.py` | All API routes (about 50), start-up, CORS, submit and status logic |
| `backend/middleware/auth.py` | Checks the Supabase login token, loads the role, caches it for 30 seconds |
| `backend/agent/graph.py` | Builds the chat agent's steps |
| `backend/agent/nodes/` | One file per step (condense, check context, severity, department, retrieve, answer) |
| `backend/agent/nodes/router.py` | Fixed rules: severity to level, hours per level, next level |
| `backend/agent/llm.py` | Chooses Groq or a local Ollama model |
| `backend/sla/` | Resolution deadline rules, working days and holidays |
| `backend/utils/sla_monitor.py` | The background loop |
| `backend/utils/` | Reports (PDF), notifications, phone codes, translation, audit log |
| `backend/database/` | Numbered SQL files, run by hand in Supabase |
| `agents/escalation/` | Emails and SMS for High complaints |
| `rag/` | Policy documents, index and search |
| `frontend/src/pages/` | One file per page |
| `frontend/src/services/` | API client, Supabase client, offline queue |
| `deploy/hf-embed-space/` | Small service that turns text into vectors |

## Roles and levels

- `user`: files and tracks complaints.
- `admin`: department staff. Each has a department (HR, IC, CRM, CSD, ESG, Investors) and a level.
- `super_admin`: sees everything, invites staff, reads the audit log.

```mermaid
flowchart LR
  L1["L1<br/>48 hours"] --> L2["L2<br/>24 hours"] --> L3["L3<br/>12 hours"] --> H["HEAD<br/>4 hours"]
  M["Medium complaint"] --> L1
  HI["High complaint"] --> L2
  LO["Low complaint"] --> BOT["Chatbot answer"]
  BOT -->|"File it anyway"| L1
```

## Filing a complaint

```mermaid
sequenceDiagram
  participant P as Person
  participant W as Website form
  participant A as API
  participant T as Translate
  participant M as Language model
  participant D as Supabase
  P->>W: Fill in the form
  W->>A: POST /api/agents/check-complaint
  A->>M: Is there enough detail?
  A-->>W: At most 2 follow-up questions
  W->>A: POST /submit-complaint
  A->>T: Translate to English
  A->>M: Severity
  A->>M: Department
  alt Low and not "file it anyway"
    A-->>W: Policy answer, nothing stored
  else Medium, High or file anyway
    A->>D: Insert complaint with level and deadlines
    A->>D: In-app notifications
    A-)P: Confirmation email
    A-)D: Policy recommendation, added later
    A-->>W: Tracking ID
  end
```

If the severity check fails, the complaint is filed as Medium instead of Low, so that a person sees it (`main.py:1323`). In practice the department check usually fails at the same moment, and then nobody is told; see [bug 3](BUGS.md#bug-3).

When the chatbot already triaged the message, it signs its decision. The form sends that signature back, and the server skips the second classification only if the signature is valid and the text is unchanged (`main.py:336-367`).

## The chat agent

```mermaid
flowchart TD
  S(["Message, translated to English"]) --> C["Condense<br/>rewrite as a full question"]
  C --> X{"Enough context?"}
  X -->|no| Q["Ask one question"] --> E(["Reply"])
  X -->|yes| V{"Intent and severity"}
  V -->|"question, or Low"| R["Search policies"] --> G["Write the answer"] --> E
  V -->|"Medium or High"| D["Pick department"] --> F["Offer the complaint form"] --> E
```

One message usually needs four model calls, one after another. The agent never creates a complaint itself. It only tells the website to open the form.

Some words are decided by fixed rules before the model is asked: harassment terms go to the Internal Committee as High, site-safety terms are High, and share-related terms go to Investors (`classify_severity.py`, `classify_department.py`). The rules match parts of words; see [bug 10](BUGS.md#bug-10).

The website has two chat windows that use the same routes: the small one in the corner (`components/Chatbot.jsx`, signed-in people only) and the full page `/assistant` (`pages/PolicyAssistant.jsx`, open to everyone). The small one also asks the complaint form's follow-up questions.

## Policy search

The documents are 41 text files in `rag/data/okf_policies`. The ready-made index in `rag/chroma_final` holds 746 pieces of text from them.

1. Keyword search (BM25) over the pieces. This index is built in memory when the server starts.
2. Meaning-based search in `rag/chroma_final`, using a local model if installed, otherwise the embedding service.
3. Both lists are merged by rank, with meaning-based results weighted 1.5.
4. The top four chunks go to the model with an instruction to answer only from them.

If the embedding service fails, search uses keywords only for 60 seconds, then tries again.

## Working a complaint

```mermaid
stateDiagram-v2
  [*] --> HUMAN_HANDLING: Medium, High or handed over
  HUMAN_HANDLING --> Investigating: staff update
  HUMAN_HANDLING --> Resolved
  Investigating --> Resolved
  Investigating --> PendingRejection: L1, L2 or L3 wants to reject
  PendingRejection --> Rejected: HEAD agrees
  PendingRejection --> Investigating: HEAD disagrees
  Investigating --> Rejected: HEAD or super admin
  Resolved --> Open: reopened
  Open --> Investigating
```

"Pending rejection" is not a real database status. It is stored as `Investigating` with a text marker at the start of `resolution_reason` (`main.py:1680-1689`) and translated back when read.

## Deadlines

There are two separate clocks.

| Clock | Column | Set by | When it runs out |
|---|---|---|---|
| Level timer | `sla_deadline` | `router.py` (48, 24, 12, 4 hours) | Moves up one level |
| Resolution deadline | `resolve_by` | Rules in the `sla_policies` table | Moves straight to HEAD |
| Final limit | `final_resolve_by` | 45 working days | Alerts HEAD and super admins |

```mermaid
flowchart TD
  T(["Every 5 minutes"]) --> A["Find HUMAN_HANDLING complaints<br/>past the level timer"]
  A --> B["Move up one level, notify"]
  B --> C["Fill in missing resolution deadlines"]
  C --> D["Send 50% and 75% reminders"]
  D --> E{"Past resolve_by?"}
  E -->|yes| F["Move to HEAD, notify"]
  E -->|no| T
  F --> T
```

## Data model

```mermaid
erDiagram
  users ||--o{ grievances : files
  users ||--o{ notifications : receives
  users ||--o{ chat_sessions : owns
  chat_sessions ||--o{ chat_messages : contains
  grievances ||--o{ feedback : gets
  grievances ||--o{ notifications : "is about"
  sla_policies ||--o{ grievances : "sets deadline for"
  users {
    uuid user_id
    text role
    text department
    text admin_tier
    bool is_active
    bool phone_verified
  }
  grievances {
    uuid grievance_id
    uuid user_id
    text severity
    text department
    text status
    text assigned_tier
    timestamptz sla_deadline
    timestamptz resolve_by
    timestamptz final_resolve_by
    jsonb escalation_history
    jsonb rag_recommendation
  }
  feedback {
    uuid id
    int rating
  }
```

Also present: `audit_logs`, `holidays` and `grievance_states` (left over from an older chat design).

## Routes

| Group | Routes | Who |
|---|---|---|
| Health | `/`, `/health`, `/api/agents/warmup` | Anyone |
| Chat and forms | `/api/agents/chat`, `/api/agents/check-complaint` | Anyone |
| Tracking | `/api/track/{id}` | Anyone with the ID |
| Complaints | `/submit-complaint`, `/api/grievances/chatbot-handoff`, `/api/grievances/{id}/report`, `/api/feedback` | Signed in |
| Chat history | `/api/chat/*` | Signed in |
| Profile, phone, notifications | `/api/profile/*`, `/api/phone/*`, `/api/notifications*` | Signed in |
| Dashboard | `/api/admin/complaints`, `export`, `trends`, `metrics`, `insights`, `update-status`, `escalate`, `report`, `recommendation` | Staff |
| Administration | `/api/admin/users*`, `audit-logs`, `dept-category-distribution`, `evaluation-metrics`, delete complaint | Super admin |

## Website

- React 19, Vite 7, Bootstrap. English, Hindi and Kannada, with the texts in `public/locales/`.
- `/` and `/grm` show the admin dashboard to department staff, a personal start page to signed-in people and the landing page to everyone else.
- Filing, the dashboard and the tracking page need sign-in in the website. The tracking API itself does not.
- Old links such as `/residential/…`, `/bengaluru` and `/simulation` are sent to the start page.
- Installable as an app, with a service worker that caches files.
- If the browser is offline, a complaint is kept in the browser and sent later (`services/offlineQueue.js`).
- It talks to Supabase directly for sign-in, sign-up and file uploads. Everything else goes through the API.

## Deployment

```mermaid
flowchart LR
  G["Push to main"] --> B["GitHub Actions<br/>azure.yml"]
  B --> R["Container registry"]
  G --> F["GitHub Actions<br/>azure-frontend.yml"]
  F --> ST["Static website<br/>on Blob Storage"]
  R --> P["Platform repo<br/>deploy script, run by hand"]
  P --> C["Container App<br/>1 copy, 0.25 CPU, 0.5 GB"]
```

The server must stay at one copy. Phone codes and the user cache are in memory, and the deadline loop runs inside it.

## Settings

| Setting | Needed | For |
|---|---|---|
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Yes | Database. The server will not start without them |
| `GROQ_API_KEY`, `GROQ_MODEL` | Yes | Classification, chat, voice |
| `FRONTEND_URL` | Yes | Allowed website address and links in emails |
| `BREVO_API_KEY`, `EMAIL_FROM` or `SMTP_*` | For email | Without them, emails are only written to the log |
| `TWILIO_*` | For SMS | Phone codes and alerts |
| `EMBED_URL`, `EMBED_KEY`, `HF_TOKEN` | Optional | Meaning-based policy search |
| `REQUIRE_PHONE_VERIFIED` | Optional | Only verified phones may file |
| `SLA_HOLIDAY_LOCATION` | Optional | Which holidays count, default `KA` |
| `LLM_PROVIDER`, `OLLAMA_*` | Optional | Use a local model |
| `VITE_API_BASE_URL`, Supabase public values | Yes, at build | Website |

## Run it locally

```bash
pip install -r requirements.txt
uvicorn backend.main:app --reload --port 8000
```

```bash
cd frontend && npm install && npm run dev
```

Copy `backend/.env.example` and `frontend/.env.example` to `.env` first, and run the SQL files in order (see `backend/database/README.md`).
