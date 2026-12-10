# SIM statuses (/sims/sim-statuses)

Every SIM in 1oT Terminal has one status. You see it in the **SIM status** column on the SIMs page and under **SIM status** at the top of each SIM's details page.

![A SIM's details page in Terminal, with the SIM status at the top highlighted](/images/sims/sim-statuses-details.webp)

## Statuses [#statuses]

Listed in lifecycle order.

| Status | Can connect? | Monthly fee | What it means |
|---|---|---|---|
| **Shipping** | No | No | The SIM is on its way to you or waiting to be used. It stays in Shipping until you change it or its automatic billing date arrives. |
| **Test** | Yes | No | Free testing with a small data allowance for a limited time. Available only straight from Shipping, and only once. |
| **Live-ready** | Yes | Yes, the Live-ready fee for the whole month | Ready to work at a lower fee than Live. The SIM moves to Live the first time it tries to connect to the network or starts a data session. |
| **Live** | Yes | Yes, the Live fee | Fully active. Terminal charges data, SMS and other usage according to the SIM's data package. |
| **Offline** | No | Yes, the Offline fee for the whole month (lower than Live) | Terminal keeps the SIM for you, but it can't connect. Use it for SIMs you aren't using yet or have taken out of service. |
| **Closed** | No | No | The SIM is closed for good. You can't use it again or change its status. |

Not every data package offers Test and Live-ready. Each data package's **Pricing overview** lists the fee for each paid status it offers. See [View your Data Packages and prices](/data-packages/view-your-data-packages-and-prices).

## Statuses you can change to [#statuses-you-can-change-to]

You choose the new status in Terminal. The menu shows only the statuses this table allows for the SIM's current status and data package.

| Current status | You can change it to |
|---|---|
| Shipping | Test, Live-ready, Live, Offline |
| Test | Live-ready, Live, Offline |
| Live-ready | Live, Offline |
| Live | Live-ready, Offline |
| Offline | Live-ready, Live |
| Closed | None |

You can close a SIM from any status except Closed. You can't move a SIM back to Shipping.

## Automatic status changes [#automatic-status-changes]

| When | Terminal changes the status from | To |
|---|---|---|
| On the automatic billing date, if you chose Offline | Shipping | Offline |
| On the automatic billing date, if you chose nothing | Shipping | The first status your data package allows, in this order: Test, Live-ready, Live |
| When the Test time ends or the SIM uses up the Test allowance, whichever comes first | Test | Live |
| When the SIM first tries to connect or starts a data session | Live-ready | Live |
| When the SIM reaches its data limit | Live | Offline |
| On the first day of the month, if the SIM went Offline because it reached its data limit | Offline | Live |
| When the SIM detects a different IMEI and IMEI lock is on | Live | Offline |

## Related [#related]

- [Change a SIM's status](/sims/change-a-sims-status)
- [Close a SIM](/sims/close-a-sim)
- [Choose what happens on your automatic billing date](/sims/choose-what-happens-on-your-automatic-billing-date)
- [How SIM statuses and monthly fees work](/learn/how-sim-statuses-and-monthly-fees-work)