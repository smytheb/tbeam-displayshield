# Meshtastic T-Beam Display Shield Firmware

Custom Meshtastic firmware build for the **LilyGo T-Beam** with the **T-Beam TFT Shield v1.0** (2.33" capacitive touch color LCD).

The official Meshtastic web flasher does not include the `tbeam-displayshield` variant, so this repo provides pre-compiled binaries and the patches needed to build from source.

## Hardware

| Component | Details |
|-----------|---------|
| **Board** | LilyGo T-Beam (ESP32 + SX1262/SX1276) |
| **Display Shield** | T-Beam-Shield-V1.0 |
| **Display** | ST7796 IPS TFT, 222x480, 2.33", 16-bit color |
| **Touch** | CST226SE capacitive touch controller |
| **Sensor Slot** | Expandable 9-axis sensor module (MPU9250/ICM20948 compatible) |

### Display Shield Pin Mapping

| Function | GPIO |
|----------|------|
| TFT MOSI | 14 |
| TFT SCLK | 15 |
| TFT CS | 25 |
| TFT DC | 13 |
| TFT RST | 2 |
| TFT Backlight | 4 |
| Touch SDA | 21 (shared I2C) |
| Touch SCL | 22 (shared I2C) |

## Firmware

- **Base:** Meshtastic 2.7.23 (develop branch, commit `34aa5e9`)
- **Variant:** `tbeam-displayshield` (defines `USE_ST7796`)
- **Patches applied:** Screen rotation fix for `display.flip_screen` support (see below)

## Patches

The stock `tbeam-displayshield` variant has a bug where `display.flip_screen = true` mirrors the screen instead of rotating it 180 degrees. This repo includes two patches that fix this:

### `patches/st7796-rotate180.patch`

Adds a `rotate180()` method to the ST7796 SPI driver (`ST7796Spi.h`). This sets the MADCTL register to `MV` only (row/column swap without mirroring), which produces a true 180-degree rotation from the default orientation.

**MADCTL reference for the ST7796 in this driver:**

| Method | MADCTL Flags | Effect |
|--------|-------------|--------|
| Default (init) | MV + MY | Landscape, Y-mirrored |
| `mirrorScreen()` | MV + MX + MY | Landscape, both axes mirrored (default when `flip_screen=false`) |
| `flipScreenVertically()` | MV + MX | Landscape, X-mirrored |
| `rotate180()` (new) | MV | Landscape, no mirroring (180 from mirrorScreen) |

### `patches/screen-rotation-fix.patch`

Modifies `src/graphics/Screen.cpp` to call `rotate180()` on the ST7796 display when `config.display.flip_screen` is set to `true`.

## Pre-compiled Binaries

Pre-built firmware is in the `bin/` directory:

| File | Use |
|------|-----|
| `firmware-tbeam-displayshield-*.factory.bin` | Full flash image (includes bootloader + partitions). Flash at offset `0x0`. |
| `firmware-tbeam-displayshield-*.bin` | App-only image. Flash at offset `0x10000` (for OTA or app-only updates). |

### Flashing with esptool

```bash
# Install esptool if needed
pip install esptool

# Full flash (recommended for first install)
esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 921600 \
  write_flash 0x0 bin/firmware-tbeam-displayshield-2.7.23.34aa5e9.factory.bin

# After flashing, set flip_screen if your shield is mounted with USB on the right:
pip install meshtastic
meshtastic --port /dev/ttyUSB0 --set display.flip_screen true
```

### Flashing with PlatformIO (if building from source)

```bash
pio run -e tbeam-displayshield -t upload --upload-port /dev/ttyUSB0
```

## Building from Source

### Prerequisites

- Python 3.9+
- Git
- PlatformIO Core (CLI)

### Steps

```bash
# 1. Install PlatformIO
python3 -m venv .pio-venv
source .pio-venv/bin/activate
pip install platformio

# 2. Clone Meshtastic firmware
git clone --depth 1 https://github.com/meshtastic/firmware.git firmware-src
cd firmware-src
git submodule update --init --depth 1

# 3. Apply patches

# ST7796 driver patch (adds rotate180 method)
# The library is downloaded on first build, so build once first:
pio run -e tbeam-displayshield

# Then apply the driver patch:
patch -p1 -d ".pio/libdeps/tbeam-displayshield/ESP8266 and ESP32 TFT driver for st7796 displays" \
  < ../patches/st7796-rotate180.patch

# Screen.cpp patch (calls rotate180 when flip_screen is true)
patch -p1 < ../patches/screen-rotation-fix.patch

# 4. Rebuild with patches
pio run -e tbeam-displayshield

# 5. Flash
pio run -e tbeam-displayshield -t upload --upload-port /dev/ttyUSB0
```

The compiled binary will be at:
`.pio/build/tbeam-displayshield/firmware-tbeam-displayshield-*.factory.bin`

### Build Output

```
RAM:   [=         ]   8.6% (used 112204 bytes from 1310720 bytes)
Flash: [========= ]  90.1% (used 2184125 bytes from 2424832 bytes)
```

## Post-Flash Configuration

After flashing, configure the device via the Meshtastic CLI:

```bash
pip install meshtastic

# Set display rotation (if shield is mounted with USB on the right)
meshtastic --port /dev/ttyUSB0 --set display.flip_screen true

# Set node name
meshtastic --port /dev/ttyUSB0 --set-owner "My Node" --set-owner-short "MyNd"

# Set region (required)
meshtastic --port /dev/ttyUSB0 --set lora.region US

# Set Bluetooth to fixed PIN for phone pairing
meshtastic --port /dev/ttyUSB0 --set bluetooth.mode FIXED_PIN --set bluetooth.fixed_pin 123456
```

All user configuration (name, channels, keys, position, etc.) is stored in device NVS, not in the firmware binary. The pre-compiled binary contains no personal settings.

## Notes

- The T-Beam Shield repurposes GPIO 4 (normally an LED) for the TFT backlight and GPIO 13 (normally ext notification) for TFT DC. External notification and the LED are unavailable when the shield is attached.
- The sensor expansion slot on the back of the shield supports I2C 9-axis IMUs at address `0x68` (MPU9250, ICM20948). The ICM20948 is pin-compatible. Meshtastic does not currently use accelerometer data beyond screen wake-on-motion.
- Touch IRQ (GPIO 35) is disabled in the current firmware (`TOUCH_IRQ = -1`) due to a library bug. Touch still works via polling.
- The serial port may appear as `/dev/ttyUSB0` (CP2102) or `/dev/ttyACM0` (CDC) depending on the T-Beam revision.

## License

Patches are provided under the same MIT license as the Meshtastic firmware and the ST7796 display driver library.
