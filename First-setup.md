# First setup

This page gets the game running from your own files. It takes a few minutes, and you need no PC.

## What you need
- **Your console's keys:** a `prod.keys` file.
- **The base game, version 1.0.0:** an NSP or XCI file.
- **The 1.4.3 update:** an NSP file. Other update versions do not work.

Put them anywhere on the device or its memory card. A single folder holding the base game and the update is easiest.
The app reads the game where it is: **nothing is copied**, so you need no extra space for it. If you move or delete a
file later, the app asks for it again.

Your keys are copied into the app's private storage. They are never part of bug reports.

## Steps
The **Game files** page opens by itself the first time you start the app. Later you can find it under
**Tools › Game files** on the startup screen.

1. **Keys:** press A and pick your `prod.keys` file.
2. **Find the game in a folder…:** pick the folder that holds the base game and the update. The app looks inside each
   file to find the right ones, whatever they are called.
   Or pick them one at a time with the **Base game** and **Update 1.4.3** rows.
3. Each row gets a tick when its file checks out. When all three do, the page says **"All set. The game starts from
   these files."** and you go to the startup screen.

The system's file picker may need the touch screen.

## Shaders: optional
Shaders are the small programs the GPU runs to draw the game. The app builds them as you play, so you can start
right away. The first time you see a new area or effect, you may notice a short hitch while one is built.

**Prepare shaders** on the startup screen builds all of them ahead of time, once. It takes a few minutes, longer on slower devices. You can leave it
running; it returns to the startup screen when done. Fewer hitches early on is the gain. It needs a few GB of space.

## If a file is refused
The Game files page says why under the row. The usual ones:

| Message | What to do |
|---|---|
| These keys do not open the game files. Pick a prod.keys that matches them. | Pick the `prod.keys` from the console the game came from. |
| The keys cannot open this file. It is not a game file, or prod.keys does not match it. | Check you picked the game, and the matching keys. |
| This update is another version. The game needs update 1.4.3. | Pick the 1.4.3 update. |
| This base game is not version 1.0.0. | Pick the 1.0.0 base game. |
| This file is damaged or incomplete. Pick a complete copy. | The file was cut short or changed; use a complete copy. |
| Android does not let the app keep access to this file. Move it to the device's storage, then pick it again. | Some apps' and cloud folders cannot be kept open; move the file to normal storage or the memory card. |
| That folder holds too many files to look through. | Pick the folder the game is in, not a whole drive, or pick the two files. |
| The base game file cannot be opened. It may have been moved or deleted, or its memory card taken out. Pick it again. | Put the memory card back, or pick the file at its new place. The same goes for the update. |
| The keys could not be saved. The device may be out of space. | Free some space and pick the keys again. |

When a new pick is refused, the app keeps using the earlier one ("Still using …").
