# How SIM location is estimated (/learn/how-sim-location-is-estimated)

Terminal doesn't know where a device is. It knows which cell tower the SIM last used, and estimates the SIM's location from where that tower is. So the location is an area, not a point.

## Where the location comes from [#where-the-location-comes-from]

Each time the SIM uses the network, the network records which cell tower it went through. Terminal looks that tower up in a database of cell locations and shows the result on the SIM's **Connection** tab, under **Approximate location of SIM**. You need the Diagnostics app to see it. 

Terminal doesn't use GPS. If your device has GPS, your own systems will know its location far better.

## How accurate it is [#how-accurate-it-is]

The location is as good as the cell is small. In a city, cells are small and the estimate can be within a few hundred metres. In the countryside, one tower can cover several kilometres. 

The location is also only as recent as the SIM's last session. A device that moved since then still shows where it was.

## When there's no location [#when-theres-no-location]

Terminal can't estimate a location if the SIM hasn't used the network recently, if the network didn't report the cell, or if the cell isn't in the database. See [Find out why a SIM shows no location](/troubleshooting/find-out-why-a-sim-shows-no-location).

## Why one SIM at a time [#why-one-sim-at-a-time]

Terminal shows location on each SIM's page, and through the API's diagnostics request. It doesn't export the locations of many SIMs at once. 

## Related [#related]

- [See which device a SIM is in and where it is](/sims/see-which-device-a-sim-is-in-and-where-it-is)
- [Find out why a SIM shows no location](/troubleshooting/find-out-why-a-sim-shows-no-location)
- [SIM details page](/sims/sim-details-page)