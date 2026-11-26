# Fix a SIM that won’t connect (/troubleshooting/fix-a-sim-that-wont-connect)

Most connection problems come from the SIM's status, a limit, or a device setting. Work through these checks in order; stop when the device connects.

## Before you start [#before-you-start]

- To change a SIM's status or reset it, you're a **Company administrator**, or an **Operator** with the **Change SIM status** permission.
- To send a test SMS, an Operator needs the **Send SMS** permission.
- To check network coverage, an Operator needs the **See pricing info & data packages** permission.

## Check the SIM in Terminal [#check-the-sim-in-terminal]

1. Go to **SIMs** and select the SIM's ICCID to open its details page.
2. Look at **SIM status**. The SIM can connect only in **Live**, **Live-ready** or **Test**. If it's in **Shipping** or **Offline**, change it to **Live**. See [Change a SIM's status](/sims/change-a-sims-status).
3. Look for an alert icon next to the SIM. If it says **Offline because reached data limit**, follow [Bring a SIM back online after it reached its data limit](/troubleshooting/bring-a-sim-back-online-after-it-reached-its-data-limit).
4. If it says **Offline because IMEI changed**, the SIM is in a different device than the one it's locked to. Turn off IMEI lock or update the attached IMEI in the SIM's settings, then change the status to **Live**.
5. If it says **Last request is still being processed** or **In the middle of an eSIM transaction**, wait until Terminal finishes, then check again.

![A SIM row with the red icon next to the ICCID, and the tooltip Offline because reached data limit](/images/troubleshooting/bring-a-sim-back-online-after-it-reached-its-data-limit-icon.webp)

## Reset the SIM [#reset-the-sim]

A reset makes the telecom refresh the SIM's connection. You can reset only a SIM in **Live**.

1. On the SIM's details page, select **Reset SIM**.
2. Select **Reset SIM** again to confirm.
3. When the reset is done, restart the device.

The reset disconnects the SIM from the network for about 10 minutes. See [Reset a SIM](/sims/reset-a-sim).

## Check the device [#check-the-device]

1. Check that the SIM sits correctly in the device and that the device can read its [ICCID](https://www.1ot.com/resources/glossary).
2. Turn on data roaming.
3. Set network selection to automatic.
4. Check that the device uses the [APN](https://www.1ot.com/resources/glossary) shown on the SIM's **Data package & eSIM** tab in Terminal.
5. Restart the device.
6. Check that the device supports a network technology, such as 4G, NB-IoT or Cat-M1, that your SIM can use where the device is. See [Check which networks a data package covers](/data-packages/check-which-networks-a-data-package-covers).
7. If the device worked before, check what changed, for example a setting or a firmware update.
8. Check that the device registers on a network and can start a data session.

Weak signal can also stop a device from connecting, for example in a basement, a warehouse or a remote place.

![The Data package & eSIM tab of a SIM, with the APN value terminal.apn ringed](/images/get-started/device-settings-for-1ot-sims-apn.webp)

## Test with an SMS [#test-with-an-sms]

An SMS test shows whether the device reaches a network at all. Not every SIM supports SMS from Terminal.

1. Send an SMS to the SIM from Terminal. See [Send an SMS to a SIM](/sims/send-an-sms-to-a-sim).
2. Check whether the device receives it.

If the SMS arrives, the device is on a network. Check the data settings again: the APN, mobile data and data roaming. If the SMS doesn't arrive, that alone doesn't show what's wrong.

## If the device still can't connect [#if-the-device-still-cant-connect]

1. If you can, try the SIM in another device.
2. Contact 1oT support with the ICCID, what you checked and what you saw. See [Contact support](/get-started/contact-support).

## Related [#related]

- [SIM statuses](/sims/sim-statuses)
- [Reset a SIM](/sims/reset-a-sim)
- [Device settings for 1oT SIMs](/get-started/device-settings-for-1ot-sims)
- [How a device chooses a network](/learn/how-a-device-chooses-a-network)