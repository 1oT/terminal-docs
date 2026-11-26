# Device requirements for SGP.32 eSIMs (/esim/device-requirements-for-sgp32-esims)

This page lists what has to be in place for an SGP.32 (IoT) eSIM to pick up changes from Terminal. To check which kind of eSIM you have, go to **SIMs**, select the SIM's ICCID and find **SIM type** under **SIM info**.

## The device and its cellular module [#the-device-and-its-cellular-module]

| Requirement | What it means |
|---|---|
| SIM Application Toolkit | The module supports the SIM Toolkit commands `REFRESH`, `TERMINAL PROFILE` and `SET UP EVENT LIST`, and timer management. The eSIM uses a timer to know when to check for changes. |
| APN | The device uses `terminal.apn`. |
| Data connection | The device is connected when the eSIM checks for changes, and stays connected until the change is done. |
| Module support | Not every cellular module works with SGP.32 eSIMs. Test yours before you rely on it. |

SGP.32 eSIMs don't need Bearer Independent Protocol (BIP) or SMS.

For the standard behind these requirements, read [SGP.32 explained: IoT eSIM architecture and how it works](https://www.1ot.com/blog/sgp32-explained-iot-esim-architecture) on the 1oT blog.

## The SIM and your company [#the-sim-and-your-company]

| Requirement | What it means |
|---|---|
| SIM status | The SIM is **Live**. |
| eSIM Compatibility Test | Your company has passed the test. See [Test that your device supports eSIM transactions](/esim/test-that-your-device-supports-esim-transactions). |
| One kind of eSIM at a time | One transaction can't include both SGP.02 and SGP.32 eSIMs. |

## Related [#related]

- [Test that your device supports eSIM transactions](/esim/test-that-your-device-supports-esim-transactions)
- [Set the polling interval on SGP.32 eSIMs](/esim/set-the-polling-interval-on-sgp32-esims)
- [Fix an SGP.32 eSIM that doesn't pick up changes](/troubleshooting/fix-an-sgp32-esim-that-doesnt-pick-up-changes)
- [How SGP.32 eSIMs work](/esim/how-sgp32-esims-work)