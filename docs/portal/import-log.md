# Import Log

Import a CAN log file for offline analysis, or load the bundled demo data
to explore Edge Insights without live hardware. Open it from **Import
Log** in the portal sidebar.

The form is on the left. The **Summary** on the right shows what the import
will do. Select **Start import** in the summary to run it.

![Import Log](../images/portal/import-log/import.png)

## Log file

Drop a log file on the form, or select **browse**. Supported formats:
candump (`.log`), MF4 (`.mf4`), Vector ASC (`.asc`), Kvaser text (`.txt`),
and Kvaser Memorator (`.kme…`). CAN FD is supported only in candump and MF4
files. The other formats carry classic CAN only. Import Log reads only MF4
files that hold raw CAN frames, not files of decoded signal values.

The largest log file you can upload is 500 MB. A larger file is refused
when you select it, with its size and the limit.

Importing a log file needs an active license. The demo data does not. See
[Without an active license](settings.md#without-an-active-license).

To use the bundled demo data, select **Use demo data** at the top of the
page. The demo data is a short CanEduDev Rover sample with its own DBC file.

## Target

Choose the **Channel** to import into, its **Nominal bitrate**, and the
**FD data bitrate** for a CAN FD log. Congestion detection uses the bitrate.

Import Log imports into the bus of the selected channel. The list shows the
bus name next to each channel that has a bus. When you select such a
channel, the form fills in the DBC file, J1939 Mode, and bitrates of its
bus.

If the channel has no bus, the import creates one. The new bus gets a name
from the channel, e.g. `can0`, and the bitrates of the import. Change the
name and the other settings later in [Settings](settings.md). If the new
bus makes the storage of another bus smaller than its stored data, the
portal asks you to confirm that the oldest data is deleted.

## Options

- **Timestamps**: **Keep original** keeps the recorded times, to recreate a
  past session. **Shift to current time** moves every frame so that the last
  one lands at the current time. This is useful for demos.
- **DBC**: import with **No DBC**, keep the current DBC file of the bus,
  or select **Upload new** to replace it. Then drop a DBC file on the form,
  or select **browse**. The largest DBC file you can upload is 10 MB. Demo
  data always uses its bundled DBC file.
- **J1939 Mode**: turn it on if the log came from a J1939 bus. The setting
  applies with or without a DBC file. Demo data is classic CAN, so the
  option is off for it.
- **Clear existing data of this channel first**: recommended, so that
  results are not mixed with earlier data.

## Logs with more than one bus

A log can hold frames from more than one bus. An import takes one bus.
When you select **Start import** for such a log, a **Choose a bus** dialog
lists the buses of the log with the frame count of each. The bus with the
most frames is selected. Select a bus, then select **Import**. The frames
of that bus are imported into the bus of the selected channel.

## Restrictions

An import is refused while the bus of the selected channel is recording. The
page then shows a warning with a **Bring down** button, so you can stop
recording on that bus first. The other buses keep recording.

An import that keeps existing data analyzes only the part of the log that
is newer than the data already analyzed for the bus. If part or all
of the log is older, the result says so. That part is stored but not
analyzed. To analyze it, import the log again with **Clear existing data
of this channel first** selected.

## Result

When the import finishes, the page shows how many frames were imported and
how long it took, and the bus it went into. Select **View dashboards** to
open Bus Overview for that bus.

If the importer skipped entries that it could not read, the page shows how
many. They are not in the imported data.

![Import Log: finished](../images/portal/import-log/done.png)
