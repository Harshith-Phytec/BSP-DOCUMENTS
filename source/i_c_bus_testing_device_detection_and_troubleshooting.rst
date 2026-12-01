.. _i-c-bus-testing-device-detection-and-troubleshooting:

=====================================================
I²C Bus Testing, Device Detection and Troubleshooting
=====================================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:main_content:0:0
Identify SDA/SCL idle states and signal quality; calculate pull-up limits; map logical bus numbers to hardware; use i2c-tools with appropriate permissions and safety checks; interpret ACK, NACK and errors; inspect actual controller recovery implementations; record reproducible test evidence.

.. END:main_content:0:0

Guide map
---------

.. START:table:0:0:1

.. csv-table:: Table 2. I²C bus testing learning topics
   :header: "Topic group", "Learning path"
   :align: center
   :class: align-center

   "Electrical checks", "Electrical operation, pull-ups and physical measurement"
   "Adapter identification", "Adapter numbering, board examples and kernel inspection"
   "Bus testing", "Device detection, tool commands and safe EEPROM read"
   "Fault diagnosis", "Waveforms, error codes and stuck-bus recovery"
   "Verification", "Diagnostic workflow, test record and references"

.. END:table:0:0:1

.. START:note:0:0:2

.. note::

   |  Source-based guide; no target board, oscilloscope or actual transaction logs were supplied. All diagrams and example outputs are illustrative. Documents 13 and 14 explain controller internals and device tree integration.

.. END:note:0:0:2

.. START:section:0:1
Electrical operation: what a healthy bus looks like
===================================================

.. END:section:0:1

.. START:main_content:0:1
I²C uses two shared signals, serial data (SDA) and serial clock (SCL). The participants normally use open-drain outputs: they actively sink current to produce a low level and release the line for a pull-up resistor to bring it high. A high level is not an actively driven logic output in ordinary I²C operation. The two lines normally rest high while the bus is idle.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Conceptual electrical and protocol path. Pull-ups connect each line to the verified bus rail.

.. END:image:0:1:0

|

.. START:table:0:1:1

.. csv-table:: Table 3. I²C electrical observations and interpretations
   :header: "Observation", "Interpretation"
   :align: center
   :class: align-center

   "Both lines high at idle", "Expected on a powered, released bus; does not prove a target is present."
   "SDA low during ninth clock", "ACK from receiver; for the final read byte the controller normally sends NACK."
   "SCL low for an extended period", "Possible clock stretching, short, unpowered device or bus fault."
   "SDA permanently low", "Possible incomplete transaction or electrical fault."
   "High level below expected rail", "Check pull-up rail, leakage, level translator and connected devices."

.. END:table:0:1:1

.. START:warning:0:1:2

.. warning::

   |  Never connect a 5 V pull-up to a 1.8 V or 3.3 V-only SoC pad. Confirm the assembled board revision, I/O rail, level translator and common ground before connecting any external device.

.. END:warning:0:1:2

.. START:section:0:2
Pull-up resistors and bus timing
================================

.. END:section:0:2

.. START:main_content:0:2
Pull-up resistance is a trade-off. A smaller resistor charges bus capacitance faster but requires greater sink current when low. A larger resistor reduces current but can cause a slow rising edge. The total bus capacitance includes pads, PCB traces, connectors, cables and measurement probes.

.. END:main_content:0:2

Calculate an acceptable resistance range
----------------------------------------

For a simple RC bus, the 30%–70% rise time is approximately tr = 0.8473 × Rp × Cb. The maximum pull-up resistance is Rp(max) = tr(max) / (0.8473 × Cb). The minimum is Rp(min) = (Vpullup − VOL(max)) / IOL, using the weakest participating device’s guaranteed sink capability. Check every device and the applicable I²C mode.

.. START:table:0:2:1

.. csv-table:: Table 4. Pull-up resistance and rise-time calculation example
   :header: "Example parameter", "Value"
   :align: center
   :class: align-center

   "Bus rail / VOL / sink current", "3.3 V / 0.4 V / 3 mA (assumed)"
   "Bus capacitance", "100 pF (assumed)"
   "Standard-mode rise limit", "1000 ns at up to 100 kHz"
   "Fast-mode rise limit", "300 ns at up to 400 kHz"
   "Minimum Rp", "(3.3 − 0.4) / 0.003 ≈ 967 Ω"
   "Maximum Rp at 400 kHz", "300 ns / (0.8473 × 100 pF) ≈ 3.54 kΩ"
   "Illustrative 2.2 kΩ", "tr ≈ 186 ns; sink current ≈ 1.32 mA at VOL = 0.4 V"
   "Illustrative 4.7 kΩ", "tr ≈ 398 ns; fails this assumed 300 ns limit"

.. END:table:0:2:1

Timing limits and RC model: NXP UM10204, I²C-bus specification and user manual. Values above are engineering examples, not PHYTEC resistor measurements.

.. START:image:0:2:3

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Conceptual RC rise-time comparison. The 30% and 70% levels define the rise-time measurement.

.. END:image:0:2:3

|

Parallel pull-ups combine as 1/Rtotal = 1/R1 + 1/R2 + … . Two 4.7 kΩ resistors on the same line give about 2.35 kΩ. Check the carrier and add-on board together. Do not install a second pair blindly.

.. START:section:0:3
Physical connection and measurement
===================================

.. END:section:0:3

.. START:main_content:0:3
Begin with a non-critical expansion interface and a known compatible target. On Pollux, X6 exposes I²C2: SDA on pin 11 and SCL on pin 13; the supplied hardware manual identifies nominal 3.3 V signals. This is a shared carrier bus, not an isolated test bus. The actual EEPROM and LED controller already occupy addresses. Use an isolated approved test fixture for raw experiments.

.. END:main_content:0:3

.. START:table:0:3:0

.. csv-table:: Table 5. Physical I²C connection and measurement checks
   :header: "Connection / check", "Procedure"
   :align: center
   :class: align-center

   "SDA", "Connect SDA to SDA; it is not crossed like UART."
   "SCL", "Connect SCL to SCL; observe the shared clock."
   "Ground", "Connect reference ground; verify connector pinout."
   "Supply", "Use only the target-rated supply, with correct power sequencing."
   "Pull-ups", "Check fitted components and actual voltage domain."
   "Probe", "Use a suitable high-impedance scope/logic analyzer input and short ground connection."

.. END:table:0:3:0

Measurement order
-----------------

With power removed, inspect wiring and connector orientation. Use resistance/continuity mode only on an unpowered board; parallel paths can distort the reading. Power the board using its specified supply. Check the bus rail and idle voltages with a meter, then use an oscilloscope to measure actual rise/fall time and SCL timing during an approved transaction. A multimeter cannot show protocol timing.

A logic analyzer decodes addresses and data, but its digital threshold may hide marginal edges. Configure its threshold for the actual voltage domain. An oscilloscope shows the analog voltage, ringing and rise time. Use both when debugging an intermittent NACK.

.. START:warning:0:3:2

.. warning::

   |  Do not attach a grounded bench-scope clip to an arbitrary signal or non-ground node. Verify ground references and voltage ratings. Do not hot-plug a non-hot-plug-rated bus or deliberately short SDA/SCL.

.. END:warning:0:3:2

Hardware reference: supplied Pollux hardware manual L-1009e.A3, expansion connector X6; PBA-C-17 schematic and Schedule 2 Documents 04–06.

.. START:section:0:4
Identify the Linux adapter before testing
=========================================

.. END:section:0:4

.. START:main_content:0:4
A SoC controller number, DTS label and Linux adapter number are different identifiers. Linux can assign an adapter number from a device-tree alias, or dynamically when no fixed alias is used. A multiplexer may add additional logical adapters; therefore the same physical controller can be represented by several logical buses.

.. END:main_content:0:4

.. START:code:0:4:0

.. code-block:: bash

   $ uname -r
   $ tr -d "\0" </proc/device-tree/model; echo
   $ i2cdetect -l
   $ ls -l /dev/i2c-* 2>/dev/null
   $ for a in /sys/class/i2c-adapter/i2c-*; do
       [ -e "$a" ] || continue
       echo "=== $a ==="
       cat "$a/name"
       readlink -f "$a/device"
       if [ -e "$a/of_node" ]; then
           readlink -f "$a/of_node"
       elif [ -e "$a/device/of_node" ]; then
           readlink -f "$a/device/of_node"
       fi
   done

.. END:code:0:4:0

Run on the target board, not on the Ubuntu host. i2cdetect -l lists adapters without probing target addresses. The sysfs path identifies the device behind the logical adapter. For mux channels inspect mux_device and channel-* links under /sys/bus/i2c/devices. The name string alone may not uniquely identify a controller.

Read device-tree aliases without binary noise
---------------------------------------------

.. START:code:0:4:3

.. code-block:: bash

   $ for f in /proc/device-tree/aliases/i2c*; do
       [ -f "$f" ] || continue
       printf "%s: " "${f##*/}"
       tr -d "\0" < "$f"; echo
   done

.. END:code:0:4:3

.. START:note:0:4:4

.. note::

   |  An alias is a source-derived expectation, not a runtime measurement. Always compare with the live board because bootloader-selected DTBs, overlays and kernel versions can differ.

.. END:note:0:4:4

.. START:section:0:5
Actual PHYTEC bus and device reference map
==========================================

.. END:section:0:5

.. START:table:0:5:0

.. csv-table:: Table 6. PHYTEC I²C adapter and device reference map
   :header: "Board / controller", "Expected adapter", "Selected device / rate"
   :align: center
   :class: align-center

   "Segin I2C1", "i2c-0", "24C32 0x52; 100 kHz"
   "Pollux I2C2", "i2c-1", "24C02 0x51; 400 kHz"
   "Wega I2C0", "i2c-0", "24C32 0x52; 400 kHz"
   "Lyra MAIN_I2C1", "Discover live number", "24C02 0x51; 100 kHz"

.. END:table:0:5:0

The selected EEPROM examples are described in the supplied sources; they are not proof of physical population or successful response. Lyra MAIN_I2C0 has alias i2c0, but the supplied Lyra carrier example has no explicit MAIN_I2C1 alias in its board DTS. Do not assume its adapter number.

Source navigation
-----------------

.. START:table:0:5:3

.. csv-table:: Table 7. PHYTEC I²C device tree source references
   :header: "Board", "DTS references (relative to kernel root)"
   :align: center
   :class: align-center

   "Segin", "arch/arm/boot/dts/imx6ul.dtsi:29; imx6ul-phytec-phycore-som.dtsi:96–110"
   "Pollux", "arch/arm64/boot/dts/freescale/imx8mp.dtsi:31; imx8mp-phyboard-pollux-rdk.dts:239–253"
   "Wega", "arch/arm/boot/dts/am33xx.dtsi:24; am335x-phycore-som.dtsi:136–157; am335x-wega-rdk.dts:17–19"
   "Lyra", "arch/arm64/boot/dts/ti/k3-am62-phycore-som.dtsi:22,251–258; k3-am625-phyboard-lyra-rdk.dts:323–365"

.. END:table:0:5:3

Critical buses are not test fixtures
------------------------------------

Pollux I2C1 includes the PCA9450C at 0x25; Wega I2C0 includes TPS65910 at 0x2D; Lyra MAIN_I2C0 includes TPS65219 at 0x30. These PMICs control system power rails. Segin I2C1 also contains onboard devices. Avoid broad scans, register dumps, forced access or experimental writes on these buses. Even a carrier expansion bus may share active kernel clients.

.. START:note:0:5:5

.. note::

   |  Use the existing bound driver interfaces for onboard devices. Test raw commands only on a documented, approved isolated bus with known targets.

.. END:note:0:5:5

.. START:section:0:6
Kernel support and non-invasive device inspection
=================================================

.. END:section:0:6

.. START:main_content:0:6
The controller driver registers an i2c_adapter with the I²C core. The optional i2c-dev character driver creates the userspace access path /dev/i2c-N. A missing character device does not necessarily mean the controller is missing. Kernel client drivers can operate without i2c-dev.

.. END:main_content:0:6

.. START:code:0:6:0

.. code-block:: bash

   # Target: identify kernel support if exported
   $ zcat /proc/config.gz 2>/dev/null | grep -E \
   "^CONFIG_(I2C|I2C_CHARDEV|I2C_IMX|I2C_OMAP|EEPROM_AT24)="
   # If /proc/config.gz is absent, inspect the matching build .config.
   $ ls /sys/class/i2c-adapter/
   $ ls -l /sys/bus/i2c/devices/
   $ dmesg | grep -Ei "i2c|at24|pinctrl|timeout|defer"
   # If modular and available, with permission:
   $ sudo modprobe i2c-dev
   # Debian target only, if package installation is approved:
   $ sudo apt install i2c-tools

.. END:code:0:6:0

On a Yocto image, include i2c-tools in the image recipe or local development configuration, then rebuild the image if it is not already installed. Use the BSP-supported package mechanism. Do not install host packages and expect the embedded target to gain them.

Inspect a registered client
---------------------------

.. START:code:0:6:3

.. code-block:: bash

   # Pollux expected example; verify N=1 first
   $ N=1
   $ C=/sys/bus/i2c/devices/$N-0051
   $ [ -d "$C" ] && cat "$C/name"
   $ ls -l "$C/of_node" "$C/driver" 2>/dev/null
   $ [ -r "$C/modalias" ] && cat "$C/modalias"

.. END:code:0:6:3

N-0051 is an I²C client on adapter N at hexadecimal address 0x51. A client directory proves Linux has instantiated a device description, not necessarily a working physical device. A driver link shows binding; a successful known read or functional test provides stronger evidence. Pollux and Lyra configurations in DOC13 include I2C_CHARDEV=y; Segin/Wega build configurations were not supplied.

.. START:section:0:7
Device detection using i2cdetect
================================

.. END:section:0:7

.. START:main_content:0:7
A scan is an active sequence of bus transactions, not a passive inventory. I²C has no universally safe discovery transaction. i2cdetect typically uses SMBus quick or receive-byte probes depending on the address and adapter. Certain chips can misinterpret these commands, so choose a documented safe target and narrow range only after approval.

.. END:main_content:0:7

.. START:code:0:7:0

.. code-block:: bash

   # Non-invasive: adapter listing and capability flags
   $ i2cdetect -l
   $ i2cdetect -F N
   # Replace N with the confirmed test adapter.
   # Isolated fixture only, known safe address 0x50:
   $ i2cdetect N 0x50 0x50

.. END:code:0:7:0

The command without -y allows the normal confirmation prompt. Read the installed man page and verify the target supports the probing operation. The -F operation queries adapter capabilities, not target presence. The sample range is not an assertion that 0x50 is free on a PHYTEC board.

.. START:code:0:7:2

.. code-block:: console

   Illustrative scan fragment (not measured):
        0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
   50: 50 -- UU -- -- -- -- -- -- -- -- -- -- -- -- --

.. END:code:0:7:2

.. START:table:0:7:3

.. csv-table:: Table 8. I²C scan display interpretation
   :header: "Display", "Meaning"
   :align: center
   :class: align-center

   "50", "Probe at address 0x50 returned a response; no chip identification implied."
   "--", "The probe did not detect a device; may be absent, asleep or incompatible with the probe."
   "UU", "Address was not probed because a kernel driver is using it."
   "Blank cell", "Not scanned, e.g. outside the requested range."

.. END:table:0:7:3

A 7-bit address is written as 0x52, not 0xA4 or 0xA5. The address byte on the wire is (0x52 << 1) plus the read/write bit. Some analyzers display the byte and others display the 7-bit address. A mismatch here is a common beginner error.

.. START:warning:0:7:5

.. warning::

   |  Do not use -f, -a, -q or -r to bypass restrictions or change probe types unless a specific device procedure explicitly requires it. Never scan an active PMIC bus for experimentation.

.. END:warning:0:7:5

Reference: Debian i2cdetect(8), `Debian i2cdetect(8) <https://manpages.debian.org/trixie/i2c-tools/i2cdetect.8.en.html>`_

.. START:section:0:8
Read, write and combined-message tools
======================================

.. END:section:0:8

.. START:main_content:0:8
Raw commands are for an approved, isolated, unbound test target whose datasheet defines the register protocol. The examples below use symbolic N and an assumed test device address 0x50; substitute the actual adapter/address only after verification. Do not use them on the PHYTEC onboard EEPROM or PMIC.

.. END:main_content:0:8

.. START:table:0:8:0

.. csv-table:: Table 9. I²C userspace utility functions
   :header: "Utility", "Function"
   :align: center
   :class: align-center

   "i2cget", "Read a byte or word using a supported SMBus/I²C protocol."
   "i2cset", "Write a register or block, potentially changing device state."
   "i2ctransfer", "Send one or more messages in one I²C transfer; useful for repeated START."
   "i2cdump", "Read many register locations; may trigger side effects. Avoid blind dumps."

.. END:table:0:8:0

.. START:code:0:8:1

.. code-block:: bash

   # EXAMPLES ONLY: compatible isolated register-based test target
   # Read byte from an approved 8-bit register 0x10:
   $ i2cget N 0x50 0x10 b
   # Combined write of register pointer then 1-byte read:
   $ i2ctransfer N w1@0x50 0x10 r1
   # WRITE EXAMPLE: only a documented writable scratch register
   # and approved value; not for EEPROM or PMIC:
   # i2cset N 0x50 0x10 0x01 b

.. END:code:0:8:1

The first read uses SMBus byte-data semantics. The combined transfer sends a write message and read message without an intervening STOP, where supported. A device using a 16-bit register pointer instead requires two pointer bytes in the correct order. A word-mode SMBus read can have different byte ordering from the target datasheet.

Before issuing a write, know the register permissions, reserved bits, side effects, valid value range and recovery path. Read-only operations can also clear interrupt flags or change an internal address pointer. Never force raw access to a bound client. Kernel driver and userspace transactions may interfere even if a command appears to succeed.

.. START:warning:0:8:3

.. warning::

   |  For real board testing, prefer a bound driver interface. Do not use i2cset on boot EEPROMs, board identification data or regulator registers.

.. END:warning:0:8:3

References: Debian i2cget(8), i2cset(8), i2ctransfer(8); DOC13 Documentation/i2c/dev-interface.rst.

.. START:section:0:9
Safe onboard EEPROM verification
================================

.. END:section:0:9

.. START:main_content:0:9
A safer practical example on all four PHYTEC boards is an existing EEPROM bound to the AT24 driver. Linux exposes an EEPROM through the NVMEM subsystem when configured. This avoids bypassing the driver, preserves locking and uses the chip-specific addressing implementation. Do not write board-identification EEPROM contents.

.. END:main_content:0:9

.. START:code:0:9:0

.. code-block:: bash

   # Target: list NVMEM providers and their backing devices
   $ for d in /sys/bus/nvmem/devices/*; do
       [ -e "$d" ] || continue
       printf "%s -> " "$d"
       readlink -f "$d"
   done
   # Confirm provider belongs to selected N-0051 or N-0052.
   # Set P to the exact verified provider path (not a wildcard).
   # P=/sys/bus/nvmem/devices/<verified-provider>/nvmem
   # With approved read access, only read a small sample:
   # sudo hexdump -C -n 16 "$P"

.. END:code:0:9:0

Some BSPs expose a legacy eeprom binary attribute under the client directory; inspect the existing sysfs entries. Permissions may require root. Do not loosen system-wide permissions or publish board serial numbers/calibration data. A provider can return binary content containing private identifiers. Record only read success and relevant non-sensitive bytes.

What the source confirms
------------------------

.. START:code:0:9:3

.. code-block:: c

       nvmem_config.read_only = !writable;
       nvmem_config.root_only = !(flags & AT24_FLAG_IRUGO);
       nvmem_config.owner = THIS_MODULE;
   Source: Pollux | drivers/misc/eeprom/at24.c, lines 733–735.

.. END:code:0:9:3

.. START:code:0:9:4

.. code-block:: c

       pm_runtime_enable(dev);
   
       at24->nvmem = devm_nvmem_register(dev, &nvmem_config);
       if (IS_ERR(at24->nvmem)) {
           pm_runtime_disable(dev);
           if (!pm_runtime_status_suspended(dev))
   Source: Pollux | drivers/misc/eeprom/at24.c, lines 757–762.

.. END:code:0:9:4

The AT24 driver registers NVMEM and configures writability and access policy. A successful 16-byte read exercises the actual controller transfer through the driver. An all-0xFF read can be valid erased data; it does not by itself prove a fault. Compare only against approved reference data.

.. START:note:0:9:6

.. note::

   |  No actual EEPROM contents or read results were supplied. The procedure above is an inspection/read-only example, not a measured pass result.

.. END:note:0:9:6

.. START:section:0:10
Waveform diagnosis: address and acknowledge
===========================================

.. END:section:0:10

.. START:main_content:0:10
Use an approved transaction as a trigger. Observe SCL and SDA together. A START is SDA falling while SCL is high; STOP is SDA rising while SCL is high. Ordinary data changes while SCL is low and is sampled while high. Each byte has eight data bits followed by an acknowledgement clock.

.. END:main_content:0:10

.. START:image:0:10:0

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Conceptual address phase for 7-bit 0x52, write direction, followed by ACK. START and STOP are outside this excerpt; not a measured trace.

.. END:image:0:10:0

|

.. START:table:0:10:1

.. csv-table:: Table 10. I²C waveform verification checklist
   :header: "Check", "Expected observation"
   :align: center
   :class: align-center

   "Address bits", "0x52 = binary 1010010, MSB first. The write address byte is 0xA4."
   "ACK clock", "Receiver pulls SDA low during ninth clock. SDA high denotes NACK."
   "Read ending", "Controller generally NACKs the last read byte before STOP. This is normal."
   "Clock rate", "100 kHz has nominal 10 µs period; 400 kHz has nominal 2.5 µs period."
   "Repeated START", "No STOP between pointer write and subsequent read."
   "Clock stretching", "Target may extend SCL low; verify permitted duration and driver timeout."

.. END:table:0:10:1

If SCL is absent during a requested transaction, inspect adapter selection, driver binding, clock and pinctrl. If clocks appear but address NACKs, check target power, address straps and physical routing. If the address ACKs but data NACKs, check the register protocol, write protection and device readiness. If a trace looks electrically marginal, reduce test speed only through an approved BSP configuration change and investigate capacitance/pull-ups.

.. START:section:0:11
From userspace errors to driver status registers
================================================

.. END:section:0:11

.. START:main_content:0:11
Linux reports negative errno values from the controller transfer. Different drivers can map the same electrical event to different codes. An error message is a clue, not a complete diagnosis. Inspect dmesg and the corresponding waveform; never conclude that the chip is defective based only on a return code.

.. END:main_content:0:11

.. START:table:0:11:0

.. csv-table:: Table 11. I²C error codes and diagnostic actions
   :header: "Error / symptom", "Likely meaning and action"
   :align: center
   :class: align-center

   "ENXIO", "Address or transfer NACK on some drivers; verify target power and address."
   "EREMOTEIO", "Remote I/O failure; the TI driver maps NACK to this code."
   "ETIMEDOUT", "Controller or bus did not complete within timeout; inspect SCL/SDA and clock/power."
   "EAGAIN", "Arbitration loss or retryable condition; inspect competing controller or noise."
   "EBUSY", "Address ownership or bus recovery failure; distinguish tool and driver layer."
   "EOPNOTSUPP", "Adapter does not support the requested transfer type; inspect i2cdetect -F."
   "EIO", "General transfer failure; TI uses it for overrun/underrun, among other cases."

.. END:table:0:11:0

.. START:code:0:11:1

.. code-block:: c

   }
   
   static int i2c_imx_acked(struct imx_i2c_struct *i2c_imx)
   {
       if (imx_i2c_read_reg(i2c_imx, IMX_I2C_I2SR) & I2SR_RXAK) {
           dev_dbg(&i2c_imx->adapter.dev, "<%s> No ACK\n", __func__);
           return -ENXIO;  /* No ACK */
       }
   
       dev_dbg(&i2c_imx->adapter.dev, "<%s> ACK received\n", __func__);
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 632–641.

.. END:code:0:11:1

.. START:code:0:11:2

.. code-block:: c

       if (omap->cmd_err & OMAP_I2C_STAT_AL)
           return -EAGAIN;
   
       if (omap->cmd_err & OMAP_I2C_STAT_NACK) {
           if (msg->flags & I2C_M_IGNORE_NAK)
               return 0;
   
           w = omap_i2c_read_reg(omap, OMAP_I2C_CON_REG);
           w |= OMAP_I2C_CON_STP;
           omap_i2c_write_reg(omap, OMAP_I2C_CON_REG, w);
           return -EREMOTEIO;
       }
       return -EIO;
   Source: Lyra | drivers/i2c/busses/i2c-omap.c, lines 771–783.

.. END:code:0:11:2

The i.MX driver explicitly checks RXAK in its status register and returns ENXIO when no ACK is seen. The TI OMAP driver checks the recorded status bits for arbitration loss and NACK; it requests STOP for the NACK case before returning EREMOTEIO. This explains why identical wiring faults can produce different application messages.

Fault reference: DOC13 Pollux Documentation/i2c/fault-codes.rst; driver excerpts above are from the supplied kernels.

.. START:section:0:12
Stuck-bus recovery: actual kernel paths
=======================================

.. END:section:0:12

.. START:main_content:0:12
A target can hold SDA low after an interrupted transfer; SCL held low may indicate stretching, a fault or a short. Do not try to override an actively low line by driving it high. A driver-supported recovery sequence releases/drives SCL in open-drain style and checks whether the bus becomes free. NXP UM10204 describes a bus-clear procedure involving up to nine clock pulses when SDA is held low. If SCL remains low, hardware reset or controlled power cycling may be required.

.. END:main_content:0:12

NXP i.MX: driver-controlled GPIO recovery
-----------------------------------------

.. START:code:0:12:1

.. code-block:: c

       /* Start I2C transfer */
       result = i2c_imx_start(i2c_imx, atomic);
       if (result) {
           /*
            * Bus recovery uses gpiod_get_value_cansleep() which is not
            * allowed within atomic context.
            */
           if (!atomic && i2c_imx->adapter.bus_recovery_info) {
               i2c_recover_bus(&i2c_imx->adapter);
               result = i2c_imx_start(i2c_imx, atomic);
           }
       }
   
       if (result)
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 1336–1349.

.. END:code:0:12:1

The normal non-atomic transfer start retries after invoking recovery, if recovery information is present. The Pollux source at lines 1576–1617 requests default/gpio pinctrl states, SDA input and an open-drain SCL GPIO. Segin and Pollux DTS examples provide GPIO recovery states (Document 14).

TI OMAP: controller test-mode recovery
--------------------------------------

.. START:code:0:12:4

.. code-block:: c

   static struct i2c_bus_recovery_info omap_i2c_bus_recovery_info = {
       .get_scl        = omap_i2c_get_scl,
       .get_sda        = omap_i2c_get_sda,
       .set_scl        = omap_i2c_set_scl,
       .prepare_recovery   = omap_i2c_prepare_recovery,
       .unprepare_recovery = omap_i2c_unprepare_recovery,
       .recover_bus        = i2c_generic_scl_recovery,
   };
   Source: Lyra | drivers/i2c/busses/i2c-omap.c, lines 1344–1351.

.. END:code:0:12:4

Lyra’s OMAP driver supplies callbacks that access SYSTEST register functionality, rather than switching to the NXP GPIO pinctrl scheme. The generic core toggles SCL, checks for bus freedom and exits if SCL is held low. The Pollux core implementation is at drivers/i2c/i2c-core-base.c:220–299. Recovery success depends on available callbacks and physical hardware.

.. START:warning:0:12:6

.. warning::

   |  There is no universal userspace command to invoke every adapter’s recovery routine. Do not export GPIOs, write devmem or unbind active PMIC controllers to force recovery. Controlled reset/power cycling must follow the board’s documented sequence.

.. END:warning:0:12:6

.. START:section:0:13
Step-by-step troubleshooting workflow
=====================================

.. END:section:0:13

.. START:image:0:13:0

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. Diagnostic sequence. Avoid repeated scans or writes when the preceding checks fail.

.. END:image:0:13:0

|

.. START:table:0:13:1

.. csv-table:: Table 12. I²C bus troubleshooting workflow
   :header: "Symptom", "Next action"
   :align: center
   :class: align-center

   "Adapter absent", "Check live DT status, pinctrl, controller compatible, driver and dependencies."
   "Adapter exists, /dev missing", "Check CONFIG_I2C_CHARDEV, i2c-dev module and device management."
   "Client absent", "Check effective DT child node, address, mux channel and population."
   "Client present, no driver", "Check compatible, module and probe/deferred-probe logs."
   "NACK or intermittent data", "Check target address, power, timing, pull-ups and bus capacitance."
   "SDA/SCL stuck low", "Stop tests; inspect electrical conditions; follow approved recovery procedure."

.. END:table:0:13:1

Change one variable at a time. Record the exact change and compare before/after evidence. Restore the original BSP or wiring if the change fails. Repeated power cycles without diagnosis may hide the root cause.

.. START:section:0:14
Test record, checklist and references
=====================================

.. END:section:0:14

.. START:main_content:0:14
Use the following record on each PHYTEC target. Fill actual values only after executing the tests. A blank or not-tested item is not a pass.

.. END:main_content:0:14

.. START:table:0:14:0

.. csv-table:: Table 13. I²C test evidence record
   :header: "Test item", "Evidence to record"
   :align: center
   :class: align-center

   "Board / BSP", "Board name, PCB revision, uname -r, DT model and selected DTB."
   "Adapter / controller", "i2cdetect -l and matching sysfs path."
   "Electrical inspection", "Rail, idle SDA/SCL, fitted pull-up and observed rise time."
   "Target / ownership", "7-bit address, device name and driver link."
   "Approved read", "Command or driver interface, return status, non-sensitive result."
   "Waveform / errors", "SCL rate, ACK/NACK, scope capture, errno, kernel log."
   "Recovery / retest", "Authorized action and observed result; mark N/A if not required."

.. END:table:0:14:0

References
----------

| DOC07_Clock_References.zip: PHYTEC DTS/DTSI source paths in the Source navigation section.
| DOC11_UART_Pinmux_References.zip: pinctrl sources.
| DOC13_I2C_References.zip: drivers/i2c, AT24, kernel documentation and configuration; exact source paths and lines accompany excerpts.
| PHYTEC hardware manual L-1009e.A3, Pollux schematic PBA-C-17 and prior BSP Documents 04–06, 13–14.

| `NXP UM10204, I²C-bus specification and user manual <https://www.nxp.com/docs/en/user-guide/UM10204.pdf>`_ (electrical timing and bus clear).
| `Debian i2c-tools man pages <https://manpages.debian.org/trixie/i2c-tools/>`_ (i2cdetect, i2cget, i2cset, i2ctransfer). Read installed version man pages before running commands.

.. START:note:0:14:2

.. note::

   |  Verification status: source-based documentation for four supplied PHYTEC kernels. No physical measurement, actual target transaction, kernel build, or recovery test was performed. Example commands require board-specific confirmation. The illustrations are conceptual and the scan example is explicitly synthetic.

.. END:note:0:14:2
