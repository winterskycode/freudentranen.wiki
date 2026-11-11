# Credits and licences

This port stands on other people's work. Every component in the app is listed here, with its licence and what it
does; the app shows the same list, with each licence's full text, under **Tools › Licences** on the startup
screen.

## This app
The app is distributed under the **AGPL-3.0**, because its Vulkan renderer, GPU driver loader and the code
rewriter's Android target started as code from the D2R Android port, which is AGPL-3.0. The repository's
[NOTICE](https://github.com/winterskycode/freudentranen/blob/main/NOTICE) says what came from where and what was
changed.

Each release on the [Releases](https://github.com/winterskycode/freudentranen/releases) page comes with its
complete source (`totk-<version>-source.tar.xz`), as the AGPL-3.0 requires: this repository at that version and
the exact sources of everything it builds.

## What it is built on

| Component | Licence | What it does here |
|---|---|---|
| D2R Android port | AGPL-3.0 | By ImL1s (aa22396584). The Vulkan renderer and the GPU driver loader started as a copy of its code (2026-10-20) and have been changed since. |
| d2r-android | MIT | By sydeEvans. The Android port of d2r-mobile that the D2R Android port imported; part of the renderer descends from it. |
| MacNativeGames | MIT | The native runtime the port is built on: loader, Horizon services, audio and the game's patches. |
| D2R mobile graphics (d2r_gfx) | MIT; deko3d parts zlib | From jhaizhou's d2r-mobile, by way of MacNativeGames: the NVN graphics layer and texture conversion. |
| nvn.h | MIT | By h1k421: the declarations of the Switch graphics API that the graphics layer implements. |
| bcdec | MIT or Unlicense | Decoding block-compressed textures. |
| MacNativeGames third-party notices | MIT | Code in the runtime derived from AMD FidelityFX, nxnative and Ryujinx's audio renderer. |
| Ryujinx shader translator | MIT | Translates the game's shaders for Vulkan (libtotk_xlate.so). |
| totk-pc-recomp | MIT | By Valiantsin Dzerakh, its per-object motion vectors by DizzyMan1337: the shader translator's last-frame position and the object motion for frame generation and upscaling follow it. |
| .NET runtime | MIT | The runtime compiled into the shader translator (NativeAOT). |
| Mesa (Turnip) | MIT; some parts Apache-2.0 or BSL-1.0 | The bundled Turnip Vulkan driver for Adreno GPUs (libvulkan_freedreno.so), with this project's fixes. |
| libadrenotools | BSD-2-Clause | Loads the bundled or an installed GPU driver. |
| liblinkernsbypass | BSD-2-Clause | Part of libadrenotools' hooks: loads the driver outside Android's library namespaces. |
| Dear ImGui | MIT | The in-game menu. |
| lsfg-vk | MIT | Frame generation (the LSFG framegen library; the player's own Lossless Scaling shaders are not part of the app). |
| volk | MIT | Vulkan function loading for frame generation. |
| DXVK's DXBC compiler | zlib | Translates the shaders of the player's own Lossless.dll for Vulkan, on the device (libtotklsfg.so). Taken out of DXVK by the dxbc project. |
| SPIR-V headers | MIT-style (Khronos) | By The Khronos Group: spirv.hpp and GLSL.std.450.h, part of the DXBC compiler. Both carry this licence. |
| pe-parse | MIT | Reads the resources of the player's own Lossless.dll (libtotklsfg.so). |
| AMD FidelityFX Super Resolution 1 | MIT | The FSR 1 upscaler and sharpening. |
| Snapdragon Game Super Resolution 1 | BSD-3-Clause | By Qualcomm: the SGSR upscaler. |
| MMPX | MIT | By Morgan McGuire and Mara Gagiu: the MMPX upscaler. |
| NVIDIA Image Scaling | MIT | By NVIDIA: the NIS upscaler. |
| AMD FidelityFX CAS | MIT | By AMD: the CAS upscaler. |
| Super-xBR | MIT | By Hyllian: the Super-xBR upscaler. |
| ScaleFX | MIT | By Sp00kyFox: the ScaleFX upscaler. |
| AMD FidelityFX SDK (FSR 3.1) | MIT | The FSR 3.1 frame generation: frame interpolation and optical flow. |
| Arm Accuracy Super Resolution | MIT | Temporal upscaling (Arm ASR). |
| SMAA | MIT | Anti-aliasing. |
| Capstone | BSD-3-Clause; LLVM parts NCSA | By Nguyen Anh Quynh: decodes the game's code in the code rewriter (port/android/setup/patcher). Listed once libtokpatcher.a is built into the APK. |
| RenderDoc in-application API | MIT | The frame capture hook for debugging (the header's licence). |
| Opus | BSD-3-Clause | Audio decoding. |
| libvpx | BSD-3-Clause | Video playback for the game's cutscenes. |
| Zstandard | BSD-3-Clause | Decompression of the game's files and the mod installer. |
| LLVM C++ runtime (libc++) | Apache-2.0 WITH LLVM-exception | The C++ standard library, linked into the native libraries by the Android NDK. |
| Figtree | SIL Open Font License 1.1 | The startup screen's text font. |
| Marcellus SC | SIL Open Font License 1.1 | The startup screen's title font. |
| Noto Sans CJK | SIL Open Font License 1.1 | By Adobe. In the place of the console's shared fonts, cut down to the characters the game takes from them: accented letters, punctuation, signs and kana in the Chinese and Korean text. The Bold's letters also mark the L and R keys of the PlayStation button icons. |

_This page is generated from the app's licence list._

Not affiliated with Nintendo. The Legend of Zelda and Nintendo Switch are trademarks of Nintendo.
