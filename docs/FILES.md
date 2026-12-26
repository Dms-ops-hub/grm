# What each file does

One line for every code file. How the parts work together is in [ARCHITECTURE.md](ARCHITECTURE.md). Files marked "Not used" are explained in [CLEANUP.md](CLEANUP.md).

**Where to start:** `backend/main.py` for the server, `backend/agent/graph.py` for the chat, and `frontend/src/routes/AppRoutes.jsx` for the website.

## Server

| File | What it does |
|---|---|
| `backend/main.py` | All API routes, start-up, filing complaints, changing their status, start of the background loop |
| `backend/middleware/auth.py` | Checks who is signed in, loads the role, and asks for a verified phone number where that is needed |
| `backend/config/categories.py` | The list of complaint categories and severities |
| `backend/bootstrap_super_admin.py` | Run by hand once: creates the first super admin and the department admins |
| `backend/routes/classify.py` | Not used |

### Deadlines

| File | What it does |
|---|---|
| `backend/sla/policy.py` | Picks the deadline rule for a complaint |
| `backend/sla/calendar.py` | Counts days or working days, without holidays and weekly days off |
| `backend/sla/engine.py` | Works out the deadlines and warnings, and what a status change does to them |
| `backend/sla/store.py` | Loads the rules and holidays from the database and stamps new complaints |
| `backend/utils/sla_monitor.py` | The background loop: finds late complaints, moves them up a level and sends warnings |

### Helpers

| File | What it does |
|---|---|
| `backend/utils/notification_service.py` | Writes the notifications that people see in the website |
| `backend/utils/phone_otp.py` | Makes and checks the codes for confirming a phone number. They are kept in memory |
| `backend/utils/report_generator.py` | Makes the PDF reports of a complaint |
| `backend/utils/translator.py` | Translates texts that people wrote into English |
| `backend/utils/audit.py` | Writes the audit log without holding up the request |
| `backend/database/*.sql` | The database, in numbered steps. They are run by hand |
| `backend/database/grievance_state.py` | Not used |

## Chat agent

`graph.py` joins the steps. Each step is one file in `backend/agent/nodes/`, listed here roughly in the order in which they run.

| File | What it does |
|---|---|
| `backend/agent/graph.py` | Builds the chat from the steps below and runs it |
| `backend/agent/state.py` | The data that is passed from step to step |
| `backend/agent/edges/routing.py` | Decides which step comes next |
| `backend/agent/llm.py` | Chooses the AI service: Groq, or a local Ollama model |
| `backend/agent/nodes/condense_query.py` | Turns a follow-up message into a complete question |
| `backend/agent/nodes/check_context.py` | Decides whether the message is a question or a complaint, and whether there is enough detail |
| `backend/agent/nodes/ask_clarification.py` | Asks for the missing detail |
| `backend/agent/nodes/classify_severity.py` | Rates the message as low, medium or high. Fixed rules come first, then the model |
| `backend/agent/nodes/classify_department.py` | Picks the department. Fixed rules come first, then the model |
| `backend/agent/nodes/retrieve.py` | Finds policy texts for the question |
| `backend/agent/nodes/generate_response.py` | Writes the answer |
| `backend/agent/nodes/department_router.py` | Answers for the chosen department and offers to file the complaint |
| `backend/agent/nodes/router.py` | Fixed rules for level, hours and the next level. Also used outside the chat |
| `backend/agent/nodes/classify.py`, `followup.py`, `intake.py`, `severity.py` | Not used (an older design) |

## Escalation and policy search

| File | What it does |
|---|---|
| `agents/escalation/escalation_agent.py` | Decides who is told about a serious complaint |
| `agents/escalation/notifier.py` | Sends the emails and SMS |
| `agents/intent/intent.py` | A small list of keywords. Only for a route that the website does not call |
| `rag/query_data.py` | Searches the policy documents by words and by meaning, joins both lists, and lets the model answer from the best texts |
| `rag/policy_indexer.py` | The search by words, in memory |
| `rag/policy_recommender.py` | Suggests to the staff how to solve a complaint, based on the policies |
| `deploy/hf-embed-space/app.py` | A small separate service that turns text into vectors |

## Website

### Start and shared parts

| File | What it does |
|---|---|
| `frontend/src/main.jsx` | Starts the website |
| `frontend/src/App.jsx` | Puts the providers around the pages and catches crashes |
| `frontend/src/routes/AppRoutes.jsx` | Which address shows which page |
| `frontend/src/routes/ProtectedRoute.jsx` | Sends people who are not signed in to the sign-in page |
| `frontend/src/layout/Layout.jsx` | The frame of every page: menu, footer, chat button |
| `frontend/src/context/AuthProvider.jsx` | Who is signed in, and with which role |
| `frontend/src/context/LanguageContext.jsx` | The chosen language |
| `frontend/src/context/ThemeContext.jsx` | Light or dark |
| `frontend/src/context/translations.js` | The texts in three languages. The website itself only uses the English ones, as a reserve |
| `frontend/src/i18n.js` | Loads the texts of a language when they are needed |
| `frontend/scripts/export-locales.js` | Run by hand: writes the language files |

### Pages

| File | What it shows |
|---|---|
| `frontend/src/pages/Index.jsx` | The landing page |
| `frontend/src/pages/StakeholderHub.jsx` | The start page for signed-in people |
| `frontend/src/pages/Auth.jsx` | Sign-in, sign-up and phone confirmation |
| `frontend/src/pages/LodgeSelection.jsx` | The choice between the three complaint forms |
| `frontend/src/pages/LodgeExternal.jsx` | Complaint form for residents and other outsiders |
| `frontend/src/pages/LodgeInternal.jsx` | Complaint form for employees |
| `frontend/src/pages/LodgeContract.jsx` | Complaint form for contractors |
| `frontend/src/pages/Dashboard.jsx` | A person's own complaints |
| `frontend/src/pages/Track.jsx` | The state of one complaint |
| `frontend/src/pages/PolicyAssistant.jsx` | The chat as a full page |
| `frontend/src/pages/Profile.jsx` | A person's own data |
| `frontend/src/pages/Help.jsx` | Help |
| `frontend/src/pages/AdminLogin.jsx` | Sign-in for staff |
| `frontend/src/pages/SetPassword.jsx` | New staff members choose their password |
| `frontend/src/pages/AdminDashboard.jsx` | Where the staff work on complaints |
| `frontend/src/pages/SuperAdminPortal.jsx` | Where the super admin manages staff accounts |
| `frontend/src/pages/Login.jsx`, `Register.jsx`, `Lodge.jsx` | Not used |

### Parts of pages

| File | What it does |
|---|---|
| `frontend/src/components/Chatbot.jsx` | The chat window in the corner |
| `frontend/src/components/Navbar.jsx`, `Footer.jsx`, `ThemeToggle.jsx`, `ScrollToTop.jsx` | Menu, footer, light/dark switch, and jump to the top on a new page |
| `frontend/src/components/NotificationDropdown.jsx` | The bell with notifications |
| `frontend/src/components/OfflineBanner.jsx` | Tells people that they are offline, and that complaints are waiting |
| `frontend/src/components/ProjectPicker.jsx` | City and project selection in the forms |
| `frontend/src/components/FileUpload.jsx` | Attachments in the forms |
| `frontend/src/components/FollowupNotice.jsx` | Shown while a form checks whether there is enough detail |
| `frontend/src/components/LowPriorityAnswer.jsx` | Shows the policy answer for a low-priority complaint instead of filing it at once |
| `frontend/src/components/AdminAnalytics.jsx`, `InsightsPanel.jsx` | Charts and key numbers for the staff |
| `frontend/src/components/AdminAttachmentPicker.jsx` | Attachments of the staff |
| `frontend/src/components/PurvaAvatar.jsx` | Not used |

### Services and helpers

| File | What it does |
|---|---|
| `frontend/src/services/api.js` | Calls the server and handles an expired sign-in |
| `frontend/src/services/supabaseClient.js` | The connection to Supabase |
| `frontend/src/services/offlineQueue.js` | Keeps complaints in the browser while it is offline, and sends them later |
| `frontend/src/services/translationService.js` | Translates complaints and answers for display |
| `frontend/src/config/projectsData.js` | The list of cities and projects |
| `frontend/src/utils/formFollowup.js` | Lets a form ask for more detail before it is sent |
| `frontend/src/utils/lodgeRoute.js` | Which form fits which kind of person |
| `frontend/src/utils/projectSelection.js` | Remembers the chosen project |
| `frontend/src/utils/returnTo.js` | Brings people back to their page after signing in |
| `frontend/src/utils/newVersionReload.js` | Reloads once when a new version was deployed |
| `frontend/src/utils/apiError.js`, `dates.js` | Readable error messages, and today's date in the user's time zone |

## Tests

`backend/tests/test_*.py` are the tests. `evaluate_*.py` and `run_all_metrics.py` in the same folder measure the AI model and are run by hand. `backend/test_sms.py` is not a test: it sends a real SMS.
