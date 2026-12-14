# Dispatch Order Manager

**Version 1.4 Beta | Developed by Ross Hutton**

[Open the application](https://h20apple.github.io/Dispatch-Order-Manager/)

## Overview

Dispatch Order Manager is a browser-based warehouse dispatch tool designed to simplify production order entry, separate depot requirements, calculate dolly allocations and generate clear printable labels. It is a standalone project and does not replace the original Dolly Calculator.

## Features

- Responsive interface designed for phones, tablets and desktop browsers.
- Operator name entry and change-name function.
- Manual entry and CSV/TSV/text import.
- Multiple products and depots in a single working order.
- Individual tray quantities, units per tray and dolly capacities per row.
- Live dolly breakdown in manual mode.
- Editable order table, individual row removal and clear-order confirmation.
- Local automatic order saving.
- Printing by current depot, selected product, selected depot or all saved orders.
- A4 landscape labels, two side by side, with a dashed cutting line.
- Local audit history and JSON export.
- No database, API keys or paid backend required.

## Getting started

1. Open the website and enter your name.
2. Choose Manual entry or Import order.
3. Enter or import depot requirements.
4. Verify quantities and capacities.
5. Print the required labels.

## Manual mode

Manual entry opens by default. Enter the depot name, total trays, units per tray and dolly capacity. R-code and product name are optional; blank R-codes become MANUAL. Suggested depots include Cumbernauld, Enfield, Faversham, Bristol, Gist Thatcham, Hemel, Barnsley, Crewe, ROI and NI. Other names can be entered freely.

- **Add depot to order:** saves the row and clears the depot and tray fields for the next entry.
- **Print this depot:** prints the current entry without saving it.
- **Print saved orders:** prints all rows already added.

## Import mode

Upload a CSV, TSV or text file, or paste spreadsheet rows. Use one row per product/depot combination, with columns in this order:

```csv
R-code,Product,Depot,Trays,Units per tray,Dolly capacity
TEST,Example product,Cumbernauld,37,6,36
TEST,Example product,Enfield,53,6,36
TEST,Example product,Faversham,59,6,36
```

The header is optional. Missing capacity defaults to 36. Import appends rows to the current order; it does not automatically replace or deduplicate them. Review every imported quantity. The Load test order button provides example data and asks before replacing an existing order.

## Dolly calculation

All order quantities represent **trays**, not packs. Units per tray is stored as product information and does not divide or otherwise change the tray count.

Supported dolly capacities: **24, 36, 40 and 80 trays**.

Number of dollies = ceiling(total trays / capacity).

Each dolly receives the lesser of the remaining trays and its capacity. The final dolly is never rounded up.

| Total trays | Capacity | Printed quantities |
| ---: | ---: | --- |
| 37 | 36 | 36 + 1 |
| 53 | 36 | 36 + 17 |
| 59 | 36 | 36 + 23 |
| 81 | 40 | 40 + 40 + 1 |
| 80 | 80 | 80 |

## Review and printing

Edit individual fields in the review table, add or remove rows, and check the overall tray total. Use the product and depot filters in Print labels to narrow the selection, or leave both set to All.

Each printed label contains only:

- Depot name
- Large bold actual tray quantity
- Dolly sequence, such as 1 of 2

Two labels fit side by side on an A4 landscape page. An odd final label occupies one half. Labels are generated independently for each order row; duplicate depot rows are not merged. The browser print dialog handles printer selection and PDF saving where supported. Use A4 landscape and disable browser headers and footers if necessary. Check print preview before sending labels.

## Operator identification and audit log

Operators enter a name before accessing the workspace. Change name ends the current session and prompts for another name.

The audit log records:

| Event | Information |
| --- | --- |
| Session started | Operator and timestamp |
| Session ended | Operator and timestamp when Change name is used |
| Order changed | Operator, timestamp and before/after order data |
| Print requested | Operator, timestamp and generated label details |

The newest 200 events are displayed in the interface. Export audit log downloads the stored history as JSON.

## Storage and privacy

The application uses browser localStorage for orders and audit history, and sessionStorage for the operator name. No database or server-side order storage is used. The public GitHub repository contains application source code, not the orders entered in the browser.

Data is specific to the browser/device and is not synchronised. Clearing browser data may erase orders and audit records. Export the audit history regularly if it is required for record keeping.

Name entry is self-reported, not authenticated. The audit log is not tamper-proof and cannot confirm successful physical printing. Closing a browser does not necessarily create a session-ended event. Do not treat this beta as a validated compliance or traceability system.

## Current limitations and roadmap

- Native Excel workbooks, photographs and PDF order recognition are not implemented. Convert spreadsheets to the supported row format first.
- The original multi-column production order sheet is not automatically parsed.
- No automatic product lookup, date-code tracking or dispatch-date tracking is implemented.
- No shared accounts, central database or cross-device audit history.
- Printed labels intentionally omit product identifiers; keep different products organised to avoid mixing labels.
- Browser and physical printer compatibility require operational testing.

Potential future improvements include production-sheet recognition, product lookup and more import validation.

## Technology and deployment

Built with HTML, CSS and vanilla JavaScript in index.html. Hosted using GitHub Pages. To deploy, select Settings > Pages > Deploy from a branch, then main and / (root), and save. No build step is required.

## Version history

| Version | Changes |
| --- | --- |
| 1.0 Beta | Order entry, import, depot filtering, tray calculations and printing |
| 1.1 Beta | Dedicated manual mode and live dolly breakdown |
| 1.2 Beta | Direct current-depot and saved-order print buttons |
| 1.3 Beta | Responsive dashboard redesign and clearer controls |
| 1.4 Beta | Operator name entry, local audit log and JSON export |

---

**Developed by Ross Hutton — Dispatch Order Manager 1.4 Beta.**
