# SIM details page (/sims/sim-details-page)

The SIM details page shows everything Terminal knows about one SIM. To open it, go to **SIMs** and select the SIM's ICCID.

## Header [#header]

| Field or button | What it shows or does |
|---|---|
| **SIM status** | The SIM's current status. See [SIM statuses](/sims/sim-statuses). |
| **ICCID** | The SIM's unique number, printed on the SIM. |
| **SIM name** | A name you give the SIM. Select it to edit. |
| **Reset SIM** | Resets the SIM's connection. See [Reset a SIM](/sims/reset-a-sim). |
| **Send SMS** | Sends an SMS to the device. See [Send an SMS to a SIM](/sims/send-an-sms-to-a-sim). |

## Connection tab [#connection-tab]

### Recent connection [#recent-connection]

| Field | What it shows |
|---|---|
| **Last network activity** | When the SIM last talked to a network. |
| **Last country** | The country of the last network the SIM used. |
| **Last network** | The network the SIM last used. |
| **Radio Access Technology** | The technology of the last connection: 2G, 3G, 3G+, 4G, 5G, NB-IoT or Cat-M1. |
| **IMEI** | The device the SIM was last in, as reported by the network. |
| **Last data session** | When the last data session started. |
| **Session duration** | How long the last data session lasted, or **Ongoing session**. |
| **Data usage this session** | Data used in the last data session. |
| **Cellular module** | The device's cellular module. Terminal looks it up from the IMEI. |
| **Approximate location of SIM** | A map of where the SIM roughly is. Needs the Diagnostics app. See [See which device a SIM is in and where it is](/sims/see-which-device-a-sim-is-in-and-where-it-is). |

Select **Refresh for latest update** to load the newest values.

### Subscription info [#subscription-info]

| Field | What it shows |
|---|---|
| **MSISDN** | The SIM's phone number. |
| **IMSI** | The number the network uses to identify the SIM. |
| **APN** | The access point name the device uses for data. |
| **Group** | The group the SIM belongs to. |
| **Labels** | The labels on the SIM. See [Label SIMs](/sims/label-sims). |

### SIM info [#sim-info]

| Field | What it shows |
|---|---|
| **EID** | The eSIM's unique number. Only eSIMs have one. |
| **SIM type** | For example UICC or eUICC.  |
| **Form factor** | The SIM's physical size, for example MFF2 or 2FF. |
| **Chipset** | The chip the SIM uses. |
| **Product** | The 1oT SIM product. |
| **Manufacturer** | Who made the SIM. |
| **Download SIM data sheet** | Downloads the SIM's technical data sheet. |

### Custom info [#custom-info]

Your own fields for this SIM, as a **Column name** and **Value** table. See [Add custom fields to SIMs](/sims/add-custom-fields-to-sims).

## Usage inspection tab [#usage-inspection-tab]

| Part | What it shows |
|---|---|
| **Network sessions** | Totals and a daily chart for the period you choose, and the **Session log** of each data session and SMS. |
| **SIM events** | Each change to the SIM, with its **Time**, **Description** and **Author**. |

See [Check a SIM's usage and sessions](/sims/check-a-sims-usage-and-sessions).

## Data package & eSIM tab [#data-package--esim-tab]

| Field | What it shows |
|---|---|
| **Active data package** | The data package the SIM uses now. |
| **Active eSIM profile** | The eSIM profile the SIM uses now. |
| **APN** | The APN of the active eSIM profile. |
| **eSIM profiles** | Each eSIM profile on the SIM, with its **Profile name**, **ICCID**, **Linked data package** and **Profile type**, for example **Bootstrap profile** or **Active profile**. |
| **Change eSIM profile** | Starts an eSIM transaction. See [Enable an eSIM profile](/esim/enable-an-esim-profile). |

For a SIM that isn't an eSIM, the tab is called **Data package** and shows only the data package.

## SIM configuration tab [#sim-configuration-tab]

| Section | What it does |
|---|---|
| **Usage limits** | Sets the monthly data limit (**Set monthly data usage limit**, in MB) and SMS limit (**Set monthly SMS limit**). See [Set data and SMS limits](/sims/set-data-and-sms-limits). |
| **IMEI lock** | **Set IMEI lock** ties the SIM to its device. If the SIM is put in a device with a different IMEI, Terminal puts it Offline. |
| **Danger zone** | **Close SIM** closes the SIM for good. See [Close a SIM](/sims/close-a-sim). |

## Related [#related]

- [Check a SIM's usage and sessions](/sims/check-a-sims-usage-and-sessions)
- [Change a SIM's status](/sims/change-a-sims-status)
- [SIM statuses](/sims/sim-statuses)
- [Find and filter SIMs](/sims/find-and-filter-sims)