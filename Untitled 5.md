# `Transaction` Table — Column Values Reference

  

**Source:** branch `origin/pipeline/prod` (commit `7a7c7d7c`), entity `src/main/java/com/eroute/card/Omnicard/model/Transaction.java`.

All file paths below are relative to `src/main/java/com/eroute/card/Omnicard/`; line numbers refer to the prod branch.

  

## Key facts

  

- **The database does not restrict any column.** Every column is a plain `String` / `Date` / `BigDecimal` / `int`. There are no `@Enumerated` fields, no validation annotations and no DB CHECK constraints.

- **All value sets below are derived from the code that writes the table.** All writes go through JPA `save`. There are no SQL `INSERT`/`UPDATE` statements on these columns.

  

### Legend

  

| Tag        | Meaning                                                                                                        |     |
| ---------- | -------------------------------------------------------------------------------------------------------------- | --- |
| **[E]**    | **Explicit**: defined in an enum, a constant, or a validated allow-list                                        |     |
| **[L]**    | **Code-inferred**: a hard-coded literal, or a value resolved from a mapping or condition in the pipeline logic |     |
| **[R]**    | **Read-only**: appears only in queries or comparisons; no current code writes it                               |     |
| **[OPEN]** | Any string can be stored (request, external gateway, or DB-driven data)                                        |     |
| **[FREE]** | Free-form data column (IDs, amounts, dates, text); no value set applies                                        |     |

  

---

  

## Summary: all columns

  

| #   | DB column                      | Java type                                        | Restricted? | Permitted values (summary)                                                         |
| --- | ------------------------------ | ------------------------------------------------ | ----------- | ---------------------------------------------------------------------------------- |
| 1   | `accountId`                    | String                                           | FREE        | Account identifier                                                                 |
| 2   | `ActionCode`                   | String                                           | OPEN        | FIS action code (external)                                                         |
| 3   | `AdjstBlncRespCode`            | String                                           | OPEN        | FIS adjust-balance response code (`00` = success)                                  |
| 4   | `AdjstBlncRespMsg`             | String                                           | FREE        | FIS response message                                                               |
| 5   | `Amount`                       | String, NOT NULL                                 | FREE        | Amount as a string                                                                 |
| 6   | `ApprovalStatus`               | VARCHAR(30)                                      | **Yes**     | `PENDING`, null (see §3)                                                           |
| 7   | `ApprovalStatusComments`       | TEXT                                             | FREE        | Comments                                                                           |
| 8   | `ApprovalStatusUpdatedOn`      | Date                                             | FREE        | Timestamp                                                                          |
| 9   | `AvlAmount`                    | BigDecimal                                       | FREE        | Available balance                                                                  |
| 10  | `BankRRN`                      | String                                           | FREE        | Bank RRN                                                                           |
| 11  | `BillerName`                   | String                                           | FREE        | Biller name                                                                        |
| 12  | `BillRefID`                    | String                                           | FREE        | Bill reference                                                                     |
| 13  | `BLKAmount`                    | BigDecimal                                       | FREE        | Blocked amount                                                                     |
| 14  | `CardCategory`                 | String                                           | OPEN        | PayU `cardCategory`; literal `domestic` (§13)                                      |
| 15  | `CardID`                       | String                                           | FREE        | Card ID                                                                            |
| 16  | `CardNo`                       | String                                           | FREE        | Card number                                                                        |
| 17  | `CardType`                     | String                                           | OPEN        | PayU `card_type` (§13)                                                             |
| 18  | `CCF`                          | BigDecimal                                       | FREE        | Convenience fee                                                                    |
| 19  | `Cid`                          | VARCHAR(100)                                     | FREE        | Client/customer ID                                                                 |
| 20  | `CustomerId`                   | String                                           | FREE        | Customer ID                                                                        |
| 21  | `DisplayPan`                   | String                                           | FREE        | Masked PAN                                                                         |
| 22  | `DisplayTrxnId`                | String                                           | FREE        | Display ID (settlement/reversal rows get an `R` suffix)                            |
| 23  | `EnterpriseId`                 | VARCHAR(50)                                      | FREE        | Enterprise ID                                                                      |
| 24  | `EnterpriseName`               | VARCHAR(50)                                      | FREE        | Enterprise name                                                                    |
| 25  | `Fiid`                         | String                                           | FREE        | Generated `idGenerator.generateId(1, 10, "", "yyddMM")`, or the FIS `fiid`         |
| 26  | `FileURL`                      | List&lt;String&gt; (`Transaction_fileURL` table) | FREE        | File URLs                                                                          |
| 27  | `FISRRN`                       | String                                           | FREE        | FIS RRN                                                                            |
| 28  | `GST`                          | BigDecimal                                       | FREE        | GST amount                                                                         |
| 29  | `IssuingBank`                  | String                                           | OPEN        | PayU `issuing_bank` (§13)                                                          |
| 30  | `LoadMoneyResponseCode`        | String                                           | OPEN        | Gateway code                                                                       |
| 31  | `LoadMoneyResponseMsg`         | String                                           | FREE        | Gateway message                                                                    |
| 32  | `MemberID`                     | String                                           | FREE        | Member ID                                                                          |
| 33  | `MobileNumber`                 | VARCHAR(12)                                      | FREE        | Mobile number                                                                      |
| 34  | `Mode`                         | String                                           | OPEN        | PayU `mode` (e.g. `DC`, `CC`, `UPI`); literal `API` (§13)                          |
| 35  | `Narrative`                    | String                                           | **Partial** | See §11                                                                            |
| 36  | `OmnicardCardCategory`         | String                                           | **Yes**     | `KEYCHAIN`, null (§9)                                                              |
| 37  | `OmnisBeforeTransaction`       | int, NOT NULL                                    | FREE        | Default `0`                                                                        |
| 38  | `OmnisEarned`                  | String                                           | FREE        | Default `"0"`                                                                      |
| 39  | `OmniStatus`                   | String                                           | **Yes**     | `COMPLETED`, `succes`, null (§4)                                                   |
| 40  | `OriginalTransactionDate`      | Date                                             | FREE        | Timestamp                                                                          |
| 41  | `PayChannel`                   | String                                           | OPEN        | Only ever copied from the original transaction (§13)                               |
| 42  | `PayeeMobileNumber`            | String                                           | FREE        | Mobile number                                                                      |
| 43  | `PayeeVirAddress`              | String                                           | FREE        | VPA                                                                                |
| 44  | `PayerMobileNumber`            | String                                           | FREE        | Mobile number                                                                      |
| 45  | `PayerVirAddress`              | String                                           | FREE        | VPA                                                                                |
| 46  | `PaymentSource`                | String                                           | **Partial** | `UPI PAY`, `UPI Money Transfer`, PayU value, PPIW flag (§12)                       |
| 47  | `PayMode`                      | String                                           | OPEN        | Merchant MCC code (§13)                                                            |
| 48  | `PayRefID`                     | String                                           | FREE        | Payment reference                                                                  |
| 49  | `prevTransactionStatus`        | String                                           | **Yes**     | Any Status value, plus `INITIATED` and `SETTLED` (§2)                              |
| 50  | `Receipt`                      | String                                           | FREE        | Receipt                                                                            |
| 51  | `RechargeMobileNumber`         | String                                           | FREE        | Mobile number                                                                      |
| 52  | `RechargeOperator`             | String                                           | OPEN        | Operator name (§13)                                                                |
| 53  | `RecipientName`                | String                                           | **Partial** | Free text; known literals in §14                                                   |
| 54  | `Remarks`                      | String                                           | FREE        | Remarks                                                                            |
| 55  | `ReqId`                        | String                                           | FREE        | Request ID                                                                         |
| 56  | `ReqMsgId`                     | String                                           | FREE        | Request message ID                                                                 |
| 57  | `RespCode`                     | String                                           | OPEN        | Vendor code (`00` = success)                                                       |
| 58  | `RespMsg`                      | String                                           | FREE        | Vendor message                                                                     |
| 59  | `ResponseCode`                 | String                                           | OPEN        | P2A API response code                                                              |
| 60  | `ResponseDesc`                 | String                                           | FREE        | P2A API response description                                                       |
| 61  | `RunningBalance`               | BigDecimal                                       | FREE        | Balance                                                                            |
| 62  | `Status`                       | String                                           | **Yes**     | See §1                                                                             |
| 63  | `StatusDescription`            | String                                           | **Partial** | `Transaction is completed.`, `Transaction is failed.`, or the vendor message (§10) |
| 64  | `Tag`                          | String                                           | OPEN        | User-entered tag or null (§13)                                                     |
| 65  | `TerminalId`                   | VARCHAR(30)                                      | FREE        | Terminal ID                                                                        |
| 66  | `TotalTrxnAmount`              | BigDecimal                                       | FREE        | Total amount                                                                       |
| 67  | `TransactionCategory`          | String                                           | **Yes**     | See §6                                                                             |
| 68  | `TransactionDate`              | Date, NOT NULL                                   | FREE        | Timestamp                                                                          |
| 69  | `MoneyTransferFee`             | DECIMAL(10,4)                                    | FREE        | Default `0`                                                                        |
| 70  | `TransactionID`                | String, **PK**                                   | FREE        | Generated ID; settlement/reversal rows get a `SET` / `REV` suffix                  |
| 71  | `TransactionLoadMoneyMerchant` | String                                           | **Yes**     | See §8                                                                             |
| 72  | `TransactionMerchant`          | String                                           | FREE        | Merchant name (truncated to 23 characters on POS rows)                             |
| 73  | `TransactionMode`              | String                                           | **Yes**     | `POS`, `ECOMM`, null (§7)                                                          |
| 74  | `TransactionType`              | String                                           | **Yes**     | `CREDIT`, `DEBIT` (§5)                                                             |
| 75  | `TrxnNotes`                    | TEXT                                             | FREE        | Notes                                                                              |
| 76  | `TrxnRefId`                    | String                                           | FREE        | Reference (e.g. BBPS ref no.)                                                      |
| 77  | `TrxnResponseFrom`             | String                                           | **Yes**     | `APP`, `AUTO`, `BACKEND`, `MANUALY`, `RECON` (§3a)                                 |
| 78  | `UpdatedOn`                    | Date                                             | FREE        | Timestamp                                                                          |
| 79  | `UpiTxnId`                     | String                                           | FREE        | UPI transaction ID                                                                 |
| 80  | `UserCred`                     | String                                           | FREE        | User credential reference                                                          |
| 81  | `UserIP`                       | String                                           | **Partial** | IP address; the `createTransaction` path stores `<ip>:KEYCHAIN` or `<ip>:NORMAL`   |
| 82  | `Vpan`                         | VARCHAR(20)                                      | FREE        | Virtual PAN                                                                        |
| 83  | `WalletID`                     | String                                           | FREE        | Wallet ID                                                                          |
| 84  | `GeoLocation`                  | String                                           | FREE        | Location                                                                           |
| 85  | `UpiResponse`                  | String                                           | FREE        | Raw UPI response                                                                   |
| 86  | `SecondaryUserId`              | VARCHAR(15)                                      | FREE        | ECMS secondary user                                                                |

  

---

  

## 1. `Status`

  

| Value                           | Tag   | Meaning                                                                                                                                    | Where written                                                                                                                                                                                                               |
| ------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `INITIATED`                     | L     | Created; waiting for the gateway, bank or vendor                                                                                           | About 22 sites, e.g. `createTransaction` callers in `service/TransactionServiceImpl`, `fastag/service/FastagTransactionServiceImpl:963`, `ecms/service/EnterpriseServiceImpl:201`                                           |
| `IN-PROGRESS`                   | L     | Being processed or retried                                                                                                                 | `TransactionServiceImpl:4384` (callers `FastagTransactionServiceImpl:551,1090`, `loadMoney/UpdateLoadMoney:342`); `omniEncash/.../EncashRefundSeviceImpl:267`                                                               |
| `PENDING`                       | L / E | Waiting for the final status from the PayU, UPI, IMPS or BBPS callback                                                                     | PayU map `payu/client/PayuResponseParser:26-33`; UPI collect `PEN5001` (`upicollect/UpiCollectSchedular:71-74`); `moneyPurse/client/MoneyTransferClient:68`; `scheduler/MaintenanceFeeScheduler:139`                        |
| `COMPLETED`                     | L / E | Succeeded                                                                                                                                  | 50+ sites. These all map to it: PayU `SUCCESS`, UPI `SUC5001`, recon `success`, BBPS `SUCCESS`, FIS `"7 Transaction complete approved"` (`scheduler/TransactionSchedular:250`)                                              |
| `FAILED`                        | L / E | Failed; usually triggers a reversal                                                                                                        | 46+ sites. These all map to it: PayU `FAILED`/`FAILURE`, UPI `ERR5000`/`ERR5001`, recon `failed`                                                                                                                            |
| `FAILED-LIMIT`                  | L     | Failed on a velocity or limit check                                                                                                        | `FastagTransactionServiceImpl:594,1130`                                                                                                                                                                                     |
| `CANCELED`                      | L     | Cancelled (FASTag)                                                                                                                         | `FastagTransactionServiceImpl:602,1138`                                                                                                                                                                                     |
| `REJECTED`                      | L     | UPI collect request was declined                                                                                                           | `service/UpiServiceImpl:1285`                                                                                                                                                                                               |
| `MANUAL`                        | L     | Needs manual ops handling                                                                                                                  | `ecms/ecmsClient/ECMSClient:762,793`; `opsPortal/service/OpsPortalServiceImpl:1902,1915`; `service/CardToCardBalanceTransferServiceImpl:260,274`                                                                            |
| `EXCEPTION`                     | L     | Unexpected error; ops can recon it                                                                                                         | `ECMSClient:767,798`; `loadMoney/CreateLoadMoney:496`; `FastagTransactionServiceImpl:1193`                                                                                                                                  |
| `SETTLED`                       | L     | Add-money settlement row                                                                                                                   | `loadMoney/AddMoneySettlement:304`; `TransactionServiceImpl:4235`                                                                                                                                                           |
| `Initiated` (mixed case)        | L     | Subscription debit; later overwritten with `COMPLETED` or `PENDING`                                                                        | `TransactionServiceImpl:4424`                                                                                                                                                                                               |
| `FAILURE`, `PENDING` (any case) | L     | BBPS callback. The allow-list `[SUCCESS, PENDING, FAILURE]` is checked in upper case, but the raw value is stored when it is not `SUCCESS` | `billPayment/services/impl/StatusUpdateServiceImpl:33,57-59`                                                                                                                                                                |
| `Completed` / `completed`       | L     | The UPI scheduler stores the request value as sent when it `equalsIgnoreCase("COMPLETED")`                                                 | `UpiServiceImpl:2712`                                                                                                                                                                                                       |
| *any string*                    | OPEN  | Status comes from a request with no check                                                                                                  | FASTag `/updateTrxnStatus/v1` (`FastagTransactionServiceImpl:1006`); payportal (`controller/CardManagementController:2704`); `/updateOmniTrxnStatus` field `b2` (`TransactionServiceImpl:4206`, checked only for non-empty) |
| `CANCELLED`                     | R     | Read only                                                                                                                                  | `payu/client/PayuService:152,189`; `dao/TransactionDAO:292,389`                                                                                                                                                             |
  

**Gated transitions:**

- **Recon:** only updates rows whose current status is `INITIATED`, `EXCEPTION` or `MANUAL` (`OmniOpsTransactionServiceImpl:697`).

- **PayU verify:** only updates rows whose current status is `INITIATED`, `PENDING`, `CANCELED` or `CANCELLED` (`PayuService:150`).

- **BBPS:** only updates rows whose current status is `PENDING`.

- **FASTag callback:** only updates rows whose current status is `INITIATED`.

  

## 2. `prevTransactionStatus`

  

| Value                                              | Tag | Where                                                                                                                           |
| -------------------------------------------------- | --- | ------------------------------------------------------------------------------------------------------------------------------- |
| Any value from §1 (copied from the current Status) | L   | `OmniOpsTransactionServiceImpl:832`, `AddMoneySettlement:306`, `threadUtility/POSTrxnThread:177`, `TransactionServiceImpl:4385` |
| `INITIATED`                                        | L   | `AddMoneySettlement:244`                                                                                                        |
| `SETTLED`                                          | L   | `AddMoneySettlement:305`                                                                                                        |
| null                                               | —   | Default                                                                                                                         |
  

## 3. `ApprovalStatus`

  

| Value     | Tag | Meaning                                                                                       | Where                                                                                                                                                                                                              |
| --------- | --- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PENDING` | E   | Waiting for maker-checker approval (`Constants.APPROVAL_STATUS_PENDING`, `util/Constants:38`) | `ecms/service/EcmsCardMgmtServiceImpl:1532`, `moneyPurse/service/MpTransactionServiceImpl:585`, `TransactionSchedular:303`, `TransactionServiceImpl:2254,2545`, `UpiServiceImpl:1239`, `upiPay/UpiPayService:1435` |
| null      | —   | Not subject to approval                                                                       | —                                                                                                                                                                                                                  |
  

No code in this repo writes an approve or reject value. The decision is made in the external ECMS service. Any `APPROVED`/`REJECTED` values in the database come from another system.

  

## 3a. `TrxnResponseFrom`

  

| Value            | Tag | Meaning                               | Where                                                                   |
| ---------------- | --- | ------------------------------------- | ----------------------------------------------------------------------- |
| `APP`            | L   | Status came from the app or client    | `FastagTransactionServiceImpl:616,1152`                                 |
| `AUTO`           | L   | Automatic settlement                  | `TransactionServiceImpl:1070`                                           |
| `BACKEND`        | L   | Server-side poll (PayU / UPI collect) | `PayuResponseParser:121`, `UpiCollectSchedular:139`                     |
| `MANUALY` (typo) | L   | Ops manual action                     | `AddMoneySettlement:232`, `OmniOpsTransactionServiceImpl:234` (7 sites) |
| `RECON`          | L   | Recon API                             | `OmniOpsTransactionServiceImpl:834`                                     |
| null             | —   | Not set                               | —                                                                       |
  

## 4. `OmniStatus`

  

| Value | Tag | Where |

|---|---|---|

| `COMPLETED` | L | `loadMoney/UpdateLoadMoney:478` |

| `succes` (typo) | L | `FastagTransactionServiceImpl:623,1159` |

| null | — | Default |

  

## 5. `TransactionType`

  

| Value | Tag | Meaning | Where |

|---|---|---|---|

| `CREDIT` | E | Money into the wallet or card | `enums/TransactionType.java`; ~17 literal sites |

| `DEBIT` | E | Money out of the wallet or card | `enums/TransactionType.java`; ~22 literal sites |

  

Mapping rules:

- ECMS validates the field with `@Pattern("DEBIT|CREDIT")` (`ecms/dto/EcmsCardToCardTransferDto:63`).

- UPI: `MANDATE_COLLECT_DEBIT` maps to `DEBIT`; anything else maps to `CREDIT` (`UpiServiceImpl:1338`).

- Transit: source of funds `"01"` maps to `DEBIT`; anything else maps to `CREDIT` (`TransactionServiceImpl:2217`).

  

## 6. `TransactionCategory`

  

### 6.1 Base categories

  

| Value | Tag | Meaning | Defined / written at |

|---|---|---|---|

| `Added Money` | E | Load money (UPI/PayU), fleet add money, cashback credit, non-perso link | `Constants.LOADMONEY`; `CreateLoadMoney:423`, `CardServiceImpl:1755`, `KeyChainServiceImpl:624`, `NonPersoCardLinkingService:222`, `PaytmTrxnServiceImpl:200`, `AddMoneyAPIThread:169` |

| `Added Money-Cashback` | L | Omni-to-cash cashback | `OmniEncashServiceImpl:219` |

| `Added Money - Card Network` | E | Transit load by cash | `TransitConstant.TRXN_CATEGORY_LOAD_BY_CASH` |

| `Transit Transfer` | E | Transit load from account (source of funds `"01"`) | `TransitConstant.TRXN_CATEGORY_LOAD_BY_ACCOUNT` |

| `Pay to Friend` | E | P2P send and receive (default) | `Constants.WALLETTOWALLET`; `CardManagementServiceImpl:2292` |

| `Internal Transfer` | E | Card-to-card transfer (including ECMS) | `Constants.CARD_TO_CARD_TRANSFER`; `OpsPortalServiceImpl:1849`, `CardToCardBalanceTransferServiceImpl:146`, `EcmsCardMgmtServiceImpl:1145` |

| `Card Block` | E | Block-card balance move (send side); ECMS exit-card debit | `Constants.BLOCK_CARD_SEND_CATEGORY`; `CardManagementServiceImpl:2304`, `EcmsCardMgmtServiceImpl:666,821` |

| `Balance Transfer` | E | Block-card balance move (receive side) | `Constants.BLOCK_CARD_RCV_CATEGORY` |

| `Upi Pay` | E | UPI pay / pay-intent | `Constants.UPI_PAY`; `MpTransactionServiceImpl:351`, `UpiPayService:1056` |

| `Upi Receive` | E | Inbound UPI (`reqType` `PAY`) | `Constants.UPI_RECEIVE`; `UpiServiceImpl:1328` |

| `Upi Collect` | E | Inbound collect request (any other `reqType`) | `Constants.UPI_COLLECT`; `UpiServiceImpl:1328` |

| `Mandate Collect` | E | UPI mandate debit | `Constants.MANDATE_COLLECT`; `UpiServiceImpl:1330` |

| `Authorize Collect` | E | Approving a collect request | `Constants.AUTORIZE_COLLECT`; `UpiServiceImpl:1211,1283` |

| `QR Payment` | E | Default for UPI or QR merchant payment | `Constants.QR_PAYMENT_TRANSACTION_CATEORY`; `MpTransactionServiceImpl:247`, `UpiPayService:313,946` |

| `Money Transfer` | E | Transfer to a bank account (IMPS or UPI to IFSC) | `Constants.MONEYTRANSFER`; `MpTransactionServiceImpl:344`, `UpiPayService:346,1049` |

| `Recharge` | E | Pay-portal recharge | `Constants.RECHARGE`; `PayPortalService:305,319,333` |

| `Ordered Card` | E | Physical or keychain card order fee | `Constants.PHYSICAL_CARD_ORDER`; `CardManagementServiceImpl:1632`, `KeyChainServiceImpl:754,765` |

| `Subscription Purchase` | L | Subscription debit | `TransactionServiceImpl:4429` |

| `Convenience Fee` | L / E | Convenience fee | `TransactionServiceImpl:4834`; `Constants.TRXN_CATEGORY_CONVENIENCE_FEE` |

| `Transfer-FEE` | L | Transfer fee | `TransactionServiceImpl:2630` |

| `Maintenance Fee` | E | Monthly maintenance fee | `Constants.TRXN_CATEGORY_MAINTENANCE_FEE_DEDUCTION`; `MaintenanceFeeScheduler:154` |

| `Withdraw Balance` | E | ECMS balance withdrawal | `Constants.TRXN_CATEGORY_WITHDAW_BALANCE_ECMS`; `EnterpriseServiceImpl:210` |

| `Back To Source` | E | Back-to-source refund | `Constants.BACK_TO_SOURCE_TRXN_CATEGORY`; `BackToSourceRequestServiceImpl:112` |

| `Back to Source` (lower-case "to") | L | Ops subcategory mapper | `OmniOpsTransactionServiceImpl:664` |

| `Lien` | L | Ops mapper: input `Lien Debit` becomes `Lien`. Any other input throws `Invalid category` | `OmniOpsTransactionServiceImpl:664` |

| `LEA DEBIT` | L | Law-enforcement debit | `OmniOpsTransactionServiceImpl:241` |

| `Chargeback` | E | Chargeback | `Constants.CHARGEBACK_CATEGORY`; `TransactionServiceImpl:1301,1483` |

| `FASTag Add Money` | E | FASTag wallet load | `FastagConstant.TRXN_CATEGORY_FASTAG_ADD_MONEY`; `FastagTransactionServiceImpl:258,766,957,1260` |

| `FASTag Transfer` | E | Payment API: input `FASTag Add Money` | `FastagConstant`; `payment/service/impl/PaymentServiceImpl:421` |

| `FASTag Order` | E | Payment API | same |

| `Security Deposit` | E | Payment API: input `FASTag Security Deposit` | same |

| `FASTag Fee` | L | Payment API | `PaymentServiceImpl:421` |

| `FASTag Closure` | L | Payment API | same |

| `UPI Personalization` | L | Payment API | same |

| `Voucher Activation` | L | Payment API | same |

| `Bill Payment` | L / E | Payment API; `Constants.TRXN_CATEGORY_BILL_PAYMENT` | same |

| null | L | Payment API with an unrecognised `trxnType` (the input is not validated) | `PaymentServiceImpl:334,599` |

| *MCC category from the DB*, or `Others` | OPEN | POS / post-auth debits: looked up from the `MccCodesCategory` table by MCC | `TransactionServiceImpl:2204-2211`, `TransactionSchedular:203-211` |

  

### 6.2 Derived categories (suffix rules)

  

| Pattern | Tag | When | Where | Examples |

|---|---|---|---|---|

| `<category> Rev` | E (`Constants.REV_TRXN_KEYWORD = " Rev"`) | Reversal of a failed debit | `TransactionServiceImpl:2332` (`createRevTransactionWithParam`), `EncashRefundSeviceImpl:274`, `CardManagementServiceImpl:2515` | `QR Payment Rev`, `Upi Pay Rev`, `Money Transfer Rev`, `Recharge Rev`, `Convenience Fee Rev`, `Pay to Friend Rev`, `Card Block Rev`, `Added Money-Cashback Rev`, payment-API categories + ` Rev` |

| `<category>-REV` | L | Settlement of `QR Payment`, `Recharge`, `Money Transfer`, `Upi Pay` or `Authorize Collect` | `TransactionServiceImpl:2784-2787` | `QR Payment-REV`, `Upi Pay-REV` |

| `<category>-SET` | L | Settlement of any other category | `TransactionServiceImpl:2791`, `AddMoneySettlement:238` | `Added Money-SET` |

| `<category>-REFUND` | L | Rupay / UPI refund / refund | `TransactionServiceImpl:2823` | `Added Money-REFUND` |

| `Cash Withdrawal - REV` | L | Cash-withdrawal reversal (hard-coded) | `OmniOpsTransactionServiceImpl:310` | — |

  

### 6.3 Read-only values (in queries or comparisons only)

  

- `Pay To Friend` (capital T): `TransactionDAO:369`.

- `ADDED MONEY`: `OmniOpsTransactionServiceImpl:438`.

- `Cash Withdrawal`: `OmniOpsTransactionServiceImpl:131`.

- `NOT LIKE '%REFUND'`: `TransactionDAO:191`.

  

## 7. `TransactionMode`

  

| Value | Tag | Meaning | Where |

|---|---|---|---|

| `POS` | L | Card-present (POS code `00`) | `TransactionServiceImpl:2244`, `TransactionSchedular:293` |

| `ECOMM` | L | Card-not-present (POS code `01`) | `TransactionServiceImpl:2246`, `TransactionSchedular:295` |

| null | — | Every non-card transaction | — |

  

## 8. `TransactionLoadMoneyMerchant`

  

| Value | Tag | Meaning | Where |

|---|---|---|---|

| `ADD MONEY - UPI` | L | Load via UPI | `CreateLoadMoney:210`, `FastagTransactionServiceImpl:958` |

| `ADD MONEY - PAYU` | L | Load via PayU | `CreateLoadMoney:210`, `FastagTransactionServiceImpl:252` |

| `ADD MONEY - POOL` | L | Fleet / pool load | `FastagTransactionServiceImpl:255,1257` |

| `ADD MONEY - CASHBACK` | L | Cashback load | `FastagTransactionServiceImpl:1254`, `KeyChainServiceImpl:624` |

| `ADD MONEY - Omnicard` | L | Non-perso card link | `NonPersoCardLinkingService:222` |

| `ADD MONEY - API` | L | Add money via API | `threadUtility/AddMoneyAPIThread:170` |

| `ADD MONEY - BBPS` | L | Load via BBPS | `FastagTransactionServiceImpl:960` |

| `Pool` | L | ECMS pool add money | `ecms/service/EcmsAddMoneyServiceImpl:150` |

| `Money Added - Auto Add Mandate` | E | Auto-add mandate (`Constants.AUTO_ADD_MANDATE_LOAD_MONEY_MERCHANT`) | `AutoAddMandateServiceImpl:120`, `FastagTransactionServiceImpl:767` |

| `""` (empty) | L | P2P, ECMS, card-order and card-to-card rows | `createTransaction` callers |

| *recharge merchant* | OPEN | `requestParam.rechargeMerchant` | `payPortal/PayPortalService:200-202` |

| copy of original | L | Settlement / reversal rows | `AddMoneySettlement:229`, `TransactionServiceImpl:1066,1297,2333`, etc. |

| null | — | Fleet and others | `CardServiceImpl:1755` |

| `PAYU`, `ADD MONEY - CASHFREE`, `ADD MONEY - PAY91` | R | Legacy; read only | `TransactionDAO:99,252,258,631` |

  

## 9. `OmnicardCardCategory`

  

| Value | Tag | When | Where |

|---|---|---|---|

| `KEYCHAIN` | L | Card product is `0005` (`Constants.KEY_CHAIN_CARD_PRODUCT`), payload flag `KEYCHAIN`, or a credit with recipient `Added to KEYCHAIN` | `MpTransactionServiceImpl:754,781`, `UpiPayService:729,758,1645,1671`, `TransactionSchedular:290`, `TransactionServiceImpl:1195,1247,2241` |

| null | — | Every other case. The main 32-arg `createTransaction` (`TransactionServiceImpl:2497`) never sets this column | — |

  

## 10. `StatusDescription`

  

| Value | Tag | Where |

|---|---|---|

| `Transaction is completed.` | L | `OpsPortalServiceImpl:2049`, `upiPay/UpiPayTransactionUpdate:92` |

| `Transaction is failed.` | L | `UpiPayTransactionUpdate:178,207` |

| *vendor message* | OPEN | `upiPay/UpiPayResponseParser:172` |

  

## 11. `Narrative`

  

| Value | Tag | Meaning | Where |

|---|---|---|---|

| `PERSON` | L | P2P / UPI payee is a person | `MpTransactionServiceImpl:574,814,847`, `UpiPayService:1420`, `CardManagementServiceImpl:2332` |

| `MERCHANT` | L | UPI payee is a merchant | same |

| `Add Money - Pool` | L | Fleet load | `EcmsAddMoneyServiceImpl:100,106`, `FastagTransactionServiceImpl:254,1256` |

| `Pool` | L | ECMS | `EcmsCardMgmtServiceImpl:666,685,695` |

| `Added Money` | L | API add money | `AddMoneyAPIThread:180` |

| `Auto Add` | L | Auto-add mandate | `AutoAddMandateServiceImpl:136`, `FastagTransactionServiceImpl:780` |

| `AUTO REFUND` | L | Auto refund | `TransactionServiceImpl:1035`, `UpiServiceImpl:2633` |

| `Withdraw Balance` | L | ECMS withdraw | `EnterpriseServiceImpl:234` |

| `Omni to Cash` | L | Encash | `OmniEncashServiceImpl:234` |

| `Cash Withdrawal Fee-REV` | L | Fee reversal | `OmniOpsTransactionServiceImpl:290,513` |

| `Back To Source` | E | `Constants.BACK_TO_SOURCE_NARRATIVE` | `BackToSourceRequestServiceImpl:127` |

| `Added Money-Cashback Rev` | L | Encash reversal | `EncashRefundSeviceImpl:284` |

| `vpaType` (literal word, **bug**) | L | Caused by `String.valueOf("vpaType")` | `UpiServiceImpl:305,336`, `FastagTransactionServiceImpl:983` |

| *MCC category* or `Others` | OPEN | POS rows | `TransactionServiceImpl:2227`, `TransactionSchedular:275` |

| *same as TransactionCategory* | L | FIS flows | `fis/client/ApiClient:302` |

| *FIS narrative / UPI details / payerType* | OPEN | External | `ApiClient:2271`, `UpiServiceImpl:1134`, `TransactionServiceImpl:4914` |

  

## 12. `PaymentSource`

  

| Value | Tag | Meaning | Where |

|---|---|---|---|

| `UPI PAY` | L | UPI payment (default) | `MpTransactionServiceImpl:248`, `UpiPayService:314,947` |

| `UPI Money Transfer` | L | Transfer to bank | `MpTransactionServiceImpl:348`, `UpiPayService:350,1053` |

| *PayU `payment_source`* | OPEN | Gateway value | `PayuResponseParser:116`, `TransactionServiceImpl:4158` |

| *`PPIWFlag` request value* | OPEN | Raw request value; never compared in code | `UpiServiceImpl:1362`, `FastagTransactionServiceImpl:986` |

| copy of original | L | Settlement / reversal rows | various |

  

## 13. Gateway-sourced and open columns

  

| Column | Known values | Source |

|---|---|---|

| `Mode` | `API` (literal, `AddMoneyAPIThread:179`). Values compared in DAO queries: `DC`, `CC`, `UPI` (`TransactionDAO:188,414`). Otherwise the PayU `mode` value | `PayuResponseParser:113` |

| `CardCategory` | `domestic` (literal, `AddMoneyAPIThread:178`); otherwise the PayU `cardCategory` value | `PayuResponseParser:95` |

| `CardType` | PayU `card_type` | `PayuResponseParser:101` |

| `IssuingBank` | PayU `issuing_bank` | `PayuResponseParser:110` |

| `PayMode` | Merchant MCC from FIS `merType` (only `6011` = ATM is compared, `TransactionServiceImpl:2213`), or the UPI merchant sub-code (`UpiPayService:1202-1215`) | — |

| `PayChannel` | Only copied from the original transaction; nothing sets it fresh | `AddMoneySettlement:218`, `TransactionServiceImpl:1048` |

| `RechargeOperator` | Pay-portal field `b8` (free text). The code only knows a DTH list: `Airtel DTH`, `Tata Sky TV`, `Videocon d2h`, `Sun Direct`, `Dish TV` (`PayPortalService:112-116`). The DAO filter uses `${rechargeOperatorDTHList}` from external config | `PayPortalService:192` |

| `Tag` | User-entered text (request `tag` / `b2`) or null | `MpTransactionServiceImpl:286`, `UpiPayService:325`, `TransactionServiceImpl:4280` |

| `ActionCode`, `RespCode`, `ResponseCode`, `LoadMoneyResponseCode`, `AdjstBlncRespCode` | External FIS or vendor codes; the code only checks `00` for success | `fis/client/APIResponseParser:365`, `ApiClient:2299` |

  

## 14. `RecipientName` (known literals)

  

The column is free text in general. Code sets these known values:

  

| Value | Meaning | Where |

|---|---|---|

| `Back To Source` | `Constants.BACK_TO_SOURCE_RECIPIENT_NAME` | `BackToSourceRequestServiceImpl` |

| `Added to KEYCHAIN` | `Constants.CARD_TO_CARD_TRANSFER_RCV_RECIPIENT_NAME_NEW` | `TransactionServiceImpl:1195` |

| `FASTag Add Money` | FASTag load | `FastagTransactionServiceImpl:258,1260` |

| `Back to Source` / `Lien` | Same value as the ops-mapped category | `OmniOpsTransactionServiceImpl:649` |

  

---

  

## Data-quality issues found

  

1. **Status is not consistent:**

   - The same status appears in different cases: `Initiated`, `Completed`/`completed`, and `failure`/`pending` from BBPS.

   - `FAILURE` and `FAILED` both mean failed.

   - The code reads both `CANCELED` and `CANCELLED`, but only writes `CANCELED`.

2. **Three endpoints write any Status string with no check:**

   - FASTag `/updateTrxnStatus/v1`

   - The payportal update (`CardManagementController:2704`)

   - `/updateOmniTrxnStatus`

3. **Reversal categories use three spellings:** ` Rev`, `-REV` and ` - REV`.

4. **Some names differ only in case:**

   - `Back To Source` / `Back to Source`

   - `Pay to Friend` / `Pay To Friend`

   - `Added Money` / `ADDED MONEY`

5. **The payment API stores a null TransactionCategory** for any unrecognised `trxnType`.

6. **Typos are stored as data:** `succes` (OmniStatus) and `MANUALY` (TrxnResponseFrom).

7. **Narrative stores the literal string `"vpaType"`**, a bug at `UpiServiceImpl:305,336`.

8. **ApprovalStatus is only ever `PENDING` in this repo.** Approval and rejection happen in the external ECMS system.

  

> **Verification note:** these values come from static analysis of the code. To confirm the actual set in the database, including legacy data or rows written by other systems, run `SELECT DISTINCT` on `Status`, `TransactionCategory`, `TransactionLoadMoneyMerchant` and `TrxnResponseFrom` in prod.