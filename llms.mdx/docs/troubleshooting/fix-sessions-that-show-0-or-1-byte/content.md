# Fix sessions that show 0 or 1 byte (/troubleshooting/fix-sessions-that-show-0-or-1-byte)

A session that shows 0 or 1 byte means the device opened a data connection but sent almost nothing through it. Usually the device can reach the network but can't reach the internet, so it keeps reconnecting. Check the device settings first.

## Find the sessions [#find-the-sessions]

1. Go to **SIMs** and select the SIM's ICCID.
2. Open the **Usage inspection** tab, then **Network sessions**.
3. Look for **Data session** rows with 0 B or 1 B of data, and note how often they repeat.

Intelligent Connectivity can find these SIMs for you with its **0-byte sessions** rule. See [Spot unusual SIM behaviour](/automate/spot-unusual-sim-behaviour).

## Check the device [#check-the-device]

1. Check that the device uses the APN shown on the SIM's **Data package & eSIM** tab, with no username or password.
2. Check that data roaming is on.
3. Check that the device's own software is sending data, for example that its server address and firewall rules are right.
4. Check that the SIM hasn't reached its data limit. A SIM at its limit can connect but can't send data. 

## Reset the SIM [#reset-the-sim]

If the settings are right, reset the SIM. This makes the device register on the network again. See [Reset a SIM](/sims/reset-a-sim).

## If it keeps happening [#if-it-keeps-happening]

Contact 1oT support with the ICCID and the times of a few 0-byte sessions. See [Contact support](/get-started/contact-support).

## Related [#related]

- [Check a SIM's usage and sessions](/sims/check-a-sims-usage-and-sessions)
- [Fix a SIM that won't connect](/troubleshooting/fix-a-sim-that-wont-connect)
- [Device settings for 1oT SIMs](/get-started/device-settings-for-1ot-sims)
- [Why usage numbers differ between screens](/learn/why-usage-numbers-differ-between-screens)