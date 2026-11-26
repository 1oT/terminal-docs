# Reset a SIM (/sims/reset-a-sim)

Reset a SIM when its device can't connect even though the SIM is Live. The telecom refreshes the SIM's connection.

<Callout type="warn">
A reset disconnects the SIM from the network for about 10 minutes.
</Callout>

## Before you start [#before-you-start]

- You're a **Company administrator**, or an **Operator** with the **Change SIM status** permission.
- If you use a Sub-client's Terminal, the Sub-client needs **Sub-client can change SIM statuses**.
- The SIM's status is **Live**. For SIMs in any other status, the reset button is greyed out.
- To reset many SIMs at once, your company needs the Productivity Toolkit app.

## Reset one SIM [#reset-one-sim]

1. Go to **SIMs** and select the SIM's ICCID to open its details page.
2. Select **Reset SIM**.
3. Select **Reset SIM** again to confirm.

You can also select the reset icon in the SIM's row, in the **Reset** column on the SIMs page.

![The Reset column on the SIMs page, with the reset icon in a SIM's row ringed](/images/sims/reset-a-sim-icon.webp)

When the reset is done, restart the device so it connects again.

## Reset many SIMs at once [#reset-many-sims-at-once]

1. Go to **SIMs**.
2. Select the checkbox next to each SIM you want to reset.
3. Select **Reset SIMs**.
4. Select **Reset SIM** to confirm.

If some SIMs aren't Live, Terminal tells you and resets only the ones that are.

## Related [#related]

- [Fix a SIM that won't connect](/troubleshooting/fix-a-sim-that-wont-connect)
- [SIM statuses](/sims/sim-statuses)
- [Change a SIM's status](/sims/change-a-sims-status)