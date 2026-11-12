# Settings explained

Every setting, by tab, with the names the app uses. Change them under **Settings** on the startup screen, or
while playing in the in-game menu (press **Back**, or tap the top-right corner). Settings marked **Quick menu**
are also on the menu's first page.

- **At once:** the change applies while you play.
- **Next start:** the change is saved and applies the next time the game starts.
- **Experimental:** works, but has rough edges; it may change or go away.

_This page is generated from the app's settings list._

## Graphics

### Resolution

**Console mode** · _Next start_

Runs the game as a handheld or as if docked to a TV. Docked looks sharper but works the GPU harder.

Choices: **Handheld** (default) · Docked

**Render resolution** · _Next start_

How detailed the 3D world is before it is fitted to the screen. Lower runs faster and cooler but looks softer. Sizes above the screen look smoother but need far more GPU power and memory.

Choices: 800×450 · 960×540 · 1120×630 · 1280×720 · 1440×810 · **Original** (default) · 1920×1080 (supersampled) · 2136×1200 (supersampled) · 2560×1440 (supersampled)

**Upscaler** · _At once, Quick menu_

How the picture is enlarged to fill the screen. FSR 1, NIS, SGSR and CAS rebuild edges and sharpen in different ways; Lanczos, Bicubic and Bilinear go from sharp to soft without extra sharpening; Nearest shows the pixels. MMPX, Super-xBR and ScaleFX come from pixel art and give a flatter, painted look. This only matters in handheld mode.

Choices: **FSR 1** (default) · NIS · SGSR · CAS · Lanczos · Bicubic · Bilinear · Nearest · MMPX · Super-xBR · ScaleFX

**Sharpening** · _At once_

How crisp FSR 1 makes the picture. Stronger looks more detailed, but jagged edges stand out more; Off leaves the upscaled picture as it is. Shown only while **Upscaler** is **FSR 1**.

Choices: Strongest · **Strong** (default) · Medium · Light · Soft · Off

**ScaleFX size** · _At once_

How large ScaleFX draws the picture before it is fitted to the screen: the screen's own size, or 2× or 3× the game's picture (in handheld, 2560×1440 or 3840×2160). Screen size is the cheapest and suits most screens; 2× and 3× draw at a fixed size and then stretch or shrink it to fit, which costs more GPU time. Shown only while **Upscaler** is **ScaleFX**.

Choices: **Screen size** (default) · 2× · 3×

### Smoothing

**Anti-aliasing** · _At once, Quick menu_

Smooths jagged edges in the world and leaves the HUD sharp. SMAA suits most players. SMAA T2x also calms flickering far-away edges, but fast movement can leave a faint trail. T2x needs docked mode; in handheld it acts like SMAA.

Choices: **Off** (default) · SMAA · SMAA T2x

**SMAA quality** · _At once_

How hard SMAA looks for edges. High is enough for most scenes. Ultra finds fainter edges for a small GPU cost. Shown only while **Anti-aliasing** is **SMAA** or **SMAA T2x**.

Choices: **High** (default) · Ultra

**Temporal upscaling** · _Next start, Experimental_

Builds each frame from several smaller ones, which smooths far-away edges better than SMAA and replaces it. Lights can shimmer, fast characters can smear, and it costs a lot of GPU time. Shown only while **Console mode** is **Docked**.

Choices: **Off** (default) · Arm ASR

### Detail

**Texture filtering** · _At once_

Keeps the ground and walls sharp when you see them at a shallow angle. Higher looks sharper and costs a little GPU time.

Choices: **Original** (default) · Off · 4× · 8× · 16×

**Shadow quality** · _Next start_

How sharp the sun’s shadows are, especially leaves on the ground. Higher values cost very little.

Choices: **720 (original)** (default) · 1024 · 1440 · 2048

**Shadow distance** · _Next start_

How far away the sun casts shadows. Near and Medium drop the shadows of distant hills and trees and lighten the load a little. Close shadows do not change.

Choices: **Far (original)** (default) · Medium · Near

## Frame rate

### Speed

**Frame rate limit** · _At once, Quick menu_

The most pictures shown each second, counting generated ones. A lower limit saves power and heat. The game always runs at normal speed.

Choices: 30 · 40 · 45 · 60 · 70 · 80 · 90 · 100 · 110 · **120** (default)

**Screen refresh rate** · _At once_

How often the screen updates. 120 Hz looks smoother when the frame rate is uneven. 60 Hz saves power. Some devices drop the screen to 60 Hz by themselves when they get very hot.

Choices: **120 Hz** (default) · 60 Hz

### Frame generation

**Frame generation** · _At once, Quick menu_

Adds pictures between the ones the game draws, so motion looks smoother, with a little more input delay. Homemade is the lightest. FSR 3.1 looks better. LSFG needs your Lossless.dll, chosen in Tools > Lossless Scaling on the startup screen. Generation pauses if heat drops the screen to 60 Hz.

Choices: **Off** (default) · Homemade ×2 · FSR 3.1 ×2 · LSFG ×2 · LSFG ×3 · LSFG ×4 · LSFG adaptive

The LSFG choices appear once you have set up [Lossless Scaling](Using-LSFG).

**Game HUD** · _At once_

How the game’s HUD looks with frame generation. Real frames stays sharp but moves at the game’s frame rate. Generated moves smoothly, but moving text can smear. Shown only while **Frame generation** is **Homemade ×2**, **LSFG ×2**, **LSFG ×3**, **LSFG ×4** or **LSFG adaptive**.

Choices: **Real frames** (default) · Generated

**LSFG flow scale** · _At once_

How closely LSFG follows motion. Lower uses less GPU time, but fast motion looks blurrier. Shown only while **Frame generation** is **LSFG ×2**, **LSFG ×3**, **LSFG ×4** or **LSFG adaptive**.

Choices: Full · **0.75** (default) · 0.5 · 0.25

**LSFG performance mode** · _At once_

A lighter version of LSFG. It uses less GPU time but shows slightly more visual errors. Shown only while **Frame generation** is **LSFG ×2**, **LSFG ×3**, **LSFG ×4** or **LSFG adaptive**.

Choices: **On** (default) · Off

### Advanced

**Frame rate mode** · _Next start_

Up to the limit lets the game run as fast as the frame rate limit allows. Original keeps the Switch’s 30 to 40 frames per second.

Choices: **Up to the limit** (default) · Original (30–40)

**Even frame pacing** · _Next start, Experimental_

Gives every frame the same time on screen. This can look steadier, but it adds input delay.

Choices: **Off** (default) · On

## Controls

### Buttons

**Button mapping** · _Quick menu_

Choose which button does each action, such as jumping or attacking. Menu buttons follow Face buttons instead.

**Face buttons** · _At once_

How A, B, X and Y match the Switch’s. By position uses the same places as a Switch, so the right-hand button is A. By label uses the letter printed on each button.

Choices: By position · **By label** (default)

**Button letters** · _Next start_

Which button symbols the game shows in its prompts. This changes the pictures only, never what a button does.

Choices: **Xbox** (default) · Switch · PlayStation

### Motion

**Motion controls** · _At once_

Aim by tilting the device, like the gyro controls on a Switch.

Choices: **On** (default) · Off

## System

### Sound

**Volume** · _At once, Quick menu_

The game’s volume. The game is muted while this menu is open.

Choices: **100 %** (default) · 80 % · 60 % · 40 % · 20 % · Muted

### Performance overlay

**Show frame rate** · _At once, Quick menu_

Shows the frame rate on screen, counting every picture shown.

Choices: **Off** (default) · On

**Show frame time** · _At once_

Shows how long each frame takes, with a small graph. Red bars are too slow for 60 frames per second.

Choices: **Off** (default) · On

**Show screen refresh rate** · _At once_

Shows how often the screen is updating right now. Some devices drop it to 60 Hz when they get very hot.

Choices: **Off** (default) · On

**Show temperature** · _At once_

Shows the hottest of the CPU and GPU temperatures. Many devices slow themselves down when they get very hot.

Choices: **Off** (default) · On

**Show shader activity** · _At once_

Shows how many shaders are being built right now. A stutter while this is above zero is a shader being built.

Choices: **Off** (default) · On

**Show graphics driver** · _At once_

Shows the graphics driver and its version.

Choices: **Off** (default) · On

**Overlay corner** · _At once_

Which corner of the screen the performance overlay sits in.

Choices: **Bottom left** (default) · Bottom right · Top left · Top right

### Device

**GPU driver** · _Startup screen only_

The graphics driver the game uses: your device’s own, the bundled Turnip driver for Adreno GPUs, or one from a .zip made for emulators. Each keeps its own shader cache.

**Power hints** · _Next start_

Tells Android how long each frame takes, so it raises the CPU speed only as far as needed. This saves power and heat.

Choices: **On** (default) · Off

### Support

**Bug report recording** · _At once_

Keeps a video of the last 30 seconds, so a bug report can include it, even after a crash. It uses about 45 MB of storage and a little GPU time.

Choices: **Off** (default) · On
