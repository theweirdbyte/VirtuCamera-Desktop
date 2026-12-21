# VirtuCamera Desktop

**VirtuCamera Desktop** is a free app for **Windows**, **macOS** and **Linux** that helps you get
VirtuCamera working on your computer.

> **Beta: work in progress.** VirtuCamera Desktop is still in its testing phase, so you may run into
> errors or rough edges. If something doesn't work as expected, please let us know (see
> [Feedback and problems](#feedback-and-problems)).

## What it does

- **Installation:** installs, updates and uninstalls the VirtuCamera plug-in for your 3D app (Maya,
  Blender, Houdini and Nuke; Cinema 4D on Windows and macOS; and 3ds Max on Windows). It picks the right plug-in for each
  version, so you don't need to know where the files go.
- **Connection:** finds out why the VirtuCamera app on your phone can't connect to the plug-in
  (firewall, network, internet, the computer's clock…). On Windows, it also fixes the firewall for
  you; on Linux, it gives you the exact command to open the port.
- **Performance:** checks why VirtuCamera may run slowly or stutter on your computer (processor,
  graphics, memory, power settings, Wi-Fi…) and tells you what to change.

When a result has an answer in our [FAQ](https://virtucamera.com/faq/), click it to open that
question.

The Windows, macOS and Linux versions have the same three tabs and work the same way, but each one
checks the things of its own system, so they aren't exactly the same: see
[Differences on macOS](#differences-on-macos) and [Differences on Linux](#differences-on-linux).

## Requirements

- **Windows:** Windows 10 or Windows 11 (64-bit).
- **macOS:** macOS 12 (Monterey) or later, on Apple Silicon or Intel Macs.
- **Linux:** 64-bit (x86_64) Linux with a desktop, such as Rocky Linux or RHEL 8 and 9, or Ubuntu
  20.04 or later. It runs on X11 (on Wayland, through XWayland).
- Nothing else to install.

## Download and run

Go to [Releases](../../releases) and download the latest file for your system:

- **Windows:** `VirtuCamera_Desktop_win_v<version>.zip`
  1. Extract the zip.
  2. Double-click **VirtuCamera Desktop.exe**. There is no installer: the app runs as it is.

  **If Windows shows "Windows protected your PC":** the app isn't signed with a paid certificate, so
  Windows SmartScreen may warn you the first time. Click **More info**, then **Run anyway**.
- **macOS:** `VirtuCamera_Desktop_mac_v<version>.dmg`
  1. Open the dmg (double-click it).
  2. Drag **VirtuCamera Desktop** to the **Applications** folder in that window.
  3. Open **VirtuCamera Desktop** from your Applications folder. The app is signed and notarized
     by Apple: if macOS asks whether you want to open an app downloaded from the internet, click
     **Open**.
- **Linux:** `VirtuCamera_Desktop_linux_v<version>.tar.gz`
  1. Extract it, for example in a terminal: `tar xzf VirtuCamera_Desktop_linux_v<version>.tar.gz`
  2. Open the **VirtuCamera Desktop** folder and run **VirtuCameraDesktop**, or from a terminal:
     `"VirtuCamera Desktop/VirtuCameraDesktop"`. There is no installer: the app runs as it is.

**Updates:** the app updates itself (on Windows, from version 0.9.3 on). When a newer version is
available, an **Update to v…** link appears next to the version number at the top. Click it and the
app downloads the new version from GitHub and restarts. If you have Windows 0.9.0, download the
latest version here once by hand.

**Administrator permission:** the app runs as your user. On Windows, it only asks for
administrator permission when it needs to change or read the Windows Firewall (Windows asks once
while the app is open); the buttons that need it show Windows' shield icon. On macOS and Linux, it
never asks for your password.

## How to use it

The app has three tabs. In all of them, **Show details** (at the bottom) shows more information:
versions, folders, numbers and the checks that are OK.

The screenshots are from Windows. The macOS and Linux versions look the same, with the differences
described in [Differences on macOS](#differences-on-macos) and
[Differences on Linux](#differences-on-linux).

### Installation

![Installation tab](images/installation.png)

1. Choose your 3D app.
2. Choose its version. If there is more than one build of the plug-in for that version, a
   **Build** row lets you pick one; the newest is chosen for you.
3. Close the 3D app and click **Install**. Once it's installed, the same button reinstalls it, and
   **Uninstall** removes it.

If a version can't be installed yet, the app tells you why: for example, open that version of
your 3D app once first, so that it creates its settings folder. The plug-in list comes from
GitHub; **Refresh the plug-in list** gets it again.

### Connection

![Connection tab](images/connection.png)

1. Open your 3D app and click **Start Serving** in the VirtuCamera plug-in.
2. Try to connect from the VirtuCamera app once.
3. Click **Check**.

Leave **Port** as it is unless you changed it in the plug-in. **Phone IP** is optional (you'll find
it in your phone's Wi-Fi settings): with it, the app also checks that your phone is on the same
network. On Windows, if Windows Firewall is blocking VirtuCamera, click **Fix firewall**;
**Remove the firewall rule** undoes it.

### Performance

![Performance tab](images/performance.png)

1. Open your 3D app, click **Start Serving** and connect the VirtuCamera app.
2. Keep the phone connected and showing the viewport while the check runs.
3. Click **Check**. It takes about 10 seconds.

It rates your computer for your 3D app and checks the system settings that can slow it down, the
current load and the Wi-Fi. With **Phone IP** it also measures the Wi-Fi delay to your phone. The
results are a guide, not strict rules.

## Differences on macOS

- **Installation:** 3ds Max only exists on Windows, so the macOS version doesn't show it.
- **Connection:**
  - There is no **Fix firewall** button: if the macOS firewall is blocking your 3D app, the app
    tells you where to change it in System Settings.
  - **Local Network access:** to check your phone, macOS needs your permission. If you type a
    **Phone IP**, click **Allow access** under it, then **Allow** in macOS' window. If you said no
    before, the button opens System Settings: turn on **VirtuCamera Desktop** in **Local Network**.
    It's only needed for the phone check.
  - **Black image on the phone:** VirtuCamera needs the **Screen Recording** permission for some 3D
    apps. macOS doesn't let other apps check it, so the app always shows how to give it, with a link
    that opens that page of System Settings.
- **Performance:** it checks the processor (Apple Silicon or Intel), memory, Low Power Mode, the
  graphics card used on Intel Macs with two, the current load and the Wi-Fi. On Apple Silicon, the
  graphics are part of the chip and aren't rated on their own.

## Differences on Linux

- **Installation:** Maya, Blender, Houdini and Nuke (there is no VirtuCamera plug-in for Cinema 4D
  or 3ds Max on Linux).
- **Connection:**
  - There is no **Fix firewall** button: if **firewalld** (Rocky, RHEL, Fedora…) or **ufw** (Ubuntu,
    Mint…) may be blocking VirtuCamera, the app tells you and gives you the exact command to open
    the port. Click **Copy command** under it and paste it in a terminal (it asks for your
    password there).
  - If firewalld's rules can't be read without your password, the app doesn't ask for it: it tells
    you that firewalld is on and gives you the same command.
- **Performance:** it checks the processor, memory, the graphics card (and, on NVIDIA cards, that
  NVIDIA's driver is in use), the power mode, the current load and the Wi-Fi.

## Privacy

- The app only connects to the internet to get the list of plug-ins from GitHub and download the
  one you choose, to check GitHub for a newer version of the app itself, and to check your
  internet connection and your computer's clock (Microsoft's servers on Windows, Apple's on macOS,
  kernel.org and pool.ntp.org on Linux).
  It doesn't send any information about you or your computer.
- Its settings are kept in `%LOCALAPPDATA%\VirtuCamera\` on Windows, in
  `~/Library/Application Support/VirtuCamera/` on macOS and in `~/.local/share/VirtuCamera/` on
  Linux.
- Support reports are only created when you tick the report box, and are saved on your Desktop
  for you to send them if you wish.

## Feedback and problems

We'd be very grateful for your feedback. If you run into a problem, please write to
**contact@virtucamera.com**.

To help us understand and solve it quickly, please include as much detail as you can:

- your Windows, macOS or Linux version (on Linux, also your desktop), and your 3D app and its version;
- what you did, what you expected and what happened instead;
- screenshots of the app and any error message;
- the support report, if the problem is in the Connection or Performance tab (tick
  "Save a detailed report for VirtuCamera support" before clicking Check; the file is saved on
  your Desktop).

As we're a small team, we can only follow up on reports that include these details, and
detailed reports let us get straight to solving the problem. Thank you for helping us improve
VirtuCamera Desktop!

## License

VirtuCamera Desktop is free to use under the terms of its [license](LICENSE.txt), also included in
the download.
