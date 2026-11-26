# Fix a failed or expired eSIM transaction (/troubleshooting/fix-a-failed-or-expired-esim-transaction)

An eSIM transaction fails when the device doesn't answer in time. Usually the device lost its data connection during the transaction. Check the device, then start the transaction again.

## See which transaction failed [#see-which-transaction-failed]

1. Go to **eSIM Management** and select the eSIM's EID.
2. Under **Transaction log**, find the transaction with the status **Failed**, for example **Failed to enable "[carrier]"**.

Terminal also emails you when a transaction fails. 1oT support gets the same alert and contacts you if they need to.

## What causes a failure [#what-causes-a-failure]

To download, enable or delete an eSIM profile, the eSIM on the device has to reach 1oT's eSIM platform over its current data connection. The transaction fails if:

- the device is switched off, out of coverage or has no data connection
- the device drops its data connection during the transaction
- the device or module doesn't support the commands the eSIM uses to reach the platform

Terminal shows a transaction that ran out of time as **Failed**.

## Check the device before you try again [#check-the-device-before-you-try-again]

1. The device is on, has signal and has an active data connection on the eSIM profile it uses now. Start a data session from the device, for example by sending data, just before the transaction.
2. The [APN](https://www.1ot.com/resources/glossary) is set correctly and data roaming is on.
3. For SGP.02 eSIMs: the device or module supports Bearer Independent Protocol (BIP), and BIP is turned on. SGP.32 eSIMs don't need it. See [Test that your device supports eSIM transactions](/esim/test-that-your-device-supports-esim-transactions).
4. The SIM's status is **Live**. Transactions can't run on SIMs in any other status.
5. No other transaction or eSIM Compatibility Test is still running for this eSIM. Terminal runs one transaction at a time per eSIM, and a new one waits until the previous one ends.
6. The device stays on and connected until the transaction ends. After enabling an eSIM profile, the device's first attempt to connect to the network can take around 5 minutes.

## Try the transaction again [#try-the-transaction-again]

1. Go to **SIMs** and select the eSIM's checkbox.
2. Select **Change eSIM profile**.
3. Choose the same eSIM profile and action as before, and start the transaction.

A failed transaction costs nothing, so trying again doesn't add a charge.

If it fails again after these checks, contact 1oT support with the EID, the time of the attempt and the device or module model. See [Contact support](/get-started/contact-support).

## Related [#related]

- [eSIM transaction statuses and errors](/esim/esim-transaction-statuses-and-errors)
- [How eSIM transactions work](/esim/how-esim-transactions-work)
- [Enable an eSIM profile](/esim/enable-an-esim-profile)
- [Download an eSIM profile](/esim/download-an-esim-profile)