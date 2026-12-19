## Old Rules
These are old static rules applied on all.

| Rule       | What it checks in practice                                                                                                                                               | Alerts at most                       |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| **ERT102** | One completed debit ≥ ₹20,000 to a **PERSON** via QR Payment, UPI Pay or Money Transfer                                                                                  | Once per transaction                 |
| **ERT103** | When a completed credit or debit in one of the listed categories arrives, adds up all the wallet's transactions that day. Alerts if the total is ≥ ₹1,20,000.            | Once per wallet per day              |
| **ERT122** | A completed transaction ≥ ₹15,000 between 00:00 and 05:00, excluding reversals and refunds (REV/REF)                                                                     | Once per transaction                 |
| **ERT104** | When a transaction that isn't a reversal or refund arrives, counts all the wallet's transactions that day. Alerts at 50 or more.                                         | Once per wallet per day              |
| **ERT111** | When a credit ≥ ₹2,999 arrives (UPI Receive, Added Money or Pay to Friend), counts the wallet's transactions that day with exactly the same amount. Alerts at 3 or more. | Once per wallet, day and amount      |
| **ERT109** | A completed Cash Withdrawal made after any completed credit in the previous 30 minutes                                                                                   | Once per wallet per day              |
| **ERT115** | 5 or more completed debits to one beneficiary in a day                                                                                                                   | Once per wallet, beneficiary and day |
| **ERT116** | 5 or more distinct beneficiaries paid by completed debits in a day                                                                                                       | Once per wallet per day              |
| **ERT120** | 10 or more FAILED transactions in a day                                                                                                                                  | Once per wallet per day              |
| **ERT121** | 10 or more CANCELED/CANCELLED transactions in a day                                                                                                                      | Once per wallet per day              |
