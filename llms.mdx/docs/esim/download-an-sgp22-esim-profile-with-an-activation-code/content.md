# Download an SGP.22 eSIM profile with an activation code (/esim/download-an-sgp22-esim-profile-with-an-activation-code)

Get the activation code of an SGP.22 eSIM profile and use it to install the profile on a device. SGP.22 is the eSIM standard used in phones, tablets and other consumer devices. The device downloads the profile itself when it scans or receives the code.

Terminal shows activation codes only in Terminal. 1oT doesn't send them by email.

## Before you start [#before-you-start]

- The SIM's status is **Live** before the device uses the code. 

## Find the activation code [#find-the-activation-code]

Use whichever is easiest:

- **SIMs list:** go to **SIMs** and find the **Activation code** column. Select a code to copy it.
- **SIM details page:** go to **SIMs**, select the SIM's ICCID and find the activation code. 
- **Export:** export SIMs from the SIMs list. The file includes the activation code.
- **API:** the `/get_sim` request returns the activation code.

## Install the profile on the device [#install-the-profile-on-the-device]

Enter the activation code on the device, or turn it into a QR code and scan it, following the device maker's steps. The device downloads the eSIM profile and connects.

## If you deleted the profile and need it again [#if-you-deleted-the-profile-and-need-it-again]

If the profile was deleted from the device, order a new SGP.22 eSIM profile. See [Order new SIMs](/billing/order-new-sims). 1oT creates a new activation code and adds the order to your company. The new code then shows in Terminal like any other. 

## Related [#related]

- [eSIM types: M2M, Consumer and IoT](/esim/esim-types-m2m-consumer-and-iot)
- [Find and filter SIMs](/sims/find-and-filter-sims)
- [SIM details page](/sims/sim-details-page)
- [Make your first API call](/api/make-your-first-api-call)