# Make your first API call (/api/make-your-first-api-call)

In this tutorial you create an API key, use it to get an access token, and ask the API for one SIM's details. At the end you have the SIM's status, data package and usage as a JSON response in your terminal.

## Before you start [#before-you-start]

You need:

- the API app on your company's account. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).
- the ICCID of one of your SIMs
- a computer with `curl`

## Create an API key [#create-an-api-key]

1. In Terminal, go to **Apps** > **API**. 
2. Select **+ Create API key**.
3. Under **Label**, enter `first-test`.
4. Under **Permissions**, choose **Read**.
5. Leave **IP whitelist (optional)** empty.
6. Select **Create API key**.

Terminal shows **Your API key has been created**, with a username and password. Copy both and keep them somewhere safe. Terminal shows the password only once.

## Get an access token [#get-an-access-token]

Run this command. Put your username and password in place of the placeholders.

```bash
curl -X POST "https://api.1ot.mobi/v1/oauth/token?username=YOUR_USERNAME&password=YOUR_PASSWORD&grant_type=password"
```

You now see a response like this:

```json
{"access_token":"cdfgf91f-...","expires_in":3153600000,"refresh_token":"55th0b4d-...","scope":"read write trust","token_type":"bearer"}
```

Copy the `access_token`. It doesn't expire, so you only need to do this once.

## Ask for one SIM's details [#ask-for-one-sims-details]

Run this command. Put your access token and ICCID in place of the placeholders.

```bash
curl "https://api.1ot.mobi/v1/get_sim?iccid=YOUR_ICCID" -H "Authorization: YOUR_ACCESS_TOKEN"
```

You now see the SIM's details as JSON, including its `state`, which matches the SIM status you see in Terminal.

## What you've done [#what-youve-done]

You created an API key, got an access token and read a SIM's details through the 1oT Terminal API.

## Next steps [#next-steps]

- [Create and manage API keys](/api/create-and-manage-api-keys)
- [Give a sub-client API access](/api/give-a-sub-client-api-access)
- [SIM statuses](/sims/sim-statuses)
- [How the 1oT Terminal API works](/api/how-the-1ot-terminal-api-works)
- See every request in **View documentation** on the API page in Terminal. See [Find the API documentation](/api/create-and-manage-api-keys#find-the-api-documentation).