# QuickDSi Modder

**Version 0.0.2 (beta).** The ready to run macOS app by Austin Brady Pilarski.

QuickDSi Modder gets your SD card ready for Nintendo DSi modding in three steps: check the card, format it if needed, then install everything you need. No tech skills required. It follows the flow of the [dsi.cfw.guide](https://dsi.cfw.guide) guide and downloads each payload from its official source when you deploy.

**Author:** Austin Brady Pilarski

**Community:** [Join our Discord](https://discord.gg/t2C9eqK8FZ) (Quick DSi Modder server).

This repository distributes the compiled application only. The source code is proprietary and is not published here.

## Download

Download **QuickDSi-macOS.zip** from the [latest release](https://github.com/austinbradypilarski/QuickDSiModder-App/releases/latest).

The app is a universal build for Apple Silicon and Intel Macs running macOS 14 (Sonoma) or newer.

## Install

1. **Download** QuickDSi-macOS.zip from the Releases page.
2. **Unzip** the file. You will see **QuickDSi.app**.
3. **Move QuickDSi.app to your Applications folder** (optional, but handy).
4. **Open QuickDSi.app.** The first time, macOS may say the app is from an unidentified developer, because the app is not notarized by Apple. If that happens, open **System Settings**, go to **Privacy & Security**, scroll down, and click **Open Anyway** next to QuickDSi. Then open the app again.

That is it. You do not need Terminal or any extra software.

## Before you start: back up your data

- **Back up your SD card** before formatting. Formatting erases the card. QuickDSi can copy the card's contents to a folder you choose, and it automatically backs up game saves to your Documents folder before a format.
- **Back up your DSi NAND.** After the prepared card boots into TWiLight Menu++, run **dumpTool** and copy the NAND backup somewhere safe before you install Unlaunch. A NAND backup is your recovery path if an install fails.

You are responsible for backing up your own DSi NAND and SD card.

## License

Copyright (c) 2026 Austin Brady Pilarski. All rights reserved.

QuickDSi Modder is proprietary software by Austin Brady Pilarski. You may download and use the compiled application for personal use. You may not redistribute, sell, modify, reverse engineer, or decompile it without written permission from Austin Brady Pilarski.

The application is provided "as is", without warranty of any kind. Use it at your own risk. Nintendo and Nintendo DSi are trademarks of Nintendo. QuickDSi Modder is not affiliated with or endorsed by Nintendo.
