.. _phytec-carrier-board-hardware-interface-configuration:

=====================================================
PHYTEC Carrier Board Hardware Interface Configuration
=====================================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:list:0:0:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Identify the board-level circuit, interface selection and assembly options that must be considered before enabling a peripheral.", "Configure removable jumpers, understand termination, power and reset dependencies, and select the appropriate BSP configuration.", "Distinguish a controller being available in the SoC from an interface actually routed and usable on the carrier board.", "Verify the running device tree, kernel driver and peripheral operation using a controlled bring-up procedure.", "Record changes, test evidence and a rollback method for each board configuration."]}

- Identify the board-level circuit, interface selection and assembly options that must be considered before enabling a peripheral.
- Configure removable jumpers, understand termination, power and reset dependencies, and select the appropriate BSP configuration.
- Distinguish a controller being available in the SoC from an interface actually routed and usable on the carrier board.
- Verify the running device tree, kernel driver and peripheral operation using a controlled bring-up procedure.
- Record changes, test evidence and a rollback method for each board configuration.

.. END:list:0:0:0

Reference hardware
------------------

.. START:table:0:0:2

.. csv-table:: Table 1. Reference hardware and schematic revisions
   :header: "Platform", "SoM / PCB / drawing rev.", "Carrier / PCB / drawing rev."
   :align: center
   :class: align-center

   "NXP i.MX 8M Plus", "PCM-070 / 1549.3 / 002", "PBA-C-17 / 1552.2 / 002"
   "TI AM62x", "PCM-071 / 1573.2 / 001", "PBA-C-24 / 1576.4 / 006"

.. END:table:0:0:2

The NXP hardware manual L-1009e.A3 corresponds to the stated PCB pair. The TI section uses the supplied schematic revisions plus release-specific PHYTEC BSP documentation. Confirm the assembly variant and software release on the actual board.

Relationship to earlier guides
------------------------------

Document 03 identifies candidate pin functions; Document 04 follows signal nets; Document 05 establishes pin mapping and voltage compatibility. This guide turns that evidence into a board-level configuration and verification plan. Detailed clock, reset, regulator, UART and I²C framework internals are reserved for later Schedule 2 guides.

FOUNDATIONS

.. START:section:0:1
Understand the carrier-board implementation
===========================================

.. END:section:0:1

.. START:main_content:0:1
The carrier board adapts the SoM to external equipment and onboard peripherals. It may contain a transceiver, Ethernet PHY, USB hub, level shifter, regulator, reset circuit, pull-ups, termination or a connector. A SoC peripheral cannot drive these functions correctly until the complete hardware and software path is considered.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Pollux block diagram, L-1009e.A3, Fig. 13.

.. END:image:0:1:0

|

Three configuration layers
--------------------------

.. START:table:0:1:2

.. csv-table:: Table 2. Carrier-board configuration layers
   :header: "Layer", "Typical action"
   :align: center
   :class: align-center

   "Hardware", "Check PCB revision, connector, populated components, jumpers, voltage, reset and wiring."
   "Bootloader / device tree", "Select the correct DTB and overlay; describe routing, pinctrl, external components, supplies and reset dependencies."
   "Linux runtime", "Confirm driver binding, device enumeration, interface mode and functional test."

.. END:table:0:1:2

.. START:warning:0:1:3

.. warning::

   A successful kernel build does not establish that the carrier circuit is populated or electrically compatible. A clean pinmux tool result does not prove that the connector is free.

.. END:warning:0:1:3

FOUNDATIONS

.. START:section:0:2
Carrier interface inventory and preparation
===========================================

.. END:section:0:2

.. START:image:0:2:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Pollux component placement, L-1009e.A3, Fig. 15.

.. END:image:0:2:0

|

.. START:table:0:2:1

.. csv-table:: Table 3. Pollux interface inventory and hardware dependencies
   :header: "Interface", "Pollux designator", "Hardware dependency / reference"
   :align: center
   :class: align-center

   "Power / debug", "X22/X23; X1", "Supply selection; CP2105 bridge (sheets 4, 8)."
   "Serial / CAN", "X2; X3/X4", "Mode jumpers JP3/JP4; CAN termination JP1/JP2 (13–14)."
   "Ethernet", "X8/X9", "PHY placement, reset, RGMII and magnetics (11–12)."
   "Expansion", "X6", "Shared I²C, ECSPI2, SD1/GPIO, UART3 (19)."
   "Storage / security", "X7; U24", "SD2 power/detect, ECSPI1 TPM (20)."
   "Display / camera", "X11/X12, X20/X21 etc.", "Power, reset, I²C control, routing and matching overlay (15–17)."

.. END:table:0:2:1

Before changing any configuration
---------------------------------

.. START:list:0:2:3

.. LIST_META: {"type": "auto", "head": "", "items": ["Record current board and BSP identification and preserve a bootable image.", "Confirm BOM options using the actual board or approved assembly data. Parts marked nm are not mounted in that drawing option.", "Locate the intended connector and relevant schematic sheet; review Documents 04 and 05 for pin and voltage checks.", "NXP PRACTICAL"]}

1. Record current board and BSP identification and preserve a bootable image.
2. Confirm BOM options using the actual board or approved assembly data. Parts marked nm are not mounted in that drawing option.
3. Locate the intended connector and relevant schematic sheet; review Documents 04 and 05 for pin and voltage checks.
4. NXP PRACTICAL

.. END:list:0:2:3

.. START:section:0:3
Power, reset and boot dependencies
==================================

.. END:section:0:3

.. START:image:0:3:0

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Pollux power connectors X22 and X23, manual, Fig. 18.

.. END:image:0:3:0

|

Pollux accepts 12–24 V DC through X23 or a suitable USB-PD supply via X22. The manual recommends 24 V / at least 1 A or 30 W USB-PD. X22 is a power-only interface. The carrier generates the module supply and other peripheral rails; X_nPMIC_PWRREADY participates in the reset/power sequencing circuit.

.. START:image:0:3:2

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. Carrier power sequencing and reset circuit, PBA-C-17 sheet 6; highlighted supply and reset labels.

.. END:image:0:3:2

|

.. START:list:0:3:3

.. LIST_META: {"type": "auto", "head": "", "items": ["Disconnect all power before touching jumpers or modules. Use one documented input supply only.", "Inspect S3 boot-source selection against manual Table 61; do not copy switch positions from a different revision.", "Connect the USB debug interface, boot, and record console output. Check rail enables and reset release if a peripheral is missing."]}

1. Disconnect all power before touching jumpers or modules. Use one documented input supply only.
2. Inspect S3 boot-source selection against manual Table 61; do not copy switch positions from a different revision.
3. Connect the USB debug interface, boot, and record console output. Check rail enables and reset release if a peripheral is missing.

.. END:list:0:3:3

.. START:warning:0:3:4

.. warning::

   Do not supply X22 and X23 simultaneously. S1 triggers a module power-cycle reset, not a harmless application restart. Confirm any reset or power signal before probing it.

.. END:warning:0:3:4

NXP PRACTICAL

.. START:section:0:4
Practical 1: Pollux serial interface selection
==============================================

.. END:section:0:4

.. START:main_content:0:4
UART2 connects to a multiprotocol serial transceiver SP330EEY (carrier U2). This enables X2 to operate as RS-232 or RS-485; it is not a raw CMOS UART connector. Changing the Linux serial mode alone does not change the jumper routing.

.. END:main_content:0:4

.. START:image:0:4:0

.. figure:: _images/figure_05.png
   :width: 100%
   :align: center

   Figure 5. RS-232/RS-485 transceiver and mode selection, carrier sheet 13.

.. END:image:0:4:0

|

.. START:table:0:4:1

.. csv-table:: Table 4. Pollux serial interface jumper and signal configuration
   :header: "Desired mode", "JP3", "JP4", "X2 signal path"
   :align: center
   :class: align-center

   "RS-232 (default)", "2+3", "Not relevant", "TX pin 5, RX pin 3, GND pin 9."
   "RS-485 half-duplex", "1+2", "1+2", "D+ pin 4, D− pin 5, GND pin 9."
   "RS-485 full-duplex", "1+2", "2+3", "TX+/− pins 4/5, RX+/− pins 3/6, GND 9."

.. END:table:0:4:1

Source: manual Tables 40, 42 and 44. X2 header numbering is not DE-9 numbering. Do not use an open jumper position.

.. START:list:0:4:3

.. LIST_META: {"type": "auto", "head": "", "items": ["Power off and set JP3/JP4 for the intended protocol. Use a correctly wired adapter and verify the far-end interface mode.", "Inspect the BSP UART2 node and its pinctrl group, including the direction-control function for RS-485. Confirm the active Linux tty before opening it.", "For half-duplex RS-485 use a driver-supported RS-485 configuration (TIOCSRS485); confirm direction polarity and timing against the circuit.", "NXP PRACTICAL"]}

1. Power off and set JP3/JP4 for the intended protocol. Use a correctly wired adapter and verify the far-end interface mode.
2. Inspect the BSP UART2 node and its pinctrl group, including the direction-control function for RS-485. Confirm the active Linux tty before opening it.
3. For half-duplex RS-485 use a driver-supported RS-485 configuration (TIOCSRS485); confirm direction polarity and timing against the circuit.
4. NXP PRACTICAL

.. END:list:0:4:3

.. START:section:0:5
Serial configuration: Linux verification
========================================

.. END:section:0:5

.. START:image:0:5:0

.. figure:: _images/figure_06.png
   :width: 100%
   :align: center

   Figure 6. Pollux X1 USB debug connector, manual, Fig. 23.

.. END:image:0:5:0

|

The default Linux console is UART1, routed through the CP2105 USB bridge. UART4 also uses that bridge for M7 debug. Keep the console available when experimenting with UART2. On the host use the enumerated USB serial path and 115200 8N1 with no flow control for the documented debug console.

.. START:code:0:5:2

.. code-block:: bash

   $ cat /proc/cmdline
   $ ls -l /dev/ttymxc* /dev/serial/by-path/* 2>/dev/null
   $ dmesg | grep -Ei "imx.*uart|ttymxc|serial"

.. END:code:0:5:2

Run on the target except USB host enumeration, which is performed on the host. The tty mapping must be confirmed from the active DT aliases and driver messages. Do not assume a device name based on the controller number.

Review and test
---------------

.. START:list:0:5:5

.. LIST_META: {"type": "auto", "head": "", "items": ["Inspect the UART2 DTS node for status, pinctrl and any RS-485 properties documented for the chosen BSP. Check for an existing getty or process using that port.", "For RS-232 use compatible endpoints and a terminal at matching baud/framing; send a known short test string each way.", "For RS-485 use an isolated test bus, suitable termination and a second compatible endpoint. Configure the driver using a BSP-supported utility or ioctl-capable application.", "Record received bytes, direction-control behavior and errors; restore jumpers and BSP settings if the test fails."]}

1. Inspect the UART2 DTS node for status, pinctrl and any RS-485 properties documented for the chosen BSP. Check for an existing getty or process using that port.
2. For RS-232 use compatible endpoints and a terminal at matching baud/framing; send a known short test string each way.
3. For RS-485 use an isolated test bus, suitable termination and a second compatible endpoint. Configure the driver using a BSP-supported utility or ioctl-capable application.
4. Record received bytes, direction-control behavior and errors; restore jumpers and BSP settings if the test fails.

.. END:list:0:5:5

.. START:note:0:5:6

.. note::

   The PHYTEC PD24.1.0 BSP manual describes RS-485 driver configuration. Exact polarity, delays and tty names must come from the installed release, not generic example values.

.. END:note:0:5:6

NXP PRACTICAL

.. START:section:0:6
Practical 2: CAN FD and termination
===================================

.. END:section:0:6

.. START:image:0:6:0

.. figure:: _images/figure_07.png
   :width: 100%
   :align: center

   Figure 7. CAN1 transceiver and termination jumper JP1, carrier sheet 14.

.. END:image:0:6:0

|

FLEXCAN1 and FLEXCAN2 connect to X3 and X4 respectively. The manual describes both as CAN FD capable. JP1 terminates CAN1 and JP2 terminates CAN2 with 120 Ω when closed; both are closed by default. Termination belongs at the two ends of the CAN bus, not at every node.

.. START:list:0:6:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Power off, establish the bus topology and check termination at both ends. Connect CAN_H, CAN_L and the appropriate reference ground. Do not connect the optional 5 V output to a logic pin.", "Confirm the controller, transceiver enable/reset dependencies and pinctrl in the BSP. Identify the SocketCAN interface on the target.", "On an isolated test bus, configure both endpoints at the same agreed bitrate, then transmit a test frame."]}

1. Power off, establish the bus topology and check termination at both ends. Connect CAN_H, CAN_L and the appropriate reference ground. Do not connect the optional 5 V output to a logic pin.
2. Confirm the controller, transceiver enable/reset dependencies and pinctrl in the BSP. Identify the SocketCAN interface on the target.
3. On an isolated test bus, configure both endpoints at the same agreed bitrate, then transmit a test frame.

.. END:list:0:6:2

.. START:code:0:6:3

.. code-block:: bash

   $ ip -details link show type can
   # Example: confirmed unused test interface can0
   $ ip link set can0 down
   $ ip link set can0 type can bitrate 500000
   $ ip link set can0 up
   # On a separate receiver: candump can0
   # On the transmitter: cansend can0 123#11223344
   $ ip -details -statistics link show can0

.. END:code:0:6:3

.. START:warning:0:6:4

.. warning::

   Classic CAN example, not CAN FD. CAN FD additionally requires matching data-phase timing and compatible endpoints. Never transmit test frames on a live production network. Tools ip, candump and cansend must be available; interface name is an example.

.. END:warning:0:6:4

NXP PRACTICAL

.. START:section:0:7
Practical 3: I²C and onboard resources
======================================

.. END:section:0:7

.. START:image:0:7:0

.. figure:: _images/figure_08.png
   :width: 100%
   :align: center

   Figure 8. Carrier EEPROM U16 with address selection and write protection, sheet 21.

.. END:image:0:7:0

|

I²C2 is shared across onboard devices and multiple connectors. A carrier interface is not automatically a dedicated bus. Use the documented 7-bit addresses to avoid conflicts before connecting another peripheral.

.. START:table:0:7:2

.. csv-table:: Table 5. Onboard devices and their addresses or locations
   :header: "Device or connector", "Address / location"
   :align: center
   :class: align-center

   "STUSB4500 U22", "0x28"
   "TUSB8042A U3", "0x44"
   "PCA9533D/01 U21", "0x62"
   "M24C02 EEPROM U16", "0x51 (default)"
   "Expansion X6", "SDA 11 / SCL 13"
   "Camera X12; PCIe X10", "Also share I²C2"

.. END:table:0:7:2

Source: manual §21.3.18.3 and §22.1. R39 is the optional EEPROM write-protect pull-up; TP41 and address-selection solder jumpers J30–J32 are design options, not routine software controls.

.. START:code:0:7:4

.. code-block:: bash

   $ i2cdetect -l
   $ ls /sys/bus/i2c/devices/
   $ for d in /sys/class/i2c-adapter/i2c-*; do
     echo "$d"; cat "$d/name"; readlink -f "$d/device";
   done

.. END:code:0:7:4

.. START:warning:0:7:5

.. warning::

   Identify adapters without scanning addresses. Do not probe or write the shared bus blindly: PMICs, EEPROMs and hub controllers can be sensitive to transactions. Never alter solder jumpers without hardware approval.

.. END:warning:0:7:5

NXP PRACTICAL

.. START:section:0:8
Practical 4: Expansion routing and shared functions
===================================================

.. END:section:0:8

.. START:image:0:8:0

.. figure:: _images/figure_09.png
   :width: 100%
   :align: center

   Figure 9. X6 expansion circuitry and ECSPI2 signals, PBA-C-17 sheet 19.

.. END:image:0:8:0

|

X6 exposes UART3, I²C2, ECSPI2 and several SD1 alternate functions. The carrier schematic contains routing links and nets with multiple possible functions. A connector with multiple labels is not several independent pins; selecting one alternate function may remove another.

.. START:table:0:8:2

.. csv-table:: Table 6. Expansion interface configuration decisions
   :header: "Resource", "Configuration decision"
   :align: center
   :class: align-center

   "ECSPI2", "X6 SPI group; confirm chip select, external device and actual assembly links."
   "ECSPI1", "Onboard TPM U24 (sheet 20); preserve its existing driver and chip select."
   "SD1 / GPIO2", "Choose the required alternate function and disable conflicting pinctrl consumers only after confirming no active board dependency."
   "UART3", "Check X6 route and existing alternate use; verify pad settings."

.. END:table:0:8:2

Board-level implementation
--------------------------

.. START:list:0:8:4

.. LIST_META: {"type": "auto", "head": "", "items": ["Check the pin mapping and voltage record from Document 05.", "Select one owner for each shared pad. Locate the existing controller and pinctrl groups in the matching DTS/DTSI.", "Add the external device description using its real binding, chip select or address and verified supply/reset/interrupt dependencies.", "Build and deploy a test DTB/overlay. Verify the bound device before running a controlled transaction."]}

1. Check the pin mapping and voltage record from Document 05.
2. Select one owner for each shared pad. Locate the existing controller and pinctrl groups in the matching DTS/DTSI.
3. Add the external device description using its real binding, chip select or address and verified supply/reset/interrupt dependencies.
4. Build and deploy a test DTB/overlay. Verify the bound device before running a controlled transaction.

.. END:list:0:8:4

.. START:note:0:8:5

.. note::

   Do not add a generic spidev compatible to production device trees; use the appropriate device binding or the BSP-provided test overlay.

.. END:note:0:8:5

NXP PRACTICAL

.. START:section:0:9
Practical 5: Ethernet PHY configuration
=======================================

.. END:section:0:9

.. START:image:0:9:0

.. figure:: _images/figure_10.png
   :width: 100%
   :align: center

   Figure 10. Carrier Ethernet0 RGMII and PHY circuit, PBA-C-17 sheet 11.

.. END:image:0:9:0

|

The Pollux design has two Ethernet paths: ENET0 RGMII reaches a carrier PHY, while ENET1 uses the SoM PHY and carrier connector/magnetics. Review the correct circuit before changing a PHY address, reset line or interface timing. PHY configuration is a hardware/software agreement, not simply enabling a MAC node.

.. START:table:0:9:2

.. csv-table:: Table 7. Ethernet hardware and BSP review checklist
   :header: "Review item", "BSP consideration"
   :align: center
   :class: align-center

   "RGMII signal routing", "Controller pinctrl and phy-mode; select delay mode to match actual board/PHY design."
   "MDIO/MDC and straps", "PHY address and phy-handle reference; do not guess from Ethernet port order."
   "Reset and power", "Reset GPIO polarity/timing, supplies and reference clock, when described by binding."
   "Magnetics and RJ45", "Link partner, cable and physical LED indicators."

.. END:table:0:9:2

.. START:code:0:9:3

.. code-block:: bash

   $ ip -br link
   # Replace eth0 with the verified port name
   $ ethtool eth0
   $ readlink -f /sys/class/net/eth0/device
   $ dmesg | grep -Ei "ethernet|mdio|phy|link"

.. END:code:0:9:3

Expected: correct PHY binds and a known-good link partner negotiates the supported speed/duplex. A link-up indication alone does not prove data integrity; test on a controlled network with an agreed IP configuration.

NXP PRACTICAL

.. START:section:0:10
Other Pollux carrier resources
==============================

.. END:section:0:10

.. START:table:0:10:0

.. csv-table:: Table 8. Carrier resources and Linux configuration requirements
   :header: "Resource", "Circuit / hardware review", "Linux configuration"
   :align: center
   :class: align-center

   "USB hub / X5", "Sheets 9–10: hub, reset, power switch and overcurrent", "USB host mode, PHY, hub reset, VBUS supply; inspect lsusb -t."
   "MicroSD X7", "Sheet 20: SD2 CMD/CLK/data, card detect, switched supply", "USDHC node, bus width, card detect, vmmc/vqmmc where applicable."
   "Camera X11/X12", "Sheet 15: CSI lanes, supply, I²C and control", "Sensor compatible, media endpoint links, clock/reset/supply, matching overlay."
   "HDMI / DSI / LVDS", "Sheets 16–17: connector, bridges, power and backlight", "Display pipeline, bridge/panel binding, endpoint links, backlight and regulators."
   "Fan X39", "Sheet 21 / hardware manual: PWM open-drain signal; jumper J5 selects fan or DSI route", "Verify pin ownership and PWM polarity; use appropriate fan/pwm driver."
   "TPM U24", "Sheet 20: ECSPI1 peripheral, reset and interrupt", "TPM SPI binding, correct chip select; do not disturb security data."

.. END:table:0:10:0

Inspection commands
-------------------

.. START:code:0:10:2

.. code-block:: bash

   $ lsusb -t
   $ lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
   $ ls /sys/class/drm/
   $ ls /dev/video* /dev/media* /dev/tpm* 2>/dev/null
   $ dmesg | grep -Ei "usb|mmc|drm|csi|tpm"

.. END:code:0:10:2

These commands inspect enumeration only, not end-to-end functionality. Verify a real card, display, camera or USB device on an approved test setup. Use the correct image and overlays for the accessory.

.. START:warning:0:10:4

.. warning::

   Never change the boot medium or active root filesystem for a storage test. Do not power an accessory until its current budget, pinout and cable orientation are confirmed.

.. END:warning:0:10:4

TI PRACTICAL

.. START:section:0:11
TI AM62x carrier implementation
===============================

.. END:section:0:11

.. START:main_content:0:11
The supplied PCM-071 and PBA-C-24 drawings describe a different board architecture. Do not reuse Pollux power or jumper settings. PBA-C-24 sheet 3 labels the power connector X2 as +5 V DC only. Sheet 4 shows a separate USB-C-to-main-power path; use the approved kit power procedure.

.. END:main_content:0:11

.. START:image:0:11:0

.. figure:: _images/figure_11.png
   :width: 100%
   :align: center

   Figure 11. PBA-C-24 sheet 3: 5 V input protection and VIN_PG circuit.

.. END:image:0:11:0

|

.. START:table:0:11:1

.. csv-table:: Table 9. Carrier subsystems and configuration focus
   :header: "Carrier subsystem", "Sheet", "Configuration focus"
   :align: center
   :class: align-center

   "X53 SoM mating connector", "2", "Match module connector X1, voltage domains and shared functions."
   "Power / reset / boot", "3–7, 11", "Supply sequencing, VIN_PG, reset circuit and boot switches."
   "USB debug X49", "8", "FT2232H bridge and buffer enable."
   "USB hub / Type-C", "9–10", "Power switch, role and overcurrent."
   "Ethernet / CAN", "12–13", "External PHY, transceiver and termination."
   "Wi-Fi / display / camera", "14–16", "Power, control, bus routing and accessory configuration."
   "User I/O / X17", "17, 20", "GPIO ownership, peripheral mux, external expansion."

.. END:table:0:11:1

.. START:warning:0:11:2

.. warning::

   TI assembly options, power-domain jumper positions and actual hardware voltage levels must be verified on the physical board. A Pollux 12/24 V adapter must never be used for the AM62x 5 V input.

.. END:warning:0:11:2

TI PRACTICAL

.. START:section:0:12
Practical 6: AM62x debug UART and CAN
=====================================

.. END:section:0:12

.. START:image:0:12:0

.. figure:: _images/figure_12.png
   :width: 100%
   :align: center

   Figure 12. PBA-C-24 sheet 8: UART0 and MCU UART0 through FT2232H to X49.

.. END:image:0:12:0

|

The main UART0 is the documented default Linux console; the FTDI bridge also connects MCU UART0. Verify which host serial port corresponds to the console before changing pinmux. On the host, check /dev/serial/by-id or /dev/serial/by-path and open the appropriate port with the BSP console settings.

.. START:image:0:12:2

.. figure:: _images/figure_13.png
   :width: 100%
   :align: center

   Figure 13. PBA-C-24 sheet 13: CAN FD0 circuit and X9; JP3 termination.

.. END:image:0:12:2

|

CAN0 at X9 uses the main M_CAN controller and TCAN1044VDD transceiver. The drawing labels a termination jumper JP3, and the control net GPIO1_CAN0_nEN. Check the assembly and board documentation before enabling termination. Review the controller, transceiver control and pinctrl in the TI BSP; do not copy FLEXCAN settings from Pollux. Use the isolated SocketCAN test method described earlier with the actual interface name.

TI PRACTICAL

.. START:section:0:13
Practical 7: AM62x X17 SPI0 overlay
===================================

.. END:section:0:13

.. START:image:0:13:0

.. figure:: _images/figure_14.png
   :width: 100%
   :align: center

   Figure 14. X17 expansion connector excerpt, PBA-C-24 sheet 20; SPI0 signals highlighted.

.. END:image:0:13:0

|

The PHYTEC AM62x PD24.1.1 SPI guide and PD26.1.0 release notes identify a BSP-provided X17 SPI0 test overlay. The supplied schematic exposes SPI0 clock and data signals at the expansion connector. The published test connects X17 pins 40 and 42 (SPI0 D0/D1) only for the documented loopback setup.

.. START:list:0:13:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Check the exact board revision, I/O domain and header orientation. Confirm that the two pins are not driven outputs in the intended test mode. Disconnect external devices and power off before wiring.", "Inspect the boot partition and current U-Boot environment. Confirm that k3-am62-phyboard-lyra-x17-spi0.dtbo exists in the installed BSP. Preserve current overlay names; do not overwrite required overlays.", "For a controlled temporary boot, add the verified overlay to the existing list. The following command is only for a test image with no other required overlays."]}

1. Check the exact board revision, I/O domain and header orientation. Confirm that the two pins are not driven outputs in the intended test mode. Disconnect external devices and power off before wiring.
2. Inspect the boot partition and current U-Boot environment. Confirm that k3-am62-phyboard-lyra-x17-spi0.dtbo exists in the installed BSP. Preserve current overlay names; do not overwrite required overlays.
3. For a controlled temporary boot, add the verified overlay to the existing list. The following command is only for a test image with no other required overlays.

.. END:list:0:13:2

.. START:code:0:13:3

.. code-block:: console

   printenv overlays fdtfile
   setenv overlays k3-am62-phyboard-lyra-x17-spi0.dtbo
   boot

.. END:code:0:13:3

.. START:code:0:13:4

.. code-block:: bash

   # Linux target: identify the actual device first
   $ ls -l /dev/spidev*
   # Example only if the verified device is spidev1.0:
   $ spidev_test -v -D /dev/spidev1.0 -s 500000

.. END:code:0:13:4

.. START:note:0:13:5

.. note::

   Expected loopback: received bytes match sent bytes. The official guide contains differing spidev examples; actual device numbering must be checked on the running image. Do not save the boot environment until testing and recovery are complete.

.. END:note:0:13:5

TI PRACTICAL

.. START:section:0:14
AM62x user GPIO and shared functions
====================================

.. END:section:0:14

.. START:image:0:14:0

.. figure:: _images/figure_15.png
   :width: 100%
   :align: center

   Figure 15. User LED/button circuits, carrier sheet 17; alternate-function nets highlighted.

.. END:image:0:14:0

|

The carrier uses X_GPMC0_ADVn_ALE/GPIO0_32/LED1 for an LED circuit and X_UART0_RTSN/GPIO1_23/BUT1 for a user button. These labels demonstrate why a controller’s alternate function may be reserved by an existing board feature. GPIO numbering in the schematic is not necessarily a Linux global GPIO number.

.. START:list:0:14:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Locate the LED or key node in the carrier device tree and its pinctrl group. Identify the active polarity from the circuit and device tree.", "Check whether the Linux LED or input subsystem already owns the line. Use that subsystem rather than requesting the same GPIO directly.", "If a custom design requires another function, review boot-time uses and competing consumers before modifying the pinctrl or disabling an existing node."]}

1. Locate the LED or key node in the carrier device tree and its pinctrl group. Identify the active polarity from the circuit and device tree.
2. Check whether the Linux LED or input subsystem already owns the line. Use that subsystem rather than requesting the same GPIO directly.
3. If a custom design requires another function, review boot-time uses and competing consumers before modifying the pinctrl or disabling an existing node.

.. END:list:0:14:2

.. START:code:0:14:3

.. code-block:: bash

   $ ls /sys/class/leds/
   $ cat /proc/bus/input/devices
   $ gpioinfo
   $ ls /sys/kernel/debug/pinctrl/ 2>/dev/null

.. END:code:0:14:3

The commands are read-only discovery examples; gpioinfo requires libgpiod tools and debugfs availability depends on the kernel. To test a user LED, use the documented LED class entry only after confirming the selected LED and its trigger. Restore its original trigger/state after testing.

.. START:warning:0:14:5

.. warning::

   Avoid repurposing a boot strap, console signal, regulator enable or reset as GPIO merely because the processor supports that alternate mux mode.

.. END:warning:0:14:5

BSP IMPLEMENTATION

.. START:section:0:15
From carrier circuitry to the Linux BSP
=======================================

.. END:section:0:15

.. START:main_content:0:15
Use the software release that matches the actual board, rather than copying a device tree from a different processor family or an unrelated release. PHYTEC BSP documentation describes a layered model: SoC, SoM and carrier-board descriptions, plus board-level DTS and optional overlays.

.. END:main_content:0:15

.. START:table:0:15:0

.. csv-table:: Table 10. Hardware configuration and corresponding BSP properties
   :header: "Layer / property", "Purpose"
   :align: center
   :class: align-center

   "SoC .dtsi", "Controller register ranges, interrupts, clocks and common hardware definitions."
   "SoM .dtsi", "Module-populated devices, memory, PMIC and onboard PHY."
   "Carrier .dtsi / board .dts", "External interfaces, routing pinctrl, regulators, connectors and device nodes."
   "Overlay .dtso / .dtbo", "Optional feature or accessory configuration where the BSP supports it."
   "status / pinctrl-0", "Controller availability and selected pad configuration."
   "compatible / reg", "Device identity and bus address / chip select, according to binding."
   "*-supply / reset-gpios / interrupts", "Real physical dependencies, when the binding defines those properties."

.. END:table:0:15:0

Release-specific examples
-------------------------

Pollux PD24.1.0 NXP manual points to imx8mp-phyboard-pollux-rdk.dts in the v6.6.23-2.0.0-phy10 kernel tree. AM62x PD26.1.0 lists k3-am625-phyboard-lyra-rdk.dts, k3-am62-phycore-som.dtsi and k3-am62x-phyboard-lyra.dtsi. Use these as navigation examples only; check the source tree actually used by your build.

.. START:code:0:15:2

.. code-block:: bash

   # Host: inside the matching Linux source tree
   $ find arch/arm64/boot/dts -iname "*pollux*" -o -iname "*lyra*"
   $ grep -R -n -E "&uart2|&main_uart0|&main_spi0" \
     arch/arm64/boot/dts/freescale arch/arm64/boot/dts/ti

.. END:code:0:15:2

.. START:note:0:15:3

.. note::

   The exact node labels and bindings vary by release. The commands help locate candidates; review includes and the board build target before editing.

.. END:note:0:15:3

BSP IMPLEMENTATION

.. START:section:0:16
Controlled configuration, build and rollback
============================================

.. END:section:0:16

.. START:list:0:16:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Capture baseline: board revision, assembly option, boot source, kernel version, active DTB and overlay list. Keep a working recovery medium.", "Create a change record for the intended interface. Verify schematic route, electrical compatibility, component population, jumper state, driver binding and test equipment.", "Modify only the board-level source or supported overlay in a version-controlled branch. Check pinmux ownership and required supplies, resets and clocks; run a code review.", "Build using the selected PHYTEC BSP workflow. For Yocto, retain patches in your own layer and build the kernel/image as directed by the BSP release manual.", "Install the matching DTB/overlay to a test boot medium following the release-specific deployment instructions; keep the original files and environment. Boot and check logs.", "Perform a bounded test. If verification fails, restore the original configuration and record the failing layer before investigating further."]}

1. Capture baseline: board revision, assembly option, boot source, kernel version, active DTB and overlay list. Keep a working recovery medium.
2. Create a change record for the intended interface. Verify schematic route, electrical compatibility, component population, jumper state, driver binding and test equipment.
3. Modify only the board-level source or supported overlay in a version-controlled branch. Check pinmux ownership and required supplies, resets and clocks; run a code review.
4. Build using the selected PHYTEC BSP workflow. For Yocto, retain patches in your own layer and build the kernel/image as directed by the BSP release manual.
5. Install the matching DTB/overlay to a test boot medium following the release-specific deployment instructions; keep the original files and environment. Boot and check logs.
6. Perform a bounded test. If verification fails, restore the original configuration and record the failing layer before investigating further.

.. END:list:0:16:0

Runtime identity and driver evidence
------------------------------------

.. START:code:0:16:2

.. code-block:: bash

   $ uname -a
   $ tr "\000" "\n" </proc/device-tree/model
   $ tr "\000" "\n" </proc/device-tree/compatible
   $ cat /proc/cmdline
   # If dtc is installed and readable:
   $ dtc -I fs -O dts /sys/firmware/devicetree/base > /tmp/active.dts
   $ dmesg | grep -Ei "pinctrl|probe|defer|regulator|reset"

.. END:code:0:16:2

The active tree includes bootloader changes and applied overlays. It is useful for verification but not a replacement for the maintained source. Save build and boot logs with the exact revision, test outcome and rollback evidence.

.. START:warning:0:16:4

.. warning::

   Never overwrite an only working DTB or persist bootloader changes before a recovery path is available. No build or deployment was executed for this guide.

.. END:warning:0:16:4

REVIEW

.. START:section:0:17
Troubleshooting and acceptance record
=====================================

.. END:section:0:17

.. START:table:0:17:0

.. csv-table:: Table 11. Carrier interface troubleshooting
   :header: "Symptom", "Likely check / next action"
   :align: center
   :class: align-center

   "No boot / reset loop", "Correct supply, boot switch, power-good, reset; restore known-good boot media."
   "UART device missing", "Check active DT, pinctrl, driver, aliases and logs."
   "UART data corrupt / one-way", "Check JP3/JP4 on Pollux, protocol, adapter, baud and direction control."
   "CAN bus-off", "Check bus topology, termination, bitrate and transceiver enable."
   "I²C transfer fails", "Check bus identity, device power, pull-ups, address collision and kernel ownership."
   "Ethernet no link", "Check cable, PHY power/reset, MDIO address, RGMII mode and logs."
   "SPI test fails", "Check active overlay, data pin roles, CS, clock mode and device node."
   "GPIO busy", "Check existing LED/key/regulator consumer; do not force it free."

.. END:table:0:17:0

Example configuration record: Pollux UART2 half-duplex
------------------------------------------------------

.. START:table:0:17:2

.. csv-table:: Table 12. Configuration and verification record
   :header: "Field", "Planned configuration / evidence"
   :align: center
   :class: align-center

   "Hardware", "PBA-C-17 PCB 1552.2, drawing rev. 002; actual assembly pending."
   "Board settings", "JP3 1+2, JP4 1+2; X2 pins 4/5/9; manual Tables 42/44."
   "BSP settings", "Confirm UART2 node, direction control, actual tty and RS-485 ioctl configuration."
   "Test criteria", "Known test bytes received both ways; direction releases bus; no communication errors."
   "Rollback", "Power off, restore original jumpers, restore original DTB/serial mode."
   "Status", "Document reviewed; hardware test pending."

.. END:table:0:17:2

REVIEW

.. START:section:0:18
Verification checklist and references
=====================================

.. END:section:0:18

Release checklist
-----------------

.. START:list:0:18:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["Exact board, PCB revision, assembly variant, power input and recovery method confirmed.", "Connector route, mode-selection jumpers, voltage levels, termination and occupied signals verified.", "Matching BSP source, active DTB, overlays, pinctrl and external device binding reviewed.", "Kernel build/deployment verified on a test system; actual driver binding and runtime behavior recorded.", "Peripheral test passed with approved equipment; rollback tested and change record reviewed."]}

- Exact board, PCB revision, assembly variant, power input and recovery method confirmed.
- Connector route, mode-selection jumpers, voltage levels, termination and occupied signals verified.
- Matching BSP source, active DTB, overlays, pinctrl and external device binding reviewed.
- Kernel build/deployment verified on a test system; actual driver binding and runtime behavior recorded.
- Peripheral test passed with approved equipment; rollback tested and change record reviewed.

.. END:list:0:18:1

Supplied primary references
---------------------------

.. START:list:0:18:3

.. LIST_META: {"type": "bullet", "head": "", "items": ["L-1009e.A3 Hardware Manual – phyCORE-i.MX 8M Plus / phyBOARD-Pollux (1549.3/1552.2); Tables 40, 42, 44, 46, 58–62.", "PCM-070-1549-3-002_release.pdf (12 sheets); PBA-C-17-1552-2-002_release.pdf (21 sheets), especially 3–21.", "PCM-071-1573-2-001_release.pdf (14 sheets); PBA-C-24-1576-4-006_release.pdf (21 sheets), especially 2–20."]}

- L-1009e.A3 Hardware Manual – phyCORE-i.MX 8M Plus / phyBOARD-Pollux (1549.3/1552.2); Tables 40, 42, 44, 46, 58–62.
- PCM-070-1549-3-002_release.pdf (12 sheets); PBA-C-17-1552-2-002_release.pdf (21 sheets), especially 3–21.
- PCM-071-1573-2-001_release.pdf (14 sheets); PBA-C-24-1576-4-006_release.pdf (21 sheets), especially 2–20.

.. END:list:0:18:3

Official software references (release-specific)
-----------------------------------------------

| `PHYTEC Pollux PD24.1.0 NXP BSP <https://phytec.github.io/doc-bsp-yocto/bsp/imx8/imx8mp/pd24.1.0_nxp.html>`_
| `PHYTEC AM62x PD26.1.0 release notes / device tree summary <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/releasenotes/pd26.1.0.html>`_
| `AM62x PD24.1.1 SPI interface guide <https://docs.phytec.com/projects/yocto-phycore-am62x/en/bsp-yocto-ampliphy-am62x-pd24.1.1/interfaceguides/SPI.html>`_
| `AM62x interface and bootloader guides <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/>`_
| `Linux device tree and binding documentation <https://docs.kernel.org/devicetree/>`_

.. START:note:0:18:5

.. note::

   Limitations: No actual BSP source checkout, build, overlay deployment or board measurements were performed. The legacy pinout workbook was not relied on; hardware manual and schematic evidence were used. TI board assembly and voltage levels must be independently confirmed.

.. END:note:0:18:5
