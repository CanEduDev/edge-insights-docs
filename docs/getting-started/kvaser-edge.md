# Kvaser Edge

The Kvaser Edge is a rugged in-vehicle device that CanEduDev delivers with
Edge Insights installed. Edge Insights starts when the device starts. You
do not install it yourself.

The license is activated before delivery and does not expire. The License
card in Settings shows **No expiry**.

## CAN channels

The Kvaser Edge has four CAN channels, `can0` to `can3`. They appear in the
[setup wizard](first-run.md#initial-setup) and in **Add bus** in Settings,
like the channels of any other device.

## Connect to the portal

The device runs its own Wi-Fi hotspot. The hotspot is always on, so you can
always reach the portal through it.

1. On a laptop, tablet or phone, join the Wi-Fi network
   `edge-insights-<serial>`, where `<serial>` is the serial number of the
   device. The password comes with the device on delivery.
2. Open `http://192.168.50.1:36300` in a browser.
   `http://edge-insights-<serial>.local:36300` also works.

The portal answers only on the hotspot, and on remote access if it is set
up. It does not answer on the Ethernet ports or on the Wi-Fi network that
the device joins. The portal has no login, so this keeps it off the
networks of the vehicle and the site.

The **Wi-Fi** tab in Settings shows the name, password and portal address
of the hotspot. Select **Show QR code** to join the hotspot by scanning the
code with a phone camera. See [Wi-Fi](../portal/settings.md#wi-fi).

## Internet connection

The device needs an internet connection only for some tasks, e.g. to pick
up a license renewal or to set its clock. Recording and analysis run
offline.

To connect the device to the internet, join a Wi-Fi network in the Wi-Fi
step of the [setup wizard](first-run.md#initial-setup), or on the
[Wi-Fi](../portal/settings.md#wi-fi) tab in Settings. Wi-Fi is the internet
connection of the device. The Ethernet ports carry internet traffic only
while Wi-Fi has none.

A laptop or phone on the hotspot reaches the internet through the device.
It cannot reach the Wi-Fi network of the site or a vehicle network.

### Wi-Fi bands

The Wi-Fi network and the hotspot always use different bands, 2.4 GHz and
5 GHz, so the hotspot stays reachable whatever network the device joins.
The network that you connect to decides the band:

- On a 2.4 GHz network, or a network with both bands, the device uses
  2.4 GHz, and the hotspot moves to 5 GHz.
- On a 5 GHz network, the hotspot moves to 2.4 GHz.

Phones and laptops on the hotspot stay connected when it moves. The Wi-Fi
country of the device is set before delivery.

## Remote access

Remote access to the portal is available. CanEduDev helps you set it up.
Contact support@canedudev.com.

## Updates

CanEduDev updates Edge Insights on the Kvaser Edge. Contact
support@canedudev.com for an update. Do not use the upgrade steps in
[Installing on an Embedded Device](installation-embedded.md#upgrade) on a
Kvaser Edge.

## Factory reset

/// warning
Do not factory reset the Kvaser Edge. A factory reset deletes all recorded
data, the settings and the license. If the device was reset, contact
support@canedudev.com.
///
