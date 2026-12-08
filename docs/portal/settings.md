# Settings

Settings configures the buses, anomaly detection, storage, and the license.
Open it from **Settings** in the portal sidebar. The page has these tabs:

- **Buses**: one entry per bus, with its bus settings, DBC file, J1939
  Mode, Boot Autostart, baseline, and known CAN IDs.
- **Detection**: anomaly thresholds for all buses.
- **Device**: storage, retention, the license, and the setup wizard.
- **Wi-Fi**: the Wi-Fi network and the hotspot. Only on the
  [Kvaser Edge](../getting-started/kvaser-edge.md).

## Buses

A bus is one recorded channel, with its own name, settings, DBC file, and
stored data. Edge Insights records from all buses at the same time.

The Buses tab lists each bus. Each entry shows the bus name, the channel,
and the state: **Recording**, **Starting**, **Failed**, or **Stopped**.
Select an entry to open its settings.

Each bus starts, stops, and resets on its own. A bus that fails or stops
does not affect the other buses.

- **Bring up** on an entry starts recording on that bus. When the entry is
  open, it saves your changes first. The button is disabled when no
  nominal bitrate is set, when the channel of the bus is not connected, or
  when there is no active license. A device that joins a bus at the wrong bitrate
  disturbs the other devices on it, so Edge Insights never brings the bus
  up on a guessed rate.
- **Bring down** on an entry stops recording on that bus. Data recorded just
  before bring-down is still processed in the background, so dashboards may
  keep updating for a short time.

With more than one bus, two buttons appear above the list:

- **Bring up all** starts every bus that is down, with its saved settings.
  It does not save unsaved changes. It skips a bus whose channel is not
  connected.
- **Bring down all** stops every bus.

![Buses tab](../images/portal/settings/buses.png)

### Add a bus

Select **Add bus** below the list to record another channel. The dialog
lists the channels that have no bus yet. Select **Refresh** to scan for
channels again, e.g. after you connect an adapter or install the Kvaser
drivers or CANlib. On Linux, the list shows SocketCAN interfaces and, when
Kvaser CANlib is installed, Kvaser channels.

Select a channel and enter a **Bus name**. The dialog suggests a name from
the channel, e.g. `can0`, or `Leaf v3 · Ch 0` for a Kvaser channel. Names
must be unique, and can have at most 64 characters. Select **Add bus**. The
new entry opens, so you can set its bus settings and bring it up.

![Add bus dialog](../images/portal/settings/add-bus.png){ width="500" }

### Read-only while a bus is recording

While a bus is recording, its bus settings, DBC file, J1939 Mode, baseline, and
known CAN IDs are read-only. To change them, select **Bring down** first.
These stay editable while the bus is recording: the name, **Boot Autostart**,
and **Stop learning**. The settings of the other buses, the Detection tab,
and the Device tab also stay editable.

![Bus entry while the bus is recording](../images/portal/settings/bus-read-only.png)

### Saving changes

When you change a setting, a bar at the bottom of the page shows
**Unsaved changes**. Select **Save** to apply the changes, or **Discard** to
undo them. A change to the bus settings applies the next time you bring the
bus up.

You edit one bus at a time. When you open another entry, the unsaved
changes of the previous bus are discarded.

### Missing channel

If the channel of a bus is not connected, recording stops on that bus only.
The other buses keep recording. The open entry shows a warning, and
**Bring up** is disabled until the channel is connected. Connect the
channel, then select **Bring up**. On Linux, recording also starts again on
its own if the channel is back within about 30 seconds.

![Channel not connected](../images/portal/settings/interface-missing.png)

### Kvaser channel open in another application

If another application, such as Kvaser CanKing, has the Kvaser channel of a
bus open, the open entry shows a warning, and the settings stay editable.
Edge Insights can share the channel. While the other application holds it,
**Bring up** can fail, or the bus settings saved here may not apply. See
[Sharing the CAN bus with other tools](../troubleshooting/index.md#sharing-the-can-bus-with-other-tools).

### Analysis falls behind

When analysis of a bus falls behind its recording, the bus shows a warning.
Recording does not stop. Home shows **Analysis behind** in the row of the
bus, and the open entry in Settings shows the warning. When analysis of a
bus stops on an error, the bus shows **Analysis stopped**. The Logs page
shows the reason.

## Bus settings

Each bus entry holds the settings of that bus.

### Name and channel

**Name** is the name of the bus. The portal shows it wherever it refers to
the bus, and export file names start with it. Change it here, then select
**Save**. You can change the name while the bus is recording. **Channel** shows
the channel the bus records from.

### Bit timing

Set the **Nominal bitrate** and, for CAN FD, the **FD data bitrate**.

**Sample point** and **FD sample point** stay disabled until their bitrate
is set. A sample point is part of the bit timing, so it has no effect
without a bitrate. **Auto** lets the driver choose.

**Silent mode** makes the channel receive only. It transmits nothing on
the bus, not even acknowledgments (ACKs). Some CAN interfaces, such as
virtual ones, do not support silent mode. For these interfaces the check box
is off and dimmed, and a hint below it says why.

/// note
SocketCAN virtual interfaces have no physical bus parameters to set, so the
settings are dimmed. The bus can still be brought up. The bitrate is used
only to detect congestion.
///

![Bus settings while the bus is down](../images/portal/settings/bus.png)

### Decoding

Each bus has its own DBC file. **DBC File** shows the DBC file in use and
how many messages it defines. Select **Upload new** or drop a DBC file on
the row to replace it. Select **Remove** to decode nothing. With no DBC
file, drop a file on the row or select **browse**. A DBC file decodes raw
CAN frames into named signals. An upload or removal applies at once,
without **Save**.

If you upload a file with the same name as a DBC file that other buses use,
the portal asks you to confirm. Replacing the file decodes the stored
frames of those buses again.

Signals wider than 64 bits are skipped when the file loads. These describe
payloads that are reassembled from several frames, which Edge Insights does
not currently support. The rest of the file loads normally.

**J1939 Mode** is set per bus. It matches frames by PGN (Parameter Group
Number) instead of exact CAN ID. Turn it on for a J1939 bus. NMEA 2000 uses the same PGN
addressing, so turn it on for NMEA 2000 buses too. NMEA 2000 signals sent as
Fast Packet span several frames and are not decoded.

A J1939 frame carries the address of the sending device in the lowest byte
of the CAN ID, so the same message arrives with a different CAN ID from
every device that sends it. Matching by PGN ignores that address, so one
entry covers every sender of the message, including devices that appear on
the bus later.

A DBC file can declare the same PGN more than once, with a different source
address in each CAN ID, e.g. for a left and a right joystick module. Each
frame then decodes as the message of its own source address. A frame from a
source address that the DBC file does not declare for that PGN decodes as
the message declared with source address 0xFE. If the DBC file declares no
such message, the frame decodes as the last message declared for that PGN.

The setting applies to the whole pipeline, not only to decoding. It
controls how DBC messages are matched, and how the known IDs list and the
learned baseline are keyed. A DBC file is not required. With no DBC file
loaded, J1939 Mode still keys foreign-traffic detection by PGN.

For a J1939 database, turn on J1939 Mode. A J1939 database defines its
messages per PGN, so with the mode off, decoding does not work as intended.

J1939 Mode applies when you select **Save**. The stored frames of the bus
are then decoded again, which takes a few seconds.

#### Switching J1939 Mode

The same number means different things in the two modes, so known IDs
cannot be carried across. If the known IDs list of the bus is not empty,
switching J1939 Mode asks for confirmation first. The confirmation states which
configured and learned entries are cleared.

Select **Switch mode** to clear them, then select **Save**. Entries that you
add after the switch are kept. Select **Cancel** to leave the mode and the
list unchanged.

![Confirmation before switching J1939 Mode](../images/portal/settings/j1939-switch-confirm.png)

### Boot Autostart

**Boot Autostart** brings the bus up when Edge Insights starts. Each bus
has its own setting. When it is off, the bus stays down until you select
**Bring up**. The setting applies when you select **Save**, and you can
change it while the bus is recording.

This option appears only on installs that are set up to start at boot,
which is a choice made when Edge Insights is installed. On a desktop
install, Edge Insights runs while the application is open, so the option is
hidden. See
[Starting at boot](../getting-started/installation-embedded.md#starting-at-boot).

![Boot Autostart](../images/portal/settings/boot-autostart.png)

### Baseline

Each bus learns its own baseline. Baseline learning establishes what
normal bus traffic looks like, so later traffic can be compared against
it. The learn phase records the timing of
each CAN ID and the IDs that are present. When it ends, Edge Insights
freezes the baseline and detects anomalies against it.

- **Baseline Learning**: turn learning on or off. Off switches anomaly
  detection to direct mode and keeps the learned baseline. On detects
  against that baseline again, or starts learning when there is none.
- **Learn duration**: how long the learn phase runs, from 1 to 60 minutes.
  Changing it restarts learning.
- **Stop learning**: ends the learn phase early and freezes the baseline
  from what was learned so far. While learning runs, select **Stop
  learning** before you turn baseline learning off. Stop learning works
  while the bus is recording.
- **Restart baseline learning**: discards the current baseline and starts
  over.

The badge next to the title shows the phase, and how much of the learn
phase remains.

Learning counts only recorded time. While the bus is down, the learn phase
waits. Learning ends on its own when the bus goes quiet after the
learn duration. A log imported with its original timestamps that is
shorter than the learn duration is learned in full when the import ends.

![Baseline while learning](../images/portal/settings/baseline-learning.png)

### Known CAN IDs and Known PGNs

Each bus has its own list. CAN IDs that are not in the DBC file of the bus,
not learned into its baseline, and not in this list are flagged as foreign
traffic. Add an ID to stop it being
flagged.

Below the input, the list shows three groups:

- **Learned**: IDs learned into the baseline. Removing one drops it from the
  allowlist until baseline learning restarts.
- **Manual**: IDs you added.
- **From DBC**: how many messages the DBC file defines. These IDs are known
  automatically.

The title follows J1939 Mode:

| J1939 Mode | Title | Entries are | Largest value |
| ---------- | ----- | ----------- | ------------- |
| Off | Known CAN IDs | exact CAN IDs | `0x1FFFFFFF` |
| On | Known PGNs | PGNs | `0x3FFFF` |

Values outside the range for the active mode are rejected when you add
them. With J1939 Mode on, a parameter group is listed once and covers every
device that sends it. With the mode off, each device needs its own entry,
because each one sends the message with a different CAN ID.

![Known CAN IDs](../images/portal/settings/known-ids.png)

![Known PGNs](../images/portal/settings/known-pgns.png)

### Delete data

The **Delete data** card holds two actions for this bus only. Both delete
recorded data permanently and cannot be undone. Both are disabled while
the bus is recording. Select **Bring down** first.

- **Clear bus data** deletes the recorded frames, decoded signals, and
  analysis results of the bus, including its baseline. The bus and its
  settings stay. Select **Yes, clear data** to confirm.
- **Remove bus** removes the bus and deletes its recorded frames, decoded
  signals, and analysis results. Select **Yes, remove** to confirm.

The other buses are not affected.

![Delete data](../images/portal/settings/danger-zone.png)

![Delete data confirmation](../images/portal/settings/danger-zone-confirm.png)

## Detection

The Detection tab applies to all buses.

### Anomaly thresholds

- **Error frame window (ms)**: the window over which error frames are
  counted.
- **Error rate threshold (frames)**: more error frames than this in one
  window fire a Bus Error anomaly. 0 means that any error frame is an
  anomaly.
- **Congestion threshold (%)**: bus load above this fires a Congestion
  anomaly.

**Advanced: Analyzer Timing** holds the analyzer's polling, aggregation, and
flush intervals. The defaults suit most buses. Hover over the info icon next
to a field for a description.

![Anomaly thresholds](../images/portal/settings/thresholds.png)

## Device

### Storage and retention

The storage bar shows the space that Edge Insights uses, the rest of the
system, and the free space. The disk is shared by all buses.

Set a storage limit in GB for **Raw CAN frames** and **Decoded signals**. At
the limit, the oldest data is deleted first. **Est. Logging Duration**
estimates how long the raw-frame limit lasts. It uses the traffic measured
on the bus in the last hour. With no recent traffic, it assumes 40% bus
load at 250 kbit/s.

#### Storage per bus

Storage is split between the buses. Set each bus's **Share** in the
**Storage per bus** table. Each bus gets its share of both limits. A bus
with share 2 gets twice the space of a bus with share 1. The table shows
the space each bus uses and its part of each limit. With more than one bus,
it also shows the estimated logging duration of each bus. Each bus entry on
the Buses tab shows the storage of that bus.

When a change makes a bus's storage smaller than its stored data, the
portal asks you to confirm that the oldest data of that bus is deleted.
This can happen when you change a limit or a share, or when you add a bus.
Select **Delete and continue**, or **Cancel** to keep the data and the old
settings.

#### Retention

**Retention hours** deletes data older than the set age. 0 keeps data until
a storage limit is reached. **Cleanup interval** sets how often old data is
deleted.

Imported logs that keep their original timestamps are not affected by the
retention setting. They are kept until you delete them.

![Storage and retention](../images/portal/settings/storage.png)

### License

The License card shows whether Edge Insights is activated on this
installation. To get a license key, see
[Getting Edge Insights](../getting-started/get-edge-insights.md).

To activate, enter your license key and select **Activate**. The machine
needs an internet connection to activate. After activation, Edge Insights
runs offline until the license expires.

![License: not activated](../images/portal/license/not-activated.png)

If the key is already activated on as many devices as it allows, activation
fails with a message. Deactivate the license on another device first, then activate it
again.

Once activated, the card shows a masked key, the date the license is valid
until, and when the license was last checked. For a license that does not
expire, the card shows **No expiry**.

![License: valid](../images/portal/license/valid.png)

The license expires on the date shown, by the clock of the device. The date
is in the time zone of the device. From 90 days before the expiry, Home
and the License card show the expiry date. To renew the
license, contact support@canedudev.com. A renewal keeps the same key. A
device with an internet connection picks up the renewal within a day, or
when Edge Insights starts.

To move a license to a different device, deactivate it here first. Select
**Deactivate on this machine**, then **Yes, deactivate**. This needs an
internet connection. It frees the activation, so the same key can be used
on another device. If you cannot deactivate the license on the old device,
contact support@canedudev.com.

![License: deactivate confirmation](../images/portal/license/deactivate-confirm.png)

When the license is not activated or has expired, Home shows a warning.

#### Without an active license

Recording and importing need an active license. Without one, or after the
license expires:

- You cannot bring a bus up. **Bring up** and **Bring up all** are disabled.
- Buses do not start recording at boot.
- You cannot import a log, except the bundled demo data.
- A recording that runs when the license expires stops within a minute.

You can still view the dashboards, analyze the data you recorded, and
export it.

### Setup wizard

**Re-run setup wizard** opens the
[setup wizard](../getting-started/first-run.md#running-the-wizard-again)
again.

## Wi-Fi

The Wi-Fi tab is only on the
[Kvaser Edge](../getting-started/kvaser-edge.md). On other devices, the
operating system manages Wi-Fi. A change on this tab applies at once,
without **Save**.

### Current network

The top of the tab shows the network that the device is connected to: its
name, signal, security, band, and channel. It also shows the IP address,
gateway, DNS servers, and MAC address of the device. There is no Disconnect button. The
device always tries to stay on one of its saved networks. To switch
networks, select **Connect** on another network. To stop using a network,
select **Forget network** on it in Saved networks.

The IPv4 settings of the current network are **Automatic (DHCP)** or
**Static**. For a static address, enter the address, the prefix, the
gateway, and the DNS servers, then select **Save**. Each saved network has
its own IPv4 setting.

![Wi-Fi: current network](../images/portal/settings/wifi/current.png)

### Available Networks

The tab scans for networks when you open it. Select **Scan** to scan
again. Each network shows its name, signal, band, and security. The list
shows the strongest networks. Select **Show all networks** to see all of
them. Select
**Connect** and enter the password to join a network. **Show password**
shows what you typed.

![Wi-Fi: available networks](../images/portal/settings/wifi/available.png)

A network that the device cannot join shows **Not supported**, e.g. a
WPA-Enterprise or WEP network. If the device shows
**Not supported: 2.4 GHz only** on a network, contact
support@canedudev.com.

When the password is wrong, the tab says **Wrong password.** When the
device cannot join for another reason, move the device closer to the
access point and try again. A failed join does not take the device off
its current network.

### Add a network

Select **Add a network** to join a network that the scan does not show,
e.g. a hidden network. Enter the network name, the security, and the
password. For a hidden network, check **Hidden network**. The security is
**WPA2/WPA3 Personal**, **WPA3 Personal**, **WPA2 Personal**, or **Open**.
If the network is in range, the device connects to it at once. Otherwise the
device saves it and connects when it comes in range.

### Saved networks

The device joins its saved networks in the order of the list, when they are
in range. Select **Move up** or **Move down** to change the order. A
network that you connect to moves to the top. While the device is on a
working network, it stays on it. When it loses the network, it joins the
first network in the list that is in range. It keeps trying until one
connects.

**Forget network** removes a network. Forgetting the current network asks
you to confirm.

![Wi-Fi: saved networks](../images/portal/settings/wifi/saved.png)

### Hotspot

The device always runs a Wi-Fi hotspot, so the portal stays reachable. The
hotspot card shows its name, its password, and the portal address. Select
**Show password** to see the password. Select **Show QR code** to join the
hotspot by scanning the code with a phone camera. See
[Connect to the portal](../getting-started/kvaser-edge.md#connect-to-the-portal).

![Wi-Fi: hotspot](../images/portal/settings/wifi/hotspot.png)
