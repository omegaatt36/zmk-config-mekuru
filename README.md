# Mekuru

A two-button BLE HID page-turner built on the Seeed XIAO nRF52840 and ZMK firmware, designed for Android and Kobo e-readers.

## Hardware

| Component | Detail |
|-----------|--------|
| MCU | Seeed Studio XIAO nRF52840 |
| Firmware | ZMK (user config repo) |
| Shield | `mekuru` |
| Board target | `xiao_ble//zmk` |

### GPIO Pinout

| Pin | nRF52840 | Function |
|-----|----------|----------|
| D0 | P0.02 | Left MX switch → Arrow Left |
| D1 | P0.03 | Right MX switch → Arrow Right |
| D2 | P0.28 | Flush button → Clear all BT bonds |
| RST | — | Hardware reset (short to GND) |

All switches connect pin to GND when pressed (active-low). Internal pull-ups are enabled; no external resistors are needed.

## Features

- **BLE HID** — pairs with any BT HID host (Android, Kobo, iOS, desktop)
- **Anti-repeat macros** — `macro_tap` sends key-down + key-up immediately, preventing OS auto-repeat when a button is held
- **Deep sleep (nRF52840 SYSTEM OFF)** — enters SYSTEM OFF ~310 s after the last keypress; any button press cold-boots the device
- **Battery level reporting** — BLE battery service exposed to the host
- **BT bond clear** — dedicated flush button wipes all stored BT bonds

## Project Structure

```
mekuru/
├── .github/workflows/build.yml          # GitHub Actions CI (ZMK build-user-config)
├── build.yaml                           # Board/shield matrix
├── config/
│   ├── west.yml                         # ZMK revision pin (main branch)
│   ├── zephyr/module.yml                # Zephyr module declaration
│   ├── mekuru.conf                      # User-level Kconfig overrides
│   ├── mekuru.keymap                    # Key bindings and macros
│   └── boards/shields/mekuru/
│       ├── Kconfig.shield               # Shield detection
│       ├── Kconfig.defconfig            # Shield name
│       ├── mekuru.conf                  # Shield-level Kconfig defaults
│       └── mekuru.overlay               # Devicetree: kscan GPIO matrix
└── README.md
```

## Building

Firmware is built automatically by GitHub Actions on every push and pull request. The workflow uses the official ZMK `build-user-config` reusable workflow.

To trigger a build manually, go to **Actions → Build → Run workflow**.

The build artifact is a `.uf2` file ready to flash via UF2 bootloader or SWD.

### Local Build (west)

```sh
west init -l config
west update
west build -s zmk/app -b xiao_ble//zmk -- -DSHIELD=mekuru \
    -DZMK_CONFIG="$(pwd)/config"
```

## Flashing

### UF2 Bootloader

Double-tap the reset button to enter bootloader mode. A USB mass-storage device appears. Copy the `.uf2` file onto it.

### SWD (Debug Mate / probe-rs)

Use probe-rs 0.24.0. Later versions have a bug with dual CMSIS-DAP interfaces.

```sh
# Download firmware
probe-rs download --chip nRF52840_xxAA --probe 0d28:0204 zmk.uf2

# Reset to run (required; probe leaves the target halted after download)
probe-rs reset --chip nRF52840_xxAA --probe 0d28:0204
```

`--probe 0d28:0204` selects the CMSIS-DAP v2 bulk interface. Debug Mate exposes two CMSIS-DAP interfaces (v1 HID + v2 bulk); the v2 interface must be specified explicitly.

#### Recovering a Corrupt UF2 Bootloader

If the UF2 bootloader is damaged, re-flash the Adafruit nRF52840 bootloader hex via SWD:

```sh
probe-rs download --chip nRF52840_xxAA --probe 0d28:0204 \
    update-xiao_nrf52840-bootloader-0.9.2-41-adafruit.hex
probe-rs reset --chip nRF52840_xxAA --probe 0d28:0204
```

## Power Management

ZMK deep sleep maps directly to nRF52840 **SYSTEM OFF** — the lowest power state, where RAM is retained but the CPU and all peripherals are powered down.

| Phase | Timeout | Description |
|-------|---------|-------------|
| Active → Idle | 10 s | ZMK enters idle after 10 s of inactivity |
| Idle → SYSTEM OFF | 300 s | nRF52840 SYSTEM OFF entered 300 s after idle |
| **Total** | **~310 s** | From last keypress to SYSTEM OFF |

Any button press while in SYSTEM OFF performs a **cold boot** — the MCU restarts fully and reconnects to the last paired BLE host automatically.

## Configuration Reference

Key Kconfig symbols in `config/mekuru.conf`:

| Symbol | Value | Description |
|--------|-------|-------------|
| `CONFIG_ZMK_SLEEP` | `y` | Enable ZMK idle/deep-sleep subsystem |
| `CONFIG_ZMK_IDLE_TIMEOUT` | `10000` | ms before entering idle mode |
| `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT` | `300000` | ms from idle to SYSTEM OFF |
| `CONFIG_ZMK_BATTERY_REPORTING` | `y` | BLE battery level service |

## License

ZMK is licensed under MIT. This user config repo contains only keymap and configuration files; no ZMK source is included or modified.
