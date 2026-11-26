# Change a SIM’s status (/sims/change-a-sims-status)

Change a SIM's status to turn its connectivity on or off and change its monthly fee.

## Before you start [#before-you-start]

- You're a **Company administrator**, or an **Operator** with the **Change SIM status** permission. If the buttons are greyed out, ask your Company administrator.
- If you use a Sub-client's Terminal, the Sub-client needs **Sub-client can change SIM statuses**.
- To change many SIMs at once, your company needs the Productivity Toolkit app. Without it, the SIMs table has no checkboxes. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).
- Check which status you can move to from the current one in [SIM statuses](/sims/sim-statuses).

## Change one SIM [#change-one-sim]

1. Go to **SIMs**.
2. In the SIM's row, select its status in the **SIM status** column.
3. Select the new status.
4. If you chose **Offline**, select **Put offline** to confirm.

The same status menu is under **SIM status** at the top of the SIM's details page.

Terminal sends the change to the telecom. The change takes up to 5 minutes. Until it's done, all actions on the SIM are disabled.

![A SIM row with the Live status selected and a menu showing Offline](/images/sims/change-a-sims-status-row.webp)

## Change many SIMs at once [#change-many-sims-at-once]

1. Go to **SIMs**.
2. Select the checkbox next to each SIM you want to change.
3. Select **Change SIM status**.
4. Under **SIM status**, choose the new status.
5. Select **Change status**.

![The Change SIM status dialog with the SIM status menu open, showing Live and Offline](/images/sims/change-a-sims-status-menu.webp)

## If some SIMs can't change [#if-some-sims-cant-change]

Terminal checks every SIM before it changes anything. If some SIMs can't move to the status you chose, Terminal lists them by reason, for example:

- The SIM has used more data this month than its data limit.
- The SIM can't change directly from its current status to the one you chose.
- The SIM has no Test allowance left.

To change only the SIMs that can change, select **Change status for [number] SIMs**. To change the others, fix the reason Terminal shows first. For example, raise the data limit, then try again.

## If the status you want isn't in the menu [#if-the-status-you-want-isnt-in-the-menu]

The menu shows only statuses that your data package offers and that the current status allows. Test is available only while the SIM is in Shipping. To close a SIM, see [Close a SIM](/sims/close-a-sim).

## If a device is lost or stolen [#if-a-device-is-lost-or-stolen]

Put the device's SIM to Offline straight away, so nobody can use it. Offline blocks data, SMS and voice.

1. Find the SIM. To search by the device, go to **SIMs**, choose **IMEI** next to the search box and enter the device's IMEI. See [Find and filter SIMs](/sims/find-and-filter-sims).
2. Change its status to **Offline**, as in [Change one SIM](#change-one-sim).
3. Check the SIM's recent sessions for use you don't expect. See [Check a SIM's usage and sessions](/sims/check-a-sims-usage-and-sessions).

If the device turns up, change the SIM back to Live. If it's gone for good, close the SIM so it stops costing a monthly fee. See [Close a SIM](/sims/close-a-sim).

## Related [#related]

- [SIM statuses](/sims/sim-statuses)
- [How SIM statuses and monthly fees work](/learn/how-sim-statuses-and-monthly-fees-work)
- [Close a SIM](/sims/close-a-sim)
- [Bring a SIM back online after it reached its data limit](/troubleshooting/bring-a-sim-back-online-after-it-reached-its-data-limit)