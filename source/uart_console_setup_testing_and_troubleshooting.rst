.. _uart-console-setup-testing-and-troubleshooting:

===============================================
UART Console Setup, Testing and Troubleshooting
===============================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:main_content:0:0
Select the correct console and adapter; understand baud rate, parity and flow control; inspect bootloader and Linux console selection; map tty names to SoC controllers; use safe loopback and two-endpoint tests; interpret errors and record results.

.. END:main_content:0:0

Guide map
---------

.. START:table:0:0:1

.. csv-table:: Table 2. UART console learning topics
   :header: "Topic group", "Learning path"
   :align: center
   :class: align-center

   "Hardware", "SoC console architecture, framing and hardware connection"
   "Console initialization", "Bootloader, early console and kernel console"
   "Board examples", "PHYTEC device-tree examples and runtime identity"
   "Testing", "Login service, UART testing and electrical diagnosis"
   "Verification", "Troubleshooting, verification checklist and references"

.. END:table:0:0:1

.. START:note:0:0:2

.. note::

   |  The source archives are primary evidence. Commands are reproducible examples, not executed hardware tests. Bootloader source, installed root filesystem and live logs were not supplied. See Docs 10 and 11 for controller and pinmux details.

.. END:note:0:0:2

.. START:section:0:1
From SoC reset to login prompt
==============================

.. END:section:0:1

.. START:main_content:0:1
A UART is a hardware controller, not a console by itself. A console is a software-selected communication channel for messages or interaction. The same hardware may be reused across boot stages, but each stage has its own initialization and selection rules.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Conceptual boot-to-login flow. Silence in one stage does not prove the next stage has failed.

.. END:image:0:1:0

|

.. START:table:0:1:1

.. csv-table:: Table 3. Boot stages and expected console output
   :header: "Stage", "What to expect"
   :align: center
   :class: align-center

   "ROM / firmware", "May print nothing, or messages specific to boot mode and firmware."
   "Bootloader", "Banner, countdown and prompt if enabled."
   "Early Linux", "Early printk output only when configured and accessible."
   "Normal kernel", "Driver registration and kernel log messages."
   "Userspace", "Login prompt only if the image provides a getty or equivalent."

.. END:table:0:1:1

.. START:note:0:1:2

.. note::

   |  The UART must be powered, clocked and correctly multiplexed. Firmware ownership and external transceivers can affect visibility. Keep a recovery path before changing console routing.

.. END:note:0:1:2

.. START:section:0:2
Baud rate, frame format and flow control
========================================

.. END:section:0:2

.. START:main_content:0:2
UART sends asynchronous frames with no separate clock wire. Both endpoints must agree on the baud rate and framing. In 8N1, one start bit, eight data bits and one stop bit occupy ten bit periods. The receiver samples the incoming waveform using its own clock.

.. END:main_content:0:2

.. START:table:0:2:0

.. csv-table:: Table 4. Typical UART debug console settings
   :header: "Parameter", "Typical debug setting", "Meaning"
   :align: center
   :class: align-center

   "Baud rate", "115200", "Bit rate for ordinary UART signaling."
   "Data bits", "8", "Payload bits per frame."
   "Parity", "None", "No additional parity bit."
   "Stop bits", "1", "Idle-high stop interval for logic UART."
   "Hardware flow control", "Off", "No RTS/CTS handshaking required for two-wire console."
   "Software flow control", "Off", "No XON/XOFF characters consumed by terminal."

.. END:table:0:2:0

Timing example
--------------

At 115200 baud, one bit lasts approximately 8.68 microseconds; a ten-bit 8N1 frame takes approximately 86.8 microseconds. Maximum theoretical payload rate is 11,520 bytes/s, before software and protocol overhead. This is a calculated example, not a measured board result.

Why flow control matters
------------------------

RTS and CTS are hardware handshaking signals. If an endpoint requires CTS but the peer does not drive it, transmission may stall. XON/XOFF uses in-band control characters and can interfere with binary traffic. The device-tree property uart-has-rtscts describes wiring capability; it does not by itself enable hardware flow control in a terminal.

.. START:code:0:2:3

.. code-block:: bash

   # On an unused target serial port, inspect and configure:
   $ stty -F /dev/ttymxc1 -a
   $ stty -F /dev/ttymxc1 raw 115200 cs8 -parenb -cstopb \
       -crtscts -ixon -ixoff -echo

.. END:code:0:2:3

.. START:warning:0:2:4

.. warning::

   |  The example device is Pollux UART2. Only apply it to a confirmed non-console port with appropriate hardware mode. Do not reconfigure an active console or a port used by another service.

.. END:warning:0:2:4

.. START:section:0:3
Connect the correct physical interface
======================================

.. END:section:0:3

.. START:main_content:0:3
Identify the hardware interface before connecting anything. A host USB-to-UART adapter, an onboard USB bridge, an RS-232 transceiver and an RS-485 transceiver are different electrical interfaces. A connector shape alone does not identify voltage or signaling.

.. END:main_content:0:3

.. START:image:0:3:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Conceptual host-to-target link. For a direct logic UART, cross TX to RX, RX to TX and connect ground.

.. END:image:0:3:0

|

.. START:table:0:3:1

.. csv-table:: Table 5. Physical serial interface connection rules
   :header: "Interface", "Connection rule"
   :align: center
   :class: align-center

   "Onboard debug USB", "Use a data-capable USB cable; select correct bridge channel."
   "Logic UART", "Match 1.8 V / 3.3 V as documented; cross TX/RX and share ground."
   "RS-232", "Use an RS-232 adapter and correct DTE/DCE wiring."
   "RS-485", "Use RS-485 adapter, matching differential pair, mode and termination."

.. END:table:0:3:1

PHYTEC documentation identifies Segin UART1 on expansion X16, Pollux UART1 through a CP2105 debug bridge, and Lyra UART0 at debug USB X49. Wega exposes UART0 via expansion; confirm the matching evaluation adapter and connector revision before connection. Sources: PHYTEC board resources [R5–R8].

.. START:warning:0:3:3

.. warning::

   |  Do not connect RS-232 voltages to a logic UART. Do not connect an adapter VCC pin unless the hardware guide specifically requires it. Power down before changing wiring; use the approved supply and ground reference.

.. END:warning:0:3:3

.. START:section:0:4
Ubuntu host: establish a serial session
=======================================

.. END:section:0:4

.. START:main_content:0:4
Use a Linux host with a serial terminal program. Connect the debug cable with the target powered according to its hardware instructions. Observe the newly enumerated host device. USB bridge numbering can change after reconnecting or when multiple boards are attached.

.. END:main_content:0:4

.. START:code:0:4:0

.. code-block:: bash

   # Ubuntu host (install if not already present):
   $ sudo apt install picocom minicom
   # Before and after connecting the debug cable:
   $ lsusb
   $ ls -l /dev/serial/by-id/ /dev/serial/by-path/ 2>/dev/null
   $ ls -l /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
   $ sudo dmesg --follow

.. END:code:0:4:0

Stop dmesg with Ctrl+C after identifying the adapter. Prefer a stable /dev/serial/by-id symlink when it is unique; use by-path or inspect USB interface identity if a dual bridge has multiple channels.

.. START:code:0:4:2

.. code-block:: bash

   # Replace with the verified host port:
   $ PORT=/dev/ttyUSB0
   $ ls -l "$PORT"
   $ id
   # Ubuntu commonly uses the dialout group:
   $ sudo usermod -aG dialout "$USER"
   # Log out and back in if membership was changed.
   $ picocom -b 115200 -d 8 -p n -s 1 -f n "$PORT"

.. END:code:0:4:2

The picocom example uses 115200 8N1, no flow control. Exit with Ctrl+A then Ctrl+X. Alternatively run minicom -s and select the verified serial device, 115200 8N1, hardware flow control No and software flow control No, then save the setup if desired.

Capture a boot log
------------------

.. START:code:0:4:5

.. code-block:: bash

   # Host, one terminal session only:
   $ script -q -f boot-uart.log -c \
     "picocom -b 115200 -d 8 -p n -s 1 -f n $PORT"

.. END:code:0:4:5

Start capture before resetting or powering the target. Retain the full log, noting board, BSP, port and timestamp. Logs may contain private configuration, so review before sharing. If the device is busy, inspect lsof or fuser; do not kill unrelated processes blindly.

.. START:section:0:5
Bootloader console configuration
================================

.. END:section:0:5

.. START:main_content:0:5
After reset, the bootloader initializes its own UART clocks, pads and registers. It can use a different device tree or configuration from Linux. Its output does not establish that the Linux console is correctly configured. Linux boot arguments are usually constructed by the bootloader or boot configuration.

.. END:main_content:0:5

.. START:table:0:5:0

.. csv-table:: Table 6. Bootloader console configuration checks
   :header: "Bootloader stage", "What to inspect"
   :align: center
   :class: align-center

   "U-Boot", "stdin, stdout, stderr, baudrate and bootargs; actual boot flow may use extlinux or scripts."
   "Barebox", "Active console devices, baudrate and bootargs-related global variables; actual names vary by release."
   "Linux handoff", "Selected kernel, DTB, overlays and command line."

.. END:table:0:5:0

Read-only inspection at bootloader prompt
-----------------------------------------

.. START:code:0:5:2

.. code-block:: console

   # U-Boot examples (if present in the installed release):
   printenv stdin stdout stderr baudrate bootargs
   printenv bootcmd
   # Barebox examples (if commands are available):
   help
   printenv
   devinfo

.. END:code:0:5:2

Interrupt autoboot only when it is safe to do so. Inspect existing settings first. In U-Boot, a temporary setenv bootargs change may be overwritten by the boot script. In Barebox, inspect the active boot entry and bootargs construction rather than assuming a universal variable. Preserve root filesystem, storage and other boot parameters when changing only the console argument.

Changing console selection safely
---------------------------------

Choose the verified tty name, set the appropriate console= argument through the BSP-supported boot configuration and test once before persisting. Do not save an untested environment or change boot media without a rollback plan. A U-Boot environment and Barebox environment are not interchangeable. Follow the exact PHYTEC release documentation.

.. START:note:0:5:5

.. note::

   |  Bootloader code and environment were not included in the archives. These are general inspection procedures, not verified settings for each of the supplied kernels. The PHYTEC Lyra bootloader guide is listed in the supplementary official references.

.. END:note:0:5:5

.. START:section:0:6
Linux early console and normal console
======================================

.. END:section:0:6

.. START:main_content:0:6
The early console exists to output messages before the regular serial driver is ready. It generally uses polling and minimal initialization, and may depend on firmware leaving the hardware configured. The normal console uses a registered serial driver and supports continued kernel output after probe.

.. END:main_content:0:6

Device tree and boot argument selection
---------------------------------------

.. START:code:0:6:1

.. code-block:: console

   /* Illustrative: when supported by the selected board */
   chosen {
       stdout-path = "serial0:115200n8";
   };
   /* Linux command-line examples, not shell commands */
   console=ttymxc0,115200n8 earlycon
   console=ttyS2,115200n8

.. END:code:0:6:1

stdout-path points to a device node or alias, optionally with serial options. A bare earlycon can select an OF-supported UART using the active DT stdout-path. An explicit console= selects the normal Linux console. earlycon does not create a login prompt or replace the full serial driver.

.. START:code:0:6:3

.. code-block:: c

   OF_EARLYCON_DECLARE(ec_imx6q, "fsl,imx6q-uart", imx_console_early_setup);
   OF_EARLYCON_DECLARE(ec_imx21, "fsl,imx21-uart", imx_console_early_setup);
   Source: Pollux | drivers/tty/serial/imx_earlycon.c, lines 45–46.

.. END:code:0:6:3

The supplied Pollux early-console source registers OF matches for the i.MX UART. The normal driver uses the ttymxc device-name prefix (imx.c:165), and the console structure is defined at imx.c:2181–2190.

.. START:code:0:6:5

.. code-block:: c

   static struct console imx_uart_console = {
       .name       = DEV_NAME,
       .write      = imx_uart_console_write,
       .device     = uart_console_device,
       .setup      = imx_uart_console_setup,
       .exit       = imx_uart_console_exit,
       .flags      = CON_PRINTBUFFER,
       .index      = -1,
       .data       = &imx_uart_uart_driver,
   };
   Source: Pollux | drivers/tty/serial/imx.c, lines 2181–2190.

.. END:code:0:6:5

.. START:note:0:6:6

.. note::

   |  Do not copy an earlycon MMIO address or access width from another SoC. On TI, 8250 early-console variants have different setup and register access conventions. For early failures, verify the exact binding, address, register spacing and bootloader initialization first.

.. END:note:0:6:6

.. START:section:0:7
PHYTEC console selection: NXP examples
======================================

.. END:section:0:7

.. START:main_content:0:7
The device-tree alias connects a serial index to a controller; the driver provides the device-name prefix. The source-derived expected tty name should always be checked on the running target.

.. END:main_content:0:7

Segin: UART1 → ttymxc0
----------------------

.. START:code:0:7:1

.. code-block:: console

   
       chosen {
           stdout-path = &uart1;
       };
   Source: DOC07 / Segin | arch/arm/boot/dts/imx6ul-phytec-phycore-som.dtsi:14–17.

.. END:code:0:7:1

.. START:code:0:7:2

.. code-block:: console

   &uart1 {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_uart1>;
       status = "okay";
   };
   Source: DOC07 / Segin | arch/arm/boot/dts/imx6ul-phytec-phycore-som.dtsi:116–120.

.. END:code:0:7:2

The SoC file imx6ul.dtsi:35 defines serial0 = &uart1. This yields expected /dev/ttymxc0 with the i.MX driver. PHYTEC Segin BSP documentation identifies UART1 as the standard console. Example boot argument: console=ttymxc0,115200n8.

Pollux: UART1 → ttymxc0
-----------------------

.. START:code:0:7:5

.. code-block:: console

       chosen {
           stdout-path = &uart1;
       };
   Source: DOC07 / Pollux | arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts:20–22.

.. END:code:0:7:5

.. START:code:0:7:6

.. code-block:: console

   &uart1 {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_uart1>;
       status = "okay";
   };
   Source: DOC07 / Pollux | arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts:374–378.

.. END:code:0:7:6

The SoC file imx8mp.dtsi:39 defines serial0 = &uart1. Pollux uses UART1 for the console; UART2 is a separate enabled controller (board DTS:413–420) with RS-232/RS-485 hardware on the carrier. Do not mistake a data-interface connector for the console USB bridge.

.. START:note:0:7:8

.. note::

   |  The source DTS does not prove the installed DTB or bootargs are identical. Segin .config is missing; Pollux console configuration is confirmed in the exported .config.

.. END:note:0:7:8

.. START:section:0:8
PHYTEC console selection: TI examples
=====================================

.. END:section:0:8

Wega: UART0
-----------

.. START:code:0:8:1

.. code-block:: console

   &uart0 {
       pinctrl-names = "default";
       pinctrl-0 = <&uart0_pins>;
       status = "okay";
   };
   Source: DOC07 / Wega | arch/arm/boot/dts/am335x-wega.dtsi:197–201.

.. END:code:0:8:1

am33xx.dtsi:27 defines serial0 = &uart0. With the 8250 OMAP driver, the expected name is ttyS0. The source tree also contains omap-serial.c, which supports the legacy ttyO naming. Since Wega .config is absent, verify which driver and console argument are used before changing them. No stdout-path was found in the supplied Wega board hierarchy.

Lyra: MAIN_UART0 → ttyS2
------------------------

.. START:code:0:8:4

.. code-block:: console

       aliases {
           serial2 = &main_uart0;
           serial3 = &main_uart1;
           mmc1 = &sdhci1;
   Source: DOC07 / Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts:22–25.

.. END:code:0:8:4

.. START:code:0:8:5

.. code-block:: console

   &main_uart0 {
       pinctrl-names = "default";
       pinctrl-0 = <&main_uart0_pins_default>;
       status = "okay";
   };
   Source: DOC07 / Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts:444–448.

.. END:code:0:8:5

serial2 = &main_uart0 maps MAIN_UART0 to expected ttyS2, not ttyS0. The supplied Lyra .config enables SERIAL_8250 and SERIAL_8250_OMAP. PHYTEC documentation confirms the standard console at X49 uses ttyS2 (PHYTEC AM62x UART guide). No stdout-path was found in the supplied Lyra board DTS hierarchy; inspect the live tree and bootargs.

DOC10 Lyra drivers/tty/serial/8250/8250_omap.c:1446 registers an 8250 port; 8250_core.c:670,700 use the ttyS prefix.

.. START:note:0:8:7

.. note::

   |  Lyra MAIN_UART1 is marked as potentially used by TIFS firmware in the board DTS:450–455. Confirm firmware ownership before using ttyS3 for any data test.

.. END:note:0:8:7

.. START:section:0:9
Kernel configuration and runtime identification
===============================================

.. END:section:0:9

.. START:main_content:0:9
Console support must be available early enough during boot. The regular UART driver and its console feature should be built in for a boot console, rather than relying on a module loaded later. Check the actual BSP build configuration and kernel command line.

.. END:main_content:0:9

.. START:table:0:9:0

.. csv-table:: Table 7. Verified kernel console configuration
   :header: "Kernel option", "Pollux export", "Lyra export"
   :align: center
   :class: align-center

   "CONFIG_PRINTK", "y", "y"
   "CONFIG_SERIAL_EARLYCON", "y", "y"
   "CONFIG_SERIAL_IMX", "y", "not required"
   "CONFIG_SERIAL_IMX_CONSOLE", "y", "not required"
   "CONFIG_SERIAL_IMX_EARLYCON", "y", "not required"
   "CONFIG_SERIAL_8250", "y", "y"
   "CONFIG_SERIAL_8250_CONSOLE", "y", "y"
   "CONFIG_SERIAL_8250_OMAP", "not required", "y"

.. END:table:0:9:0

DOC10 / Pollux and Lyra .config. Segin and Wega .config not supplied; inspect matching serial Kconfig and BSP configuration.

.. START:code:0:9:2

.. code-block:: bash

   # Target Linux (not Ubuntu host):
   $ uname -r
   $ tr -d "\0" </proc/device-tree/model; echo
   $ cat /proc/cmdline
   $ cat /sys/class/tty/console/active
   $ cat /proc/consoles
   $ for f in /proc/device-tree/chosen/stdout-path \
            /proc/device-tree/aliases/serial*; do
       [ -r "$f" ] && { printf "%s: " "$f"; tr -d "\0" < "$f"; echo; }
   done
   $ ls -l /dev/ttymxc* /dev/ttyS* /dev/ttyO* 2>/dev/null
   $ dmesg | grep -Ei 'console|tty|serial|uart'

.. END:code:0:9:2

Compare the command line, active console, aliases and actual driver messages. A /dev/ttyS entry can exist without a usable physical port. Inspect sysfs device/driver links and the corresponding DT node. If /proc/config.gz is available, use zcat and grep for SERIAL options; otherwise consult the matching BSP build .config.

.. START:section:0:10
Userspace login and console ownership
=====================================

.. END:section:0:10

.. START:main_content:0:10
Kernel console output and interactive login are separate. The kernel prints messages through its console driver. A userspace getty opens a tty, establishes terminal settings and starts login. On systemd-based images, systemd-getty-generator can create serial-getty services for eligible kernel consoles (systemd-getty-generator documentation). Other images may use an init configuration instead.

.. END:main_content:0:10

.. START:code:0:10:0

.. code-block:: bash

   # Target: identify init and active console
   $ ps -p 1 -o comm=
   $ cat /sys/class/tty/console/active
   # Example for Lyra, replace ttyS2 with the actual console:
   $ systemctl status serial-getty@ttyS2.service
   $ journalctl -b -u serial-getty@ttyS2.service
   $ systemctl cat serial-getty@ttyS2.service

.. END:code:0:10:0

If a login prompt is required and the selected tty is safe for login, use systemctl start serial-getty@ttyS2.service on a systemd image. Enable it persistently only when required by the BSP design. Some images automatically generate the service. Do not weaken authentication or assume root login is permitted.

Free a separate data UART for testing
-------------------------------------

.. START:code:0:10:3

.. code-block:: bash

   # Example: Pollux UART2 (not its normal console)
   $ DEV=/dev/ttymxc1
   $ sudo fuser -v "$DEV"
   $ systemctl status serial-getty@ttymxc1.service
   # Only if that service exists and this port is not a console:
   $ sudo systemctl stop serial-getty@ttymxc1.service

.. END:code:0:10:3

Also check application daemons and kernel console ownership. Stopping getty does not remove a kernel console. If a service was stopped temporarily, restore its previous state after testing. Do not use a production or active console tty for arbitrary binary tests.

.. START:note:0:10:5

.. note::

   |  A visible login prompt with no echo may indicate RX wiring, flow control, terminal settings or authentication issues. An absent prompt with working kernel logs is usually a later boot/userspace issue, not proof of UART hardware failure.

.. END:note:0:10:5

.. START:section:0:11
Practical test: two endpoints and loopback
==========================================

.. END:section:0:11

.. START:main_content:0:11
Choose an enabled, electrically verified, unused data port. Pollux UART2 is a useful source-based example; select its documented RS-232 hardware mode before using an RS-232 adapter. For other boards, confirm the connector, firmware ownership and transceiver mode from the matching manual.

.. END:main_content:0:11

.. START:image:0:11:0

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Two-endpoint test checks both directions; a local TX–RX loopback checks only the selected endpoint and wiring path.

.. END:image:0:11:0

|

.. START:code:0:11:1

.. code-block:: bash

   # Target: configure only the verified non-console port
   $ DEV=/dev/ttymxc1
   $ stty -F "$DEV" raw 115200 cs8 -parenb -cstopb \
       -crtscts -ixon -ixoff -echo
   # Target terminal A: receive for 15 seconds
   $  timeout 15 cat "$DEV"
   # Host: use picocom on the corresponding adapter; send HELLO.
   # Target terminal B: transmit to host
   $ printf "PHYTEC UART TX test\r\n" > "$DEV"

.. END:code:0:11:1

Observe the received text at each endpoint. For a local logic or RS-232 loopback, power down and connect TX to RX at the correctly identified interface, then power up and repeat. Do not short two outputs or loop RS-485 A to B. Disable local echo to avoid mistaking displayed keystrokes for returned data.

.. START:note:0:11:3

.. note::

   |  Expected result: the peer receives the exact transmitted message. No actual test result is claimed. A timeout exit is normal when the receive command reaches its limit.

.. END:note:0:11:3

.. START:section:0:12
Practical test: bytes, counters and waveform
============================================

.. END:section:0:12

.. START:main_content:0:12
Text tests prove basic communication but can hide framing, corruption or line-discipline problems. For a more repeatable test, send a known binary pattern over a correctly configured raw data port and compare what returns from a verified local loopback.

.. END:main_content:0:12

.. START:code:0:12:0

.. code-block:: bash

   # Target, root or appropriate serial-device permission:
   # Use only a dedicated data port with a verified TX-RX loopback.
   $ DEV=/dev/ttymxc1
   $ printf "\125\252\000\377PHYTEC" > /tmp/uart-tx.bin
   $ (timeout 5 dd if="$DEV" of=/tmp/uart-rx.bin bs=1 count=10 \
     status=none) &
   $ RX_PID=$!
   $ sleep 1
   $ cat /tmp/uart-tx.bin > "$DEV"
   $ wait "$RX_PID"
   $ wc -c /tmp/uart-tx.bin /tmp/uart-rx.bin
   $ cmp /tmp/uart-tx.bin /tmp/uart-rx.bin && echo PASS
   $ od -An -tx1 /tmp/uart-rx.bin

.. END:code:0:12:0

The pattern contains four binary bytes and six ASCII bytes. A successful run receives exactly ten bytes; cmp reports equality. The test assumes GNU-compatible timeout/dd and the raw port setup described in the UART testing procedure. If utilities are absent, use the BSP-provided serial test tool instead. Repeat and record failures; stale data may require clearing the receive queue using an approved test utility.

Inspect interrupts and physical signaling
-----------------------------------------

.. START:code:0:12:3

.. code-block:: bash

   $ cat /proc/interrupts | grep -Ei "uart|serial|ttymxc|ttyS"
   $ cat /proc/tty/driver/serial 2>/dev/null
   $ dmesg | grep -Ei "uart|serial|overrun|frame|parity"

.. END:code:0:12:3

Compare counters before and after traffic if exposed; names and statistics differ by driver. Use a voltage-compatible oscilloscope or logic analyzer to inspect idle level, bit time and waveform on documented test points. At 115200 baud the theoretical bit time is 8.68 microseconds. For RS-485 use appropriate differential measurement and bus termination; avoid unsafe scope ground connections.

.. START:section:0:13
Troubleshooting: isolate the failing layer
==========================================

.. END:section:0:13

.. START:main_content:0:13
Work from the last successful stage instead of changing several settings at once. Capture the original log, board model, boot media and configuration before editing anything.

.. END:main_content:0:13

.. START:table:0:13:0

.. csv-table:: Table 8. UART console and communication troubleshooting
   :header: "Symptom", "Likely causes and next check"
   :align: center
   :class: align-center

   "No output at all", "Wrong host port/channel, cable, board power, wrong electrical interface, bootloader silent or boot failure. Check USB enumeration and confirmed hardware console."
   "Garbled output", "Baud/framing mismatch, signal-level mismatch, poor ground or clock error. Verify settings and measure bit time if safe."
   "Bootloader visible, Linux silent", "Wrong console=, DTB, alias, driver config or clock/pinmux; earlycon may be absent. Use recovery or inspect logs via SSH."
   "Early logs then silence", "Normal console driver not registered, wrong tty name, probe failure or later boot hang. Check dmesg and active console."
   "Kernel logs, no login", "getty not started, rootfs/init problem or authentication policy. Inspect init and service logs."
   "TX works, RX fails", "Crossed or disconnected wire, wrong RX mux/daisy, receiver disabled or flow control."
   "Intermittent byte loss", "FIFO overrun, incorrect flow control, CPU load, noise or RS-485 timing."
   "Port busy / denied", "Permissions or another process owns tty. Check groups and fuser."
   "RS-485 no reply", "Mode, direction enable, differential wiring, termination or protocol settings. Review board jumpers and driver RS-485 support."

.. END:table:0:13:0

.. START:warning:0:13:1

.. warning::

   |  Do not use devmem to alter UART or pinctrl registers while a driver owns the device. Avoid blind changes to bootargs, clocks and pad values. Keep a known-good boot medium and alternate access path.

.. END:warning:0:13:1

.. START:section:0:14
Verification checklist and references
=====================================

.. END:section:0:14

Record each test before marking it complete
-------------------------------------------

.. START:table:0:14:1

.. csv-table:: Table 9. UART test evidence checklist
   :header: "Check", "Evidence to capture"
   :align: center
   :class: align-center

   "Board, revision and BSP", "Model, uname -r, bootloader version"
   "Host serial link", "USB device identity and terminal settings"
   "Bootloader / Linux", "Boot log, /proc/cmdline, /proc/consoles"
   "Console device mapping", "Live DT alias, driver binding and tty name"
   "Login", "Getty status and successful authorized login"
   "Separate UART test", "Port, interface mode, TX/RX test and cmp result"
   "Recovery", "Original configuration and rollback procedure"

.. END:table:0:14:1

Primary references
------------------

| DOC07_Clock_References.zip: board and SoC DTS/DTSI sources cited above.
| DOC10_UART_References.zip: serial driver, Kconfig, serial-console.rst and kernel-parameters.txt.
| DOC11_UART_Pinmux_References.zip: pinctrl source and board pin mappings. See Documents 04–06, 10 and 11 for board hardware and driver background.

Supplementary official references
---------------------------------

`systemd-getty-generator <https://www.freedesktop.org/software/systemd/man/latest/systemd-getty-generator.html>`_

`PHYTEC AM62x UART guide <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/interfaceguides/uart.html>`_

`PHYTEC Segin BSP UART reference <https://www.phytec.de/cdocuments/?doc=NYBPN>`_ ; hardware reference: `Segin hardware reference <https://www.phytec.de/cdocuments/?doc=qgDMHg>`_

`PHYTEC Pollux BSP UART reference <https://phytec.github.io/doc-bsp-yocto/bsp/imx8/imx8mp/pd26.1.1_nxp.html>`_

`PHYTEC Wega kit <https://www.phytec.in/en/produkte/development-kits/phyboard-wega-kit/>`_

`PHYTEC Lyra bootloader guide <https://docs.phytec.com/projects/yocto-phycore-am62x/en/latest/bootingessentials/configuringTheBootloader.html>`_

.. START:note:0:14:4

.. note::

   |  Verification limits: source and documentation review only. The installed bootloader configuration, root filesystem, actual console settings, physical wiring, UART test results and board measurements have not been verified. Segin/Wega .config files were unavailable. Supplementary online references may describe different BSP releases; use the matching board revision and release.

.. END:note:0:14:4
