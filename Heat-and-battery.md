# Heat and battery

This page has tips for keeping the device cool and the battery going. Tears of the Kingdom keeps a handheld's CPU and
GPU busy, so long sessions can warm it up.

> **Tested on few devices.** What follows comes mostly from the AYN Odin 3, with some time on the AYN Thor. Every device
> handles heat in its own way, so yours may behave differently. If it does, a
> [device report](Will-it-run-on-my-device) helps other players.

## What a hot device may do
- **Lower the screen's refresh rate.** Some devices drop the screen to 60 Hz when they get too hot. Motion then looks a
  little less smooth, and [frame generation](Frame-generation#the-screens-refresh-rate) may pause until the screen is
  back at its full rate.
- **Slow itself down.** Most devices lower their CPU and GPU speed once they pass a temperature limit, and the frame
  rate falls with them. On the Odin 3 this starts at around 95 °C.

To watch for both, turn on **Show temperature** and **Show screen refresh rate** under **Settings › System ›
Performance overlay**.

## Staying cooler
These are the settings that helped most on the devices we tried:
1. **A lower frame rate limit.** The device works only as hard as the limit asks. With
   [frame generation](Frame-generation), a game frame rate of 30 or 40 can still fill a 120 Hz screen.
2. **A lower Render resolution** (**Settings › Graphics**). The world looks softer, and the GPU has less to do.
3. **Console mode: Handheld.** Docked mode draws more and works the GPU harder.
4. **Screen refresh rate: 60 Hz** if you do not use frame generation above 60.
5. **Power hints: On** (the default, **Settings › System**). This lets Android raise the CPU speed only as far as each
   frame needs.

If your device has a fan or a performance mode in its own settings, a stronger fan may keep it cooler for longer, at
the cost of noise.

**A lower CPU speed, if your device lets you set one.** On the devices we tested, the game is usually limited by the
GPU, not the CPU, so the CPU has time to spare. Lowering only the CPU's top speed, and leaving the GPU alone, can make
the device cooler and quieter at about the same frame rate. Busy towns lean on the CPU the most, so check one after each
step down. Some handhelds offer CPU speed limits in their performance settings or in a companion app. On the Odin 3,
capping the CPU about a quarter below its top speed kept the frame rate on Great Sky Island the same, cost a town about
1%, and ran the CPU almost 20 °C cooler.

## Battery
Settings that keep the device cooler usually make the battery last longer too. Some devices also run slower while
charging, because charging adds heat: on the AYN Thor we saw lower frame rates while it charged.
