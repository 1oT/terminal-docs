# How 1oT Terminal works (/get-started/how-1ot-terminal-works)

What do you need to know to use 1oT Terminal well? Not much: who your company is in Terminal, what kind of SIMs you have, and what decides whether a SIM connects and what it costs.

## 1oT and 1oT Terminal [#1ot-and-1ot-terminal]

1oT gives your devices mobile connectivity through the networks of its partner telecoms around the world. You deal only with 1oT, not with each telecom.

1oT Terminal is where you manage that connectivity yourself. You order SIMs, see how they connect, change what they can do and pay your invoices. Engineers can do all of the same through the API.

## Your company and its users [#your-company-and-its-users]

Everything in Terminal belongs to your company: its users, SIMs, orders and invoices.

When 1oT ships your first SIMs, your company's **Main point of contact** gets a registration link and becomes the first **Company administrator**. A Company administrator can do everything in Terminal. Other users can be **Operators**, who can do only what their permissions allow, such as changing a SIM's status or setting its limits.

## SIMs [#sims]

A SIM connects one device to a mobile network. Almost everything you do in Terminal, you do to a SIM. Each SIM is identified by its ICCID.

## SIM types [#sim-types]

The SIM type decides how a SIM gets its telecom, and whether you can change that telecom later.

- **UICC** is a standard SIM. It holds one telecom's subscription for its whole life. To change telecom, you replace the SIM.
- **SGP.02 eSIM** is an eSIM for machine-to-machine (M2M) devices. It can hold several eSIM profiles, which are managed from the network side.
- **SGP.32 eSIM** is the newer eSIM standard, built for Internet of Things (IoT) devices. It can also hold several eSIM profiles.
- **SGP.22 eSIM profile** follows the consumer eSIM standard. You get only the eSIM profile, with nothing to ship. The device downloads it with an activation code.

## eSIM profiles [#esim-profiles]

An eSIM profile is a telecom's subscription, stored on an eSIM. It holds what the device needs to connect to that telecom's network.

An eSIM can hold several eSIM profiles, but only one is enabled at a time. The enabled eSIM profile decides which telecom the device uses.

This is the main reason to choose an eSIM. You can switch your devices to another of 1oT's partner telecoms, without anyone touching the device. For example, you can switch when another telecom covers a region better, with more roaming networks or other network technologies.

How you switch depends on the eSIM:

- **SGP.02 and SGP.32 eSIMs:** you switch from Terminal. The steps are the same for both. Terminal handles the difference in the background.
- **SGP.22 eSIM profiles:** the device downloads each eSIM profile itself, with an activation code. To switch, 1oT gives you an activation code for another telecom's eSIM profile, and the device downloads it.

## eSIM transactions [#esim-transactions]

You change the eSIM profiles on an eSIM with an eSIM transaction. A transaction downloads an eSIM profile to the eSIM, enables it, or deletes it.

The eSIM has to reach 1oT's eSIM platform over its current data connection. If the device loses its connection during the transaction, the transaction fails and you start it again. See [Fix a failed or expired eSIM transaction](/troubleshooting/fix-a-failed-or-expired-esim-transaction).

## SIM status [#sim-status]

Every SIM has one status: Shipping, Test, Live-ready, Live, Offline or Closed. The status decides two things: whether the SIM can connect, and which monthly fee it carries.

Only Live, Live-ready and Offline cost a monthly fee. Live costs the most, and Offline the least. Your data package decides which statuses your SIMs can use. See [How SIM statuses and monthly fees work](/learn/how-sim-statuses-and-monthly-fees-work).

## Data packages [#data-packages]

A data package decides where your SIMs work and what they cost. It sets which networks they can use, the monthly fee for each paid status, and the price of data and SMS. Each SIM uses one data package.

Every SIM also has a monthly data limit and SMS limit, so one faulty device can't run up your bill. See [Set data and SMS limits](/sims/set-data-and-sms-limits).

## From order to invoice [#from-order-to-invoice]

You order SIMs in Terminal. Your account manager confirms the order, 1oT ships it, and the SIMs arrive in Shipping status. They cost nothing until the order's automatic billing date. Before that date, you choose whether they go Live or Offline.

Each month you get an invoice. For each SIM, you pay one monthly fee, for the highest paid status it had that month. Live SIMs also pay for the data and SMS they used.

## What to expect [#what-to-expect]

Most things in Terminal don't happen the instant you click. These are the waits to plan around:

| When you… | Expect | More |
|---|---|---|
| Order SIMs | Your account manager confirms the order first. Once 1oT ships it, delivery takes 2–3 working days. | [Order new SIMs](/billing/order-new-sims) |
| Change a SIM's status | Up to 5 minutes. Until then, the SIM's other actions are disabled. | [Change a SIM's status](/sims/change-a-sims-status) |
| Reset a SIM | The SIM is offline for about 10 minutes. | [Reset a SIM](/sims/reset-a-sim) |
| Look at usage | Close to real time, usually within minutes, where your SIM's telecom reports through RADIUS. Where the telecom sends usage records (CDRs) in batches, a session shows after it ends and the batch arrives, sometimes hours later. | [Why usage numbers differ between screens](/learn/why-usage-numbers-differ-between-screens) |
| Receive new SIMs | No fees until the order's automatic billing date. From that date the SIMs pay their status fee. | [Choose what happens on your automatic billing date](/sims/choose-what-happens-on-your-automatic-billing-date) |
| Wait for the bill | One invoice a month, after the month ends. | [How your monthly invoice is built](/learn/how-your-monthly-invoice-is-built) |

## How these ideas fit together [#how-these-ideas-fit-together]

- Your **company** has users and SIMs.
- Each **SIM** has a type. An eSIM holds eSIM profiles, and the enabled one decides the telecom.
- Each SIM has a **data package**, which sets where it works and what each status costs.
- Each SIM has a **status**, which decides whether it can connect and which fee it carries.
- An **order** brings new SIMs, and the **automatic billing date** starts their fees.
- The **monthly invoice** adds up every SIM's fee and usage.

## Related [#related]

- [Start guide](/get-started/start-guide)
- [SIM statuses](/sims/sim-statuses)
- [eSIM types: M2M, Consumer and IoT](/esim/esim-types-m2m-consumer-and-iot)
- [How your monthly invoice is built](/learn/how-your-monthly-invoice-is-built)