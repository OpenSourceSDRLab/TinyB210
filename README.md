<p><a href="https://www.opensourcesdrlab.com"><img src="images/OpenSourceSDRLab-banner.jpg" alt="OpenSourceSDRLab" width="100%"></a></p>

# TinyB210

Board drawings, GNU Radio test flow graphs and a Quick Start Guide for the **OpenSourceSDRLab Tiny B210**, a compact USRP B210-compatible software-defined radio built around the Analog Devices AD9361 and a Xilinx Artix-7 XC7A100T.

<p align="center">
  <img src="images/TinyB210-main.jpg" alt="TinyB210" width="45%">
  <img src="images/TinyB210-angle-1.jpg" alt="TinyB210, angled view" width="45%">
</p>
<p align="center">
  <img src="images/TinyB210-back.jpg" alt="TinyB210, bottom side" width="45%">
  <img src="images/TinyB210-heatsink.jpg" alt="TinyB210 with heat sink" width="45%">
</p>

## Product link

<https://opensourcesdrlab.com/products/opensourcesdrlab-tiny-b210-70mhz-6ghz-software-defined-radio-development-board-sdr-support-for-linux-system>

## About the board

- RF transceiver: Analog Devices **AD9361**, 2 TX + 2 RX, 70 MHz to 6 GHz, up to 56 MHz real-time bandwidth (61.44 MS/s), 12-bit ADC and DAC
- FPGA: Xilinx **Artix-7 XC7A100T** (FTG256)
- Host interface: **USB 3.0 Type-C** through a Cypress/Infineon CYUSB3014 (FX3) controller
- RF ports: TXA, RXA, RXB, TXB on miniature coaxial connectors
- Timing: on-board GPS receiver module for GPS-disciplined clock (GPS antenna input), external reference input (10 MHz in UHD), PPS input and a 40 MHz clock output
- Expansion: 3.3 V I/O on two bottom-side connectors; GPIO 0 to 7 on J11 are used like the GPIO of the USRP B210
- Board size: 61.09 × 32.13 mm, four mounting holes
- Software: Ettus Research **UHD** driver and UHD-based applications such as GNU Radio

## Quick start

1. Install UHD and GNU Radio on a Linux PC.
2. Connect the board to a USB 3.0 port with a USB 3.0 Type-C cable and run `uhd_find_devices` and `uhd_usrp_probe`.
3. Open a flow graph from `examples/gnuradio/` in GNU Radio Companion and run it.

The full steps are in the **[Quick Start Guide](docs/Quick-Start-Guide.md)** ([PDF](docs/Quick-Start-Guide.pdf)).

> **FPGA image:** the TinyB210 uses an Artix-7 FPGA, so the FPGA image that Ettus Research ships for the USRP B210 (Spartan-6) is not built for it. The matching image is still to be added (see [Firmware, FPGA and software status](#firmware-fpga-and-software-status)).

## Repository layout

| Path | Contents |
|---|---|
| `hardware/TinyB210_Board-Drawing.pdf` | Board drawing with outline dimensions, top and bottom side (PDF) |
| `hardware/dxf/` | The same drawings as DXF files |
| `examples/gnuradio/` | GNU Radio 3.9 flow graphs: two-channel transmit, two-channel receive, transmit with external 10 MHz reference |
| `docs/` | Quick Start Guide (Markdown and PDF) |
| `images/` | Product photos |

## Firmware, FPGA and software status

| Item | Status |
|---|---|
| FPGA image (`usrp_b210_fpga.bin` for the XC7A100T) | **Not yet published.** The image that `uhd_images_downloader` installs is built for the Spartan-6 of the Ettus Research USRP B210 and does not fit this board. Contact support@opensourcesdrlab.com. |
| FPGA / Vivado source project | **Not yet published**; it will be added together with the FPGA image. |
| FX3 USB firmware (`usrp_b200_fw.hex`) | The board uses the FX3 firmware that comes with UHD; there is no separate TinyB210 FX3 file. UHD loads it from its images folder when the board is connected. |
| UHD version | Our tests used **UHD 4.3.0** (built from source) with GNU Radio 3.9.8. Use UHD 4.3 or later; check newer versions with `uhd_usrp_probe`. |
| Schematic | **Not yet published.** `hardware/` has the board drawing with dimensions (PDF and DXF). |
| User manual, USB 3.0 and synchronisation | [Quick Start Guide](docs/Quick-Start-Guide.md): sections 4 (install and USB 3.0 check) and 7 (GPS, 10 MHz reference, PPS and multi-board synchronisation). |

## Licence

Files created by OpenSourceSDRLab are released under the [Apache License 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for third-party software and trademarks.

## Support

- Email: support@opensourcesdrlab.com
- Forum: <https://forum.opensourcesdrlab.com>
- Discord: <https://discord.gg/nnxY6DkmvT>
- Blog and user manuals: <https://blog.opensourcesdrlab.com>

---
<sub>© 2026 OpenSourceSDRLab. All rights reserved. · <a href="https://www.opensourcesdrlab.com">www.opensourcesdrlab.com</a></sub>
