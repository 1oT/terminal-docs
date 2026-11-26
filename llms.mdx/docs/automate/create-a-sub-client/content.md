# Create a sub-client (/automate/create-a-sub-client)

Give a customer of yours their own sign-in to Terminal, where they see and manage only the SIMs you choose. The SIMs stay on your account and on your invoice.

## Before you start [#before-you-start]

- Your company has the Sub-client View app. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).
- You know the email address of at least one person at the Sub-client.

## Create the Sub-client [#create-the-sub-client]

1. Go to **Apps** > **Sub-clients**.
2. Select **+ Create sub-client**.
3. Under **Sub-client details**, enter the **Sub-client company** name.
4. Under **Company users**, enter each user's email address and choose their **User role**. One user is required. To add more, select **Add more users**.
5. Under **SIMs selection**, choose the SIMs the Sub-client can see. You can pick them from the list or upload a file of ICCIDs.
6. Under **Rights and functionality**, choose what the Sub-client can do with those SIMs. See [Choose what a sub-client can see and do](/automate/choose-what-a-sub-client-can-see-and-do).
7. Check **Confirm new sub-client** and select **Create sub-client**.

Terminal shows **New sub-client successfully created** and emails each user a link to create their account. 

![The first step of creating a sub-client, Sub-client details, with the company name and user email fields](/images/automate/create-a-sub-client-details.webp)

## Change which SIMs the Sub-client sees [#change-which-sims-the-sub-client-sees]

1. Go to **Apps** > **Sub-clients** and select the Sub-client.
2. Open the **SIM list** tab and select **Edit SIM selection**.

## Add or remove a Sub-client user [#add-or-remove-a-sub-client-user]

1. Go to **Apps** > **Sub-clients** and select the Sub-client.
2. On the **Settings** tab, select the option to invite a user, enter their email and role, and select **Invite user**. To remove a user, select **Delete user** on their row.

## Close or delete a Sub-client [#close-or-delete-a-sub-client]

- **Set closed**: the Sub-client keeps its account but can no longer manage SIMs. You can set it active again later.
- **Delete sub-client**: on the Sub-client's **Settings** tab, under **Danger zone**. The Sub-client loses all access to Terminal.

Either way, the SIMs stay on your account in their current status.

## Related [#related]

- [Choose what a sub-client can see and do](/automate/choose-what-a-sub-client-can-see-and-do)
- [Give a sub-client API access](/api/give-a-sub-client-api-access)
- [Add or remove a user](/account/add-or-remove-a-user)