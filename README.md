# Mesa PanVK 26.3.1 Vulkan Driver Plugin for Android (ARM Mali)

Ready-to-install Vulkan driver APK plugin for **Fold Craft Launcher (FCL)** and **Zalith Launcher 2**, built for **ARM Mali GPUs** (including Mali-G615 / G720 / G725 on MediaTek Dimensity chips).

## Features
- Based on **Mesa PanVK v26.3.1 (`795ca7ff`)** for Mali CSF GPUs.
- Packaged as an installable Android APK plugin (no root or manual `.so` replacement required).
- Tested on **POCO X7 Pro (Dimensity 8400-Ultra / Mali-G720)** with **MobileGlues** and shaders in Minecraft 1.20.1 Forge (67 mods) — boosted outdoor shader FPS from ~22–32 to **60+ FPS**.

## Installation
1. Download **`Mesa-PanVK-26.3.1-Mali-Plugin.apk`** from the [Releases](../../releases) tab.
2. Uninstall any previous `PurpleVK` driver plugin if installed (to avoid signature conflict).
3. Install the downloaded APK.
4. Open **FCL** or **Zalith Launcher 2** -> **Render Settings** -> **Vulkan Driver** -> select the installed plugin.

## Credits
- Upstream PanVK Android build: [zenithblue-oss/panvk-kbase](https://github.com)
- Repackaged & signed for FCL / Zalith Launcher 2 by **swayle50**
- 
