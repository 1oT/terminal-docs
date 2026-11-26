# Give a sub-client API access (/api/give-a-sub-client-api-access)

Let a Sub-client connect their own systems to the 1oT Terminal API. They can then reach only the SIMs you share with them. 1oT charges you for the apps your Sub-clients use.

## Before you start [#before-you-start]

- Your company has the Sub-client View app and the API app.
- The Sub-client exists. See [Create a sub-client](/automate/create-a-sub-client).

## Let the Sub-client use the API app [#let-the-sub-client-use-the-api-app]

1. Go to **Apps** > **Sub-clients** and select the Sub-client.
2. On the **Settings** tab, under **Rights and functionality**, turn on **Sub-client can use apps**.
3. Make sure the API app is one of the apps the Sub-client can use.

If **Rights and functionality** can't be changed, you set the same rights for all Sub-clients. Change them in **Edit settings** on the Sub-clients page instead. See [Choose what a sub-client can see and do](/automate/choose-what-a-sub-client-can-see-and-do).

## What the Sub-client does next [#what-the-sub-client-does-next]

A user at the Sub-client signs in to Terminal, opens the API page and creates their own API key. See [Create and manage API keys](/api/create-and-manage-api-keys).

The Sub-client's keys reach only the SIMs you made visible to them. Through the API, the Sub-client can do only what its rights allow in Terminal. For example, if it can't change SIM status in Terminal, it can't through the API either.

## Related [#related]

- [Create a sub-client](/automate/create-a-sub-client)
- [Choose what a sub-client can see and do](/automate/choose-what-a-sub-client-can-see-and-do)
- [Create and manage API keys](/api/create-and-manage-api-keys)