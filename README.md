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

## What is in this repository, and what is not (yet)

Many users ask for the same files. Here is the current state:

**Available here**

| You need | Where |
|---|---|
| User manual: connectors, LEDs, installation, transmit and receive tests | [Quick Start Guide](docs/Quick-Start-Guide.md) ([PDF](docs/Quick-Start-Guide.pdf)) |
| USB 3.0 setup and what to do when the board runs at USB 2.0 | Quick Start Guide, section 4 |
| Synchronisation: GPS (GPSDO), external 10 MHz reference, PPS input, several boards | Quick Start Guide, section 7 |
| Board drawing with dimensions and mounting holes | [`hardware/TinyB210_Board-Drawing.pdf`](hardware/TinyB210_Board-Drawing.pdf), DXF files in [`hardware/dxf/`](hardware/dxf) |
| GNU Radio test flow graphs | [`examples/gnuradio/`](examples/gnuradio) |
| FX3 USB firmware (`usrp_b200_fw.hex`) | Not a TinyB210 file: the board uses the standard FX3 firmware that comes with UHD (installed by `uhd_images_downloader`, loaded automatically when the board is connected) |
| Recommended UHD version | Our tests used **UHD 4.3.0** with GNU Radio 3.9.8. Use UHD 4.3 or later. |

**Not yet published**

| Item | Notes |
|---|---|
| **FPGA image** (`usrp_b210_fpga.bin` for the XC7A100T) | The TinyB210 has an Artix-7 FPGA. The `usrp_b210_fpga.bin` that UHD downloads is built for the Spartan-6 FPGA of the Ettus Research USRP B210 and does **not** work on this board. Until the TinyB210 image is published here, email **support@opensourcesdrlab.com** with your order number and UHD version. |
| FPGA / Vivado source project | Will be published together with the FPGA image. |
| Schematic | Not available yet; the board drawing above shows the outline, connectors and mounting holes. |

There is no GitHub Release yet. It will be created when the FPGA image is added; watch this repository to get notified.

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

## Repository layout

| Path | Contents |
|---|---|
| `hardware/TinyB210_Board-Drawing.pdf` | Board drawing with outline dimensions, top and bottom side (PDF) |
| `hardware/dxf/` | The same drawings as DXF files |
| `examples/gnuradio/` | GNU Radio 3.9 flow graphs: two-channel transmit, two-channel receive, transmit with external 10 MHz reference |
| `docs/` | Quick Start Guide (Markdown and PDF) |
| `images/` | Product photos |

## Licence

Files created by OpenSourceSDRLab are released under the [Apache License 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for third-party software and trademarks.

## Support

- Email: support@opensourcesdrlab.com
- Forum: <https://forum.opensourcesdrlab.com>
- Discord: <https://discord.gg/nnxY6DkmvT>
- Blog and user manuals: <https://blog.opensourcesdrlab.com>

---
<sub>© 2026 OpenSourceSDRLab. All rights reserved. · <a href="https://www.opensourcesdrlab.com">www.opensourcesdrlab.com</a></sub>
