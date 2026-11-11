# Known issues

Problems we know about and have not fixed yet, so you do not need to report them again. If you see one of these
behave differently, or something that is not on the list, [report it](Reporting-a-bug). Each item says when it was
last checked.

## Starting the game
- **The System driver does not start the game on the AYN Odin 3 or the AYN Thor.** The screen stays black. Use
  **Turnip (bundled)** under **Settings › System › GPU driver**. _Checked 2026-11-11._

## While playing
- **Short hitches when you arrive in a new area**, while the game loads it. Hitches the first time you see something
  are shaders being built, and go away as you play; see [First setup](First-setup#shaders-optional).
  _Checked 2026-11-11._
- **A rare crash, seen after fast travel.** It is uncommon and we have not found its cause. If it happens to you, send
  the crash report the app makes (see [Reporting a bug](Reporting-a-bug)): each one helps. _Checked 2026-11-11._
- **AYN Thor: small, frequent hitches in some places**, which we have not seen on other devices.
  _Checked 2026-11-11._

## Frame generation
- **FSR 3.1** can fray hair and thin edges in fast motion. **Built-in** and **LSFG** do not have this, but have their
  own trade-offs; see [Frame generation](Frame-generation). _Checked 2026-11-11._

## Not supported
- **Code mods** (exefs, IPS and pchtxt patches). RomFS mods work; see [Mods](Mods).
- **Touch controls.** You need a controller. The touch screen works on the startup screen, in the file picker, and for
  opening the in-game menu.
- **Game versions other than 1.4.3.**
