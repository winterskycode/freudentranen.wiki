# Troubleshooting

Find what you are seeing, try the steps in order, and if nothing helps, [report it](Reporting-a-bug). Settings named
here are under **Settings** on the startup screen; most can also be changed while playing from the in-game menu (press
**Back**, or tap the top-right corner).

## The app says the game files are missing or not set up
Open **Tools › Game files** and check each row. If a file was moved, deleted or its memory card taken out, the row says
so; pick it again. See [First setup](First-setup) for every message.

## The game does not start
- If **Continue** says "*driver* failed to start. Try another driver.", change **Settings › System › GPU driver**
  to **Turnip (bundled)**. The **System driver** does not start the game on the AYN Odin 3 or the AYN Thor at the
  moment (see [Known issues](Known-issues)); on other devices it may be worth a try.
- If it stops on its own with no message, start the app again: a crash report is made by itself. Send it (see
  [Reporting a bug](Reporting-a-bug)).

## Black screen
- The very first start takes longer than later ones. Give it a minute.
- If the sound plays but the screen stays black, try another **GPU driver**, then save a bug report from the in-game
  menu.

## Short hitches
- **Early on, or the first time you see something:** shaders being built. **Prepare shaders** on the startup screen
  builds them all at once, in a few minutes; see [First setup](First-setup#shaders-optional). After a driver change
  they are built again, because each driver keeps its own.
- **When you arrive in a new area:** the game is loading that area. This is a known issue we are working on.

## It runs slowly
- Lower **Render resolution** (Graphics). 1280×720 is the game's own handheld size; lower sizes run faster and look
  softer.
- Use **Console mode: Handheld**. Docked looks sharper but works the GPU much harder.
- Turn on **Frame generation** (Frame rate) for smoother motion: **Built-in ×2** is the lightest.
- Check the device is not hot (next section).

## The device gets hot, or the frame rate drops after a while
- When the device gets very hot, Android drops the screen to 60 Hz by itself, and frame generation pauses until it
  cools. Around 95 °C the device starts to slow itself down.
- A lower **Frame rate limit** saves the most heat and battery. With frame generation the limit counts the generated
  pictures too: a limit of 80 with **Built-in ×2** means the game draws 40 pictures a second and frame generation adds
  40 more. That looks smooth and runs much cooler than no limit.
- If your device has a fan setting, a higher fan mode helps.

## It crashes
Start the app again: the startup screen makes a crash report by itself. Send it with your save if the crash
happens at a particular place (see [Reporting a bug](Reporting-a-bug)).

## No sound
- Check **Volume** in the in-game menu (the game is muted while the menu is open; that is normal).
- Check the device's media volume.

## The controller does not work, or buttons are wrong
- **Controls** on the startup screen maps the buttons.
- **Settings › Controls › Face buttons** and **Button letters** set how A/B/X/Y are laid out and which letters or
  symbols the game's prompts show (Xbox, Switch or PlayStation).

## Something looks wrong
Missing or flickering objects, wrong colours, strange shapes: save a bug report from the in-game menu with
**+ frame capture**, close to where it happens. That records how the picture was drawn.

## My saves are gone after reinstalling
Uninstalling the app deletes its saves. Export your save before uninstalling: **Tools › Saves › Export save…**. The
app also keeps the newest 10 backups, but those are deleted with the app too.
