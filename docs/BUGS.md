# Bugs

Line numbers are for commit `87f4ab9`. The table is sorted by how much they matter. Numbers 46 and 47 were found in a second review and are described at the end.

9 high, 19 medium, 19 low.

| # | Severity | Bug |
|---|---|---|
| [1](#bug-1) | High | Low-priority complaints filed offline are lost |
| [2](#bug-2) | High | One slow request freezes the whole server |
| [3](#bug-3) | High | If the AI fails, the complaint goes to a department that does not exist |
| [4](#bug-4) | High | There is no way to reset a forgotten password |
| [5](#bug-5) | High | A removed file is still sent, and other files are attached twice |
| [6](#bug-6) | High | "Speak to a Human" sends every chat to CRM, whatever it is about |
| [7](#bug-7) | High | Every complaint in a department goes to the same person |
| [8](#bug-8) | High | Level escalation stops once staff open a complaint |
| [46](#bug-46) | High | A complaint in the wrong department can't be moved |
| [9](#bug-9) | Medium | The chat forgets the latest messages in a long conversation |
| [10](#bug-10) | Medium | Keyword rules put complaints in the wrong place |
| [11](#bug-11) | Medium | In the chat, a failed AI check hides a serious complaint |
| [12](#bug-12) | Medium | After two questions from the assistant, everything becomes a complaint |
| [13](#bug-13) | Medium | An AI outage is shown as a policy answer |
| [14](#bug-14) | Medium | Lists and numbers stop at 1,000 complaints |
| [15](#bug-15) | Medium | Dashboard ages and dates are 5½ hours off |
| [16](#bug-16) | Medium | PDF reports leave out or garble important parts |
| [17](#bug-17) | Medium | The tracking page shows a rejection that is not decided yet |
| [18](#bug-18) | Medium | The number typed on the home page is lost |
| [19](#bug-19) | Medium | The help page shows a made-up helpline number |
| [20](#bug-20) | Medium | The evaluation report page always fails |
| [21](#bug-21) | Medium | Manual escalation tells nobody |
| [22](#bug-22) | Medium | Real text containing "502" or "timeout" is not translated |
| [23](#bug-23) | Medium | A short network drop signs people out |
| [24](#bug-24) | Medium | A failed photo upload is reported as a success |
| [25](#bug-25) | Medium | Pending rejections can sit at HEAD forever |
| [26](#bug-26) | Medium | Staff are emailed about High complaints that may not exist |
| [47](#bug-47) | Medium | The level timers also run at night, on Sundays and on holidays |
| [27](#bug-27) | Low | Handed-over chats lose the person's contact details |
| [28](#bug-28) | Low | Clearing a profile field does nothing |
| [29](#bug-29) | Low | Feedback can be sent more than once, or refused without a word |
| [30](#bug-30) | Low | Long complaints may be classified untranslated |
| [31](#bug-31) | Low | Tracking shows no progress for rejected complaints, and hides server errors |
| [32](#bug-32) | Low | Rejected complaints keep an "Escalated" badge |
| [33](#bug-33) | Low | A question left open in the chat swallows the next message |
| [34](#bug-34) | Low | "Speak to a Human" works once per visit |
| [35](#bug-35) | Low | "Submit another" keeps the old complaint |
| [36](#bug-36) | Low | Two of the three forms do not send the language |
| [37](#bug-37) | Low | The phone code says "sent" when no SMS service is set up |
| [38](#bug-38) | Low | AI advice for staff always says High and 24 hours |
| [39](#bug-39) | Low | "Average resolution time" measures the wrong thing |
| [40](#bug-40) | Low | Page numbers in policy sources mean nothing |
| [41](#bug-41) | Low | Two messages show a code name instead of text |
| [42](#bug-42) | Low | Analytics cards break when a request is refused |
| [43](#bug-43) | Low | Staff and new users land on the wrong page |
| [44](#bug-44) | Low | A complaint reopened through the API is overdue at once |
| [45](#bug-45) | Low | The profile page promises things the app does not do |

<a id="bug-1"></a>
## 1. Low-priority complaints filed offline are lost

**Where:** `frontend/src/services/offlineQueue.js`, `flushQueue()`; `backend/main.py:1336-1353`

When a complaint is Low, the server stores nothing and replies with a policy answer and `redirect: "assistant"`. That reply is still a success (HTTP 200). The offline queue only checks `res.ok`, so it deletes the saved complaint and counts it as sent. The person never sees the answer or the "File it anyway" button.

**Fix:** read the reply. If it contains `redirect`, keep the item and show the answer, or send offline items with `file_anyway: true`.

<a id="bug-2"></a>
## 2. One slow request freezes the whole server

**Where:** `backend/main.py:1284-1486` (submit), `1065` (voice), `1089-1140` (chat), `1236` (phone code), `1498` (status update)

These routes are declared `async` but call slow, blocking code directly: translation, model calls and database calls. While one runs, the single server process can do nothing else. A submit makes at least one translation and two model calls. If the model is rate limited, `classify_severity.py` also sleeps 5 seconds up to twice.

The health check is on the same process, so a long freeze can make the platform think the app is down.

**Fix:** change these routes to plain `def`, so FastAPI runs them in a worker thread, or wrap each blocking call in `asyncio.to_thread` as the chat route already does for the agent.

<a id="bug-3"></a>
## 3. If the AI fails, the complaint goes to a department that does not exist

**Where:** `backend/agent/nodes/classify_department.py:127`, `180-201`; `backend/main.py:1321`, `1379-1388`, `269`

When the department model is unavailable or gives a bad reply, the code returns the department `UNKNOWN`. The submit route looks for staff in `UNKNOWN`, finds none, and falls back to "Compliance". Compliance is not one of the six departments, so nobody can be invited to it.

The complaint is saved under Compliance with nobody assigned and nobody notified. No department's staff can see it. A super admin can, but the dashboard labels it CRM (`frontend/src/pages/AdminDashboard.jsx:131`), so it does not stand out. The same happens for any real department that has no staff yet.

The code has a safety net for a failed *severity* check (it files the complaint as Medium so that a person sees it). This bug undoes that safety net, because both checks use the same model and usually fail together.

**Fix:** fall back to a real department or a super admin, and send that person a message.

<a id="bug-4"></a>
## 4. There is no way to reset a forgotten password

**Where:** `frontend/src/pages/Auth.jsx:610`, `38`; `frontend/src/pages/Profile.jsx:226-228`

The "Forgot password?" link on the sign-in page goes nowhere (`href="#"`).

The profile page can send a reset email, but the link in it leads to `/login`. That page signs the person out as soon as it opens and has no field for a new password. The page that can set one is `/set-password`, which only staff emails point to.

So a resident or employee who forgets the password has no way back in, unless the email template in Supabase was changed by hand to point at `/set-password`. Staff can ask a super admin to send them a reset link.

**Fix:** make the link call `resetPasswordForEmail`, and send both reset emails to `/set-password`.

<a id="bug-5"></a>
## 5. A removed file is still sent, and other files are attached twice

**Where:** `frontend/src/components/FileUpload.jsx:13-31`, `69-71`; `handleUploadComplete` in the three `Lodge*.jsx` forms

Files upload as soon as they are picked, and their addresses are added to the form.

- **Remove does not remove.** The button only takes the file off the visible list. The address stays in the form, so a wrong or private photo is still sent with the complaint.
- **Adding a second file uploads the first one again.** Each time a file is added, the whole list is uploaded, and the new addresses are added to the old ones. Pick one file, then another, and the complaint carries three attachments.

**Fix:** upload only the newly picked files, keep each file's address next to its name, and rebuild the form's list from that when one is removed.

<a id="bug-6"></a>
## 6. "Speak to a Human" sends every chat to CRM, whatever it is about

**Where:** `frontend/src/components/Chatbot.jsx:454-474`; `backend/main.py:2170-2197`

The button always files the chat under CRM (customer relations), with the last five messages as the description. The chat has usually already worked out the right department, but that is ignored.

An employee who describes harassment and presses the button sends those messages to customer relations staff instead of the Internal Committee. The rest of the app takes care to keep such complaints with the right team.

**Fix:** send the department and severity of the last answer, and treat harassment topics as the form does.

<a id="bug-7"></a>
## 7. Every complaint in a department goes to the same person

**Where:** `backend/main.py:1379-1388`, `2177-2180`

The code loads all staff in the department and takes the first row. It does not look at the person's level, whether the account is active, or how much work they have. A High complaint starts at L2 but may be assigned to an L1 person who is not allowed to act on it, or to someone who has left.

Deactivated staff also keep getting complaint emails and notifications (`agents/escalation/escalation_agent.py:64-76`, `backend/utils/notification_service.py:163-183`).

**Fix:** filter by `admin_tier` and `is_active`, then pick the person with the fewest open complaints.

<a id="bug-8"></a>
## 8. Level escalation stops once staff open a complaint

**Where:** `backend/utils/sla_monitor.py`, `check_and_escalate()`

The loop only looks at complaints with status `HUMAN_HANDLING`. As soon as someone changes the status to `Investigating` or `Open`, the 48, 24 and 12 hour timers no longer apply. Only the much longer resolution deadline is left.

If the level timer is meant only as a "pick it up" timer, this is by design, but the dashboard still shows `sla_deadline` for these complaints. Decide which it is, then either include the other open statuses or clear the timer.

<a id="bug-9"></a>
## 9. The chat forgets the latest messages in a long conversation

**Where:** `backend/main.py:1106-1112`

The chat loads the conversation with "oldest first, limit 20". After 20 messages (10 questions and answers) it keeps loading the same first 20. The assistant no longer sees what was just said, so follow-up questions get answers about the start of the chat.

**Fix:** order by newest first with the limit, then reverse the list.

<a id="bug-10"></a>
## 10. Keyword rules put complaints in the wrong place

**Where:** `backend/agent/nodes/classify_department.py:78-110`; `backend/agent/nodes/classify_severity.py:22-75`

Before asking the model, the code looks for certain words inside the text. It matches parts of words and does not check what the sentence means. Tested with the real functions:

| Text | Result |
|---|---|
| "The waterproofing failed **premat**urely and my bedroom wall is damp" | Investors department (`remat` is in the list for share certificates) |
| "Premature cracks in the living room wall of flat 402" | Investors department |
| "What is the policy on emergency response?" | High complaint about site safety |
| "What are the welfare facilities for employees?" | High complaint about site safety |
| "The clubhouse looks posh but the gym is broken" | High harassment complaint, Internal Committee |
| "Bank keeps calling, I am harassed by loan agents" | High harassment complaint |

**Fix:** match whole words, drop `remat`, and only apply the safety rule when the text is not a question about a policy (the harassment rule already has such a check).

<a id="bug-11"></a>
## 11. In the chat, a failed AI check hides a serious complaint

**Where:** `backend/agent/nodes/classify_severity.py:216-233`

If the severity model fails, the message is treated as a normal question with severity Low. The form route notices the failure and files the complaint as Medium. The chat does not: the person gets a policy answer and no offer to file a complaint.

**Fix:** in the chat, show the complaint form button whenever `classification_failed` is set.

<a id="bug-12"></a>
## 12. After two questions from the assistant, everything becomes a complaint

**Where:** `backend/agent/nodes/check_context.py:45-64`

To avoid asking for details forever, the code counts the assistant's messages that contain a question mark. After two, every later message in that chat is treated as a complaint with enough detail. The count never resets and also includes normal answers that end with "Is there anything else?". A person who then asks about leave policy can be told to file a complaint.

**Fix:** count only real follow-up questions, and only since the last topic.

<a id="bug-13"></a>
## 13. An AI outage is shown as a policy answer

**Where:** `rag/query_data.py:221-245`; `backend/agent/nodes/generate_response.py:134-153`; `backend/main.py:1338-1353`

When the model cannot be reached, `call_llm()` returns the text "Error contacting LLM" as if it were the answer. The chat then shows "According to … Policy: Error contacting LLM" with a list of sources. The form shows the same text as the reason why a low-priority complaint was not filed.

**Fix:** raise an error, and show "The assistant is not available right now" with the button to file the complaint.

<a id="bug-14"></a>
## 14. Lists and numbers stop at 1,000 complaints

**Where:** `backend/main.py:476`, `510`, `626`, `637`, `923`; `frontend/src/pages/AdminDashboard.jsx:164`

Supabase returns at most 1,000 rows per request unless the project's setting was changed. None of these queries asks for the next page. Once there are more than 1,000 complaints, the dashboard list, the CSV and PDF export, the department chart and the satisfaction score silently leave the rest out.

The satisfaction score with a filter also puts every complaint ID in the web address (`in_("grievance_id", g_ids)`), which fails when the list is long.

**Fix:** read in pages, or count in the database with a function as `003_analytics_rpc.sql` already does.

<a id="bug-15"></a>
## 15. Dashboard ages and dates are 5½ hours off

**Where:** `backend/database/001_create_grievances.sql:12-13`; `frontend/src/components/InsightsPanel.jsx:22`, `45-52`, `61-71`

`created_at` and `updated_at` are stored without a time zone, in UTC. The browser reads such a value as local time, so in India every complaint looks 5½ hours older than it is.

- "Avg Open Age" and the ageing chart are 5½ hours too high.
- In "Received vs Resolved", a complaint filed between 5:30 and 11:00 in the morning is counted on the previous day. Clicking that day then lists different complaints.
- Lists show the previous date for complaints filed between midnight and 5:30.

**Fix:** change both columns to `timestamptz`, or add `Z` when reading them.

<a id="bug-16"></a>
## 16. PDF reports leave out or garble important parts

**Where:** `backend/utils/report_generator.py:225-256`, `354-360`, `449`, `556-560`

- **SLA status is always "Unknown" for closed complaints.** The code compares a time without a zone (`updated_at`) to one with a zone (`sla_deadline`). Python refuses, and the error is turned into "Unknown".
- **The policy section is empty.** It reads `policy_name`, `source`, `summary` and `recommendation`, but the saved advice uses `primary_policy` and `executive_summary`. Every report says "HR Policy" with no text.
- **Hindi and Kannada cannot be printed.** The report only uses the built-in Helvetica font, which has no such letters. A name, a note or an untranslated complaint in these scripts comes out as black squares (from how the PDF library works; not tried here).
- Times are in UTC with no label, and "Date Resolved" is the date of the last change.

**Fix:** use the right field names, `resolved_at` and a font with these scripts (for example Noto Sans), and convert times to Indian time.

<a id="bug-17"></a>
## 17. The tracking page shows a rejection that is not decided yet

**Where:** `backend/main.py:1688`, `724-728`; `frontend/src/pages/Track.jsx:443-459`

When junior staff propose a rejection, the reason is saved as `[PENDING_REJECTION_APPROVAL] …` until the head of department decides. The staff dashboard removes that marker. The tracking page does not: the person who complained sees the marker and the internal reason, even if the rejection is later refused.

**Fix:** leave `resolution_reason` out of the tracking reply while the marker is there.

<a id="bug-18"></a>
## 18. The number typed on the home page is lost

**Where:** `frontend/src/pages/Index.jsx:35-40`, `44`, `152`; `frontend/src/pages/Track.jsx:84-92`

The box on the home page opens `/track?ref=…`, but the tracking page only reads `id` or `trackingId`. The page opens empty and the number has to be typed again.

The example in the box, `GRM-2026-0412`, is also not how tracking IDs look. Real ones are like `34c83bc2-…`.

**Fix:** open `/track?id=…` and show a real example.

<a id="bug-19"></a>
## 19. The help page shows a made-up helpline number

**Where:** `frontend/src/pages/Help.jsx:27`

The help page tells people to call `1800-555-0199`. Numbers of the form 555-01xx are placeholders. Someone who needs help reaches nobody.

**Fix:** put the real number there, or remove the box.

<a id="bug-20"></a>
## 20. The evaluation report page always fails

**Where:** `backend/main.py:2487`

`BASE_DIR` is used but its definition is commented out (line 199). Every call to `/api/admin/evaluation-metrics` returns error 500.

**Fix:** define `BASE_DIR` near the top of the file. Also note the `results/` folder is not in the repository, so the page would then say "No evaluation report found".

<a id="bug-21"></a>
## 21. Manual escalation tells nobody

**Where:** `backend/main.py:1881-1953`

When the loop escalates a complaint, it notifies the department and the person who filed it. When staff press "Escalate", only the database row changes. The next level finds out only by looking at the dashboard. The complaint also stays assigned to the old person.

**Fix:** call `notify_admins_escalated` and `notify_user_escalated`, as the loop does, and assign someone at the new level.

<a id="bug-22"></a>
## 22. Real text containing "502" or "timeout" is not translated

**Where:** `backend/utils/translator.py`, `_looks_like_error()`

A translation is thrown away if it contains any of `502`, `503`, `504`, `429`, `timeout` or `please try again`. A complaint about "Flat 502" is therefore never translated from Hindi or Kannada. The model then classifies the original text, and staff see it untranslated.

**Fix:** match whole error phrases only, and only when the input did not contain them.

<a id="bug-23"></a>
## 23. A short network drop signs people out

**Where:** `frontend/src/services/api.js:42-59`

When a login token expires, the website asks for a new one. If that request fails for any reason, including a brief loss of connection, the person is signed out and sent to the login page. Anything typed in a form is lost.

While a refresh is running, other calls that get a 401 return it straight away instead of waiting, so parts of a page can show an error for no reason.

**Fix:** share one refresh promise that all calls wait for, and sign out only when Supabase says the session is invalid.

<a id="bug-24"></a>
## 24. A failed photo upload is reported as a success

**Where:** `backend/main.py:2450-2470`; `frontend/src/pages/Profile.jsx:118-124`, `142-148`

Errors from the upload and from saving the address are ignored, on the server and on the profile page. The person sees "success" and a broken picture, or the old one comes back later.

**Fix:** return an error when the upload fails, and check `error` after each `update`.

<a id="bug-25"></a>
## 25. Pending rejections can sit at HEAD forever

**Where:** `backend/main.py:1676-1705`

A proposed rejection is given a 4 hour deadline at HEAD, but the row's status is `Investigating`, which the level loop skips (see [level escalation](#bug-8)). Nothing reminds HEAD when the 4 hours pass.

<a id="bug-26"></a>
## 26. Staff are emailed about High complaints that may not exist

**Where:** `backend/main.py:1355-1375`

For a High complaint, the emails to staff go out before the complaint is saved. They have no tracking ID, and they are sent even if saving then fails. For a Medium complaint no email is sent at all; staff only get a notification inside the app.

**Fix:** save first, then send, with the tracking ID.

<a id="bug-27"></a>
## 27. Handed-over chats lose the person's contact details

**Where:** `backend/main.py:2183-2197`

The handoff route saves no name, phone or email, and sends no email. The complaint still has the user ID, but the dashboard's contact fields are empty.

<a id="bug-28"></a>
## 28. Clearing a profile field does nothing

**Where:** `backend/main.py:2403-2405`; `frontend/src/pages/Profile.jsx:164-190`

The page sends `null` for an emptied field, and the server skips `null`. The old value stays and the page still says "success".

<a id="bug-29"></a>
## 29. Feedback can be sent more than once, or refused without a word

**Where:** `backend/main.py:431`, `backend/database/007_feedback.sql`; `frontend/src/pages/Dashboard.jsx:107-119`

There is no unique rule on `feedback.grievance_id`, so repeated clicks count several times in the satisfaction average. The page also never checks the server's reply: if the server refuses the feedback, it still says "Feedback Submitted".

<a id="bug-30"></a>
## 30. Long complaints may be classified untranslated

**Where:** `backend/utils/translator.py`, `translate_to_english()`

`translate_text()` cuts text at 4,500 characters because the translation service has a limit near 5,000. `translate_to_english()` does not, so a longer Hindi or Kannada complaint fails and is used as it is. `translate_text()` has the opposite problem: it silently drops everything after 4,500 characters.

**Fix:** split long text into parts and translate each.

<a id="bug-31"></a>
## 31. Tracking shows no progress for rejected complaints, and hides server errors

**Where:** `frontend/src/pages/Track.jsx:39-49`, `223-225`, `347-353`

- The progress line knows Open, Investigating, Resolved and Closed. A Rejected complaint matches none of them, so no step is ticked.
- Any problem, also a server error or no connection, is shown as "No complaint found with this Tracking ID".
- "Resolution Commitment: 24 Hours SLA" is the time to pick the complaint up, not to solve it. The real date is shown lower on the page and is usually weeks later.

<a id="bug-32"></a>
## 32. Rejected complaints keep an "Escalated" badge

**Where:** `frontend/src/pages/AdminDashboard.jsx:685-694`

The SLA badge is hidden for Resolved and Closed complaints but not for Rejected ones. They go on to show "Escalated" once the old deadline passes.

<a id="bug-33"></a>
## 33. A question left open in the chat swallows the next message

**Where:** `frontend/src/components/Chatbot.jsx:318-326`; `frontend/src/utils/formFollowup.js:103-123`

The complaint form can ask for more detail through the chat window. If the person leaves the form without answering, the chat still waits for that answer. The next thing they type disappears without a reply.

**Fix:** clear the open question when the form page closes.

<a id="bug-34"></a>
## 34. "Speak to a Human" works once per visit

**Where:** `frontend/src/components/Chatbot.jsx:452`, `789`

After one use the button stays hidden, also in a new conversation, until the page is reloaded.

<a id="bug-35"></a>
## 35. "Submit another" keeps the old complaint

**Where:** `frontend/src/pages/LodgeInternal.jsx:348-351` and the other two forms

The button shows the form again with the old text, files and chat details still filled in. A second complaint can be sent with the first one's attachments.

<a id="bug-36"></a>
## 36. Two of the three forms do not send the language

**Where:** `frontend/src/pages/LodgeExternal.jsx:111-133`, `LodgeContract.jsx:110-133`

Only the internal form sends `lang`. In the external and contract forms, the policy answer for a low-priority complaint always comes in English, even when the site is in Hindi or Kannada.

<a id="bug-37"></a>
## 37. The phone code says "sent" when no SMS service is set up

**Where:** `agents/escalation/notifier.py:193-199`; `backend/main.py:1255-1258`

Without Twilio settings, `send_sms` only writes to the log and returns success. The person waits for a code that never comes.

<a id="bug-38"></a>
## 38. AI advice for staff always says High and 24 hours

**Where:** `rag/policy_recommender.py:103`, `141`, `182`, `204`

The instructions to the model and the fallback text both say "HIGH severity" with 24-hour steps, also for Medium complaints. The model name is fixed in the code, so changing `GROQ_MODEL` or `LLM_PROVIDER` does not affect it.

<a id="bug-39"></a>
## 39. "Average resolution time" measures the wrong thing

**Where:** `backend/database/003_analytics_rpc.sql`; `frontend/src/components/InsightsPanel.jsx:45-49`

It uses the time of the last change instead of `resolved_at`, and counts only Resolved complaints. Any later edit makes the number bigger.

<a id="bug-40"></a>
## 40. Page numbers in policy sources mean nothing

**Where:** `rag/policy_indexer.py:101-130`; `rag/chroma_final`

Answers cite "(p.7)". In the keyword index this number just counts text pieces. In the vector index every piece says page 1. People who open the policy will not find the text there.

**Fix:** leave the page out, or show the section title, which is stored correctly.

<a id="bug-41"></a>
## 41. Two messages show a code name instead of text

**Where:** `frontend/src/pages/Track.jsx:293`; `frontend/src/pages/PolicyAssistant.jsx:200`; `frontend/src/i18n.js:104-117`

`checkingStatus` and `confirmDeleteChat` are missing from the translation files. `t()` returns the key itself when there is no text, so the tracking page shows "checkingStatus" while it searches, and deleting a chat asks "confirmDeleteChat". The English text written next to it as a fallback is never used.

**Fix:** add the two keys to the three language files.

<a id="bug-42"></a>
## 42. Analytics cards break when a request is refused

**Where:** `frontend/src/components/AdminAnalytics.jsx:26-42`

The four replies are used without checking whether they succeeded. An error reply is given to the charts as if it were data, so the page shows "undefined records" or the general error screen.

<a id="bug-43"></a>
## 43. Staff and new users land on the wrong page

**Where:** `frontend/src/pages/Auth.jsx:31`, `173-179`; `frontend/src/components/NotificationDropdown.jsx:36-42`

- `/register` opens the sign-in tab, not the registration form.
- Opening `/login` while signed in as staff signs that person out, on all devices.
- A staff member's notification opens the public tracking page, not the complaint in the dashboard.

<a id="bug-44"></a>
## 44. A complaint reopened through the API is overdue at once

**Where:** `backend/sla/engine.py:98-125`

The dashboard has no button to reopen a closed complaint, but the server accepts it. The old resolution deadline is kept, so the next check marks it as breached and sends it to HEAD. This matters only if reopening is added to the page.

<a id="bug-45"></a>
## 45. The profile page promises things the app does not do

**Where:** `frontend/src/pages/Profile.jsx:745-776`, `913`

- Staff are told that their emergency contact "will be notified" in case of an urgent safety incident. Nothing in the app reads that contact.
- The choice "Preferred Communication Channel" (email, phone, WhatsApp, SMS) is saved but never used.
- "Account Status" always says "Active", also for a deactivated account.

**Fix:** remove the promise, or build it. Someone may rely on the emergency contact.

<a id="bug-46"></a>
## 46. A complaint in the wrong department can't be moved

**Where:** `backend/main.py:384-395`, `1497-1806`; `frontend/src/pages/AdminDashboard.jsx`

The AI and some keywords choose the department and the severity. Both can be wrong, see [bug 3](#bug-3) and [bug 10](#bug-10). But no address of the server and no button on the dashboard can change them later. Staff can only change the status and escalate inside the same department.

Example: "The waterproofing failed prematurely" lands with the Investors department. Those staff can't pass it on to the building team. They can only close or reject it, and the resident has to file it again. If the AI chose "Low" or "High" wrongly, the deadline stays wrong too.

**Fix:** Add a "Move" button for staff at HEAD and for super admins. It changes department and severity, starts the timers again, writes an entry to the history and informs the new department.

<a id="bug-47"></a>
## 47. The level timers also run at night, on Sundays and on holidays

**Where:** `backend/agent/nodes/router.py:26-31`, `211-216`; `backend/utils/sla_monitor.py:42-156`

The deadline for the solution counts working days and knows holidays. The timers that pass a complaint from level to level don't. They count plain hours: 48 for L1, 24 for L2, 12 for L3 and 4 for HEAD.

*Tested* with the real functions:

| Filed | Then | Reaches HEAD | HEAD deadline |
|---|---|---|---|
| High, Saturday 18:00 | L3 on Sunday 18:00 | Monday 06:00 | Monday 10:00 |
| High, Thursday 19:00 | L3 on Friday 19:00 | Saturday 07:00 | Saturday 11:00 |
| Medium, Friday 20:00 | L2 on Sunday 20:00, L3 on Monday 20:00 | Tuesday 08:00 | Tuesday 12:00 |

So many complaints reach the head of the department although no one had a working hour to look at them. The person who complained gets a message about each step. After a while nobody takes the escalations seriously.

**Fix:** Count working hours, for example 10:00 to 18:00 on working days, with the calendar in `sla/calendar.py`.
