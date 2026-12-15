# Bosch Connect-Key K 40 RF / Buderus MX400 — Hardware Teardown

Hardware analysis of the **Bosch Connect-Key K 40 RF** heating gateway (sold by Buderus as
**MX400**), the internet gateway + 868 MHz radio module for Bosch/Buderus heat pumps and
boilers (e.g. Compress CS5800i/CS6800i AW).

This repository documents **only the hardware** (chip identification, board photos) and points
to the **officially documented local API**. It deliberately contains no credentials, no
credential-derivation method, and nothing about undocumented write/flash paths.

> Independent teardown for repair/interoperability research. Not affiliated with or endorsed by
> Bosch or Buderus. All trademarks belong to their owners. Work on mains-powered heating
> equipment only if you are qualified; you do this at your own risk.

Device identity on the board: HW `K40RF_v1`, PCB rev `86389 14847_V08`.

---

## Main components

| Function | Part marking | Identification |
|---|---|---|
| **SoC** | `MCIMX6Y2CVM08AB` | **NXP i.MX 6ULL** — single Arm Cortex-A7, 289-MAPBGA. Runs embedded Linux. |
| **RAM** | `ISSI IS43TR16128DL-125KBLI` | DDR3L, 2 Gbit = **256 MB**, x16. |
| **NAND** | `Macronix MX30LF4G18AC-XKI` | 4 Gbit SLC parallel NAND = **512 MB** (rootfs). |
| **Boot flash** | `Spansion/Cypress FL128LAIF1` | **S25FL128L**, 128 Mbit = **16 MB** QSPI NOR (bootloader, possibly kernel/DTB). |
| **Ethernet** | TE/Tyco MagJack | Wired Ethernet present (in addition to Wi-Fi). |
| **Radio module** | `Würth Elektronik WE S22100209` | 12-pin eiSos wireless-connectivity module (868 MHz / Wi-Fi). |
| **Antenna** | `Kyocera AVX A2511` | Board-edge antenna. |
| **Comparator** | `TI LM2903-Q1` | Dual comparator (analog monitoring). |
| **Power stage** | TI step-down + Würth `5R6` inductor | Switching regulator generating the board rails. |
| Clock | `02551 … 5425` | Oscillator. |
| Bus connector | 3-finger gold edge tab | EMS2 / CAN + supply to the appliance. |

Buses spoken by the gateway: **EMS2**, **CAN** (internal IDU↔ODU link), **EEBUS**, plus Wi-Fi
2.4 GHz and 868 MHz radio. The Linux userspace was confirmed via the gateway's own
third-party-license (SBOM) listing: `can-utils`, `cc1101` (868 MHz sub-GHz driver), `dnsmasq`,
`avahi`, BusyBox, curl, fscrypt — consistent with the silicon above.

> Note: the **ESP32** that appears in some EMS-bus discussions belongs to the open-source
> **EMS-ESP** gateway (BBQKees), **not** to the K40RF.

---

## Photos

| | |
|---|---|
| ![Board, RF side](images/board-top-rf-side.jpg) | ![Board, SoC side](images/board-bottom-soc-side.jpg) |
| RF side (Würth module, MagJack, NOR) | SoC side (i.MX 6ULL, DDR3L, NAND) |
| ![S25FL128L QSPI NOR](images/spi-nor-s25fl128l.jpg) | ![ISSI DDR3L](images/ddr3l-issi.jpg) |
| Boot flash: Spansion S25FL128L (16 MB) | RAM: ISSI DDR3L (256 MB) |
| ![Würth radio module](images/radio-module-wurth.jpg) | ![Power stage](images/power-stage.jpg) |
| Radio: Würth WE S22100209 | Power stage (TI buck + Würth 5R6) |

Full-resolution macros are in [`images/`](images/).

---

## Official local API

From firmware **15.00.01** (user gateways report 16.00.01) the gateway exposes a documented,
read-only local REST API over HTTPS on the LAN, discoverable via mDNS. This is Bosch's own
interface — use the official sources, not this repo, for it:

- Official docs: <https://github.com/bosch-home-comfort/api-docs> (`docs/k-40-rf.md`)
- OpenAPI: `k-40-rf.yaml` (Bosch/Buderus heat-pump community)
- Reference clients: [`luc-ass/pyk40rf`](https://github.com/luc-ass/pyk40rf) (Python),
  [`wakkomon/k40rf-bridge`](https://github.com/wakkomon/k40rf-bridge) (MQTT)

Response shape: `{"id":…,"type":"floatValue","writeable":0,"value":24.4,"unitOfMeasure":"C"}`.
Resource groups include `/heatSources`, `/heatingCircuits`, `/dhwCircuits`, `/solarCircuits`,
`/ventilation`, `/zones`, `/devices`, `/notifications`.

---

## Reading the boot flash (generic embedded method)

Because the SoC is a standard NXP i.MX 6ULL with a Spansion/Cypress **S25FL128L** QSPI NOR in
an SOIC-8 package, the bootloader region can be read with ordinary flash tooling — nothing
vendor-specific:

- **Programmer:** a Raspberry Pi Pico running `serprog` firmware (clean 3.3 V, works with
  `flashrom`), or a CH341A, plus an SOIC-8 test clip.
- **S25FL128L SOIC-8 pinout:** 1 `/CS`, 2 `DO`, 3 `/WP`, 4 `GND`, 5 `DI`, 6 `CLK`, 7 `/HOLD`,
  8 `VCC`. Tie `/WP` and `/HOLD` to VCC. Pin 1 is at the dot (toward the DDR/MagJack side).
- **Voltage:** the S25FL128L is rated 1.65–3.6 V. Check the Vcc rail before an in-circuit read —
  if the QSPI domain is 1.8 V, read the chip out-of-circuit instead of driving it at 3.3 V.
- **Read (example):** `flashrom -p serprog:dev=/dev/ttyACM0:4000000 -r dump.bin` — read twice
  and compare.

The Linux root filesystem lives in the parallel NAND, not the NOR; reading that is a separate,
more involved task (ECC/bad-block handling).

---

## License

Documentation and photos: [CC BY 4.0](LICENSE). Part markings and trademarks belong to their
respective owners.
