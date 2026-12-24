# Changelog


## 1.3.6 – 24.12.2026

- The exe is signed (Azure Artifact Signing, the studio's account), built by the new “Release” workflow on a version tag.
- README: feature list at the top and an “as is” note. This changelog. The public download page got the feature list, screenshots and the changelog too.

## 1.3.5 – 23.12.2026

- Schedule tab: a time to switch on for every device, one to switch off for projectors, on the weekdays you tick. “This PC” can shut itself down and restart at set times.
- Updates come from the public repository wakeup-releases and need no token. The token field is gone.
- Bora Studios logo in the top right corner.
- The daily restart moved from the Kiosk tab to the Schedule tab.

1.3.4 was never released: it built a GitHub token into the exe, which the public repository made unnecessary.

## 1.3.3 – 23.12.2026

- Keep awake: no sleep, no screen switching off, no screensaver while Wakeup runs.
- Daily on and off times for devices, and a daily restart of the PC.
- Hang detection: a program whose window hasn’t reacted for 30 seconds is ended and started again.
- Kiosk switch “No crash dialogs”.
- Mouse pointer and taskbar hide while a fullscreen program runs.
- Crash log in `%AppData%\Wakeup\crashes.log`; the crash count survives a restart of Wakeup.
- Self-update from the GitHub releases.
- Fixed: projector passwords were also written unencrypted into `devices.xml`. That copy is removed at the first start.
- Fixed: a website entry that is still open when Wakeup restarts is picked up again.

## 1.3.2 – 23.12.2026

- Kiosk tab: switches off Windows Update, notification pop-ups, OneDrive, desktop icons and touch gestures.
- Website entries are one “Website” choice with a browser dropdown: Chrome, Edge or Firefox.
- “Start with Windows” is on from the first start.

## 1.3.1 – 22.12.2026

- Version number in the window and on the tray icon, and how long the PC has been up.
- Uptime and crash count for watched programs.
- Websites as entries, opened in Edge or Chrome; fullscreen uses the browser’s kiosk mode.
- Screenshots in the README.

## 1.3.0 – 22.12.2026

- Tray icon and a “Start with Windows” switch.
- Programs tab: starts other programs with Wakeup, with start delay, borderless fullscreen, always on top, and restart after a crash.

## 1.2.0 – 22.12.2026

- Network scanner that finds PCs and projectors to add.
- Edit button and CSV export.
- Coloured status dots and a dark interface.

## 1.0.0 – 22.12.2026

- First version: add and remove computers and projectors, wake computers over Wake-on-LAN, switch projectors on and off over PJLink, on/off status for both.
