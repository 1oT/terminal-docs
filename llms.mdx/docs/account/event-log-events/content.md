# Event log events (/account/event-log-events)

This page lists the event types you can filter by under **Event type** in the **Event log**. To open it, select your profile icon, then **Event log**.

## SIMs [#sims]

| Event type | Recorded when |
|---|---|
| **SIM status was changed** | Someone, a workflow or Terminal changed a SIM's status. |
| **SIM reset was triggered** | Someone reset a SIM. |
| **Name of the SIM was changed** | Someone renamed a SIM. |
| **SIM was moved to a new group** | Someone moved a SIM to another group. |
| **Label(s) was added to SIM(s)** | Someone added labels to SIMs. |
| **Tag was removed** | Someone removed one label from SIMs. |
| **Labels were removed from SIM(s)** | Someone removed all labels from SIMs. |
| **SIM data package was changed** | SIMs moved to another data package. |
| **Upcoming data package change** | Someone scheduled a move to another data package for the start of next month. |
| **SIM IMEI lock changed** | Someone turned the IMEI lock on or off. |
| **SIM custom IMEI was changed by the user** | Someone changed the IMEI a SIM is locked to. |

## Limits [#limits]

| Event type | Recorded when |
|---|---|
| **Data limit was changed** | Someone changed a SIM's data limit. |
| **Data limit was enabled** | A data limit was turned on. |
| **Data limit was disabled** | A data limit was turned off. |
| **SMS limit was changed** | Someone changed a SIM's SMS limit. |
| **SMS limit was enabled** | An SMS limit was turned on. |
| **SMS limit was disabled** | An SMS limit was turned off. |

## SMS [#sms]

| Event type | Recorded when |
|---|---|
| **SMS sent to SIM from platform** | Someone sent an SMS to a SIM from Terminal. |
| **New SMS template was created** | Someone saved an SMS template. |
| **SMS template was updated** | Someone changed an SMS template. |
| **SMS template was deleted** | Someone deleted an SMS template. |

## Usage notes [#usage-notes]

| Event type | Recorded when |
|---|---|
| **Note was added to SIM consumption chart** | Someone added a note to a SIM's usage chart. |
| **Note was update on SIM consumption chart** | Someone changed a note. |
| **Note was deleted to SIM consumption chart** | Someone deleted a note. |

## Custom fields [#custom-fields]

| Event type | Recorded when |
|---|---|
| **Custom column created** | Someone added a custom field. |
| **Custom column edited** | Someone changed a custom field. |
| **Custom column deleted** | Someone deleted a custom field. |

## Workflows and apps [#workflows-and-apps]

| Event type | Recorded when |
|---|---|
| **Workflow was created** | Someone created a workflow. |
| **Workflow was edited** | Someone changed a workflow. |
| **Workflow was enabled** | Someone turned a workflow on. |
| **Workflow was disabled** | Someone turned a workflow off. |
| **Workflow was deleted** | Someone deleted a workflow. |
| **App enabled** | Someone turned on an app. |
| **App disabled** | Someone turned off an app. |

## Users, company and Sub-clients [#users-company-and-sub-clients]

| Event type | Recorded when |
|---|---|
| **User logged in** | A user signed in. |
| **Logging failed** | A sign-in attempt failed. |
| **User accepted terms & conditions** | A user accepted 1oT's terms. |
| **User details were edited** | Someone changed a user's details or permissions. |
| **Company options updated** | Someone changed company settings. |
| **New subclient was added** | Someone created a Sub-client. |
| **Subclient details were edited** | Someone changed a Sub-client. |

## Who made the change [#who-made-the-change]

Each event shows who made it. **1oT system** means Terminal made the change itself, for example when a SIM reached its data limit.

## Related [#related]

- [Check who changed what in the Event log](/account/check-who-changed-what-in-the-event-log)
- [SIM statuses](/sims/sim-statuses)
- [Create a workflow](/automate/create-a-workflow)