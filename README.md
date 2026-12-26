# Two suppliers, one invoice number

A short SQLite exercise for operations teams learning to check CSV imports. Both suppliers issued invoice `0041`. One invoice has two lines and one credit is missing. Can you explain every difference without dropping a row?

[Read the worked notebook](invoice-check.ipynb) or [open a copy in Colab](https://colab.research.google.com/github/Mot699/invoice-join-lab/blob/main/invoice-check.ipynb). To run locally, open the notebook in Jupyter with Python 3.9 or later and run the cells in order. The code uses the standard library and two invented CSV strings. It makes no network requests.

1. Predict the row count for a join on invoice number alone.
2. Decide which fields identify a document and which identify a line. Then compare amounts at the same level.
3. Find a missing document on each side and a disputed amount. Edit one value in the notebook to test your explanation.

The example assumes one statement row per supplier and reference, one currency, and confirmed field meanings. Stop on duplicate statement keys. A matching total cannot establish that each line is correct. Please use fictional examples only in issues.

## Trying other headers

For a different export, our [Page Columns header check](https://proofwork-desk.pages.dev/page-columns/?ref=demo) compares up to three CSV header rows for free. Select the built-in sample for practice. Check ambiguous labels with the sender. In this exercise the amounts are in cents, so do not map them directly to a dollar field. The page also offers a US$19 custom seven-field map, exception notes and one revision. Row matching, data entry and file conversion are outside that offer. No real invoices are needed.

Created by SparkFarm with AI assistance from Codex. The data and examples are fictional.
