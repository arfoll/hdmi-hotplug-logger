# hdmi-logger

A lightweight Linux daemon for logging HDMI hotplug (`DRM` netlink uevents), Intel `i915` CRTC/HPD storm state, ALSA ELD status, and HDMI 2.0 SCDC registers over DDC (`/dev/i2c-*`), with optional automatic HDMI 2.0 SCDC / missed-HPD recovery (`--recover`).

Built for troubleshooting and resolving HDMI 2.0 "No Signal" issues on Linux HTPCs (e.g. Intel `i915` + standalone Kodi GBM connected through a Denon AVR to an LG OLED TV at 4K@60Hz) without using CEC.

## What it does

- **DRM kernel uevents** via `NETLINK_KOBJECT_UEVENT` (filtered to `SUBSYSTEM=drm`) with no I2C polling while disconnected.
- **Follow-up snapshots** after each DRM uevent:
  - Connector sysfs state (`status`, `enabled`, `dpms`, EDID byte length + SHA-256 prefix)
  - `i915` runtime PM status and HPD storm detector (`i915_hpd_storm_ctl`)
  - Active `i915` CRTC mode, `bpp`, `port_clock`, and visible plane framebuffer (`i915_display_info`)
  - ALSA HDMI ELD (`monitor_present`, `eld_valid`, `monitor_name`)
  - HDMI 2.0 SCDC registers at slave `0x54` via `I2C_RDWR` repeated-start (only when `status=connected`, aborting early on NAK):
    - `tmds_cfg` (`0x20`): bit 0 = `Scrambling_Enable`, bit 1 = `TMDS_Bit_Clock_Ratio` (`0x03` for >340 MHz modes like 4K@60 RGB, `0x00` for <=340 MHz)
    - `scram_stat` (`0x21`): bit 0 = `Scrambling_Status` (`0x01` when locked)
    - `flags0` (`0x40`): bit 0 = `Clock_Detected`, bits 1–3 = `Ch0/Ch1/Ch2_Locked` (`0x0f` when fully locked)
    - `flags1` (`0x41`), `upd0` (`0x10`), `ver` (`0x01`)
- **Missed-HPD detection & automatic recovery (`--recover`)**:
  - When `HDMI-A-1` reports `disconnected` (e.g. after an AVR HPD bounce where `i915` missed the final rising edge), reprobes the hardware HPD pin via `/sys/class/drm/card*-HDMI-A-1/status` (`detect`).
  - When `status=connected` and the link is running a >340 MHz mode (`port_clock > 340000`) with unlocked SCDC (`tmds_cfg != 0x03`, `scram_stat != 0x01`, or `(flags0 & 0x0f) != 0x0f`) — or if the CRTC is inactive — automatically performs a clean full HDMI off/on modeset (`systemctl stop kodi-gbm` -> `off` -> `2s` -> `detect` -> `modetest` -> `systemctl start kodi-gbm`).
  - Guardrails: skips recovery if Kodi reports an active player via localhost JSON-RPC (`127.0.0.1:9090`), enforces a cooldown, drains self-generated uevents, and attempts recovery at most once per external HPD episode so it never loops while the AVR is on another input.

## Requirements

- Linux with Python 3 (standard library only, no third-party dependencies)
- `libdrm` (`modetest`) and `systemd` (when using `--recover`)
- Root privileges (required for `/dev/i2c-*`, `/sys/kernel/debug/dri/*`, and connector status control)
- Intel `i915` DRM driver (connector defaults to `HDMI-A-1` via `CONNECTOR_NAME` in the script)

## Installation

```bash
sudo install -m 0755 hdmi-hotplug-logger /usr/local/bin/hdmi-hotplug-logger
sudo install -m 0644 hdmi-hotplug-logger.service /etc/systemd/system/hdmi-hotplug-logger.service
sudo systemctl daemon-reload
sudo systemctl enable --now hdmi-hotplug-logger.service
```

## Usage

View collected logs:

```bash
journalctl -u hdmi-hotplug-logger.service --no-pager
```

Take an immediate read-only snapshot:

```bash
sudo /usr/local/bin/hdmi-hotplug-logger --once
```

Manually trigger one HDMI recovery cycle:

```bash
sudo /usr/local/bin/hdmi-hotplug-logger --recover-now
```

Run in read-only monitoring mode (no recovery):

```bash
sudo /usr/local/bin/hdmi-hotplug-logger
```

## Uninstall

```bash
sudo systemctl disable --now hdmi-hotplug-logger.service
sudo rm -f /etc/systemd/system/hdmi-hotplug-logger.service /usr/local/bin/hdmi-hotplug-logger
sudo systemctl daemon-reload
```

## License

GNU General Public License v3.0 — see [LICENSE](LICENSE).
