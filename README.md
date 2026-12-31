# TraceBoot

Secure boot, signed OTA updates and SBOM-to-device vulnerability tracing for Zephyr firmware.

> Work in progress: a prototype built to learn production-grade embedded security practices.

## Goal

- Firmware only runs if it is signed (MCUboot secure boot)
- Updates roll back safely if a new image fails
- Every build produces an SBOM, so "which devices does this CVE affect?" has an instant answer

## Status

- [x] Zephyr toolchain set up, app runs on `native_sim` and QEMU
- [x] Devicetree and flash partition layout
- [ ] MCUboot secure boot with signed images (verified in Renode with test key; own key next) (verified in Renode with test key; own key next)
- [ ] OTA update with rollback
- [ ] SBOM generation and CVE tracing
- [ ] CI with Twister on GitHub Actions

## Build and run

Requires a Zephyr workspace with `ZEPHYR_BASE` set.

    west build -p always -b native_sim firmware/app
    ./build/zephyr/zephyr.exe

## Tech

Zephyr RTOS, MCUboot, west, QEMU, Renode, Twister, GitHub Actions
