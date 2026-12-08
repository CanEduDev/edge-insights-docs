# Portal Guide

The Edge Insights portal is the local web UI you use to configure capture,
manage DBC files, import and export data, and view the dashboards.

On a desktop PC (Windows or Linux), Edge Insights runs through a launcher:
it starts the analytics services and opens the portal in its own window,
then stops the services again when you close that window. You can also
open the same portal in a regular browser instead, at
`http://localhost:36300`, if you prefer. On an embedded or headless
device there is no launcher: the services run continuously in the
background, and a browser is the only way to reach the portal, from
another machine on the network.

## Home

Home is the starting point. The header shows the name of the machine, the
Edge Insights version, and whether all services run. The Logs page lists
each service. Below the header, Home shows:

- **Warnings**: a license that is not activated or has expired. For a
  license that is not activated, **Activate** opens the Device tab in
  Settings. From 90 days before the license expires, Home shows the expiry
  date. Home also warns when a bus had anomalies in the last 24
  hours, with a link to Bus Health.
- **Last Frame**: when the last CAN frame arrived, and on which bus.
- **Anomalies (24h)**: anomalies on all buses in the last 24 hours, and how
  many CAN IDs they affect.
- **On disk**: the space that the stored data takes, and the free space on
  the disk.
- **License**: the license status and the days left.
- **Buses**: a table with one row per bus. It shows the bus name and
  channel, the state, the bus load, the error frames and anomalies in the
  last 24 hours, the baseline phase, and the DBC file. The state is
  **Recording**, **Starting**, **Failed**, or **Stopped**. Extra badges show
  when the channel is not connected, or when analysis of the bus falls
  behind or stops. When the channel is not connected, the bus load shows
  a dash. The chart button opens Bus Overview for the bus, and the
  gear button opens its settings.
- **Recent Anomalies**: the newest anomalies on all buses, with the bus of
  each. Select the arrow on a row to investigate it in Bus Health.

The portal shows the bus name wherever it refers to a bus, e.g. on Home,
in Settings, in the dashboards, and on the Logs page.

![Portal Home page](../images/portal/home/home.png)

## Navigation

The sidebar groups the rest of the portal:

- **Overview**: Home.
- **Analysis**: [Dashboards](dashboards.md), [Import Log](import-log.md),
  and [Export Log](export-log.md). Dashboards expands to list Bus Overview,
  Bus Health, and Signal Explorer.
- **Configuration**: [Settings](settings.md).
- **System**: Logs, the output of the Edge Insights services.

At the bottom of the sidebar, **Documentation** opens this documentation,
and **[Help & Support](support.md)** opens the support flow from any page.

When the window is narrower than 1040 pixels, the sidebar collapses to
icons, so wide panels fit without sideways scrolling. Select the menu
button at the top to open it.

![Portal sidebar](../images/portal/home/sidebar.png){ width="260" }
