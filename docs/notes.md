# TraceBoot notes

## Day 4: Devicetree

What is a devicetree?
- A text file that describes the board's hardware (flash, RAM, UART, pins), like the board's ID card.
- The C code stays the same; only the devicetree changes between boards.

What does the chosen node do?
- It picks which hardware does which job.
- On qemu_cortex_m3: code runs from flash0, variables live in sram0, and logs print on uart0.

What does reg = <0x0 0x40000> mean?
- reg = <start address, size>.
- Flash starts at address 0x0 and is 0x40000 bytes long.

Why did the build say 256 KB of flash?
- 0x40000 in hex = 262,144 bytes = 256 KB, taken from the devicetree.
- RAM: 0x10000 = 64 KB, starting at 0x20000000 (standard for ARM Cortex-M).

Other things I noticed
- The chip file (.dtsi) describes the silicon; the board file (.dts) picks what to use.
- The final merged devicetree is in build/zephyr/zephyr.dts.
- flash0 has no partitions yet. MCUboot needs partitions, so that's the next step.

## Day 5: Flash partitions (nRF52840, 1 MB flash)

| Partition | Start | Size | Job |
|---|---|---|---|
| boot (mcuboot) | 0x0 | 48 KB | Bootloader, checks signatures |
| slot0 (image-0) | 0xC000 | 472 KB | Firmware that runs now |
| slot1 (image-1) | 0x82000 | 472 KB | New update is downloaded here |
| storage | 0xF8000 | 32 KB | Settings that survive updates |

- Partitions sit back to back: next start = previous start + size. No gaps or overlaps.
- slot0 and slot1 must be the same size, because MCUboot swaps them.
- Safe updates cost space: with MCUboot the app gets 472 KB, not the full 1 MB.
- Update flow: download to slot1 → MCUboot checks signature → swap → app confirms, or MCUboot rolls back.
- Confirmed: signed with MCUboot's public test key root-rsa-2048.pem (anyone can sign with it).

## Day 6: Renode

- Renode v1.16.1 emulates the nRF52840 (Cortex-M4), including flash, RAM and UART0.
- Plain TraceBoot (no MCUboot) boots and prints heartbeats: firmware/renode/plain.resc
- Run: renode --console --disable-gui firmware/renode/plain.resc   (exit: quit)
- [WARNING] lines = registers Renode doesn't model (FICR, UART pin select). Harmless here.
- Heartbeat drift ~30 us per loop in Renode vs ~10 ms in QEMU.

## Day 7: Secure boot in Renode

- secure.resc: MCUboot at 0x0 + signed app at 0xC000 (slot0).
- Renode fix: FICR CODEPAGESIZE (0x10000010) = 0x1000 and CODESIZE (0x10000014) = 0x100.
  Without them Nordic's flash driver sees 0 bytes of flash, so MCUboot can't read headers.
- Good image: "Image version: v0.1.0" then "Jumping to the first image slot", TraceBoot runs.
  Verification (SHA-256 + RSA-2048) took 58.6 ms of virtual time.
- Tampered image (1 byte at offset 1000): "Image in the primary slot is not valid!", refuses to boot (~25 ms).
- Tampered run is faster: hash mismatch stops MCUboot before the RSA check.
- Hash catches changes; signature stops attackers recomputing the hash. Public test key breaks that, so own key in Week 3.
- logLevel 3 sysbus hides the FICR warning flood.
