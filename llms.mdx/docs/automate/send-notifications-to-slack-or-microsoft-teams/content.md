# Send notifications to Slack or Microsoft Teams (/automate/send-notifications-to-slack-or-microsoft-teams)

Get workflow alerts in a Slack or Microsoft Teams channel, so your team sees them where they already work. You connect Slack or Teams once, then choose it in each workflow.

## Before you start [#before-you-start]

- You're a **Company administrator**, or an **Operator** with the **Enable Terminal apps** permission.
- Your company has the Workflow Automation app. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).
- You can add apps to your Slack workspace or Microsoft Teams.

The Slack and Teams integrations cost extra. The App Store shows the price before you turn one on. 

## Connect Slack [#connect-slack]

1. Go to **App Store** and open **Integrations**.
2. Select **Slack integration** and turn it on.
3. Under **Activated apps**, on **Slack integration**, select **Add to Slack**.
4. Slack opens and asks for permission to post to a channel and to add commands. Choose the workspace and the channel for the alerts, then select **Allow**.

## Connect Microsoft Teams [#connect-microsoft-teams]

1. Go to **App Store** and open **Integrations**.
2. Select **MS Teams** and turn it on.
3. Under **Activated apps**, on **MS Teams**, select **Download**. Terminal downloads a Teams app file.
4. In Microsoft Teams, make sure custom apps are allowed.
5. In Teams, open **Upload a custom app** and upload the file. Then add the app to the team or channel that should get the alerts.

In Teams, you can also ask the app for data: `@1oT sims` shows how much data your SIMs used in the last 7 days and the last month, `@1oT countries` shows it by country, and `@1oT group` and `@1oT sim` show one group or one SIM.

## Send a workflow's alerts there [#send-a-workflows-alerts-there]

1. Create or edit a workflow. See [Create a workflow](/automate/create-a-workflow).
2. Under **Step 4 - Select a notification channel**, select **Receive alert to Slack** or **Receive alert to Teams**.
3. Finish the workflow.

Each time the workflow runs, Terminal posts an alert to the channel. It still shows under **Alerts** too.

## Related [#related]

- [Create a workflow](/automate/create-a-workflow)
- [Workflow triggers and actions](/automate/workflow-triggers-and-actions)
- [Review Alerts](/automate/review-alerts)
- [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store)