# FAQ

## Is this an emulator?
No. The game's own code runs directly on your device's processor, which is the same kind of processor as the
Switch's. The app provides what the Switch's system would (files, sound, controllers, graphics), and draws the game's
graphics with Vulkan. That is why it can run well on a handheld that would struggle to emulate a Switch.

## Why only version 1.4.3?
The app changes the game's code in places to make it run on Android and to add settings such as higher frame rates.
Those changes are made for one exact version of the game. Supporting another version would mean finding and checking
every one of them again.

## Does it come with the game?
No. The app holds no game content: no game code, data, keys or firmware. You need your own copy of the game and your
own console's keys. This wiki never says where to get them.

## Is it legal to use?
We cannot give legal advice, and laws differ between countries. The app itself contains nothing from the game, and it
only runs from files you provide.

## Will it work on my phone?
Possibly, if it has a Snapdragon (Adreno) GPU, Android 13 or newer, and a controller. It has run on a Sony Xperia 1 VI,
but with little testing. See [Will it run on my device?](Will-it-run-on-my-device).

## Will other games follow?
Tears of the Kingdom is this project's focus.

## Why is it AGPL-3.0?
Its Vulkan renderer and some other parts started as code from another Android port that is licensed under the
AGPL-3.0, so this project is too. In practice: the source is public, and every release comes with its complete source.
See [Credits and licences](Credits-and-licences).

## Was AI used to make this?
Yes, extensively. See [How this was made](How-this-was-made).

## Something does not work. What now?
Start with [Troubleshooting](Troubleshooting) and [Known issues](Known-issues). If it is not there,
[report it](Reporting-a-bug).
