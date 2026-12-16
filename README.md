### Fahmy Waleed

AI engineer in Egypt. I build Arabic-first tools for accounting and retail data: reading invoices, answering questions from documents, and forecasting demand.

Open to AI/ML and data roles, remote or in Egypt.

**Three you can click right now**

| Demo | What it shows |
| --- | --- |
| [Demand-forecasting dashboard](https://fahm12.github.io/retail-sales-forecasting/) | 60 SKUs over 73 days of real, anonymised exports: 20.8% lower error than the best baseline, then reorder points |
| [Retail SQL dashboard](https://fahm12.github.io/retail-sales-sql/) | Star schema, reorder-point view and ABC analysis over the same data |
| [Arabic review sentiment](https://fahm12.github.io/arabic-sentiment/) | Paste an Egyptian Arabic review, get positive or negative: macro F1 0.798 against 0.404 for always guessing the commonest class |

**Three I would show first**

| Project | What it does | The number |
| --- | --- | --- |
| [arabic-rag-chatbot](https://github.com/Fahm12/arabic-rag-chatbot) | Arabic document Q&A that cites the section behind every answer | hit@1 83%, hit@3 96%, MRR 0.898 on 54 labelled questions, 47 tests |
| [arabic-invoice-extractor](https://github.com/Fahm12/arabic-invoice-extractor) | Arabic PDF invoices to validated Excel and JSON | 50 tests; every line, the VAT and the total are checked against the invoice's own arithmetic |
| [retail-sales-forecasting](https://github.com/Fahm12/retail-sales-forecasting) | Daily SKU demand against honest baselines | WAPE 0.718 against 0.906 for the best baseline, 20.8% lower error, 28 tests |

**Also here**

- [ar-tafqeet](https://github.com/Fahm12/ar-tafqeet): amounts spelled in Arabic words for invoices and cheques, 22 tests
- [ar-clean](https://github.com/Fahm12/ar-clean): Arabic-Indic digits, money cells, dates and Arabic text cleaned before analysis, 64 tests
- [retail-sales-sql](https://github.com/Fahm12/retail-sales-sql): star schema, reorder-point view and ABC analysis in SQL
- [pos-excel-reports](https://github.com/Fahm12/pos-excel-reports): POS exports to seven verified Excel accounting sheets, 24 tests
- [bank-reconciliation](https://github.com/Fahm12/bank-reconciliation): matches a bank statement to the ledger and explains every line that does not match, 40 tests
- [arabic-sentiment](https://github.com/Fahm12/arabic-sentiment): the code behind the sentiment demo, 7 tests and a training script that prints the numbers

**How these are built.** The three above ship with tests and a README that states the problem, the approach and the measured numbers, and says what the tool does not do.

Python, pandas, scikit-learn, SQL, FastAPI. Arabic and English.
