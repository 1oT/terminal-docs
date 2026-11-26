# Find out why SMS content is missing (/troubleshooting/find-out-why-sms-content-is-missing)

The **SMS content** column is empty when Terminal knows an SMS was sent but didn't get its text. This happens most often with SMS the device sends. Here's how to find out which case you have.

## Check which way the SMS went [#check-which-way-the-sms-went]

1. Go to **SIMs** and select the SIM's ICCID.
2. Open the **Usage inspection** tab, then **Network sessions**.
3. Check the **Session type** of the SMS.

## If it's an SMS to the device [#if-its-an-sms-to-the-device]

Terminal shows the text of SMS sent from Terminal or through the API. If the content is empty, the SMS was probably sent another way, for example from another phone. Terminal gets only the record of that SMS from the network, not its text. 

## If it's an SMS from the device [#if-its-an-sms-from-the-device]

Networks usually report that the device sent an SMS, but not what it said. So Terminal often can't show the content of SMS from the device. 

When the device replies to an SMS sent from Terminal, you can get the reply's text through the API with the `/getSmsFromDevice` request. 

## If the SMS isn't there at all [#if-the-sms-isnt-there-at-all]

Terminal gets SMS records from the network with a delay. Check again later. See [Find an SMS sent to a SIM](/sims/find-an-sms-sent-to-a-sim).

## Related [#related]

- [Find an SMS sent to a SIM](/sims/find-an-sms-sent-to-a-sim)
- [Send an SMS to a SIM](/sims/send-an-sms-to-a-sim)
- [Make your first API call](/api/make-your-first-api-call)