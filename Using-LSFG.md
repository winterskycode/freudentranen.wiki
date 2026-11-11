# Using LSFG

This page sets up LSFG, the frame generation from Lossless Scaling. The app does not include it: it uses the shaders in
your own copy of Lossless Scaling, from its file **Lossless.dll**. You set it up once; no PC is needed beyond having
the file.

## Set it up
1. Copy **Lossless.dll** from your Lossless Scaling installation onto the device, anywhere you can find it again (for
   example **Download**).
2. Open the app. On the startup screen, open **Tools › Lossless Scaling** and press **A**.
3. Choose **Lossless.dll** in the file picker.
4. The app translates the shaders for your device ("Translating shaders: *n* of 52"). When it says **Ready: LSFG is in
   the frame generation settings**, you are done.

The app keeps only the translated shaders, never the file. You can delete your copy of Lossless.dll from the device
afterwards.

## Turn it on
**Settings › Frame rate › Frame generation** now offers **LSFG ×2**, **LSFG ×3**, **LSFG ×4** and **LSFG adaptive**.
See [Frame generation](Frame-generation) for how they work with the frame rate limit.

Two more settings appear while LSFG is on:
- **LSFG flow scale:** how closely LSFG follows motion. Lower uses less GPU time; fast motion looks blurrier.
- **LSFG performance mode** (on by default): a lighter LSFG with slightly more visual errors.

LSFG has been tested with the bundled **Turnip** driver (**Settings › System › GPU driver**).

## If it does not work
| The app says | What to do |
|---|---|
| This file is not Lossless.dll. | You picked another file. Pick **Lossless.dll** from the Lossless Scaling folder. |
| The file could not be read. | Copy the file to the device's own storage and pick it from there. |
| The shaders could not be saved. The device may be out of space. | Free some space and choose the file again. |
| That file could not be used | The message under it says why. Shaders you set up before stay in place. |

To replace the shaders, for example after a Lossless Scaling update, choose the file again. If the new file fails,
the old shaders keep working.
