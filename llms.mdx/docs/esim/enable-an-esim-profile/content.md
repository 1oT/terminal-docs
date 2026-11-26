# Enable an eSIM profile (/esim/enable-an-esim-profile)

Switch one or more eSIMs to another eSIM profile. The device then connects through that profile. If the eSIM profile isn't on the eSIM yet, Terminal downloads it first.

An eSIM can have several eSIM profiles, but only one is enabled at a time.

## Before you start [#before-you-start]

- To select SIMs in the SIMs list, your company needs the Productivity Toolkit app. Without it, the list has no checkboxes.
- The eSIMs are **Live**. Terminal skips eSIMs in other statuses, or you can choose **Activate and download** to make them Live first.
- Each device is on and has an active data connection. Send some data from the device just before you start.
- All the eSIMs you select are the same kind. You can't mix SGP.02 and SGP.32 eSIMs in one transaction.
- Your device passed the eSIM Compatibility Test. See [Test that your device supports eSIM transactions](/esim/test-that-your-device-supports-esim-transactions).

<Callout type="warn">
While the eSIM switches profiles, the device loses its connection. From download to the device's first connection on the new eSIM profile takes up to 10 minutes. An SGP.32 eSIM starts only at its next check for updates, which can add up to its polling interval (1 hour by default). Don't switch devices that must stay online right now.
</Callout>

## Enable the eSIM profile [#enable-the-esim-profile]

1. Go to **SIMs** and select the checkboxes of the eSIMs.
2. Select **Change eSIM profile**.
3. Under **Select eSIM profile**, choose the eSIM profile.
4. Under **Pick eSIM transaction**, choose **Enable**.
5. Under **Pick data package**, choose the data package the SIMs use with this eSIM profile.
6. Check **Transaction details** and the one-time cost.
7. If Terminal shows the telecom's terms, read them and select the checkbox.
8. Select **Start transaction**.

Terminal shows **Transaction confirmed**. When the eSIM has switched, the transaction shows **Enabled "[eSIM profile]"**, or **Downloaded and enabled "[eSIM profile]"** if Terminal downloaded it first.

## Enable a profile that's already on one eSIM [#enable-a-profile-thats-already-on-one-esim]

1. Go to **eSIM Management** and select the eSIM's EID.
2. Under **Downloaded carrier**, find the eSIM profile and select **Enable profile**.
3. Follow the same steps from **Pick data package** on.

## If the device doesn't connect after the switch [#if-the-device-doesnt-connect-after-the-switch]

An SGP.32 eSIM that can't connect on the new eSIM profile switches back to the one it used before, after about 9 minutes.

Wait about 5 minutes. If the transaction shows **Failed** or the device still doesn't connect, see [Fix a failed or expired eSIM transaction](/troubleshooting/fix-a-failed-or-expired-esim-transaction).

## Related [#related]

- [Download an eSIM profile](/esim/download-an-esim-profile)
- [eSIM transaction statuses and errors](/esim/esim-transaction-statuses-and-errors)
- [How eSIM transactions work](/esim/how-esim-transactions-work)
- [Fix a failed or expired eSIM transaction](/troubleshooting/fix-a-failed-or-expired-esim-transaction)