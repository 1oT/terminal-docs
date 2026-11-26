# Set a user’s permissions (/account/set-a-users-permissions)

Choose what a colleague can do in Terminal. You give each user a type, and for an Operator you also pick the actions they're allowed.

## Before you start [#before-you-start]

- You're a **Company administrator**.

## User types [#user-types]

| User type | What they can do |
|---|---|
| **Company owner** | The same as a Company administrator. Each company has one. |
| **Company administrator** | Everything in Terminal, including managing users and payment methods. |
| **Operator** | See everything, and do only the actions you allow. |
| **View-only** | See everything, change nothing. |

## Operator permissions [#operator-permissions]

| Group | Permission | Lets the Operator |
|---|---|---|
| **SIM management** | **Change SIM status** | Change a SIM's status, for example to Offline, and reset SIMs. |
| | **Set data & SMS limit** | Set data and SMS limits. |
| | **Edit SIM name, group, labels** | Rename SIMs, move them to groups and change their labels. |
| | **Send SMS** | Send SMS to devices. |
| **Connectivity management** | **Enable & download eSIM profiles** | Start eSIM transactions. |
| | **Enable Terminal apps** | Turn on apps in the App Store, create workflows, change Intelligent Connectivity rules, and manage API keys and Sub-clients. |
| **Billing and invoices** | **Change payment methods** | Change how your company pays. |
| | **See pricing info & data packages** | See prices and data packages under **Pricing**. |

Some actions are for Company administrators only, whatever permissions an Operator has: closing SIMs, moving SIMs to another data package, and adding or removing users.

## Change a user's permissions [#change-a-users-permissions]

1. Select your profile icon, then **Settings**, and open the **1oT Terminal** tab.
2. Open the **⋯** menu on the user's row and select **Edit user information**.
3. Under **User type**, choose the type.
4. If you chose **Operator**, under **Terminal functionality**, select the permissions. Select a group, such as **SIM management**, to give all its permissions at once.
5. Save. 

The change applies at once.

To give permissions to someone new, see [Add or remove a user](/account/add-or-remove-a-user).

If a user tries an action they don't have permission for, Terminal shows **You don't have permission for this action. Contact your account admin.**

## Related [#related]

- [Add or remove a user](/account/add-or-remove-a-user)
- [Choose what a sub-client can see and do](/automate/choose-what-a-sub-client-can-see-and-do)
- [Check who changed what in the Event log](/account/check-who-changed-what-in-the-event-log)