# How this was made

This project was built with extensive AI assistance: Claude, an AI model by Anthropic, working through Claude Code.
Without it, the project would not exist. We say so up front because we have nothing to hide, and because you should
know how the code you run was written.

## What the AI did
Most of the code and the investigation behind it: porting the native runtime to Android, the Vulkan graphics backend,
frame generation and upscaling, the startup screen, the tools around them, and finding the causes of bugs on the
device. It also helped write this wiki.

## What people did
The project's owner decides what gets built and what ships, plays the game on the devices, judges how it looks and
feels, and reviews every page and release before it goes public.

## How changes are tested
- On real devices: mostly the AYN Odin 3, which it is developed on, and the AYN Thor. Other devices get much less
  testing.
- With a repeatable benchmark route through six places in the game, so a change's effect on the frame rate is
  measured, not guessed.
- Graphics fixes are checked against how the Switch draws the same thing, and look for the cause rather than hiding
  the symptom.
- Each change's commit message says how the problem was found and how the fix was checked, so anyone can follow it.

The project is still pre-alpha, and testing on a few devices cannot catch everything. That is why
[bug reports](Reporting-a-bug) and [device reports](Contributing) matter so much.
