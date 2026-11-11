# Reporting a bug

This page helps you send a report we can act on. The app can collect almost everything for you.

## Before you play: turn on recording (recommended)
**Settings › System › Bug report recording** keeps a video of the last 30 seconds while you play. It is off by
default. It uses about 45 MB of storage and a little GPU time. With it on, a report shows us what you saw.

## When something goes wrong in game
1. Open the in-game menu: press **Back** (the device's own, a controller's, or the back gesture), or tap the
   **top-right corner** of the screen.
2. Choose **Save bug report**. It saves the video, the log and a copy of your save. Press left or right on it to add
   **+ frame capture**, which records how the current picture was drawn: use it for wrong-looking graphics.
3. Wait for **"Bug report saved"**.

The report holds: the video (if recording was on), a picture of the screen, the game's log, your settings and
controls, details of the device (model, GPU, driver, temperatures, battery) and a copy of your save. **Your keys are
never included**, and nor are the game files.

## When the game crashes
Just start the app again. The startup screen makes a crash report by itself and marks **Tools** with "crash report
saved". A crash report has the log, settings and video, but **no save**: if the crash happens at a particular place,
also export your save (**Tools › Saves › Export save…**) and attach it.

## Sending it
1. On the startup screen, open **Tools**. Reports are listed under **BUG REPORTS**, newest first.
2. Pick one and press A, **Share**, and send it anywhere you can upload a file from (cloud drive, Quick Share to a
   computer, a messaging app).
3. Open a [bug report on GitHub](https://github.com/winterskycode/freudentranen/issues/new?template=bug_report.yml)
   and attach the zip, or a link to it if it is too large for GitHub (25 MB).

## What makes a good report
- **One problem per report.**
- **What you did, what you expected, what happened.** "Climbed the tower at Lookout Landing, the screen went black
  but the sound kept playing" beats "black screen".
- **Can you make it happen again?** Every time, sometimes, once.
- **Where:** a place name, or the save from the report.
- **What you changed:** if it started after changing a setting or driver, or adding a mod, say which.

Reports about devices we have not tested are welcome too, including "it does not start".
