# Set the polling interval on SGP.32 eSIMs (/esim/set-the-polling-interval-on-sgp32-esims)

The polling interval is how often an SGP.32 eSIM checks for changes waiting for it. It's 1 hour unless it was changed. You can set any interval from 1 hour up, in hours or days.

## Before you start [#before-you-start]

- The SIM is an SGP.32 eSIM.
- To change many eSIMs at once, your company needs the Productivity Toolkit app.

## Set the interval for one eSIM [#set-the-interval-for-one-esim]

1. Go to **SIMs** and select the eSIM's ICCID.
2. Open the **Data package & eSIM** tab.
3. Under **IoT eUICC (SGP.32) info**, select the value next to **Polling timer**.
4. Under **Check for updates every**, enter a number and choose the unit.
5. Select **Save interval**.

Terminal logs the change in the eSIM's **Transaction log**.

## Set the interval for many eSIMs [#set-the-interval-for-many-esims]

1. Go to **SIMs** and select the checkboxes of the eSIMs.
2. Select **⋯** and choose **Change polling timer**.
3. Under **Check for updates every**, enter a number and choose the unit.
4. Select **Save interval**.

## Choose an interval [#choose-an-interval]

| Interval | Changes reach a connected device | Data used by empty checks |
|---|---|---|
| 1 hour | Within about an hour | About 0.7 MB a month |
| 1 day | Within about a day | About 30 KB a month |

A check that carries out a change uses more data.

If your account manager set an interval shorter than 1 hour, Terminal tells you when you open it. Once you change it, you can't go below 1 hour yourself.

## Related [#related]

- [Fix an SGP.32 eSIM that doesn't pick up changes](/troubleshooting/fix-an-sgp32-esim-that-doesnt-pick-up-changes)
- [How SGP.32 eSIMs work](/esim/how-sgp32-esims-work)
- [Enable an eSIM profile](/esim/enable-an-esim-profile)
- [Device requirements for SGP.32 eSIMs](/esim/device-requirements-for-sgp32-esims)