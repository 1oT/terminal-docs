# Change many SIMs at once (/sims/change-many-sims-at-once)

Change many SIMs in one go: select them in the SIMs list, or upload a spreadsheet with the new values.

## Before you start [#before-you-start]

- Your company has the Productivity Toolkit app. Without it, the SIMs table has no checkboxes. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).
- You have the permission for the change you want to make, for example **Change SIM status** or **Set data & SMS limit**. A **Company administrator** can make every change. See [Set a user's permissions](/account/set-a-users-permissions).

## Select SIMs and change them [#select-sims-and-change-them]

1. Go to **SIMs**.
2. Find the SIMs, for example with a filter. See [Find and filter SIMs](/sims/find-and-filter-sims).
3. Select the checkbox next to each SIM. To select every SIM on the page, select the checkbox in the table header.
4. Choose the change from the bar above the table:
   - **Send SMS**
   - **Reset SIMs**
   - **Change SIM status**
   - **Change eSIM profile**
   - Under **⋯**: **Add labels**, **Remove labels**, **Move to group**, **Set data limit**, **Set SMS limit**, **Set IMEI lock**, **Change polling timer** or **Close SIM**
5. Fill in the dialog and confirm.

Terminal checks every SIM first. If some SIMs can't take the change, Terminal tells you how many and lets you go on with the rest.

To see how a change is going, open the Event log and select **See more info** on the change. Terminal shows the progress of each SIM. See [Check who changed what in the Event log](/account/check-who-changed-what-in-the-event-log).

![The action bar that appears when SIMs are selected, with the ⋯ menu open](/images/sims/change-many-sims-at-once-bar.webp)

## Upload changes in a spreadsheet [#upload-changes-in-a-spreadsheet]

Use this when each SIM needs a different value, for example a different name or data limit per SIM.

1. Go to **SIMs**.
2. Select the download button above the table to export the SIMs you want to change. 
3. Open the file and change the values. Keep the ICCID, EID, IMSI or MSISDN column, so Terminal knows which SIM each row is.
4. In Terminal, select the upload button next to **Add filter**, then **Upload changes with CSV/Excel file**.
5. Upload the file.
6. Select **Apply changes to SIMs**.

Terminal finds each SIM by its ICCID, EID, IMSI or MSISDN and updates the other columns in the file. For the right format, select **Download template file** in the upload dialog. 

![The Upload bulk changes dialog with the Download template file link](/images/sims/change-many-sims-at-once-upload.webp)

## Related [#related]

- [Change a SIM's status](/sims/change-a-sims-status)
- [Set data and SMS limits](/sims/set-data-and-sms-limits)
- [Label SIMs](/sims/label-sims)
- [Add custom fields to SIMs](/sims/add-custom-fields-to-sims)