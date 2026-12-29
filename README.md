# The Warehouse v1

A dark-theme "command centre" dashboard prototype for supply chain and business operations. It is a front-end demo: plain HTML, CSS and JavaScript, no framework, no build step, no backend.

> **All data in this repo is sample data.** Every company, person, email address, phone number, price, payroll figure and investment value is made up for the demo. Email addresses use the reserved `.example` domain. Nothing here is real client, supplier or personal data.

## What is in it

| Page | What it shows |
|---|---|
| `index.html` | Home launchpad: calendar, tasks, news feed |
| `crm.html` | Client CRM: accounts, health score, SEO targets, projects |
| `pipeline.html` | Leads pipeline with stages, value and win/loss metrics |
| `scm_ops.html` | Supply chain operations: suppliers, shipments, negotiation helper |
| `freight_intel.html` | Freight intelligence |
| `incoterms.html` | Incoterms reference |
| `suppliers.html` | Supplier directory with ratings (saved in the browser) |
| `draft_desk.html` | Drafting desk for supply chain messages |
| `research.html` | Research terminal |
| `social_intel.html` | Content and competitor tracking board |
| `investment.html` | Portfolio monitor (sample holdings, live FX and crypto prices) |
| `team_payroll.html` | Team and payroll shell |
| `memory_vault.html` | Notes and ideas archive |

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. Some pages call free public APIs (exchange rates, crypto prices) and fall back gracefully when offline.

## Status

Version 1 of an internal dashboard idea, kept as a design and front-end reference. It is not connected to any real system, account or database.

## Licence

No licence is set yet. You can view the code; please ask before reusing it.
