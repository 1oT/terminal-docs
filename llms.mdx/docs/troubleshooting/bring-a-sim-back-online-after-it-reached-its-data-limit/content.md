# Bring a SIM back online after it reached its data limit (/troubleshooting/bring-a-sim-back-online-after-it-reached-its-data-limit)

When a SIM reaches its data limit, Terminal changes its status to Offline and the device loses its connection. You can raise the limit and put the SIM back to Live now, or wait: Terminal puts it back to Live on the first day of next month.

## Before you start [#before-you-start]

- You're a **Company administrator**, or an **Operator** with the **Set data & SMS limit** permission.
- To put the SIM back to Live in the same step, you also need the **Change SIM status** permission. Without it, Terminal raises the limit, and you or a colleague change the status afterwards.

## Find the SIMs that reached their data limit [#find-the-sims-that-reached-their-data-limit]

1. Go to **SIMs**.
2. Look for a red icon next to the ICCID. Hover over it: it says **Offline because reached data limit**.

To list them all, select **Add filter**, then under **Alerts and pending actions** choose **Data limit reached**.

![A SIM row with the red icon next to the ICCID, and the tooltip Offline because reached data limit](/images/troubleshooting/bring-a-sim-back-online-after-it-reached-its-data-limit-icon.webp)

## Raise the limit and put the SIM back to Live [#raise-the-limit-and-put-the-sim-back-to-live]

1. In the SIM's row, select **Raise limit** in the **Data limit** column.
2. Select **Raise data limit and put SIM to LIVE status**.
3. In **Add a new data limit**, enter a limit higher than what the SIM has used this month.
4. Select **Confirm selection**.

Terminal saves the new limit and changes the SIM's status to Live within 5 minutes.

![The Raise data limit dialog with its two choices](/images/troubleshooting/bring-a-sim-back-online-after-it-reached-its-data-limit-dialog.webp)

## Keep the SIM Offline until next month [#keep-the-sim-offline-until-next-month]

1. In the SIM's row, select **Raise limit**.
2. Select **Keep SIM OFFLINE until next month**.
3. Select **Confirm selection**.

On the first day of next month, Terminal starts the limit counter again at zero and puts the SIM back to Live.

## If the SIM reached its SMS limit [#if-the-sim-reached-its-sms-limit]

Reaching the SMS limit doesn't take the SIM offline. The SIM stays Live and keeps its data connection, but it can't send SMS until the limit is raised or the next month starts.

1. In the SIM's row, select **Raise limit** in the **SMS limit** column.
2. Select **Raise SMS limit**.
3. In **Add a new SMS limit**, enter a limit higher than the number of SMS the SIM has sent this month.
4. Select **Confirm selection**.

The SIM can send SMS again within 5 minutes. To wait instead, select **Keep the limit until next month**.

## Related [#related]

- [Set data and SMS limits](/sims/set-data-and-sms-limits)
- [Get an email when a SIM goes offline or reaches a limit](/automate/get-an-email-when-a-sim-goes-offline-or-reaches-a-limit)
- [Fix a SIM that won't connect](/troubleshooting/fix-a-sim-that-wont-connect)
- [SIM statuses](/sims/sim-statuses)