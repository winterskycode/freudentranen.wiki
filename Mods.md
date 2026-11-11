# Mods

This page helps you add mods, choose which ones win when they overlap, and find the one that broke a start. Open
**Mods** on the startup screen.

## What works
**RomFS mods** work: mods that change game files such as models, textures, actors and text. **Code mods** do not:
anything that patches the game's executable (exefs, IPS or pchtxt patches, and mods such as frame rate or resolution
patches built that way). Many of those have a setting in this app instead; see [Settings explained](Settings-explained).

Mods made for older versions of the game, as most are, are merged into version 1.4.3: the mod's changes are kept, along
with everything 1.4.3 changed since. Where both changed the same thing and it cannot be merged, 1.4.3's version is kept,
and the mod's details say so.

## Add a mod
1. Put the mod's **.zip** in **Download** (or unpack it there). Unpack **.7z** and **.rar** archives first.
2. On **Mods**, choose **Add a mod…**. Mods found in Download are listed; pick one, or **Browse files…** for a .zip
   elsewhere.
3. The app checks the files and adds the mod. Its details show what it changes and any warnings.

## Turn mods on and off, and order them
- **A** turns the selected mod on or off.
- **Use mods** turns all of them off, or back on.
- **Y**, then up and down, moves a mod. **When mods change the same file, the one higher in the list wins.**
- **X** twice removes a mod.

Changes apply at the next **Continue**: the app merges the mods that are on before the game starts.

## When a start fails
If the game stops starting or crashes with mods on, the Mods page marks the mod involved **FAILED** or **CRASH**. A
crash is marked on the mod whose file the game read last, which is not always the cause. Turn that mod off and try
again; if the game then starts, turn the others back on one at a time.

The app makes a **1.0.0 base file** from your own game files the first time you add a mod; merging mods made for older
versions needs it. If the page warns that it is missing, check that **Tools › Game files** shows your game files set
up. Without it, mods made for older versions may undo changes from 1.4.3.
