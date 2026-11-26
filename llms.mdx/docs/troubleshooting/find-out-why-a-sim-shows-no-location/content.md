# Find out why a SIM shows no location (/troubleshooting/find-out-why-a-sim-shows-no-location)

A SIM shows no location when Terminal has no recent cell tower to place it by. Check these in order.

## Check that you have the Diagnostics app [#check-that-you-have-the-diagnostics-app]

Without the Diagnostics app, the SIM's **Connection** tab shows **Subscribe to Diagnostics app** instead of a map. See [Turn on an app in the App Store](/automate/turn-on-an-app-in-the-app-store).

## Check that the SIM has connected recently [#check-that-the-sim-has-connected-recently]

Terminal places the SIM by the cell tower of its latest network session. If the SIM hasn't connected, there's nothing to place it by.

1. Go to **SIMs** and select the SIM's ICCID.
2. On the **Connection** tab, check **Recent connection**.

If the SIM hasn't connected, see [Fix a SIM that won't connect](/troubleshooting/fix-a-sim-that-wont-connect).

## If the SIM is connected but still shows no location [#if-the-sim-is-connected-but-still-shows-no-location]

Some networks don't report which cell tower a SIM uses, and some cell towers aren't in the location database Terminal uses. In both cases, Terminal can't estimate a location. You can't change this from Terminal. 

For how location works, see [How SIM location is estimated](/learn/how-sim-location-is-estimated).

## Related [#related]

- [See which device a SIM is in and where it is](/sims/see-which-device-a-sim-is-in-and-where-it-is)
- [How SIM location is estimated](/learn/how-sim-location-is-estimated)
- [SIM details page](/sims/sim-details-page)