# Clean-up

Nothing here changes behaviour. Items are safe to do one at a time.

## Files that can go

| File | Why |
|---|---|
| `backend/agent/nodes/classify.py`, `followup.py`, `intake.py`, `severity.py` | Old chat design. Nothing imports them |
| `frontend/src/pages/Lodge.jsx` | Empty file |
| `frontend/src/pages/Login.jsx`, `Register.jsx` | No route leads to them. `Login.jsx` only stores a flag in the browser and does not sign anyone in. `Register.jsx` asks for an Aadhaar number and does nothing with it |
| `backend/routes/classify.py` | A second `/classify` route that is never added to the app |
| `backend/test_sms.py` | One-off script that sends a real SMS. Its name makes test tools pick it up |
| `frontend/public/confusion.png`, `classdist.png`, `purva_hero_bg.jpg` | Nothing uses them. The first two are model training charts, published with the website |
| `frontend/public/vite.svg`, `src/assets/react.svg` | Starter template files |
| `render.yaml`, `.github/workflows/keep-render-awake.yml` | For the previous host. The workflow still runs every 10 minutes |
| `backend/database/migration_grievance_states.sql`, `grievance_state.py` | Imported by `main.py` but never called. Check the table is empty first |

## Unused code

| Where | What |
|---|---|
| `backend/main.py:28-42`, `184-248` | Commented-out local model code, its empty stand-ins (`tokenizer`, `model`, `MODELS_READY`) and two unused label maps |
| `backend/main.py:46-80` | Unused imports: `require_role`, `load_grievance_state`, `save_grievance_state`, `ESCALATION_CHAIN`, `create_notification` |
| `backend/agent/nodes/department_router.py` | `_create_grievance`, `_find_admin`, `_send_notifications`, `_create_in_app_notifications`, `_generate_rag_recommendations_async`. The step no longer creates complaints |
| `backend/agent/edges/routing.py` | `route_after_classify`, `route_after_analyze` |
| `rag/query_data.py` | `deduplicate_results` |
| `backend/agent/nodes/classify_department.py:225-351` | 127 lines after a `return`. They can never run |
| `backend/agent/nodes/retrieve.py:17` | `_rewrite_query` |
| `backend/main.py:1029`, `agents/intent/intent.py` | The `/api/agents/classify` route and its keyword list. The website never calls them |
| `backend/main.py:2237`, `2435` | The addresses `/api/chat/session/latest` and `/api/profile/avatar`. No page calls them, so nobody can upload a profile picture |
| The three `Lodge*.jsx` forms | `sendToChat`, and the `queryRedirect` message block, which can never appear |
| `frontend/src/pages/Index.jsx:10` | `adminUser` does not exist in the sign-in context, so it is always empty |
| `frontend/package.json` | `i18next`, `react-i18next`, `i18next-http-backend` and `i18next-browser-languagedetector`. The app has its own `i18n.js` |

The header comment of `department_router.py` still says it creates complaints and sends emails. It does not.

## Repeated code

| What | Copies |
|---|---|
| Complaint form pages | `LodgeInternal.jsx`, `LodgeExternal.jsx`, `LodgeContract.jsx`: about 350 lines each and mostly the same |
| `_get_supabase()` | 4 |
| Emoji and space cleaner | `main.py:1199` and `department_router.py` |
| Department list | `main.py:269`, `main.py:921`, `router.py` |
| Level ranking | `main.py:446` and `main.py:1981` |
| Model call with retry and JSON parsing | One copy in each classifier step |
| The whole chat (messages, voice, history, complaint button) | `Chatbot.jsx` and `PolicyAssistant.jsx`. They have drifted apart: only one has "Speak to a Human", only the other can rename and delete chats |
| Department steps in the chat agent | `graph.py` adds the same function six times, once per department |
| Who may act on a complaint | `canAdminGenerateReport` and `canAdminUpdateTicket` in `AdminDashboard.jsx:78-99` |

## Structure

- `backend/main.py` is about 2,500 lines. Split it into route files: complaints, admin, chat, profile, notifications.
- `frontend/src/pages/AdminDashboard.jsx` is about 2,300 lines. Split out the ticket panel, filters and status dialog.
- `update_grievance_status` is about 320 lines and handles three different actions. Move the rejection approval into its own functions.
- Mixed `print` and `logging`. Use `logging` only. `LodgeContract.jsx:108` also prints each complaint in the browser console.
- `@app.on_event("startup")`, `meta.dict()` and `req.dict()` are deprecated in the current FastAPI and Pydantic versions.
- Two `requirements.txt` files (root and `backend/`). The README says the one in `backend/` is out of date. Delete it.
- `README.md`, `HANDOVER.md` and `render.yaml` still describe the old hosts (Vercel and Render). The app now runs on Azure; see `deploy/AZURE.md`.
- The service worker has a cache rule for `http://localhost:8000`, which never matches on the live site (`vite.config.js:106`).
