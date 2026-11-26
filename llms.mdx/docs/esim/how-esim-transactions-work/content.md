# How eSIM transactions work (/esim/how-esim-transactions-work)

An eSIM transaction is a change to the eSIM profiles on an eSIM: downloading one, enabling one, or deleting one. You start it in Terminal, but the eSIM in the device does the work. So the device has to be on, connected and able to answer.

## One eSIM, several eSIM profiles [#one-esim-several-esim-profiles]

An eSIM can hold several eSIM profiles, each from a different telecom. Only one is enabled at a time. That's the one the device uses to connect. The others wait until you enable them.

M2M eSIMs also have a default telecom profile that stays on the eSIM for good. If anything goes wrong, the device can fall back to it.

## The three transactions [#the-three-transactions]

- **Download** adds a profile to the eSIM without using it yet.
- **Enable** switches the eSIM to a profile. If the profile isn't on the eSIM yet, Terminal downloads it first.
- **Delete** removes a profile the eSIM no longer needs. It costs nothing.

## What happens, step by step [#what-happens-step-by-step]

Take enabling a new eSIM profile on a fleet of devices:

1. **You choose.** In **eSIM Management**, you select the eSIMs, the transaction and the data package of the new eSIM profile.
2. **Terminal checks.** Terminal checks that each eSIM can take the transaction, for example that it's **Live** and has no other transaction running. It shows any fee before you confirm.
3. **Terminal queues it.** After you confirm, each eSIM gets its own transaction with the status **Pending**.
4. **Terminal sends it.** Terminal passes the transaction to 1oT's eSIM platform straight away. An M2M eSIM gets it over the network, and the status changes to **Sent**. An SGP.32 IoT eSIM collects it the next time the device checks for updates, at its polling interval (1 hour by default). It checks only while the device is connected. Until then, its status stays **Pending**.
5. **The eSIM does the work.** The eSIM downloads the eSIM profile, or switches to it, or deletes it. When it switches, the device drops its connection and connects again on the new eSIM profile. From download to that first connection usually takes up to 10 minutes, not counting an SGP.32 eSIM's wait for its next check. An SGP.32 eSIM that can't connect on the new eSIM profile switches back to the previous one after about 9 minutes.
6. **Terminal records the result.** The status changes to **Completed** or **Failed**. You see it in the eSIM's **Transaction log**. Through the API, you follow progress with the action ID the request returns.

Each eSIM runs on its own. In a large batch, some can complete while others are still waiting or have failed. Retry only the ones that failed.

## Why the device must be online [#why-the-device-must-be-online]

Terminal can't reach into a device. It sends the transaction to 1oT's eSIM platform, and the eSIM collects it over its current data connection. If the device is off, out of coverage or drops its connection halfway, the transaction fails. A failed transaction costs nothing, and you can try again. See [Fix a failed or expired eSIM transaction](/troubleshooting/fix-a-failed-or-expired-esim-transaction).

The same reason explains why the SIM must be **Live**, and why Terminal runs one transaction at a time per eSIM.

## What a transaction costs [#what-a-transaction-costs]

Downloading and enabling can each cost a one-time fee. The fee depends on the data package and shows before you confirm. Deleting is free. You see eSIM transactions on your invoice under **eSIM TRANSACTIONS**.

You also pay a monthly fee for each eSIM profile you download, whether it's enabled or not. On the eSIM's page in **eSIM Management**, the **Monthly fee** column shows it. Delete the eSIM profiles you no longer need.

## Why test first [#why-test-first]

Not every cellular module handles eSIM transactions well. The eSIM Compatibility Test runs a full download, switch and delete on one device, so you find problems before you change a whole fleet. See [Test that your device supports eSIM transactions](/esim/test-that-your-device-supports-esim-transactions).

## Related [#related]

- [eSIM transaction statuses and errors](/esim/esim-transaction-statuses-and-errors)
- [eSIM types: M2M, Consumer and IoT](/esim/esim-types-m2m-consumer-and-iot)
- [Enable an eSIM profile](/esim/enable-an-esim-profile)
- [Download an eSIM profile](/esim/download-an-esim-profile)
- [How SGP.32 eSIMs work](/esim/how-sgp32-esims-work)