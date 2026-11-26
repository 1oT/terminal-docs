# Send an SMS to a SIM (/sims/send-an-sms-to-a-sim)

Send an SMS from Terminal to the device a SIM is in, for example to send it a configuration command.

## Before you start [#before-you-start]

- You're a **Company administrator**, or an **Operator** with the **Send SMS** permission.
- The SIM's status is **Test**, **Live-ready** or **Live**. Terminal can't send SMS to SIMs in Shipping, Offline or Closed.
- Not every SIM supports SMS from Terminal. If it doesn't, the dialog says **Sending SMS from 1oT Terminal is not available for the selected SIM**.
- To send to many SIMs at once, your company needs the Productivity Toolkit app.

## Send an SMS to one SIM [#send-an-sms-to-one-sim]

1. Go to **SIMs** and select the SIM's ICCID to open its details page.
2. Select **Send SMS**.
3. In **SMS content**, write the message.
4. Select **Send SMS**.

Terminal shows **Your SMS has been successfully sent.** and passes the SMS to the telecom, which delivers it to the device.

![The Send SMS to device dialog with the SMS content field ringed](/images/sims/send-an-sms-to-a-sim-dialog.webp)

## Send an SMS to many SIMs [#send-an-sms-to-many-sims]

1. Go to **SIMs**.
2. Select the checkbox next to each SIM.
3. Select **Send SMS**.
4. In **SMS content**, write the message.
5. Select **Send SMS**.

If some of the SIMs can't receive SMS, Terminal says how many and asks whether to send to the others. Select **Send SMS** again to send only to the SIMs that can receive it.

## Save the message as a template [#save-the-message-as-a-template]

If you send the same command often, save it.

1. In the **Send SMS to device** dialog, write the message.
2. Select **Save this command as a template**.
3. In **Name the template**, enter a name.
4. Select **Send SMS**.

Next time, open **Saved templates** in the dialog and choose the template.

## Check that the SMS reached the device [#check-that-the-sms-reached-the-device]

1. Open the SIM's details page, then the **Usage inspection** tab.
2. In **Network sessions**, filter **Session type** by **SMS to device**.

Each SMS shows its time and its text in **SMS content**. 

Every SMS sent from Terminal is also in the Event log. See [Check who changed what in the Event log](/account/check-who-changed-what-in-the-event-log).

## Related [#related]

- [Find an SMS sent to a SIM](/sims/find-an-sms-sent-to-a-sim)
- [Find out why SMS content is missing](/troubleshooting/find-out-why-sms-content-is-missing)
- [Set a user's permissions](/account/set-a-users-permissions)
- [SIM statuses](/sims/sim-statuses)