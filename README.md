# Software – Dharti

In-house web applications for **Dharti Dredging & Infrastructure Ltd**. They cover site expenses, fuel, procurement, inventory and approvals. They run on the company's own server, and every application repository is private.

## Applications

| Application | What it does | Built with |
|---|---|---|
| **InsiteFuel** | Fuel management for project sites. Operators record shifts and fuel issues, Managers transfer fuel between sites and review the work, and an append-only ledger keeps every balance traceable. | Python, FastAPI, PostgreSQL |
| **ReqFlow** | Purchase requisitions from request to approval, through the full procurement workflow. | TypeScript, Node.js, PostgreSQL |
| **AppNote** | Approval notes. It compares several quotations on price, delivery, payment terms and technical fit, records the accounts checks, and produces the Word document with every annexure. | Node.js, PostgreSQL |
| **docAI** | Reads vendor quotations (PDFs and scans) with a locally run AI model and hands the extracted values to AppNote. A person checks every value before it is used. | Python, Ollama, Tesseract |
| **SiteXpense** | Site expense management. Expenses entered at sites go through checker, purchase, operations and accounts review, with project access, funds and balances. | Node.js, Express, PostgreSQL |
| **SiteRoad** | Site expense management with a staged review chain, from site user up to accounts head, and confirmed fund receipts. | Node.js, Express, PostgreSQL |
| **Routeback** | Travel reimbursement for trips to project sites and back. It is built to fold into a future HR platform. | Python, FastAPI, PostgreSQL |
| **Site ERP** | Multi-site inventory, procurement from purchase order to goods receipt, bills, payments, approvals and vendors, with barcode inventory audits checked against the ledger. | Node.js, PostgreSQL |

## Developers

| Developer | GitHub | Period |
|---|---|---|
| Shashank Singh Parihar | [@ShashankSP233](https://github.com/ShashankSP233) | Aug 2026 – Dec 2026 |

To date, Shashank Singh Parihar is the only developer of these applications.
