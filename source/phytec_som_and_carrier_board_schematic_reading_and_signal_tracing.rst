.. _phytec-som-and-carrier-board-schematic-reading-and-signal-tracing:

=================================================================
PHYTEC SoM and Carrier Board Schematic Reading and Signal Tracing
=================================================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:list:0:0:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Read schematic title blocks, sheet references, net labels and component symbols.", "Trace a processor pad through the SoM connector and carrier-board circuit to an external connector or onboard device.", "Recognize voltage domains, alternate functions, reset, power and interface conversion when reviewing a Linux BSP.", "Record exact sheet, component and pin references so another engineer can reproduce the trace."]}

- Read schematic title blocks, sheet references, net labels and component symbols.
- Trace a processor pad through the SoM connector and carrier-board circuit to an external connector or onboard device.
- Recognize voltage domains, alternate functions, reset, power and interface conversion when reviewing a Linux BSP.
- Record exact sheet, component and pin references so another engineer can reproduce the trace.

.. END:list:0:0:0

Reference hardware
------------------

.. START:table:0:0:2

.. csv-table:: Table 1. Reference SoM and carrier schematic revisions
   :header: "Platform", "SoM schematic", "Carrier-board schematic"
   :align: center
   :class: align-center

   "NXP i.MX 8M Plus", "PCM-070 / 1549.3 / rev. 002 (12 sheets)", "PBA-C-17 / 1552.2 / rev. 002 (21 sheets)"
   "TI AM62x", "PCM-071 / 1573.2 / rev. 001 (14 sheets)", "PBA-C-24 / 1576.4 / rev. 006 (21 sheets)"

.. END:table:0:0:2

Guide roadmap
-------------

Start with schematic conventions and a repeatable tracing method; then follow UART, I²C, SPI, GPIO and Ethernet on Pollux, followed by a separate AM62x debug UART example. Finish with Linux BSP review and troubleshooting.

FOUNDATIONS

.. START:section:0:1
Understand the schematic before tracing
=======================================

.. END:section:0:1

.. START:main_content:0:1
A schematic represents electrical connectivity, not the physical PCB layout. Two wires with the same net label may connect electrically even when drawn on separate sheets. The title block identifies the PCB number, revision, date and sheet number; these identifiers are critical when selecting references.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Pollux overview sheet: circuit index and default I²C address table (PBA-C-17, sheet 2).

.. END:image:0:1:0

|

How to navigate the PDF
-----------------------

.. START:list:0:1:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Open the original schematic PDF in a PDF viewer; use Ctrl+F to find a net label or component reference.", "Read the title block and overview. Pollux sheet 3 is the SoM connector; sheet 13 is RS-232/RS-485; sheet 19 is expansion; sheet 21 is miscellaneous.", "Use the sheet number and grid reference printed beside the net. For example, 13-B2 directs the reader to sheet 13, row B, column 2.", "Zoom in to follow wires, junction dots and pin numbers. Search the complete net label; a partial match can return unrelated nets.", "FOUNDATIONS"]}

1. Open the original schematic PDF in a PDF viewer; use Ctrl+F to find a net label or component reference.
2. Read the title block and overview. Pollux sheet 3 is the SoM connector; sheet 13 is RS-232/RS-485; sheet 19 is expansion; sheet 21 is miscellaneous.
3. Use the sheet number and grid reference printed beside the net. For example, 13-B2 directs the reader to sheet 13, row B, column 2.
4. Zoom in to follow wires, junction dots and pin numbers. Search the complete net label; a partial match can return unrelated nets.
5. FOUNDATIONS

.. END:list:0:1:2

.. START:section:0:2
Symbols, names and reference designators
========================================

.. END:section:0:2

.. START:table:0:2:0

.. csv-table:: Table 2. Schematic symbols and reference designators
   :header: "Notation", "Meaning / how to use it"
   :align: center
   :class: align-center

   "U2, U16", "Integrated circuit; read device part number and individual pin names."
   "R, C, L", "Resistor, capacitor, inductor/ferrite bead; check value and placement."
   "D, Q", "Diode/LED and transistor; check polarity or control terminal."
   "X, J, JP, TP", "Connector, jumper/link or test point, according to the specific drawing; do not assume a universal naming scheme."
   "GND / VCC / VDD", "Ground and power nets; same nominal voltage does not necessarily mean same net."
   "Dot at intersection", "Electrical junction; crossing lines without a junction usually are not joined."
   "Black square / net label", "Signal termination/reference on these drawings; follow same net elsewhere."
   "n, _B, #", "Often active-low notation; confirm in datasheet and drawing."
   "nm", "Not mounted; the part shown may be absent in the assembled board."
   "B2 vs AF6", "B2 is a connector coordinate in the example; AF6 is a processor BGA ball. They are not interchangeable."

.. END:table:0:2:0

Read a net name in context
--------------------------

The prefix X_ commonly identifies a signal routed to a module connector in these drawings. A slash-separated name such as X_SD1_CLK/GPIO2_IO00 shows alternate or board-specific naming. It does not mean the SD clock and GPIO functions can be enabled simultaneously.

.. START:warning:0:2:2

.. warning::

   A symbol with a part number does not establish that the component is populated. Check the BOM option, jumpers, PCB revision and hardware manual.

.. END:warning:0:2:2

Marking convention used in this guide
-------------------------------------

Teal and amber outlines identify selected net labels in genuine schematic crops; they are added for navigation, not electrical changes. All sheet numbers refer to the original PDF sheets.

FOUNDATIONS

.. START:section:0:3
A repeatable signal-tracing method
==================================

.. END:section:0:3

.. START:main_content:0:3
SoC pad → SoM net → SoM X1 → carrier mating connector → carrier net → circuit → destination

.. END:main_content:0:3

.. START:list:0:3:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Identify the hardware: SoM model, carrier-board model, PCB revisions and assembly variant.", "Choose the peripheral instance and signal (e.g., UART2_TXD, not just UART).", "Find the processor symbol and BGA ball. Record the net leaving that pad.", "Find the same net on the SoM connector sheet. Record connector reference and pin coordinate.", "Switch to the matching carrier schematic; locate the corresponding mating pin, not merely a similar label.", "Follow the carrier net through any cross-page references, series components, jumpers or level converters.", "Record the final external connector pin or onboard IC pin, supply and any control/reset dependency.", "Compare the trace with the hardware manual and pinout data; review Linux device tree only after hardware mapping is understood."]}

1. Identify the hardware: SoM model, carrier-board model, PCB revisions and assembly variant.
2. Choose the peripheral instance and signal (e.g., UART2_TXD, not just UART).
3. Find the processor symbol and BGA ball. Record the net leaving that pad.
4. Find the same net on the SoM connector sheet. Record connector reference and pin coordinate.
5. Switch to the matching carrier schematic; locate the corresponding mating pin, not merely a similar label.
6. Follow the carrier net through any cross-page references, series components, jumpers or level converters.
7. Record the final external connector pin or onboard IC pin, supply and any control/reset dependency.
8. Compare the trace with the hardware manual and pinout data; review Linux device tree only after hardware mapping is understood.

.. END:list:0:3:0

Which document answers which question?
--------------------------------------

.. START:table:0:3:2

.. csv-table:: Table 3. Hardware and BSP reference documents and their uses
   :header: "Source", "Use"
   :align: center
   :class: align-center

   "SoM schematic", "SoC ball, local net, SoM connector and onboard devices"
   "Carrier schematic", "Mating connector, board nets, intermediate components, final endpoint"
   "Hardware manual", "Board use, pin assignment tables, supported modes and design considerations"
   "Pinout spreadsheet", "Cross-reference of pad, connector, mux and board mapping, when readable"
   "BSP source", "Actual pinctrl, peripheral node, supplies, clocks, resets and runtime configuration"

.. END:table:0:3:2

.. START:important:0:3:3

.. important::

   For Pollux, the plugged PCM-070 connector is X1 on the SoM and X36 on the carrier. For AM62x, the PCM-071 SoM connector is X1 and the carrier connector is X53. A connector named X1 on one drawing may be unrelated to X1 on another.

.. END:important:0:3:3

NXP PRACTICAL EXAMPLE 01

.. START:section:0:4
UART2: identify the processor pads
==================================

.. END:section:0:4

.. START:main_content:0:4
Goal: locate the UART2 TX and RX signals and identify the SoM connector pins before moving to the carrier board. Open PCM-070 sheet 9 (Ethernet / Audio / UART / I2C / SPI / GPIO). Search X_UART2_TXD and X_UART2_RXD.

.. END:main_content:0:4

.. START:image:0:4:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. U2 processor IO block, UART2 signals at balls AF6 and AH4 (PCM-070, sheet 9).

.. END:image:0:4:0

|

.. START:image:0:4:1

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. X1 connector, UART2 signals on B2 and B3 (PCM-070, sheet 2).

.. END:image:0:4:1

|

.. START:table:0:4:2

.. csv-table:: Table 4. Pollux UART2 processor-to-SoM pin mapping
   :header: "Signal", "U2 ball", "SoM net", "X1 pin"
   :align: center
   :class: align-center

   "RX", "AF6", "X_UART2_RXD", "B2"
   "TX", "AH4", "X_UART2_TXD", "B3"

.. END:table:0:4:2

The hardware manual Table 9 independently confirms B2 as receive and B3 as transmit in the VDD_IO domain (1.8 V / 3.3 V depending on configuration). Direction is from the processor perspective.

NXP PRACTICAL EXAMPLE 01

.. START:section:0:5
UART2: follow the carrier-board route
=====================================

.. END:section:0:5

.. START:main_content:0:5
Open PBA-C-17 sheet 3. Search X_UART2_RXD or X_UART2_TXD on X36. Both B2/B3 map to sheet 13-B2. Then open sheet 13, RS-232 / RS-485.

.. END:main_content:0:5

.. START:image:0:5:0

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. X36 mating connector: B2/B3 and cross-reference 13-B2 (PBA-C-17, sheet 3).

.. END:image:0:5:0

|

.. START:image:0:5:1

.. figure:: _images/figure_05.png
   :width: 100%
   :align: center

   Figure 5. RS-232/RS-485 circuit: U2 SP330EEY and connector X2, including jumpers and protection components (PBA-C-17, sheet 13).

.. END:image:0:5:1

|

What changes at the transceiver?
--------------------------------

The UART controller uses logic-level TX/RX. U2 converts these into the selected physical serial interface. JP3/JP4 select RS-232, RS-485 half-duplex or RS-485 full-duplex. The carrier board also includes mode/direction control, filtering and protection, so the external connector does not carry raw processor UART voltage levels.

NXP PRACTICAL EXAMPLE 01

.. START:section:0:6
UART2: record the final endpoints
=================================

.. END:section:0:6

.. START:image:0:6:0

.. figure:: _images/figure_06.png
   :width: 100%
   :align: center

   Figure 6. Logic-side signals entering U2, including T1IN/DI and R2OUT/RO (PBA-C-17, sheet 13).

.. END:image:0:6:0

|

.. START:image:0:6:1

.. figure:: _images/figure_07.png
   :width: 100%
   :align: center

   Figure 7. Line-side circuitry and X2 connector (PBA-C-17, sheet 13).

.. END:image:0:6:1

|

.. START:table:0:6:2

.. csv-table:: Table 5. Pollux UART2 signal path in RS-232 mode
   :header: "Signal path", "RS-232 mode endpoint"
   :align: center
   :class: align-center

   "U2 SoC AH4 → X1 B3 → X36 B3 → transceiver U2 T1IN/DI (pin 20)", "X2 pin 5, TXD"
   "X2 pin 3, RXD → transceiver U2 R2IN/A (pin 18) → R2OUT/RO (pin 9) → X36 B2 → X1 B2", "SoC U2 AF6, UART2_RXD"
   "GND", "X2 pin 9"

.. END:table:0:6:2

Sources: PCM-070 sheets 2/9; PBA-C-17 sheets 3/13; manual (Tables 42, 44). X2 header numbering differs from the DE-9 cable numbering.

.. START:warning:0:6:4

.. warning::

   Do not connect TTL UART equipment directly to the RS-232/RS-485 header. Check the selected mode, electrical interface and cable mapping before attaching equipment.

.. END:warning:0:6:4

NXP PRACTICAL EXAMPLE 02

.. START:section:0:7
I²C2: trace clock and data to the carrier
=========================================

.. END:section:0:7

.. START:main_content:0:7
Goal: trace the shared I²C2 bus from the processor to the mating connector. The SoM drawing separates I²C1, used for onboard communication, from I²C2, I²C3 and I²C4 exposed through X1.

.. END:main_content:0:7

.. START:image:0:7:0

.. figure:: _images/figure_08.png
   :width: 100%
   :align: center

   Figure 8. U2 I²C pad names and nets; R103/R104 shown on I²C1, not I²C2 (PCM-070, sheet 9).

.. END:image:0:7:0

|

.. START:image:0:7:1

.. figure:: _images/figure_09.png
   :width: 100%
   :align: center

   Figure 9. X1 B13/B14: I²C2 SCL and SDA (PCM-070, sheet 2).

.. END:image:0:7:1

|

.. START:image:0:7:2

.. figure:: _images/figure_10.png
   :width: 100%
   :align: center

   Figure 10. X36 B13/B14: multiple sheet references for the shared I²C2 bus (PBA-C-17, sheet 3).

.. END:image:0:7:2

|

.. START:table:0:7:3

.. csv-table:: Table 6. Pollux I²C2 processor and connector mapping
   :header: "Signal", "U2 ball", "X1 / X36", "Net"
   :align: center
   :class: align-center

   "SCL", "AH6", "B13", "X_I2C2_SCL"
   "SDA", "AE8", "B14", "X_I2C2_SDA"

.. END:table:0:7:3

Cross-check: manual Table 15. Both signals are open-drain/bidirectional; I²C uses pull-up resistors on the bus. A branch on one sheet is not a separate controller.

NXP PRACTICAL EXAMPLE 02

.. START:section:0:8
I²C2: locate an onboard EEPROM
==============================

.. END:section:0:8

.. START:main_content:0:8
On X36 sheet 3, I²C2 has several references. Follow sheet 21 to U16, the M24C02-RMC6TG EEPROM. Read the clock/data pins and the address-selection network.

.. END:main_content:0:8

.. START:image:0:8:0

.. figure:: _images/figure_11.png
   :width: 100%
   :align: center

   Figure 11. U16 EEPROM circuit, I²C2 clock/data, TP41 and address jumpers (PBA-C-17, sheet 21).

.. END:image:0:8:0

|

.. START:table:0:8:1

.. csv-table:: Table 7. I²C2 carrier EEPROM circuit references
   :header: "Item", "Observed reference"
   :align: center
   :class: align-center

   "SCL path", "X1 B13 → X36 B13 → X_I2C2_SCL → U16 pin 6"
   "SDA path", "X1 B14 → X36 B14 → X_I2C2_SDA → U16 pin 5"
   "Write protect", "U16 pin 7 (WC), TP41; optional R39"
   "Default address", "0x51 (7-bit); J30/J31/J32 select address"
   "Other branch", "X6 pin 13 SCL / pin 11 SDA; manual Table 58"

.. END:table:0:8:1

BSP interpretation
------------------

A Linux I²C controller can host several devices on the same bus. Check the EEPROM device node, compatible string, address and write-protect configuration against the existing BSP. Do not confuse the schematic address with a Linux adapter number. The manual lists other I²C2 devices at 0x28, 0x44 and 0x62.

.. START:warning:0:8:3

.. warning::

   The hardware manual confirms the default EEPROM address and the write-protect circuit. Do not write or probe arbitrary addresses on a populated bus without approval.

.. END:warning:0:8:3

NXP PRACTICAL EXAMPLE 03

.. START:section:0:9
ECSPI2: trace four signals to the expansion connector
=====================================================

.. END:section:0:9

.. START:main_content:0:9
Locate ECSPI2 in the U2 IO block. SPI uses clock, controller-to-device data, device-to-controller data and chip select. These signals run to the module connector without needing an external SPI peripheral on the SoM.

.. END:main_content:0:9

.. START:image:0:9:0

.. figure:: _images/figure_12.png
   :width: 100%
   :align: center

   Figure 12. ECSPI2 processor balls and nets (PCM-070, sheet 9).

.. END:image:0:9:0

|

.. START:image:0:9:1

.. figure:: _images/figure_13.png
   :width: 100%
   :align: center

   Figure 13. X1 B31–B34 (PCM-070, sheet 2).

.. END:image:0:9:1

|

.. START:image:0:9:2

.. figure:: _images/figure_14.png
   :width: 100%
   :align: center

   Figure 14. X36 B31–B34 with sheet 19 references (PBA-C-17, sheet 3).

.. END:image:0:9:2

|

.. START:table:0:9:3

.. csv-table:: Table 8. Pollux ECSPI2 signal path to expansion connector X6
   :header: "Signal", "U2 ball", "X1 / X36", "X6 pin"
   :align: center
   :class: align-center

   "SS0", "AJ22", "B31", "49"
   "MOSI", "AJ21", "B32", "45"
   "MISO", "AH20", "B33", "47"
   "SCLK", "AH21", "B34", "43"

.. END:table:0:9:3

Cross-check the SoM coordinates against manual Table 14; final X6 mapping is from PBA-C-17 sheet 19. See the ECSPI2 expansion connector drawing in the following signal-tracing example.

NXP PRACTICAL EXAMPLES 03–04

.. START:section:0:10
Expansion connector: SPI, I²C and GPIO alternatives
===================================================

.. END:section:0:10

.. START:image:0:10:0

.. figure:: _images/figure_15.png
   :width: 100%
   :align: center

   Figure 15. X6 expansion connector and net labels: ECSPI2, I²C2 and SD1/GPIO aliases (PBA-C-17, sheet 19).

.. END:image:0:10:0

|

How to read the two-column connector
------------------------------------

The left and right sides use different pin numbers. For example, X_ECSPI2_SCLK enters X6 pin 43 and X_ECSPI2_SS0 enters pin 49. The printed pin coordinate at X36 is not the external X6 pin number. Read the connector symbol, not the visual row count.

The same schematic sheet includes GPIO alternatives X_SD1_CMD/GPIO2_IO01 and X_SD1_CLK/GPIO2_IO00. The physical wiring is fixed; Linux pinmux decides which supported function is selected. Table 58 of the hardware manual provides the companion connector table.

.. START:warning:0:10:2

.. warning::

   X6 carries mixed power, ground and signal pins. A connection made to the wrong row can damage hardware. Verify the physical orientation in Document 05 and hardware manual before attaching anything.

.. END:warning:0:10:2

NXP PRACTICAL EXAMPLE 04

.. START:section:0:11
GPIO: trace a pad with alternate functions
==========================================

.. END:section:0:11

.. START:main_content:0:11
Example: GPIO2_IO00 / GPIO2_IO01 use SD1_CLK / SD1_CMD pads. Search the pad names on PCM-070 sheet 10, then follow the SoM connector on sheet 2 and carrier connector on sheet 3.

.. END:main_content:0:11

.. START:image:0:11:0

.. figure:: _images/figure_16.png
   :width: 100%
   :align: center

   Figure 16. U2 SD1_CLK and SD1_CMD pad connections (PCM-070, sheet 10).

.. END:image:0:11:0

|

.. START:image:0:11:1

.. figure:: _images/figure_17.png
   :width: 100%
   :align: center

   Figure 17. X1 SD1 signals on B48 and B50 (PCM-070, sheet 2).

.. END:image:0:11:1

|

.. START:image:0:11:2

.. figure:: _images/figure_18.png
   :width: 100%
   :align: center

   Figure 18. X36 SD1/GPIO aliases (PBA-C-17, sheet 3).

.. END:image:0:11:2

|

.. START:table:0:11:3

.. csv-table:: Table 9. SD1 pad alternate functions and carrier endpoints
   :header: "Pad / ball", "SoM X1 & carrier X36", "Final carrier endpoint"
   :align: center
   :class: align-center

   "SD1_CLK / W28", "B50", "X6 pin 27, GPIO2_IO00 alternate"
   "SD1_CMD / W29", "B48", "X6 pin 25, GPIO2_IO01 alternate"

.. END:table:0:11:3

Manual Table 58 lists both as 3.3 V signals at X6. This mapping alone does not establish that Linux currently selects GPIO mode or that the pads are available.

.. START:warning:0:11:5

.. warning::

   Do not repurpose pins used by an active storage interface. Check pinctrl ownership, boot requirements and existing board functions first.

.. END:warning:0:11:5

NXP PRACTICAL EXAMPLE 05

.. START:section:0:12
Ethernet0: trace MAC to external PHY
====================================

.. END:section:0:12

.. START:main_content:0:12
Ethernet differs from UART: RGMII is a digital MAC-to-PHY interface, not the cable-side Ethernet signal. Follow one transmit-data net as a representative trace.

.. END:main_content:0:12

.. START:image:0:12:0

.. figure:: _images/figure_19.png
   :width: 100%
   :align: center

   Figure 19. U2 Ethernet block, including X_ENET_RGMII_TD0, MDIO and MDC (PCM-070, sheet 9).

.. END:image:0:12:0

|

.. START:image:0:12:1

.. figure:: _images/figure_20.png
   :width: 100%
   :align: center

   Figure 20. X1 RGMII signal mapping on row A (PCM-070, sheet 2).

.. END:image:0:12:1

|

.. START:image:0:12:2

.. figure:: _images/figure_21.png
   :width: 100%
   :align: center

   Figure 21. X36 carrier mating pins and sheet 11 references (PBA-C-17, sheet 3).

.. END:image:0:12:2

|

X_ENET_RGMII_TD0 passes via series resistor R74 (0 Ω) in the SoM to X1 A17, mates with X36 A17, and continues to sheet 11. The manual identifies ENET0 as the RGMII interface (section 11.6.4).

NXP PRACTICAL EXAMPLE 05

.. START:section:0:13
Ethernet0: identify PHY and RJ45
================================

.. END:section:0:13

.. START:image:0:13:0

.. figure:: _images/figure_22.png
   :width: 100%
   :align: center

   Figure 22. Carrier Ethernet0: U17 DP83867IRRGZ PHY, cable-side differential pairs and X9 RJ45 (PBA-C-17, sheet 11).

.. END:image:0:13:0

|

.. START:table:0:13:1

.. csv-table:: Table 10. Pollux Ethernet0 signal tracing references
   :header: "Stage", "Reference"
   :align: center
   :class: align-center

   "MAC / SoM net", "U2 ENET_TD0 → R74 → X_ENET_RGMII_TD0"
   "Module / carrier", "X1 A17 → X36 A17"
   "PHY input", "U17 TX_D0, pin 28"
   "Cable-side interface", "U17 TD pairs ETH0_A/B/C/D to X9 RJ45; not one-to-one RGMII data wires"
   "Management", "X_ENET_MDC and X_ENET_MDIO; PHY reset and reference clock shown separately"

.. END:table:0:13:1

BSP interpretation
------------------

Review the MAC node, RGMII pinctrl, MDIO PHY node, PHY address, interface mode, reset and timing configuration. The carrier drawing shows a PHY address strap note of 1; do not assume a DTS configuration without checking the BSP. The PHY requires separate supplies and a reference clock, so a correct pinmux alone is not sufficient for link operation.

TI PRACTICAL EXAMPLE 06

.. START:section:0:14
AM62x: trace the debug UART0 from SoM to carrier
================================================

.. END:section:0:14

.. START:main_content:0:14
Use the TI schematic set independently of Pollux. On PCM-071 sheet 13, locate UART0_RXD and UART0_TXD in the AM62x U6 processor symbol. Then locate the same nets at X1 on sheet 2.

.. END:main_content:0:14

.. START:image:0:14:0

.. figure:: _images/figure_23.png
   :width: 100%
   :align: center

   Figure 23. AM62x UART0 pads and nets (PCM-071, sheet 13).

.. END:image:0:14:0

|

.. START:image:0:14:1

.. figure:: _images/figure_24.png
   :width: 100%
   :align: center

   Figure 24. X1 D37/D38, UART0 RXD and TXD (PCM-071, sheet 2).

.. END:image:0:14:1

|

.. START:image:0:14:2

.. figure:: _images/figure_25.png
   :width: 100%
   :align: center

   Figure 25. X53 matching connector nets D37/D38 (PBA-C-24, sheet 2).

.. END:image:0:14:2

|

.. START:table:0:14:3

.. csv-table:: Table 11. AM62x UART0 processor and connector mapping
   :header: "Signal", "U6 ball", "X1 / X53", "Net"
   :align: center
   :class: align-center

   "RX", "D14", "D37", "X_UART0_RXD"
   "TX", "E14", "D38", "X_UART0_TXD"

.. END:table:0:14:3

.. START:important:0:14:4

.. important::

   The AM62x board is PCB 1576.4, revision 006, with module PCB 1573.2, revision 001. Do not use the Pollux connector or pin numbers on this board.

.. END:important:0:14:4

TI PRACTICAL EXAMPLE 06

.. START:section:0:15
AM62x: follow the USB debug circuit
===================================

.. END:section:0:15

.. START:main_content:0:15
Search X_UART0_TXD in PBA-C-24 sheet 8, USB Debug. The processor serial signals pass through buffers U15/U14 to the FTDI bridge U90 (FT2232H). The bridge connects via USB to X49, labelled Debug UART. A separate debug header X42 is also shown.

.. END:main_content:0:15

.. START:image:0:15:0

.. figure:: _images/figure_26.png
   :width: 100%
   :align: center

   Figure 26. USB debug circuit with U90, X49 and UART buffers (PBA-C-24, sheet 8).

.. END:image:0:15:0

|

.. START:image:0:15:1

.. figure:: _images/figure_27.png
   :width: 100%
   :align: center

   Figure 27. UART0 signal buffer detail; TX and RX directions relative to the SoC (PBA-C-24, sheet 8).

.. END:image:0:15:1

|

U6 UART0 ↔ X1 D37/D38 ↔ X53 D37/D38 ↔ U15/U14 ↔ U90 ↔ X49 USB

BSP relevance: identify the correct main UART controller and pinctrl, then inspect bootloader and kernel console configuration. The host USB device is a USB-to-serial bridge; the target Linux serial device name depends on the BSP. The schematic alone does not prove a particular console device or baud rate.

BSP REVIEW

.. START:section:0:16
Relate a verified signal trace to Linux BSP
===========================================

.. END:section:0:16

.. START:main_content:0:16
Use the hardware trace to identify the correct controller and board-level dependencies. Device-tree files are software descriptions of the hardware; they cannot change physical routing or populated components.

.. END:main_content:0:16

.. START:table:0:16:0

.. csv-table:: Table 12. Hardware trace and corresponding Linux BSP configuration
   :header: "Hardware fact", "BSP item to inspect"
   :align: center
   :class: align-center

   "SoC pad / selected peripheral", "pinctrl group, mux mode and electrical pad settings"
   "Peripheral instance", "Controller node, status, clocks and resets"
   "I²C EEPROM", "Device node, compatible, reg address and write-protect configuration"
   "RS-485 transceiver", "Direction control and supported serial-driver RS-485 properties"
   "External PHY", "MAC/MDIO nodes, PHY address, phy-mode, reset and supplies"
   "GPIO signal", "GPIO controller, line offset, polarity and pinctrl consumer"

.. END:table:0:16:0

Read-only Linux checks (examples)
---------------------------------

From the kernel source tree, locate board DTS and included DTSI files. These commands are generic inspection examples; adapt paths to the actual BSP checkout.

.. START:code:0:16:2

.. code-block:: bash

   $ find arch/arm64/boot/dts -iname "*phytec*" -o -iname "*pollux*"

.. END:code:0:16:2

.. START:code:0:16:3

.. code-block:: bash

   $ grep -R -n "uart2\|ecspi2\|i2c2" arch/arm64/boot/dts/freescale/

.. END:code:0:16:3

.. START:code:0:16:4

.. code-block:: bash

   $ dmesg | grep -Ei "serial|i2c|spi|ethernet|phy"

.. END:code:0:16:4

.. START:code:0:16:5

.. code-block:: bash

   $ ls /sys/class/tty /sys/bus/i2c/devices /sys/class/net

.. END:code:0:16:5

.. START:note:0:16:6

.. note::

   These commands were not run on the uploaded hardware. Before changing a DTS, locate the active DTB, compare the board revision, preserve existing pin users and follow the BSP release build/deploy instructions.

.. END:note:0:16:6

BSP REVIEW

.. START:section:0:17
Troubleshooting and verification checklist
==========================================

.. END:section:0:17

.. START:table:0:17:0

.. csv-table:: Table 13. Signal-tracing troubleshooting checks
   :header: "Symptom", "What to inspect"
   :align: center
   :class: align-center

   "Signal cannot be found", "Search exact label, alternate names and processor pad; check matching PDF revision."
   "Same connector number appears twice", "Check which board and sheet; reference designators are local to the schematic."
   "Net label changes on carrier", "Match connector coordinates and follow the carrier-side alias."
   "Peripheral works in tool but not board", "Verify pad routing, connector availability, nm parts and jumpers."
   "UART no data", "Check TX/RX direction, transceiver mode, reset, pinctrl and console configuration."
   "I²C device absent", "Check pull-ups, supply, address, device population and Linux adapter mapping."
   "Ethernet no link", "Check PHY power, reset, reference clock, straps and MAC/PHY configuration."

.. END:table:0:17:0

Before declaring a trace complete
---------------------------------

.. START:list:0:17:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["Correct SoM and carrier revision recorded; processor ball and net label identified.", "Both mating connector references and coordinates matched; intermediate components identified.", "Final endpoint and signal direction recorded; alternate functions, power, reset and assembly options checked.", "Hardware manual and relevant schematic references cited; current Linux device tree compared.", "Hardware test performed separately before claiming functional validation."]}

- Correct SoM and carrier revision recorded; processor ball and net label identified.
- Both mating connector references and coordinates matched; intermediate components identified.
- Final endpoint and signal direction recorded; alternate functions, power, reset and assembly options checked.
- Hardware manual and relevant schematic references cited; current Linux device tree compared.
- Hardware test performed separately before claiming functional validation.

.. END:list:0:17:2

Reusable tracing record
-----------------------

.. START:table:0:17:4

.. csv-table:: Table 14. Reusable signal-tracing record
   :header: "Field", "Record"
   :align: center
   :class: align-center

   "Board / revision / assembly", ""
   "Peripheral / direction / SoC ball", ""
   "SoM net and X1 pin / sheet", ""
   "Carrier connector / net / sheet", ""
   "Intermediate component and endpoint", ""
   "BSP source / verification status", ""

.. END:table:0:17:4

REFERENCE

.. START:section:0:18
References and scope of verification
====================================

.. END:section:0:18

.. START:main_content:0:18
The following user-supplied source documents are the basis of the worked examples. Schematic sheet references in figure captions use the original drawing numbering.

.. END:main_content:0:18

.. START:table:0:18:0

.. csv-table:: Table 15. Source documents and relevant schematic sheets or topics
   :header: "Reference", "Relevant sheets / topics"
   :align: center
   :class: align-center

   "PCM-070-1549-3-002_release.pdf", "Sheets 2, 9, 10: SoM connector, IO and SD1."
   "PBA-C-17-1552-2-002_release.pdf", "Sheets 2, 3, 11, 13, 19, 21: overview, mating connector, Ethernet0, serial, expansion and EEPROM."
   "Hardware Manual L-1009e.A3 (1549.3/1552.2)", "UART, SPI, I²C, Ethernet, expansion connector pinout and EEPROM references."
   "PCM-071-1573-2-001_release.pdf", "Sheets 2 and 13: AM62x SoM connector and UART0."
   "PBA-C-24-1576-4-006_release.pdf", "Sheets 2 and 8: carrier mating connector and USB debug."
   "phyCORE-i.MX 8M Plus PL1549.3_1552.2 PinoutTable.A1.xls", "Supplied legacy workbook; not independently decoded in this draft. Mapping cross-checked using schematic and manual tables instead."

.. END:table:0:18:0

Related documentation
---------------------

Schedule 2 Document 03 explains the PHYTEC Pinmux Tool. Document 05 will cover physical connector pin identification and voltage-level verification in more detail; Document 06 will cover carrier-board hardware interface configuration. This guide focuses on electrical signal tracing, not full board bring-up.

Verification  No live target, BOM population record or exact Linux BSP source was provided for the examples. The mappings are based on the specified schematic revisions and the Pollux hardware manual. Treat any Linux configuration guidance as a review workflow, not a tested patch.
