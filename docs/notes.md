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
