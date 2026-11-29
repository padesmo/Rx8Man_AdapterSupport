# STN J2534 Bridge

A J2534 (PassThru API 04.04) driver for Windows that lets **STN-based OBD adapters** such as the
**vLinker FS** be used as a J2534 device. It was built for **RX8Man**, a reflash tool for the
Series 1 Mazda RX-8, which officially supports only the Tactrix OpenPort 2.0.

RX8Man itself is not modified. It finds J2534 devices in the Windows registry, and the bridge
registers itself there like any other J2534 driver.

> [!WARNING]
> **Use at your own risk.** Flashing an engine control unit (ECU) always carries a risk. An
> interrupted flash can leave the car unable to start until the ECU is flashed again. This
> software comes without any warranty, and the authors accept no liability for damage to
> vehicles or ECUs.

---

## Adapter compatibility

The bridge needs an adapter that understands the **STN command set** (in particular `STPX`).
Plain ELM327 adapters cannot send the long messages that flashing requires.

### Tested

| Adapter | Connection | Reports itself as | Read ROM | Flash ROM |
|---|---|---|:---:|:---:|
| vLinker FS (hardware r2) | USB | `STN1170 v4.3.2` | ✅ | ✅ |

The vLinker FS was tested on a Series 1 RX-8 (calibration `N3ZHEC`): ROM read verified
byte-for-byte, two complete flashes and two partial flashes without errors, and recovery from an
interrupted flash.

### Expected to work, not tested yet

| Adapter | Connection | Notes |
|---|---|---|
| OBDLink SX | USB | Genuine STN chip. |
| OBDLink EX | USB | Genuine STN chip. |

If you flash successfully with one of these, please report it so it can be moved to the tested list.

### Not recommended for flashing

| Adapter | Why |
|---|---|
| Bluetooth adapters with an STN chip (e.g. OBDLink LX, OBDLink MX+) | They may work through a Bluetooth virtual COM port, but a dropped wireless connection in the middle of a flash can leave the car unable to start. Use USB. |

### Not supported

| Adapter | Why |
|---|---|
| ELM327 clones ("ELM327 v1.5", "v2.1" and similar) | No STN command set. The bridge detects this and refuses to open them. |
| Wi-Fi adapters | No COM port. The bridge only talks to serial (COM) ports. |
| J2534 interfaces (e.g. Tactrix OpenPort 2.0) | They do not need this bridge. Use their own driver; RX8Man supports the OpenPort 2.0 directly. |

### Checking your own adapter

Run the **devtest** tool that comes with the installer (see [First test](#first-test)). The `Firmware:` line must show
`STN`. If the adapter is not STN-based, the bridge stops with
`no STN chip (ELM327 clone?) - STPX is required`.

---

## Requirements

- Windows 10 or 11
- [RX8Man](https://github.com/Rx8Man/Rx8Man)
- A supported adapter with its USB driver installed (it must show up as a COM port in Device Manager)
- A battery charger for the car during flashing

---

## Installation

1. Download `STN-J2534-Bridge-0.2.0-Setup.exe`.
2. Run it and follow the installer (choose a language, accept the license, click **Install**).
3. Start RX8Man and select **STN J2534 Bridge (OBDLink SX / vLinker FS)** as the device.

The bridge is installed to `C:\Program Files (x86)\STN-J2534-Bridge`. Test builds installed
earlier are removed automatically.

**Uninstall:** *Settings → Apps → Installed apps* (Windows 10: *Apps & features*) →
*STN J2534 Bridge → Uninstall*, or use the **Uninstall** entry in the Start menu.

The installer also adds the test tool **devtest**, the settings file and the manuals to the Start
menu. Nothing else needs to be downloaded.

Windows SmartScreen or antivirus software may show a warning because the installer is not
digitally signed.

---

## First test

Before using RX8Man, check that the adapter and the car talk to each other:

1. Plug the adapter into the car and into the PC.
2. Turn the ignition **ON** (position II, dashboard lights on). Do not start the engine.
3. Start **STN J2534 Bridge → Adapter test (devtest)** from the Start menu.

devtest only reads data and writes nothing to the ECU. It checks:

- battery voltage,
- a short OBD request (`01 00`),
- the VIN (a multi-frame response),
- sending long messages from 8 to 2100 bytes (harmless requests that the ECU rejects).

A good result ends with `6 von 6 Groessen beantwortet` (6 of 6 sizes answered).

---

## Before every flash

- **Read and back up your ROM first** with RX8Man. Keep the file somewhere safe.
- **Connect a battery charger.** With the ignition on, the voltage shown by devtest should be well
  above 12.5 V.
- Run the laptop on mains power and disable sleep and standby.
- Use USB only and do not move the cable while flashing.
- vLinker FS: if your adapter has an HS-CAN/MS-CAN switch, set it to **HS-CAN**.

With the vLinker FS, a complete flash takes about 4.5 minutes and reading the ROM about
3 minutes.

### If a flash is interrupted

Do not panic. RX8Man never overwrites the ECU's bootloader, so the flash can usually be repeated:

1. Turn the ignition off, wait 30 seconds, and turn it back on.
2. Flash again in RX8Man, ideally with your backed-up original ROM first.

Do not try to start the engine until a flash has completed successfully.

---

## Troubleshooting

Every session is logged to `%TEMP%\obdlinksx_j2534.log`.

> [!IMPORTANT]
> The log contains your car's VIN. Black it out before sharing the log with anyone.

| Message | Cause and fix |
|---|---|
| `CAN ERROR` | No ECU answered on the CAN bus. Make sure the ignition is ON (not just ACC), the adapter's CAN switch is on HS-CAN, and the plug is fully seated. |
| `not found on any COM port` | Adapter not plugged in or its USB driver is missing. Check Device Manager and, if needed, set the port in the settings file (`Port=COM8`). |
| `no STN chip (ELM327 clone?)` | The adapter is not supported, see [Adapter compatibility](#adapter-compatibility). |

### Settings

The settings file `obdlinksx_j2534.ini` is in the install folder and can be opened from the Start
menu (**Settings (ini)**). It is kept when you update.

| Setting | Default | Meaning |
|---|---|---|
| `Port` | `auto` | COM port of the adapter, e.g. `COM8`. `auto` searches all ports. |
| `Baud` | `115200` | Serial speed the adapter starts with. |
| `FastBaud` | `0` | Optional faster serial speed (`STBR`), e.g. `500000`. `0` = off. Untested. |
| `ResponseTimeoutMs` | `150` | How long the adapter waits for an ECU answer. |
| `SlowServices` | `31` | Services that take long without a "response pending" (erasing flash). |
| `SlowResponseTimeoutMs` | `3000` | Wait time for those services. |
| `PendingTimeoutMs` | `6000` | Maximum wait after a "response pending" (`7F xx 78`). |
| `InlineMaxHex` | `4000` | Longer messages are sent in `STPX` length mode. Lowered automatically when the adapter refuses. |
| `TxDoneIndication`, `FirstFrameIndication` | `1` | J2534 indications as sent by the Tactrix driver. |
| `LogSerial` | `1` | Log every serial line. |
| `LogFile` | `%TEMP%\obdlinksx_j2534.log` | Location of the log file. |

---

## How it works

The bridge is a 32-bit DLL that exports the 14 PassThru functions. It translates them into the
serial AT/ST commands of the adapter:

- **Connection:** `ISO15765` or raw `CAN` at 500 or 250 kbit/s, 11-bit or 29-bit IDs
  (only 11-bit at 500 kbit/s has been tested, which is what the RX-8 uses).
- **Sending:** every message is sent with `STPX`. Short messages carry the data inline (`D:`),
  long ones use length mode (`L:`), in which the adapter answers `DATA` before receiving the data.
  The vLinker FS accepts inline data of 255 bytes but not of 1024 bytes; the bridge remembers the
  limit once the adapter refuses.
- **Flow control:** set with `ATFCSH`/`ATFCSD`/`ATFCSM1` from the J2534 flow control filter.
- **Slow answers:** erasing flash takes several seconds. Service `31` is therefore sent with a long
  timeout so that the answer arrives within the same command.
- **Monitor mode:** used only if an answer still has not arrived. Silent monitoring is turned off
  (`ATCSM0`), and the adapter is reset and set up again afterwards, because the vLinker FS stops
  acknowledging CAN frames after monitor mode.

### Limitations

- One device and one channel at a time.
- Only `ISO15765` and `CAN`. No K-Line, J1850 or programming voltage.
- Speed is limited by the serial link (115200 baud): about 2.7 KB/s when reading.

---

## License

MIT. The license text is shown during installation and is installed as `LICENSE.txt` in
`C:\Program Files (x86)\STN-J2534-Bridge`.

This project is not affiliated with RX8Man, Mazda, OBD Solutions (OBDLink), Vgate (vLinker) or
Tactrix. All product names are trademarks of their respective owners.
