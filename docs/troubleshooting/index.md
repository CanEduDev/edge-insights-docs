# Troubleshooting

## Windows blocks the download or the installer

Windows can show security warnings when you download the installer
(Microsoft Edge) or run it (Windows SmartScreen). Both are expected. See
[Security warnings](../getting-started/installation-windows.md#security-warnings)
on the Windows installation page for what to do.

## CAN interface not found

A missing channel fails its own bus only. The other buses keep recording.
The settings of the bus show that the channel is not connected. See
[Missing channel](../portal/settings.md#missing-channel).

**Linux**: check which interfaces are available:

```bash
ip link show
```

If you don't have CAN hardware attached, you can create a virtual bus for
testing:

```bash
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
```

Kvaser channels appear in the list only when Kvaser CANlib is installed. If
you install CANlib while Edge Insights runs, select **Refresh** in the
[Add bus](../portal/settings.md#add-a-bus) dialog.

**Windows**: open Kvaser Device Guide and confirm your Kvaser device
appears there. If you just installed the Kvaser drivers, reboot your PC
before checking again. A restart is often required before a newly
installed device is enumerated.

If the Kvaser drivers are not installed, Edge Insights finds no channels.
Install the drivers, then select **Refresh** in the Add bus dialog.

## Sharing the CAN bus with other tools

While a bus is recording, Edge Insights owns and configures its channel. It
sets the bus parameters and brings the channel on when recording starts,
and takes it back down when recording stops.

You can run other tools alongside Edge Insights to observe the same bus,
but they must not try to reconfigure it:

- **Kvaser**: other tools, e.g. CanKing, `candump` via canlib, custom
  canlib applications, can read and write frames alongside Edge Insights
  as long as they open their channel without init access. Any attempt
  from such a tool to change bus parameters or driver mode will silently
  do nothing while Edge Insights holds the bus. Reads and writes still
  work, but configuration changes appear to succeed without taking
  effect.
- **Linux (SocketCAN)**: other processes can open sockets on the same
  interface to read or write frames, but avoid running `ip link set` on
  that interface while the bus is recording. Changing the interface state
  from outside can leave it out of sync with what Edge Insights expects.

If you need a tool to have exclusive control of the channel, e.g. to
reconfigure bus parameters, stop recording on that bus first with its
**Bring down** in [Settings](../portal/settings.md#buses), then start your
tool. **Bring down all** stops every bus.

On Kvaser, when another application has the channel of a bus open, the
settings of the bus show a warning. Edge Insights can share the channel,
and its settings stay editable. While the other application holds the channel,
**Bring up** can fail, or the bus settings saved in the portal may not
apply.

## The portal loads, but shows no data and every action fails

The portal page opens, but it shows no data. Every action, e.g. saving
settings or uploading a DBC file, shows a toast like "Failed to save
settings. See details." Expanding the details shows:

```json
{ "error": "host_not_allowed", "message": "Request Host is not an address of this unit" }
```

This happens when you reach the unit through a name it doesn't recognize
as its own: a custom DNS record, a reverse proxy, or a tunnel. Every API
request must name the unit by one of its own addresses: `localhost`, its
hostname, or the IP address of one of its network interfaces.

Add the name or IP address to `PORTAL_ALLOWED_HOSTS`, a comma-separated list of
extra values the check accepts. Ports are ignored:

```
PORTAL_ALLOWED_HOSTS=unit.corp.example,10.0.0.7
```

On an installed unit, add the line to `~/.local/share/edge-insights/env`.
Create the file if it does not exist. Then restart the portal:

```bash
systemctl --user restart analytics-portal
```

Only add names that actually resolve to this unit. Each entry widens what
the check accepts, so an unused or stale entry is a small extra risk for
no benefit.

## Bring up or import is refused: no active license

**Bring up** and **Bring up all** are disabled, and a tooltip says that
bringing a bus up needs an active license. Import Log says that importing a
log needs an active license.

The license is not activated, or it has expired. Check the License card on
the Device tab in Settings:

- **Not activated**: enter your key and select **Activate**. See
  [Activate the license](../getting-started/first-run.md#activate-the-license).
- **Expired**: contact support@canedudev.com to renew the license.

The demo data imports without a license.

## Activation fails: the key is on too many devices

Activation says that the key is already activated on as many devices as it
allows. Deactivate the license on a device that no longer needs it. See
[License](../portal/settings.md#license). Then activate the license on
this device again. If you
cannot reach that device, contact support@canedudev.com.

## Activation fails: the license server cannot be reached

Activation says that it cannot reach the license server. The machine needs
an internet connection to activate. Check the connection and try again.

## Still stuck

Use [Help & Support](../portal/support.md) in the portal to send your
application logs to CanEduDev support. You can also reach out to us at
[support@canedudev.com](mailto:support@canedudev.com).
