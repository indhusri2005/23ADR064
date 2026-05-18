# Campus Notification Platform

This repository contains a JavaScript-based solution for the campus notification assessment.

## What is implemented

* Stage 1-5 system design documentation in [notification_system_design.md](notification_system_design.md)
* Stage 6 priority inbox runner in [priority_inbox.js](priority_inbox.js)
* Reusable logging middleware in [shared/logging.js](shared/logging.js)
* Stage 7 React/Next.js frontend in [frontend](frontend)

## Project Layout

```
.
├── notification_system_design.md
├── priority_inbox.js
├── shared/
│   ├── logging.js
│   └── logging.d.ts
├── frontend/
│   ├── app/
│   ├── components/
│   ├── lib/
│   └── package.json
└── package.json
```

## How to Run Stage 6

From the project root:

```powershell
npm install
node priority_inbox.js
```

If you have the protected API token, set it first:

```powershell
$env:NOTIFICATION_API_TOKEN="your_bearer_token_here"
node priority_inbox.js
```

Optional parameters:

```powershell
node priority_inbox.js --limit 10 --type Placement
```

## How to Run the Frontend

```powershell
cd frontend
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

Paste the provided bearer token into the access-token field in the UI.

## Environment Variables

* `NOTIFICATION_API_TOKEN` - bearer token used by the Stage 6 runner
* `LOG_API_TOKEN` - optional bearer token for the logging middleware
* `NOTIFICATION_API_URL` - optional override for the notifications API
* `LOG_API_URL` - optional override for the logs API

## Notes

* The frontend uses Material UI.
* The app tracks viewed notifications locally with `localStorage`.
* The priority inbox uses a fixed-size min-heap to keep the top `n` items efficiently.

## Validation

The frontend build has been verified with `npm run build` inside [frontend](frontend).
