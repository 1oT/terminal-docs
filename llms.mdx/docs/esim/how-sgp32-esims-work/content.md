# How SGP.32 eSIMs work (/esim/how-sgp32-esims-work)

How does a change you make in Terminal reach an SGP.32 eSIM? Terminal doesn't push it to the device. The change waits until the eSIM checks for it.

For the parts of the standard behind this, read [SGP.32 explained: IoT eSIM architecture and how it works](https://www.1ot.com/blog/sgp32-explained-iot-esim-architecture) on the 1oT blog.

## The eSIM asks for changes [#the-esim-asks-for-changes]

SGP.32 is the eSIM standard made for Internet of Things (IoT) devices, which often have no screen or user. When you download, enable or delete an eSIM profile, the change waits on 1oT's eSIM platform. When the eSIM's timer runs out, the eSIM asks whether anything is waiting. It then carries out the change and reports the result.

This timer is the polling interval. It's 1 hour unless it was changed. Until the eSIM collects a change, the transaction shows **Pending**.

## Why the device has to be connected [#why-the-device-has-to-be-connected]

The eSIM can only ask while the device is connected. A device that's off, out of coverage or without a data connection gets nothing until it's connected again. A device that sleeps for long periods gets changes later than the polling interval suggests.

A shorter interval brings changes sooner but uses more data. Pick it by how quickly you need a change to arrive.

## If the new eSIM profile can't connect [#if-the-new-esim-profile-cant-connect]

Enabling an eSIM profile changes how the device connects. If the eSIM can't connect on the new one, it switches back to the one it used before, after about 9 minutes. The device isn't left without a connection because of one bad switch.

## How this differs from SGP.02 [#how-this-differs-from-sgp02]

With an SGP.02 (M2M) eSIM, 1oT's platform sends the change to the eSIM straight away, and the device needs Bearer Independent Protocol (BIP) for it. SGP.32 eSIMs don't need BIP or SMS. The steps you take in Terminal to download, enable or delete an eSIM profile are the same for both.

## Related [#related]

- [Set the polling interval on SGP.32 eSIMs](/esim/set-the-polling-interval-on-sgp32-esims)
- [Device requirements for SGP.32 eSIMs](/esim/device-requirements-for-sgp32-esims)
- [Enable an eSIM profile](/esim/enable-an-esim-profile)
- [How eSIM transactions work](/esim/how-esim-transactions-work)