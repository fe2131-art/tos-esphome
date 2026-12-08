# ESPHome for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[ESPHome](https://esphome.io/) — the open-source smart-home
firmware tool: write simple YAML configurations for ESP32
and ESP8266 devices, compile firmware and update devices
over the air from the browser dashboard — for TerraMaster
NAS devices running TOS 7.0+.

Single container, no external database. Packaged from the
official ESPHome container image,
`esphome/esphome:2026.11.2`. Device configurations,
secrets and the build cache are stored in the TOS data
folder.

## License

ESPHome is licensed under the **MIT** license (Python code)
and **GPLv3** (C++ code and runtime); see
`upstream-LICENSE.txt`. There is no commercial carve-out in
the shipped image.

## First run

No login is configured: anyone who can reach the port can
use the dashboard, so use it only on a trusted LAN and do
not expose it beyond the LAN. Without host networking, mDNS
device discovery and `.local` name resolution are
unavailable — give devices a fixed address. USB serial
flashing through the NAS is not included; use OTA updates.
The first firmware compile downloads toolchains and
packages, so it needs internet access and extra time and
disk space.

Only the web interface port is published (18136 → 6052).

## Package contents

The submitted package (`esphome-fe2131art.tar.gz`, attached
to this repository's Releases) follows the TOS 7 Application
Development Guide: `config.ini`, `esphome-fe2131art.lang`,
`esphome-fe2131art.svg` and `docker-compose.yml` at the
archive root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- ESPHome project:
  https://esphome.io/
