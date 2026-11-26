# How data packages, pools and limits fit together (/learn/how-data-packages-pools-and-limits-fit-together)

Three things decide how much data a SIM uses and what you pay for it: its data package, the pool it may share with other SIMs, and its own data limit. The data package sets the price. A pool shares included data between SIMs. A data limit caps one SIM, whatever its package allows.

## The data package sets the price [#the-data-package-sets-the-price]

Every SIM belongs to one data package. The package decides the monthly fee for each SIM status, the price of data and SMS in each country, and which countries and networks the SIM can use. Your account manager sets up your packages. You choose which SIMs go on which package.

The package type decides how data is charged. Some charge for every MB, some include a set amount per SIM, and some commit you to a monthly amount in return for a lower price. See [Data package types](/data-packages/data-package-types).

## A pool shares data between SIMs [#a-pool-shares-data-between-sims]

On a pooled package, the data included for each SIM goes into one shared pool. A device that uses little leaves room for one that uses a lot. You pay extra only when the whole pool runs out, not when one SIM goes over its share.

The pool's size follows the number of SIMs on the package. Terminal shows how much of the pool you've used, and how many days are left in the month, under **Pooled packages consumption** on the **Data packages** page. 

## A data limit protects you from one SIM running away [#a-data-limit-protects-you-from-one-sim-running-away]

A data limit is a cap you set on one SIM for each month. It doesn't change the price. It stops the SIM before a fault, such as a device stuck in an update loop, runs up a large bill. When the SIM reaches its limit, Terminal puts it Offline until the next month. See [Set data and SMS limits](/sims/set-data-and-sms-limits).

A limit works the same on every package type. On a pooled package, a limit stops one SIM from using up the pool that other SIMs depend on.

## How they work together [#how-they-work-together]

Think of it from one SIM's point of view. Each session, Terminal checks the SIM's data limit first: if the SIM is at its limit, it can't use data. If it can, the data counts towards the pool or the package's allowance. Anything above what the package includes is charged at the package's price for that country.

<Diagram name="data-check-per-session" alt="Flow chart: check the data limit, count the data against the pool or allowance, then charge only what is above it" />

## Related [#related]

- [Data package types](/data-packages/data-package-types)
- [Set data and SMS limits](/sims/set-data-and-sms-limits)
- [Change a SIM's data package](/data-packages/change-a-sims-data-package)
- [How your monthly invoice is built](/learn/how-your-monthly-invoice-is-built)