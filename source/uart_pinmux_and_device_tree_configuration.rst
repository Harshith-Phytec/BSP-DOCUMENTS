.. _uart-pinmux-and-device-tree-configuration:

=========================================
UART Pinmux and Device Tree Configuration
=========================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:main_content:0:0
Identify the pad and alternate function; read pin-function macros; calculate pin-controller register addresses and values; distinguish pinmux from electrical control; follow the kernel pinctrl path; edit the correct board-level DTS; build, deploy and verify a matching DTB.

.. END:main_content:0:0

Guide map
---------

.. START:table:0:0:1

.. csv-table:: Table 2. UART pinmux learning topics
   :header: "Topic group", "Learning path"
   :align: center
   :class: align-center

   "Fundamentals", "SoC signal routing, registers and Linux pinctrl"
   "NXP programming", "Device tree configuration and NXP register programming"
   "NXP board examples", "Segin and Pollux worked examples"
   "TI board examples", "TI pinctrl-single, Wega and Lyra examples"
   "Verification", "Safe configuration, build, deployment and verification"

.. END:table:0:0:1

.. START:note:0:0:2

.. note::

   |  Primary evidence is the supplied PHYTEC source archives, not a hardware test. Document 12 covers console setup, external loopback and serial troubleshooting in depth.

.. END:note:0:0:2

.. START:section:0:1
From UART controller to physical pin
====================================

.. END:section:0:1

.. START:main_content:0:1
The UART logic inside the processor generates a TX signal and receives an RX signal. These signals do not automatically appear on a package terminal. A pin multiplexer connects a supported function to a pad. The pad circuit provides the electrical interface to the package ball and board trace. For input signals, a separate selection stage can choose which of several pads reaches the controller.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Conceptual signal-routing architecture; RX travels back toward the controller. Exact register organization is SoC-dependent.

.. END:image:0:1:0

|

.. START:table:0:1:1

.. csv-table:: Table 3. SoC pinmux terminology
   :header: "Term", "Meaning"
   :align: center
   :class: align-center

   "Pad", "SoC electrical I/O cell; e.g. UART2_RXD."
   "Ball", "Physical BGA package terminal; e.g. D14 on AM625."
   "Function", "Internal signal assigned to a pad; e.g. UART2_DCE_RX."
   "Mux mode", "Numeric alternate-function selection."
   "SoM pin", "Module connector contact, not a BGA ball."

.. END:table:0:1:1

.. START:note:0:1:2

.. note::

   |  A pin-function macro can describe a valid SoC route that is not exposed on the carrier board. Always confirm the actual schematic and board revision.

.. END:note:0:1:2

.. START:section:0:2
Pin multiplexing and pad registers
==================================

.. END:section:0:2

.. START:main_content:0:2
Most SoCs provide multiple functions on a pad to reduce package pin count. For example, a pad normally named after an audio interface can carry UART flow control instead. Selecting a function does not change the physical wiring. The pad control register sets supported electrical behavior; the input select register (where present) chooses the input path.

.. END:main_content:0:2

.. START:table:0:2:0

.. csv-table:: Table 4. Pin controller registers and properties
   :header: "Register or property", "What it controls"
   :align: center
   :class: align-center

   "Mux control", "Selects an alternate function; not the baud rate."
   "Pad configuration", "Pull-up/down, keeper, hysteresis, drive, slew or receiver enable, depending on SoC."
   "Input select / daisy", "Chooses the pad feeding a particular internal input."
   "UART registers", "Framing, baud, data, FIFO, interrupt control; covered in Doc 10."
   "Voltage domain", "Determined by hardware supply and supported I/O bank; pad configuration cannot arbitrarily change voltage."

.. END:table:0:2:0

NXP versus TI
-------------

NXP i.MX6UL and i.MX8MP use five-cell pin-function macros followed by a pad configuration cell. The binding names three register offsets, a mux value and an input select value. TI AM335x and AM62x use pinctrl-single with a pad register offset and values describing function and electrical control. Their bit layouts are different even though the same Linux provider driver supports both.

Example of an alternate function
--------------------------------

.. START:code:0:2:3

.. code-block:: c

   #define MX8MP_IOMUXC_SAI3_RXC__UART2_DCE_CTS                         0x1BC 0x41C 0x000 0x4 0x0
   Source: DOC11 / Pollux | arch/arm64/boot/dts/freescale/imx8mp-pinfunc.h:590–590.

.. END:code:0:2:3

The SAI3_RXC pad selects UART2_DCE_CTS in mode 4, rather than its audio function. The zero input-register field does not mean the controller is absent; in this entry no separate input-select register write is specified. The pad is a physical resource, so using it for UART may prevent another active function from using it simultaneously.

.. START:warning:0:2:5

.. warning::

   |  Do not copy pad configuration hex values between SoC families. Even similar names such as PIN_INPUT have different bit encodings on TI AM335x and AM62x.

.. END:warning:0:2:5

.. START:section:0:3
Linux Pinctrl Framework
=======================

.. END:section:0:3

.. START:main_content:0:3
Linux separates the consumer device (UART) from the pin controller (provider). The UART references a pin state in its device tree; the pinctrl provider interprets the state and programs the actual registers. The consumer can also request different states for initialization or low power when defined and supported.

.. END:main_content:0:3

.. START:image:0:3:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Conceptual device-tree-to-register path. The UART driver separately programs its own controller registers.

.. END:image:0:3:0

|

.. START:table:0:3:1

.. csv-table:: Table 5. Linux pinctrl framework source files
   :header: "Kernel file (under drivers/pinctrl/)", "Role"
   :align: center
   :class: align-center

   "core.c", "Pinctrl handles, state selection and application."
   "devicetree.c", "Converts DT state references into mappings."
   "pinmux.c", "Mux selection and ownership bookkeeping."
   "pinconf.c", "Applies pin configuration settings."
   "freescale/pinctrl-imx.c", "Common i.MX MMIO register handling."
   "pinctrl-single.c", "TI and other register-oriented pin controllers."

.. END:table:0:3:1

In the supplied Pollux core, pinctrl_dt_to_map() is at devicetree.c:218, pinctrl-names is read at 265–266, pinctrl_commit_state() calls pinmux_enable_setting() at core.c:1279 and pinconf_apply_setting() at 1306. pinctrl_select_state() is at 1355–1362. DOC10 Pollux drivers/base/dd.c:635 calls pinctrl_bind_pins() before driver probe.

.. START:section:0:4
Device tree: provider, state and consumer
=========================================

.. END:section:0:4

.. START:main_content:0:4
The SoC DTSI defines UART and pin-controller hardware resources. The SoM or carrier DTS/DTSI defines pin groups and board-specific enablement. A board variant can override inherited properties. The compiled DTB contains the resulting hardware description; the source file itself is not read by the booted kernel.

.. END:main_content:0:4

.. START:code:0:4:0

.. code-block:: console

   /* Illustrative structure, not a complete board DTS */
   &iomuxc {
       pinctrl_example: examplegrp {
           /* SoC-specific fsl,pins entries here */
       };
   };
   &uart2 {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_example>;
       status = "okay";
   };

.. END:code:0:4:0

.. START:table:0:4:1

.. csv-table:: Table 6. UART device tree configuration properties
   :header: "Property", "Meaning"
   :align: center
   :class: align-center

   "&uart2", "Reference to existing SoC UART label, not a new controller."
   "pinctrl_example", "Label identifying a pin state node."
   "pinctrl-names", "Names states in order; default normally selected at probe."
   "pinctrl-0", "Phandle list for state index 0."
   "status = ""okay""", "Device is available for Linux enumeration."
   "uart-has-rtscts", "Indicates dedicated hardware flow-control lines are available; does not itself turn on termios flow control."

.. END:table:0:4:1

How to find the correct node
----------------------------

.. START:code:0:4:3

.. code-block:: bash

   $ grep -n "&uart2" arch/arm64/boot/dts/freescale/*pollux*.dts
   $ grep -n "pinctrl_uart2:" arch/arm64/boot/dts/freescale/*pollux*.dts
   $ grep -n "uart2:" arch/arm64/boot/dts/freescale/imx8mp.dtsi

.. END:code:0:4:3

Run these host commands from the matching Pollux kernel tree. Follow #include files and any later board overrides before drawing conclusions. The pinctrl state is typically selected automatically by the device core; if an init state is provided it can be used before probe and default selected afterward. The driver must still bind successfully.

.. START:note:0:4:5

.. note::

   |  A DT status of okay, a compiled DTB or a /dev node alone does not prove that TX and RX are correctly routed.

.. END:note:0:4:5

.. START:section:0:5
NXP: five-cell macro and sixth pad cell
=======================================

.. END:section:0:5

.. START:main_content:0:5
The NXP binding uses <mux_reg conf_reg input_reg mux_val input_val pad_setting>. The first five values come from the pin-function header; the sixth value is supplied by the board. Register offsets are relative to the provider base (not the UART controller base).

.. END:main_content:0:5

.. START:code:0:5:0

.. code-block:: c

   #define MX8MP_IOMUXC_UART2_RXD__UART2_DCE_RX                         0x228 0x488 0x5F0 0x0 0x6
   Source: DOC11 / Pollux | arch/arm64/boot/dts/freescale/imx8mp-pinfunc.h:740–740.

.. END:code:0:5:0

.. START:table:0:5:1

.. csv-table:: Table 7. NXP UART2 RX pin-function cells
   :header: "Cell", "UART2 RX example"
   :align: center
   :class: align-center

   "mux_reg", "0x228"
   "conf_reg", "0x488"
   "input_reg", "0x5f0"
   "mux_val", "0x0 (mode 0)"
   "input_val", "0x6 (daisy selection)"
   "pad_setting", "0x140 from board DTS"

.. END:table:0:5:1

The parser reads the first five fields and the sixth configuration word. In the normal MMIO path, mux and input selection are programmed by imx_pmx_set_one_pin_mmio(); pad configuration is applied by imx_pinconf_set_mmio().

.. START:code:0:5:3

.. code-block:: c

       pin_mmio->input_reg = be32_to_cpu(*list++);
       pin_mmio->mux_mode = be32_to_cpu(*list++);
       pin_mmio->input_val = be32_to_cpu(*list++);
   
       config = be32_to_cpu(*list++);
   
       /* SION bit is in mux register */
       if (config & IMX_PAD_SION)
           pin_mmio->mux_mode |= IOMUXC_CONFIG_SION;
       pin_mmio->config = config & ~IMX_PAD_SION;
   Source: DOC11 / Pollux | drivers/pinctrl/freescale/pinctrl-imx.c:587–596.

.. END:code:0:5:3

.. START:code:0:5:4

.. code-block:: c

       } else {
           writel(pin_mmio->mux_mode, ipctl->base + pin_reg->mux_reg);
           dev_dbg(ipctl->dev, "write: offset 0x%x val 0x%x\n",
               pin_reg->mux_reg, pin_mmio->mux_mode);
   Source: DOC11 / Pollux | drivers/pinctrl/freescale/pinctrl-imx.c:304–307.

.. END:code:0:5:4

.. START:code:0:5:5

.. code-block:: c

            * 0, and we only print register value for regular case.
            */
           if (ipctl->input_sel_base)
               writel(pin_mmio->input_val, ipctl->input_sel_base +
                       pin_mmio->input_reg);
           else
               writel(pin_mmio->input_val, ipctl->base +
                       pin_mmio->input_reg);
           dev_dbg(ipctl->dev,
   Source: DOC11 / Pollux | drivers/pinctrl/freescale/pinctrl-imx.c:340–348.

.. END:code:0:5:5

The code recognizes bit 30 of the software configuration word as SION (force input path), moves it into the mux setting and removes it from the pad value. Bit 31 is IMX_NO_PAD_CTL; the mapping code can omit pad config when set. See pinctrl-imx.c:34–35, 199, 233, 441–489. Do not treat these software flags as physical pad-control bits.

.. START:section:0:6
Segin: UART5 pin group and controller
=====================================

.. END:section:0:6

.. START:main_content:0:6
The i.MX6UL UART5 controller is at 0x021f4000; the main IOMUXC is at 0x020e0000. Source: DOC07 imx6ul.dtsi:722–725, 1078–1087. The carrier DTSI defines a four-signal group, but the base UART5 node remains disabled until an appropriate board variant enables it.

.. END:main_content:0:6

.. START:code:0:6:0

.. code-block:: console

   &uart5 {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_uart5>;
       uart-has-rtscts;
       status = "disabled";
   };
   Source: DOC11 / Segin | arch/arm/boot/dts/imx6ul-phytec-segin.dtsi:220–225.

.. END:code:0:6:0

.. START:code:0:6:1

.. code-block:: console

       pinctrl_uart5: uart5grp {
           fsl,pins = <
               MX6UL_PAD_UART5_TX_DATA__UART5_DCE_TX   0x1b0b1
               MX6UL_PAD_UART5_RX_DATA__UART5_DCE_RX   0x1b0b1
               MX6UL_PAD_GPIO1_IO08__UART5_DCE_RTS 0x1b0b1
               MX6UL_PAD_GPIO1_IO09__UART5_DCE_CTS 0x1b0b1
           >;
       };
   Source: DOC11 / Segin | arch/arm/boot/dts/imx6ul-phytec-segin.dtsi:324–331.

.. END:code:0:6:1

.. START:table:0:6:2

.. csv-table:: Table 8. Segin UART5 pin-function register offsets
   :header: "Pad / function", "Mux offset", "Pad offset", "Input / mode / daisy"
   :align: center
   :class: align-center

   "UART5_TX_DATA / DCE_TX", "0xbc", "0x348", "0x0 / 0 / 0"
   "UART5_RX_DATA / DCE_RX", "0xc0", "0x34c", "0x644 / 0 / 5"
   "GPIO1_IO08 / DCE_RTS", "0x7c", "0x308", "0x640 / 8 / 1"
   "GPIO1_IO09 / DCE_CTS", "0x80", "0x30c", "0x0 / 8 / 0"

.. END:table:0:6:2

Source: arch/arm/boot/dts/imx6ul-pinfunc.h:153, 162, 284, 290. Note that the DCE naming reflects the controller signal convention: use the SoC and board documentation for physical flow-control direction, not a generic PC connector assumption.

Calculate the UART5 RX register addresses
-----------------------------------------

.. START:code:0:6:5

.. code-block:: console

   IOMUXC base  = 0x020e0000
   MUX address  = 0x020e00c0  (mode 0)
   PAD address  = 0x020e034c  (0x1b0b1)
   DAISY address= 0x020e0644  (selection 5)

.. END:code:0:6:5

.. START:note:0:6:6

.. note::

   |  These are calculated addresses from the supplied device tree and macro. They are not instructions for direct register writes.

.. END:note:0:6:6

.. START:section:0:7
Segin: pad control and RS-485 variant
=====================================

.. END:section:0:7

.. START:main_content:0:7
The supplied i.MX6UL binding describes the pad bitfields. Decode 0x1b0b1 by inspecting each field rather than interpreting it as a voltage or a mux number.

.. END:main_content:0:7

.. START:table:0:7:0

.. csv-table:: Table 9. Segin pad electrical configuration bit decoding
   :header: "Field", "Decoded value"
   :align: center
   :class: align-center

   "HYS (bit 16)", "1: hysteresis enabled"
   "PUS (15:14)", "2: 100 kΩ pull-up selection"
   "PUE / PKE (13 / 12)", "1 / 1: pull selected and enabled"
   "ODE (11)", "0: open drain not selected"
   "SPEED (7:6)", "2: raw value; supplied binding does not define this encoding"
   "DSE (5:3)", "6: 43 Ω nominal setting per binding"
   "SRE (0)", "1: fast slew setting"

.. END:table:0:7:0

Source: Segin Documentation/devicetree/bindings/pinctrl/fsl,imx6ul-pinctrl.txt:16–36. Electrical impedance is a nominal setting, not a measured value. Check the SoC reference manual for the complete encoding and board requirements.

Real board variant: RS-485
--------------------------

.. START:code:0:7:3

.. code-block:: console

   &uart5 {
       rts-gpios = <&gpio1 9 GPIO_ACTIVE_HIGH>;
       rs485-rts-active-high;
       linux,rs485-enabled-at-boot-time;
       status = "okay";
   };
   Source: DOC11 / Segin | arch/arm/boot/dts/imx6ul-phytec-segin-ff-rdk-nand-rs485.dts:86–91.

.. END:code:0:7:3

.. START:code:0:7:4

.. code-block:: console

   &iomuxc {
       pinctrl_uart5: uart5grp {
           fsl,pins = <
               MX6UL_PAD_UART5_TX_DATA__UART5_DCE_TX   0x1b0b1
               MX6UL_PAD_UART5_RX_DATA__UART5_DCE_RX   0x1b0b1
               MX6UL_PAD_GPIO1_IO09__GPIO1_IO09    0x1a0b1
           >;
       };
   };
   Source: DOC11 / Segin | arch/arm/boot/dts/imx6ul-phytec-segin-ff-rdk-nand-rs485.dts:105–113.

.. END:code:0:7:4

The RS-485 variant selects GPIO1_IO09 in mux mode 5 (pinfunc.h:160) and uses it via rts-gpios for direction control. It replaces the original group rather than enabling four UART pads. The ordinary NAND variant enables UART5 at lines 86–88 without that override. The inherited uart-has-rtscts property is not explicitly deleted in the RS-485 source; review the merged DT and driver binding before reusing the design.

.. START:warning:0:7:6

.. warning::

   |  Do not enable both variants blindly or assume direction polarity. Verify the matching transceiver, GPIO polarity and board design before testing.

.. END:warning:0:7:6

.. START:section:0:8
Pollux: UART2 pinmux and hardware route
=======================================

.. END:section:0:8

.. START:main_content:0:8
UART2 is at 0x30890000; IOMUXC is at 0x30330000 (DOC07 imx8mp.dtsi:620–623, 1085–1095). Pollux enables UART2 and assigns an 80 MHz parent clock reference. The carrier pin group uses native TX/RX pads plus SAI3 pads for flow-control signals.

.. END:main_content:0:8

.. START:code:0:8:0

.. code-block:: console

   &uart2 {
       assigned-clocks = <&clk IMX8MP_CLK_UART2>;
       assigned-clock-parents = <&clk IMX8MP_SYS_PLL1_80M>;
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_uart2>;
       uart-has-rtscts;
       status = "okay";
   };
   Source: DOC11 / Pollux | arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts:413–420.

.. END:code:0:8:0

.. START:code:0:8:1

.. code-block:: console

       pinctrl_uart2: uart2grp {
           fsl,pins = <
               MX8MP_IOMUXC_UART2_RXD__UART2_DCE_RX    0x140
               MX8MP_IOMUXC_UART2_TXD__UART2_DCE_TX    0x140
               MX8MP_IOMUXC_SAI3_RXC__UART2_DCE_CTS    0x140
               MX8MP_IOMUXC_SAI3_RXD__UART2_DCE_RTS    0x140
           >;
       };
   Source: DOC11 / Pollux | arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts:621–628.

.. END:code:0:8:1

.. START:table:0:8:2

.. csv-table:: Table 10. Pollux UART2 pin-function register offsets and values
   :header: "Pad / selected function", "Mux offset / mode", "Pad offset", "Input offset / val"
   :align: center
   :class: align-center

   "UART2_RXD / RX", "0x228 / 0", "0x488", "0x5f0 / 6"
   "UART2_TXD / TX", "0x22c / 0", "0x48c", "0 / 0"
   "SAI3_RXC / CTS", "0x1bc / 4", "0x41c", "0 / 0"
   "SAI3_RXD / RTS", "0x1c0 / 4", "0x420", "0x5ec / 3"

.. END:table:0:8:2

Source: imx8mp-pinfunc.h:590, 597, 740, 745. RX mux address = 0x30330228, pad = 0x30330488, input select = 0x303305f0. The exact 0x140 pad bits require the i.MX8MP reference manual; the supplied binding establishes the field format, not its bit definitions.

Hardware cross-reference: PCM-070 schematic sheet 2 maps UART2 RX/TX to X1 B2/B3; PBA-C-17 sheet 3 maps them to X36 B2/B3 and references sheet 13 for the serial transceiver. SAI3_RXC/RXD map to B23/B24 (carrier aliases include RS485_DE and UART2_RTS_B). Match direction and mode to the actual transceiver circuit; see Documents 04–06.

.. START:note:0:8:5

.. note::

   |  The 0x140 setting is copied from the supplied board DTS, not a universal UART pad setting.

.. END:note:0:8:5

.. START:section:0:9
TI: pinctrl-single register programming
=======================================

.. END:section:0:9

.. START:main_content:0:9
TI uses a register-oriented pin controller: one pad register holds mux mode and electrical configuration fields. A provider node defines the register base, register width and function mask. The state supplies an offset and either a combined value or separate config and mux cells depending on #pinctrl-cells.

.. END:main_content:0:9

.. START:code:0:9:0

.. code-block:: c

           vals = &func->vals[i];
           raw_spin_lock_irqsave(&pcs->lock, flags);
           val = pcs->read(vals->reg);
   
           if (pcs->bits_per_mux)
               mask = vals->mask;
           else
               mask = pcs->fmask;
   
           val &= ~mask;
           val |= (vals->val & mask);
           pcs->write(val, vals->reg);
           raw_spin_unlock_irqrestore(&pcs->lock, flags);
   Source: DOC11 / Lyra | drivers/pinctrl/pinctrl-single.c:389–401.

.. END:code:0:9:0

The driver reads the register, clears only the selected mask bits, ORs the requested value masked to the same bits, then writes it back. This read-modify-write is protected by a lock. In the Wega source, the parser combines the second and third cells using bitwise OR when three cells are supplied.

.. START:code:0:9:2

.. code-block:: c

           vals[found].reg = pcs->base + offset;
   
           switch (pinctrl_spec.args_count) {
           case 2:
               vals[found].val = pinctrl_spec.args[1];
               break;
           case 3:
               vals[found].val = (pinctrl_spec.args[1] | pinctrl_spec.args[2]);
               break;
           }
   Source: DOC11 / Wega | drivers/pinctrl/pinctrl-single.c:1037–1046.

.. END:code:0:9:2

.. START:table:0:9:3

.. csv-table:: Table 11. Wega and Lyra pinctrl provider properties
   :header: "Provider property", "Wega / AM335x", "Lyra / AM625"
   :align: center
   :class: align-center

   "compatible", "pinctrl-single", "ti,am6-padconf"
   "register-width", "32", "32"
   "function-mask", "0x7f", "0xffffffff"
   "#pinctrl-cells", "2 (offset + config + mux)", "1 (offset + combined value)"
   "Board macro", "AM33XX_PADCONF", "AM62X_IOPAD"

.. END:table:0:9:3

Source: DOC07 Wega am33xx-l4.dtsi:300–306; Lyra k3-am62-main.dtsi:231–240. Lyra driver matches ti,am6-padconf at pinctrl-single.c:1972. A full mask is not a recommendation to write arbitrary register values; use the binding and validated board data.

.. START:note:0:9:5

.. note::

   |  For both platforms, PIN_INPUT and PIN_OUTPUT are pad-receiver/bias definitions. They do not configure the UART direction or GPIO output value by themselves.

.. END:note:0:9:5

.. START:section:0:10
Wega: UART0 pad configuration
=============================

.. END:section:0:10

.. START:main_content:0:10
The AM335x UART0 node is inside the TI SYSC target module and is disabled at SoC level. The board DTSI enables it. The pinctrl provider is at offset 0x800 within the SCM region, with 32-bit registers and mask 0x7f (DOC07 am33xx-l4.dtsi:202–210, 292–306).

.. END:main_content:0:10

.. START:code:0:10:0

.. code-block:: console

       uart0_pins: pinmux-uart0 {
           pinctrl-single,pins = <
               AM33XX_PADCONF(AM335X_PIN_UART0_RXD, PIN_INPUT_PULLUP, MUX_MODE0)
               AM33XX_PADCONF(AM335X_PIN_UART0_TXD, PIN_OUTPUT_PULLDOWN, MUX_MODE0)
           >;
       };
   Source: DOC11 / Wega | arch/arm/boot/dts/am335x-wega.dtsi:180–185.

.. END:code:0:10:0

.. START:code:0:10:1

.. code-block:: console

   &uart0 {
       pinctrl-names = "default";
       pinctrl-0 = <&uart0_pins>;
       status = "okay";
   };
   Source: DOC11 / Wega | arch/arm/boot/dts/am335x-wega.dtsi:197–201.

.. END:code:0:10:1

Expand the macros into raw cells
--------------------------------

AM33XX_PADCONF subtracts 0x800 from the pad register offset (omap.h:57,68). AM335X_PIN_UART0_RXD=0x970 and TXD=0x974 (am33xx.h:137–138). INPUT_EN is bit 5, PULL_UP bit 4, PULL_DISABLE bit 3 (am33xx.h:15–33; omap.h:24). MUX_MODE0 is zero.

.. START:table:0:10:3

.. csv-table:: Table 12. Wega UART pad register offsets and settings
   :header: "Signal", "Offset from pinctrl base", "Configuration / mode"
   :align: center
   :class: align-center

   "RXD", "0x970 - 0x800 = 0x170", "0x30 / 0x0"
   "TXD", "0x974 - 0x800 = 0x174", "0x00 / 0x0"

.. END:table:0:10:3

.. START:code:0:10:4

.. code-block:: console

   /* Equivalent cells for the supplied Wega example */
   pinctrl-single,pins = <0x170 0x30 0x0
                          0x174 0x00 0x0>;

.. END:code:0:10:4

RX is receiver-enabled with pull-up; TX uses output pad configuration with pull-down enabled. The UART hardware drives TX during operation. Wega also has a UART1 group including RX, TX, CTSN and RTSN (am335x-wega.dtsi:187–194), and enables UART1 at 203–207. Its kernel .config was not supplied; verify the actual selected serial driver.

.. START:section:0:11
Lyra: MAIN_UART0 and MAIN_UART1
===============================

.. END:section:0:11

.. START:main_content:0:11
The AM625 main pad controller is at 0x000f4000 and MAIN_UART0 is at 0x02800000. The provider uses a 32-bit mask of 0xffffffff. The SoC UART depends on TI SCI clock and power domain device 146 (DOC07 k3-am62-main.dtsi:231–240, 344–352).

.. END:main_content:0:11

.. START:code:0:11:0

.. code-block:: console

       main_uart0_pins_default: main-uart0-pins-default {
           pinctrl-single,pins = <
               AM62X_IOPAD(0x1c8, PIN_INPUT, 0) /* (D14) UART0_RXD */
               AM62X_IOPAD(0x1cc, PIN_OUTPUT, 0) /* (E14) UART0_TXD */
           >;
       };
   Source: DOC11 / Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts:245–250.

.. END:code:0:11:0

.. START:code:0:11:1

.. code-block:: console

   &main_uart0 {
       pinctrl-names = "default";
       pinctrl-0 = <&main_uart0_pins_default>;
       status = "okay";
   };
   Source: DOC11 / Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts:444–448.

.. END:code:0:11:1

Calculate actual register addresses and values
----------------------------------------------

k3-pinctrl.h defines RXACTIVE bit 18 and pull disable bit 16. AM62X_IOPAD produces the masked offset and ORs config with mux mode. PIN_INPUT=0x50000; PIN_OUTPUT=0x10000, both with internal pull disabled.

.. START:table:0:11:3

.. csv-table:: Table 13. Lyra UART pad register addresses and values
   :header: "Signal / ball", "Register address", "Value"
   :align: center
   :class: align-center

   "UART0_RXD / D14", "0xf4000 + 0x1c8 = 0xf41c8", "0x50000"
   "UART0_TXD / E14", "0xf4000 + 0x1cc = 0xf41cc", "0x10000"

.. END:table:0:11:3

Source: arch/arm64/boot/dts/ti/k3-pinctrl.h:11–30, 47–48. Board alias serial2 = &main_uart0 at line 23 explains expected ttyS2 with the 8250 driver. MAIN_UART1 uses MCASP0 pads in mode 2 (lines 252–259) and the board warns that TIFS firmware may use it (lines 450–455).

Hardware cross-reference: PCM-071 sheet 2 maps UART0 RX/TX to X1 D37/D38; PBA-C-24 sheet 2 maps the same contacts to X53 D37/D38. See Document 04 for the carrier debug USB route. Do not treat D14/E14 BGA balls as connector pins.

.. START:warning:0:11:6

.. warning::

   |  Do not repurpose MAIN_UART1 until firmware ownership and board routing have been confirmed.

.. END:warning:0:11:6

.. START:section:0:12
Configure a UART safely in your BSP
===================================

.. END:section:0:12

.. START:main_content:0:12
Use the exact kernel tree and active board revision. Work in a version-controlled branch or backup, and keep a known-good DTB and recovery console. Choose a non-critical UART for changes; never repurpose a boot console or an interface needed for storage, Ethernet or power sequencing without a recovery plan.

.. END:main_content:0:12

.. START:image:0:12:0

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Safe BSP configuration workflow. Each step is a gate before deployment.

.. END:image:0:12:0

|

Example: review the existing Segin NAND variant
-----------------------------------------------

.. START:code:0:12:2

.. code-block:: bash

   $ cd ~/HDD/doc-ref-kernel/linux-mainline-5.10.76-phy5_segin_imx6ul
   $ grep -n -A6 "&uart5" arch/arm/boot/dts/imx6ul-phytec-segin*.dts
   $ grep -n "MX6UL_PAD_GPIO1_IO09__" \
     arch/arm/boot/dts/imx6ul-phytec-segin*.dts*
   $ git diff -- arch/arm/boot/dts/

.. END:code:0:12:2

Compare the board-level status override to the shared carrier group. If the interface is already enabled, do not create a duplicate group. To enable a disabled interface in another verified board variant, update the existing &uart5 node to status = "okay" only after checking its inherited group and conflicting enabled consumers. Preserve the original TX/RX and appropriate flow-control properties. A group that exists in source may be inactive; inspect the merged DT and runtime ownership.

.. START:warning:0:12:4

.. warning::

   |  A pin conflict is not always reported by the kernel: bootloader/firmware ownership, board wiring and unused-but-powered devices may not be represented in Linux pinctrl.

.. END:warning:0:12:4

.. START:section:0:13
Compile and deploy the device tree
==================================

.. END:section:0:13

.. START:main_content:0:13
Use the matching PHYTEC BSP build environment. Device tree files require preprocessing for #include and macros, so running dtc directly on the original DTS often fails. The kernel build system uses the appropriate preprocessing and include paths. For Yocto-based production images, persist changes as a kernel patch and rebuild through the BSP recipe.

.. END:main_content:0:13

.. START:table:0:13:0

.. csv-table:: Table 14. PHYTEC board DTB build targets
   :header: "Board / architecture", "DTB example in source Makefile"
   :align: center
   :class: align-center

   "Segin / arm", "imx6ul-phytec-segin-ff-rdk-nand.dtb"
   "Pollux / arm64", "freescale/imx8mp-phyboard-pollux-rdk.dtb"
   "Wega / arm", "am335x-wega-rdk.dtb"
   "Lyra / arm64", "ti/k3-am625-phyboard-lyra-rdk.dtb"

.. END:table:0:13:0

Sources: Segin arch/arm/boot/dts/Makefile:635–636; Wega same path:888; Pollux arch/arm64/boot/dts/freescale/Makefile:133; Lyra arch/arm64/boot/dts/ti/Makefile:15. Select the actual booted DTB, not merely the closest filename.

.. START:code:0:13:2

.. code-block:: bash

   # Host, matching configured Pollux source and toolchain environment:
   $ make ARCH=arm64 dtbs
   $ find arch/arm64/boot/dts -name imx8mp-phyboard-pollux-rdk.dtb
   $ dtc -I dtb -O dts \
     arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dtb \
     -o /tmp/pollux-built.dts
   $ grep -n -A12 "serial@30890000" /tmp/pollux-built.dts

.. END:code:0:13:2

For Segin and Wega use ARCH=arm with their matching cross-toolchain and DTB paths. Set CROSS_COMPILE and other required variables in the BSP environment. Check the build output and merged node; compiler success alone does not prove hardware suitability. Kernel config must include the UART and correct pinctrl provider.

Pollux .config: PINCTRL=y, PINMUX=y, PINCONF=y, PINCTRL_IMX8MP=y, DEBUG_FS=y. Lyra: PINCTRL=y, PINMUX=y, PINCONF=y, PINCTRL_SINGLE=y, DEBUG_FS=y. Segin and Wega .config absent; inspect PINCTRL_IMX6UL or PINCTRL_SINGLE respectively. See Document 10 for serial driver options.

.. START:warning:0:13:4

.. warning::

   |  Deploy only via the board-specific PHYTEC bootloader/BSP procedure. Identify boot partition, DTB filename and overlays before copying. Back up the current DTB, keep bootable media and confirm the new DTB is selected at reboot. No universal /boot copy command is safe for every BSP.

.. END:warning:0:13:4

.. START:section:0:14
Target verification and troubleshooting
=======================================

.. END:section:0:14

.. START:main_content:0:14
Run the following inspection commands on the actual PHYTEC board, not the development host. DebugFS may require root access and CONFIG_DEBUG_FS. If not mounted and allowed by the system, mount it with mount -t debugfs debugfs /sys/kernel/debug. Do not write pin registers directly or modify debugfs pinmux controls on a running board.

.. END:main_content:0:14

.. START:code:0:14:0

.. code-block:: bash

   $ uname -r
   $ tr -d "\0" </proc/device-tree/model; echo
   $ dmesg | grep -Ei "pinctrl|pinmux|uart|serial"
   $ ls /sys/kernel/debug/pinctrl
   $ cat /sys/kernel/debug/pinctrl/pinctrl-devices
   # Inspect the relevant provider directory:
   $ for f in /sys/kernel/debug/pinctrl/*/pinmux-pins; do
       [ -r "$f" ] && { echo "$f"; cat "$f"; }
   done
   # If dtc is installed on the target:
   $ dtc -I fs -O dts /sys/firmware/devicetree/base > /tmp/live.dts
   $ ls -l /dev/ttymxc* /dev/ttyS* /dev/ttyO* 2>/dev/null

.. END:code:0:14:0

.. START:table:0:14:1

.. csv-table:: Table 15. UART pinmux troubleshooting checks
   :header: "Symptom", "Check"
   :align: center
   :class: align-center

   "No UART device", "Live DT status, alias, clock/reset/power and driver binding."
   "Pin already requested", "Inspect pinmux-pins and competing active consumers."
   "Device exists, no data", "Pad mux, daisy, receiver enable, transceiver and board routing."
   "Wrong voltage / unstable RX", "I/O rail, external bias and electrical compatibility."
   "Change not visible", "Wrong DTB, inherited override or applied overlay."

.. END:table:0:14:1

References and verification limits
----------------------------------

Primary: DOC11_UART_Pinmux_References.zip, DOC07_Clock_References.zip and DOC10_UART_References.zip (board-specific paths and lines above). Hardware: supplied PCM-070/PBA-C-17 and PCM-071/PBA-C-24 schematics, connector sheets as cited. Supplementary: Linux pin control subsystem documentation, `Linux pin control documentation <https://docs.kernel.org/driver-api/pin-control.html>`_. Use the matching NXP/TI SoC reference manuals for additional register field definitions.

.. START:note:0:14:3

.. note::

   |  Source-based examples and conceptual figures only. No hardware test, compilation, voltage measurement or DTB deployment was performed. Segin/Wega build configurations and actual carrier mappings are not independently verified here; Pollux/Lyra connector references are revision-specific.

.. END:note:0:14:3
