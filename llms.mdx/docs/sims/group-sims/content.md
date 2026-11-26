# Group SIMs (/sims/group-sims)

Put each SIM in a group, for example one group per product, so you can find those SIMs and act on them together. A SIM can be in only one group.

## Before you start [#before-you-start]

- You're a **Company administrator**, or an **Operator** with the **Edit SIM name, group, labels** permission.
- To move many SIMs at once, your company has the Productivity Toolkit app. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).

## Labels, groups or custom fields? [#labels-groups-or-custom-fields]

| Type | Per SIM | Use it for | Example |
|---|---|---|---|
| Label | Any number | Sorting that overlaps | customer-acme, germany, pilot |
| Group | One | The main split of your fleet | Temperature sensors, Trackers |
| Custom field | One value per field | Your own data | Asset ID: 40021 |

A good start is one group per product or device type, and labels for everything else.

## Create a group and move SIMs into it [#create-a-group-and-move-sims-into-it]

1. Go to **SIMs**.
2. Select the SIMs.
3. Select the **⋯** button, then **Move to group**.
4. Select **Create new group**.
5. Enter the **Group's name**.
6. Select **Move SIMs to the same group**. If you don't, Terminal creates an empty group.
7. Select **Create group**.

## Move SIMs to an existing group [#move-sims-to-an-existing-group]

1. Go to **SIMs**.
2. Select the SIMs.
3. Select the **⋯** button, then **Move to group**.
4. Choose the group.
5. Select **Move SIMs to group**.

A SIM that was in another group leaves it.

## Change one SIM's group [#change-one-sims-group]

1. Go to **SIMs** and select the SIM's ICCID.
2. On the **Connection** tab, under **Subscription info**, open the **Group** list.
3. Choose a group, or select **Create new group**.

## Take SIMs out of a group [#take-sims-out-of-a-group]

1. Go to **SIMs**.
2. Select the SIMs.
3. Select the **⋯** button, then **Move to group**.
4. Choose **No group**.
5. Select **Move SIMs to group**.

## Rename a group [#rename-a-group]

1. Go to **SIMs** and select the ICCID of any SIM.
2. On the **Connection** tab, under **Subscription info**, open the **Group** list.
3. Point to the group and select the pen icon.
4. Enter the new name and select **Set new group name**.

## Delete a group [#delete-a-group]

<Callout type="warn">
Deleting a group also deletes every workflow that moves SIMs into that group.
</Callout>

1. Go to **SIMs** and select the ICCID of any SIM.
2. On the **Connection** tab, under **Subscription info**, open the **Group** list.
3. Point to the group and select the bin icon.
4. Select **Delete**.

Terminal keeps the SIMs and leaves them with no group. It also removes the group from workflows that watch it.

## Use your groups [#use-your-groups]

- **Find SIMs:** search by **Group**, or select **Add filter** and filter by group. See [Find and filter SIMs](/sims/find-and-filter-sims).
- **Change many SIMs at once:** filter by a group, select all the SIMs, then choose the action. See [Change many SIMs at once](/sims/change-many-sims-at-once).
- **Run a workflow:** in Step 2 of a workflow, choose **Groups**. The workflow then also covers SIMs that join the group later. See [Create a workflow](/automate/create-a-workflow).

## Related [#related]

- [Label SIMs](/sims/label-sims)
- [Add custom fields to SIMs](/sims/add-custom-fields-to-sims)
- [Change many SIMs at once](/sims/change-many-sims-at-once)
- [Create a workflow](/automate/create-a-workflow)