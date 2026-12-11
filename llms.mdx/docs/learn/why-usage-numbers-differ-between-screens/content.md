# Why usage numbers differ between screens (/learn/why-usage-numbers-differ-between-screens)

The same SIM can show a slightly different data total on different screens. Usually the screens cover different periods, or one has received newer usage reports than another. The invoice is the final figure.

## How usage reaches Terminal [#how-usage-reaches-terminal]

Terminal doesn't measure your devices' data itself. The telecom behind your SIM reports it to 1oT, in one of two ways:

- **RADIUS accounting messages.** The telecom sends 1oT a message when a data session starts, updates while it runs, and a message when it ends. Terminal shows this usage close to real time, usually within minutes.
- **Usage records, also called CDRs (call detail records).** The telecom sends one record per session, in batches. A session's usage appears only after the session ends and the next batch arrives. With one of 1oT's telecoms, batches come about every 12 hours.

Which way applies depends on the telecom your SIM uses, not on the country or network it connects to. More and more of 1oT's telecoms report through RADIUS. 

## What this looks like in practice [#what-this-looks-like-in-practice]

These are situations 1oT support sees often:

- **A device works, but Terminal shows no usage.** The SIM is connecting and sending data, but its usage records haven't arrived yet. They show up when the telecom delivers them. If usage stays at zero for more than a day while the device works, contact support.
- **A long session shows nothing until it ends.** A device that keeps one data session open for hours shows that session only once it closes. Until then, its usage is missing from the totals. For some telecoms, the **Session log** on the SIM's page also shows a session that's still running. 
- **A SIM goes over its data limit.** Terminal puts a SIM Offline when the reported usage crosses the limit. If the usage arrives late, the SIM can use more than the limit before Terminal stops it.

## When Dashboard charts refresh [#when-dashboard-charts-refresh]

Terminal refreshes Dashboard charts every six hours. This includes **Total SIM inventory**, which shows how many SIMs are **Live** or in other statuses, and **Total consumption**.

Open **SIMs** to see current statuses and the latest usage Terminal has received from your telecom. For example, a SIM can already show as **Live** on **SIMs** before the Dashboard includes it in the Live count.

## The screens cover different periods [#the-screens-cover-different-periods]

The SIMs list and the invoice count from the first day of the month. The Dashboard's **Total consumption** can show the last 7 or 30 days. Analytics shows the period you choose. A session that runs across midnight or the end of the month may be split between two days or months.

## Time zones [#time-zones]

Terminal may group sessions by day in a different time zone from yours. A session late in the evening can then count towards the next day. 

## Rounding and units [#rounding-and-units]

Small screens round to MB or GB. Detailed tables show kB. Adding rounded numbers gives a slightly different total from the exact one.

## Which number to trust [#which-number-to-trust]

For money, trust the invoice. It uses all the records for the month after they have arrived. For checking a device right now, use the SIM's **Network sessions**, which list each session as it was recorded.

## Related [#related]

- [Check a SIM's usage and sessions](/sims/check-a-sims-usage-and-sessions)
- [Analyse usage and costs](/automate/analyse-usage-and-costs)
- [How your monthly invoice is built](/learn/how-your-monthly-invoice-is-built)