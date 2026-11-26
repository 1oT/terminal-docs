# Change a SIM’s data package (/data-packages/change-a-sims-data-package)

Move SIMs to another of your company's data packages, for example to a package with more included data. To get a new data package, contact your account manager.

## Before you start [#before-you-start]

- You're a **Company administrator**. 
- The new data package must use the same telecom as the SIMs' current one. Terminal lists only the packages you can move to. 

## Move SIMs to another data package [#move-sims-to-another-data-package]

1. Go to **Pricing** > **Data packages**.
2. Select **Move SIMs between packages**. To move SIMs into one package, you can instead open that package's menu and select **Move SIMs here**.
3. Under **Select new data package**, choose the data package to move the SIMs to.
4. Under **Add SIMs to data package**, choose how to pick the SIMs:
   - **File upload:** upload a file with the SIMs' ICCIDs or EIDs. Select **Download template file** to get the right format.
   - **SIM:** pick the SIMs from the list.
5. Under **Final confirmation**, check the summary. It shows how many SIMs move to which package, the package's prices and fees, and under **Change becoming effective**, when the move happens.
6. To move the SIMs in a later month, choose it under **Delay moving of the SIMs**.
7. Select **Move SIMs to new data package**.

## When the change takes effect [#when-the-change-takes-effect]

The **Final confirmation** step tells you which SIMs move right away and which move next month. Most moves take effect straight away. These wait until the start of next month, your next billing cycle:

- moving SIMs from a larger MB commitment package to a smaller one
- moving SIMs from an MB commitment package to a Pay-As-You-Go package

You can see each move in the Event log. A move that waits for next month shows as scheduled. See [Check who changed what in the Event log](/account/check-who-changed-what-in-the-event-log).

## Move SIMs automatically [#move-sims-automatically]

To move SIMs on a date, for example at the end of each month, create a workflow with a **Date based** trigger and the **Change data package** action. See [Create a workflow](/automate/create-a-workflow).

## Related [#related]

- [View your Data Packages and prices](/data-packages/view-your-data-packages-and-prices)
- [Data package types](/data-packages/data-package-types)
- [How data packages, pools and limits fit together](/learn/how-data-packages-pools-and-limits-fit-together)
- [Create a workflow](/automate/create-a-workflow)