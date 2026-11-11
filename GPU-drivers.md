# GPU drivers

This page helps you choose the graphics driver the game uses, and try another when something goes wrong. Open
**Settings › System › GPU driver** on the startup screen. A change applies from the next start.

## The choices
- **Turnip (bundled)** (the default on Adreno GPUs): the open-source Mesa driver for Adreno GPUs that comes with this
  app, with our fixes. It was the fastest choice on the devices we tested, and it is the one we test most.
- **System driver**: the driver that came with your device. It needs nothing installed. On the AYN Odin 3 and the
  AYN Thor it does not start the game at the moment (see [Known issues](Known-issues)); on other devices it may be
  worth a try when the other drivers fail.
- **A driver from a .zip**: **Install a driver…** takes a driver package made for emulators, such as another Turnip
  build or a packaged Qualcomm driver. Installed drivers are listed with their name, version and author; **X** twice
  removes one.

Driver packages run only on Adreno GPUs. On other GPUs the app always uses the system driver.

## Shaders start over with each driver
Each driver keeps its own shader cache. After you switch, the first play has more short hitches while shaders are
built again; switching back finds the old ones still there. **Prepare shaders** on the startup screen builds them all
at once for the driver in use.

## When a driver does not work
If a driver fails, the game stops and says why, instead of quietly switching to another one. Choose a different driver
here, and send a bug report from **Tools** so we hear about it (see [Reporting a bug](Reporting-a-bug)).

| The app says | What it means |
|---|---|
| It has no meta.json, so it is not a driver package | The .zip is not one made for emulators. |
| It needs Android API *n* | The driver is too new for your Android version. |
| … is not a 64-bit ARM library | The package is for another kind of device. |
| This device's GPU is not an Adreno. | Only the system driver can run here. |
