# eSIM types: M2M, Consumer and IoT (/esim/esim-types-m2m-consumer-and-iot)

There are three eSIM standards, and 1oT offers all three. They differ in who starts a change of eSIM profile and how it reaches the device. M2M (SGP.02) eSIMs are managed from Terminal. Consumer (SGP.22) eSIMs install profiles with an activation code on the device. IoT (SGP.32) eSIMs are managed from Terminal, and the device picks up changes when it checks in.

| Type | Standard | How a new eSIM profile reaches it |
|---|---|---|
| M2M | SGP.02 | Terminal sends the change to the eSIM. |
| Consumer | SGP.22 | The device downloads it with an activation code. |
| IoT | SGP.32 | The eSIM picks it up when it next checks for changes. |

To check which type a SIM is, go to **SIMs**, select its ICCID and find **SIM type** under **SIM info**.

## M2M eSIMs (SGP.02) [#m2m-esims-sgp02]

The oldest standard, built for machines with no screen or user. Terminal sends each change to the eSIM over the network, and the eSIM carries it out. The device needs an active data connection and Bearer Independent Protocol (BIP) support for this. Each M2M eSIM comes with a Default Telecom profile that stays on it for good, so the device can always connect.

M2M eSIMs suit devices you've already deployed in large numbers and manage only from Terminal.

## Consumer eSIMs (SGP.22) [#consumer-esims-sgp22]

The standard used in phones and tablets. The device downloads a profile itself when it gets an activation code, for example from a QR code. Terminal gives you the activation code for each profile. It can't push a change to the device on its own. See [Download an SGP.22 eSIM profile with an activation code](/esim/download-an-sgp22-esim-profile-with-an-activation-code).

Consumer eSIMs suit devices with a screen or an app that can take an activation code.

## IoT eSIMs (SGP.32) [#iot-esims-sgp32]

The newest standard, made for IoT devices. Like M2M, you manage profiles from Terminal, without touching the device. Unlike M2M, the eSIM checks in at regular times, every hour by default, and picks up any change waiting for it. You set how often in Terminal. It checks only while the device is connected. IoT eSIMs don't need BIP or SMS. See [How SGP.32 eSIMs work](/esim/how-sgp32-esims-work).

IoT eSIMs suit new device designs.

## Why you can't mix them [#why-you-cant-mix-them]

Because each type gets changes in a different way, Terminal can't run one eSIM transaction on M2M and IoT eSIMs together. Select one type at a time.

## Related [#related]

- [How eSIM transactions work](/esim/how-esim-transactions-work)
- [Enable an eSIM profile](/esim/enable-an-esim-profile)
- [How SGP.32 eSIMs work](/esim/how-sgp32-esims-work)