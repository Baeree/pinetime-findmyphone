# pinetime-findmyphone

Prebuilt InfiniTime firmware from [JoeBax/InfiniTime](https://github.com/JoeBax/InfiniTime/tree/find-phone-v1) branch `find-phone-v1` (commit `6f68b097`, InfiniTime 1.16.0), for flashing to a PineTime.

## Download

Grab the DFU zip from the [v1.16.0-findmyphone release](https://github.com/Baeree/pinetime-findmyphone/releases/latest):

- `pinetime-mcuboot-app-dfu-1.16.0.zip` — **flash this over Bluetooth (DFU)**. Do not unzip it.
- `pinetime-mcuboot-app-image-1.16.0.bin` — MCUBoot image for SWD / pogo-pin flashing at 0x8000.
- `infinitime-resources-1.16.0.zip` — external resources (only needed if your watch has none).

## Flashing

1. Copy `pinetime-mcuboot-app-dfu-1.16.0.zip` to your phone.
2. **Gadgetbridge** (Android): PineTime tile → three-dot menu → *Firmware Update* → pick the zip. The watch shows the DFU screen and reboots when done.
3. **ITD** (Linux): `itd dfu pinetime-mcuboot-app-dfu-1.16.0.zip`
4. WatchMate, Siglo or InfiniTimeExplorer (Chrome/Edge, Web BLE) accept the same zip.

Keep the watch charged above 50% and near the phone during the transfer.

## What the fork adds

The watch becomes a BLE *client* of the standard Immediate Alert Service (0x1802): open the FindMyPhone app (magnifying-glass icon), and it discovers the service on the phone and writes the Alert Level characteristic to make the phone ring. The phone's companion app must expose an Immediate Alert Service **server** for this to work; if the app shows "No service", that's the missing half.

## Building it yourself

The `.github/workflows/build-fmp.yml` workflow builds the upstream branch in the `infinitime/infinitime-build` container and attaches the DFU to a release on push to `main` or manual dispatch.
