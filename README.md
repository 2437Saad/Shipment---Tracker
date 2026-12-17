# Shipment Tracker: avoiding port demurrage (Google Sheets + Apps Script)

A live shipment-tracking page I built so the team can see which import shipments still need bank documents before the vessel arrives, and who has to chase them. The goal is to clear cargo in time and avoid port demurrage.

> **Privacy note:** all counts, people's names and shipment references in the screenshot are blurred. Source code is not published because it contains business identifiers.

![Shipment tracker](assets/shipment-tracker.png)

## What it shows

- **Action counters:** shipments that need documents (ETD within a few days), need a bank guarantee (a set number of days after ETD), are missing and arriving within 3 working days, carry demurrage exposure, and the share of documents already received by the bank team.
- **Next 14 days at the port:** one block per shipment, placed on the day its vessel arrives. Friday and Saturday are hatched as off days, and days left are counted in working days. Tapping a day filters the list.
- **Who to chase:** open items per person, split into bank documents missing and D/O not released. Tapping a name filters the list.
- **WhatsApp numbers check:** lists the contacts whose numbers are missing so messages can actually be sent.
- **Filterable shipment list:** chips for *Needs action*, *Running: bank docs missing*, *Need Documents*, *Need BG*, *D/O pending* and *No ETA*, plus a search by HB/L or buyer. Each row shows the vessel status and a *Send to concern* button.

## How it works

The data lives in Google Sheets. The page reads it live (header shows the last update time) and has a *Refresh now* button and a light/dark toggle.

## Tech stack

Google Sheets · Google Apps Script web app · HTML/CSS/JavaScript

## Results

_Add your real numbers here, for example demurrage cost avoided or days saved. Leave this section out if you do not have measured figures._

## Author

Md Shahriar Ibne Saad
