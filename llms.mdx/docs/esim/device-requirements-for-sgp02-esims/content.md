# Device requirements for SGP.02 eSIMs (/esim/device-requirements-for-sgp02-esims)

This page lists what has to be in place for an eSIM transaction on an SGP.02 (M2M) eSIM to work. To check which kind of eSIM you have, go to **SIMs**, select the SIM's ICCID and find **SIM type** under **SIM info**. SGP.02 eSIMs show **SGP02**.

## The device and its cellular module [#the-device-and-its-cellular-module]

| Requirement | What it means |
|---|---|
| Bearer Independent Protocol (BIP) | The module supports BIP, and BIP is turned on. The eSIM uses it to reach 1oT's eSIM platform over the data connection. |
| SIM Application Toolkit | The module supports SIM Toolkit commands, which let the eSIM ask the device to do things. |
| SMS | The device can receive and send SMS. |
| APN | The device uses `terminal.apn`. |
| Data connection | The device is on and has an active data connection until the transaction ends. |

## The SIM and your company [#the-sim-and-your-company]

| Requirement | What it means |
|---|---|
| SIM status | The SIM is **Live**. |
| eSIM Compatibility Test | Your company has passed the test. See [Test that your device supports eSIM transactions](/esim/test-that-your-device-supports-esim-transactions). |
| One kind of eSIM at a time | One transaction can't include both SGP.02 and SGP.32 eSIMs. |

## Related [#related]

- [Test that your device supports eSIM transactions](/esim/test-that-your-device-supports-esim-transactions)
- [Enable an eSIM profile](/esim/enable-an-esim-profile)
- [Device requirements for SGP.32 eSIMs](/esim/device-requirements-for-sgp32-esims)
- [How eSIM transactions work](/esim/how-esim-transactions-work)