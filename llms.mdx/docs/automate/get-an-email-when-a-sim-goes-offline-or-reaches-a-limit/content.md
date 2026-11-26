# Get an email when a SIM goes offline or reaches a limit (/automate/get-an-email-when-a-sim-goes-offline-or-reaches-a-limit)

Get an email when a SIM goes Offline, or when it has used a share of its data or SMS limit. You set this up as a workflow.

## Before you start [#before-you-start]

- Your company has the Workflow Automation app. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).
- The SIMs have a data limit or SMS limit, if you want an email about limits. See [Set data and SMS limits](/sims/set-data-and-sms-limits).
- You're a **Company administrator**, or an **Operator** whose permissions allow it. 

## Choose what triggers the email [#choose-what-triggers-the-email]

1. Go to **Apps** > **Workflow automation**.
2. Select **Create new workflow**.
3. Under **Step 1 - Select trigger**, choose one:
   - **To hear when a SIM goes Offline:** select **Monitor SIMs**, then **SIM status is changed**. In **Select one or more initial statuses**, select **Select all**. In **Select one or more final statuses**, select **OFFLINE**.
   - **To hear when a SIM nears its data limit:** select **Optimise costs**, then **x% of data limit is consumed**. In **Insert consumption percentage**, enter a number, for example 80.
   - **To hear when a SIM nears its SMS limit:** select **Optimise costs**, then **x% of SMS limit is consumed**, and enter the percentage.
4. Select **Next step**.

![Step 1 of a new workflow with Optimise costs chosen and 80 entered as the consumption percentage](/images/automate/get-an-email-when-a-sim-goes-offline-or-reaches-a-limit-trigger.webp)

A SIM that reaches 100% of its data limit goes Offline. To hear about both, either set the percentage below 100 or use the **SIM status is changed** trigger.

## Choose the SIMs [#choose-the-sims]

1. Under **Step 2 - Select SIMs**, choose how to pick them: **File upload**, **SIM**, **Groups**, **Labels** or **Data package**.
2. To include every SIM, open **SIM** and select **Select all [number] SIMs**.
3. Select **Continue to next step**.

## Add the email [#add-the-email]

1. Under **Step 3 - Select action**, select **Skip automation**. You only want an email, so the workflow doesn't need to change anything.
2. Under **Step 4 - Select a notification channel**, select **Receive an email**.
3. Enter the email addresses, separated by commas, or select **Send email to all company users**.
4. Select **Next step**.

## Name and create the workflow [#name-and-create-the-workflow]

1. Under **Step 5 - Final confirmation**, check the trigger, the number of SIMs and the email addresses.
2. Under **Name the workflow**, enter a name, for example "SIM went offline". If you leave it, Terminal uses a placeholder name.
3. Select **Create workflow**.

From now on, Terminal emails the addresses each time a SIM in the workflow meets the trigger. You also see each one under **Alerts** (the bell icon).

Terminal gets usage from the telecom with a delay, so a limit email can arrive some time after the SIM crossed the limit.

## Related [#related]

- [Create a workflow](/automate/create-a-workflow)
- [Workflow triggers and actions](/automate/workflow-triggers-and-actions)
- [Bring a SIM back online after it reached its data limit](/troubleshooting/bring-a-sim-back-online-after-it-reached-its-data-limit)
- [Review Alerts](/automate/review-alerts)