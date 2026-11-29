# BudgetFlow 2.0 — Neon Finance

A responsive eight-view personal finance app with an animated radial balance chart, animated cash-flow line and bars, mobile bottom navigation, numeric keypad, budgets, goals, bills, reports, CSV/JSON exports and local financial analytics. Default LKR. No paid AI API, external libraries, server or hosting subscription required for ordinary personal use within provider quotas.

## Deploy and connect Google Sheets
1. In this repository's Settings > Pages, choose Deploy from a branch, main, / (root), Save. The expected address is https://rakindufernando.github.io/budgetflow/ after successful deployment.
2. In https://console.cloud.google.com/ create a project and enable Google Drive API, Google Sheets API and Google Picker API. Configure Google Auth Platform branding and External audience, and add your own account as a test user if in testing. Request only the drive.file scope.
3. Create a Web application OAuth client with Authorized JavaScript origin exactly https://rakindufernando.github.io (no path). No redirect URI is required for the popup token model.
4. Create a restricted browser API key for Google Picker API with website referrers https://rakindufernando.github.io/* and https://docs.google.com/*. Obtain the numeric Google Cloud project number. The client ID, key and project number must belong to the same project.
5. Open the deployed website and click Google setup. Enter these three public browser configuration values. Save configuration and click Connect Google Sheets. Choose your Google account and approve the file access permission.
6. On first authorization, select the prepared BudgetFlow Personal Finance V2 spreadsheet in Google Picker. The app validates the five sheet headers before marking the selected file for future discovery. It will not create a replacement spreadsheet. On subsequent sign-ins it discovers the same marked spreadsheet and loads its records. If a prior BudgetFlow database was already marked for this same OAuth project, it is reused to preserve records.
7. Repeat public configuration on another browser or device. Sign in and approve access when prompted. The website refreshes records every 30 seconds while connected and active, and on focus/visibility return, except while editing or entering information. Changes save directly to Sheets and immediately reload the records. Reconnect when Google's short-lived access token expires.

Official documentation:
- https://developers.google.com/identity/oauth2/web/guides/use-token-model
- https://developers.google.com/workspace/drive/picker/guides/web-picker
- https://developers.google.com/workspace/drive/picker/guides/web-picker-sample

## Privacy and persistence
Only the public browser configuration is stored locally. Access tokens and financial records stay in memory; disconnect clears them. No private records, secrets, or credentials are committed to GitHub. There is no temporary data mode. The five tabs are transactions, budgets, goals, bills and settings. Do not modify their headers. Stale-record detection is best effort rather than atomic cross-device transactions; avoid simultaneous edits to the same record. Back up any older spreadsheets before manually migrating compatible records. Google authorization and file selection are required to access an existing sheet; the connected Google Drive account used to create a sheet does not automatically authorize the deployed website.

## Local assistant
Supports spending categories, category budget alerts, monthly comparison, current-month spending pace forecasts, next-month linear-regression forecasting using at least three prior recorded months, unusual spending detection using prior category medians, goals, bills, and purchase what-if calculation. No LLM or cloud AI calls. Responses depend on completeness of records and should not be treated as professional financial advice. Savings goals are manually recorded separately from expenses; marking a bill paid does not add a transaction. Remaining monthly balance means recorded income less expenses, not an actual bank balance.

## Verification
The production source passes JavaScript syntax validation. The prepared Google Sheets database has five matching tabs and verified headers. Live Picker authorization, real writes, cross-device synchronization and GitHub Pages deployment require the user's Google Cloud configuration and browser authorization. Free service quotas and terms can change.
