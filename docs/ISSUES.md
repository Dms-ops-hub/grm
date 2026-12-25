# Issues and risks

## Security

This repository is public and the app is live, so security findings are not listed here. They are kept separately by the maintainers.

## Data and correctness

| # | Issue | Where | Suggested change |
|---|---|---|---|
| DATA-1 | "Pending rejection" is stored as a text marker inside `resolution_reason`. Anything that edits that field breaks the approval step | `main.py:487-494`, `1546-1555`, `1688` | Add a real status to the database rule |
| DATA-2 | History is read, changed and written back as one JSON value. Two updates at the same moment lose one entry | `main.py:1741-1759`, `sla_monitor.py` | Use a separate history table |
| DATA-3 | The project name is packed into the location text because there is no column for it | `main.py:1397-1400` | Add a `project` column |
| DATA-4 | Only the English translation of a complaint is stored. The original wording is lost | `main.py:1407` | Store both. The original matters in a dispute |
| DATA-5 | Times are written without a time zone in some places and with UTC in others | `main.py:1528`, `1889` | Use UTC everywhere |
| DATA-6 | Chat extras are stored inside the message as an HTML comment | `main.py:2330` | Use a JSON column |
| DATA-7 | Deleting a complaint is permanent and is not written to the audit log | `main.py:744-753` | Mark as deleted and log it |
| DATA-8 | Dashboard charts for one department use numbers from all departments | `main.py:603-689` | Pass the department to the database functions |
| DATA-9 | "Critical" still appears in filters and charts, but the app only produces Low, Medium and High | `AdminDashboard.jsx:1256`, `AdminAnalytics.jsx:80` | Remove it, or bring it back properly |
| DATA-10 | For people who are not staff, `users.department` holds an employee number, an agency name or a city, depending on the type of person | `Auth.jsx:129` | Give each its own column |
| DATA-11 | `category` is always the same as `department` for new complaints, so the "department by category" chart shows one category each | `main.py:1406`, `1409` | Store the policy category the model already returns |
| DATA-12 | The home page shows "98% Resolution Rate". This is fixed text, not a measurement | `Index.jsx:300` | Use the real number or remove it |

## Reliability and operations

| # | Issue | Effect | Suggested change |
|---|---|---|---|
| OPS-1 | The deadline loop runs inside the web server | A second copy would double the notifications for level escalations. Restarts pause it | Run it as a scheduled job |
| OPS-2 | Phone codes and send limits are in memory | Lost at every restart or deploy | Store them in the database |
| OPS-3 | SQL files are run by hand, there is no record of which ones ran, and the database is shared with another app that has its own numbered files | The code has fallbacks for missing columns, which hide the problem | Use a migration tool |
| OPS-4 | Most packages in `requirements.txt` have no version number | A new release of a library can break the next build | Pin versions |
| OPS-5 | Translation uses an unofficial Google Translate wrapper | It can be blocked or change without notice | Use a supported translation service |
| OPS-6 | Chat answers "initializing" until the policy index loads | The first visitors after a restart get no answer | Report not-ready in the health check |
| OPS-7 | If the policy index fails to load, it is still marked ready | Search quietly returns nothing | Keep the error state and show it in `/health` |
| OPS-8 | Errors are written to `debug_error.log` inside the container | The file is lost on restart and nobody sees it | Use the normal log |
| OPS-9 | Background emails and recommendations are started and forgotten | A restart loses them, with no retry | Use a small job table |
| OPS-10 | No automatic tests run before a build | Broken code can be published | Run `backend/tests` in the workflow. The README lists the tests that work without keys |
| OPS-11 | The database README says the SQL files are safe to run again. Two are not: `006_super_admin_schema.sql` turns every `admin` into a `super_admin`, and `009_chat_history.sql` deletes all chats and starts empty | Running the list again on the live database gives all staff full rights and loses the chat history | Put a warning at the top of both files, or make them safe |
| OPS-12 | The holiday list only has 2025 | Resolution deadlines for 2026 and later ignore public holidays | Add each new year to the `holidays` table |
| OPS-13 | On a new database, `audit_logs` misses the columns `actor_email` and `target_email`. `005` creates the table first, so the version in `006` is skipped, and `019` does not add them | Every audit entry fails, and the app only writes that to its log | Add both columns in `019` |
| OPS-14 | The dashboard has no way to reopen a closed complaint | A complaint closed by mistake needs a change in the database | Add a "Reopen" button that also sets new deadlines |

## Privacy

- Complaint text is sent to three outside services: the translator, the language model and, for search, the embedding service. This should be stated in the privacy notice.
- When staff use the dashboard in Hindi or Kannada, their browser sends the text of every complaint on the page to a free public translation site, `api.mymemory.translated.net` (`translationService.js:41`). That site has a small daily limit; once it is used up, the English text is kept until the page is reloaded.
- An "anonymous" complaint from a signed-in person still stores their user ID (`main.py:1405`). Staff do not see a name, but the link exists. The form should say so.
