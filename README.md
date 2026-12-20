### Fahmy Waleed

I am an accountant at a distribution company in Kafr El-Sheikh, Egypt, and the tools in these repos are the ones my own work kept needing: something to read an Arabic invoice, something to clean an export full of Arabic-Indic digits, something to match a bank statement against the ledger.

I finished a B.Sc. in artificial intelligence at Kafr El-Sheikh University in 2024, so my order was the other way round from most people's. The job came first, then the tools, then the reading.

Looking for a junior data or AI role, in Egypt or remote. [fahmyw194@gmail.com](mailto:fahmyw194@gmail.com)

Demos that run in the browser, nothing to install:

- [Egyptian Arabic review sentiment](https://fahm12.github.io/arabic-sentiment/). Paste a review, get positive or negative. Macro F1 0.798, against 0.404 for always guessing the commonest class.
- [Demand dashboard](https://fahm12.github.io/retail-sales-forecasting/). 60 SKUs over 73 days of real exports from my company. 20.8% lower error than the best baseline, then reorder points.
- [Invoice line classifier](https://fahm12.github.io/invoice-lines/). Paste the text of an Arabic invoice and it splits into title, header, item, total and footer.
- [Car price model](https://fahm12.github.io/car-price-regression/). The trained model, exported and running in the page.

The bigger repos, with the numbers and the limits in each README:

- [arabic-rag-chatbot](https://github.com/Fahm12/arabic-rag-chatbot). Answers Arabic questions from a company's documents and cites the section behind each answer. hit@1 83%, hit@3 96% on 54 labelled questions, 47 tests.
- [bank-reconciliation](https://github.com/Fahm12/bank-reconciliation). Matches a bank statement to the ledger and explains every line that does not match. 96% of the true pairs matched, 40 tests.
- [arabic-invoice-extractor](https://github.com/Fahm12/arabic-invoice-extractor). Arabic PDF invoices to checked Excel and JSON, with the invoice's own arithmetic checked line by line. 50 tests.
- [three-way-match](https://github.com/Fahm12/three-way-match). Purchase order, goods receipt and invoice matched up, including what happens when the supplier writes the item name their own way.
- [forecast-split-audit](https://github.com/Fahm12/forecast-split-audit). One demand model under three splits and two leaked feature sets, and which of those numbers you can actually believe.

Smaller pieces: [ar-clean](https://github.com/Fahm12/ar-clean) for Arabic-Indic digits, money cells and dates; [ar-tafqeet](https://github.com/Fahm12/ar-tafqeet) for amounts spelled in Arabic words on invoices and cheques; [pos-excel-reports](https://github.com/Fahm12/pos-excel-reports) for turning POS exports into the seven sheets accounting asks for; [retail-sales-sql](https://github.com/Fahm12/retail-sales-sql) for the same sales data in SQL.

Longer write-ups with screenshots: https://fahm12.github.io/

Python, pandas, scikit-learn, SQL. Arabic and English.
