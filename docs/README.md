# GRM documentation

GRM is a grievance portal. Residents, employees and contractors file complaints, a chatbot answers policy questions, and department staff work the complaints through levels with deadlines.

| Document | What is in it |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | How the app works, with diagrams |
| [FILES.md](FILES.md) | What each file does, one line each |
| [BUGS.md](BUGS.md) | Things that behave wrongly, worst first |
| [ISSUES.md](ISSUES.md) | Data, reliability and operations risks |
| [CLEANUP.md](CLEANUP.md) | Dead code, duplicates and leftovers |
| [OPTIMIZATIONS.md](OPTIMIZATIONS.md) | Ways to make it faster and cheaper |

## Fix these first

1. [Low-priority complaints filed offline are lost](BUGS.md#bug-1).
2. [One slow request freezes the whole server](BUGS.md#bug-2), including the health check.
3. [If the AI fails, the complaint goes to a department that does not exist](BUGS.md#bug-3), and nobody is told.
4. [There is no way to reset a forgotten password](BUGS.md#bug-4).
5. [A complaint in the wrong department can't be moved](BUGS.md#bug-46).
6. [A removed file is still sent with the complaint](BUGS.md#bug-5), and other files are attached twice.
7. ["Speak to a Human" sends every chat to CRM](BUGS.md#bug-6), also when it is about harassment.

## How this was written

- Based on branch `main` at commit `87f4ab9`. Line numbers refer to that commit.
- All code that the app uses was read, and a static checker was run. Style files, translation texts, evaluation scripts and four unused agent files were only looked through. A few functions were run on their own with sample input. The app itself was not run, and the live database was not checked.
- A second review ran the deadline rules with real dates and compared every server address with the pages.
- No application code was changed.
