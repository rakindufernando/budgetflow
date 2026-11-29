# BudgetFlow 2.0 — Neon Finance

A responsive eight-view personal finance app with an animated radial balance chart, animated cash-flow line and bars, mobile bottom navigation, numeric keypad, budgets, goals, bills, reports, CSV/JSON exports and local financial analytics. Default LKR. No paid AI API, external libraries, server or hosting subscription required for ordinary personal use within provider quotas.

## Deploy to GitHub Pages
1. Create a new public repository named `budgetflow` at https://github.com/new. Do not upload your real financial information, access tokens, Google Sheet exports, or any private configuration. Public repository means source code is public, not your private spreadsheet.
2. Upload `index.html` and this README to the root of the main branch. In Settings > Pages, choose Deploy from a branch, main, / (root), Save. The published URL will be displayed by GitHub.
3. In https://console.cloud.google.com/ create a project. Enable Google Drive API and Google Sheets API. In Google Auth Platform configure the app's branding, audience (External for personal Google accounts), and add your own Google account as a test user while in testing. Create a Web application OAuth client. Add the exact GitHub Pages origin (e.g. `https://YOUR-USERNAME.github.io`, no path) to Authorized JavaScript origins. No redirect URI is needed for the GIS popup token model. Review Google consent and testing limitations.
4. Replace `REPLACE_WITH_GOOGLE_WEB_CLIENT_ID` inside index.html with your Web OAuth client ID (ends with `.apps.googleusercontent.com`). The public client ID is not a password. Never put client secrets in browser code. Commit and wait for GitHub Pages to deploy the change.
5. Open the HTTPS site, click Connect Google Sheets, choose your Google account and allow the requested per-file access. A private spreadsheet is automatically created on the first connection, and found again on later logins using the same Google account and Cloud project. No public Sheet sharing is needed. Use Reconnect Google when the access token expires. Disconnect clears financial data from the browser session. Do not add real transactions while in demo mode. Demo data is temporary and discarded upon connection.

Official documentation:
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://developers.google.com/identity/oauth2/web/guides/use-token-model
- https://developers.google.com/workspace/sheets/api/scopes

## Google Sheets storage and privacy
The browser uses short-lived access tokens kept in memory and the non-sensitive `drive.file` scope. The Drive API creates/discovers the app-specific file, and the Sheets API reads and writes five tabs (transactions, budgets, goals, bills, settings). No passwords, API keys, or financial data are saved in the repo. A default unused blank tab may remain. Do not edit headers. Do not run the first login in two browser tabs at the same time. Avoid simultaneous changes across devices: stale-record detection is best effort in direct Sheets mode, not an atomic database transaction. If duplicate databases are created, keep one active before reconnecting. Existing v1 Apps Script data is not automatically migrated to this new OAuth-created file. Copy the five data tabs' rows (excluding headers) from your existing private Sheet into the new Sheet only after checking format compatibility and backing up both files. Keep the same OAuth project to rediscover the same Sheet.

## Local assistant
Supports spending categories, category budget alerts, monthly comparison, current-month spending pace forecasts, next-month linear-regression forecasting using at least three prior recorded months, unusual spending detection using prior category medians, goals, bills, and purchase what-if calculation. No LLM or cloud AI calls. Responses depend on completeness of records and should not be treated as professional financial advice. Savings goals are manually recorded separately from expenses; marking a bill paid does not add a transaction. Remaining monthly balance means recorded income less expenses, not an actual bank balance.

## Preview and verification
Open index.html in a browser to try temporary demo mode. For live Google Sheets the HTTPS deployment and authorized OAuth client are required. The screenshots use fictional data. Local browser testing verifies the original seven views, income/expenses, balance, budget warnings, goals, bills, editing/search, reports, settings and mobile width. The local assistant and deployment adapter require live authorization for end-to-end cloud verification. Free service quotas and terms can change.
