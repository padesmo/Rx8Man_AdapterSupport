STN J2534 Bridge 0.2.0
======================

Lets STN-based OBD adapters (vLinker FS, OBDLink SX) act as a J2534 PassThru device,
e.g. for RX8Man (Mazda RX-8 Series 1). RX8Man itself is not modified.

USE AT YOUR OWN RISK. An interrupted flash can leave the engine control unit (ECU)
in a state where the car does not run. There is no warranty and no liability.


Adapters
--------
  vLinker FS (USB)   tested: ROM read, several complete flashes
  OBDLink SX (USB)   should work, not tested yet
  OBDLink EX (USB)   should work, not tested yet

  Not supported: ELM327 clones without an STN chip - the bridge refuses them.
  Do not flash over Bluetooth/Wi-Fi adapters (e.g. OBDLink MX+/LX).


Installation
------------
  1. Extract the ZIP file.
  2. Double-click install.bat and confirm the Windows administrator prompt.
  3. In RX8Man, select the device "STN J2534 Bridge (OBDLink SX / vLinker FS)".

  Uninstall: double-click uninstall.bat.
  Install location: C:\Program Files (x86)\STN-J2534-Bridge

  Windows SmartScreen or antivirus software may warn because the files are not
  digitally signed. The source code is public.


First test (recommended)
------------------------
  Ignition ON (position II, dash lights on), engine off, then run:
    C:\Program Files (x86)\STN-J2534-Bridge\devtest.exe

  devtest only reads: battery voltage, OBD 01 00, the VIN, plus a harmless send
  test with long messages. It should end with "6 von 6 Groessen beantwortet"
  (6 of 6 sizes answered). Nothing is written to the ECU.


Before every flash
------------------
  - Connect a battery charger. Voltage with ignition on well above 12.5 V
    (devtest shows it).
  - Laptop on mains power, sleep/standby disabled.
  - USB only. Do not move the cable while flashing.
  - vLinker FS: set the switch (if present) to HS-CAN.
  - Read the ROM with RX8Man first and keep the file somewhere safe.

A complete flash takes about 4.5 minutes with the vLinker FS.

If a flash is interrupted: ignition off, wait 30 s, ignition on, then repeat the
flash in RX8Man. RX8Man never overwrites the ECU bootloader, so an interrupted
flash can usually be repeated.


Troubleshooting
---------------
  Every session is logged to:  %TEMP%\obdlinksx_j2534.log
  The log contains the vehicle's VIN - black it out before sharing.

  "CAN ERROR" in devtest:       ignition not ON, wrong CAN switch position, or
                                the plug is not fully seated.
  "not found on any COM port":  adapter not plugged in or driver missing.
                                Set the port in obdlinksx_j2534.ini (Port=COM8).

  Settings: obdlinksx_j2534.ini in the install folder (kept on updates).
