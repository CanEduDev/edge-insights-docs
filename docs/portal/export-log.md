# Export Log

Export recorded raw CAN data as a SocketCAN `.log` file or an ASAM MF4
`.mf4` file. Open it from **Export Log** in the portal sidebar.

The form is on the left. The **Estimate** on the right shows the size of
the export.

![Export Log](../images/portal/export-log/export.png)

## Range

Select the **Bus** to export and a time range. Select a preset under **Last**,
e.g. **15 min**, or **All recorded**. You can also set explicit **From** and
**To** times. Leave From empty to start at the oldest recorded frame, and To
empty for the current time.

## Estimate

The estimate updates as you change the range: the file size, the frame
count, and the stored size. Sizes are estimates. If storage limits are
active, the oldest data can be deleted while the download runs, so the file
can be smaller than estimated.

Select **Export log** to start. When the export finishes, a notice at the
top of the page names the file in your Downloads folder.

Export file names start with the bus name, followed by the start and end
times in UTC, e.g. `Powertrain_20260722-100000_20260722-110000.log`.
Characters that are not letters, digits, `-`, or `_` become `_`.

![Export finished](../images/portal/export-log/done.png)

### Large ranges

The largest single export file is 2 GB. A range with a larger estimate
exports as several parts, one after another. SocketCAN parts are `.log.zip`
files, and MF4 parts are `.mf4` files. The estimate shows how many parts,
and the button reads **Export N parts**. Your browser may ask once to allow
multiple downloads.

The **Parts** list shows the state of each part. Parts are saved oldest
first. Select **Stop after current part** to stop. Parts already saved stay
valid. If a part fails, select **Retry** next to it. When the export ends
with failed parts, select **Retry failed parts** to retry all of them.

## File format

Select the format under **File Format**:

- **SocketCAN (.log)**: the candump `.log` format. This is the default.
- **ASAM MF4 (.mf4)**: the ASAM MDF 4 format. It makes the smallest files,
  so the download is fastest. Use it for remote connections.

### SocketCAN

Edge Insights and can-utils tools, such as `canplayer`, can read the file.
Error frames are written the way `candump -l` writes them, so the file
imports again with its error frames.

For a Kvaser channel, every line names the interface `can0`. can-utils
tools reject the longer Kvaser channel names.

### ASAM MF4

MF4 files are much smaller than SocketCAN logs. They open in asammdf, in
Vector and Kvaser tools, and in [Import Log](import-log.md).

The file holds raw CAN frames, not decoded signal values. To get signal
values, convert the file with your DBC file, e.g. in asammdf, CANape, or the
Vector Logging Converter.

## Anomalies in this range

Anomalies of the selected bus in the selected range are listed below the
range, each with its own export button. Use this to export only the data around an anomaly
instead of the whole range.

By default, **Padding** is set to **Minimal**. The export then holds about
three seconds of data around the anomaly. To include more data before and
after the anomaly, select ±10 s, ±30 s, or ±60 s.

![Anomalies in this range](../images/portal/export-log/anomalies-list.png)

## Export from a dashboard

Each [dashboard](dashboards.md) has an **Export** button at the top. It
opens Export Log with the bus and time range of the dashboard, so you
can export a range you found on a chart. The back arrow next to the page
title returns to the dashboard.

<video controls loop playsinline>
  <source src="../../images/portal/export-log/export-range-from-dashboard.mp4" type="video/mp4">
</video>
