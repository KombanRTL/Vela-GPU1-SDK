# Vela-GPU1-SDK
Free C++ driver, SPI register datasheet, and simulation waveforms for Vela-GPU1 (12-bit 4,096-color Verilog 2D VGA &amp; chiptune synth IP core)


# Vela-GPU1 — SPI Retro 2D VGA & Chiptune Synth IP Core (SDK & Docs)

**Vela-GPU1** is a synthesizable Verilog RTL peripheral core that turns any FPGA into a 12-bit (4,096-color) 2D retro graphics and dual-channel chiptune sound processor controlled over a simple 3-wire SPI bus.

👉 **[Download the Full Synthesizable Verilog RTL Core ($5 on itch.io)
(https://kombanrtl.itch.io/vela-gpu1-spi-retro-2d-vga-chiptune-synth-verilog-ip-core) 

* **12-Bit RGB VGA Engine (4,096 Colors):** Hardware-timed VGA sync generator (`vga_hsync`, `vga_vsync`) with clean blanking and programmable background color.
* **8 Hardware Sprites:** Individually enable/disable sprites (`spr_en`) and update X/Y positions in real time over SPI.
* **2-Channel Chiptune Audio Synth:** Dual square-wave audio channels (`ch0`, `ch1`) with 16-bit frequency period dividers and independent enable controls.
* **Glitch-Free SPI Slave Interface:** Multi-stage clock-domain crossing (CDC) synchronizers (`cs_sync`, `sclk_sync`) safely bridge external microcontroller SPI signals (Arduino, ESP32, RP2040) into the FPGA clock domain.

## Included in the Full Package on itch.io
* `vela_gpu1_top.v` — Complete synthesizable Verilog RTL source code
* `tb_vela_gpu1.v` — Xilinx Vivado behavioral testbench (verified with zero `X`/`Z` states)
* `VelaGPU.h` — Lightweight C++ / Arduino driver (`begin()`, `setBackgroundColor()`, `setSpriteMask()`, `moveSprite()`)
* `README_Datasheet.txt` — Pinout, clock specs, and complete SPI register map
* Commercial & personal use license

👉 **[Get Vela-GPU1 on itch.io ($5)]**https://kombanrtl.itch.io/vela-gpu1-spi-retro-2d-vga-chiptune-synth-verilog-ip-core