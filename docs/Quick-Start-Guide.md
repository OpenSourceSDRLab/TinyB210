---
title: TinyB210 Quick Start Guide
product: TinyB210
doc_id: OSSDRLAB-TinyB210-QSG
version: 1.0
date: 2026-11-28
repo: https://github.com/OpenSourceSDRLab/TinyB210
---

<!-- ossl:header -->
<p><a href="https://www.opensourcesdrlab.com"><img src="../images/OpenSourceSDRLab-banner.jpg" alt="OpenSourceSDRLab" width="100%"></a></p>

# TinyB210 Quick Start Guide

| Product | Document | Version | Date |
|---|---|---|---|
| TinyB210 | OSSDRLAB-TinyB210-QSG | 1.0 | 2026-11-28 |
<!-- /ossl:header -->

## 1. Overview

The OpenSourceSDRLab Tiny B210 is a compact USRP B210-compatible software-defined radio with an Analog Devices AD9361 (2 TX, 2 RX, 70 MHz to 6 GHz), a Xilinx Artix-7 XC7A100T FPGA and a USB 3.0 Type-C host interface. This guide describes the connectors and LEDs and walks through the transmit, receive, GPS and external-reference tests.

## 2. What you need

| Item | Notes |
|---|---|
| TinyB210 board | |
| USB 3.0 Type-C cable | use a high-speed cable in a USB 3.0 port; otherwise the board may run in USB 2.0 mode with a much lower data rate |
| Linux PC | with UHD and GNU Radio (the flow graphs were made with GNU Radio 3.9.8) |
| Flow graphs | `examples/gnuradio/` in this repository |
| RF cables and test equipment | spectrum analyser for the transmit tests, signal generator for the receive and reference tests |
| GPS active antenna | only for GPS synchronisation |

## 3. Connectors and LEDs

![Connector numbers](images/TinyB210-connectors.jpg)

| No. | Connector | Notes |
|---|---|---|
| 1 | USB 3.0 Type-C | reversible plug |
| 2 | 40 MHz clock output | about 300 mV peak to peak |
| 3 | GPS antenna input | for an active GPS antenna |
| 4 | External reference clock input | active clock; UHD expects 10 MHz by default |
| 5 | PPS input | |
| 6 | TXA | channel A transmit |
| 7 | RXA | channel A receive |
| 8 | RXB | channel B receive |
| 9 | TXB | channel B transmit |
| 10, 11 | Expansion I/O connectors (bottom side) | 3.3 V I/O, see section 8 |

> **Warning:** do not apply more than 0 dBm to a receive input. Connect a transmit output only to a suitable load, attenuator or antenna, and follow your local radio regulations.

![LED numbers](images/TinyB210-leds.jpg)

| No. | LED meaning |
|---|---|
| 1 | on: locked to the external 10 MHz reference |
| 2 | on: GPS clock locked |
| 3 | blinks once per second: GPS signal received (this normally comes before lock) |
| 4 | FPGA DONE |
| 5, 8 | reserved |
| 6 | TXA activity |
| 7 | RXA activity |
| 9 | RXB activity |
| 10 | TXB activity |

## 4. Install the host software

On Ubuntu, install UHD and GNU Radio, then connect the board and check that it is found:

```bash
sudo apt install uhd-host gnuradio
sudo uhd_images_downloader
uhd_find_devices
uhd_usrp_probe
```

UHD identifies the board as a **B210**.

> **FPGA image:** the TinyB210 uses an Artix-7 XC7A100T, so the `usrp_b210_fpga.bin` that Ettus Research distributes for the USRP B210 (Spartan-6) is not built for it. This repository does not include an FPGA image. If `uhd_usrp_probe` cannot start the board, contact support@opensourcesdrlab.com.

On Windows, install UHD and the Ettus Research WinUSB driver (links in `NOTICE.md`). If Windows lists the board as an unknown "WestBridge" device, open Device Manager, choose **Update driver**, browse to the unpacked WinUSB driver folder and finish the installation.

## 5. Two-channel transmit test

1. Copy `examples/gnuradio/` to the Linux PC and open `2tx_2g.grc` in GNU Radio Companion.
2. Connect the board with the USB cable.
3. Click **Run**. When the (empty) application window appears, the flow graph is running and the two transmit LEDs light up.
4. Connect TXA or TXB to the spectrum analyser.

The flow graph sends a tone at 2 GHz on both channels with the normalised TX gain set to 1 (maximum). In our test the analyser read about **+2.4 dBm** at 2 GHz; results vary with the test setup.

![Transmit test spectrum](images/TinyB210-tx-spectrum.jpg)

## 6. Two-channel receive test

1. Open `2rx_2g.grc` and click **Run**. Two spectrum plots appear and the receive LEDs light up.
2. Set the signal generator to **2 GHz, -25 dBm** and connect it to RXA, then to RXB.
3. A peak appears in the plot of the connected channel. In our test it was about **-17.5 dB** (relative level).

![Receive test plots](images/TinyB210-rx-plot.jpg)

## 7. Clock synchronisation

GPS discipline and the external reference both steer the same on-board clock, so they cannot be used at the same time. **The GPS receiver has priority:** once an antenna is connected and the GPS module delivers its pulse-per-second output, an external reference selected in software is ignored.

### 7.1 GPS

1. Connect an active GPS antenna to connector 3 and connect the board over USB 3.0.
2. Wait until LED 3 blinks once per second (signal received).
3. In GNU Radio, set **Clock Source** to **O/B GPSDO** in every USRP Source and USRP Sink block.
4. Wait for LED 2 (GPS locked). This can take several minutes and depends on the weather and the antenna position.
5. To verify, run the UHD example (`/usr/lib/uhd/examples` for packaged installs, `/usr/local/lib/uhd/examples` when built from source):

```bash
sudo ./sync_to_gps
```

A successful run reports `GPS Locked` and `SUCCESS: USRP time synchronized to GPS time`. If you run it before LED 2 is on, it reports that the GPSDO is not locked; wait and run it again.

### 7.2 External 10 MHz reference

1. Connect a 10 MHz signal at about **-10 dBm** from a signal generator to connector 4, and TXA to the spectrum analyser. Leave the GPS antenna disconnected.
2. Open `TxExt_10M.grc` (its USRP Sink uses **Clock Source: External**) and click **Run**.
3. A 2 GHz carrier appears on the analyser. When you change the generator frequency slightly, the carrier frequency moves with it, which shows that the board follows the external reference.

## 8. Expansion I/O (J11)

![Bottom side](images/TinyB210-bottom.jpg)

In the view above (bottom side, expansion connectors on the left), J11 is the **lower** connector, with pin 1 at the top. All signals are 3.3 V; each GPIO line has a 100 Ω series resistor.

| J11 pin | Signal |
|---|---|
| 1 | +3.3 V |
| 2 – 9 | GPIO 0 – GPIO 7 (same use as GPIO 0 – 7 of the USRP B210) |
| 10, 11 | GPIO 8, GPIO 9 (not defined; reserved for custom designs) |
| 12 | GND |

The two expansion connectors are intended for custom development. Contact us for custom functions.

## 9. Support

- Product page: <https://opensourcesdrlab.com/products/opensourcesdrlab-tiny-b210-70mhz-6ghz-software-defined-radio-development-board-sdr-support-for-linux-system>
- Email: support@opensourcesdrlab.com
- Forum: <https://forum.opensourcesdrlab.com>
- Discord: <https://discord.gg/nnxY6DkmvT>

<!-- ossl:footer -->
---
<sub>© 2026 OpenSourceSDRLab. All rights reserved. · <a href="https://www.opensourcesdrlab.com">www.opensourcesdrlab.com</a></sub>
<!-- /ossl:footer -->
