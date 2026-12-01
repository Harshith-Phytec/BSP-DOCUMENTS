.. _i-c-device-tree-configuration-and-device-integration:

====================================================
I²C Device Tree Configuration and Device Integration
====================================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:main_content:0:0
Understand pinmux and electrical configuration; read the SoC, SoM and carrier DTS hierarchy; distinguish controller resources from target address; follow client registration and driver matching; add an appropriate device node safely; build and verify the matching DTB.

.. END:main_content:0:0

Guide map
---------

.. START:table:0:0:1

.. csv-table:: Table 2. I²C device integration learning topics
   :header: "Topic group", "Learning path"
   :align: center
   :class: align-center

   "Fundamentals", "SoC routing, device tree hierarchy and bus properties"
   "NXP platforms", "NXP Segin and Pollux pinmux and device nodes"
   "TI platforms", "TI Wega and Lyra configurations"
   "Driver integration", "Client creation, AT24 driver and dependent devices"
   "New devices", "New device integration, recovery and configuration"
   "Verification", "Build, deploy, verify and troubleshoot"

.. END:table:0:0:1

.. START:note:0:0:2

.. note::

   |  Source-based guide. Document 13 covers controller hardware and driver internals. Document 15 covers physical testing and waveform troubleshooting. No target-board measurements or builds were performed.

.. END:note:0:0:2

.. START:section:0:1
From SoC controller to physical I²C bus
=======================================

.. END:section:0:1

.. START:main_content:0:1
The SoC contains the I²C controller, but its internal SDA and SCL signals must be connected to the correct pads. The pin controller selects the alternate function and electrical behavior. SDA is bidirectional; SCL must be sensed as well as driven when the controller supports clock stretching or arbitration. Open-drain signaling allows devices to pull low and release high.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Conceptual SoC-to-target routing; the two wires are shared and bidirectional as required.

.. END:image:0:1:0

|

What to verify before writing DTS
---------------------------------

Locate the controller instance and its SoC pin-function definitions. Check the PHYTEC schematic for the connector route and actual I/O rail, fitted pull-ups, level shifters, and address straps. Check that the alternate function is not already used by another enabled peripheral. A correct DTS cannot repair a missing electrical connection or incompatible voltage.

.. START:warning:0:1:2

.. warning::

   |  Internal pad pulls are not a substitute for correctly sized external I²C pull-ups. Never assume all PHYTEC interfaces use 3.3 V. Do not change PMIC-bus pad settings or speed experimentally on a production board.

.. END:warning:0:1:2

.. START:section:0:2
Device tree hierarchy and resource ownership
============================================

.. END:section:0:2

.. START:main_content:0:2
A DTS is a board description compiled into a DTB. A DTSI is an included source fragment. The SoC DTSI normally declares the controller register region, interrupt, compatible string, clock and power resources. The SoM DTSI adds module-specific devices; the carrier DTS adds board routing and onboard devices. The final board variant can override properties inherited from earlier includes.

.. END:main_content:0:2

.. START:image:0:2:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Typical source composition; the exact include hierarchy is release-specific.

.. END:image:0:2:0

|

.. START:table:0:2:1

.. csv-table:: Table 3. PHYTEC device tree source hierarchy
   :header: "Board", "Main reference files"
   :align: center
   :class: align-center

   "Segin", "imx6ul.dtsi; imx6ul-phytec-phycore-som.dtsi; imx6ul-phytec-segin.dtsi; matching RDK DTS"
   "Pollux", "imx8mp.dtsi; imx8mp-phycore-som.dtsi; imx8mp-phyboard-pollux-rdk.dts"
   "Wega", "am33xx.dtsi; am33xx-l4.dtsi; am335x-phycore-som.dtsi; am335x-wega.dtsi; am335x-wega-rdk.dts"
   "Lyra", "k3-am62-main.dtsi; k3-am62-phycore-som.dtsi; k3-am625-phyboard-lyra-rdk.dts"

.. END:table:0:2:1

Use &label to amend an existing controller instead of duplicating its node. A label is a source symbol, not the Linux adapter number. A phandle such as <&pinctrl_i2c1> is a reference to another node. The final effective tree determines whether a node is enabled.

.. START:section:0:3
Understanding controller and child properties
=============================================

.. END:section:0:3

.. START:main_content:0:3
Two types of devices exist in a typical I²C device tree: the memory-mapped SoC controller and its I²C target children. A controller reg describes MMIO resources; a child reg describes its bus address. Never substitute an EEPROM register offset or an 8-bit wire address for a 7-bit target address.

.. END:main_content:0:3

.. START:table:0:3:0

.. csv-table:: Table 4. I²C controller and child device properties
   :header: "Property", "Purpose"
   :align: center
   :class: align-center

   "compatible", "Controller: select platform driver; child: identify target and client driver."
   "reg", "Controller: address and size; child: 7-bit bus address in these examples."
   "#address-cells = <1>", "One 32-bit cell for each child address."
   "#size-cells = <0>", "No size cell in an ordinary I²C target reg."
   "clock-frequency", "Requested I²C bus rate in Hz; not the functional clock."
   "pinctrl-names / pinctrl-0", "Named pin states and corresponding pin group references."
   "clocks / interrupts", "Controller resources, generally inherited from SoC DTSI."
   "status", "okay enables a node; disabled excludes it. Omitted status is available."
   "*-supply / interrupts / GPIO", "Target-specific dependencies; follow its binding."

.. END:table:0:3:0

Read the actual SoC controller node
-----------------------------------

.. START:code:0:3:2

.. code-block:: console

       main_i2c1: i2c@20010000 {
           compatible = "ti,am64-i2c", "ti,omap4-i2c";
           reg = <0x00 0x20010000 0x00 0x100>;
           interrupts = <GIC_SPI 162 IRQ_TYPE_LEVEL_HIGH>;
           #address-cells = <1>;
           #size-cells = <0>;
           power-domains = <&k3_pds 103 TI_SCI_PD_EXCLUSIVE>;
           clocks = <&k3_clks 103 2>;
           clock-names = "fck";
           status = "disabled";
       };
   
   Source: Lyra | arch/arm64/boot/dts/ti/k3-am62-main.dtsi, lines 426–437 (DOC07 archive).

.. END:code:0:3:2

MAIN_I2C1 has its own address region and TI SCI clock/power references. A board override adds frequency, pinctrl and child devices. The SoC description is not the place to insert arbitrary carrier peripherals.

.. START:note:0:3:4

.. note::

   |  Do not copy clocks, reset IDs, interrupts or base addresses from a different SoC. The kernel uses the existing hardware description.

.. END:note:0:3:4

.. START:section:0:4
Segin: i.MX6UL I²C1 pinmux and recovery
=======================================

.. END:section:0:4

.. START:main_content:0:4
The Segin SoM maps UART4_TX_DATA and UART4_RX_DATA pads to I²C1. The pad name identifies the physical pad, not the active peripheral function. The pin-function macro expands into five cells; a sixth cell supplies electrical settings and flags.

.. END:main_content:0:4

.. START:code:0:4:0

.. code-block:: console

       pinctrl_i2c1: i2cgrp {
           fsl,pins = <
               MX6UL_PAD_UART4_TX_DATA__I2C1_SCL   0x4001b8b0
               MX6UL_PAD_UART4_RX_DATA__I2C1_SDA   0x4001b8b0
           >;
       };
   
       pinctrl_i2c1_gpio: i2cgpiogrp {
           fsl,pins = <
               MX6UL_PAD_UART4_TX_DATA__GPIO1_IO28 0x4001b8b0
               MX6UL_PAD_UART4_RX_DATA__GPIO1_IO29 0x4001b8b0
           >;
       };
   Source: Segin | arch/arm/boot/dts/imx6ul-phytec-phycore-som.dtsi, lines 178–190 (DOC07 archive).

.. END:code:0:4:0

.. START:code:0:4:1

.. code-block:: c

   #define MX6UL_PAD_UART4_TX_DATA__I2C1_SCL       0x00b4 0x0340 0x05a4 2 1
   Source: Segin | arch/arm/boot/dts/imx6ul-pinfunc.h, lines 269–269 (DOC11 archive).

.. END:code:0:4:1

.. START:code:0:4:2

.. code-block:: c

   #define MX6UL_PAD_UART4_RX_DATA__I2C1_SDA       0x00b8 0x0344 0x05a8 2 2
   Source: Segin | arch/arm/boot/dts/imx6ul-pinfunc.h, lines 277–277 (DOC11 archive).

.. END:code:0:4:2

.. START:table:0:4:3

.. csv-table:: Table 5. Segin I²C pinmux register addresses and modes
   :header: "Signal", "MUX / PAD / input register (physical)", "Mode / daisy"
   :align: center
   :class: align-center

   "SCL", "0x020E00B4 / 0x020E0340 / 0x020E05A4", "2 / 1"
   "SDA", "0x020E00B8 / 0x020E0344 / 0x020E05A8", "2 / 2"

.. END:table:0:4:3

Computed using iomuxc base 0x020E0000 in imx6ul.dtsi:722–725 and the two header macros above.

The 0x40000000 flag is IMX_PAD_SION in the i.MX pinctrl driver. SION forces the input path on; the driver transfers this flag to the mux register and removes it from the pad-control value. The remaining 0x1b8b0 is the pad configuration. Decode individual electrical bits using the matching SoC reference manual before changing it.

.. START:code:0:4:5

.. code-block:: console

   &i2c1 {
       pinctrl-names = "default", "gpio";
       pinctrl-0 = <&pinctrl_i2c1>;
       pinctrl-1 = <&pinctrl_i2c1_gpio>;
       scl-gpios = <&gpio1 28 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
       sda-gpios = <&gpio1 29 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
       clock-frequency = <100000>;
       status = "okay";
   
       eeprom@52 {
           compatible = "catalyst,24c32", "atmel,24c32";
           pagesize = <32>;
           reg = <0x52>;
       };
   };
   Source: Segin | arch/arm/boot/dts/imx6ul-phytec-phycore-som.dtsi, lines 96–110 (DOC07 archive).

.. END:code:0:4:5

The default group selects I²C; the gpio group selects GPIO1 lines 28 and 29 for optional bus recovery. The controller uses 100 kHz, and its EEPROM is at 0x52 (24C32, 32-byte write page). The alias i2c0 = &i2c1 in imx6ul.dtsi:29 means the expected adapter is i2c-0, not i2c-1.

.. START:section:0:5
Pollux: i.MX8MP I²C2 expansion and carrier bus
==============================================

.. END:section:0:5

.. START:main_content:0:5
Pollux uses I²C1 for the SoM PMIC (0x25) and I²C2 for carrier devices. This example uses the carrier I²C2 bus rather than changing the CPU power-management bus.

.. END:main_content:0:5

.. START:code:0:5:0

.. code-block:: console

   csi2_i2c: &i2c2 {
       clock-frequency = <400000>;
       pinctrl-names = "default", "gpio";
       pinctrl-0 = <&pinctrl_i2c2>;
       pinctrl-1 = <&pinctrl_i2c2_gpio>;
       sda-gpios = <&gpio5 17 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
       scl-gpios = <&gpio5 16 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
       status = "okay";
   
       eeprom@51 {
           compatible = "atmel,24c02";
           reg = <0x51>;
           pagesize = <16>;
           vcc-supply = <&reg_vcc_3v3_sw>;
       };
   Source: Pollux | arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts, lines 239–253 (DOC07 archive).

.. END:code:0:5:0

.. START:code:0:5:1

.. code-block:: console

       pinctrl_i2c2: i2c2grp {
           fsl,pins = <
               MX8MP_IOMUXC_I2C2_SCL__I2C2_SCL     0x400001c2
               MX8MP_IOMUXC_I2C2_SDA__I2C2_SDA     0x400001c2
           >;
       };
   
       pinctrl_i2c2_gpio: i2c2gpiogrp {
           fsl,pins = <
               MX8MP_IOMUXC_I2C2_SCL__GPIO5_IO16   0x1e2
               MX8MP_IOMUXC_I2C2_SDA__GPIO5_IO17   0x1e2
           >;
       };
   Source: Pollux | arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts, lines 546–558 (DOC07 archive).

.. END:code:0:5:1

.. START:code:0:5:2

.. code-block:: c

   #define MX8MP_IOMUXC_I2C2_SCL__I2C2_SCL                              0x208 0x468 0x5AC 0x0 0x2
   Source: Pollux | arch/arm64/boot/dts/freescale/imx8mp-pinfunc.h, lines 702–702 (DOC11 archive).

.. END:code:0:5:2

.. START:code:0:5:3

.. code-block:: c

   #define MX8MP_IOMUXC_I2C2_SDA__I2C2_SDA                              0x20C 0x46C 0x5B0 0x0 0x2
   Source: Pollux | arch/arm64/boot/dts/freescale/imx8mp-pinfunc.h, lines 708–708 (DOC11 archive).

.. END:code:0:5:3

.. START:table:0:5:4

.. csv-table:: Table 6. Pollux I²C pinmux register addresses and modes
   :header: "Signal", "MUX / PAD / input register", "Mode / daisy"
   :align: center
   :class: align-center

   "SCL", "0x30330208 / 0x30330468 / 0x303305AC", "0 / 2"
   "SDA", "0x3033020C / 0x3033046C / 0x303305B0", "0 / 2"

.. END:table:0:5:4

Computed using iomuxc base 0x30330000, imx8mp.dtsi:620–623. Alias i2c1 = &i2c2 at line 31.

The default config 0x400001c2 carries SION plus pad value 0x1c2; the recovery GPIO pads use 0x1e2 and GPIO5 lines 16/17. The exact electrical bit definitions are SoC-specific. The EEPROM at 0x51 has a 16-byte write page and vcc-supply tied to reg_vcc_3v3_sw. The same bus also has an LED controller at 0x62 (lines 255–273). The final adapter is expected to be i2c-1. Any added target must coexist with all fitted devices.

.. START:section:0:6
Wega: AM335x padconf and variant overrides
==========================================

.. END:section:0:6

.. START:main_content:0:6
TI AM335x uses pinctrl-single rather than the NXP six-cell format. The AM33XX_PADCONF macro describes a register offset, electrical configuration and mux mode. Both I²C0 signals use mode 0 and PIN_INPUT to enable the receiver while disabling the internal pull.

.. END:main_content:0:6

.. START:code:0:6:0

.. code-block:: console

       i2c0_pins: pinmux-i2c0 {
           pinctrl-single,pins = <
               AM33XX_PADCONF(AM335X_PIN_I2C0_SDA, PIN_INPUT, MUX_MODE0)
               AM33XX_PADCONF(AM335X_PIN_I2C0_SCL, PIN_INPUT, MUX_MODE0)
           >;
       };
   };
   
   &i2c0 {
       pinctrl-names = "default";
       pinctrl-0 = <&i2c0_pins>;
       clock-frequency = <400000>;
       status = "okay";
   Source: Wega | arch/arm/boot/dts/am335x-phycore-som.dtsi, lines 128–140 (DOC07 archive).

.. END:code:0:6:0

.. START:code:0:6:1

.. code-block:: console

       i2c_tmp102: temp@4b {
           compatible = "ti,tmp102";
           reg = <0x4b>;
           status = "disabled";
       };
   
       i2c_eeprom: eeprom@52 {
           compatible = "atmel,24c32";
           pagesize = <32>;
           reg = <0x52>;
           status = "disabled";
       };
   Source: Wega | arch/arm/boot/dts/am335x-phycore-som.dtsi, lines 146–157 (DOC07 archive).

.. END:code:0:6:1

.. START:code:0:6:2

.. code-block:: console

   #include "am335x-phycore-som.dtsi"
   #include "am335x-wega.dtsi"
   
   /* SoM */
   &gpmc {
       status = "okay";
   };
   
   &i2c_eeprom {
       status = "okay";
   };
   
   &i2c_rtc {
       status = "okay";
   Source: Wega | arch/arm/boot/dts/am335x-wega-rdk.dts, lines 9–22 (DOC07 archive).

.. END:code:0:6:2

.. START:table:0:6:3

.. csv-table:: Table 7. Wega I²C pad register offsets and configuration
   :header: "Signal", "Header address", "Relative offset / config"
   :align: center
   :class: align-center

   "I2C0_SDA", "0x988", "0x188 / 0x28"
   "I2C0_SCL", "0x98C", "0x18C / 0x28"

.. END:table:0:6:3

DOC11: include/dt-bindings/pinctrl/am33xx.h:15–33,143–144; DOC07: include/dt-bindings/pinctrl/omap.h:68. Offset = address − 0x800; PIN_INPUT = BIT(5) | BIT(3), mux 0.

The SoM DTSI marks the EEPROM at 0x52 disabled. The Wega RDK DTS explicitly enables the label &i2c_eeprom, so the effective tree makes it available without redefining its address or compatible. The temperature sensor at 0x4b remains disabled in this RDK example. I²C0 is configured for 400 kHz and alias i2c0 = &i2c0 (am33xx.dtsi:24).

.. START:note:0:6:5

.. note::

   |  An enabled node is a software description, not evidence that the physical device is fitted. Verify the module variant and BOM.

.. END:note:0:6:5

.. START:section:0:7
Lyra: AM625 MAIN_I2C1 and carrier devices
=========================================

.. END:section:0:7

.. START:main_content:0:7
Lyra uses a different TI pad register layout from AM335x. MAIN_I2C1 on the carrier uses native I²C pads with input enabled and internal pull-up selected; this does not establish the physical I/O voltage or external pull-up value.

.. END:main_content:0:7

.. START:code:0:7:0

.. code-block:: console

       main_i2c1_pins_default: main-i2c1-pins-default {
           pinctrl-single,pins = <
               AM62X_IOPAD(0x1e8, PIN_INPUT_PULLUP, 0) /* (B17) I2C1_SCL */
               AM62X_IOPAD(0x1ec, PIN_INPUT_PULLUP, 0) /* (A17) I2C1_SDA */
           >;
       };
   Source: Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts, lines 193–198 (DOC07 archive).

.. END:code:0:7:0

.. START:code:0:7:1

.. code-block:: console

   &main_i2c1 {
       pinctrl-names = "default";
       pinctrl-0 = <&main_i2c1_pins_default>;
       clock-frequency = <100000>;
       status = "okay";
   
       audio_codec: audio-codec@18 {
           pinctrl-names = "default";
           pinctrl-0 = <&audio_ext_refclk1_pins_default>;
   
           #sound-dai-cells = <0>;
           compatible = "ti,tlv320aic3007";
           reg = <0x18>;
   Source: Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts, lines 323–335 (DOC07 archive).

.. END:code:0:7:1

.. START:code:0:7:2

.. code-block:: console

       eeprom@51 {
           compatible = "atmel,24c02";
           pagesize = <16>;
           reg = <0x51>;
       };
   Source: Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts, lines 361–365 (DOC07 archive).

.. END:code:0:7:2

.. START:table:0:7:3

.. csv-table:: Table 8. Lyra I²C pad register addresses and configuration
   :header: "Signal / ball", "Pad offset", "Physical address / value"
   :align: center
   :class: align-center

   "SCL / B17", "0x1E8", "0x000F41E8 / 0x60000"
   "SDA / A17", "0x1EC", "0x000F41EC / 0x60000"

.. END:table:0:7:3

DOC07: k3-am62-main.dtsi:231–236 (base 0xF4000); DOC11: k3-pinctrl.h:11–30,47 (PIN_INPUT_PULLUP = BIT(18) | BIT(17); mux 0).

The carrier bus is configured for 100 kHz. Its 24C02 EEPROM is at 0x51; the audio codec is at 0x18, GPIO expander at 0x21 and HDMI bridge at 0x39. MAIN_I2C0 in the SoM instead uses 400 kHz and hosts TPS65219 at 0x30. Only MAIN_I2C0 is explicitly aliased i2c0 in the inspected SoM DTSI; MAIN_I2C1 numbering must be confirmed on the running board.

.. START:note:0:7:5

.. note::

   |  Do not use AM335x pad flags on AM62x. The same pinctrl-single driver does not imply identical hardware bit fields.

.. END:note:0:7:5

.. START:section:0:8
How Linux creates and binds an I²C client
=========================================

.. END:section:0:8

.. START:image:0:8:0

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Device tree to driver binding. A client can exist even when hardware communication fails.

.. END:image:0:8:0

|

.. START:code:0:8:1

.. code-block:: c

       ret = of_i2c_get_board_info(&adap->dev, node, &info);
       if (ret)
           return ERR_PTR(ret);
   
       client = i2c_new_client_device(adap, &info);
       if (IS_ERR(client))
           dev_err(&adap->dev, "of_i2c: Failure registering %pOF\n", node);
   
       return client;
   Source: Pollux | drivers/i2c/i2c-core-of.c, lines 74–82 (DOC13 archive).

.. END:code:0:8:1

.. START:code:0:8:2

.. code-block:: c

       for_each_available_child_of_node(bus, node) {
           if (of_node_test_and_set_flag(node, OF_POPULATED))
               continue;
   
           client = of_i2c_register_device(adap, node);
           if (IS_ERR(client)) {
               dev_err(&adap->dev,
                    "Failed to create I2C device for %pOF\n",
                    node);
               of_node_clear_flag(node, OF_POPULATED);
   Source: Pollux | drivers/i2c/i2c-core-of.c, lines 100–109 (DOC13 archive).

.. END:code:0:8:2

.. START:code:0:8:3

.. code-block:: c

       /* Attempt an OF style match */
       if (i2c_of_match_device(drv->of_match_table, client))
           return 1;
   
       /* Then ACPI style match */
       if (acpi_driver_match_device(dev, drv))
           return 1;
   Source: Pollux | drivers/i2c/i2c-core-base.c, lines 142–148 (DOC13 archive).

.. END:code:0:8:3

In Pollux i2c-core-of.c:35–53, reg becomes info->addr and the OF node is associated with the client. i2c_new_client_device() registers the client. i2c_device_match() attempts OF matching first. When the match succeeds, the bus probe invokes the client driver (core-base.c:583–584). This is distinct from controller probing, which registers the adapter itself.

.. START:section:0:9
AT24 EEPROM: compatible to driver and NVMEM
===========================================

.. END:section:0:9

.. START:main_content:0:9
The AT24 driver provides access to serial EEPROMs through the NVMEM framework. Its OF table contains supported compatible strings. The chip data determines capacity and internal address width, while optional DTS properties refine the setup. It is not an arbitrary register-based sensor driver.

.. END:main_content:0:9

.. START:code:0:9:0

.. code-block:: c

       { .compatible = "atmel,24c02",      .data = &at24_data_24c02 },
   Source: Pollux | drivers/misc/eeprom/at24.c, lines 243–243 (DOC13 archive).

.. END:code:0:9:0

.. START:code:0:9:1

.. code-block:: c

       { .compatible = "atmel,24c32",      .data = &at24_data_24c32 },
   Source: Pollux | drivers/misc/eeprom/at24.c, lines 254–254 (DOC13 archive).

.. END:code:0:9:1

.. START:code:0:9:2

.. code-block:: c

       err = device_property_read_u32(dev, "pagesize", &page_size);
       if (err)
           /*
            * This is slow, but we can't know all eeproms, so we better
            * play safe. Specifying custom eeprom-types via device tree
            * or properties is recommended anyhow.
            */
           page_size = 1;
   
       flags = cdata->flags;
       if (device_property_present(dev, "read-only"))
           flags |= AT24_FLAG_READONLY;
       if (device_property_present(dev, "no-read-rollover"))
           flags |= AT24_FLAG_NO_RDROL;
   Source: Pollux | drivers/misc/eeprom/at24.c, lines 608–621 (DOC13 archive).

.. END:code:0:9:2

.. START:table:0:9:3

.. csv-table:: Table 9. AT24 EEPROM device tree properties
   :header: "Property", "Meaning"
   :align: center
   :class: align-center

   "compatible = ""atmel,24c02""", "2 kbit / 256-byte EEPROM model."
   "compatible = ""atmel,24c32""", "32 kbit / 4096-byte EEPROM model."
   "reg = <0x51>", "7-bit target address, not memory offset."
   "pagesize = <16>", "Write page size in bytes for the selected example."
   "read-only", "Boolean property to prevent writes through the driver."
   "vcc-supply", "Phandle to the real regulator powering the chip."

.. END:table:0:9:3

In this driver, at24_probe reads pagesize, read-only, address-width and size (lines 608–643). It configures the Regmap register width at line 672 and registers NVMEM at line 759. A 24C32 typically has a 16-bit internal address; the 24C02 has an 8-bit internal address. Do not confuse this with the 7-bit I²C target address.

.. START:warning:0:9:5

.. warning::

   |  An incorrect write page size can corrupt stored data. Do not write to board identity, MAC-address or calibration EEPROMs. Check the exact device datasheet and PHYTEC usage before modifying any property.

.. END:warning:0:9:5

.. START:section:0:10
Client dependencies: power, interrupt and GPIO
==============================================

.. END:section:0:10

.. START:main_content:0:10
An I²C child can supply services to other nodes. A PMIC exposes regulators; a GPIO expander exposes GPIO lines; an audio codec exposes a sound interface. These devices need more than compatible and address, because their bindings describe electrical dependencies and subsystem-specific resources.

.. END:main_content:0:10

.. START:code:0:10:0

.. code-block:: console

       gpio_exp: gpio-expander@21 {
           pinctrl-names = "default";
           pinctrl-0 = <&gpio_exp_int_pins_default>;
           compatible = "nxp,pcf8574";
           reg = <0x21>;
           interrupt-parent = <&main_gpio1>;
           interrupts = <49 0>;
           #gpio-cells = <2>;
           gpio-controller;
           interrupt-controller;
           #interrupt-cells = <2>;
           gpio-line-names = "", "GPIO1_CAN0_nEN",
                     "GPIO2_LED2", "GPIO3_LVDS_GPIO",
                     "GPIO4_BUT2", "GPIO5_LVDS_BKLT_EN",
                     "GPIO6_ETH1_USER_RESET", "GPIO7_AUDIO_USER_RESET";
       };
   Source: Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts, lines 344–359 (DOC07 archive).

.. END:code:0:10:0

The PCF8574 at 0x21 is a GPIO controller with two-cell GPIO specifiers, and it is also described as an interrupt controller. The interrupt-parent points to main_gpio1 and interrupts identifies line 49 with flags 0 as written in the source. Do not copy this value to another board: check the binding and actual IRQ wiring. gpio-line-names records board functions including CAN enable, LED and reset signals.

.. START:code:0:10:2

.. code-block:: console

           AVDD-supply = <&vcc_3v3_sw>;
           IOVDD-supply = <&vcc_3v3_sw>;
           DRVDD-supply = <&vcc_3v3_sw>;
           DVDD-supply = <&vcc_1v8>;
       };
   Source: Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts, lines 338–342 (DOC07 archive).

.. END:code:0:10:2

The audio codec uses four named supply references, three tied to vcc_3v3_sw and one to vcc_1v8. Such properties describe the power rails expected by the specific driver. In the supplied Lyra .config, CONFIG_GPIO_PCF857X=y and CONFIG_SND_SOC_TLV320AIC3X_I2C=m; the source archive does not contain their complete client driver implementations.

.. START:warning:0:10:4

.. warning::

   |  Do not unbind or force-access a PMIC, GPIO expander or other system-critical I²C client. This may switch off supplies, reset hardware or corrupt the board state.

.. END:warning:0:10:4

.. START:section:0:11
How to integrate a new target safely
====================================

.. END:section:0:11

.. START:main_content:0:11
Worked planning exercise: adding an external 24C02-compatible EEPROM to the existing Pollux I²C2 bus. This example is illustrative and not a confirmed hardware modification. Use it only after verifying the actual part, bus voltage, target address straps, existing devices and physical carrier routing. Prefer a non-critical test setup.

.. END:main_content:0:11

.. START:table:0:11:0

.. csv-table:: Table 10. External I²C peripheral integration procedure
   :header: "Step", "Action"
   :align: center
   :class: align-center

   "1. Identify bus", "Find &i2c2 in the matching Pollux board DTS. Inspect the live adapter path and schematic."
   "2. Confirm address", "0x51 and 0x62 are already described. Check all other fitted devices and variants. Choose an unused supported address."
   "3. Check hardware", "Confirm 3.3 V compatibility only if the matching hardware documentation establishes it; connect common ground and verify pull-ups."
   "4. Check binding", "Read at24.yaml and the actual chip datasheet; verify compatible, capacity and page size."
   "5. Add node", "Amend the existing controller; preserve its pinctrl, frequency and children."
   "6. Build / verify", "Compile matching DTB, boot and inspect driver binding before reading."

.. END:table:0:11:0

Illustrative board DTS addition (not an existing source excerpt)
----------------------------------------------------------------

.. START:code:0:11:2

.. code-block:: console

   &i2c2 {
       test_eeprom: eeprom@50 {
           compatible = "atmel,24c02";
           reg = <0x50>;
           pagesize = <8>;
           read-only;
           vcc-supply = <&reg_vcc_3v3_sw>;
       };
   };

.. END:code:0:11:2

This example assumes the selected test EEPROM supports address 0x50 and an 8-byte page, and is physically powered by reg_vcc_3v3_sw. If the rail is different, use the correct supply reference. Address 0x50 is a candidate, not a verified free address. Check the complete effective DT and board before use. Do not add the node if it already exists.

.. START:note:0:11:4

.. note::

   |  A driver may probe immediately at boot. Avoid connecting unknown devices to critical system buses. Leave the test node disabled until the electrical and address checks are complete.

.. END:note:0:11:4

.. START:section:0:12
Recovery states and kernel configuration
========================================

.. END:section:0:12

.. START:main_content:0:12
The NXP examples contain two pinctrl states. The default state routes the hardware I²C signals; the GPIO state allows a driver-controlled recovery sequence on the same physical lines. This is not a second bus or permission for userspace to toggle the pins while the driver owns them.

.. END:main_content:0:12

.. START:code:0:12:0

.. code-block:: c

   static void i2c_imx_prepare_recovery(struct i2c_adapter *adap)
   {
       struct imx_i2c_struct *i2c_imx;
   
       i2c_imx = container_of(adap, struct imx_i2c_struct, adapter);
   
       pinctrl_select_state(i2c_imx->pinctrl, i2c_imx->pinctrl_pins_gpio);
   }
   
   static void i2c_imx_unprepare_recovery(struct i2c_adapter *adap)
   {
       struct imx_i2c_struct *i2c_imx;
   
       i2c_imx = container_of(adap, struct imx_i2c_struct, adapter);
   
       pinctrl_select_state(i2c_imx->pinctrl, i2c_imx->pinctrl_pins_default);
   }
   
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 1551–1568 (DOC13 archive).

.. END:code:0:12:0

.. START:code:0:12:1

.. code-block:: c

       i2c_imx->pinctrl_pins_default = pinctrl_lookup_state(i2c_imx->pinctrl,
               PINCTRL_STATE_DEFAULT);
       i2c_imx->pinctrl_pins_gpio = pinctrl_lookup_state(i2c_imx->pinctrl,
               "gpio");
       rinfo->sda_gpiod = devm_gpiod_get(&pdev->dev, "sda", GPIOD_IN);
       rinfo->scl_gpiod = devm_gpiod_get(&pdev->dev, "scl", GPIOD_OUT_HIGH_OPEN_DRAIN);
   
       if (PTR_ERR(rinfo->sda_gpiod) == -EPROBE_DEFER ||
           PTR_ERR(rinfo->scl_gpiod) == -EPROBE_DEFER) {
           return -EPROBE_DEFER;
       } else if (IS_ERR(rinfo->sda_gpiod) ||
              IS_ERR(rinfo->scl_gpiod) ||
              IS_ERR(i2c_imx->pinctrl_pins_default) ||
              IS_ERR(i2c_imx->pinctrl_pins_gpio)) {
           dev_dbg(&pdev->dev, "recovery information incomplete\n");
           return 0;
       }
   
       dev_dbg(&pdev->dev, "using scl%s for recovery\n",
           rinfo->sda_gpiod ? ",sda" : "");
   
       rinfo->prepare_recovery = i2c_imx_prepare_recovery;
       rinfo->unprepare_recovery = i2c_imx_unprepare_recovery;
       rinfo->recover_bus = i2c_generic_scl_recovery;
       i2c_imx->adapter.bus_recovery_info = rinfo;
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 1591–1615 (DOC13 archive).

.. END:code:0:12:1

The driver looks up the states and supplies recovery callbacks when sufficient resources are available. Generic SCL recovery is optional; it does not guarantee that a stuck target can be released. TI recovery support must be checked separately in its controller driver and board DTS.

.. START:table:0:12:3

.. csv-table:: Table 11. I²C kernel configuration options
   :header: "Option", "Purpose / observed configuration"
   :align: center
   :class: align-center

   "CONFIG_I2C_IMX", "Pollux y; controller driver."
   "CONFIG_I2C_OMAP", "Lyra y; controller driver."
   "CONFIG_EEPROM_AT24", "Pollux m; Lyra m; EEPROM driver."
   "CONFIG_I2C_CHARDEV", "Pollux y; Lyra y; optional userspace adapter interface."

.. END:table:0:12:3

DOC13 .config files: Pollux lines 2201,3516,3580; Lyra lines 2019,3211,3269. Segin and Wega .config files not supplied.

Use the BSP configuration mechanism to enable a required client module. Device tree alone cannot instantiate a working driver if support is missing. Conversely, a client may bind without /dev/i2c-N, because i2c-dev is optional for kernel clients.

.. START:section:0:13
Build and deploy the matching device tree
=========================================

.. END:section:0:13

.. START:main_content:0:13
Work in the source tree and cross-compilation environment belonging to the exact deployed PHYTEC BSP. Preserve original files, review the diff, and verify which final DTS is built by the kernel or Yocto recipe. Do not replace the board DTB with one from another board or kernel release.

.. END:main_content:0:13

.. START:code:0:13:0

.. code-block:: bash

   # Host: select the actual kernel directory first
   $ git status --short
   $ git diff -- arch/arm/boot/dts arch/arm64/boot/dts
   # Example for Pollux/Lyra, configured ARM64 build:
   $ make ARCH=arm64 dtbs
   # For Segin/Wega use ARCH=arm with the correct toolchain.
   # Yocto: from the configured build environment
   $ bitbake virtual/kernel
   # Inspect the generated DTB (host dtc must be installed)
   $ dtc -I dtb -O dts -o /tmp/board-effective.dts board.dtb
   # board.dtb above is a placeholder for the actual output.
   $ grep -n -A8 -B3 "eeprom@50" /tmp/board-effective.dts

.. END:code:0:13:0

For a Yocto project, preserve the source change in the appropriate layer/patch or recipe; a modification inside a temporary work directory is not a reproducible BSP change. Use the configured output directory (O= if applicable). Run binding checks (dtbs_check) when the kernel tree and required schema tooling support them.

Deployment and rollback
-----------------------

Identify the bootloader-selected DTB, overlay list and boot partition according to the board’s BSP release. Back up the working DTB and boot configuration. Deploy the new DTB and any required matching kernel modules using the supported mechanism. Boot with a serial recovery console available. If the board fails to boot, restore the original DTB or boot a known-good recovery image.

.. START:note:0:13:3

.. note::

   |  No universal /boot filename or overlay command applies to all four PHYTEC BSPs. Build and deployment examples require adaptation to the exact release; none were executed for this guide.

.. END:note:0:13:3

.. START:section:0:14
Verify the live tree, client binding and troubleshooting
========================================================

.. END:section:0:14

.. START:code:0:14:0

.. code-block:: bash

   # Target PHYTEC Linux: inspection only
   $ uname -r
   $ tr -d "\0" </proc/device-tree/model; echo
   $ for a in /sys/class/i2c-adapter/i2c-*; do
       [ -e "$a" ] || continue
       echo "$a"; cat "$a/name"
       readlink -f "$a/device/of_node"
   done
   $ ls -l /sys/bus/i2c/devices/
   # Replace N with the confirmed adapter number.
   # Example address 0x51: inspect N-0051.
   $ ls -l /sys/bus/i2c/devices/N-0051/{of_node,driver}
   $ dmesg | grep -Ei "i2c|at24|defer|pinctrl"
   $ ls /sys/bus/nvmem/devices/ 2>/dev/null
   # Optional, if installed: i2cdetect -l (list, not scan)

.. END:code:0:14:0

.. START:table:0:14:1

.. csv-table:: Table 12. I²C device integration troubleshooting checks
   :header: "Symptom", "What to inspect"
   :align: center
   :class: align-center

   "No adapter", "Controller status, compatible, driver config and clock/power resources."
   "No client", "Live DT child status, reg, effective DTB and adapter path."
   "Client but no driver link", "Compatible match, module availability, deferred probe or probe failure."
   "Address collision", "Complete bus device tree, hardware address straps and mux channel."
   "NACK or timeout", "Power, pad routing, pull-ups and electrical bus health; see Document 15."

.. END:table:0:14:1

References and verification limits
----------------------------------

| DOC07_Clock_References.zip: actual PHYTEC SoC/SoM/carrier DTS files.
| DOC11_UART_Pinmux_References.zip: pinctrl drivers and headers.
| DOC13_I2C_References.zip: I²C core, controller drivers, AT24, bindings and configs.
| PHYTEC Schedule 2 Documents 04–06: hardware tracing and interface identification. In the source archives, paths and line numbers in this guide refer to the supplied revisions.

.. START:note:0:14:3

.. note::

   |  No new peripheral was connected, no DTB was compiled/deployed, and no physical bus or register values were measured. The i.MX electrical flag details beyond SION require the matching SoC reference manual. Document 15 will cover safe bus testing.

.. END:note:0:14:3
