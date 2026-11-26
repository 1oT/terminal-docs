# eSIM transaction statuses and errors (/esim/esim-transaction-statuses-and-errors)

This page lists the statuses and messages an eSIM transaction shows in the **Transaction log** on an eSIM's page in **eSIM Management**, and the errors the API returns.

## Statuses [#statuses]

| Status | What it means |
|---|---|
| **Pending** | Terminal has created the transaction and is waiting to send it to the eSIM. |
| **Sent** | Terminal sent the transaction to the eSIM and is waiting for the device to answer. |
| **Completed** | The eSIM carried out the transaction. |
| **Failed** | The transaction didn't finish, usually because the device didn't answer in time. A failed transaction costs nothing. |
| **Cancelled** | The transaction was stopped before it ran. |

## Messages [#messages]

| Message | Status |
|---|---|
| **Downloading "[eSIM profile]"**, **Enabling "[eSIM profile]"**, **Deleting "[eSIM profile]"** | In progress |
| **Downloaded "[eSIM profile]"**, **Enabled "[eSIM profile]"**, **Downloaded and enabled "[eSIM profile]"**, **Deleted "[eSIM profile]"** | Completed |
| **Failed to download "[eSIM profile]"**, **Failed to enable "[eSIM profile]"**, **Failed to delete "[eSIM profile]"** | Failed |
| **Cancelled** versions of each message | Cancelled |
| **eSIM compatibility test** | The eSIM Compatibility Test ran on this eSIM. |
| Polling interval updated | The polling interval changed on an SGP.32 eSIM. |

## API errors [#api-errors]

The API returns these errors for an eSIM transaction request.

| Code | What it means |
|---|---|
| E301 | Invalid eSIM transaction type. |
| E302 | The data package doesn't exist or can't be used for this action. |
| E303 | Your company hasn't passed the eSIM Compatibility Test. |
| E304 | Terminal can't run an eSIM transaction on these SIMs. |
| E305 | Not enough free eSIM profiles of this type are available to download. |
| E306 | The SIMs are already in the middle of an eSIM transaction. |
| E307 | The eSIM profile isn't downloaded on the SIMs. |
| E308 | The eSIM profile is already downloaded on the SIMs. |
| E309 | The eSIM profile is already enabled on the SIMs. |

## Related [#related]

- [Fix a failed or expired eSIM transaction](/troubleshooting/fix-a-failed-or-expired-esim-transaction)
- [How eSIM transactions work](/esim/how-esim-transactions-work)
- [Enable an eSIM profile](/esim/enable-an-esim-profile)
- [Download an eSIM profile](/esim/download-an-esim-profile)