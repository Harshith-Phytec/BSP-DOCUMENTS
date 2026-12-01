.. START:section:0:0
Introduction
============

.. END:section:0:0

.. START:main_content:0:0
Config Tools for i.MX is NXP’s standalone graphical configuration application. Its Pins tool lets engineers explore the processor’s multiplexed pins, choose peripheral signal routes, review electrical properties, identify conflicts and generate configuration information. The DDR and other supported tools are separate capabilities; this guide concentrates on Pins for Linux BSP development.

Rather than configuring a blank processor from the beginning, this guide starts with the configuration published by PHYTEC. A MEX (Microcontrollers Export Configuration) file stores tool settings so an existing pin configuration can be inspected and reused. It is not a Linux device tree, a board image or a hardware programming file.

.. END:main_content:0:0

What you will learn
-------------------

.. START:table:0:0:1

.. csv-table:: Table 1. NXP Config Tools learning workflow
   :header: "Stage", "Outcome"
   :align: center
   :class: align-center

   "Prepare", "Download the correct board-specific MEX and install the Linux desktop tool."
   "Load", "Open or import the MEX and confirm the processor and groups."
   "Explore", "Find a UART, I²C or GPIO signal; identify its pad and package position."
   "Configure", "Make a controlled routing or electrical-property change in a copy; check problems."
   "Export", "Save the editable MEX, export reports and inspect generated source."
   "Apply", "Compare the configuration with PHYTEC schematics and the Linux BSP; verify the target."

.. END:table:0:0:1

.. START:section:0:1
Download the PHYTEC configuration
=================================

.. END:section:0:1

.. START:main_content:0:1
Start from the PHYTEC product page rather than a generic NXP development kit. A SoM configuration must match the module variant and hardware revision you are using.

.. END:main_content:0:1

.. START:list:0:1:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Open `Pollux downloads <https://www.phytec.in/en/produkte/single-board-computer/phyboard-pollux/#downloads/>`_ in a browser.", "Open Downloads, find Design Files and expand Pinmuxing.", "Select the NXP Config Tool for i.MX Applications Processors link to reach the NXP download page.", "Download the MEX data and PinMux_Readme.txt. For Pollux, the displayed v13.1 data for PL1549.2 and PL1549.3 is PCM-L-070.A1.mex. Download the matching pinout and schematic. For the practical i.MX6UL example, obtain the matching MEX from the relevant PHYTEC product resources; the file shown in the supplied tool screenshots is phyCORE-iMX6UL_1468_2_v4.0.mex.", "Check the SoM revision against the download description. Read the README before selecting the tool version or loading the file."]}

1. Open `Pollux downloads <https://www.phytec.in/en/produkte/single-board-computer/phyboard-pollux/#downloads/>`_ in a browser.
2. Open Downloads, find Design Files and expand Pinmuxing.
3. Select the NXP Config Tool for i.MX Applications Processors link to reach the NXP download page.
4. Download the MEX data and PinMux_Readme.txt. For Pollux, the displayed v13.1 data for PL1549.2 and PL1549.3 is PCM-L-070.A1.mex. Download the matching pinout and schematic. For the practical i.MX6UL example, obtain the matching MEX from the relevant PHYTEC product resources; the file shown in the supplied tool screenshots is phyCORE-iMX6UL_1468_2_v4.0.mex.
5. Check the SoM revision against the download description. Read the README before selecting the tool version or loading the file.

.. END:list:0:1:0

.. START:image:0:1:1

.. figure:: _images/figure_01.png
   :width: 60%
   :align: center

   Figure 1. PHYTEC phyBOARD-Pollux download area, Design Files → Pinmuxing

.. END:image:0:1:1

|

Keep the downloaded original unchanged
--------------------------------------

.. START:code:0:1:3

.. code-block:: bash

   $ mkdir -p ~/nxp-pinmux/{original,work,export}
   $ cp ~/Downloads/phyCORE-iMX6UL_1468_2_v4.0.mex ~/nxp-pinmux/original/
   $ cp ~/nxp-pinmux/original/phyCORE-iMX6UL_1468_2_v4.0.mex \
      ~/nxp-pinmux/work/imx6ul-training.mex

.. END:code:0:1:3

.. START:important:0:1:4

.. important::

   The Pollux file is labeled v13.1; the practical i.MX6UL screenshots and current installation guide use v26.09. Check the relevant README and release notes before migrating any older MEX file. Substitute the correct filename for your platform.

.. END:important:0:1:4

.. START:section:0:2
Install and launch on Ubuntu
============================

.. END:section:0:2

.. START:main_content:0:2
The NXP installation guide Rev. 17.0 lists Ubuntu 24.04 LTS (64-bit, GNOME), at least 8 GB RAM, a 1366 × 768 display and internet access for downloading processor data. Other releases may have different host requirements. (NXP Installation Guide, IMXIUG)

.. END:main_content:0:2

Check the development host
--------------------------

.. START:code:0:2:1

.. code-block:: bash

   $ lsb_release -ds
   $ uname -m
   $ free -h
   $ df -h /opt

.. END:code:0:2:1

For the 64-bit Linux installer, the expected architecture on an ordinary Intel/AMD host is x86_64. Verify that the downloaded package matches the host.

Install the official Linux package
----------------------------------

.. START:list:0:2:4

.. LIST_META: {"type": "auto", "head": "", "items": ["Visit the NXP Config Tools for i.MX Applications Processors download page (see References). Sign in and accept applicable download terms if requested.", "Choose the Linux DEB installer for the version supported by your configuration. Download it to ~/Downloads.", "Open a terminal and identify the downloaded filename. The reference document records the 26.09 Linux self-extracting installer shown below. For other releases, substitute the exact filename."]}

1. Visit the NXP Config Tools for i.MX Applications Processors download page (see References). Sign in and accept applicable download terms if requested.
2. Choose the Linux DEB installer for the version supported by your configuration. Download it to ~/Downloads.
3. Open a terminal and identify the downloaded filename. The reference document records the 26.09 Linux self-extracting installer shown below. For other releases, substitute the exact filename.

.. END:list:0:2:4

.. START:code:0:2:5

.. code-block:: bash

   $ cd ~/Downloads
   $ ls -lh *.deb*
   $ installer=config-tools-for-imx-26.09-1_amd64.deb.bin
   $ chmod +x "./$installer"
   $ sudo "./$installer"

.. END:code:0:2:5

If the official download is a plain .deb instead, install with sudo apt install "./$installer" after setting installer to the exact .deb filename (not the .deb.bin command). Follow the installer prompts. The documented default installation is under /opt/nxp/.

Verify and launch
-----------------

.. START:code:0:2:8

.. code-block:: bash

   $ dpkg -l "config-tools-for-imx*"
   $ find /opt/nxp -type f -path "*/bin/tools" 2>/dev/null

.. END:code:0:2:8

Open Config Tools for i.MX from Ubuntu’s applications menu if a launcher is available. Otherwise use the executable path identified above, if present. For example, run the full returned path in quotes. Do not launch the GUI with sudo. At first startup keep the network available: additional processor data may be downloaded.

.. START:note:0:2:10

.. note::

   The reference document reports successful installation of v26.09 and a reboot request for USB access. Reboot if prompted, after saving your work. The actual Ubuntu release was not established by the supplied evidence.

.. END:note:0:2:10

.. START:section:0:3
Load the PHYTEC MEX file
========================

.. END:section:0:3

Method A — Open the existing configuration
------------------------------------------

For inspecting the complete vendor project, opening the downloaded working copy is usually the simplest option. The Start development wizard can open an existing configuration directly. (NXP User Guide, IMXUG)

.. START:list:0:3:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Launch Config Tools for i.MX. Choose Open an existing configuration in the startup wizard (or File → Open when the main window is already open).", "Click Browse, select the working MEX (imx6ul-training.mex in this guide), and click Finish. Allow processor data to download if prompted. The supplied screenshot shows the original filename selected.", "Read any migration or compatibility messages. If the tool cannot load it, stop and use the version recommended by PHYTEC. Do not modify the original."]}

1. Launch Config Tools for i.MX. Choose Open an existing configuration in the startup wizard (or File → Open when the main window is already open).
2. Click Browse, select the working MEX (imx6ul-training.mex in this guide), and click Finish. Allow processor data to download if prompted. The supplied screenshot shows the original filename selected.
3. Read any migration or compatibility messages. If the tool cannot load it, stop and use the version recommended by PHYTEC. Do not modify the original.

.. END:list:0:3:1

.. START:image:0:3:2

.. figure:: _images/figure_02.png
   :width: 60%
   :align: center

   Figure 2. phyCORE-iMX6UL_1468_2_v4.0.mex selected in Start development. Click Finish to open it.

.. END:image:0:3:2

|

Method B — Import configuration (main How-To workflow)
------------------------------------------------------

Use the import wizard to reuse functional groups from the PHYTEC MEX in a matching configuration. If a project is required first, use File → New, select a standalone configuration for the same i.MX processor/package/core as the MEX, and finish. Do not guess the package or select a different NXP evaluation board. Use Method A to inspect the vendor file first if needed.

.. START:warning:0:3:4

.. warning::

   Opening loads a project. Importing can merge configuration groups into the current project. For a complete vendor baseline, retain the opened working copy separately.

.. END:warning:0:3:4

Import the MEX — step by step
-----------------------------

.. START:list:0:3:6

.. LIST_META: {"type": "auto", "head": "", "items": ["From the menu, choose File → Import. Expand Config Tools for i.MX (the group may be named MCUXpresso Config Tools in some releases).", "Select Import Configuration (*.mex) and click Next.", "Click Browse and choose the downloaded working copy. Click Open. The wizard should list the available functional groups. [2; 3]"]}

1. From the menu, choose File → Import. Expand Config Tools for i.MX (the group may be named MCUXpresso Config Tools in some releases).
2. Select Import Configuration (*.mex) and click Next.
3. Click Browse and choose the downloaded working copy. Click Open. The wizard should list the available functional groups. [2; 3]

.. END:list:0:3:6

.. START:image:0:3:7

.. figure:: _images/figure_03.png
   :width: 60%
   :align: center

   Figure 3. Import wizard with Import Configuration (*.mex)

.. END:image:0:3:7

|

.. START:image:0:3:8

.. figure:: _images/figure_04.png
   :width: 60%
   :align: center

   Figure 4. Browse for the MEX and choose functional groups for import.

.. END:image:0:3:8

|

Select the groups needed for Pins. For a baseline import into an empty matching project, select all relevant vendor Pins groups. If a group name already exists, Rename preserves it under a distinct name; Overwrite replaces the existing group. Review the choice, click Finish, then File → Save. Save to the work directory under a different name.

Expected result — The imported groups appear in the functional-group selector. A successful import alone does not prove compatibility with the hardware.

.. START:section:0:4
Understand the loaded project and views
=======================================

.. END:section:0:4

Verify the configuration first
------------------------------

.. START:list:0:4:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Open Overview. Check the MEX name/path, processor, part number, core and SDK version. For the supplied practical configuration, the processor is MCIMX6G2xxx05, part MCIMX6G2CVM05, core Cortex-A7, SDK i_mx_2_0.", "Select the Pins tool using the Tools menu or tool icon. Select the relevant Functional Group from the toolbar. Check other groups before assuming a pin is unused.", "If a panel is missing, use Views to open it; use Reset views if the layout has become difficult to navigate."]}

1. Open Overview. Check the MEX name/path, processor, part number, core and SDK version. For the supplied practical configuration, the processor is MCIMX6G2xxx05, part MCIMX6G2CVM05, core Cortex-A7, SDK i_mx_2_0.
2. Select the Pins tool using the Tools menu or tool icon. Select the relevant Functional Group from the toolbar. Check other groups before assuming a pin is unused.
3. If a panel is missing, use Views to open it; use Reset views if the layout has become difficult to navigate.

.. END:list:0:4:1

.. START:image:0:4:2

.. figure:: _images/figure_05.png
   :width: 60%
   :align: center

   Figure 5. Practical Linux workspace after opening the PHYTEC i.MX6UL MEX:

.. END:image:0:4:2

|

.. START:table:0:4:3

.. csv-table:: Table 2. Workspace views and controls
   :header: "View / control", "What to use it for"
   :align: center
   :class: align-center

   "Pins", "Find a physical pad and the alternative functions it can support."
   "Peripheral Signals", "Start from an interface (UART, I²C, GPIO) and find its signals."
   "Package", "See the processor ball/pin location and highlight its mapping."
   "Routing Details / Routed Pins", "Review or modify actual routes in the selected group, including electrical properties."
   "Overview / Functional Group", "Identify active configuration, processor/core and selected group."
   "Problems / Code Preview / Registers", "Review validation issues, generated code and modeled register settings."

.. END:table:0:4:3

.. START:note:0:4:4

.. note::

   The processor package is not the carrier-board connector. A BGA ball coordinate is not an expansion-header pin number.

.. END:note:0:4:4

Inspect the loaded hardware information
---------------------------------------

.. START:image:0:4:6

.. figure:: _images/figure_06.png
   :width: 60%
   :align: center

   Figure 6. Practical Overview pane

.. END:image:0:4:6

|

Check that the processor and part number match your board documentation. The screenshot shows the BOARD_InitPins functional group and five generated files: board/imx6ul-board.dtsi, board/iomux_config.c, board/iomux_config.h, board/pin_mux.c and board/pin_mux.h. Click a generated file in Overview to inspect it in Code Preview. These filenames are observed for this configuration only.

If the startup wizard reports that no configuration is selected, click Browse and select the MEX before clicking Finish. A new blank processor configuration is not the same as opening the PHYTEC baseline.

.. START:section:0:5
Explore the existing pin mapping
================================

.. END:section:0:5

Inspect a UART interface
------------------------

.. START:list:0:5:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Select Peripheral Signals. Type UART in its filter box and expand an available UART instance. If none appears, clear filters and switch functional groups.", "Identify TX and RX. For an existing route, note the assigned pad or package position. Right-click the signal and choose Highlight to locate it in the Package and Routing Details views.", "In Routing Details, filter the same UART instance. Record the Peripheral, Signal, Routed pin/signal, direction and any board label. If flow control is routed, also inspect RTS/CTS.", "Repeat using I2C (or I²C as displayed). Look for SCL and SDA. For GPIO, find the GPIO bank and line in the tool rather than assuming a Linux global GPIO number."]}

1. Select Peripheral Signals. Type UART in its filter box and expand an available UART instance. If none appears, clear filters and switch functional groups.
2. Identify TX and RX. For an existing route, note the assigned pad or package position. Right-click the signal and choose Highlight to locate it in the Package and Routing Details views.
3. In Routing Details, filter the same UART instance. Record the Peripheral, Signal, Routed pin/signal, direction and any board label. If flow control is routed, also inspect RTS/CTS.
4. Repeat using I2C (or I²C as displayed). Look for SCL and SDA. For GPIO, find the GPIO bank and line in the tool rather than assuming a Linux global GPIO number.

.. END:list:0:5:1

.. START:image:0:5:2

.. figure:: _images/figure_07.png
   :width: 60%
   :align: center

   Figure 7. NXP Peripheral Signals view showing expandable peripherals and routing status.

.. END:image:0:5:2

|

Understand the indicators
-------------------------

.. START:table:0:5:4

.. csv-table:: Table 3. Pin routing status indicators
   :header: "Indicator", "Meaning"
   :align: center
   :class: align-center

   "Green / checked", "Configured or routed in the relevant group."
   "Red", "Error or routing conflict; inspect the tooltip."
   "Orange / warning", "Configuration warning; investigate before exporting."
   "Gray / unchecked", "Unrouted, unavailable or dedicated depending on view; consult the legend."

.. END:table:0:5:4

Record findings using the following fields: group name, peripheral, signal, processor pad, package ball, current electrical settings, SoM pin and carrier connector (verified separately).

.. START:section:0:6
Change a pin route in a training copy
=====================================

.. END:section:0:6

.. START:main_content:0:6
A routing assignment connects a peripheral signal to a supported processor pad, not a physical PCB trace. Use a training copy only.

.. END:main_content:0:6

Practice: inspect and change one route
--------------------------------------

.. START:list:0:6:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Open the training copy and choose the relevant Pins functional group. Export a baseline report or record the original route before editing.", "In Package view, select ball A12 on the supplied i.MX6UL example. The popup lists alternate functions and shows LCDIF lcdif_data_14 checked. Inspect GPIO3_IO19 as an alternative; do not change the active LCD route on a real board. Close the popup without modifying the baseline.", "To practise routing, click Add new row (+) in Routing Details. Choose Peripheral, Signal and Routed pin/signal in order. Select an available GPIO or UART route only in a disposable copy; do not deploy it without schematic verification.", "Alternatively, start from Pins or Peripheral Signals and click the applicable cell or checkbox to route/unroute. Review the newly added row in Routing Details.", "Check Problems. Undo the exercise with Edit → Undo, or delete only the newly added row. Compare with the baseline and save a separate practice copy if useful."]}

1. Open the training copy and choose the relevant Pins functional group. Export a baseline report or record the original route before editing.
2. In Package view, select ball A12 on the supplied i.MX6UL example. The popup lists alternate functions and shows LCDIF lcdif_data_14 checked. Inspect GPIO3_IO19 as an alternative; do not change the active LCD route on a real board. Close the popup without modifying the baseline.
3. To practise routing, click Add new row (+) in Routing Details. Choose Peripheral, Signal and Routed pin/signal in order. Select an available GPIO or UART route only in a disposable copy; do not deploy it without schematic verification.
4. Alternatively, start from Pins or Peripheral Signals and click the applicable cell or checkbox to route/unroute. Review the newly added row in Routing Details.
5. Check Problems. Undo the exercise with Edit → Undo, or delete only the newly added row. Compare with the baseline and save a separate practice copy if useful.

.. END:list:0:6:1

.. START:image:0:6:2

.. figure:: _images/figure_08.png
   :width: 60%
   :align: center

   Figure 8. Practical package view: pin A12 currently routed to LCDIF lcdif_data_14 (LCD_DATA14); GPIO3_IO19 and other alternatives are listed.

.. END:image:0:6:2

|

.. START:image:0:6:3

.. figure:: _images/figure_09.png
   :width: 60%
   :align: center

   Figure 9. Practical Routing Details, BOARD_InitPins: CSI signals, package ball/pad, PHYTEC X1 connector labels, power group and direction.

.. END:image:0:6:3

|

Read the actual i.MX6UL electrical settings
-------------------------------------------

.. START:image:0:6:5

.. figure:: _images/figure_10.png
   :width: 60%
   :align: center

   Figure 10. Practical Routing Details: hysteresis, pull/keeper, open-drain, speed, drive strength and slew rate.

.. END:image:0:6:5

|

Scroll horizontally in Routing Details to see the electrical columns. The supplied rows show examples such as 100 kΩ pull-down, keeper enabled, medium speed (100 MHz), 40 Ω drive strength and slow slew rate. These are displayed settings, not recommended defaults for other pads. A configured pull/keeper selection determines whether the pull resistor or keeper is actually active.

.. START:image:0:6:7

.. figure:: _images/figure_11.png
   :width: 60%
   :align: center

   Figure 11. Practical continuation of the electrical-property table; unsupported fields show n/a.

.. END:image:0:6:7

|

Use the column tooltip and the i.MX6UL reference manual to understand each setting. A power group such as NVCC_CSI (3.3 V) in the Routing Details screenshot describes the modeled pad domain; confirm the actual rail on the schematic. Do not interpret DDR-related n/a fields as faults.

Practical reading exercise: in Figure 9, locate CSI_VSYNC (ball F2) and the label phyCORE X1 pin 2. The direction is Input. CSI_MCLK (ball F5) is shown as Output, labeled phyCORE X1 pin 5. These are SoM labels, not carrier-board connector pins. Verify them against the matching pinout before wiring.

What the columns mean
---------------------

.. START:table:0:6:11

.. csv-table:: Table 4. Pin configuration column definitions
   :header: "Column", "Meaning"
   :align: center
   :class: align-center

   "Peripheral / Signal", "Controller instance and signal function (e.g., UART TX)."
   "Routed pin/signal / #", "Chosen processor pad/internal signal and package coordinate."
   "Label / Identifier", "Readable description and optional generated-code identifier."
   "Direction / electrical columns", "Signal direction and supported pad characteristics."

.. END:table:0:6:11

.. START:warning:0:6:12

.. warning::

   Do not apply an alternative pad to the real board unless schematics and BSP confirm the signal is routed there. Green in the tool is not evidence of PCB connectivity.

.. END:warning:0:6:12

.. START:section:0:7
Inspect electrical properties and resolve conflicts
===================================================

.. END:section:0:7

Review electrical settings
--------------------------

.. START:list:0:7:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Select a routed row in Routing Details. Scroll right to see the pad-property columns. Hover on the field or open the Routing Details Legend for details.", "Review the available dropdown choices. Record the original setting before making changes. If a field shows n/a, it is unsupported for that route.", "For practice, change a supported setting on a non-critical route in the copy, inspect Code Preview and Problems, then Undo. No init or italic values may mean the tool does not explicitly initialize the property. (NXP User Guide, IMXUG)"]}

1. Select a routed row in Routing Details. Scroll right to see the pad-property columns. Hover on the field or open the Routing Details Legend for details.
2. Review the available dropdown choices. Record the original setting before making changes. If a field shows n/a, it is unsupported for that route.
3. For practice, change a supported setting on a non-critical route in the copy, inspect Code Preview and Problems, then Undo. No init or italic values may mean the tool does not explicitly initialize the property. (NXP User Guide, IMXUG)

.. END:list:0:7:1

.. START:table:0:7:2

.. csv-table:: Table 5. Pad electrical properties and BSP considerations
   :header: "Property", "Meaning / Linux BSP caution"
   :align: center
   :class: align-center

   "Pull-up / pull-down", "Biases a line when undriven; check external resistors and board design."
   "Drive strength", "Controls output drive; use the SoC-specific definition."
   "Slew rate", "Controls transition speed where supported; impacts signal integrity."
   "Open drain", "Drives low or releases the line, relevant for I²C where supported. External pull-ups still matter."
   "Power group", "Modeled voltage domain, if supported. Cannot change the physical supply rail in software."

.. END:table:0:7:2

Handle errors and warnings
--------------------------

.. START:image:0:7:4

.. figure:: _images/figure_12.png
   :width: 60%
   :align: center

   Figure 12. NXP reference routing errors and warning indicators;

.. END:image:0:7:4

|

.. START:list:0:7:5

.. LIST_META: {"type": "auto", "head": "", "items": ["Open Views → Problems. Read Level, Resource and Issue; hover over red or orange cells for details.", "If a row is incomplete, choose the required signal or pad. For conflicting routes, remove an unintended route or choose a board-verified alternative. Check other initialization groups too.", "Pins → Automatic Routing may suggest a solution, but review all changes against PHYTEC hardware. For voltage warnings, verify the real rail and electrical limits; never change modeled voltages just to suppress a warning."]}

1. Open Views → Problems. Read Level, Resource and Issue; hover over red or orange cells for details.
2. If a row is incomplete, choose the required signal or pad. For conflicting routes, remove an unintended route or choose a board-verified alternative. Check other initialization groups too.
3. Pins → Automatic Routing may suggest a solution, but review all changes against PHYTEC hardware. For voltage warnings, verify the real rail and electrical limits; never change modeled voltages just to suppress a warning.

.. END:list:0:7:5

.. START:important:0:7:6

.. important::

   Zero unresolved tool errors is necessary but not sufficient for hardware correctness.

.. END:important:0:7:6

.. START:section:0:8
Save and export configuration results
=====================================

.. END:section:0:8

Save the editable project
-------------------------

.. START:list:0:8:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Use File → Save to store the current MEX in the work directory. Use File → Save Copy As to make a separately named backup. Keep the original PHYTEC MEX untouched.", "Open Code Preview. Inspect the source tabs. When supported, a Linux device-tree snippet may be present. If the preview is stale, use Pins → Refresh or the available Generate Code command.", "To export, select File → Export → Pins Tool → Export Source Files → Next. Choose an output directory outside the kernel tree, select the intended core when prompted, and click Finish."]}

1. Use File → Save to store the current MEX in the work directory. Use File → Save Copy As to make a separately named backup. Keep the original PHYTEC MEX untouched.
2. Open Code Preview. Inspect the source tabs. When supported, a Linux device-tree snippet may be present. If the preview is stale, use Pins → Refresh or the available Generate Code command.
3. To export, select File → Export → Pins Tool → Export Source Files → Next. Choose an output directory outside the kernel tree, select the intended core when prompted, and click Finish.

.. END:list:0:8:1

.. START:image:0:8:2

.. figure:: _images/figure_13.png
   :width: 60%
   :align: center

   Figure 13. NXP Export wizard: Pins Tool → Export Source Files.

.. END:image:0:8:2

|

.. START:table:0:8:3

.. csv-table:: Table 6. Exported configuration files and their uses
   :header: "Output (if supported)", "Use"
   :align: center
   :class: align-center

   "MEX", "Editable project to reopen and reproduce changes."
   "DTS/DTSI snippet", "Reference for Linux pinctrl integration; not a complete board DTS."
   "pin_mux.c / pin_mux.h", "SDK/firmware initialization; not a Linux kernel driver."
   "CSV / HTML report", "Human-readable pin-mapping review and comparison."
   "Registers export", "Review modeled values; not a live read of target registers."

.. END:table:0:8:3

Use File → Export to choose CSV, HTML report or register output when available. Save an original and revised report to compare changes. Do not use Update Code to overwrite an unrelated BSP or SDK project.

.. START:section:0:9
Relate the tool output to the PHYTEC Linux BSP
==============================================

.. END:section:0:9

.. START:main_content:0:9
NXP’s User Guide states that the generated device-tree output is a partial snippet and must be integrated manually with the existing Linux BSP. The processor pin-function header is part of the BSP, not exported by the tool.

.. END:main_content:0:9

From configuration to target
----------------------------

MEX → pin routing and electrical settings → verify schematic / pinout → compare with existing DTS/DTSI → review and build DTB → deploy matching DTB → validate on hardware.

Find the relevant Linux sources
-------------------------------

| In the matching PHYTEC kernel source tree, locate the i.MX6UL device-tree files and pin-function header. The commands below are illustrative
| code b;ock bash:

$ cd /path/to/phytec-linux-kernel

$ find arch/arm/boot/dts -iname "*imx6ul*"

$ find . -name "imx6ul-pinfunc.h"

$ grep -R -n "pinctrl_uart" arch/arm/boot/dts | head -40

Identify the DTS for the actual PHYTEC board and its included DTSI files. Search for the pad and mux function from the exported configuration. Compare the pinctrl group and the controller node using the existing kernel coding conventions.

Illustrative device-tree pattern — not a deployable snippetcode blocak console:
-------------------------------------------------------------------------------

&iomuxc {

pinctrl_example: examplegrp {

fsl,pins = <

/* BSP pin-function macro + validated pad control */

>;

};

};

/* Existing controller node: pinctrl-0 = <&pinctrl_example>;

* Enable only after checking the actual board configuration. */

Do not copy this empty example into a production DTS. Use the actual pin macro and electrical control value confirmed by the exported data, kernel binding and SoC reference manual. Peripheral nodes may also need clocks, supplies, interrupts or other properties. Pin routing does not enable the controller by itself.

Build and validate
------------------

Follow the build and deployment procedure of your PHYTEC BSP release. Use the correct kernel branch, machine configuration and DTB; retain the known-good boot artifacts and a recovery method. Do not overwrite the bootloader or change the debug console merely to test a pin route.

.. START:code:0:9:6

.. code-block:: bash

   $ cat /proc/device-tree/model; echo
   $ dmesg | grep -Ei "pinctrl|uart|i2c|gpio"
   $ ls /sys/class/tty/
   $ ls /sys/bus/i2c/devices/

.. END:code:0:9:6

For deeper diagnosis, inspect pinctrl debugfs if enabled, verify the driver is bound and test the intended external interface with safe hardware. UART and I²C implementation will be covered in subsequent Schedule 2 guides.

.. START:section:0:10
Troubleshooting and completion checklist
========================================

.. END:section:0:10

.. START:table:0:10:0

.. csv-table:: Table 7. Troubleshooting NXP Config Tools
   :header: "Problem", "Action"
   :align: center
   :class: align-center

   "Tool does not launch", "Check host architecture and supported Ubuntu version; verify installation and run the launcher from a terminal to inspect errors."
   "Processor data unavailable", "Check network/proxy and Work Offline settings; acquire matching data before offline use."
   "MEX cannot open/import", "Check extension, file integrity, README, processor/package/core and tool-version compatibility. Keep the original."
   "Pins or groups appear missing", "Select Pins, clear text/status filters, switch group and restore views if necessary."
   "Import replaces a group", "Review Rename vs Overwrite; reload baseline and repeat in a separate project."
   "Red route / warning", "Open Problems, inspect tooltip and check other groups; resolve with board-verified settings."
   "No DTS/DTSI output", "Check processor and core support and preview settings. Use report and existing BSP pin-function definitions when no snippet is available."
   "Linux configuration differs", "Verify correct board revision, kernel branch and DTB selected by bootloader; compare pinctrl, driver and hardware wiring."

.. END:table:0:10:0

Reader completion checklist
---------------------------

.. START:list:0:10:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["Correct PHYTEC MEX and matching pinout/README identified.", "Ubuntu tool installed and version recorded.", "Original MEX kept unchanged; working configuration opened/imported.", "Processor, package, core and functional groups reviewed.", "UART, I²C and GPIO routes inspected; one practice edit reverted or documented.", "Electrical settings and Problems view reviewed; unresolved issues recorded.", "MEX and supported output/report exported; Linux BSP integration path understood."]}

- Correct PHYTEC MEX and matching pinout/README identified.
- Ubuntu tool installed and version recorded.
- Original MEX kept unchanged; working configuration opened/imported.
- Processor, package, core and functional groups reviewed.
- UART, I²C and GPIO routes inspected; one practice edit reverted or documented.
- Electrical settings and Problems view reviewed; unresolved issues recorded.
- MEX and supported output/report exported; Linux BSP integration path understood.

.. END:list:0:10:2

.. START:section:0:11
References and further reading
==============================

.. END:section:0:11

.. START:list:0:11:0

.. LIST_META: {"type": "auto", "head": "", "items": ["NXP Semiconductors. Installation Guide for Config Tools for i.MX (IMXIUG), Rev. 17.0, 17 September 2026. Supplied PDF: IMXIUG 1.pdf.", "NXP Semiconductors. Quick Start Guide for Config Tools for i.MX (IMXQSUG), Rev. 16.0, 24 June 2026. Supplied PDF: IMXQSUG 1.pdf.", "NXP Semiconductors. User Guide for Config Tools for i.MX (IMXUG), Rev. 19.0, 17 September 2026. Sections 2.1–2.9 and 3.1–3.5. Supplied PDF: IMXUG 1.pdf. Reference screenshots reproduced from this supplied manual for review; NXP retains its rights. Confirm permission or replace with original captures before external publication.", "`PHYTEC phyBOARD-Pollux product/download page <https://www.phytec.in/en/produkte/single-board-computer/phyboard-pollux/#downloads/>`_ — supplied screenshot dated 26 November 2026. Use the matching board hardware manual, SoM pinout table and PinMux_Readme.txt.", "`NXP Config Tools download and documentation <https://www.nxp.com/design/designs/config-tools-for-i-mx-applications-processors:CONFIG-TOOLS-IMX>`_", "`NXP online Config Tools documentation <https://docs.mcuxpresso.nxp.com/pinsimx/latest/>`_ — select the release corresponding to your installed tool."]}

1. NXP Semiconductors. Installation Guide for Config Tools for i.MX (IMXIUG), Rev. 17.0, 17 September 2026. Supplied PDF: IMXIUG 1.pdf.
2. NXP Semiconductors. Quick Start Guide for Config Tools for i.MX (IMXQSUG), Rev. 16.0, 24 June 2026. Supplied PDF: IMXQSUG 1.pdf.
3. NXP Semiconductors. User Guide for Config Tools for i.MX (IMXUG), Rev. 19.0, 17 September 2026. Sections 2.1–2.9 and 3.1–3.5. Supplied PDF: IMXUG 1.pdf. Reference screenshots reproduced from this supplied manual for review; NXP retains its rights. Confirm permission or replace with original captures before external publication.
4. `PHYTEC phyBOARD-Pollux product/download page <https://www.phytec.in/en/produkte/single-board-computer/phyboard-pollux/#downloads/>`_ — supplied screenshot dated 26 November 2026. Use the matching board hardware manual, SoM pinout table and PinMux_Readme.txt.
5. `NXP Config Tools download and documentation <https://www.nxp.com/design/designs/config-tools-for-i-mx-applications-processors:CONFIG-TOOLS-IMX>`_
6. `NXP online Config Tools documentation <https://docs.mcuxpresso.nxp.com/pinsimx/latest/>`_ — select the release corresponding to your installed tool.

.. END:list:0:11:0
