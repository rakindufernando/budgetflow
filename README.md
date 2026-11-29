# BudgetFlow 2.0 — Neon Finance

A responsive eight-view personal finance app with an animated radial balance chart, animated cash-flow line and bars, mobile bottom navigation, numeric keypad, budgets, goals, bills, reports, CSV/JSON exports and local financial analytics. Default LKR. No paid AI API, external libraries, server or hosting subscription required for ordinary personal use within provider quotas.

## Deploy and connect Google Sheets
1. This repository is already initialized at https://github.com/rakindufernando/budgetflow. In Settings > Pages, choose Deploy from a branch, main, / (root), Save. The expected site address is https://rakindufernando.github.io/budgetflow/ after GitHub Pages deployment succeeds.
2. In https://console.cloud.google.com/ create a project. Enable Google Drive API and Google Sheets API. In Google Auth Platform configure Branding, Audience (External for personal Google accounts), and add your own Google account as a test user if the app is in testing.
3. Under Clients, create a Web application OAuth client. Set Authorized JavaScript origins to exactly `https://rakindufernando.github.io` (no /budgetflow/ path). No redirect URI is needed for the GIS popup token model. Copy the public client ID ending in `.apps.googleusercontent.com`. Never use or share a client secret.
4. Open the published website, select Google setup, paste the public client ID, and select Save configuration. The ID is stored only in your browser's local storage. Repeat on another device with the same OAuth project and client ID, or set DEFAULT_CLIENT_ID in index.html for all users if desired.
5. Click Connect Google Sheets, choose your Google account, and approve the per-file permission. BudgetFlow will automatically create a private spreadsheet named BudgetFlow – Personal Finance v2 on the first successful connection. On subsequent logins it finds the same file and loads the records. You can open the connected sheet from Settings.
6. For security, short-lived access tokens and private records remain in memory; each new browser session requires a Google connection. Reconnect when the token expires. Disconnect clears the private data from the app session. Do not use demo mode for real finances. Demo entries are discarded when the Google connection succeeds.

Official documentation:
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://developers.google.com/identity/oauth2/web/guides/use-token-model
- https://developers.google.com/workspace/sheets/api/scopes

## Google Sheets storage and privacy
The browser uses short-lived access tokens kept in memory and the non-sensitive `drive.file` scope. The Drive API creates/discovers the app-specific file, and the Sheets API reads and writes five tabs (transactions, budgets, goals, bills, settings). No passwords, API keys, or financial data are saved in the repo. A default unused blank tab may remain. Do not edit headers. Do not run the first login in two browser tabs at the same time. Avoid simultaneous changes across devices: stale-record detection is best effort in direct Sheets mode, not an atomic database transaction. If duplicate databases are created, keep one active before reconnecting. Existing v1 Apps Script data is not automatically migrated to this new OAuth-created file. Copy the five data tabs' rows (excluding headers) from your existing private Sheet into the new Sheet only after checking format compatibility and backing up both files. Keep the same OAuth project to rediscover the same Sheet.

## Local assistant
Supports spending categories, category budget alerts, monthly comparison, current-month spending pace forecasts, next-month linear-regression forecasting using at least three prior recorded months, unusual spending detection using prior category medians, goals, bills, and purchase what-if calculation. No LLM or cloud AI calls. Responses depend on completeness of records and should not be treated as professional financial advice. Savings goals are manually recorded separately from expenses; marking a bill paid does not add a transaction. Remaining monthly balance means recorded income less expenses, not an actual bank balance.

## Preview and verification
Open index.html in a browser to try temporary demo mode. For live Google Sheets the HTTPS deployment and authorized OAuth client are required. The screenshots use fictional data. Prior local browser testing verified the original views and financial features. The final V2 connection wizard passes JavaScript syntax validation; simulated Google API tests confirm first-login spreadsheet creation, five-tab setup, record loading, and returning-login reuse without duplicate creation. Real Google account authorization, Google Sheets writes, and GitHub Pages deployment still require live verification. Free service quotas and terms can change.
