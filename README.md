# Wakeup

A small Windows app from Bora Studios for installation and kiosk PCs. It switches PCs and projectors on and off, keeps programs running, and follows a weekly schedule.

Get `Wakeup.exe` from the [newest release](../../releases/latest) and run it. It needs .NET Framework 4.8, which ships with Windows 10 and 11.

![The Devices tab with two computers and two projectors](docs/devices.png)

## What it does

- Wakes PCs over Wake-on-LAN and switches projectors on and off over PJLink, with an on/off status for each.
- Finds PCs and projectors in the local network, and exports the list as CSV.
- Runs a weekly schedule: devices on and off, this PC shut down or restarted, on the days and at the times you set.
- Starts programs and websites with Windows and keeps them running: start delay, fullscreen, always on top, restart after a crash or a hang, and a crash log.
- Kiosk switches: no Windows Update, notification pop-ups, OneDrive, desktop icons, crash dialogs or touch gestures.
- Keeps the PC awake, and hides the mouse pointer and taskbar while a fullscreen program runs.
- Lives in the tray, starts with Windows and updates itself.

## Programs

Ticked programs start together with Wakeup and are started again after a crash. A website can be an entry too, opened in Chrome, Edge or Firefox.

![The Programs tab watching Notepad, restarted after one crash](docs/programs.png)

![Adding a website, with the browser to open it in](docs/add-website.png)

## Schedule

Days and times for every device and for the PC Wakeup runs on. Wake-on-LAN can only switch a PC on: to shut another PC down on a schedule, run Wakeup on that PC and set “This PC” there.

![The Schedule tab: this PC and every device, with days and times](docs/schedule.png)

![Days and times for this PC](docs/edit-schedule.png)

## Kiosk

The left side switches off parts of Windows that get in the way; it needs administrator rights and a restart of the PC. With “No Windows Update” ticked the PC gets no security fixes, so keep such a PC off the open internet.

![The Kiosk tab: Windows switches on the left, Wakeup’s own on the right](docs/kiosk.png)

## Good to know

- Wakeup updates itself from this page. It has to sit in a folder it may write to, so not in `C:\Program Files`.
- The exe is signed by BoraBora GmbH since 1.3.6. SmartScreen may still ask on the first start of a new version: “More info”, then “Run anyway”.
- Lists and settings are saved in `%AppData%\Wakeup`. Projector passwords are encrypted for the Windows user.
- What changed in each version is in the [changelog](CHANGELOG.md).

## As is

Wakeup is released as is: no support, no warranty, no guarantee that it fits your purpose. Use it at your own risk.
