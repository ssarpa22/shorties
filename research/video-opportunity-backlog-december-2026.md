# Video opportunity backlog: buyer-intent screen tutorials (December 2026)

## Editorial principle

Every video must solve one exact job. Titles below are hypotheses derived from public buyer requests and workflow patterns, not verified YouTube search-volume claims. Make the tutorial useful without buying the featured software where possible. Use synthetic data, show the result, include failure handling, and offer a downloadable template or checklist only when it adds real utility.

Priority codes:
- P0 = first batch; simple reproducible task, strong service/lead bridge.
- P1 = next batch after first feedback.
- P2 = hold until platform/API expertise and audience signal exist.

## P0 — CSV, spreadsheet and import reliability

| ID | Search-shaped title hypothesis | Viewer problem / promise | Demonstration | CTA / revenue route | Tool candidates | Risk |
|---|---|---|---|---|---|---|
| CSV01 | Clean a Messy CSV in Excel Without Losing Leading Zeros | IDs like 000123 must remain text | Synthetic supplier export; preserve IDs; log changes | Free checklist → fixed-scope cleanup lead | Excel / LibreOffice | Low |
| CSV02 | Find Duplicates in Excel: Exact Duplicates vs Conflicting Records | Avoid deleting two legitimate records | Show exact duplicate vs same email/different invoice | Duplicate audit template → service | Excel / Sheets | Low |
| CSV03 | Combine Monthly CSV Files Into One Clean Report | Consolidate inconsistent monthly exports | Folder of synthetic monthly CSVs; normalize headers | Template + reporting setup | Power Query / Sheets | Medium |
| CSV04 | Fix Dates and Decimal Separators Before Importing a CSV | Avoid day/month swaps and currency corruption | Mixed locale date/decimal dataset | Data cleanup service | Excel / LibreOffice | Medium |
| CSV05 | Compare Two Excel Lists and Find Missing Customers or Orders | Identify records present in one export only | XLOOKUP/Power Query anti-join | Reconciliation template | Excel | Low |
| CSV06 | Prepare a CSV for Airtable or n8n: 7 Checks Before Import | Prevent import failures | Validate headers, blanks, IDs, duplicates, date types | Checklist + affiliate where eligible | Sheets / Airtable / n8n | Medium |
| CSV07 | Turn a Messy Sales Export Into a Weekly Business Report | Get usable owner numbers from raw data | Synthetic marketplace sales export | Dashboard template + lead | Sheets / Excel | Medium |
| CSV08 | Clean 10,000 Rows Without Editing the Original File | Safer repeatable cleanup | Copy, normalize, exception report, change log | Paid batch cleanup | Python / Power Query | Medium |

## P0 — Broken workflow rescue

| ID | Search-shaped title hypothesis | Viewer problem / promise | Demonstration | CTA / revenue route | Tool candidates | Risk |
|---|---|---|---|---|---|---|
| FIX01 | Make.com Scenario Keeps Failing? Find the Exact Module | Diagnose common module failures | Synthetic scenario and run history | Diagnostic lead + Make affiliate | Make | Medium |
| FIX02 | Stop Duplicate Rows in Google Sheets From a Webhook | Prevent duplicate writes on retries | Idempotency key and lookup-before-create | Workflow repair service | Make / n8n / Sheets | Medium |
| FIX03 | Why Your Automation Stops After Renaming a Spreadsheet Column | Explain field mapping breakage | Rename/recreate field; inspect mapping | Rescue audit | Make / Airtable | Medium |
| FIX04 | n8n Workflow Runs Twice? Add a Safe Duplicate Check | Prevent duplicate actions | Stable event ID and execution guard | Workflow template/service | n8n | Medium |
| FIX05 | Gmail to Google Sheets: Fix Wrong Columns and Missing Rows | Repair a simple integration | Map fields and test edge cases | Small paid fix | Make / Apps Script | Medium |
| FIX06 | How to Debug a Webhook That Suddenly Stopped Working | Trace request, response, auth and payload | Mock webhook payload; no real credentials | Diagnostic service | n8n / Make | High |
| FIX07 | Build an Automation Error Log So Failures Don't Go Unnoticed | Surface failures for humans | Error branch → log sheet → alert | Monitoring add-on/managed service | n8n / Make | Medium |
| FIX08 | Test an Automation Safely Before Connecting Real Customers | Avoid damaging production data | Copy base, synthetic records, test matrix | Audit checklist/service | Any workflow platform | Medium |

## P0 — Owner visibility and lead operations

| ID | Search-shaped title hypothesis | Viewer problem / promise | Demonstration | CTA / revenue route | Tool candidates | Risk |
|---|---|---|---|---|---|---|
| OPS01 | Track Every New Enquiry in Google Sheets Automatically | Stop losing form leads | Form → sheet → owner assignment | Template + setup service | Google Forms / Sheets | Medium |
| OPS02 | Send a Daily List of Leads Nobody Has Followed Up | Make forgotten leads visible | Filter pending leads, scheduled digest | CRM/automation affiliate | Sheets / Make | Medium |
| OPS03 | Build a Simple Sales Pipeline in Google Sheets | One-person business visibility | Stages, next action, date, status | Template/product | Sheets | Low |
| OPS04 | Create a Weekly Cash-In and Sales Summary From Two Exports | Stop manual reporting | Sales CSV + payments CSV reconcile | Report automation lead | Excel / Sheets | Medium |
| OPS05 | Make a Booking Reminder That Stops When Someone Replies | Reduce no-shows without spam | Consent-based reminder, stop conditions | Booking/SMS affiliate | Calendar / Make | High |
| OPS06 | Turn Website Form Submissions Into Tasks and Email Alerts | Route enquiries to the right person | Form → task → email alert | Form/PM affiliate | Jotform / ClickUp | Medium |

## P1 — Documents and ecommerce operations

| ID | Search-shaped title hypothesis | Viewer problem / promise | Demonstration | CTA / revenue route | Tool candidates | Risk |
|---|---|---|---|---|---|---|
| DOC01 | Extract Invoice Details From PDFs Into a Spreadsheet (With Human Review) | Reduce manual entry | Synthetic invoice; confidence/exception column | PDF/OCR affiliate + prototype service | OCR / Sheets | High |
| DOC02 | Save Email Attachments to the Right Google Drive Folder Automatically | Organize incoming documents | Sender/subject rules, naming and log | Storage/automation affiliate | Gmail / Drive / Make | Medium |
| DOC03 | Create a Missing-Information Queue for Supplier Invoices | Stop silently accepting incomplete records | Required fields + review status | Intake workflow service | Forms / Sheets | Medium |
| ECOM01 | Make a Low-Stock Alert From a Shopify Export | Avoid stock surprises | SKU threshold and alert; read-only | Shopify app/affiliate | Shopify / Sheets | Medium |
| ECOM02 | Combine Orders From Two Stores Into One Inventory Report | Reconcile multiple sales channels | Synthetic exports and SKU normalization | Ecommerce operations service | Sheets / Power Query | High |
| ECOM03 | Find Orders With Missing Tracking Numbers Automatically | Catch fulfillment exceptions | Orders export, status rules, exception list | Ecommerce tool partner | Shopify / Sheets | Medium |
| ECOM04 | Clean Product SKUs Before Importing Them Into Shopify | Prevent import errors | SKU normalization with review rows | Fixed-scope data cleanup | CSV / Sheets | Medium |

## P2 — Advanced builds (do not start here)

| ID | Topic | Why defer |
|---|---|---|
| ADV01 | AI agent that handles WhatsApp customer support | Consent, accuracy, API/provider costs, escalation and privacy burden |
| ADV02 | Multi-agent sales CRM | High integration complexity and difficult to prove ROI on a new channel |
| ADV03 | Full Shopify inventory sync across multiple warehouses | Inventory race conditions, API limits, refunds and financial consequences |
| ADV04 | AI invoice approval and payment automation | Financial control and hallucination risk; human approval mandatory |
| ADV05 | Scrape leads and auto-send cold outreach | Platform terms, privacy, spam and deliverability risks |

## Production structure (repeatable)

1. Open with the exact pain and final outcome (0:00–0:20).
2. Show the input mess / current failure (0:20–0:50).
3. Build one workflow in real time, narrating decisions.
4. Show at least one failure/edge case and how it is handled.
5. Show final output and limitations; do not imply the demo is a client case.
6. Offer one next action: template, checklist, related video or scoped diagnostic.
7. Disclose affiliate/sponsor relationship clearly and keep editorial judgement independent.

## Video validation scorecard

Before production, record:
- exact search phrase and where it came from (community/job post/customer question);
- competing videos: channel size, upload age, current views, views/day, title format, video length;
- whether top results actually solve the exact problem;
- software paywall/API dependency;
- whether the demo can be made with synthetic data at $0;
- service/affiliate/sponsor path;
- policy/privacy risk;
- expected production hours.

After publishing, record at 48h, 7d, 30d and 90d:
- impressions, CTR, average view duration, retention at 30s;
- YouTube Search, Suggested, External and Google Search traffic;
- clicks to resource/service/affiliate page;
- qualified enquiries, replies, booked calls, paid work and revenue;
- production hours and support burden.

Do not kill a video on first-day views alone. Search-led tutorials need an appropriate 30/90-day read, but do not assume they will rank.

## First 6-video experiment

Publish in one cluster to make the channel coherent:
1. CSV01 — preserve leading-zero IDs.
2. CSV02 — exact duplicates vs conflicting records.
3. CSV04 — dates and decimal separators.
4. CSV06 — pre-import validation.
5. FIX02 — duplicate webhook rows.
6. CSV07 — raw export to weekly report.

This sequence tests whether viewers want file cleanup, workflow reliability and owner reporting. Each video should link to the next and to one genuinely useful companion resource. Do not simultaneously launch unrelated AI news, general software reviews and entertainment formats; that would make results hard to interpret.

## Language experiment

Do not assume English automatically wins because the addressable audience is larger, or Spanish automatically wins because production is easier. Use the same core problem as a controlled test:
- one English tutorial and one Spanish version with distinct narration/title/description, not a duplicate upload with identical packaging;
- compare impressions, search traffic, qualified comments, clicks and actual enquiries by language/geography;
- avoid mixing languages randomly within the same channel until the audience response is clear.
If English narration is comfortable and accurate, it is viable; if it reduces clarity or production speed materially, Spanish is a valid first test. No face is required.

## Notes

The list is a research backlog, not a promise of search demand. The first 6 topics are hypotheses chosen because they can be demonstrated on a modest Windows PC using spreadsheets, synthetic files and lightweight automation. Do not use real customer records in demonstrations.
