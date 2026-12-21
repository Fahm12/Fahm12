### Fahmy Waleed

I am an accountant at a distribution company in Kafr El-Sheikh, Egypt, and the tools in these repos are the ones my own work kept needing: something to read an Arabic invoice, something to clean an export full of Arabic-Indic digits, something to match a bank statement against the ledger.

I finished a B.Sc. in artificial intelligence at Kafr El-Sheikh University in 2024, so my order was the other way round from most people's. The job came first, then the tools, then the reading.

Looking for a junior data or AI role, in Egypt or remote. [fahmyw194@gmail.com](mailto:fahmyw194@gmail.com)

## The three I would show first

- **[retail-real](https://github.com/Fahm12/retail-real)** — demand forecasting on a year of a UK wholesaler's real invoices (UCI Online Retail II): 100 products, 374 days, six-fold rolling-origin backtest. Daily WAPE **0.938** against **1.003** for the best simple rule, 6.5% lower error. On weekly totals an 8-week average matches the model (0.5874 against 0.5877), and the README says so instead of hiding it. 6 tests.
- **[arabic-docs](https://github.com/Fahm12/arabic-docs)** — an Arabic document assistant that answers with the passage and its source, running entirely in the browser: no server, no API key. **hit@1 0.974** (38 of 39 hand-written questions) against **0.821** for plain keyword search, hit@3 1.000, MRR 0.987, over 2,649 passages from 143 Arabic Wikipedia articles. [Live demo](https://fahm12.github.io/arabic-docs/).
- **[arabic-invoice-reader](https://github.com/Fahm12/arabic-invoice-reader)** — drop an Arabic supplier invoice on the page and get the total, the VAT and its rate, both dates and the invoice number, each with the page it came from, then the invoice checked against its own arithmetic. Every field correct and **arithmetic consistent on 12 of 12** generated Arabic invoices. [Live demo](https://fahm12.github.io/arabic-invoice-reader/).

Demos that run in the browser, nothing to install:

- [Arabic document assistant](https://fahm12.github.io/arabic-docs/). Ask in Arabic, get the passage and the article it came from.
- [Arabic invoice reader](https://fahm12.github.io/arabic-invoice-reader/). Drop a PDF, get the figures with their page.
- [Egyptian Arabic review sentiment](https://fahm12.github.io/arabic-sentiment/). Paste a review, get positive or negative. Macro F1 0.798, against 0.404 for always guessing the commonest class.
- [Demand dashboard](https://fahm12.github.io/retail-sales-forecasting/). 60 SKUs over 73 days of real exports from my company. 20.8% lower error than the best baseline, then reorder points.
- [Invoice line classifier](https://fahm12.github.io/invoice-lines/). Paste the text of an Arabic invoice and it splits into title, header, item, total and footer.
- [Car price model](https://fahm12.github.io/car-price-regression/). The trained model, exported and running in the page.

The rest, with the numbers and the limits in each README:

- [arabic-rag-chatbot](https://github.com/Fahm12/arabic-rag-chatbot). Answers Arabic questions from a company's documents and cites the section behind each answer. hit@1 83%, hit@3 96% on 54 labelled questions, 47 tests.
- [bank-reconciliation](https://github.com/Fahm12/bank-reconciliation). Matches a bank statement to the ledger and explains every line that does not match. 96% of the true pairs matched, 40 tests.
- [arabic-invoice-extractor](https://github.com/Fahm12/arabic-invoice-extractor). Arabic PDF invoices to checked Excel and JSON, with the invoice's own arithmetic checked line by line. 50 tests.
- [three-way-match](https://github.com/Fahm12/three-way-match). Purchase order, goods receipt and invoice matched up, including what happens when the supplier writes the item name their own way.
- [forecast-split-audit](https://github.com/Fahm12/forecast-split-audit). One demand model under three splits and two leaked feature sets, and which of those numbers you can actually believe.
- [excel-audit](https://github.com/Fahm12/excel-audit). Four formula defects an accountant finds by eye, named with the cell and the reason.

Smaller pieces: [ar-clean](https://github.com/Fahm12/ar-clean) for Arabic-Indic digits, money cells and dates; [ar-tafqeet](https://github.com/Fahm12/ar-tafqeet) for amounts spelled in Arabic words on invoices and cheques; [pos-excel-reports](https://github.com/Fahm12/pos-excel-reports) for turning POS exports into the seven sheets accounting asks for; [retail-sales-sql](https://github.com/Fahm12/retail-sales-sql) for the same sales data in SQL.

Longer write-ups with screenshots: https://fahm12.github.io/

Python, pandas, scikit-learn, SQL. Arabic and English.
