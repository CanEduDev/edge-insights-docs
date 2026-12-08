# First Run

Once Edge Insights is installed, open the portal:

- **Windows**: start "Edge Insights" from the Start menu or the desktop
  shortcut. The application starts the services and opens the portal.
- **Linux desktop**: start "Edge Insights" from the application menu.
  The application starts the services and opens the portal.
- **Embedded device**: open `http://<device-hostname-or-ip>:36300` in a
  browser on another machine on the same network.

On a desktop PC, the buses stay down when Edge Insights starts. To start
recording, select **Bring up all** or a bus's **Bring up** in
[Settings](../portal/settings.md#buses). The setup wizard brings the buses
up when you finish it. On an embedded device, a bus comes up at start only
when its [Boot Autostart](../portal/settings.md#boot-autostart) is on.

## Initial setup

The portal opens a setup wizard the first time you start Edge Insights. The
wizard is optional. Select **Skip setup** on the first step to go straight
to Home. You can run it later from **Re-run setup wizard** on the Device tab
in Settings. See [Running the wizard again](#running-the-wizard-again).

The wizard saves nothing until its last step. The license and Wi-Fi are
the exceptions: activation and Wi-Fi changes apply at once. Until the last step, you can go
**Back** and change any step. The settings take effect when you finish the
last step.

1. **Welcome**: a short introduction. Select **Get started**, or **Skip
   setup** to go to Home.

    ![Setup wizard: Welcome](../images/getting-started/setup-wizard-01-welcome.png)

    On the [Kvaser Edge](kvaser-edge.md), a **Wi-Fi** step comes next. Join
    a network to give the device an internet connection, e.g. to activate
    the license. The step lists the available networks and the saved
    networks, and you can add a network. A Wi-Fi change applies at once.
    The step is optional. Select **Next** to go on. See
    [Wi-Fi](../portal/settings.md#wi-fi) for the full Wi-Fi settings.

    ![Setup wizard: Wi-Fi](../images/getting-started/setup-wizard-wifi.png){ width="360" }

2. **License**: enter your license key and select **Activate**. The machine
   needs an internet connection to activate. **Request a license** opens an
   email to CanEduDev if you do not have a key yet. Select **Skip for now**
   to activate later in Settings. See
   [Activate the license](#activate-the-license). When the license is
   already valid, the step shows the key and the date it is valid until,
   and the button reads **Next**.

    ![Setup wizard: License](../images/getting-started/setup-wizard-02-license.png)

3. **CAN source**: choose **Configure my setup** to record from real
   channels, or **Try with demo data** to explore Edge Insights with a
   bundled sample log instead of live hardware. Demo data skips step 4.

    ![Setup wizard: CAN source](../images/getting-started/setup-wizard-03-can-source.png)

4. **CAN channels**: the step lists every channel it finds, each with a
   check box. Check each channel to record. Each checked channel becomes a
   bus. Channels can mix SocketCAN and Kvaser. Select the refresh button to
   scan for channels again, e.g. after you connect an adapter. A channel
   that already has a bus shows **Recorded** and starts checked.

    Each checked channel opens its settings. See
    [Settings](../portal/settings.md#bus-settings) for details on each
    option:

    - **Bus name**: the wizard suggests a name from the channel, e.g.
      `can0`, or `Leaf v3 · Ch 0` for a Kvaser channel. Names must be unique.
      You can use at most 64 characters.
    - **Nominal bitrate** and **Sample point**.
    - **Enable CAN FD**, with **FD data bitrate** and **Data sample point**.
    - **Silent mode**. It stays off for a channel that does not support it,
      e.g. a virtual channel.
    - **DBC file (optional)**: drop a DBC file or select **browse**. Edge
      Insights uploads the file when you select **Next**.
    - **J1939 Mode**: turn it on for a J1939 bus.
    - **Baseline**: **Learn the baseline, then detect anomalies** learns
      normal bus behavior for the **Learn duration**, 1 to 60 minutes, before
      it flags anomalies. **Skip learning and detect against the DBC** starts
      anomaly detection at once, with no baseline.

    Select **Clear existing data of the checked channels first** to start
    from a clean state, e.g. on a device moved to a different bus. It is off
    by default. When you finish setup, it deletes the recorded frames,
    decoded signals and learned baseline of each checked channel. The DBC
    file and the settings are kept.

    ![Setup wizard: CAN channels](../images/getting-started/setup-wizard-04-can-channels.png){ width="360" }

5. **Review and finish**: check the settings before they are saved. The
   table shows one row per bus, with its bitrate, DBC file, baseline, and
   options such as silent mode and J1939 Mode. If you selected **Clear
   existing data of the checked channels first**, a warning states that the
   recorded data of the checked channels is deleted.

    Select **Apply settings**. Edge Insights saves all settings, brings each
    bus up, and starts recording and analysis. Then the portal opens Home.
    If no channel is checked, nothing records.

    If the change makes a bus's storage smaller than its stored data, the
    portal asks you to confirm that the oldest data is deleted. Select
    **Delete and continue**, or **Cancel** to stay on this step.

    If a bus cannot be brought up, the settings are still saved. The step
    lists the channels that did not come up. Select **Open Settings** to
    check them, or **Go to Home**.

    ![Setup wizard: Review and finish](../images/getting-started/setup-wizard-05-review.png)

    With demo data, this step is called **Load the demo**. Select **Load demo
    data** to import the sample log onto a virtual channel and load the
    matching DBC file. This deletes earlier data of that channel. Then the
    portal opens Home.

If no CAN hardware is connected, use the **Try with demo data** option
above, or import a log later from [Import Log](../portal/import-log.md).

### Running the wizard again

Select **Re-run setup wizard** on the Device tab in Settings to change the
settings later. The wizard starts from the saved settings. As on the first
run, nothing is saved until the last step.

If Edge Insights is recording when the wizard opens, the Welcome step shows
a warning that names the buses that record. Setup stops the recording
before it continues. The warning has two buttons:

- **Stop recording & continue** stops the recording on every bus and
  continues to the next step.
- **Go back** returns to Home. Recording continues.

![Setup wizard: Welcome while recording](../images/getting-started/setup-wizard-rerun-welcome.png)

![Setup wizard: Review and finish on a re-run, with data to clear](../images/getting-started/setup-wizard-rerun-review.png)

**Apply settings** on the last step starts recording again. If you leave
the wizard before the last step, nothing is saved. To resume recording,
select **Bring up all** in [Settings](../portal/settings.md#buses).

## Activate the license

1. Copy your license key from the email you got with the software. See
   [Getting Edge Insights](get-edge-insights.md) if you do not have a key
   yet.
2. Enter the key in the License step of the setup wizard, or on the Device
   tab in Settings, and select **Activate**.

The machine that runs Edge Insights needs an internet connection to
activate. After activation, Edge Insights runs offline until the license
expires. Until the license is activated, Home shows a warning with an
**Activate** button, and you cannot bring a bus up or import a log. See
[License](../portal/settings.md#license) for details.

## Next steps

The [Portal Guide](../portal/index.md) describes each part of the portal:
settings, importing and exporting data, and the dashboards.
