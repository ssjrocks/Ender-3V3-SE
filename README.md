# Ender-3 V3 SE community firmware

Creality's Marlin firmware for the **Ender-3 V3 SE**, with features collected from the community forks listed under [Credits](#credits). Download the `.bin` from the [Releases page](https://github.com/ssjrocks/Ender-3V3-SE/releases); see [Installing](#installing).

## What's new in 1.2

> **1.2 is a version-number reset and a small code clean-up, not a feature release.**
> Earlier builds showed "V1.0.9" on the printer while their releases were called 1.0.8 and 1.10. From 1.2 on, the printer (Info screen and `M115`), the Git tag and the release all use the same number. The features are the same as in 1.10.1; the fixes are listed below.

Fixes and clean-up since 1.10.1:

- **Remaining print time:** it was recalculated and redrawn on every pass of the firmware's main loop, which kept the screen's serial line busy, and once a print ran past the slicer's estimate the time wrapped round and showed nonsense (">100H"). It now updates every 20 seconds, counts down from the slicer's estimate, and switches to an estimate from how far through the file the print is when the slicer's time runs out or the file has none.
- **Slicer info reader rewritten** (estimated time, filament used and layer height, shown when you pick a file): it counted every character of a G-code line as a line of its own, missed values written with a space (`; TIME: 1234`), could write past the end of its buffers on long values, and left the file open. Tested on a PC with Cura-style headers, Windows line endings, long thumbnail lines, files without the info and very long values.
- **Bed-level grid, compact view:** offsets of 2.56 mm or more were shown as wrong numbers. Offsets of 10 mm or more now show as `9.9`.
- **Input Shaping menu:** frequencies can be set from 20 to 200 Hz in 0.1 Hz steps. The screen used to show only two digits before the decimal point (no 100 Hz or more), and the shaping buffer was sized for 40 Hz and up, so lower measured values such as 32.7 Hz could lose effect at the highest step rates; it is now sized for 20 Hz (about 5 KB more RAM). `M593 F0` turns shaping off for an axis.
- **Linear Advance:** updated to [queeup's latest backport](https://github.com/queeup-forks/Ender-3V3-SE/commit/513ef7a6883c0ee319bd7bdd44e4a5a7cc883910) from mainline Marlin (October 2024, includes the TMC2208 fix); this repository had an older copy. One Creality-specific line that keeps the extruder position count right is kept.
- **Removed:** pin debugging (`M43`, a developer tool that was left on) and the unused QR-code drawing code. The firmware is 5.4 KB smaller.
- **Build:** the GitHub Actions workflow now builds the right board and attaches the firmware to tagged releases. Creality's `Makefile` is restored (an upload had replaced it and it was then deleted), and `output.map` (a build by-product) is no longer tracked.

## Features

Compared with Creality's stock firmware:

| Feature | What it does | From |
|---|---|---|
| **7×7 bed leveling grid** | Probes 49 points instead of 16. | [aschmitt1909](https://github.com/aschmitt1909/Ender-3V3-SE) (first 7×7 build), ssjrocks |
| **Compact grid view** | Draws the leveling values so that grids up to 10×10 fit on the screen. | [eduard-sukharev](https://github.com/ssjrocks/Ender-3V3-SE/pull/1) |
| **Grid editor remembers the last point** | Editing leveling values starts where you left off instead of the first cell. | [eduard-sukharev](https://github.com/ssjrocks/Ender-3V3-SE/pull/5) |
| **Input Shaping menu** | *Control → Motion → Input Shaping*: X/Y frequency and damping on the screen. Input shaping itself is on in Creality's firmware (42 Hz / 40 Hz); save your values with *Control → Store Settings*. | [eduard-sukharev](https://github.com/ssjrocks/Ender-3V3-SE/pull/2) |
| **Slicer info and remaining time** | Shows estimated time, filament and layer height when you pick a file, and counts the print time down from the slicer's estimate. Works with the header Cura and Creality Print write (Eduard also tested PrusaSlicer); OrcaSlicer writes its estimate at the end of the file in another format and isn't supported. | [eduard-sukharev](https://github.com/ssjrocks/Ender-3V3-SE/pull/4) |
| **Linear Advance** | Enabled with K = 0, which means off until you set it: calibrate K for your filament, then `M900 K<value>` and `M500` (or put `M900` in your slicer's start G-code). | enabled by [TomasekJ](https://github.com/TomasekJ/Ender-3V3-SE); improved version backported by [queeup](https://github.com/queeup-forks/Ender-3V3-SE) |
| **OctoPrint and other hosts** | Host action commands and prompts, automatic position reports, park the head on pause, `M701`/`M702` filament load and unload. | [TomasekJ](https://github.com/TomasekJ/Ender-3V3-SE), [rtorchia](https://github.com/rtorchia/Ender-3V3-SE), ssjrocks |
| **Filament runout sensor** | Enabled (pin reads HIGH when out of filament, internal pull-up). In OctoPrint's runout prompt, *Resume* re-arms the sensor; Creality's code switched the sensor off after the first runout. *Purge More* is still there. | [rtorchia](https://github.com/rtorchia/Ender-3V3-SE); Resume fix: ssjrocks, thanks to Muhammad Salim Ramadhan for the report |
| **Higher temperature limits** | Hotend up to 300 °C (stock 260 °C), bed up to 110 °C (stock 100 °C). Only go above 260 °C with a hotend rated for it, such as the ceramic heater upgrade. | [TomasekJ](https://github.com/TomasekJ/Ender-3V3-SE) |
| **Motion** | Z max speed 20 mm/s (stock 5), Z homing 10 mm/s (stock 4), faster probing moves (XY 200 mm/s, Z 16 mm/s), higher edit limits on the screen, extruder jerk 10 (used by Linear Advance), S-curve acceleration off (this Marlin version doesn't allow it together with Linear Advance). | [TomasekJ](https://github.com/TomasekJ/Ender-3V3-SE), [rtorchia](https://github.com/rtorchia/Ender-3V3-SE), ssjrocks |

## Screenshots

**The 7×7 grid on my printer** (November 2024, an early build before the compact view: the values overflow their cells).

<img src="docs/images/my-ender-7x7-grid-2024.jpg" width="640" alt="Ender-3 V3 SE probing a 7x7 grid"> <img src="docs/images/my-ender-7x7-grid-2024-screen.jpg" width="200" alt="Close-up of the screen while probing">

**Compact grid view** (screenshots by eduard-sukharev from [#1](https://github.com/ssjrocks/Ender-3V3-SE/pull/1)):

| 6×6, original layout | 6×6, compact | 7×7, compact (this firmware) | 10×10, compact |
|---|---|---|---|
| <img src="docs/images/eduard-grid-6x6-original.jpg" width="180"> | <img src="docs/images/eduard-grid-6x6-compact.jpg" width="180"> | <img src="docs/images/eduard-grid-7x7-compact.jpg" width="180"> | <img src="docs/images/eduard-grid-10x10-compact.jpg" width="180"> |

**Input Shaping menu** (eduard-sukharev, [#2](https://github.com/ssjrocks/Ender-3V3-SE/pull/2); taken before 1.2, which shows frequencies with one decimal, e.g. `32.7`):

<img src="docs/images/eduard-motion-menu.jpg" width="240" alt="Motion menu with Input Shaping"> <img src="docs/images/eduard-input-shaping-menu.jpg" width="240" alt="Input Shaping menu">

**Slicer info and remaining time** (eduard-sukharev, [#4](https://github.com/ssjrocks/Ender-3V3-SE/pull/4)):

<img src="docs/images/eduard-file-info.jpg" width="240" alt="File info: estimated time, filament used, layer height"> <img src="docs/images/eduard-print-remaining-time.jpg" width="240" alt="Print screen with remaining time">

## Installing

These steps come from [aschmitt1909's notes](https://github.com/aschmitt1909/Ender-3V3-SE) for this printer:

1. Copy the `.bin` to the SD card and give it a new, unique name, e.g. `fw-1-2-k7q.bin`.
2. Put the card in the printer and switch it on. The update takes about 10 seconds.
3. Run a new auto-level.

## Building

Install [PlatformIO](https://platformio.org/install/cli), then from the repository folder:

```bash
pio run -e STM32F103RET6_creality
```

The firmware is written to `.pio/build/STM32F103RET6_creality/firmware.bin`. Pushing a tag that starts with `v` builds it on GitHub and attaches it to that tag's release.

## Credits

In no particular order: [Creality](https://github.com/CrealityOfficial/Ender-3V3-SE) (the base firmware), the [Marlin](https://github.com/MarlinFirmware/Marlin) team, [TomasekJ](https://github.com/TomasekJ/Ender-3V3-SE), [rtorchia](https://github.com/rtorchia/Ender-3V3-SE), [queeup](https://github.com/queeup-forks/Ender-3V3-SE), [aschmitt1909](https://github.com/aschmitt1909/Ender-3V3-SE), [eduard-sukharev](https://github.com/eduard-sukharev/Ender-3V3-SE), [deadalusai](https://github.com/deadalusai/Ender-3V3-SE) (whose notes these started from) and Muhammad Salim Ramadhan.

---

# Marlin 3D Printer Firmware

![GitHub](https://img.shields.io/github/license/marlinfirmware/marlin.svg)
![GitHub contributors](https://img.shields.io/github/contributors/marlinfirmware/marlin.svg)
![GitHub Release Date](https://img.shields.io/github/release-date/marlinfirmware/marlin.svg)
[![Build Status](https://github.com/MarlinFirmware/Marlin/workflows/CI/badge.svg?branch=bugfix-2.0.x)](https://github.com/MarlinFirmware/Marlin/actions)

<img align="right" width=175 src="buildroot/share/pixmaps/logo/marlin-250.png" />

Additional documentation can be found at the [Marlin Home Page](https://marlinfw.org/).
Please test this firmware and let us know if it misbehaves in any way. Volunteers are standing by!

## Marlin 2.0

Marlin 2.0 takes this popular RepRap firmware to the next level by adding support for much faster 32-bit and ARM-based boards while improving support for 8-bit AVR boards. Read about Marlin's decision to use a "Hardware Abstraction Layer" below.

Download earlier versions of Marlin on the [Releases page](https://github.com/MarlinFirmware/Marlin/releases).

## Example Configurations

Before building Marlin you'll need to configure it for your specific hardware. Your vendor should have already provided source code with configurations for the installed firmware, but if you ever decide to upgrade you'll need updated configuration files. Marlin users have contributed dozens of tested example configurations to get you started. Visit the [MarlinFirmware/Configurations](https://github.com/MarlinFirmware/Configurations) repository to find the right configuration for your hardware.

## Building Marlin 2.0

To build Marlin 2.0 you'll need [Arduino IDE 1.8.8 or newer](https://www.arduino.cc/en/main/software) or [PlatformIO](http://docs.platformio.org/en/latest/ide.html#platformio-ide). Detailed build and install instructions are posted at:

  - [Installing Marlin (Arduino)](http://marlinfw.org/docs/basics/install_arduino.html)
  - [Installing Marlin (VSCode)](http://marlinfw.org/docs/basics/install_platformio_vscode.html).

### Supported Platforms

  Platform|MCU|Example Boards
  --------|---|-------
  [Arduino AVR](https://www.arduino.cc/)|ATmega|RAMPS, Melzi, RAMBo
  [Teensy++ 2.0](http://www.microchip.com/wwwproducts/en/AT90USB1286)|AT90USB1286|Printrboard
  [Arduino Due](https://www.arduino.cc/en/Guide/ArduinoDue)|SAM3X8E|RAMPS-FD, RADDS, RAMPS4DUE
  [ESP32](https://github.com/espressif/arduino-esp32)|ESP32|FYSETC E4, E4d@BOX, MRR
  [LPC1768](http://www.nxp.com/products/microcontrollers-and-processors/arm-based-processors-and-mcus/lpc-cortex-m-mcus/lpc1700-cortex-m3/512kb-flash-64kb-sram-ethernet-usb-lqfp100-package:LPC1768FBD100)|ARM® Cortex-M3|MKS SBASE, Re-ARM, Selena Compact
  [LPC1769](https://www.nxp.com/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/lpc1700-cortex-m3/512kb-flash-64kb-sram-ethernet-usb-lqfp100-package:LPC1769FBD100)|ARM® Cortex-M3|Smoothieboard, Azteeg X5 mini, TH3D EZBoard
  [STM32F103](https://www.st.com/en/microcontrollers-microprocessors/stm32f103.html)|ARM® Cortex-M3|Malyan M200, GTM32 Pro, MKS Robin, BTT SKR Mini
  [STM32F401](https://www.st.com/en/microcontrollers-microprocessors/stm32f401.html)|ARM® Cortex-M4|ARMED, Rumba32, SKR Pro, Lerdge, FYSETC S6
  [STM32F7x6](https://www.st.com/en/microcontrollers-microprocessors/stm32f7x6.html)|ARM® Cortex-M7|The Borg, RemRam V1
  [SAMD51P20A](https://www.adafruit.com/product/4064)|ARM® Cortex-M4|Adafruit Grand Central M4
  [Teensy 3.5](https://www.pjrc.com/store/teensy35.html)|ARM® Cortex-M4|
  [Teensy 3.6](https://www.pjrc.com/store/teensy36.html)|ARM® Cortex-M4|
  [Teensy 4.0](https://www.pjrc.com/store/teensy40.html)|ARM® Cortex-M7|
  [Teensy 4.1](https://www.pjrc.com/store/teensy41.html)|ARM® Cortex-M7|
  Linux Native|x86/ARM/etc.|Raspberry Pi

## Submitting Changes

- Submit **Bug Fixes** as Pull Requests to the ([bugfix-2.0.x](https://github.com/MarlinFirmware/Marlin/tree/bugfix-2.0.x)) branch.
- Follow the [Coding Standards](http://marlinfw.org/docs/development/coding_standards.html) to gain points with the maintainers.
- Please submit your questions and concerns to the [Issue Queue](https://github.com/MarlinFirmware/Marlin/issues).

## Marlin Support

The Issue Queue is reserved for Bug Reports and Feature Requests. To get help with configuration and troubleshooting, please use the following resources:

- [Marlin Documentation](http://marlinfw.org) - Official Marlin documentation
- [Marlin Discord](https://discord.gg/n5NJ59y) - Discuss issues with Marlin users and developers
- Facebook Group ["Marlin Firmware"](https://www.facebook.com/groups/1049718498464482/)
- RepRap.org [Marlin Forum](http://forums.reprap.org/list.php?415)
- [Tom's 3D Forums](https://forum.toms3d.org/)
- Facebook Group ["Marlin Firmware for 3D Printers"](https://www.facebook.com/groups/3Dtechtalk/)
- [Marlin Configuration](https://www.youtube.com/results?search_query=marlin+configuration) on YouTube

## Contributors

Marlin is constantly improving thanks to a huge number of contributors from all over the world bringing their specialties and talents. Huge thanks are due to [all the contributors](https://github.com/MarlinFirmware/Marlin/graphs/contributors) who regularly patch up bugs, help direct traffic, and basically keep Marlin from falling apart. Marlin's continued existence would not be possible without them.

## Administration

Regular users can open and close their own issues, but only the administrators can do project-related things like add labels, merge changes, set milestones, and kick trolls. The current Marlin admin team consists of:

 - Scott Lahteine [[@thinkyhead](https://github.com/thinkyhead)] - USA - Project Maintainer &nbsp; [![Donate](https://api.flattr.com/button/flattr-badge-large.png)](http://www.thinkyhead.com/donate-to-marlin)
 - Roxanne Neufeld [[@Roxy-3D](https://github.com/Roxy-3D)] - USA
 - Keith Bennett [[@thisiskeithb](https://github.com/thisiskeithb)] - USA
 - Victor Oliveira [[@rhapsodyv](https://github.com/rhapsodyv)] - Brazil
 - Chris Pepper [[@p3p](https://github.com/p3p)] - UK
 - Jason Smith [[@sjasonsmith](https://github.com/sjasonsmith)] - USA
 - Luu Lac [[@sjasonsmith](https://github.com/sjasonsmith)] - USA
 - Bob Kuhn [[@Bob-the-Kuhn](https://github.com/Bob-the-Kuhn)] - USA
 - Erik van der Zalm [[@ErikZalm](https://github.com/ErikZalm)] - Netherlands &nbsp; [![Flattr Erik](https://api.flattr.com/button/flattr-badge-large.png)](https://flattr.com/submit/auto?user_id=ErikZalm&url=https://github.com/MarlinFirmware/Marlin&title=Marlin&language=&tags=github&category=software)

## License

Marlin is published under the [GPL license](/LICENSE) because we believe in open development. The GPL comes with both rights and obligations. Whether you use Marlin firmware as the driver for your open or closed-source product, you must keep Marlin open, and you must provide your compatible Marlin source code to end users upon request. The most straightforward way to comply with the Marlin license is to make a fork of Marlin on Github, perform your modifications, and direct users to your modified fork.

While we can't prevent the use of this code in products (3D printers, CNC, etc.) that are closed source or crippled by a patent, we would prefer that you choose another firmware or, better yet, make your own.
