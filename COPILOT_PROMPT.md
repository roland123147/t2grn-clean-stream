# Prompt for VS Code Copilot (paste into Copilot Chat in agent mode)

You are helping me finish a student prototype called "T²GRN Clean Stream Kitchen". The whole front end is one file, `index.html` (vanilla HTML, CSS and JS, no framework). Do NOT redesign the UI or change its look. Only change the data layer.

## Current behaviour
- State is `D = { e: [...entries], l: [...lots] }`, stored in localStorage through the small `api` object (`api.load()`, `api.save(D)`).
- Entry: `{ id, ts, s ('plant'|'cooked'|'general'), kg, clean, secs, station, sample, synced }`.
- Lot (hand over): `{ id, kg, status ('ready'|'requested'|'approved'|'done'), station, group, time, recv, sample }`.
- Items with `sample: 1` are demo data and must stay clearly labelled as sample data.

## Goal
Add a serverless AWS backend and connect `index.html` to it, keeping localStorage as an offline queue.

1. Create an `infra/` folder with AWS SAM (or CDK) code for:
   - DynamoDB tables `Entries` and `Lots` (on-demand billing, partition key `id`).
   - Lambda functions (Node.js 20) behind API Gateway (HTTP API) with CORS enabled for my site's origin:
     - `GET /entries`, `POST /entries`
     - `GET /lots`, `POST /lots`, `PATCH /lots/{id}` (status changes: request, approve, receive weight)
   - Validate input (stream in allowed list, kg > 0, status transitions in the right order, ids only).
2. In `index.html`, replace the `api` object with fetch calls to the API base URL read from a `config.js` file (`window.API_BASE`). Keep the same function names so the rest of the UI does not change.
3. Offline behaviour: if a request fails or `navigator.onLine` is false, keep the entry in localStorage with `synced: 0`, and on the `online` event, send all unsynced items and set `synced: 1`.
4. Host the front end on AWS Amplify Hosting (connected to the GitHub repo) with HTTPS.

## Rules
- No secrets, keys or `.env` files in the repo. Use SAM/CDK outputs and `config.js` for the public API URL only.
- No personal data: station names only, no staff names.
- Keep cooked food, meat and dairy out of the hand over flow.
- Explain each step briefly and tell me the exact commands to run (sam build, sam deploy --guided), one step at a time.
