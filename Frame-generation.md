# Frame generation

This page helps you choose a frame generation mode and a frame rate limit that work together. Both are under
**Settings › Frame rate**, and in the in-game menu while you play.

## What it does
Frame generation adds pictures between the ones the game draws. With **×2**, every frame the game draws is followed by
one made-up picture, so a game running at 40 frames a second looks like 80. Motion looks smoother; the game itself does
not run faster, and it does not react faster to your buttons.

## Which one to pick
| Mode | What it is like | Needs |
|---|---|---|
| **Off** | What the game draws, nothing added. The least input delay. | Nothing |
| **Homemade ×2** | The lightest on the GPU. It knows how the camera and moving characters move, so edges stay together; fine detail looks less clean than with FSR 3.1. | Nothing |
| **FSR 3.1 ×2** | AMD's frame generation. Cleaner pictures than Homemade, for more GPU time. Hair and thin edges can fray in fast motion. | Nothing |
| **LSFG ×2, ×3, ×4** | Lossless Scaling's frame generation. Up to three made-up pictures per real one, so a low game frame rate can still fill a 120 Hz screen. It works only from the pictures, so fast motion can smear more. | Your own copy of Lossless Scaling: see [Using LSFG](Using-LSFG) |
| **LSFG adaptive** | LSFG that adds as many pictures as each frame needs to fill every screen refresh, whatever the game's frame rate. | The same |

Homemade and FSR 3.1 are told how each moving object moves, which keeps characters from doubling up. That costs a
little GPU time while one of them is on: one or two frames a second on the devices we tested.

### What Homemade is
The Switch game has no frame generation. Homemade is this app's own, made for this game. It reads how the camera and
characters move from the game's own rendering, instead of guessing from the finished pictures, and it adds the HUD
afterwards so text and hearts stay sharp.

## The frame rate limit counts every picture
**Frame rate limit** is the most pictures shown each second, generated ones included. The game draws the limit
divided by the multiplier:

| Limit | Mode | The game draws | You see |
|---|---|---|---|
| 60 | ×2 | 30 | 60 |
| 80 | ×2 | 40 | 80 |
| 120 | ×2 | 60 | 120 |
| 120 | LSFG ×3 | 40 | 120 |
| 120 | LSFG ×4 | 30 | 120 |

If the game cannot reach its share (a busy area, a hot device), you see fewer pictures, still two, three or four per
frame it draws. **LSFG adaptive** instead lets the game draw up to the limit and fills the screen's refreshes from
there.

A lower game frame rate is cooler and quieter, and frame generation hides most of the difference. Below about 30 the
game itself feels sluggish, whatever frame generation shows.

## Input delay
A made-up picture sits between two real ones, so each real picture is shown a little later than without frame
generation: roughly one game frame later. At a game frame rate of 40 that is about 25 ms; at 30, about 33 ms. Most
players do not notice it in exploring and in most fights; if timing a parry feels off, try a higher game frame rate or
**Off**.

## The screen's refresh rate
Each made-up picture needs its own screen refresh. On a 60 Hz screen there is room only for ×2 with the game at 30; at
120 Hz there is room for more. **Screen refresh rate** is under **Settings › Frame rate**.

Some devices drop the screen to 60 Hz by themselves when they get too hot. If the game's frame rate then leaves no
room for a made-up picture, frame generation pauses, and starts again once the screen is back at its full rate. See
[Heat and battery](Heat-and-battery).

## The game's HUD
With **Homemade** or **LSFG**, **Game HUD** chooses how hearts, the map and text look:
- **Real frames** (default): the HUD stays sharp, but moves at the game's own frame rate.
- **Generated**: the HUD moves as smoothly as the world, but moving text can smear.

## When no picture is added
Menus, loading screens and sudden camera cuts (a cutscene changing shot, a fast travel) show the real pictures only. A
made-up picture there would mix two unrelated scenes.
