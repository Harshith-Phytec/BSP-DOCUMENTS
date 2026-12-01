.. _phytec-hardware-interfaces-connector-pin-mapping-and-voltage-level-identification:

=================================================================================
PHYTEC Hardware Interfaces Connector Pin Mapping and Voltage-Level Identification
=================================================================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:list:0:0:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Identify connector designators, pin numbers and physical orientation using hardware documentation.", "Map processor functions through the SoM connector to carrier-board interfaces without confusing package balls and connector pins.", "Distinguish power, ground, digital input/output, open-drain and differential interfaces.", "Determine the nominal voltage domain and verify electrical compatibility before connecting external hardware.", "Record pin assignments and use the verified mapping for Linux BSP configuration."]}

- Identify connector designators, pin numbers and physical orientation using hardware documentation.
- Map processor functions through the SoM connector to carrier-board interfaces without confusing package balls and connector pins.
- Distinguish power, ground, digital input/output, open-drain and differential interfaces.
- Determine the nominal voltage domain and verify electrical compatibility before connecting external hardware.
- Record pin assignments and use the verified mapping for Linux BSP configuration.

.. END:list:0:0:0

Reference platforms
-------------------

.. START:table:0:0:2

.. csv-table:: Table 1. Reference hardware platforms and drawing revisions
   :header: "Platform", "SoM / PCB / drawing rev.", "Carrier / PCB / drawing rev."
   :align: center
   :class: align-center

   "NXP i.MX 8M Plus", "PCM-070 / 1549.3 / 002", "PBA-C-17 / 1552.2 / 002"
   "TI AM62x", "PCM-071 / 1573.2 / 001", "PBA-C-24 / 1576.4 / 006"

.. END:table:0:0:2

Pollux hardware manual L-1009e.A3 matches the NXP PCB pair. The TI examples use the supplied schematic revisions; an AM62x hardware manual and assembly BOM were not provided.

How this guide differs from Document 04
---------------------------------------

Document 04 follows electrical nets across schematic sheets. Document 05 starts from the intended physical connector and produces a pin/voltage compatibility record. Document 06 will cover interface implementation and board configuration in more detail.

FOUNDATIONS

.. START:section:0:1
Identify the board and connector
================================

.. END:section:0:1

.. START:main_content:0:1
Before choosing a pin, identify the SoM and carrier product numbers, PCB revisions and assembly options printed on the hardware. Select matching documentation; a connector number is local to one PCB design.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Pollux component placement, top view (L-1009e.A3, Fig. 15).

.. END:image:0:1:0

|

Common Pollux connectors
------------------------

.. START:table:0:1:2

.. csv-table:: Table 2. Common Pollux connectors and functions
   :header: "Reference", "Function", "Hardware manual topic"
   :align: center
   :class: align-center

   "X1", "USB debug", "USB debug interface"
   "X2", "RS-232 / RS-485", "Serial interface"
   "X3 / X4", "CAN FD", "CAN FD interfaces"
   "X6", "Expansion", "Expansion connector"
   "X8 / X9", "Ethernet RJ45", "Ethernet interfaces"
   "X22 / X23", "USB-PD power / DC power", "Power supply"

.. END:table:0:1:2

.. START:warning:0:1:3

.. warning::

   The SoM connector X1 and the carrier USB debug connector X1 are different components on different PCBs. Always qualify a reference with the board name.

.. END:warning:0:1:3

FOUNDATIONS

.. START:section:0:2
Understand pin numbering and mapping
====================================

.. END:section:0:2

.. START:image:0:2:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Carrier mating connector X36 location (L-1009e.A3, Fig. 17).

.. END:image:0:2:0

|

The plugged PCM-070 uses connector coordinates such as B2 and B3. These are not processor BGA balls, DSC solder-contact numbers, Linux GPIO numbers, or X6 header pin numbers. The SoM X1 mates with carrier X36; the AM62x X1 mates with X53.

.. START:image:0:2:2

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. PCM-070 sheet 2: X1 B2/B3 carry UART2 RX/TX.

.. END:image:0:2:2

|

.. START:image:0:2:3

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. PBA-C-17 sheet 3: matching X36 B2/B3; cross-reference points to sheet 13.

.. END:image:0:2:3

|

Practical procedure
-------------------

.. START:list:0:2:5

.. LIST_META: {"type": "auto", "head": "", "items": ["Find the external connector in the component placement diagram; confirm pin 1 from the board marking and connector drawing.", "Use the connector table to identify the signal and direction. Do not infer odd/even orientation from a photograph alone.", "Locate the corresponding carrier net, mating pin and SoM net. Record any renamed net, jumper or buffer.", "Check the module pinout table or the matching schematic and manual, then check the processor pad function and Linux pinctrl.", "FOUNDATIONS"]}

1. Find the external connector in the component placement diagram; confirm pin 1 from the board marking and connector drawing.
2. Use the connector table to identify the signal and direction. Do not infer odd/even orientation from a photograph alone.
3. Locate the corresponding carrier net, mating pin and SoM net. Record any renamed net, jumper or buffer.
4. Check the module pinout table or the matching schematic and manual, then check the processor pad function and Linux pinctrl.
5. FOUNDATIONS

.. END:list:0:2:5

.. START:section:0:3
Signal direction and interface types
====================================

.. END:section:0:3

.. START:main_content:0:3
Direction is normally expressed relative to the board or device being documented. A controller TX output connects to a compatible receiver input; a bidirectional bus cannot be treated as a fixed output. A pin type describes capability, not necessarily the current Linux configuration.

.. END:main_content:0:3

.. START:table:0:3:0

.. csv-table:: Table 3. Interface types and electrical connection checks
   :header: "Manual notation", "Meaning", "Connection check"
   :align: center
   :class: align-center

   "I / O", "Digital input / output", "Do not connect two push-pull outputs together."
   "I/O", "Bidirectional / push-pull output", "Set direction before driving the line."
   "I/OD, OD", "Open-drain input/output or output", "Needs a suitable pull-up; check bus voltage."
   "OD-BI-PU", "Open-drain bidirectional with pull-up", "Existing pull-ups may already be fitted."
   "PWR_I / PWR_O", "Supply input / output", "Never treat a supply output as GPIO."
   "REF_O", "Reference voltage output", "Not a general power supply unless specified."
   "USB_I/O, ETH_I/O, CAN_I/O", "Protocol-specific differential signals", "Use matching transceiver/cable and impedance; not GPIO."
   "N.C.", "Not connected in the stated design", "Do not assume an unused pin is available."

.. END:table:0:3:0

Source: L-1009e.A3, §3.2 and connector tables. Actual direction is determined by selected function and controller mode.

Active-low signals
------------------

Names such as X_nRESET or a suffix _B may indicate active-low behavior. A reset input is asserted low; it is not a general output. A GPIO may also be used for boot strapping, PMIC control or interrupt service. Verify the signal’s role before changing direction.

.. START:note:0:3:3

.. note::

   Linux GPIO active-low flags describe logical polarity, not the electrical voltage level or output drive capability.

.. END:note:0:3:3

FOUNDATIONS

.. START:section:0:4
Determine the voltage domain
============================

.. END:section:0:4

.. START:main_content:0:4
A voltage domain is the supply group defining the I/O circuitry. The SoM input supply, pad-bank supply, external connector supply and bus signaling standard are distinct. A 3.3 V-powered board does not imply that all its interfaces tolerate 3.3 V or 5 V.

.. END:main_content:0:4

NXP example: PCM-070 VDD_IO
---------------------------

The manual states that X1-D8 (X_VIO_Ctrl) selects VDD_IO: connected to VIN_3V3 selects 3.3 V; connected to GND selects 1.8 V. Some other pads use separate fixed or switched domains, so consult each signal table. On the supplied Pollux drawing X36-D8 is associated with X_VIO_CTRL; the manual gives the carrier X6 signal levels explicitly.

.. START:image:0:4:1

.. figure:: _images/figure_05.png
   :width: 100%
   :align: center

   Figure 5. PBA-C-17 sheet 3: module connector power and X_VIO_CTRL net. Follow the wire/link in the full sheet.

.. END:image:0:4:1

|

.. START:table:0:4:2

.. csv-table:: Table 4. Voltage-domain compatibility parameters
   :header: "Parameter", "What to verify"
   :align: center
   :class: align-center

   "Nominal supply", "Actual I/O domain, not just VCC input."
   "VIH / VIL", "Receiver input thresholds versus driver VOH / VOL."
   "Absolute maximum", "Permitted input voltage including power-off conditions."
   "Drive / load", "Output current, fan-out, capacitance and edge rate."
   "Power sequencing", "No back-powering through protection diodes; check enable control."

.. END:table:0:4:2

.. START:warning:0:4:3

.. warning::

   A nominal voltage is not an absolute maximum rating. Obtain the exact processor and external device datasheets before approving a connection. The manual §7.4 describes X_nPWR_READY (X1-C14) for external logic supply sequencing.

.. END:warning:0:4:3

NXP PRACTICAL

.. START:section:0:5
Pollux expansion connector X6
=============================

.. END:section:0:5

.. START:image:0:5:0

.. figure:: _images/figure_06.png
   :width: 100%
   :align: center

   Figure 6. Physical location of X6 (L-1009e.A3, Fig. 31).

.. END:image:0:5:0

|

.. START:image:0:5:1

.. figure:: _images/figure_07.png
   :width: 100%
   :align: center

   Figure 7. X6 schematic excerpt with selected interface nets highlighted (PBA-C-17, sheet 19).

.. END:image:0:5:1

|

X6 carries multiple interfaces, logic levels and supply outputs. The manual Table 58 provides the numbered pin list. Use that table with the physical connector drawing and the schematic; the interface examples in this guide provide a focused working subset.

.. START:warning:0:5:3

.. warning::

   Check the pin-1 indicator and mating cable orientation before connecting. Do not connect a module until all power and ground pins have been identified.

.. END:warning:0:5:3

NXP PRACTICAL

.. START:section:0:6
X6: power pins and sensitive signals
====================================

.. END:section:0:6

.. START:table:0:6:0

.. csv-table:: Table 5. Pollux X6 power and sensitive signal assignments
   :header: "X6 pin", "Signal", "Type / nominal level", "Use / caution"
   :align: center
   :class: align-center

   "1", "VCC_3V3_SW", "Supply out / 3.3 V", "Switched supply; verify current budget."
   "2", "VCC_5V_SW", "Supply out / 5 V", "Not a 5 V logic input."
   "3", "VCC_1V8_EXP_CON", "Supply out / 1.8 V", "Check current budget."
   "4, 9, 14, 19, 24, 29, 34, 41, 46, 51, 56, 59", "GND", "Ground", "Use appropriate return pin."
   "23", "X_nRESET", "OD-BI-PU / 3.3 V", "Global reset; not generic GPIO."
   "48", "X_ONOFF", "Input / 1.8 V", "Power control; do not drive 3.3 V."
   "50", "X_PMIC_ON_REQ", "Output / 1.8 V", "PMIC sequencing signal."
   "52", "X_GPIO1_IO02 / PMIC_WDOG", "Input / 3.3 V (carrier table)", "May power off SoM."
   "53, 55", "X_ETH1_GPIO0/1", "I/O / 1.8 V", "Ethernet PHY pins, not SoC GPIO."
   "57", "VCC_IN", "Supply out / 12–24 V", "High relative to logic; never connect to GPIO."
   "58", "ETH0_LED_1", "Output / 1.8 V", "PHY LED signal."
   "60", "VCC_5V_MAIN", "Supply out / 5 V", "Always-on supply per manual."

.. END:table:0:6:0

Source: L-1009e.A3, Table 58. Pin 57 is the board input supply made available at X6; the actual voltage depends on the power source. This is a selected subset, not a complete connector pinout.

Power input versus output
-------------------------

.. START:image:0:6:3

.. figure:: _images/figure_08.png
   :width: 100%
   :align: center

   Figure 8. Pollux power connectors X22/X23 (manual, Fig. 18).

.. END:image:0:6:3

|

.. START:warning:0:6:4

.. warning::

   X23 pin 1 is DC input (12–24 V nominal); pin 2 is ground. Do not power via X22 and X23 simultaneously. Never change jumpers while powered (manual).

.. END:warning:0:6:4

NXP PRACTICAL

.. START:section:0:7
X6: UART3 logic-level interface
===============================

.. END:section:0:7

.. START:main_content:0:7
Use UART3 as a worked example of a logic-level serial interface. The PHYTEC hardware manual identifies UART3 at X6; the same UART3 nets may also be routed to other board circuitry or duplicate connector positions through links.

.. END:main_content:0:7

.. START:table:0:7:0

.. csv-table:: Table 6. Pollux UART3 expansion connector mapping
   :header: "Signal / direction", "SoM X1 and CB X36", "X6 pin / link", "Level"
   :align: center
   :class: align-center

   "X_UART3_TXD / output", "A5", "5 via J47; 33 via J33", "3.3 V"
   "X_UART3_RXD / input", "A4", "8 via J46; 31 via J34", "3.3 V"
   "UART3_CTS_B / input", "B49 (SD1_STROBE alt.)", "6", "3.3 V"
   "UART3_RTS_B / output", "B46 (SD1_RESET_B alt.)", "7", "3.3 V"
   "GND", "Ground", "4 or 9", "0 V reference"

.. END:table:0:7:0

Sources: PCM-070 sheet 2; PBA-C-17 sheets 3, 19; manual. CTS/RTS directions assume UART controller mode; alternate functions require matching pinmux. Verify actual jumper population and existing users.

How to connect a 3.3 V UART adapter
-----------------------------------

Pollux TX (X6-5) → adapter RX   |   Pollux RX (X6-8) ← adapter TX

Pollux GND (X6-4) ↔ adapter GND

.. START:list:0:7:3

.. LIST_META: {"type": "auto", "head": "", "items": ["Check adapter logic-level specifications; do not use a raw RS-232 port or a 5 V UART output.", "Power off both devices before wiring. Connect common ground and cross TX/RX; leave adapter supply disconnected unless the power design explicitly requires it.", "Verify UART3 pinctrl and node status in the BSP; identify the actual tty device from the running system.", "Use the baud rate, framing and flow-control settings required by both endpoints."]}

1. Check adapter logic-level specifications; do not use a raw RS-232 port or a 5 V UART output.
2. Power off both devices before wiring. Connect common ground and cross TX/RX; leave adapter supply disconnected unless the power design explicitly requires it.
3. Verify UART3 pinctrl and node status in the BSP; identify the actual tty device from the running system.
4. Use the baud rate, framing and flow-control settings required by both endpoints.

.. END:list:0:7:3

.. START:warning:0:7:4

.. warning::

   A USB-to-UART adapter may expose a 5 V supply even if its logic is 3.3 V. Verify the adapter output level, not the label on its VCC pin.

.. END:warning:0:7:4

NXP PRACTICAL

.. START:section:0:8
X6: I²C2 bus and SPI2 mapping
=============================

.. END:section:0:8

I²C2: bidirectional open-drain bus
----------------------------------

.. START:table:0:8:1

.. csv-table:: Table 7. Pollux I²C2 expansion connector mapping
   :header: "Signal", "X1 / X36", "X6", "Level"
   :align: center
   :class: align-center

   "X_I2C2_SDA", "B14", "11", "3.3 V"
   "X_I2C2_SCL", "B13", "13", "3.3 V"
   "GND", "Ground", "14", "0 V"

.. END:table:0:8:1

Sources: manual; PBA-C-17 sheets 3, 19. I²C2 is shared with carrier devices: 0x28 STUSB4500, 0x44 TUSB8042A, 0x62 PCA9533, 0x51 EEPROM U16. Addresses are 7-bit. Check optional devices and address conflicts before adding another device.

Connect SDA to SDA and SCL to SCL with common ground. The manual lists X6 as OD-BI-PU. Check the effective pull-up resistance, bus capacitance and both sides’ allowable voltage. A 1.8 V sensor may need a bidirectional open-drain level translator; do not pull the bus to 5 V.

ECSPI2: controller-to-peripheral example
----------------------------------------

.. START:table:0:8:5

.. csv-table:: Table 8. Pollux ECSPI2 signals and controller directions
   :header: "Signal", "X1 / X36", "X6", "Direction (controller mode)"
   :align: center
   :class: align-center

   "X_ECSPI2_SCLK", "B34", "43", "Output"
   "X_ECSPI2_MOSI", "B32", "45", "Output"
   "X_ECSPI2_MISO", "B33", "47", "Input"
   "X_ECSPI2_SS0", "B31", "49", "Output"
   "GND", "Ground", "46", "Reference"

.. END:table:0:8:5

Sources: manual; PBA-C-17 sheets 3, 19. X6 ECSPI2 signals are listed at 3.3 V. Match SPI mode, clock limit, chip-select polarity and logic thresholds. For bidirectional or mixed-direction translation, choose a translator suitable for push-pull SPI, not an arbitrary I²C translator.

.. START:warning:0:8:7

.. warning::

   Do not blindly scan an I²C bus containing power controllers or EEPROMs. Prefer the hardware manual and known device-specific transactions; invasive probing can disrupt onboard devices.

.. END:warning:0:8:7

NXP PRACTICAL

.. START:section:0:9
X6: GPIO alternate functions
============================

.. END:section:0:9

.. START:main_content:0:9
Several expansion pins are named after SD1 pads but support GPIO alternate functions. Physical routing remains the same when the Linux pinmux changes; only the processor function and pad settings change.

.. END:main_content:0:9

.. START:table:0:9:0

.. csv-table:: Table 9. Pollux X6 SD1 and GPIO alternate functions
   :header: "X6", "X1 / X36", "SoM net / carrier function", "Level"
   :align: center
   :class: align-center

   "25", "B48", "X_SD1_CMD / GPIO2_IO01", "3.3 V"
   "26", "B51", "X_SD1_DATA0 / GPIO2_IO02", "3.3 V"
   "27", "B50", "X_SD1_CLK / GPIO2_IO00", "3.3 V"
   "28", "B52", "X_SD1_DATA1 / GPIO2_IO03", "3.3 V"
   "30", "B53", "X_SD1_DATA2 / GPIO2_IO04", "3.3 V"
   "32", "B55", "X_SD1_DATA3 / GPIO2_IO05", "3.3 V"
   "35", "B56", "X_SD1_DATA4 / GPIO2_IO06", "3.3 V"
   "36", "B57", "X_SD1_DATA5 / GPIO2_IO07", "3.3 V"
   "38", "B58", "X_SD1_DATA6 / GPIO2_IO08", "3.3 V"
   "44", "B59", "X_SD1_DATA7 / GPIO2_IO09", "3.3 V"

.. END:table:0:9:0

Sources: PCM-070 sheet 2, PBA-C-17 sheets 3/19, manual. This table lists alternate functions, not proof that Linux has released the lines.

Example: verify X6 pin 27 before use
------------------------------------

.. START:list:0:9:3

.. LIST_META: {"type": "auto", "head": "", "items": ["Identify SD1_CLK / GPIO2_IO00 in the table and confirm the matching B50 position.", "Check whether SD1 or another driver owns this pad in the active device tree and runtime pinctrl.", "If the design permits a GPIO, configure the pad for GPIO and select direction, initial state and bias based on the circuit.", "Use the GPIO chip and line offset reported by Linux rather than assuming a fixed global GPIO number."]}

1. Identify SD1_CLK / GPIO2_IO00 in the table and confirm the matching B50 position.
2. Check whether SD1 or another driver owns this pad in the active device tree and runtime pinctrl.
3. If the design permits a GPIO, configure the pad for GPIO and select direction, initial state and bias based on the circuit.
4. Use the GPIO chip and line offset reported by Linux rather than assuming a fixed global GPIO number.

.. END:list:0:9:3

.. START:warning:0:9:4

.. warning::

   Never repurpose a line used for boot, reset, storage, PMIC, or a bound driver without reviewing the complete board design.

.. END:warning:0:9:4

NXP PRACTICAL

.. START:section:0:10
X2: RS-232 and RS-485 are not UART logic
========================================

.. END:section:0:10

.. START:image:0:10:0

.. figure:: _images/figure_09.png
   :width: 100%
   :align: center

   Figure 9. X2 physical connector (L-1009e.A3, Fig. 19).

.. END:image:0:10:0

|

UART2 crosses a serial transceiver on Pollux. The external X2 interface is selected by JP3/JP4, not merely by changing device-tree pinmux.

.. START:table:0:10:2

.. csv-table:: Table 10. Serial interface mode selection using JP3 and JP4
   :header: "JP3", "JP4", "Mode"
   :align: center
   :class: align-center

   "1+2", "1+2", "RS-485 half-duplex"
   "1+2", "2+3", "RS-485 full-duplex"
   "2+3", "Either", "RS-232 DTE"

.. END:table:0:10:2

.. START:table:0:10:3

.. csv-table:: Table 11. Pollux X2 pin assignments by serial interface mode
   :header: "X2 pin", "RS-232", "RS-485 full duplex", "RS-485 half duplex"
   :align: center
   :class: align-center

   "3", "RXD", "RX+", "Not data pair"
   "4", "RTS", "TX+", "D+"
   "5", "TXD", "TX−", "D−"
   "6", "CTS", "RX−", "Not data pair"
   "9", "GND", "GND", "GND"

.. END:table:0:10:3

Source: manual Tables 42, 44; PBA-C-17 sheet 13. X2 header numbers are not DE-9 cable pin numbers. Confirm cable mapping; verify termination and bias at the bus ends and vendor A/B nomenclature.

.. START:warning:0:10:5

.. warning::

   Do not connect X2 directly to a TTL UART, MCU pin or logic analyzer not rated for that interface. Power off before altering JP3/JP4.

.. END:warning:0:10:5

NXP PRACTICAL

.. START:section:0:11
Other external interfaces: CAN and USB
======================================

.. END:section:0:11

.. START:image:0:11:0

.. figure:: _images/figure_10.png
   :width: 100%
   :align: center

   Figure 10. CAN FD connectors X3/X4 (manual, Fig. 20).

.. END:image:0:11:0

|

.. START:table:0:11:1

.. csv-table:: Table 12. Pollux CAN FD1 connector pin classifications
   :header: "X3 pin (CAN FD1)", "Signal", "Classification"
   :align: center
   :class: align-center

   "1–2", "N.C.", "Not connected"
   "3", "CAN1_L", "Differential CAN bus"
   "4", "CAN1_H", "Differential CAN bus"
   "5", "GND", "Ground"
   "8", "VCC_5V_CAN1", "5 V supply output"

.. END:table:0:11:1

Source: L-1009e.A3 Table 46. Use a CAN transceiver-compatible node and bus termination; do not connect CAN_H/L to GPIO. X4 is a different CAN channel: verify its matching schematic rather than extrapolating.

.. START:image:0:11:3

.. figure:: _images/figure_11.png
   :width: 100%
   :align: center

   Figure 11. USB debug connector X1 (manual, Fig. 23).

.. END:image:0:11:3

|

The Pollux USB debug port is connected to CP2105, carrying UART1 (main debug) and UART4 (M7). X1 pins 1/2/3/5 are VBUS, D−, D+, GND; these are USB electrical signals, not raw UART TX/RX. Use a USB cable. Manual specifies 115200 8N1, no flow control for debug.

TI PRACTICAL

.. START:section:0:12
AM62x: connector mapping is platform-specific
=============================================

.. END:section:0:12

.. START:main_content:0:12
The AM62x module PCM-071 (1573.2) and carrier PBA-C-24 (1576.4) use X1 and X53. The expansion connector is X17, not Pollux X6. The following subset is taken from the supplied TI drawings, not the NXP pin table.

.. END:main_content:0:12

.. START:image:0:12:0

.. figure:: _images/figure_12.png
   :width: 100%
   :align: center

   Figure 12. AM62x carrier X17 expansion header, sheet 20 (PBA-C-24 rev. 006).

.. END:image:0:12:0

|

.. START:table:0:12:1

.. csv-table:: Table 13. AM62x X17 expansion connector signal mapping
   :header: "Function", "SoM X1 / carrier X53", "X17 pin"
   :align: center
   :class: align-center

   "UART1_TXD (MCASP0_ACLKR alt.)", "C30", "14"
   "UART1_RXD (MCASP0_AFSR alt.)", "D32", "20"
   "I2C0_SCL / SDA", "C35 / C34", "41 / 43"
   "SPI0_CS0 / CLK", "C40 / D40", "34 / 38"
   "SPI0_D0 / D1", "D41 / D42", "40 / 42"
   "GPMC0_BE1n / GPIO0_36", "C18", "18"
   "Ground", "Ground", "19 or 44"

.. END:table:0:12:1

Sources: PCM-071 sheet 2, PBA-C-24 sheets 2/20. D0/D1 directions depend on the SPI mode and configuration. I²C0 may serve onboard devices including the PMIC (PCM-071 sheet 3); do not alter or probe indiscriminately.

TI PRACTICAL

.. START:section:0:13
AM62x: identify pad-bank voltage
================================

.. END:section:0:13

.. START:image:0:13:0

.. figure:: _images/figure_13.png
   :width: 100%
   :align: center

   Figure 13. AM62x SoM power domains and jumper-selectable rails (PCM-071 sheet 4).

.. END:image:0:13:0

|

The drawing shows separate VDDSHV groups connected to SoC_DVDD1V8 or SoC_DVDD3V3 through assembly links, and distinct SDIO, MCU and CAN/UART domains. A rail selection in the schematic is not evidence of the installed configuration.

Practical checks before connecting X17
--------------------------------------

.. START:list:0:13:3

.. LIST_META: {"type": "auto", "head": "", "items": ["Identify the selected processor pad and alternate function in the exact AM62x datasheet or SysConfig.", "Find its associated I/O supply group in the processor documentation, then locate that group on SoM sheet 4.", "Check actual link population, assembly BOM and supply voltage. Review any carrier-side level shifter or buffer.", "Verify thresholds, absolute maximum ratings and power-off behavior on both endpoints. Record the result before wiring."]}

1. Identify the selected processor pad and alternate function in the exact AM62x datasheet or SysConfig.
2. Find its associated I/O supply group in the processor documentation, then locate that group on SoM sheet 4.
3. Check actual link population, assembly BOM and supply voltage. Review any carrier-side level shifter or buffer.
4. Verify thresholds, absolute maximum ratings and power-off behavior on both endpoints. Record the result before wiring.

.. END:list:0:13:3

.. START:warning:0:13:4

.. warning::

   The supplied AM62x schematics do not establish actual assembled rail selections or all connector signal voltage ratings. No X17 logic-level wiring is approved by this guide. Obtain the matching hardware manual, datasheet and BOM or verify the populated board with qualified personnel.

.. END:warning:0:13:4

TI PRACTICAL

.. START:section:0:14
AM62x: USB debug interface
==========================

.. END:section:0:14

.. START:image:0:14:0

.. figure:: _images/figure_14.png
   :width: 100%
   :align: center

   Figure 14. PCM-071 sheet 2: UART0 RX/TX at X1 D37/D38.

.. END:image:0:14:0

|

.. START:image:0:14:1

.. figure:: _images/figure_15.png
   :width: 100%
   :align: center

   Figure 15. PBA-C-24 sheet 2: matching X53 D37/D38.

.. END:image:0:14:1

|

.. START:image:0:14:2

.. figure:: _images/figure_16.png
   :width: 100%
   :align: center

   Figure 16. PBA-C-24 sheet 8: FTDI USB debug circuit and X49.

.. END:image:0:14:2

|

The UART0 signals are routed to the USB debug bridge via the carrier circuit. X49 is a USB connector, not a logic-level UART header. Use a USB cable and identify the enumerated host serial device. Confirm terminal settings from the AM62x BSP documentation. The USB bridge supply does not prove that arbitrary AM62x pads use 3.3 V.

PRACTICAL CHECKLIST

.. START:section:0:15
Verify compatibility before connecting
======================================

.. END:section:0:15

.. START:main_content:0:15
A safe connection is approved only after the physical pinout, configured function, electrical limits and power sequencing have been checked. The following is a general engineering review method, not a measured result for the supplied boards.

.. END:main_content:0:15

.. START:table:0:15:0

.. csv-table:: Table 14. Electrical compatibility decisions before wiring
   :header: "Example connection", "Decision before wiring"
   :align: center
   :class: align-center

   "3.3 V UART adapter to X6 UART3", "Candidate: check VIH/VIL, VOH/VOL, common ground and power-off behavior."
   "5 V push-pull TX to a 3.3 V RX", "Do not connect directly unless the input is explicitly 5 V tolerant; use a suitable translator."
   "1.8 V I²C sensor to 3.3 V bus", "Use compatible bidirectional open-drain translation or a verified shared voltage domain."
   "RS-485 to X2 in RS-485 mode", "Check pair polarity, termination, bias and common-mode range."
   "CAN device to X3", "Use matching CAN physical layer and appropriate bus termination."
   "Unknown AM62x X17 logic level", "Stop; confirm pad bank, BOM and hardware specifications."

.. END:table:0:15:0

Bench verification sequence
---------------------------

.. START:list:0:15:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Disconnect external power; inspect connector orientation, jumper settings and cable pin mapping. Use ESD precautions.", "With power off and rails discharged, check continuity only where appropriate; never use resistance/continuity mode on a powered board.", "With approved power and a suitable meter referenced to board ground, measure designated supply/test points. Avoid probing fine-pitch SoM contacts or shorting adjacent pins.", "If needed, use a correctly rated high-impedance scope probe to observe logic levels and edges. A DMM average on a toggling pin is not a valid logic-high measurement.", "Record measured voltages, assembly revision and test conditions. Connect external hardware only after compatibility has been established."]}

1. Disconnect external power; inspect connector orientation, jumper settings and cable pin mapping. Use ESD precautions.
2. With power off and rails discharged, check continuity only where appropriate; never use resistance/continuity mode on a powered board.
3. With approved power and a suitable meter referenced to board ground, measure designated supply/test points. Avoid probing fine-pitch SoM contacts or shorting adjacent pins.
4. If needed, use a correctly rated high-impedance scope probe to observe logic levels and edges. A DMM average on a toggling pin is not a valid logic-high measurement.
5. Record measured voltages, assembly revision and test conditions. Connect external hardware only after compatibility has been established.

.. END:list:0:15:2

.. START:warning:0:15:3

.. warning::

   Never use a meter or scope beyond its rating. Grounded scope clips can short a floating node; follow lab procedures and use appropriate differential probes where needed.

.. END:warning:0:15:3

BSP INTEGRATION

.. START:section:0:16
Relate connector mapping to Linux BSP
=====================================

.. END:section:0:16

.. START:main_content:0:16
A correct physical pin mapping is a prerequisite for BSP work, but it does not enable a peripheral by itself. The selected kernel device tree must configure the intended controller, pinctrl, clocks, resets, regulators and any board-specific device nodes. Verify against the active BSP release.

.. END:main_content:0:16

Read-only inspection on the target
----------------------------------

.. START:code:0:16:1

.. code-block:: bash

   $ tr -d '\0' </proc/device-tree/model

.. END:code:0:16:1

Identify the running board model.

.. START:code:0:16:3

.. code-block:: bash

   $ ls /dev/tty*

.. END:code:0:16:3

Inspect available serial devices; numbering is BSP dependent.

.. START:code:0:16:5

.. code-block:: bash

   $ i2cdetect -l

.. END:code:0:16:5

List I²C adapters without probing bus addresses (if i2c-tools is installed).

.. START:code:0:16:7

.. code-block:: bash

   $ gpioinfo

.. END:code:0:16:7

Inspect GPIO chips, line names and consumers (if libgpiod tools are installed).

.. START:code:0:16:9

.. code-block:: bash

   $ ls /sys/kernel/debug/pinctrl

.. END:code:0:16:9

Locate pinctrl debug information if debugfs is enabled/mounted and access is authorized.

.. START:code:0:16:11

.. code-block:: bash

   $ dmesg | grep -Ei 'uart|i2c|spi|gpio|pinctrl'

.. END:code:0:16:11

Inspect driver and pinctrl messages; may require elevated read access.

BSP source review
-----------------

In the matching kernel source, search the board DTS/DTSI and its included pinctrl groups for the selected controller or pad. Check the selected alternate function and electrical flags, then confirm the peripheral node references the correct pinctrl group. Do not infer a tty index or GPIO global number from a connector pin.

.. START:note:0:16:14

.. note::

   Commands above are inspection examples only. No pinmux writes, GPIO toggles or bus transactions were performed. Changes to an active BSP belong in the controlled build/deployment workflow.

.. END:note:0:16:14

REVIEW

.. START:section:0:17
Pin mapping record and troubleshooting
======================================

.. END:section:0:17

Example record: Pollux X6 UART3 TX
----------------------------------

.. START:table:0:17:1

.. csv-table:: Table 15. Connector mapping verification record
   :header: "Field", "Example / evidence"
   :align: center
   :class: align-center

   "Board revisions", "PCM-070 1549.3 / PBA-C-17 1552.2"
   "External connector", "X6 pin 5; confirm pin 1 orientation"
   "Module / mating pin", "X1 A5 / X36 A5"
   "Signal and direction", "X_UART3_TXD; output when UART3 selected"
   "Nominal level", "3.3 V at X6 (manual Table 58)"
   "Circuit / link", "J47; confirm actual assembly"
   "Source", "Manual; SoM sheet 2; carrier sheets 3, 19"
   "Electrical compatibility", "Not yet checked against a specific external adapter"
   "Linux pinctrl / runtime", "Not tested; verify active BSP and tty mapping"
   "Approval / measured voltage", "Pending actual hardware verification"

.. END:table:0:17:1

Troubleshooting
---------------

.. START:table:0:17:3

.. csv-table:: Table 16. Hardware interface troubleshooting checks
   :header: "Symptom", "Check first"
   :align: center
   :class: align-center

   "No UART data", "TX/RX crossing, ground, voltage, jumper, baud, pinmux and console ownership."
   "I²C device absent", "SDA/SCL mapping, pull-ups, rail, address conflicts and bus selection."
   "GPIO cannot be requested", "Existing consumer, alternate function, chip/line mapping."
   "Wrong logic voltage", "Wrong connector or domain, unpopulated link, level shifter, power sequence."
   "Board resets when connected", "Disconnect safely; check shorts, overvoltage, reset/boot pin and back-powering."

.. END:table:0:17:3

REVIEW

.. START:section:0:18
Verification checklist and references
=====================================

.. END:section:0:18

Before releasing a connector mapping
------------------------------------

.. START:list:0:18:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["Exact PCB and assembly variants identified; matched documentation used.", "Connector designator, pin 1 orientation, pin number and ground confirmed.", "SoM and carrier mating pin identified; alternate function and routing checked.", "Signal direction and nominal voltage identified; electrical thresholds and absolute maximum ratings checked.", "Power rails, pull-ups, termination, jumpers and existing hardware users checked.", "External device compatibility and power sequencing approved; measured results recorded when testing is performed.", "Linux device tree, pinctrl and driver ownership reviewed; runtime tests recorded separately."]}

- Exact PCB and assembly variants identified; matched documentation used.
- Connector designator, pin 1 orientation, pin number and ground confirmed.
- SoM and carrier mating pin identified; alternate function and routing checked.
- Signal direction and nominal voltage identified; electrical thresholds and absolute maximum ratings checked.
- Power rails, pull-ups, termination, jumpers and existing hardware users checked.
- External device compatibility and power sequencing approved; measured results recorded when testing is performed.
- Linux device tree, pinctrl and driver ownership reviewed; runtime tests recorded separately.

.. END:list:0:18:1

Primary source documents
------------------------

.. START:list:0:18:3

.. LIST_META: {"type": "bullet", "head": "", "items": ["PHYTEC Hardware Manual – phyCORE-i.MX 8M Plus / phyBOARD-Pollux (1549.3/1552.2), L-1009e.A3. §§3.2, 5, 7.4, 11.4/11.7/11.8, 21.2/21.3, 22.1; Tables 9, 14, 15, 41, 42, 44, 46, 47, 58, 62.", "PCM-070-1549-3-002_release.pdf, sheets 2, 3, 9–10; PBA-C-17-1552-2-002_release.pdf, sheets 3, 8, 13, 14, 19, 21.", "PCM-071-1573-2-001_release.pdf, sheets 2–4, 13; PBA-C-24-1576-4-006_release.pdf, sheets 2, 8, 20.", "phyCORE-i.MX 8M Plus PL1549.3_1552.2 PinoutTable.A1.xls supplied; legacy workbook contents not independently decoded. Manual connector tables and schematic drawings used instead."]}

- PHYTEC Hardware Manual – phyCORE-i.MX 8M Plus / phyBOARD-Pollux (1549.3/1552.2), L-1009e.A3. §§3.2, 5, 7.4, 11.4/11.7/11.8, 21.2/21.3, 22.1; Tables 9, 14, 15, 41, 42, 44, 46, 47, 58, 62.
- PCM-070-1549-3-002_release.pdf, sheets 2, 3, 9–10; PBA-C-17-1552-2-002_release.pdf, sheets 3, 8, 13, 14, 19, 21.
- PCM-071-1573-2-001_release.pdf, sheets 2–4, 13; PBA-C-24-1576-4-006_release.pdf, sheets 2, 8, 20.
- phyCORE-i.MX 8M Plus PL1549.3_1552.2 PinoutTable.A1.xls supplied; legacy workbook contents not independently decoded. Manual connector tables and schematic drawings used instead.

.. END:list:0:18:3

Further references for implementation
-------------------------------------

| `PHYTEC product downloads <https://www.phytec.in/>`_
| `PHYTEC Pinmux Tool <https://pinmux.phytec.com/>`_
| `Linux device tree documentation <https://docs.kernel.org/devicetree/>`_
| Use the exact NXP/TI processor datasheet and reference manual and PHYTEC BSP release documentation for electrical limits and software configuration.

.. START:note:0:18:5

.. note::

   Publication status: internal, document-based guide. No board measurements, assembly-option confirmation, clean-room electrical validation or live BSP tests are claimed.

.. END:note:0:18:5
