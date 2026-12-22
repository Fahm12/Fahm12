### Fahmy Waleed

I am an accountant at a distribution company in Kafr El-Sheikh, Egypt, and the tools in these repos are the ones my own work kept needing: something to read an Arabic invoice, something to clean an export full of Arabic-Indic digits, something to match a bank statement against the ledger.

I finished a B.Sc. in artificial intelligence at Kafr El-Sheikh University in 2024, so my order was the other way round from most people's. The job came first, then the tools, then the reading.

Looking for a junior data or AI role, in Egypt or remote. [fahmyw194@gmail.com](mailto:fahmyw194@gmail.com)

## The four I would show first

- **[retail-real](https://github.com/Fahm12/retail-real)** — demand forecasting on a year of a UK wholesaler's real invoices (UCI Online Retail II): 100 products, 374 days, six-fold rolling-origin backtest. Daily WAPE **0.938** against **1.003** for the best simple rule, 6.5% lower error. On weekly totals an 8-week average matches the model (0.5874 against 0.5877), and the README says so instead of hiding it. 6 tests.
- **[arabic-docs](https://github.com/Fahm12/arabic-docs)** — an Arabic document assistant that answers with the passage and its source, running entirely in the browser: no server, no API key. **hit@1 0.974** (38 of 39 hand-written questions) against **0.821** for plain keyword search, hit@3 1.000, MRR 0.987, over 2,649 passages from 143 Arabic Wikipedia articles. [Live demo](https://fahm12.github.io/arabic-docs/).
- **[bank-call-list](https://github.com/Fahm12/bank-call-list)** — a bank campaign call list ranked by a model, on 41,188 real phone contacts: for clients the bank had never spoken to before, half the conversions land in **31% of the calls** against **48%** for calling in list order and 70% for the "call the ones who said yes last time" rule. The call-duration column is kept out, because it lifts AUC from 0.80 to 0.95 and is only known after the call. [Live demo](https://fahm12.github.io/bank-call-list/).
- **[arabic-invoice-reader](https://github.com/Fahm12/arabic-invoice-reader)** — drop an Arabic supplier invoice on the page and get the total, the VAT and its rate, both dates and the invoice number, each with the page it came from, then the invoice checked against its own arithmetic. On real Arabic invoices it had never seen, measured blind: **16 of 20 field checks**; after fixing what those failures showed, **34 of 35** on the same files. Every field correct on 12 generated invoices. [Live demo](https://fahm12.github.io/arabic-invoice-reader/).

Demos that run in the browser, nothing to install:

- [Arabic document assistant](https://fahm12.github.io/arabic-docs/). Ask in Arabic, get the passage and the article it came from.
- [Arabic invoice reader](https://fahm12.github.io/arabic-invoice-reader/). Drop a PDF, get the figures with their page.
- [Call list ranking](https://fahm12.github.io/bank-call-list/). Set how many calls you have, see what each strategy reaches.
- [Invoice line classifier](https://fahm12.github.io/invoice-lines/). Paste the text of an Arabic invoice and it splits into title, header, item, total and footer.

The rest, with the numbers and the limits in each README:

- [arabic-rag-chatbot](https://github.com/Fahm12/arabic-rag-chatbot). Answers Arabic questions from a company's documents and cites the section behind each answer. hit@1 83%, hit@3 96% on 54 labelled questions, 47 tests.
- [bank-reconciliation](https://github.com/Fahm12/bank-reconciliation). Matches a bank statement to the ledger and explains every line that does not match. 96% of the true pairs matched, 40 tests.
- [three-way-match](https://github.com/Fahm12/three-way-match). Purchase order, goods receipt and invoice matched up, including what happens when the supplier writes the item name their own way.
- [excel-audit](https://github.com/Fahm12/excel-audit). Four formula defects an accountant finds by eye, named with the cell and the reason.

Longer write-ups with screenshots: https://fahm12.github.io/

Python, pandas, scikit-learn, SQL. Arabic and English.
