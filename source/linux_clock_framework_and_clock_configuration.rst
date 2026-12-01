.. _linux-clock-framework-and-clock-configuration:

=============================================
Linux Clock Framework and Clock Configuration
=============================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:main_content:0:0
Follow a peripheral from its PHYTEC board DTS to the SoC clock provider, decode its clock specifier, identify the provider implementation, understand the Common Clock Framework (CCF), and verify the resulting clock state on a running board.

.. END:main_content:0:0

.. START:table:0:0:0

.. csv-table:: Table 1. PHYTEC reference platforms and kernel versions
   :header: "PHYTEC platform", "Kernel Makefile version", "Architecture"
   :align: center
   :class: align-center

   "phyBOARD-Segin / i.MX6UL", "5.10.76", "ARM"
   "phyBOARD-Pollux / i.MX8MP", "6.6.23", "ARM64"
   "phyBOARD-Wega / AM335x", "5.15.82", "ARM"
   "phyBOARD-Lyra / AM625", "6.1.46", "ARM64"

.. END:table:0:0:0

Guide map
---------

.. START:table:0:0:2

.. csv-table:: Table 2. Clock framework learning topics
   :header: "Topic group", "Subject"
   :align: center
   :class: align-center

   "Fundamentals", "Clock fundamentals, CCF architecture, device tree properties"
   "Segin", "Segin: UART1 and I²C1 clock paths"
   "Pollux", "Pollux: UART2 parent assignment and ECSPI1 rate"
   "Wega and Lyra", "Wega: clock-control modules; Lyra: TI SCI"
   "Verification", "Consumer API, configuration workflow, runtime checks, troubleshooting and references"

.. END:table:0:0:2

Prerequisites: Linux development host, the matching PHYTEC kernel source, board model/revision, BSP build environment, and access to a target console for runtime verification. Source files are cited using [S], [P], [W] and [L].

.. START:section:0:1
Clock fundamentals
==================

.. END:section:0:1

.. START:main_content:0:1
A clock is a periodic timing signal used by synchronous digital circuits. A peripheral controller needs an internal clock to operate its logic, register interface or protocol engine. Different clock domains may run at different frequencies and may be switched off when idle.

.. END:main_content:0:1

.. START:table:0:1:0

.. csv-table:: Table 3. Clock tree building blocks and their functions
   :header: "Building block", "Purpose", "Practical meaning"
   :align: center
   :class: align-center

   "Oscillator", "Reference frequency", "Stable starting point for a clock tree"
   "PLL", "Synthesizes higher or derived frequencies", "Shared source for several domains"
   "Mux", "Selects one parent", "Choose a supported source"
   "Divider", "Reduces parent frequency", "Determine a feasible child rate"
   "Gate", "Enables/disables clock propagation", "Save power when peripheral is idle"
   "Composite", "Combines clock functions", "One object may control mux, divider and gate"

.. END:table:0:1:0

Conceptual distribution
-----------------------

.. START:table:0:1:2

.. csv-table:: Table 4. Illustrative clock distribution path
   :header: "Stage", "Illustrative path"
   :align: center
   :class: align-center

   "Reference", "24 MHz oscillator"
   "PLL / fixed factor", "800 MHz source"
   "Mux and divider", "Select 800 MHz; divide by 10"
   "Gate", "80 MHz peripheral root"
   "Controller", "Generates protocol timing from root clock"

.. END:table:0:1:2

This numerical example illustrates the arithmetic, not a measured clock tree. Pollux ECSPI1 requests an 800 MHz parent and 80 MHz root in its supplied DTSI; the effective rate depends on hardware and driver constraints.

Internal clock versus external signal
-------------------------------------

.. START:table:0:1:5

.. csv-table:: Table 5. Controller clocks and external interface timing
   :header: "Interface", "Controller clock", "External timing"
   :align: center
   :class: align-center

   "UART", "Functional clock used to calculate baud", "115200 baud is not a 115200 Hz root clock"
   "I²C", "Controller input clock", "clock-frequency requests SCL bus speed"
   "SPI", "Controller input clock", "spi-max-frequency limits a device’s SCLK"

.. END:table:0:1:5

Do not change a PLL or shared parent just to change a UART baud rate, I²C bus speed or SPI device speed. First use the interface-specific setting and verify timing constraints.

.. START:section:0:2
Common Clock Framework architecture
===================================

.. END:section:0:2

.. START:main_content:0:2
CCF provides a common interface for Linux drivers to request clocks, manage parent relationships, enable/disable clocks and query or request rates. Hardware-specific clock providers implement operations while the framework manages the logical tree and shared references.

.. END:main_content:0:2

.. START:table:0:2:0

.. csv-table:: Table 6. Linux Common Clock Framework layers
   :header: "Layer", "Role / implementation"
   :align: center
   :class: align-center

   "Consumer driver", "Requests a struct clk handle and uses the consumer API"
   "CCF core", "drivers/clk/clk.c: topology, rates, locks and usage counts"
   "Provider interface", "include/linux/clk-provider.h: struct clk_hw and struct clk_ops"
   "Provider driver", "NXP CCM, TI clock-control or TI SCI implementation"
   "Hardware / firmware", "Clock control registers or firmware-managed resources"

.. END:table:0:2:0

Kernel objects and lifecycle
----------------------------

struct clk is the consumer-facing handle; struct clk_core stores shared clock state and topology; struct clk_hw links the provider to the core. A provider registers clock hardware and exposes it to device tree consumers through a lookup function. A consumer can request a named clock, prepare it, enable it, use the peripheral, then disable and unprepare it.

.. START:code:0:2:2

.. code-block:: c

   static inline int clk_prepare_enable(struct clk *clk)
   {
       int ret;
   
       ret = clk_prepare(clk);
       if (ret)
           return ret;
       ret = clk_enable(clk);
       if (ret)
           clk_unprepare(clk);
   
       return ret;
   }

.. END:code:0:2:2

Source [P] include/linux/clk.h, lines 1068–1080.

Preparation may sleep, while enable operations must be suitable for the framework’s atomic enable path. The helper rolls back preparation when enable fails. CCF recursively handles parent clocks and tracks references; balanced calls are important even when multiple consumers share one gate.

.. START:code:0:2:5

.. code-block:: c

   static int clk_core_prepare(struct clk_core *core)
   ret = clk_core_prepare(core->parent);
   static int clk_core_enable(struct clk_core *core)
   ret = clk_core_enable(core->parent);

.. END:code:0:2:5

Source [P] drivers/clk/clk.c, selected lines 1005, 1019, 1143, 1157 (non-contiguous).

A zero software enable count is not proof that a clock is physically stopped: firmware, critical clocks, shared gates or prepare-only providers may affect actual state.

.. START:section:0:3
Device tree clock properties
============================

.. END:section:0:3

.. START:main_content:0:3
A device tree clock reference contains a phandle (provider label) and the arguments defined by that provider’s binding. The number of arguments is specified by #clock-cells, not by the peripheral driver.

.. END:main_content:0:3

.. START:table:0:3:0

.. csv-table:: Table 7. Device tree clock properties
   :header: "Property", "Meaning"
   :align: center
   :class: align-center

   "#clock-cells", "Number of provider-specific arguments"
   "clocks", "Ordered list of input clock specifiers"
   "clock-names", "Names matched to the list of input clocks"
   "assigned-clocks", "Clock(s) whose initial settings are requested"
   "assigned-clock-parents", "Desired parent(s), aligned with assigned-clocks"
   "assigned-clock-rates", "Desired rate(s) in Hz; 0 skips an entry"
   "clock-frequency", "Binding-specific property; not universally a CCF root rate"

.. END:table:0:3:0

Decode the four source formats
------------------------------

.. START:table:0:3:2

.. csv-table:: Table 8. Platform-specific clock configuration examples
   :header: "Platform", "Example / interpretation"
   :align: center
   :class: align-center

   "Segin", "<&clks IMX6UL_CLK_UART1_SERIAL> — one clock ID"
   "Pollux", "<&clk IMX8MP_CLK_UART2_ROOT> — one clock ID"
   "Wega", "<&l4_wkup_clkctrl AM3_L4_WKUP_UART1_CLKCTRL 0> — module offset and clock bit/index"
   "Lyra", "<&k3_clks 146 0> — TI SCI device ID and clock ID"

.. END:table:0:3:2

A board DTS usually enables or customizes a controller defined in the SoC DTSI. Follow its #include chain, then inspect every &label override, including overlays. A later property replaces an earlier property of the same name; a board fragment does not need to repeat inherited clocks.

Assigned-clock settings are requests, not a guarantee of the resulting rate. Do not set incompatible parents/rates for a shared clock in different consumers. Refer to the matching provider binding and verify the live DT and runtime clock tree.

.. START:section:0:4
NXP i.MX6UL • Segin UART1
=========================

.. END:section:0:4

.. START:main_content:0:4
Reference board: full-featured Segin with eMMC. Start in the supplied imx6ul-phytec-segin-ff-rdk-emmc.dts; it includes imx6ul.dtsi, the phyCORE SoM and Segin carrier fragments.

.. END:main_content:0:4

.. START:code:0:4:0

.. code-block:: console

   &uart1 {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_uart1>;
       status = "okay";
   };

.. END:code:0:4:0

Source [S] arch/arm/boot/dts/imx6ul-phytec-phycore-som.dtsi, lines 116–120.

.. START:code:0:4:2

.. code-block:: console

   uart1: serial@2020000 {
       compatible = "fsl,imx6ul-uart",
                "fsl,imx6q-uart";
       reg = <0x02020000 0x4000>;
       interrupts = <GIC_SPI 26 IRQ_TYPE_LEVEL_HIGH>;
       clocks = <&clks IMX6UL_CLK_UART1_IPG>,
            <&clks IMX6UL_CLK_UART1_SERIAL>;
       clock-names = "ipg", "per";
       status = "disabled";
   };

.. END:code:0:4:2

Source [S] arch/arm/boot/dts/imx6ul.dtsi, lines 278–287.

.. START:code:0:4:4

.. code-block:: console

   clks: clock-controller@20c4000 {
       compatible = "fsl,imx6ul-ccm";
       reg = <0x020c4000 0x4000>;
       interrupts = <GIC_SPI 87 IRQ_TYPE_LEVEL_HIGH>,
                <GIC_SPI 88 IRQ_TYPE_LEVEL_HIGH>;
       #clock-cells = <1>;
       clocks = <&ckil>, <&osc>, <&ipp_di0>, <&ipp_di1>;
       clock-names = "ckil", "osc", "ipp_di0", "ipp_di1";

.. END:code:0:4:4

Source [S] arch/arm/boot/dts/imx6ul.dtsi, lines 565–572.

Read the consumer
-----------------

UART1 is enabled by the SoM fragment. The SoC node supplies separate ipg (register/interface clock) and per (functional serial clock) handles. Their ID values are 189 and 190 in the supplied imx6ul-clock.h. Both are looked up in the CCM provider indexed by one argument.

Board pinctrl selects the UART pads; the CCM supplies controller clocks. Correct pinmux alone does not establish working UART timing.

.. START:section:0:5
Segin • Follow the clock provider
=================================

.. END:section:0:5

UART gate, mux and divider
--------------------------

.. START:code:0:5:1

.. code-block:: c

   static const char *uart_sels[] = { "pll3_80m", "osc", };
   hws[IMX6UL_CLK_UART_SEL]      = imx_clk_hw_mux("uart_sel",  base + 0x24, 6,  1, uart_sels, ARRAY_SIZE(uart_sels));
   hws[IMX6UL_CLK_UART_PODF]   = imx_clk_hw_divider("uart_podf",      "uart_sel",      base + 0x24, 0,  6);
   hws[IMX6UL_CLK_UART1_IPG]   = imx_clk_hw_gate2("uart1_ipg", "ipg",      base + 0x7c,    24);
   hws[IMX6UL_CLK_UART1_SERIAL]    = imx_clk_hw_gate2("uart1_serial",  "uart_podf",    base + 0x7c,    24);
   of_clk_add_hw_provider(np, of_clk_hw_onecell_get, clk_hw_data);
   CLK_OF_DECLARE(imx6ul, "fsl,imx6ul-ccm", imx6ul_clocks_init);

.. END:code:0:5:1

Source [S] drivers/clk/imx/clk-imx6ul.c, selected lines 54, 258, 301, 435, 436, 471, 515 (non-contiguous).

The source shows two logical UART1 clocks sharing the same gate register location (CCM offset 0x7c, shift 24), with different parent paths. The serial parent is uart_podf, derived from uart_sel (pll3_80m or osc). The ipg parent is ipg. Do not infer that these are two independently controllable physical gate bits.

.. START:table:0:5:4

.. csv-table:: Table 9. Consumer clock, provider and parent relationships
   :header: "Consumer", "Provider clock", "Parent"
   :align: center
   :class: align-center

   "UART1 ipg", "uart1_ipg", "ipg"
   "UART1 per", "uart1_serial", "uart_podf → uart_sel"
   "I²C1", "i2c1", "perclk"

.. END:table:0:5:4

I²C1 example
------------

.. START:code:0:5:6

.. code-block:: console

   i2c1: i2c@21a0000 {
       #address-cells = <1>;
       #size-cells = <0>;
       compatible = "fsl,imx6ul-i2c", "fsl,imx21-i2c";
       reg = <0x021a0000 0x4000>;
       interrupts = <GIC_SPI 36 IRQ_TYPE_LEVEL_HIGH>;
       clocks = <&clks IMX6UL_CLK_I2C1>;
       status = "disabled";
   };

.. END:code:0:5:6

Source [S] arch/arm/boot/dts/imx6ul.dtsi, lines 929–937.

.. START:code:0:5:8

.. code-block:: c

   hws[IMX6UL_CLK_I2C1]        = imx_clk_hw_gate2("i2c1",      "perclk",   base + 0x70,    6);
   hws[IMX6UL_CLK_PERCLK]      = imx_clk_hw_divider("perclk",     "perclk_sel",    base + 0x1c, 0,  6);

.. END:code:0:5:8

Source [S] drivers/clk/imx/clk-imx6ul.c, selected lines 383, 295 (non-contiguous).

The SoM fragment defines clock-frequency = <100000> for I²C1; the binding ID IMX6UL_CLK_I2C1 is 156. The 100 kHz bus request is separate from the perclk-derived controller clock. Check any carrier/overlay overrides before assuming the live bus speed.

.. START:section:0:6
NXP i.MX8MP • Pollux UART2
==========================

.. END:section:0:6

.. START:main_content:0:6
Reference board: imx8mp-phyboard-pollux-rdk.dts includes imx8mp-phycore-som.dtsi, which includes imx8mp.dtsi. This tree has a different CCM implementation from i.MX6UL.

.. END:main_content:0:6

.. START:code:0:6:0

.. code-block:: console

   &uart2 {
       assigned-clocks = <&clk IMX8MP_CLK_UART2>;
       assigned-clock-parents = <&clk IMX8MP_SYS_PLL1_80M>;
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_uart2>;
       uart-has-rtscts;
       status = "okay";
   };

.. END:code:0:6:0

Source [P] arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts, lines 413–420.

.. START:code:0:6:2

.. code-block:: console

   uart2: serial@30890000 {
       compatible = "fsl,imx8mp-uart", "fsl,imx6q-uart";
       reg = <0x30890000 0x10000>;
       interrupts = <GIC_SPI 27 IRQ_TYPE_LEVEL_HIGH>;
       clocks = <&clk IMX8MP_CLK_UART2_ROOT>,
            <&clk IMX8MP_CLK_UART2_ROOT>;
       clock-names = "ipg", "per";
       dmas = <&sdma1 24 4 0>, <&sdma1 25 4 0>;
       dma-names = "rx", "tx";
       status = "disabled";
   };

.. END:code:0:6:2

Source [P] arch/arm64/boot/dts/freescale/imx8mp.dtsi, lines 1085–1095.

.. START:code:0:6:4

.. code-block:: c

   hws[IMX8MP_CLK_UART2] = imx8m_clk_hw_composite("uart2", imx8mp_uart2_sels, ccm_base + 0xaf80);
   hws[IMX8MP_CLK_UART2_ROOT] = imx_clk_hw_gate4("uart2_root_clk", "uart2", ccm_base + 0x44a0, 0);
   err = of_clk_add_hw_provider(np, of_clk_hw_onecell_get, clk_hw_data);
   { .compatible = "fsl,imx8mp-ccm" },

.. END:code:0:6:4

Source [P] drivers/clk/imx/clk-imx8mp.c, selected lines 616, 700, 750, 765 (non-contiguous).

The board requests sys_pll1_80m as UART2 parent (ID 49), for composite UART2 clock (ID 143). The UART driver receives the root gate (ID 252) twice, under ipg and per. The board does not explicitly assign a rate here, so do not claim the live UART2 root rate equals 80 MHz without checking the divider.

UART2 is already enabled in this board DTS. Preserve uart-has-rtscts and pinctrl unless hardware review justifies a change; console or RS-485 operation can be affected.

.. START:section:0:7
Pollux • ECSPI1 clock assignment
================================

.. END:section:0:7

.. START:main_content:0:7
A concrete example of setting a parent and a rate is the ECSPI1 controller used by the onboard TPM in the Pollux board source.

.. END:main_content:0:7

.. START:code:0:7:0

.. code-block:: console

   ecspi1: spi@30820000 {
       #address-cells = <1>;
       #size-cells = <0>;
       compatible = "fsl,imx8mp-ecspi", "fsl,imx6ul-ecspi";
       reg = <0x30820000 0x10000>;
       interrupts = <GIC_SPI 31 IRQ_TYPE_LEVEL_HIGH>;
       clocks = <&clk IMX8MP_CLK_ECSPI1_ROOT>,
            <&clk IMX8MP_CLK_ECSPI1_ROOT>;
       clock-names = "ipg", "per";
       assigned-clock-rates = <80000000>;
       assigned-clocks = <&clk IMX8MP_CLK_ECSPI1>;
       assigned-clock-parents = <&clk IMX8MP_SYS_PLL1_800M>;
       dmas = <&sdma1 0 7 1>, <&sdma1 1 7 2>;
       dma-names = "rx", "tx";
       status = "disabled";

.. END:code:0:7:0

Source [P] arch/arm64/boot/dts/freescale/imx8mp.dtsi, lines 1010–1024.

.. START:code:0:7:2

.. code-block:: console

   &ecspi1 {
       #address-cells = <1>;
       #size-cells = <0>;
       cs-gpios = <&gpio5 9 GPIO_ACTIVE_LOW>;
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_ecspi1>;
       status = "okay";
   
       tpm: tpm@0 {
           compatible = "infineon,slb9670", "tcg,tpm_tis-spi";
           reg = <0>;
           spi-max-frequency = <38000000>;
       };

.. END:code:0:7:2

Source [P] arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts, lines 164–176.

.. START:code:0:7:4

.. code-block:: c

   hws[IMX8MP_CLK_ECSPI1] = imx8m_clk_hw_composite("ecspi1", imx8mp_ecspi1_sels, ccm_base + 0xb280);
   hws[IMX8MP_CLK_ECSPI1_ROOT] = imx_clk_hw_gate4("ecspi1_root_clk", "ecspi1", ccm_base + 0x4070, 0);

.. END:code:0:7:4

Source [P] drivers/clk/imx/clk-imx8mp.c, selected lines 622, 659 (non-contiguous).

IMX8MP_SYS_PLL1_800M = 56, IMX8MP_CLK_ECSPI1 = 149 and IMX8MP_CLK_ECSPI1_ROOT = 189 (imx8mp-clock.h). The 80 MHz request applies to the composite clock; the root gate feeds both named inputs. The TPM child requests an SPI maximum of 38 MHz, not 80 MHz. The controller selects an achievable SCLK according to its divider and protocol driver.

This is an existing board configuration, not a recommendation to alter the TPM clock. An actual rate and SPI waveform require runtime and hardware checks.

.. START:section:0:8
TI AM335x • Wega module clocks
==============================

.. END:section:0:8

.. START:main_content:0:8
In the supplied Wega tree, am335x-phycore-rdk.dts includes am335x-phycore-som.dtsi and am335x-pcm-953.dtsi. am33xx.dtsi includes am33xx-l4.dtsi and am33xx-clocks.dtsi. Unlike NXP, the clocks may be declared on the parent target-module instead of the UART child.

.. END:main_content:0:8

.. START:code:0:8:0

.. code-block:: console

   &uart0 {
       pinctrl-names = "default";
       pinctrl-0 = <&uart0_pins>;
       status = "okay";
   };

.. END:code:0:8:0

Source [W] arch/arm/boot/dts/am335x-pcm-953.dtsi, lines 212–216.

.. START:code:0:8:2

.. code-block:: console

   clocks = <&l4_wkup_clkctrl AM3_L4_WKUP_UART1_CLKCTRL 0>;
   clock-names = "fck";
   #address-cells = <1>;
   #size-cells = <1>;
   ranges = <0x0 0x9000 0x1000>;
   
   uart0: serial@0 {
       compatible = "ti,am3352-uart", "ti,omap3-uart";
       clock-frequency = <48000000>;
       reg = <0x0 0x1000>;
       interrupts = <72>;
       status = "disabled";
       dmas = <&edma 26 0>, <&edma 27 0>;

.. END:code:0:8:2

Source [W] arch/arm/boot/dts/am33xx-l4.dtsi, lines 196–208.

.. START:code:0:8:4

.. code-block:: console

   l4_wkup_clkctrl: l4-wkup-clkctrl@0 {
       compatible = "ti,clkctrl";
       reg = <0x0 0x10>, <0xb4 0x24>;
       #clock-cells = <2>;
   };

.. END:code:0:8:4

Source [W] arch/arm/boot/dts/am33xx-clocks.dtsi, lines 602–606.

.. START:code:0:8:6

.. code-block:: c

   { AM3_L4_WKUP_UART1_CLKCTRL, NULL, CLKF_SW_SUP, "dpll_per_m2_div4_wkupdm_ck" },
   { AM3_L4_WKUP_I2C1_CLKCTRL, NULL, CLKF_SW_SUP, "dpll_per_m2_div4_wkupdm_ck" },
   { AM3_L4LS_SPI0_CLKCTRL, NULL, CLKF_SW_SUP, "dpll_per_m2_div4_ck" },

.. END:code:0:8:6

Source [W] drivers/clk/ti/clk-33xx.c, selected lines 143, 144, 52 (non-contiguous).

UART0 at translated address 0x44e09000 has a child clock-frequency of 48 MHz. The parent module requests fck from the wakeup clock-control provider. The table links its module clock to dpll_per_m2_div4_wkupdm_ck. The UART1 name in the clock-control macro is a hardware naming convention, not an instruction to enable Linux uart1 instead of uart0.

.. START:section:0:9
TI AM62x • Lyra firmware clocks
===============================

.. END:section:0:9

.. START:main_content:0:9
The supplied Lyra AM625 board DTS enables main_uart0; its SoC definition is in k3-am62-main.dtsi, included through k3-am625.dtsi and k3-am62.dtsi.

.. END:main_content:0:9

.. START:code:0:9:0

.. code-block:: console

   &main_uart0 {
       pinctrl-names = "default";
       pinctrl-0 = <&main_uart0_pins_default>;
       status = "okay";
   };

.. END:code:0:9:0

Source [L] arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts, lines 444–448.

.. START:code:0:9:2

.. code-block:: console

   main_uart0: serial@2800000 {
       compatible = "ti,am64-uart", "ti,am654-uart";
       reg = <0x00 0x02800000 0x00 0x100>;
       interrupts = <GIC_SPI 178 IRQ_TYPE_LEVEL_HIGH>;
       power-domains = <&k3_pds 146 TI_SCI_PD_EXCLUSIVE>;
       clocks = <&k3_clks 146 0>;
       clock-names = "fclk";
       status = "disabled";
   };

.. END:code:0:9:2

Source [L] arch/arm64/boot/dts/ti/k3-am62-main.dtsi, lines 344–352.

.. START:code:0:9:4

.. code-block:: console

   k3_clks: clock-controller {
       compatible = "ti,k2g-sci-clk";
       #clock-cells = <2>;
   };

.. END:code:0:9:4

Source [L] arch/arm64/boot/dts/ti/k3-am62-main.dtsi, lines 186–189.

.. START:code:0:9:6

.. code-block:: c

   key.dev_id = clkspec->args[0];
   key.clk_id = clkspec->args[1];
   return clk->provider->ops->get_clock(clk->provider->sci, clk->dev_id,
   return of_clk_add_hw_provider(np, sci_clk_get, provider);

.. END:code:0:9:6

Source [L] drivers/clk/keystone/sci-clk.c, selected lines 388, 389, 79, 683 (non-contiguous).

The two cells are device ID 146 and clock ID 0. The SCI driver translates them into a clock object; prepare requests the clock through the TI SCI protocol, and unprepare releases it. Clock rate/parent operations are also firmware-mediated. The power-domains reference is a separate dependency, even though it uses the same device ID here.

Do not use direct register writes to bypass TI System Firmware. Clock availability, allowable parents and rates depend on firmware resource ownership and platform constraints.

.. START:section:0:10
Cross-platform UART, I²C and SPI reference
==========================================

.. END:section:0:10

.. START:table:0:10:0

.. csv-table:: Table 10. UART, I²C and SPI clock references by board
   :header: "Board", "UART", "I²C", "SPI"
   :align: center
   :class: align-center

   "Segin", "uart1: 189 / 190", "i2c1: 156", "ecspi1: IMX6UL_CLK_ECSPI1"
   "Pollux", "uart2: root 252", "i2c2: root 206", "ecspi1: root 189"
   "Wega", "uart0: WKUP_UART1_CLKCTRL, 0", "i2c0: WKUP_I2C1_CLKCTRL, 0", "spi0: L4LS_SPI0_CLKCTRL, 0"
   "Lyra", "main_uart0: 146, 0", "main_i2c1: 103, 2", "main_spi0: 141, 0"

.. END:table:0:10:0

Segin SPI entry identifies a SoC controller only; it is not a claim that the selected Segin configuration enables it. Pollux I²C2 entry is also a SoC definition; board routing and status must be checked. Wega I²C0 and SPI0 are enabled in the supplied SoM fragment. Lyra SPI0 is enabled by the supplied X17 overlay, not necessarily by the base board DT.

Wega clock offsets and parent
-----------------------------

AM3_L4_WKUP_UART1_CLKCTRL expands to 0xb4 and AM3_L4_WKUP_I2C1_CLKCTRL to 0xb8 (base 0). AM3_L4LS_SPI0_CLKCTRL expands to 0x14 (0x4c minus 0x38). The second argument is 0 in all three consumer references. The clock-control driver registers its provider using _ti_omap4_clkctrl_xlate. The fixed-factor clocks divide dpll_per_m2_ck by four; rates depend on the actual PLL/divider configuration.

Lyra X17 example
----------------

.. START:code:0:10:4

.. code-block:: console

   main_spi0: spi@20100000 {
       compatible = "ti,am654-mcspi", "ti,omap4-mcspi";
       reg = <0x00 0x20100000 0x00 0x400>;
       interrupts = <GIC_SPI 172 IRQ_TYPE_LEVEL_HIGH>;
       #address-cells = <1>;
       #size-cells = <0>;
       power-domains = <&k3_pds 141 TI_SCI_PD_EXCLUSIVE>;
       clocks = <&k3_clks 141 0>;
       status = "disabled";
   };

.. END:code:0:10:4

Source [L] arch/arm64/boot/dts/ti/k3-am62-main.dtsi, lines 462–471.

k3-am62-phyboard-lyra-x17-spi0.dtso enables main_spi0 and sets the child SPI maximum to 24 MHz. The input clock is still supplied by TI SCI (141, 0); 24 MHz is the requested maximum serial bus rate.

Source references: [S/P] respective SoC DTSI and clock binding headers; [W] am33xx-l4.dtsi, am33xx-clocks.dtsi, include/dt-bindings/clock/am3.h; [L] k3-am62-main.dtsi and X17 overlay.

.. START:section:0:11
Consumer APIs and kernel configuration
======================================

.. END:section:0:11

.. START:main_content:0:11
These are Linux driver-side APIs, not commands for the target shell. The supplied archive contains CCF source and headers, not the UART/I²C/SPI consumer driver source trees. The following code is a teaching example, not an extracted PHYTEC driver.

.. END:main_content:0:11

.. START:code:0:11:0

.. code-block:: c

   /* Illustrative consumer probe/remove sequence */
   struct clk *clk;
   int ret;
   
   clk = devm_clk_get(dev, "per");
   if (IS_ERR(clk))
       return PTR_ERR(clk);
   ret = clk_prepare_enable(clk);
   if (ret)
       return ret;
   dev_dbg(dev, "rate=%lu Hz\n", clk_get_rate(clk));
   /* Initialize hardware; on failure or removal: */
   clk_disable_unprepare(clk);

.. END:code:0:11:0

The name per must exist in the consumer binding, such as the NXP UART example. A real driver stores the handle across its lifetime and balances the calls on every error and removal path. Managed acquisition does not by itself undo an explicit prepare/enable operation. Handle -EPROBE_DEFER as a deferred dependency, not a permanent failure.

.. START:table:0:11:2

.. csv-table:: Table 11. Linux clock consumer APIs
   :header: "API", "Purpose"
   :align: center
   :class: align-center

   "devm_clk_get", "Get a managed clock handle"
   "clk_prepare_enable", "Prepare and enable; check return value"
   "clk_get_rate", "Read rate in Hz"
   "clk_round_rate", "Ask what rate may be achievable"
   "clk_set_rate / clk_set_parent", "Request a new rate or parent; check failure"
   "clk_disable_unprepare", "Balance successful prepare/enable"

.. END:table:0:11:2

Configuration evidence
----------------------

Pollux .config: CONFIG_COMMON_CLK=y, CONFIG_CLK_IMX8MP=y, CONFIG_DEBUG_FS=y, CONFIG_OF=y. Lyra .config: CONFIG_COMMON_CLK=y, CONFIG_TI_SCI_CLK=y, CONFIG_TI_SCI_PROTOCOL=y, CONFIG_DEBUG_FS=y, CONFIG_OF=y. Segin and Wega .config files were absent from the ZIP; actual running configuration is not established.

.. START:section:0:12
Practical BSP change workflow
=============================

.. END:section:0:12

.. START:main_content:0:12
Use the complete local kernel tree, not the extracted reference ZIP, for build or source modifications. Begin by identifying the board and the exact deployed BSP revision. Keep a backup DTB and a working recovery console.

.. END:main_content:0:12

Development host • inspect sources
----------------------------------

.. START:code:0:12:1

.. code-block:: bash

   $ cd ~/HDD/doc-ref-kernel/linux-phytec-imx8mp_pollux
   $ head -n 6 Makefile
   $ git log -1 --oneline
   $ D=arch/arm64/boot/dts/freescale
   $ grep -nA9 "^&uart2 {" "$D/imx8mp-phyboard-pollux-rdk.dts"
   $ grep -nA12 "uart2: serial@" "$D/imx8mp.dtsi"
   $ grep -n "IMX8MP_CLK_UART2" include/dt-bindings/clock/imx8mp-clock.h
   $ grep -n "IMX8MP_CLK_UART2" drivers/clk/imx/clk-imx8mp.c

.. END:code:0:12:1

Review and build
----------------

.. START:list:0:12:3

.. LIST_META: {"type": "auto", "head": "", "items": ["Identify the clock requirement from the peripheral binding, SoC reference manual and board hardware.", "Check whether the existing parent and rate already satisfy the requirement.", "If necessary, make the smallest board-specific DTS override, preserving existing pinctrl and status.", "Review shared consumers before editing a clock parent or rate.", "Build using the matching PHYTEC BSP configuration and toolchain; deploy only the intended DTB/overlay by the board’s documented boot process."]}

1. Identify the clock requirement from the peripheral binding, SoC reference manual and board hardware.
2. Check whether the existing parent and rate already satisfy the requirement.
3. If necessary, make the smallest board-specific DTS override, preserving existing pinctrl and status.
4. Review shared consumers before editing a clock parent or rate.
5. Build using the matching PHYTEC BSP configuration and toolchain; deploy only the intended DTB/overlay by the board’s documented boot process.

.. END:list:0:12:3

.. START:code:0:12:4

.. code-block:: bash

   # Example only: in an already configured ARM64 BSP kernel tree
   # Cross compiler must be installed and match the BSP environment.
   $ make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- dtbs

.. END:code:0:12:4

For Yocto-managed products, use the BSP recipe and its configured build/deploy workflow rather than mixing standalone outputs with the installed image. The exact recipe, boot partition and DTB filename selection are not established from this archive.

.. START:warning:0:12:6

.. warning::

   do not change CPU, DDR, interconnect, boot-media or shared PLL clocks as a training exercise. A failed clock change can prevent boot, corrupt I/O or break the recovery console. Keep the known-good DTB and a tested rollback route.

.. END:warning:0:12:6

.. START:section:0:13
Runtime verification and troubleshooting
========================================

.. END:section:0:13

Target board • read-only inspection
-----------------------------------

.. START:code:0:13:1

.. code-block:: bash

   $ uname -a
   $ tr -d "\000" </proc/device-tree/model; echo
   $ mount | grep debugfs
   # If not mounted, and debugfs is supported (root required):
   # mount -t debugfs debugfs /sys/kernel/debug
   $ ls /sys/kernel/debug/clk
   $ cat /sys/kernel/debug/clk/clk_summary
   # Choose the pattern for your board:
   $ grep -E "uart1_ipg|uart1_serial|uart_podf|i2c1" /sys/kernel/debug/clk/clk_summary
   $ grep -E "uart2_root_clk|ecspi1_root_clk|sys_pll1" /sys/kernel/debug/clk/clk_summary
   $ grep -E "clk:146:0|clk:103:2|clk:141:0" /sys/kernel/debug/clk/clk_summary

.. END:code:0:13:1

Use root or sudo when needed. Wega clock names are provider-generated; search for uart, i2c, spi, clkctrl and dpll_per in the full summary instead of assuming a fixed name. Compare a baseline with a normal peripheral operation. The 6.6.23 source prints enable/prepare/protect counts, rate, accuracy, phase, duty cycle and hardware enable. Other releases may differ. Indentation shows parent/child topology.

Inspect the running device tree and logs
----------------------------------------

.. START:code:0:13:4

.. code-block:: bash

   $ dmesg | grep -Ei "clock|clk|defer|uart|i2c|spi|ti.sci"
   # Optional, if dtc is installed:
   $ dtc -I fs -O dts /sys/firmware/devicetree/base > /tmp/live.dts
   # Inspect relevant nodes, clock phandles and status in /tmp/live.dts

.. END:code:0:13:4

.. START:table:0:13:5

.. csv-table:: Table 12. Clock framework troubleshooting checks
   :header: "Symptom", "Check"
   :align: center
   :class: align-center

   "No clk_summary", "DEBUG_FS, COMMON_CLK, mount, access permissions"
   "Missing clock or deferred probe", "Provider compatible, #clock-cells, IDs, kernel config, firmware"
   "Unexpected rate", "Parent, dividers, assigned settings, rounding, shared users"
   "Peripheral still fails", "Pinctrl, reset, regulator, power domain, driver, external wiring"
   "Boot failure after change", "Restore known-good DTB; review shared/critical clocks"

.. END:table:0:13:5

No actual runtime output was supplied. These are procedures and expected interpretations, not test results. Do not write to clock debugfs controls or use clk_ignore_unused as a permanent fix.

.. START:section:0:14
References and validation checklist
===================================

.. END:section:0:14

Source inventory
----------------

.. START:table:0:14:1

.. csv-table:: Table 13. Kernel archive sources and provenance
   :header: "Ref", "Supplied kernel directory / provenance"
   :align: center
   :class: align-center

   "[S]", "linux-mainline-5.10.76-phy5_segin_imx6ul3606471f1771318654764114aef2ce51db955a36"
   "[P]", "linux-phytec-imx8mp_polluxf296dd2cafa2c1c47e9c190711d9bfb2ce16b1b8"
   "[W]", "linux-mainline-5.15.82-phy2_am335x_wegaGit metadata unavailable (not a Git repository)"
   "[L]", "linux-phytec-ti_am62x_lyra028152c46ae782a29fb6b1f7e9f1d8f2e4024f5d"

.. END:table:0:14:1

Primary source: DOC07_Clock_References.zip, supplied 26 November 2026. Versions are read from the top-level Makefiles, not inferred from folder names. The archive contains selected sources only, not a buildable kernel.

In-tree documentation
---------------------

[S] Documentation/driver-api/clk.rst; Documentation/devicetree/bindings/clock/imx6ul-clock.yaml. [P] Documentation/devicetree/bindings/clock/imx8m-clock.yaml; include/linux/clk.h; drivers/clk/clk.c. [W] Documentation/devicetree/bindings/clock/ti-clkctrl.txt; include/dt-bindings/clock/am3.h. [L] Documentation/devicetree/bindings/clock/ti,sci-clk.yaml; drivers/clk/keystone/sci-clk.c; drivers/firmware/ti_sci.c.

Before closing a BSP clock task
-------------------------------

.. START:list:0:14:5

.. LIST_META: {"type": "bullet", "head": "", "items": ["Confirm board model, kernel version and active device tree.", "Identify exact consumer, parent module if applicable, and provider.", "Decode IDs against the matching binding/source.", "Review parent, rate, pinmux, power and reset dependencies.", "Verify runtime rate and normal peripheral operation on the target.", "Preserve known-good boot files, change log and captured output."]}

- Confirm board model, kernel version and active device tree.
- Identify exact consumer, parent module if applicable, and provider.
- Decode IDs against the matching binding/source.
- Review parent, rate, pinmux, power and reset dependencies.
- Verify runtime rate and normal peripheral operation on the target.
- Preserve known-good boot files, change log and captured output.

.. END:list:0:14:5

Document status: source-reviewed guide. Build, deployment, actual clock rates and electrical measurements remain unverified. All code excerpts are from the supplied PHYTEC trees unless explicitly labelled illustrative or procedural.
