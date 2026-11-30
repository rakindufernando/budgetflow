# BudgetFlow AI V2.1

Private personal finance workspace. HTML5, CSS animations, JavaScript and Google Apps Script with Google Sheets persistence. Includes dashboard, transactions, budgets, goals, bills, reports, local statistical assistant and preferences. No paid AI API or separate server is needed.

## Simple one-time setup

Use your existing prepared BudgetFlow Personal Finance V2 Google spreadsheet. Keep its sharing restricted.

1. Open that spreadsheet. Choose Extensions > Apps Script.
2. Open [Code.gs](https://github.com/rakindufernando/budgetflow/blob/main/Code.gs) and use GitHub's Copy raw file control. Replace the starter Code.gs in the Apps Script editor with the entire copied script and save. The one script includes the entire application.
3. Select the setup function in the Apps Script editor toolbar, click Run, and grant Google authorization with your own account. The script validates the five existing worksheets and binds the database without deleting or replacing any records.
4. Choose Deploy > New deployment > Web app. Execute as Me; Who has access Only myself. Deploy, approve any additional Google permissions, and copy the web app URL ending in /exec.
5. Open that URL while signed into the same Google account. Bookmark it or paste it into the [GitHub Pages launcher](https://rakindufernando.github.io/budgetflow/) (requires Pages to be enabled). The launcher remembers the URL on that device.

Do not deploy with public or anonymous access. No API keys, OAuth client IDs, Google Picker or manual Cloud project required. Google may request spreadsheet permissions for the Apps Script backend. The script validates the account identity before opening the bound database.

## Storage and synchronization

The five existing worksheets are transactions, budgets, goals, bills and settings. Do not change their headers. The application reads existing records on entry, reloads after writes, and polls every 30 seconds while active, with a refresh on focus/visibility return. It avoids automatic refresh while editing or entering text. Backend mutations use script locks, validation and stale-record detection; direct concurrent edits in Sheets are not covered by the script lock. No sample data, temporary write mode, or financial records are included in the public repository. The app uses the spreadsheet ID stored in private Apps Script properties, not in the repository. GitHub Pages hosts a launcher; the private application and backend run on Google Apps Script.


## V2.1 Bank statement import

After updating the deployed Code.gs, the app automatically appends transaction metadata columns (account, direction, sourceKey, pairedId) and two account-name columns to settings, only when the original headers match and destination columns are empty. Existing records are not overwritten. Make a private backup of your spreadsheet before updating.

1. In Settings, edit preferences and name Bank account 1 and Bank account 2. Assign existing manually entered transactions to the correct accounts where known.
2. Open Transactions > Import statement (or Bank statements in the sidebar). Select the correct bank account, date order and amount layout. Upload a LKR PDF, then Scan PDF.
3. For scanned image PDFs, enable English OCR before scanning. For unsupported layouts, inspect extracted text or paste text, and add missing rows manually. PDF.js and Tesseract.js run in the browser; their free libraries and OCR language assets load over the internet. The application does not upload PDFs to an OCR API or store PDF files.
4. Check each date, description, amount, classification, direction, and category against the original statement. Select verified rows and save. Amounts without a reliable direction require manual classification.
5. Import each bank separately. For transfers, choose Internal transfer; if a matching previously stored record appears, select it to explicitly reclassify both sides. Suggestions compare different accounts, opposite directions, equal amounts and dates within two days. Do not select a match based on amount alone. If the second side is not yet present, save as an unpaired transfer. Later importing the other account allows linking the pair. Transfer amounts are excluded from combined income and expense totals but included in account activity reports; transfer fees remain expenses.
6. Exact repeated account/date/direction/amount/description combinations are skipped. If two legitimate transactions have identical details, enter the additional verified one manually. Possible same-amount duplicates, including older records without account labels, require review. Linked transfers must be unlinked before editing their amount, classification, date, account or direction or deleting. Unlinking leaves both sides classified as transfers until edited.

Limits: up to 20 MB and 40 PDF pages per scan; up to 500 selected rows per save. Date-led lines with decimal amounts are supported; bank-specific layouts, wrapped rows, empty debit/credit columns, OCR mistakes and unsigned amounts may require manual correction. Only LKR statements should be imported. No bank credentials or paid AI service required. Do not treat the inferred net account activity as a bank balance.

Synthetic parser and mocked backend tests passed for signed debit/credit, separate numeric debit-credit columns, running balance changes, date variants, duplicate suppression, matching transfers, unlinking and bank fees. Live PDF/OCR, real bank layouts and Apps Script writes still need testing after redeployment.

## Local assistant

Statistical forecasts, anomaly detection, budgets, affordability scenarios, savings goals and bills. No external LLM service. Results depend on the completeness of records. Savings goal amounts are manually recorded separately from expenses; marking a bill paid does not add an expense. Monthly net balance represents recorded income less recorded expenses, not a bank balance.

## Updating a deployed copy

Copy the latest Code.gs into the same Apps Script project. Save, then Deploy > Manage deployments > Edit > New version > Deploy. Keep the existing deployment and spreadsheet. No data migration is necessary for this release.

## Verification

JavaScript syntax checks passed for the launcher, embedded application and backend. The existing spreadsheet has the five expected worksheets. Live Apps Script deployment, account authorization and end-to-end writes/refresh need to be verified after the owner completes setup. Free service limits apply.

Official documentation: https://developers.google.com/apps-script/guides/web
