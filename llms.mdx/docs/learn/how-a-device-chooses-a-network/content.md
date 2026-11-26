# How a device chooses a network (/learn/how-a-device-chooses-a-network)

Your device chooses the network, not Terminal. It looks for the networks it can hear, checks which ones its SIM is allowed to use, and connects to the best one. The SIM's data package decides which networks are allowed.

## A 1oT SIM roams everywhere [#a-1ot-sim-roams-everywhere]

A 1oT SIM isn't tied to one home network. It roams on partner networks in each country, so it can usually choose between several networks. That's why devices need data roaming turned on.

## What the device looks at [#what-the-device-looks-at]

When the device switches on, or loses its connection, it scans for networks. It then rules out networks the SIM isn't allowed to use, and networks that turned it away before. From the rest, it usually prefers the network listed first on the SIM, then the strongest signal and the best technology its module supports, for example 4G over 2G.

Which networks are allowed depends on the SIM's data package and its Coverage Plan. See [Check which networks a data package covers](/data-packages/check-which-networks-a-data-package-covers).

## Why a device switches networks [#why-a-device-switches-networks]

A device switches when its signal gets weak, when it moves, or when a network rejects it. Switching is normal. Switching many times a day isn't: it often means weak coverage at the device's location, or a network that keeps turning the device away. Intelligent Connectivity flags this with its **Jumping between different networks** rule. See [Spot unusual SIM behaviour](/automate/spot-unusual-sim-behaviour).

## Choosing a network yourself [#choosing-a-network-yourself]

Most devices let you set network selection to manual and pick a network. This keeps the device on one network, but if that network fails, the device doesn't move to another. For most fleets, automatic selection is safer.

## Related [#related]

- [Network technologies and coverage](/learn/network-technologies-and-coverage)
- [Device settings for 1oT SIMs](/get-started/device-settings-for-1ot-sims)
- [Fix a SIM that won't connect](/troubleshooting/fix-a-sim-that-wont-connect)