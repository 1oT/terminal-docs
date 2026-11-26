# Fix an SGP.32 eSIM that doesn’t pick up changes (/troubleshooting/fix-an-sgp32-esim-that-doesnt-pick-up-changes)

Find out why a transaction on an SGP.32 eSIM stays **Pending**. A short wait is normal, because the eSIM collects changes only when it checks for them.

## Before you start [#before-you-start]

- You know the eSIM's EID.

## Check how long the eSIM waits between checks [#check-how-long-the-esim-waits-between-checks]

1. Go to **SIMs** and select the eSIM's ICCID.
2. Open the **Data package & eSIM** tab.
3. Under **IoT eUICC (SGP.32) info**, read **Polling timer**.

If less time has passed than the polling timer shows, wait. A new interval may only apply after the eSIM's next check.

## Check the device [#check-the-device]

1. The device is on, has signal and has an active data connection.
2. The device uses the APN `terminal.apn`.
3. The SIM's status is **Live**.
4. The device stays on and connected for longer than the polling interval. Restarting it can restart the eSIM's timer.
5. The cellular module supports SGP.32. See [Device requirements for SGP.32 eSIMs](/esim/device-requirements-for-sgp32-esims).

## If the eSIM still doesn't pick up the change [#if-the-esim-still-doesnt-pick-up-the-change]

Contact 1oT support with the EID, the time you started the transaction, and the module's model and firmware version. See [Contact support](/get-started/contact-support).

## Related [#related]

- [Set the polling interval on SGP.32 eSIMs](/esim/set-the-polling-interval-on-sgp32-esims)
- [How SGP.32 eSIMs work](/esim/how-sgp32-esims-work)
- [eSIM transaction statuses and errors](/esim/esim-transaction-statuses-and-errors)
- [Test that your device supports eSIM transactions](/esim/test-that-your-device-supports-esim-transactions)