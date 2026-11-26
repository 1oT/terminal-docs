# Add custom fields to SIMs (/sims/add-custom-fields-to-sims)

Add your own information to SIMs, such as a device serial number, an install date or a customer number. Each custom field shows as a column in the SIMs list and under **Custom info** on the SIM details page.

## Before you start [#before-you-start]

- Your company has the Productivity toolkit app. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).
- You're a **Company administrator**, or an **Operator** whose permissions allow it. 

## Labels, groups or custom fields? [#labels-groups-or-custom-fields]

| Type | Per SIM | Use it for | Example |
|---|---|---|---|
| Label | Any number | Sorting that overlaps | customer-acme, germany, pilot |
| Group | One | The main split of your fleet | Temperature sensors, Trackers |
| Custom field | One value per field | Your own data | Asset ID: 40021 |

A good start is one group per product or device type, and labels for everything else.

See [Label SIMs](/sims/label-sims) and [Group SIMs](/sims/group-sims).

## Add a custom field [#add-a-custom-field]

1. Go to **SIMs**.
2. To give the default value to some SIMs only, select those SIMs first. If you select none, every SIM gets the default value.
3. Select the gear button above the table.
4. In **Modify SIMs view**, select **Add a custom column**.
5. Under **Name**, enter the field's name, up to 100 characters.
6. Under **Type**, choose **Text**, **Number** or **Date**. You can't change the type later.
7. Optionally, enter a default value.
8. Select **Create column**.

![The Modify SIMs view dialog with the form for adding a custom column](/images/sims/add-custom-fields-to-sims-column.webp)

Terminal shows **Custom column "[name]" added** and adds the column to the SIMs list.

## Set a different value for one SIM [#set-a-different-value-for-one-sim]

1. Go to **SIMs** and select the SIM's ICCID.
2. On the **Connection** tab, under **Custom info**, select the pen icon next to the field.
3. Under the override value, enter the value for this SIM.
4. Select **Save**.

The value applies only to this SIM. The default value stays the same for other SIMs.

Changing the field's name or default value here changes it for every SIM that has the field.

## Set values for many SIMs from a file [#set-values-for-many-sims-from-a-file]

You can fill custom field values from a file with the upload in the SIMs list. Each column header in the file must match the custom field's name exactly. See [Change many SIMs at once](/sims/change-many-sims-at-once). 

## Delete a custom field [#delete-a-custom-field]

<Callout type="warn">
Deleting a custom field removes it, and its values, from every SIM. You can't undo it.
</Callout>

1. Go to **SIMs** and select the ICCID of any SIM.
2. On the **Connection** tab, under **Custom info**, select the bin icon next to the field.
3. Confirm.

Terminal deletes the field for the whole company, not only for this SIM.

## Related [#related]

- [Find and filter SIMs](/sims/find-and-filter-sims)
- [Label SIMs](/sims/label-sims)
- [SIM details page](/sims/sim-details-page)
- [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store)