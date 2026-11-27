# Tasmota build for Athom Curtain Module

Trimmed Tasmota 16.0.0 build for the Athom Curtain Module (ESP8285, 1 MB sketch layout). The shutter driver is kept.

## Why trimmed

With a 1 MB sketch layout, the official full image (about 667 KB) does not fit in the free OTA slot. The builds here are trimmed to fit.

## Files

- `platformio_override.ini`: two environments, `tasmota-shutter` (full) and `tasmota-shutter-minimal` (stepping stone).
- `user_config_override.h`: feature trimming. Copy it to `tasmota/` in the Tasmota tree.
- `minimal-no-http-client.patch`: removes the HTTP client and OTA-by-URL when `TRAMPOLINE_NO_HTTP` is defined. This is what makes the minimal build small enough. Apply it before building.

## Build

```
git clone --depth 1 --branch v16.0.0 https://github.com/arendst/Tasmota
cd Tasmota
git apply ../minimal-no-http-client.patch
cp ../platformio_override.ini .
cp ../user_config_override.h tasmota/
pio run -e tasmota-shutter -e tasmota-shutter-minimal
```

Output is in `build_output/firmware/`.

## Flashing

Back up the settings first (`http://<ip>/dl`).

1. Serve `tasmota-shutter-minimal.bin.gz` over HTTP from your machine.
2. On the module: `OtaUrl http://<your-ip>:8000/tasmota-shutter-minimal.bin.gz`, then `Upgrade 1`. The module reboots into the minimal build.
3. Open `http://<ip>/up` in a browser, then upload `tasmota-shutter.bin.gz` from that page.
4. Restore your `OtaUrl`.

Step 1 to 2 is only needed when the module's current firmware leaves less free space than the full image.
