.. _phytec-pinmux-tool:

==================
PHYTEC Pinmux Tool
==================

.. START:section:0:0
Purpose and scope
=================

.. END:section:0:0

.. START:main_content:0:0
The PHYTEC Pinmuxing Tool helps engineers plan signal assignments at the System on Module (SoM) boundary. It shows which peripheral signals can be mapped to module pins and helps identify incompatible selections. This guide uses real screenshots from a Linux workstation and teaches both the SoM-only workflow and the workflow with a predefined carrier-board configuration.

.. END:main_content:0:0

.. START:image:0:0:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Initial tool page at `PHYTEC Pinmux Tool <https://pinmux.phytec.com/>`_ before selecting a SoM.

.. END:image:0:0:0

|

Before starting
---------------

Open `PHYTEC Pinmux Tool <https://pinmux.phytec.com/>`_ in a supported web browser. No separate desktop installer is needed for the illustrated browser workflow. Identify the SoM product number, PCB revision and carrier board (if applicable). Keep the corresponding hardware manual, pinout table, schematic and Linux BSP sources available.

Scope  The tool plans pin assignments; it does not program a physical board, enable a Linux driver or prove that a selected signal is electrically safe. The output shown in this guide is CSV, not a ready-to-build Linux device tree.

Learning path
-------------

Start by selecting the SoM and understanding the workspace. Next, explore carrier-board pin mapping, conflict resolution, saving selections and CSV export. Continue with the SoM-only design and physical pinout, then review hardware/BSP integration, troubleshooting and references.

.. START:section:0:1
Select the correct SoM
======================

.. END:section:0:1

.. START:main_content:0:1
Use the Select SOM dropdown. Search visually through the list or scroll to find the exact module name and product number. The list includes multiple processor families; it is not a list of every possible PHYTEC product.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Examples of the available SoM dropdown list (three views; scroll for more entries).

.. END:image:0:1:0

|

.. START:table:0:1:1

.. csv-table:: Table 1. SoM selection for the two practical workflows
   :header: "Worked example", "Selection in the tool", "Purpose"
   :align: center
   :class: align-center

   "A", "phyCORE-i.MX8M Plus (PCM-070)", "Inspect a predefined carrier-board configuration."
   "B", "phyCORE-i.MX6UL (PCL-063)", "Build a module-only pin assignment from the baseline."

.. END:table:0:1:1

.. START:important:0:1:2

.. important::

   PCM-070 and PCL-063 use different pin identifiers. Do not copy assignments between the two examples. Even similar SoM names may refer to different packages, variants or assembly revisions.

.. END:important:0:1:2

.. START:section:0:2
Workflow A – Select SoM and carrier board
=========================================

.. END:section:0:2

.. START:list:0:2:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Select phyCORE-i.MX8M Plus (PCM-070) from Select SOM.", "Open Select Carrier Board and choose phyCORE-i.MX8MPlus_CB, as shown.", "Wait for the interface list and connector view to populate. Compare the selected module and carrier option with your intended hardware."]}

1. Select phyCORE-i.MX8M Plus (PCM-070) from Select SOM.
2. Open Select Carrier Board and choose phyCORE-i.MX8MPlus_CB, as shown.
3. Wait for the interface list and connector view to populate. Compare the selected module and carrier option with your intended hardware.

.. END:list:0:2:0

.. START:image:0:2:1

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Carrier selection dropdown for PCM-070; None is also visible.

.. END:image:0:2:1

|

.. START:image:0:2:2

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. Workspace after carrier selection; predefined interfaces and connector assignments are visible.

.. END:image:0:2:2

|

.. START:note:0:2:3

.. note::

   A carrier selection loads the tool’s board-related mapping. It does not establish the PCB revision or guarantee the selected option matches a custom carrier. Preserve existing assignments before making changes.

.. END:note:0:2:3

.. START:section:0:3
Understand the workspace
========================

.. END:section:0:3

.. START:main_content:0:3
The left pane lists interface categories. The middle pane shows the selected interface instances and signal checkboxes. The right pane displays the module pinout. The top fields identify the selected SoM and carrier board.

.. END:main_content:0:3

.. START:table:0:3:0

.. csv-table:: Table 2. Pinmux tool workspace controls
   :header: "Control", "How to use it"
   :align: center
   :class: align-center

   "Interface Selection", "Expand and select UART, I2C, ECSPI, GPIO or another available category."
   "Count (e.g. UART 4 of 4)", "Number of added interface instances versus the total shown for that module. It is not a count of physical ports on a carrier."
   "+ ADD / - REMOVE", "Add another interface instance or remove the displayed instance; inspect existing assignments first."
   "Interface dropdown", "Choose the required controller instance, such as UART1 or UART3."
   "Pin dropdown / checkbox", "Select a supported module pin and enable or disable an individual signal. A fixed mapping may have no dropdown."
   "Interface color", "Identifies the interface in the pinout view; match the selected color and signal label."
   "Connector Pinout / Physical Pinout", "Logical connector listing and physical module layout respectively. Use +, -, Reset to control the display."
   "Save/Load Selection", "Save the current selection and choose an existing file to load. Tool Changelog and Tool Tutorial provide supporting information."

.. END:table:0:3:0

Read a mapping correctly
------------------------

A row such as A2:UART1_RX associates a module connector pin identifier (A2) with the chosen signal (UART1_RX). It is not the processor BGA ball coordinate or a Linux GPIO number. In the CSV, the separate Signal Pad Name and Signal Pad Number columns identify the processor-side information.

Colors represent interface categories and assignments in the current selection. A colored pin is not necessarily free; an unchecked signal is not necessarily electrically available. Fixed pins, grounds and power-related signals must be treated as hardware constraints.

.. START:tip:0:3:2

.. tip::

   The connector view may show only part of the pin list at the current zoom or scroll position. Use the scroll bars and zoom controls; verify the full connector identifier against the pinout table.

.. END:tip:0:3:2

.. START:section:0:4
Workflow A – Inspect UART pin assignments
=========================================

.. END:section:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Click UART under Interface Selection. The selected carrier configuration displays UART (4 out of 4 added).", "Inspect UART1 through UART4 in the middle pane. Read each RX, TX, CTS_B and RTS_B row and its checkbox.", "For a simple two-wire UART signal plan, retain the required RX and TX; do not enable flow-control signals unless the design uses them. Preserve any existing board use."]}

1. Click UART under Interface Selection. The selected carrier configuration displays UART (4 out of 4 added).
2. Inspect UART1 through UART4 in the middle pane. Read each RX, TX, CTS_B and RTS_B row and its checkbox.
3. For a simple two-wire UART signal plan, retain the required RX and TX; do not enable flow-control signals unless the design uses them. Preserve any existing board use.

.. END:list:0:4:0

.. START:image:0:4:1

.. figure:: _images/figure_05.png
   :width: 100%
   :align: center

   Figure 5. UART interface instances and matching connector labels in the carrier configuration.

.. END:image:0:4:1

|

.. START:table:0:4:2

.. csv-table:: Table 3. UART instances and module connector assignments
   :header: "Instance", "RX pin", "TX pin", "Flow-control selection shown"
   :align: center
   :class: align-center

   "UART1", "A2", "A3", "CTS_B and RTS_B unchecked"
   "UART2", "B2", "B3", "CTS_B and RTS_B unchecked"
   "UART3", "A4", "A5", "CTS_B B49, RTS_B B46 checked"
   "UART4", "B4", "B5", "CTS_B B33, RTS_B B31 unchecked"

.. END:table:0:4:2

.. START:warning:0:4:3

.. warning::

   These are tool selections for PCM-070 with the shown carrier option, not verified external connector pins. Check actual voltage, direction and board routing; UART logic-level signals are not directly RS-232 signals.

.. END:warning:0:4:3

.. START:section:0:5
Workflow A – Alternate pins and collision handling
==================================================

.. END:section:0:5

.. START:list:0:5:0

.. LIST_META: {"type": "auto", "head": "", "items": ["In the UART3 section, open the pin dropdown next to UART3_RX. The screenshot shows A4, B29 and B59 as candidates.", "Keep the current A4 unless another assignment is justified by the schematic. An alternate pin may already serve another peripheral.", "To demonstrate the warning in a practice configuration, attempt to enable UART4_CTS_B on B33. Read the Illegal Action dialog before choosing a response."]}

1. In the UART3 section, open the pin dropdown next to UART3_RX. The screenshot shows A4, B29 and B59 as candidates.
2. Keep the current A4 unless another assignment is justified by the schematic. An alternate pin may already serve another peripheral.
3. To demonstrate the warning in a practice configuration, attempt to enable UART4_CTS_B on B33. Read the Illegal Action dialog before choosing a response.

.. END:list:0:5:0

.. START:image:0:5:1

.. figure:: _images/figure_06.png
   :width: 100%
   :align: center

   Figure 6. UART3_RX alternate pin dropdown showing A4, B29 and B59.

.. END:image:0:5:1

|

.. START:image:0:5:2

.. figure:: _images/figure_07.png
   :width: 100%
   :align: center

   Figure 7. Illegal Action dialog: UART4_CTS_B collides with ECSPI2_MISO at B33.

.. END:image:0:5:2

|

Click No to keep the existing ECSPI2_MISO assignment. Yes requests replacement of the conflicting signal; this can remove an existing SPI function. For production work, change the route or signal requirements only after verifying hardware and BSP ownership.

.. START:section:0:6
Workflow A – I2C and ECSPI mapping
==================================

.. END:section:0:6

.. START:list:0:6:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Select I2C in the interface list. Inspect I2C2, I2C3 and I2C4 instances and the checked signals.", "For I2C2, the screenshot shows SCL at B13 and SDA at B14, both enabled. Open the SCL dropdown to inspect B13, B28 and B58.", "Keep SCL and SDA as a valid pair; confirm the bus wiring, pull-ups and voltage domain from the schematic before changing either signal."]}

1. Select I2C in the interface list. Inspect I2C2, I2C3 and I2C4 instances and the checked signals.
2. For I2C2, the screenshot shows SCL at B13 and SDA at B14, both enabled. Open the SCL dropdown to inspect B13, B28 and B58.
3. Keep SCL and SDA as a valid pair; confirm the bus wiring, pull-ups and voltage domain from the schematic before changing either signal.

.. END:list:0:6:0

.. START:image:0:6:1

.. figure:: _images/figure_08.png
   :width: 100%
   :align: center

   Figure 8. I2C2 selection and alternate SCL pins; I2C3 and I2C4 signals are unchecked in this view.

.. END:image:0:6:1

|

Read ECSPI assignments from the connector view
----------------------------------------------

.. START:table:0:6:3

.. csv-table:: Table 4. ECSPI module pin assignments
   :header: "Interface", "SS0", "MOSI", "MISO", "SCLK"
   :align: center
   :class: align-center

   "ECSPI1", "B26", "B27", "B28", "B29"
   "ECSPI2", "B31", "B32", "B33", "B34"

.. END:table:0:6:3

These ECSPI assignments appear in the carrier connector view and exported CSV. To inspect or add SPI, select ECSPI in Interface Selection, choose the required instance, and review the four signal rows. A separate ECSPI edit screenshot is not supplied; the displayed connector and CSV mappings are the evidence for this example.

.. START:section:0:7
Workflow A – GPIO selection and board warnings
==============================================

.. END:section:0:7

.. START:list:0:7:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Click GPIO and inspect the existing instances. Choose the relevant bank from the Interface dropdown.", "Use individual checkboxes rather than enabling every GPIO in a bank. Read the pin identifier and all footnotes before enabling a signal.", "If the tool displays Illegal Action, identify both functions and the shared pin. Preserve an existing required function by selecting No."]}

1. Click GPIO and inspect the existing instances. Choose the relevant bank from the Interface dropdown.
2. Use individual checkboxes rather than enabling every GPIO in a bank. Read the pin identifier and all footnotes before enabling a signal.
3. If the tool displays Illegal Action, identify both functions and the shared pin. Preserve an existing required function by selecting No.

.. END:list:0:7:0

.. START:image:0:7:1

.. figure:: _images/figure_09.png
   :width: 100%
   :align: center

   Figure 9. GPIO1_IO16 conflicts with ENET_QOS_MDC at A32; the tool offers replacement.

.. END:image:0:7:1

|

In this example, replacing ENET_QOS_MDC could interfere with Ethernet PHY management. Keep the Ethernet function if it is required; choose a different GPIO after checking the schematic.

Hardware warning  The GPIO list includes starred notes for pins such as C12 and D17 connected to the power circuit. Do not repurpose these pins based solely on a selectable checkbox. Confirm the power circuitry and board assembly.

.. START:section:0:8
Workflow A – Save and inspect the CSV output
============================================

.. END:section:0:8

.. START:list:0:8:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Expand Save/Load Selection. Enter a descriptive name, e.g. 8mp-with-carrier, and click SAVE.", "Open the downloaded CSV in LibreOffice Calc or a text editor. The screenshot shows 8mp-with-carrier_pinmux.csv.", "Keep a baseline export and a separate modified export; record the SoM, carrier selection, revision and tool version."]}

1. Expand Save/Load Selection. Enter a descriptive name, e.g. 8mp-with-carrier, and click SAVE.
2. Open the downloaded CSV in LibreOffice Calc or a text editor. The screenshot shows 8mp-with-carrier_pinmux.csv.
3. Keep a baseline export and a separate modified export; record the SoM, carrier selection, revision and tool version.

.. END:list:0:8:0

.. START:image:0:8:1

.. figure:: _images/figure_10.png
   :width: 100%
   :align: center

   Figure 10. Save/Load Selection with the name 8mp-with-carrier entered.

.. END:image:0:8:1

|

.. START:image:0:8:2

.. figure:: _images/figure_11.png
   :width: 100%
   :align: center

   Figure 11. Exported CSV displayed in LibreOffice Calc; five columns are visible.

.. END:image:0:8:2

|

.. START:section:0:9
Understand CSV columns and load a saved selection
=================================================

.. END:section:0:9

.. START:table:0:9:0

.. csv-table:: Table 5. Exported CSV field definitions
   :header: "CSV field", "Meaning"
   :align: center
   :class: align-center

   "Pin", "Module pin identifier; example B28."
   "Signal Pad Name", "Processor pad name; example ECSPI1_MISO."
   "Signal Pad Number", "Processor package coordinate; example AD20."
   "Signal Name", "Selected mux function; example ECSPI1_MISO."
   "Fixed Pin or Not", "Fixed-pin indication; N is shown for the example rows. Verify fixed signals and hardware notes independently."

.. END:table:0:9:0

Example rows read from the real CSV screenshot
----------------------------------------------

.. START:table:0:9:2

.. csv-table:: Table 6. Example pin assignments from the CSV export
   :header: "Pin", "Signal Pad Name", "Pad number", "Signal Name", "Fixed"
   :align: center
   :class: align-center

   "B28", "ECSPI1_MISO", "AD20", "ECSPI1_MISO", "N"
   "B27", "ECSPI1_MOSI", "AC20", "ECSPI1_MOSI", "N"
   "B29", "ECSPI1_SCLK", "AF20", "ECSPI1_SCLK", "N"
   "B26", "ECSPI1_SS0", "AE20", "ECSPI1_SS0", "N"
   "B33", "ECSPI2_MISO", "AH20", "ECSPI2_MISO", "N"
   "A32", "ENET_MDC", "AH28", "ENET_QOS_MDC", "N"
   "D14", "GPIO1_IO00", "A7", "GPIO1_IO00", "N"

.. END:table:0:9:2

Load an existing selection
--------------------------

.. START:list:0:9:4

.. LIST_META: {"type": "auto", "head": "", "items": ["Select the correct SoM and carrier option first. Expand Save/Load Selection.", "Use LOAD / Choose File and browse to the tool-compatible selection file. The captured interface shows the file chooser; a successful reload was not captured.", "After loading, compare interface counts, pin assignments and conflict warnings with your saved reference. Do not assume a CSV from another SoM is compatible."]}

1. Select the correct SoM and carrier option first. Expand Save/Load Selection.
2. Use LOAD / Choose File and browse to the tool-compatible selection file. The captured interface shows the file chooser; a successful reload was not captured.
3. After loading, compare interface counts, pin assignments and conflict warnings with your saved reference. Do not assume a CSV from another SoM is compatible.

.. END:list:0:9:4

BSP note  The CSV is a planning and review artifact, not a Linux DTS/DTSI. It does not provide all mux-register values, electrical pad settings, input-select details or peripheral status properties required for the BSP.

.. START:section:0:10
Workflow B – Select a SoM without a carrier
===========================================

.. END:section:0:10

.. START:list:0:10:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Start with a new selection and choose phyCORE-i.MX6UL (PCL-063).", "Leave Select Carrier Board at Select a CB (no carrier selected). Inspect the baseline and fixed/ground/power entries.", "Click UART in Interface Selection. UART (0 out of 8 added) appears in the middle pane. Click + ADD to create an interface instance."]}

1. Start with a new selection and choose phyCORE-i.MX6UL (PCL-063).
2. Leave Select Carrier Board at Select a CB (no carrier selected). Inspect the baseline and fixed/ground/power entries.
3. Click UART in Interface Selection. UART (0 out of 8 added) appears in the middle pane. Click + ADD to create an interface instance.

.. END:list:0:10:0

.. START:image:0:10:1

.. figure:: _images/figure_12.png
   :width: 100%
   :align: center

   Figure 12. SoM-only baseline: PCL-063 selected and no carrier-board option chosen.

.. END:image:0:10:1

|

.. START:image:0:10:2

.. figure:: _images/figure_13.png
   :width: 100%
   :align: center

   Figure 13. UART category before adding the first instance.

.. END:image:0:10:2

|

.. START:note:0:10:3

.. note::

   SoM-only mode is useful for planning a custom carrier; fixed/on-module connections still exist even without a carrier selected.

.. END:note:0:10:3

.. START:section:0:11
Workflow B – Add UART and select alternate pins
===============================================

.. END:section:0:11

.. START:list:0:11:0

.. LIST_META: {"type": "auto", "head": "", "items": ["After clicking + ADD, choose UART1 from the Interface dropdown. The screen now shows UART (1 out of 8 added).", "Inspect the four signal rows. The example has CTS_B at 106, RTS_B at 108, RX_DATA at 78 and TX_DATA at 107.", "Open the UART1_RX_DATA dropdown: the captured options are 78 and 105. Keep pin 78 for the demonstration and check its label in Connector Pinout."]}

1. After clicking + ADD, choose UART1 from the Interface dropdown. The screen now shows UART (1 out of 8 added).
2. Inspect the four signal rows. The example has CTS_B at 106, RTS_B at 108, RX_DATA at 78 and TX_DATA at 107.
3. Open the UART1_RX_DATA dropdown: the captured options are 78 and 105. Keep pin 78 for the demonstration and check its label in Connector Pinout.

.. END:list:0:11:0

.. START:image:0:11:1

.. figure:: _images/figure_14.png
   :width: 100%
   :align: center

   Figure 14. UART1 instance added in SoM-only mode; pin 78 is highlighted in the connector view.

.. END:image:0:11:1

|

.. START:image:0:11:2

.. figure:: _images/figure_15.png
   :width: 100%
   :align: center

   Figure 15. UART1_RX_DATA pin dropdown with alternate module pin 105.

.. END:image:0:11:2

|

.. START:warning:0:11:3

.. warning::

   Pin 78 is an alternate-function example, not the default board UART route. Verify the PCL-063 hardware manual and processor mux options. For two-wire UART, only the required RX/TX signals should be selected.

.. END:warning:0:11:3

.. START:section:0:12
Workflow B – Add I2C and inspect a collision
============================================

.. END:section:0:12

.. START:list:0:12:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Select I2C, click + ADD and choose I2C1. The screenshot shows SCL at 4 and SDA at 5.", "Review both checked signal rows and their connector labels. The SDA dropdown includes 5, 78 and 61; pin 78 is already used by UART1_RX_DATA in this design.", "Do not choose an occupied pin if the earlier function must remain. Confirm external pull-ups and voltage from hardware documentation."]}

1. Select I2C, click + ADD and choose I2C1. The screenshot shows SCL at 4 and SDA at 5.
2. Review both checked signal rows and their connector labels. The SDA dropdown includes 5, 78 and 61; pin 78 is already used by UART1_RX_DATA in this design.
3. Do not choose an occupied pin if the earlier function must remain. Confirm external pull-ups and voltage from hardware documentation.

.. END:list:0:12:0

.. START:image:0:12:1

.. figure:: _images/figure_16.png
   :width: 100%
   :align: center

   Figure 16. I2C1 on pins 4/5; alternate SDA candidate 78 overlaps the selected UART signal.

.. END:image:0:12:1

|

The interface count and map update as new instances are added. A pin that supports I2C and UART is not usable for both functions simultaneously. A different interface instance or a different valid mapping may be needed.

Understand the I2C signals
--------------------------

.. START:table:0:12:4

.. csv-table:: Table 7. I²C signal assignments in the SoM-only example
   :header: "Signal", "Example module pin", "What it does"
   :align: center
   :class: align-center

   "I2C1_SCL", "4", "Clock line; verify pull-up and bus voltage."
   "I2C1_SDA", "5", "Bidirectional data line; verify pull-up and bus voltage."
   "Alternate SDA", "78", "Shares the pad currently assigned to UART1_RX_DATA; not suitable if UART1 must retain this route."

.. END:table:0:12:4

.. START:note:0:12:5

.. note::

   The tool assigns signals to pins. The Linux I2C controller, bus speed, device address and external device node must be configured separately in the BSP.

.. END:note:0:12:5

.. START:section:0:13
Workflow B – Add GPIO without replacing existing signals
========================================================

.. END:section:0:13

.. START:list:0:13:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Select GPIO and use + ADD / Interface selection to request GPIO1. The error dialog lists collisions with already selected UART and I2C signals.", "The dialog asks whether to add the listed interface without conflicting signals. Yes adds the non-conflicting subset; No cancels that request.", "After adding, inspect the GPIO1 checkboxes. The conflicting signals remain unchecked in the captured result while existing UART and I2C selections remain visible."]}

1. Select GPIO and use + ADD / Interface selection to request GPIO1. The error dialog lists collisions with already selected UART and I2C signals.
2. The dialog asks whether to add the listed interface without conflicting signals. Yes adds the non-conflicting subset; No cancels that request.
3. After adding, inspect the GPIO1 checkboxes. The conflicting signals remain unchecked in the captured result while existing UART and I2C selections remain visible.

.. END:list:0:13:0

.. START:image:0:13:1

.. figure:: _images/figure_17.png
   :width: 100%
   :align: center

   Figure 17. Multi-signal collision dialog when requesting GPIO1.

.. END:image:0:13:1

|

.. START:image:0:13:2

.. figure:: _images/figure_18.png
   :width: 100%
   :align: center

   Figure 18. GPIO1 added with conflicting signals excluded; UART1_RX_DATA remains at pin 78.

.. END:image:0:13:2

|

Collision list shown in the dialog
----------------------------------

.. START:table:0:13:4

.. csv-table:: Table 8. GPIO resource collisions and existing assignments
   :header: "Requested GPIO", "Existing signal", "Module pin"
   :align: center
   :class: align-center

   "GPIO1_IO0", "I2C2_SCL", "97"
   "GPIO1_IO3", "UART1_RX_DATA", "78"
   "GPIO1_IO16", "UART1_TX_DATA", "107"
   "GPIO1_IO18", "UART1_CTS_B", "106"
   "GPIO1_IO19", "UART1_RTS_B", "108"

.. END:table:0:13:4

.. START:section:0:14
Workflow B – Resolve individual conflicts and inspect physical layout
=====================================================================

.. END:section:0:14

.. START:main_content:0:14
Trying to enable GPIO1_IO18 individually produces an Illegal Action dialog: it conflicts with UART1_CTS_B at pin 106. Unlike the add-without-conflicts dialog, Yes here requests replacement of the conflicting signal. Choose No when UART1 CTS must be retained.

.. END:main_content:0:14

.. START:image:0:14:0

.. figure:: _images/figure_19.png
   :width: 100%
   :align: center

   Figure 19. Individual GPIO conflict: GPIO1_IO18 versus UART1_CTS_B at pin 106.

.. END:image:0:14:0

|

Click Physical Pinout to view the selected SoM’s perimeter layout. Use +, -, Reset to adjust the display. Save the module-only selection separately; the example name is 6ul-som.

.. START:image:0:14:2

.. figure:: _images/figure_20.png
   :width: 100%
   :align: center

   Figure 20. Physical Pinout tab and Save/Load Selection for the module-only design.

.. END:image:0:14:2

|

.. START:warning:0:14:3

.. warning::

   Pins 60 and 61 have notes indicating on-SoM I2C use. Do not repurpose these for GPIO without confirming on-module circuits, even if the tool allows selection.

.. END:warning:0:14:3

.. START:section:0:15
Cross-reference the hardware and Linux BSP
==========================================

.. END:section:0:15

.. START:main_content:0:15
Before using any planned pin assignment, trace it through the processor, SoM and carrier. The pinmux tool is one input to the review, not a substitute for the official hardware sources.

.. END:main_content:0:15

.. START:table:0:15:0

.. csv-table:: Table 9. Hardware and BSP pin mapping verification
   :header: "Check", "Where to look", "What to record"
   :align: center
   :class: align-center

   "Processor pad / mux", "CSV and NXP reference manual or pin-function header", "Pad name, package coordinate, alternate function and mux mode."
   "SoM pin", "Matching PHYTEC hardware manual and pinout table", "Connector reference, pin ID, signal name, voltage domain and restrictions."
   "Carrier routing", "Carrier schematic and assembly options", "Connector/component reference, net name, level shifter or transceiver."
   "Linux configuration", "Active PHYTEC board DTS/DTSI and kernel bindings", "pinctrl group, pad control, peripheral node and status."
   "Verification", "Build logs and actual board checks", "DTB deployed, pin ownership, peripheral probe and functional test."

.. END:table:0:15:0

Worked cross-reference: PCL-063 pin 78
--------------------------------------

The SoM-only screenshot assigns UART1_RX_DATA to pin 78 and the collision dialog identifies GPIO1_IO3 on the same pin. PHYTEC’s PCL-063 hardware documentation identifies connector X1 and the GPIO1_3 pad at pin 78 (phyCORE-i.MX6UL/ULL hardware manual). This supports the need to check the alternate mux function rather than treating the pin as permanently UART. Confirm the exact processor and hardware revision before implementation.

Use the CSV to locate BSP pinctrl definitions
---------------------------------------------

For NXP i.MX, search the active kernel tree for the relevant pad/function macro in the SoC pin-function header and the board’s DTS/DTSI. The pinctrl group typically contains fsl,pins entries; the exact macro and pad-control value depend on the SoC and circuit. For TI platforms use the corresponding TI pinctrl binding, not NXP macros.

.. START:code:0:15:3

.. code-block:: bash

   $ grep -R -n "UART1_RX" arch/arm/boot/dts arch/arm64/boot/dts 2>/dev/null | head -30

.. END:code:0:15:3

Run the example from the kernel source root; narrow the search to the actual platform subdirectory when known. Inspect the active device tree, avoid duplicate pin ownership, and build and deploy the correct DTB using the BSP release procedure. Verify on hardware. Detailed DTS editing and driver enablement are covered separately in the BSP series.

.. START:section:0:16
Troubleshooting, verification and references
============================================

.. END:section:0:16

.. START:table:0:16:0

.. csv-table:: Table 10. PHYTEC Pinmux Tool troubleshooting
   :header: "Problem", "Recommended action"
   :align: center
   :class: align-center

   "Tool does not open", "Check URL, connectivity and browser/site access; use the Tool Tutorial when accessible."
   "SoM or carrier not listed", "Confirm exact product number and supported tool data. Use the correct hardware documents; do not select a similar module as a substitute."
   "Interface cannot be added", "Check instance count, selected controller, existing assignments and collision dialog."
   "Illegal Action dialog", "Read both signals and the shared pin. Choose No to preserve an existing function, or review requirements before replacing."
   "CSV not downloaded or loaded", "Check browser download location/permissions and file format. Confirm module and carrier context; compare the reloaded mapping."
   "Tool mapping differs from hardware", "Verify board revision, schematic, pinout, assembly and BSP version. Resolve differences before deployment."

.. END:table:0:16:0

Completion checklist
--------------------

.. START:list:0:16:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["Correct SoM and carrier context selected", "Required signals and alternate functions inspected", "Fixed pins, voltage and notes reviewed", "Conflicts resolved without losing required functions", "Selection saved and CSV reviewed", "Hardware manual, schematic and BSP cross-checked", "Build and target verification performed, if deploying changes"]}

- Correct SoM and carrier context selected
- Required signals and alternate functions inspected
- Fixed pins, voltage and notes reviewed
- Conflicts resolved without losing required functions
- Selection saved and CSV reviewed
- Hardware manual, schematic and BSP cross-checked
- Build and target verification performed, if deploying changes

.. END:list:0:16:2

References
----------

.. START:list:0:16:4

.. LIST_META: {"type": "auto", "head": "", "items": ["PHYTEC Pinmuxing Tool v1.13: `PHYTEC Pinmux Tool <https://pinmux.phytec.com/>`_ (Tool Tutorial link in the interface).", "PHYTEC phyCORE-i.MX 8M Plus / phyBOARD-Pollux hardware manual (L-1009e.A4): `Pollux hardware manual <https://www.phytec.de/cdocuments/?doc=fJZfQw>`_", "PHYTEC phyCORE-i.MX6UL/ULL hardware manual: `i.MX6UL/ULL hardware manual <https://www.phytec.de/cdocuments/?doc=cgDMHg>`_", "`PHYTEC product pages <https://www.phytec.com/product/phycore-imx8m-plus/>`_ and `phyCORE-i.MX6UL <https://www.phytec.com/product/phycore-imx6ul/>`_", "`PHYTEC BSP documentation <https://docs.phytec.com/latest/>`_", "Practical screenshots: user-provided phytec-tool.zip, captured 26 Nov 2026. Schedule 2 plan: Document 03."]}

1. PHYTEC Pinmuxing Tool v1.13: `PHYTEC Pinmux Tool <https://pinmux.phytec.com/>`_ (Tool Tutorial link in the interface).
2. PHYTEC phyCORE-i.MX 8M Plus / phyBOARD-Pollux hardware manual (L-1009e.A4): `Pollux hardware manual <https://www.phytec.de/cdocuments/?doc=fJZfQw>`_
3. PHYTEC phyCORE-i.MX6UL/ULL hardware manual: `i.MX6UL/ULL hardware manual <https://www.phytec.de/cdocuments/?doc=cgDMHg>`_
4. `PHYTEC product pages <https://www.phytec.com/product/phycore-imx8m-plus/>`_ and `phyCORE-i.MX6UL <https://www.phytec.com/product/phycore-imx6ul/>`_
5. `PHYTEC BSP documentation <https://docs.phytec.com/latest/>`_
6. Practical screenshots: user-provided phytec-tool.zip, captured 26 Nov 2026. Schedule 2 plan: Document 03.

.. END:list:0:16:4

Verification status  All practical illustrations are genuine supplied screenshots. The live tool returned HTTP 403 during independent access. The CSV was evidenced by its screenshot; raw exported files and a successful reload were not supplied. Hardware routing, electrical settings and Linux runtime operation have not been independently tested.
