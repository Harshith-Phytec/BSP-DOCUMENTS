.. _ti-sysconfig-tool:

=================
TI SysConfig Tool
=================

.. START:section:0:0
Purpose and learning outcomes
=============================

.. END:section:0:0

.. START:main_content:0:0
This guide shows how to install the tool, select the right device, configure peripheral pins, inspect electrical settings, resolve resource conflicts and review the generated Linux device-tree fragment. It is intended for engineers who are new to TI pinmux configuration.

.. END:main_content:0:0

Guide contents
--------------

.. START:table:0:0:1

.. csv-table:: Table 1. TI SysConfig learning topics
   :header: "Section", "Topic group"
   :align: center
   :class: align-center

   "Tool overview and PHYTEC resources", "Tool overview"
   "Download and Linux installation", "Installation"
   "Start a design and understand the workspace", "Workspace"
   "UART and electrical settings", "UART"
   "I²C configuration and IO sets", "I²C"
   "SPI and GPIO resource conflicts", "SPI and GPIO"
   "Resolve conflicts and review package", "Conflict resolution"
   "Generated files, preview and save", "File generation"
   "Linux BSP integration and troubleshooting", "BSP integration"

.. END:table:0:0:1

Scope  The supplied screenshots show a processor-level practice design, not a validated PHYTEC carrier-board configuration. No pin assignment is certified for hardware deployment.

.. START:section:0:1
Tool overview and PHYTEC resources
==================================

.. END:section:0:1

.. START:main_content:0:1
SysConfig is TI’s graphical configuration tool. In standalone PinMux mode it selects multiplexed processor pads, checks assignments, and generates device-dependent output. A pad is a physical SoC connection; a peripheral signal is a function that can be routed to it. A package ball is not a carrier-board connector pin.

.. END:main_content:0:1

.. START:table:0:1:0

.. csv-table:: Table 2. Standalone PinMux and MCU+SDK workflows
   :header: "Workflow", "Purpose"
   :align: center
   :class: align-center

   "Standalone PinMux", "Linux BSP pin planning and device-tree reference output, when supported."
   "MCU+SDK CodeGen", "Core-specific initialization and driver configuration; C/H output for SDK projects. Not the Linux pinctrl workflow."

.. END:table:0:1:0

Locate board design resources
-----------------------------

.. START:list:0:1:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Open the PHYTEC product page for your exact TI SoM or board. Select Downloads → Design Files → Pinmuxing.", "Open the TI’s Pinmuxing Tool link. Check for downloadable pinmux data, pinout tables and the corresponding readme.", "Identify the file format before opening it. Legacy PinMux resources are not automatically SysConfig .syscfg files."]}

1. Open the PHYTEC product page for your exact TI SoM or board. Select Downloads → Design Files → Pinmuxing.
2. Open the TI’s Pinmuxing Tool link. Check for downloadable pinmux data, pinout tables and the corresponding readme.
3. Identify the file format before opening it. Legacy PinMux resources are not automatically SysConfig .syscfg files.

.. END:list:0:1:2

.. START:image:0:1:3

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. PHYTEC product page: TI’s Pinmuxing Tool link (supplied reference guide).

.. END:image:0:1:3

|

.. START:important:0:1:4

.. important::

   This screenshot confirms a link, not a board-specific downloadable .syscfg project. Use schematic and pinout data to check the exact board; no PHYTEC file import is claimed.

.. END:important:0:1:4

.. START:section:0:2
Download and install on Ubuntu
==============================

.. END:section:0:2

.. START:main_content:0:2
Use the standalone desktop installer for Linux from `TI SysConfig <https://www.ti.com/tool/SYSCONFIG>`_. Check the release notes, supported host OS and architecture. Keep adequate disk space and your board documentation available.

.. END:main_content:0:2

.. START:image:0:2:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. TI download page showing the Linux installer and release information (reference guide).

.. END:image:0:2:0

|

Run the installer from a terminal
---------------------------------

The supplied installation example uses version 1.28.2.4845. If your installer has a different filename, substitute the actual filename below. Open the directory where you downloaded it.

.. START:code:0:2:2

.. code-block:: bash

   $ cd ~/tools/ti
   $ ls -lh
   $ chmod +x sysconfig-1.28.2_4845-setup.run
   $ ./sysconfig-1.28.2_4845-setup.run

.. END:code:0:2:2

.. START:image:0:2:3

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Actual Ubuntu terminal and installer startup (reference guide).

.. END:image:0:2:3

|

.. START:section:0:3
Complete installation and launch
================================

.. END:section:0:3

.. START:list:0:3:0

.. LIST_META: {"type": "auto", "head": "", "items": ["In the welcome window click Forward. Read and accept the license only if you agree to it.", "Choose the installation directory, for example ~/ti/sysconfig_1.28.2. Continue through the installation wizard.", "On completion, select the desktop shortcut and launch options as needed, then click Finish."]}

1. In the welcome window click Forward. Read and accept the license only if you agree to it.
2. Choose the installation directory, for example ~/ti/sysconfig_1.28.2. Continue through the installation wizard.
3. On completion, select the desktop shortcut and launch options as needed, then click Finish.

.. END:list:0:3:0

.. START:image:0:3:1

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. Installation directory (reference guide).

.. END:image:0:3:1

|

.. START:image:0:3:2

.. figure:: _images/figure_05.png
   :width: 100%
   :align: center

   Figure 5. Installation completed (reference guide).

.. END:image:0:3:2

|

Launch the installed tool later
-------------------------------

Open the desktop shortcut or search for SysConfig in the Ubuntu application menu. If the shortcut is missing, locate the GUI launcher in the installation directory.

.. START:code:0:3:4

.. code-block:: bash

   $ find "$HOME/ti" /opt/ti -name sysconfig_gui.sh 2>/dev/null
   # Run from the directory containing the launcher:
   $ ./sysconfig_gui.sh

.. END:code:0:3:4

If the installer or launcher does not start, check execute permissions, the actual installation path and the desktop session. The reference installation succeeded; the exact Ubuntu release was not recorded.

Version  Keep the tested SysConfig version with the project. For MCU+SDK usage, separately check the SDK-required tool version and product metadata.

.. START:section:0:4
Start a design and understand the workspace
===========================================

.. END:section:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Launch SysConfig. Under Start a new Design, leave Software Product unselected for standalone pinmux.", "Select the exact Device and Package. In this example select AM3354, corresponding to the ZCE package in the saved configuration. Click START.", "To reopen a compatible design instead, use Open an Existing Design → Browse or FILE → Open."]}

1. Launch SysConfig. Under Start a new Design, leave Software Product unselected for standalone pinmux.
2. Select the exact Device and Package. In this example select AM3354, corresponding to the ZCE package in the saved configuration. Click START.
3. To reopen a compatible design instead, use Open an Existing Design → Browse or FILE → Open.

.. END:list:0:4:0

.. START:image:0:4:1

.. figure:: _images/figure_06.png
   :width: 100%
   :align: center

   Figure 6. Welcome screen with AM3354 selected (reference guide).

.. END:image:0:4:1

|

.. START:image:0:4:2

.. figure:: _images/figure_07.png
   :width: 100%
   :align: center

   Figure 7. Actual AM3354 workspace: peripherals (left), settings (center), Problems, Generated Files and package view (right), supplied reference guide.

.. END:image:0:4:2

|

The + controls add module instances. The center panel controls the selected instance. Green indicators show valid assignments; the Problems pane reports detected issues. Generated Files lists the output for this design.

.. START:section:0:5
Configure UART and inspect pin assignments
==========================================

.. END:section:0:5

.. START:main_content:0:5
UART is a serial interface. TXD transmits and RXD receives. CTS/RTS and modem-control signals are needed only when the hardware design requires them.

.. END:main_content:0:5

.. START:list:0:5:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Select UART in the left peripheral list and click ADD. The tool creates MyUART1.", "Review Use Peripheral. The screenshot shows Any(UART1), meaning the solver currently chooses UART1. Select a fixed instance when required by the board.", "Review Use Case, IO Set and the Signals table. In this screenshot all eight signals are enabled. For a simple TX/RX example, disable unused control signals if supported."]}

1. Select UART in the left peripheral list and click ADD. The tool creates MyUART1.
2. Review Use Peripheral. The screenshot shows Any(UART1), meaning the solver currently chooses UART1. Select a fixed instance when required by the board.
3. Review Use Case, IO Set and the Signals table. In this screenshot all eight signals are enabled. For a simple TX/RX example, disable unused control signals if supported.

.. END:list:0:5:0

.. START:image:0:5:1

.. figure:: _images/figure_08.png
   :width: 100%
   :align: center

   Figure 8. UART1 configuration with eight signals and no reported problems (actual Linux screenshot).

.. END:image:0:5:1

|

.. START:table:0:5:2

.. csv-table:: Table 3. AM3354 UART1 signal and pad assignments
   :header: "Signal", "Selected pad / ball", "Meaning"
   :align: center
   :class: align-center

   "rxd", "uart1_rxd / D18", "Receiver input; Rx checked."
   "txd", "uart1_txd / C19", "Transmit output; Rx unchecked."
   "ctsn", "uart1_ctsn / E17", "Clear to send; optional control signal."

.. END:table:0:5:2

.. START:caution:0:5:3

.. caution::

   These are the observed solver assignments, not proof of an available PHYTEC connector. The full UART use case consumes eight pins and may constrain other peripherals.

.. END:caution:0:5:3

.. START:section:0:6
Select alternate pins and electrical properties
===============================================

.. END:section:0:6

Choose a pin manually
---------------------

Click a dropdown in the Pins column. For CTSN the tool lists several candidate pads and package coordinates. Any(...) is a solver-selected assignment; an explicit pad selection constrains the solver. The lock icon appears for fixed selections.

.. START:image:0:6:1

.. figure:: _images/figure_09.png
   :width: 100%
   :align: center

   Figure 9. UART CTSN pin dropdown: alternate functions and package balls.

.. END:image:0:6:1

|

Inspect pad settings
--------------------

Click Pull Up/Down beside a signal. The available options here are Pull Up, Pull Down and No Pull. The Rx checkbox controls the pad input receiver, not the UART protocol settings.

.. START:image:0:6:3

.. figure:: _images/figure_10.png
   :width: 100%
   :align: center

   Figure 10. Pull Up/Down dropdown in the UART signal table (actual tool view).

.. END:image:0:6:3

|

.. START:table:0:6:4

.. csv-table:: Table 4. Pin electrical configuration options
   :header: "Setting", "Purpose"
   :align: center
   :class: align-center

   "Pull Up / Pull Down", "Weak internal bias toward supply / ground, where supported."
   "No Pull", "Internal bias disabled; external circuitry may provide bias."
   "Rx", "Enable input receiver when required by signal function."

.. END:table:0:6:4

.. START:warning:0:6:5

.. warning::

   Select electrical settings based on the processor documentation and board schematic. Do not infer actual I/O voltage or signal direction solely from the Rx checkbox.

.. END:warning:0:6:5

.. START:section:0:7
Configure I²C and understand IO sets
====================================

.. END:section:0:7

.. START:list:0:7:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Select I2C → ADD. Review MyI2C1 and Use Peripheral (Any(I2C1) in the example).", "Enable SCL (clock) and SDA (data). Open the pin dropdown for each and choose an allowed pair.", "Inspect the resulting IO Set and the Rx and Pull Up/Down fields. Check Problems after any change."]}

1. Select I2C → ADD. Review MyI2C1 and Use Peripheral (Any(I2C1) in the example).
2. Enable SCL (clock) and SDA (data). Open the pin dropdown for each and choose an allowed pair.
3. Inspect the resulting IO Set and the Rx and Pull Up/Down fields. Check Problems after any change.

.. END:list:0:7:0

.. START:image:0:7:1

.. figure:: _images/figure_11.png
   :width: 100%
   :align: center

   Figure 11. I2C1_IOSet_2 example: SCL on uart0_rtsn/F18 and SDA on uart0_ctsn/F19; both Rx enabled.

.. END:image:0:7:1

|

IO Set and pad names
--------------------

An IO set is a device-defined combination of compatible signal routes. In the example, the pads have UART-related names but are configured as I²C signals. The pad name describes the physical pad, not necessarily its active function. The solver may change automatic assignments when other modules are added or removed.

Electrical note  Both lines show No Pull in the screenshot. I²C generally requires suitable pull-up resistors on the bus; verify the external circuit and voltage domain. The screenshot alone does not establish correct board-level pull-ups.

.. START:section:0:8
Configure SPI and identify resource conflicts
=============================================

.. END:section:0:8

.. START:main_content:0:8
SPI typically uses a clock, data signals and chip select. SysConfig lists the available signal names for the selected controller. Add only the signals required by your board and SPI operating mode.

.. END:main_content:0:8

.. START:list:0:8:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Select SPI → ADD. Review the instance (MySPI1) and the current IO Set.", "Inspect CS0, CS1, D0, D1 and SCLK. Choose a valid combination after reviewing the hardware.", "If an error appears, click its location in Problems or review the red message below the affected signal."]}

1. Select SPI → ADD. Review the instance (MySPI1) and the current IO Set.
2. Inspect CS0, CS1, D0, D1 and SCLK. Choose a valid combination after reviewing the hardware.
3. If an error appears, click its location in Problems or review the red message below the affected signal.

.. END:list:0:8:0

.. START:image:0:8:1

.. figure:: _images/figure_12.png
   :width: 100%
   :align: center

   Figure 12. SPI1_IOSet_2 example with SCLK resource conflict; Problems reports one error and Generated Files reports design contains errors.

.. END:image:0:8:1

|

In this captured state, SCLK is assigned to eCAP0_in_PWM0_out/E18 and D1 to gmii1_rxer/K19. The tool reports an SCLK resource conflict. The screenshot does not identify the complete conflicting dependency; do not assume that the other module is known without checking the design.

Recovery  Review fixed pad assignments, IO Set constraints and unnecessary chip selects. Choose compatible routes or remove the SPI instance if SPI is not required. This is a conflict demonstration, not a successful SPI configuration.

.. START:section:0:9
Configure GPIO and avoid over-allocation
========================================

.. END:section:0:9

.. START:main_content:0:9
GPIO allows a supported pad to be used as a general-purpose digital signal. In the screenshot the selected GPIO module is Any(GPIO3) and the use case requests all pins. Many lines have no valid solution in the current design.

.. END:main_content:0:9

.. START:image:0:9:0

.. figure:: _images/figure_13.png
   :width: 100%
   :align: center

   Figure 13. GPIO3 practice design with 24 resource errors after requesting many GPIO signals.

.. END:image:0:9:0

|

Inspect one GPIO signal
-----------------------

The visible GPIO3[7] row uses EMU0/A15, Pull Up and Rx enabled. This is a tool-level example only. Debug-related pads such as EMU0 may be reserved by the real board; do not repurpose them without checking the schematic.

.. START:list:0:9:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Select GPIO → ADD and select the required bank.", "Enable only the required GPIO lines; change the use case or clear unused signal checkboxes where supported.", "Review the pin choice and input receiver setting. Confirm the required direction later in Linux using the consumer driver or GPIO subsystem."]}

1. Select GPIO → ADD and select the required bank.
2. Enable only the required GPIO lines; change the use case or clear unused signal checkboxes where supported.
3. Review the pin choice and input receiver setting. Confirm the required direction later in Linux using the consumer driver or GPIO subsystem.

.. END:list:0:9:2

.. START:warning:0:9:3

.. warning::

   Do not configure a whole GPIO bank by default. Conflicts can arise from pins already in use, unavailable pads or incompatible resource combinations.

.. END:warning:0:9:3

.. START:section:0:10
Resolve conflicts and check the package view
============================================

.. END:section:0:10

.. START:main_content:0:10
The final screenshot shows a simplified design with one UART and one I²C instance, and no reported problems. SPI and GPIO are no longer added. This demonstrates clearing errors by reducing the requested resources, not successfully configuring every earlier peripheral.

.. END:main_content:0:10

.. START:image:0:10:0

.. figure:: _images/figure_14.png
   :width: 100%
   :align: center

   Figure 14. Simplified UART/I2C design: no problems reported. I2C1_IOSet_1 now uses K19 and J18.

.. END:image:0:10:0

|

.. START:list:0:10:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Review Problems and identify each affected module or signal.", "Remove unneeded instances using the instance trash icon or REMOVE ALL for that module, or select a compatible route. For the reduced example retain one UART and one I²C instance.", "Recheck the selected routes after automatic solving. The final I2C1 SCL is gmii1_rxer/K19 and SDA is gmii1_crs/J18, unlike the earlier IOSet_2 example.", "Confirm the message “There are no problems in the current design.” Save the corrected design separately."]}

1. Review Problems and identify each affected module or signal.
2. Remove unneeded instances using the instance trash icon or REMOVE ALL for that module, or select a compatible route. For the reduced example retain one UART and one I²C instance.
3. Recheck the selected routes after automatic solving. The final I2C1 SCL is gmii1_rxer/K19 and SDA is gmii1_crs/J18, unlike the earlier IOSet_2 example.
4. Confirm the message “There are no problems in the current design.” Save the corrected design separately.

.. END:list:0:10:1

The package view legend uses dark gray for available pins, green for assigned pins, orange for warning and light gray for fixed/N/A. The 10/93 GPIO Used counter is a tool resource indicator, not a count of ten configured GPIO application lines.

.. START:important:0:10:3

.. important::

   The asterisk in the final window title indicates unsaved changes. A clean screenshot is evidence of tool validation, not a saved, exported or hardware-tested design.

.. END:important:0:10:3

.. START:section:0:11
Review generated files
======================

.. END:section:0:11

.. START:main_content:0:11
In the right-side Generated Files panel, select a filename to preview its contents. The AM3354 standalone design exposes five files. Names and categories depend on the selected device and software workflow.

.. END:main_content:0:11

.. START:image:0:11:0

.. figure:: _images/figure_15.png
   :width: 100%
   :align: center

   Figure 15. Generated Files panel after saving am335x.syscfg; the shown design still contains errors.

.. END:image:0:11:0

|

.. START:table:0:11:1

.. csv-table:: Table 5. Generated SysConfig files and their purposes
   :header: "Output", "Meaning"
   :align: center
   :class: align-center

   "am335x_pinmux.h", "StarterWare header: pinmux macros and pad offsets."
   "am335x_pinmux_data.c", "StarterWare C pin configuration data."
   "devicetree.dtsi", "Linux-oriented pinctrl fragment; review and integrate manually."
   "PinmuxConfigSummary.csv", "Pin assignment summary for review and traceability."
   "am335x.syscfg", "Editable design script; retain with the tool version."

.. END:table:0:11:1

.. START:image:0:11:2

.. figure:: _images/figure_16.png
   :width: 100%
   :align: center

   Figure 16. Header preview: pad offsets and pin configuration macros. This was captured in an error-containing design.

.. END:image:0:11:2

|

.. START:section:0:12
Inspect device tree and CSV previews
====================================

.. END:section:0:12

.. START:main_content:0:12
Click devicetree.dtsi in Generated Files. The right pane displays the generated text. The supplied screenshot is in “Previous (tracks)” comparison mode; red/green lines show differences, not necessarily current valid output. Switch to a current/full view if available, and review only after resolving errors.

.. END:main_content:0:12

.. START:image:0:12:0

.. figure:: _images/figure_17.png
   :width: 100%
   :align: center

   Figure 17. DTSI comparison preview showing pinctrl-single,pins, AM33XX_IOPAD and optional sleep skeleton.

.. END:image:0:12:0

|

AM33XX_IOPAD represents a pad register offset plus electrical/mux flags. MUX_MODE selects the alternate function; PIN_INPUT and related macros describe pad control. The optional sleep-state skeleton needs manual completion if used.

Review the CSV summary
----------------------

Click PinmuxConfigSummary.csv to inspect the pad, ball, peripheral and configuration columns. Use the exported CSV for hardware comparison and documentation; do not treat entries in an invalid design as final assignments.

.. START:image:0:12:3

.. figure:: _images/figure_18.png
   :width: 100%
   :align: center

   Figure 18. CSV preview in comparison mode; red/green rows reflect changes in the generated summary.

.. END:image:0:12:3

|

.. START:warning:0:12:4

.. warning::

   The supplied preview was captured while GPIO/SPI/I2C errors remained. Do not copy this DTSI or CSV as production configuration.

.. END:warning:0:12:4

.. START:section:0:13
Save, reopen and export a design
================================

.. END:section:0:13

.. START:list:0:13:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Select FILE → Save As (Ctrl+Shift+S) to create a working copy; FILE → Save (Ctrl+S) updates the current file.", "Choose a descriptive filename, for example am335x_pinmux_clean.syscfg. Preserve the original practice design.", "Use FILE → Open (Ctrl+O) or the welcome-screen Browse action to reopen a saved file. Verify the device, package and Problems panel.", "After resolving errors, use the save icons beside generated files, or the save-all icon at the bottom of Generated Files, to retain the outputs. Review the destination and the actual resulting files."]}

1. Select FILE → Save As (Ctrl+Shift+S) to create a working copy; FILE → Save (Ctrl+S) updates the current file.
2. Choose a descriptive filename, for example am335x_pinmux_clean.syscfg. Preserve the original practice design.
3. Use FILE → Open (Ctrl+O) or the welcome-screen Browse action to reopen a saved file. Verify the device, package and Problems panel.
4. After resolving errors, use the save icons beside generated files, or the save-all icon at the bottom of Generated Files, to retain the outputs. Review the destination and the actual resulting files.

.. END:list:0:13:0

.. START:image:0:13:1

.. figure:: _images/figure_19.png
   :width: 100%
   :align: center

   Figure 19. Actual FILE menu showing New, Open, Save and Save As; the title bar identifies the saved am335x.syscfg.

.. END:image:0:13:1

|

Inspect the supplied .syscfg file
---------------------------------

.. START:code:0:13:3

.. code-block:: console

   @cliArgs --device "AM335x" --part "AM3354-ZCE" --package "ZCE"
   @v2CliArgs --device "AM3354" --package "FCBGA (ZCE)"
   @versions {"tool":"1.28.2+4845"}

.. END:code:0:13:3

The uploaded am335x.syscfg contains one GPIO module, three I2C modules, one SPI module and one UART module. Its saved solver suggestions include <error> entries. It is the conflict-containing practice file, not the later clean design. Open it in SysConfig for troubleshooting; do not manually modify generated script values.

Evidence limit  The actual Save As dialog, clean saved .syscfg and exported output directory were not supplied. Save/export steps above are instructions, not verified completion.

.. START:section:0:14
Relate SysConfig to the PHYTEC Linux BSP
========================================

.. END:section:0:14

.. START:main_content:0:14
SysConfig does not modify the Linux kernel or running hardware by itself. The generated device-tree output is a partial pin configuration. BSP integration requires checking the exact hardware and the active device tree before making changes.

.. END:main_content:0:14

.. START:table:0:14:0

.. csv-table:: Table 6. Linux BSP integration workflow
   :header: "Stage", "Action"
   :align: center
   :class: align-center

   "1. Hardware", "Confirm exact SoC/package, PHYTEC SoM and carrier revision. Trace pad → SoM connector → carrier connector and verify voltage."
   "2. Pin planning", "Choose only required signals, review IO sets and clear tool errors. Save the .syscfg and export clean outputs."
   "3. BSP sources", "Locate active board DTS/DTSI and existing pinctrl groups. Compare pad offsets, mux mode and flags against kernel headers."
   "4. Integration", "Merge only required entries. Reference the pinctrl group from the relevant peripheral node; review status, clocks, resets and regulators as required."
   "5. Build and verify", "Build the DTB using the correct BSP workflow. Deploy with a recovery method and verify peripheral operation on target hardware."

.. END:table:0:14:0

Example source inspection (Linux kernel tree)
---------------------------------------------

.. START:code:0:14:2

.. code-block:: bash

   $ find arch/arm/boot/dts -iname "*am335*"
   $ grep -R -n "AM33XX_IOPAD" arch/arm/boot/dts | head

.. END:code:0:14:2

These are illustrative read-only searches for AM335x source files; paths vary with kernel version. Use the actual PHYTEC BSP machine and build configuration. On the target, inspect the kernel logs and relevant pinctrl debug information if available.

.. START:code:0:14:4

.. code-block:: bash

   $ dmesg | grep -Ei "pinctrl|uart|i2c|spi"
   $ ls /sys/kernel/debug/pinctrl
   Scope boundary  Detailed kernel driver enablement, DTS editing, building and target validation are covered by separate BSP documents. MCU+SDK C initialization files are not Linux device-tree fragments.
   

.. END:code:0:14:4

.. START:section:0:15
Troubleshooting, verification and references
============================================

.. END:section:0:15

.. START:table:0:15:0

.. csv-table:: Table 7. TI SysConfig troubleshooting checks
   :header: "Issue", "Recommended check"
   :align: center
   :class: align-center

   "Installer fails", "Check filename, execute permission, host support and terminal error."
   "Device/package missing", "Confirm supported device and exact processor part/package."
   "Legacy PHYTEC file fails to open", "Verify its format and use the compatible tool; do not rename the extension."
   "Resource conflict", "Remove unnecessary signals/instances, inspect fixed pins and IO sets, check Problems again."
   "DTSI fails to build", "Use clean output, complete applicable skeleton fields and merge with existing kernel definitions."
   "Tool valid but hardware fails", "Verify carrier routing, power/voltage, BSP node and actual peripheral ownership."

.. END:table:0:15:0

Completion checklist
--------------------

.. START:list:0:15:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["Exact device/package and board revision checked.", "Required signals and electrical settings reviewed.", "No unresolved tool errors; clean design saved and reopened.", "Generated files reviewed and compared with the PHYTEC BSP.", "Hardware and runtime verification completed if claiming deployment."]}

- Exact device/package and board revision checked.
- Required signals and electrical settings reviewed.
- No unresolved tool errors; clean design saved and reopened.
- Generated files reviewed and compared with the PHYTEC BSP.
- Hardware and runtime verification completed if claiming deployment.

.. END:list:0:15:2

References and evidence
-----------------------

.. START:list:0:15:4

.. LIST_META: {"type": "auto", "head": "", "items": ["`TI SysConfig product/download <https://www.ti.com/tool/SYSCONFIG>`_", "`TI online SysConfig <https://dev.ti.com/sysconfig/>`_", "TI SDAA194, Accelerating Development with SysConfig using MCU+SDK (Nov 2025), sections 2, 4.4.3 and 5.3; SDK context only.", "PHYTEC Schedule 2 Doc02 TI SysConfig Common Guide (supplied).", "Supplied AM3354 Linux screenshots and am335x.syscfg (tool 1.28.2+4845).", "Validation status  Installation and standalone GUI usage are documented from real screenshots. The clean reduced UART/I²C design was shown but not provided as a saved file. No hardware operation, clean export or successful full SPI/GPIO design is claimed."]}

1. `TI SysConfig product/download <https://www.ti.com/tool/SYSCONFIG>`_
2. `TI online SysConfig <https://dev.ti.com/sysconfig/>`_
3. TI SDAA194, Accelerating Development with SysConfig using MCU+SDK (Nov 2025), sections 2, 4.4.3 and 5.3; SDK context only.
4. PHYTEC Schedule 2 Doc02 TI SysConfig Common Guide (supplied).
5. Supplied AM3354 Linux screenshots and am335x.syscfg (tool 1.28.2+4845).
6. Validation status  Installation and standalone GUI usage are documented from real screenshots. The clean reduced UART/I²C design was shown but not provided as a saved file. No hardware operation, clean export or successful full SPI/GPIO design is claimed.

.. END:list:0:15:4
