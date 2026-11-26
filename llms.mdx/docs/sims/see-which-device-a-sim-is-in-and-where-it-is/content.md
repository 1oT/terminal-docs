# See which device a SIM is in and where it is (/sims/see-which-device-a-sim-is-in-and-where-it-is)

See which device a SIM is in, by its IMEI and cellular module, and roughly where the SIM is.

## Before you start [#before-you-start]

- To see the location, your company needs the Diagnostics app. Without it, Terminal shows **Subscribe to Diagnostics app** instead of the map. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).

## See the device [#see-the-device]

1. Go to **SIMs** and select the SIM's ICCID.
2. On the **Connection** tab, under **Recent connection**, check **IMEI** and **Cellular module**.

![The Recent connection panel on a SIM's Connection tab, with the IMEI and Cellular module](/images/sims/see-which-device-a-sim-is-in-and-where-it-is-connection.webp)

The network reports the IMEI when the SIM connects. If you moved the SIM to another device, the new IMEI shows as soon as Terminal receives the record of its next connection from the network. Terminal finds the **Cellular module** from the IMEI.

To find a SIM by its device, search the SIMs list by **IMEI**. See [Find and filter SIMs](/sims/find-and-filter-sims).

## See where the SIM is [#see-where-the-sim-is]

1. Go to **SIMs** and select the SIM's ICCID.
2. On the **Connection** tab, check **Approximate location of SIM**.

Terminal estimates the location from the cell tower the SIM last used, not from GPS. It can be off by hundreds of metres or more. See [How SIM location is estimated](/learn/how-sim-location-is-estimated). 

You can see location one SIM at a time. Terminal can't export the locations of many SIMs.

![The map on a SIM's Connection tab, with Approximate location of SIM](/images/sims/see-which-device-a-sim-is-in-and-where-it-is-location.webp)

## If the SIM shows no location [#if-the-sim-shows-no-location]

See [Find out why a SIM shows no location](/troubleshooting/find-out-why-a-sim-shows-no-location).

## Keep the SIM in its device [#keep-the-sim-in-its-device]

To stop the SIM working in any other device, set an IMEI lock on the **SIM configuration** tab. The lock keeps the IMEI the SIM has when you turn it on. If the SIM then connects in a device with a different IMEI, Terminal puts it Offline. Check that the SIM is in the right device before you turn the lock on.

## Related [#related]

- [SIM details page](/sims/sim-details-page)
- [How SIM location is estimated](/learn/how-sim-location-is-estimated)
- [Find out why a SIM shows no location](/troubleshooting/find-out-why-a-sim-shows-no-location)
- [Fix a SIM that won't connect](/troubleshooting/fix-a-sim-that-wont-connect)