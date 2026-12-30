# Tarnfield Triage Desk

A demo for a fictional client, Tarnfield Commercial Insurance.

## Decisions

| Topic | Choice | Notes |
|---|---|---|
| Frontend | React (TSX) with Vite, in `client/` | Already set up, with Tailwind and shadcn |
| Backend | Node.js with Express | Not set up yet |
| AI library | Vercel AI SDK | |
| AI provider and model | Groq, `openai/gpt-oss-120b` (free plan) | Set by `AI_MODEL`, so it can be changed. Not tested yet |
| Database | Neon Postgres | Stores app data and the audit log. Not connected yet |
| PDF reading | unpdf (npm) | Text page by page, for source citations. Not installed yet |
| Spreadsheet reading | exceljs | `.xlsx` and CSV; old `.xls` is not supported. Not installed yet |
| Sign-in | Demo user picker | No passwords; not real security. Actions are logged under the chosen user |
| Hosting | Not decided | Deployment comes at the end |

These can be revisited; the backend choices were made "for now".

## Running the frontend

```
cd client
npm install
npm run dev
```

Checks: `npm run typecheck`, `npm run lint`, `npm run build`.
