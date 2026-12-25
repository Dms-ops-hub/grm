# Optimizations

| # | Change | Benefit | Effort |
|---|---|---|---|
| 1 | Run blocking routes in threads | The server stays responsive under load | Small |
| 2 | Combine severity and department into one model call | About half the wait when filing | Small |
| 3 | Run independent steps at the same time | Faster chat replies | Medium |
| 4 | Load complaints in pages | Faster dashboard as data grows | Medium |
| 5 | Shrink website images | About 7 MB less to download | Small |
| 6 | Skip translation for English | One less outside call per message | Small |
| 7 | Reuse clients | Less connection overhead | Small |
| 8 | Calculate averages in the database | Less data moved | Small |
| 9 | Don't download every picture on the first visit | About 8 MB less on a phone's first visit | Small |
| 10 | Fewer background calls from open pages | Less load on a small server | Small |

## 1. Run blocking routes in threads

See [bug 2](BUGS.md#bug-2). This is the most useful change for its size.

## 2. One model call for filing

`submit_complaint` asks the model for the severity, then for the department (`main.py:1319-1320`). One prompt can return both as JSON. This also halves the use of the Groq rate limit, which is what triggers the 5 second waits.

## 3. Fewer steps in chat

A message goes through condense, context check, severity, and then an answer or a department. That is usually four calls in a row, and up to seven when a complaint is offered and an answer has to be written again. Ideas:

- Skip "condense" when there is no earlier message.
- Merge the context check and severity into one call.
- Stream the final answer so text appears at once.

## 4. Load complaints in pages

`/api/admin/complaints` returns every column of every complaint, including history and policy recommendations. The dashboard also filters in the browser. Return 50 rows with only the columns the list shows, and load the rest when a complaint is opened.

`/api/admin/export` loads everything into memory. The server has only 0.5 GB, so a large PDF export could stop it.

## 5. Shrink website images

| File | Size |
|---|---|
| `puravankara_building.png` | 2.8 MB |
| `logo_transparent.png` | 1.5 MB |
| `purva_complex.jpg` | 1.1 MB |
| `purva_heritage.jpg` | 1.0 MB |
| `purva_bengaluru_balcony.jpg` | 0.9 MB |
| `purva_hero_bg.jpg` | 0.8 MB |

Convert to WebP at the size shown on screen, and load those below the first screen only when needed.

## 6. Skip translation for English

`/api/agents/chat` and `/submit-complaint` always call the translator, even when `lang` is `en`. `check_complaint` already skips it (`main.py:989-991`). People sometimes type another language with English selected, so detect non-Latin letters before skipping.

## 7. Reuse clients

- `get_llm()` builds a new Groq client for every call. Create it once.
- `admin/users` loads up to 1,000 accounts to work out who has not accepted an invite. Look up only the staff shown.

## 8. Calculate averages in the database

`get_admin_metrics` downloads all feedback rows to average them, and `dept-category-distribution` downloads every complaint to count them. Both are one-line SQL aggregates. The analytics page downloads every complaint a second time only to show how many there are (`AdminAnalytics.jsx:30-38`).

## 9. Pictures in the offline cache

`vite.config.js` tells the service worker to save every `png` and `jpg` from `public/` on the first visit, whether a page shows it or not. That is 8.5 MB before the person has done anything, often on mobile data. Limit the pattern to scripts, styles and icons, and let pictures be saved when they are first shown.

## 10. Background calls

- Every open tab asks for the number of unread notifications every 30 seconds, also when it is in the background.
- After each chat message the website stores the question, stores the answer and reloads the list of chats: three extra calls. The server could store both when it answers.
- The profile is loaded twice when the page opens (`AuthProvider.jsx:11-34`).
