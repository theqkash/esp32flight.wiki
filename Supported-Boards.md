# Supported Boards

Fourteen board configurations run esp32flight. The Waveshare 800x480 family and the Guition share a single auto-detecting binary; everything else has a dedicated build.

| Board | Screen | Flash file | Notes |
|---|---|---|---|
| Waveshare ESP32-S3-Touch-LCD-7 | 7" 800x480 | `esp32flight-vX.Y.Z-full.bin` | The original target, best tested |
| Waveshare ESP32-S3-Touch-LCD-4.3 / 4.3B / 5 | 4.3-5" 800x480 | `esp32flight-vX.Y.Z-8mb-full.bin` | 8 MB (N8R8) units; 16 MB units take the standard file |
| Waveshare ESP32-S3-Touch-LCD-7B | 7" 1024x600 | `esp32flight-vX.Y.Z-7b-full.bin` | Sharpest panel, real brightness control |
| Waveshare ESP32-S3-Touch-LCD-7C / 7C BOX | 7" 800x480 | `esp32flight-vX.Y.Z-7c-full.bin` | Boxed: enclosure, battery, audio hardware |
| Guition JC8048W550 | 5" 800x480 | `esp32flight-vX.Y.Z-guition-full.bin` | Budget option (~$15) |
| Sunton ESP32-4827S043 (C) | 4.3" 480x272 | `esp32flight-vX.Y.Z-sunton43-full.bin` | Capacitive touch; UI downscales cleanly |
| Sunton ESP32-4827S043R | 4.3" 480x272 | `esp32flight-vX.Y.Z-sunton43r-full.bin` | Resistive touch (XPT2046) variant |
| Sunton ESP32-8048S070 + clones | 7" 800x480 | `esp32flight-vX.Y.Z-sunton70-full.bin` | Community bench-tuned colors and centering |
| Elecrow CrowPanel 5.0 | 5" 800x480 | `esp32flight-vX.Y.Z-crowpanel-full.bin` | 4 MB class: no OTA, logos on demand |
| Elecrow CrowPanel 7.0 + Amazon 7" rebrands | 7" 800x480 | `esp32flight-vX.Y.Z-crowpanel70-full.bin` | 4 MB class; most unbranded Amazon 7" HMI boards |
| BigTreeTech Panda Touch | 5" 800x480 | `esp32flight-vX.Y.Z-pandatouch-full.bin` | Replaces the Bambu-remote firmware; battery inside |
| Elecrow CrowPanel Advance 7.0 (V1.2+) | 7" 800x480 | `esp32flight-vX.Y.Z-crowpaneladv70-full.bin` | 16 MB, real brightness control |
| M5Stack Tab5 | 5" 1280x720 | `esp32flight-vX.Y.Z-tab5-full.bin` | ESP32-P4, portable form factor |
| Guition JC8012P4A1 | 10.1" 1280x800 | `esp32flight-vX.Y.Z-jc10-full.bin` | ESP32-P4, panel V1; V2 build on the test page |
| Elecrow CrowPanel Advanced 10.1 P4 | 10.1" 1024x600 | test page only | ESP32-P4, new in 0.4.7, awaiting a hardware report |

The [browser flasher](https://theqkash.github.io/esp32flight/) has one button per board and picks the right files for you. The `-ota.bin` files are for updating an already-running device from its web panel; see [Updating](Updating).

## Waveshare ESP32-S3-Touch-LCD-7

ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM), 800x480 RGB LCD (ST7262), GT911 capacitive touch. Powered over USB-C.

- All 1329 airline logos, all country flags, airports and runways are bundled in flash.
- Recommended printable case: [Waveshare 7inch display case on Printables](https://www.printables.com/model/1425850-waveshare-esp32-s3-7inch-capacitive-touch-display).
- The backlight sits on an IO-expander pin, so it is on/off only: night mode and the screen switch turn it off, the brightness slider does not apply.
- Since 0.4.7 the backlight stays dark until the first frame is drawn, so there is no white flash at boot.

## Waveshare ESP32-S3-Touch-LCD-4.3 and 4.3B

The same electronics and pinout as the 7" board in a smaller panel. Most units ship with an 8 MB flash module (WROOM-1 N8R8), so they take the `-8mb` build: it bundles the ~330 most common airline logos and fetches the rest on demand from the [esp32flight-logos](https://github.com/theqkash/esp32flight-logos) repo.

If your 4.3 unit happens to have 16 MB flash (check with `esptool.py flash_id`), the standard build works too and bundles everything.

## Guition JC8048W550

A 5" 800x480 board of the same ESP32-S3 class with GT911 touch, usually the cheapest way to run esp32flight. Support came from a community-contributed pinout. Detected automatically at boot by the same binary family, but flash the `-guition` file: the touch controller orientation differs from the Waveshare boards.

## Waveshare ESP32-S3-Touch-LCD-7B

The higher-resolution 7" variant: 1024x600 (ST7262 panel, GT911 touch) with a CH32V003 helper microcontroller that gives it something the rest of the family lacks, true PWM backlight brightness.

- Needs its own build (`-7b` files); the 800x480 binary shows a scrambled picture on it.
- Uses the large type tier on the flight card (0.4.7).
- The Printables case for the Waveshare 7 fits the 7B as well.
- 0.4.7 fixed the long-uptime issues reported in issue #35: vanishing logos, empty airspace layer, a picture shifted up with lines after a while, and a map that could stay black after leaving and returning to it.

## Waveshare ESP32-S3-Touch-LCD-7C / 7C BOX

The boxed 7": the classic 800x480 panel family in an enclosure with a battery, speakers, microphones (ES8389 codec) and isolated IO on a terminal block. 32 MB flash on board; the firmware uses the standard 16 MB layout for now, and the audio hardware is not used by the radar yet.

## Sunton ESP32-4827S043 (C and R)

The Guition's low-res sibling: 4.3" 480x272, same pins. The capacitive "C" and resistive "R" (XPT2046 over the SD-card SPI bus) variants each have their own build; "N"/no-touch units are not supported. The UI renders its 800x480 design proportionally downscaled. Community-contributed.

## Sunton ESP32-8048S070 and its clones

The 7" Sunton and the unbranded AliExpress/Amazon boards built on the same design. Colors (R/B bus halves) and the display window were bench-tuned by a community owner - the shipping pin map is hardware-confirmed.

## Elecrow CrowPanel 5.0 and 7.0

Elecrow's HMI panels and, in the 7.0's case, most of the unbranded 7" Amazon boards (they are rebrands - the module marking N4R8 gives them away). The N4R8 module means the 4 MB flash class: a single app slot, **no OTA** (update via the browser flasher, settings survive), and a logo-less asset set with logos fetched on demand.

**Unbranded 7" board and not sure if it is a Sunton clone or a CrowPanel rebrand?** Read the metal ESP32 module: `N16R8` = Sunton build, `N4R8` = CrowPanel 7.0 build. A wrong pick costs nothing - the screen stays black, flash the other file.

## BigTreeTech Panda Touch

BTT's Bambu-printer pendant is a regular ESP32-S3 smart display underneath (5" 800x480, GT911, battery), with the pin map published in BTT's own SDK. Flashing esp32flight **replaces the stock Bambu-remote firmware** - back it up first (`esptool.py --chip esp32s3 read_flash 0 0x1000000 backup.bin` restores it later). Like the 7B, the panel needs the memory buses at 120 MHz; the shipped build carries that.

## Elecrow CrowPanel Advance 7.0

The newer Advance series (DIS02170A, hardware V1.2 and later): 16 MB flash, so OTA works, and real backlight dimming through its STC8 helper MCU. V1.0/V1.1 boards use a different display path and are not covered.

## M5Stack Tab5

A very different animal: ESP32-P4 (not S3), 5" 1280x720 IPS panel, battery-powered portable form factor.

- Needs the `-tab5` build; this is a different chip family, so it is flashed with `--chip esp32p4` and the bootloader sits at `0x2000` (the browser flasher handles this for you).
- Wi-Fi is provided by an on-board C6 co-processor.
- Three display generations exist in the wild (ILI9881C + GT911, ST7123, ST7121); the firmware detects yours at boot.

## Guition JC8012P4A1

The biggest screen of the fleet: a 10.1" 800x1280 MIPI-DSI panel (the UI runs landscape at 1280x800) on an ESP32-P4 with an ESP32-C6 for Wi-Fi. Touch uses a clean-room GSL3680 driver.

- Two panel revisions exist with different glass: **V1** (rear-case batch up to 2627) is hardware-confirmed and on the flasher; **V2** (batch 2628 and newer) has its own build on the [test page](https://theqkash.github.io/esp32flight/beta.html).

## Elecrow CrowPanel Advanced 10.1 ESP32-P4 (test build)

1024x600 EK79007 MIPI-DSI panel, GT911 touch, ESP32-C6 for Wi-Fi, built from Elecrow's schematic and examples. It is on the [test page](https://theqkash.github.io/esp32flight/beta.html) until an owner confirms it on hardware. Board revisions V1.1 and V1.2 are covered; V1.0 wires the Wi-Fi chip differently.

## Something else?

Boards not listed here will not work out of the box: RGB panel timings, touch controllers and helper chips differ. If you want to try porting, `main/waveshare_rgb_lcd_port.c` contains all board definitions and the [issues](https://github.com/theqkash/esp32flight/issues) are a good place to ask. Community pinouts have been merged before.
