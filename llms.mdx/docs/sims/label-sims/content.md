# Label SIMs (/sims/label-sims)

Add labels to SIMs, for example a customer name or a site, so you can find them and act on them together.

## Before you start [#before-you-start]

- You're a **Company administrator**, or an **Operator** with the **Edit SIM name, group, labels** permission.
- Your company has the Productivity Toolkit app. Without it, you can't select SIMs. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).

## Why organise your SIMs [#why-organise-your-sims]

With hundreds of SIMs, you rarely want to act on one SIM at a time. You want all SIMs in one customer's devices, one country or one product line. If those SIMs share a label, you can:

- find them in seconds, instead of pasting ICCIDs
- select them all and change their status, limits or data package in one go. See [Change many SIMs at once](/sims/change-many-sims-at-once).
- run a workflow on them, including SIMs you add the label to later

Label SIMs when they arrive, before the devices go out. It's much harder to sort SIMs once they're in the field.

## Labels, groups or custom fields? [#labels-groups-or-custom-fields]

| Type | Per SIM | Use it for | Example |
|---|---|---|---|
| Label | Any number | Sorting that overlaps | customer-acme, germany, pilot |
| Group | One | The main split of your fleet | Temperature sensors, Trackers |
| Custom field | One value per field | Your own data | Asset ID: 40021 |

A good start is one group per product or device type, and labels for everything else.

See [Group SIMs](/sims/group-sims) and [Add custom fields to SIMs](/sims/add-custom-fields-to-sims).

## Add labels to many SIMs [#add-labels-to-many-sims]

1. Go to **SIMs**.
2. Select the SIMs.
3. Select the **⋯** button, then **Add labels**.
4. Choose existing labels. To create a new label, type its name and press Space.
5. Confirm.

![The Add labels dialog for the selected SIMs](/images/sims/label-sims-add.webp)

Terminal shows **Labels updated successfully**.

To label one SIM, select only that SIM.

## Remove labels [#remove-labels]

1. Go to **SIMs**.
2. Select the SIMs.
3. Select the **⋯** button, then **Remove labels**.
4. Choose the labels to remove and confirm.

## Rename a label [#rename-a-label]

You can't edit a label. Instead:

1. Filter the SIMs list by the old label and select all the SIMs.
2. Add the new label to them. See [Add labels to many SIMs](#add-labels-to-many-sims).
3. With the same SIMs selected, remove the old label.

## Use your labels [#use-your-labels]

- **Find SIMs:** search by **Label**, or select **Add filter** and filter by **Label**. See [Find and filter SIMs](/sims/find-and-filter-sims).
- **Change many SIMs at once:** filter by a label, select all the SIMs, then choose the action. See [Change many SIMs at once](/sims/change-many-sims-at-once).
- **Run a workflow:** in Step 2 of a workflow, choose **Labels**. The workflow then also covers SIMs that get the label later. A workflow can also add labels for you. See [Create a workflow](/automate/create-a-workflow).

## Related [#related]

- [Group SIMs](/sims/group-sims)
- [Change many SIMs at once](/sims/change-many-sims-at-once)
- [Add custom fields to SIMs](/sims/add-custom-fields-to-sims)
- [Create a workflow](/automate/create-a-workflow)