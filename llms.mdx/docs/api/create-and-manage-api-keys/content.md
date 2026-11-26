# Create and manage API keys (/api/create-and-manage-api-keys)

Create an API key for each system that connects to the 1oT Terminal API, and delete keys you no longer need. 

## Before you start [#before-you-start]

- Your company has the API app. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).

## Create an API key [#create-an-api-key]

1. Go to **Apps** > **API**. The page is called **API keys**.
2. Select **+ Create API key**.
3. Under **Label**, enter a short name that tells you which system uses the key.
4. Under **Permissions**, choose:
   - **Read**: the key can only read data.
   - **Read and write**: the key can also change SIMs, for example their status or limits.
5. Optional: under **IP whitelist (optional)**, enter the IPv4 addresses allowed to use the key, separated by commas. Terminal shows your current IP below the field.
6. Select **Create API key**.

![The Create new API key dialog with the Permissions field ringed](/images/api/create-and-manage-api-keys-create.webp)

Terminal shows the key's username and password. Copy the password now and store it safely. Terminal shows it only once. If you lose it, create a new key.

The number of API keys per company is limited. Terminal tells you when you reach the limit. 

## See your API keys [#see-your-api-keys]

The **API keys** page lists each key's **Label**, **Username**, **Generation date** and **Permission**.

## Change an API key [#change-an-api-key]

1. On the key's row, open the menu and select **Edit API key**.
2. Change the label, permissions or IP whitelist, and save.

## Delete an API key [#delete-an-api-key]

1. On the key's row, open the menu and select **Delete API key**.
2. Confirm.

Systems using that key can no longer connect. 

## Find the API documentation [#find-the-api-documentation]

1. Go to **Apps** > **API**.
2. Select **View documentation**.

Terminal opens **1oT Terminal API**, the full list of requests, with their parameters and example responses. To load the requests into your own tools, select **/swagger.json** at the top of the page. It's an OpenAPI file that tools such as Postman can import.

## Related [#related]

- [How the 1oT Terminal API works](/api/how-the-1ot-terminal-api-works)
- [Make your first API call](/api/make-your-first-api-call)
- [Give a sub-client API access](/api/give-a-sub-client-api-access)
- [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store)