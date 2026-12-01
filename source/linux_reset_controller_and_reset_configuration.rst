.. _linux-reset-controller-and-reset-configuration:

==============================================
Linux Reset Controller and Reset Configuration
==============================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:main_content:0:0
Distinguish system reset from peripheral reset; interpret active-low signals and reset IDs; find the reset provider and the consumer in source; understand shared/exclusive reset controls; identify the GPIO, clock and power dependencies; and verify a running board without disrupting critical devices.

Scope: understand reset behavior, identify reset providers and consumers, follow device tree bindings to driver code, and troubleshoot peripheral initialization using the four supplied PHYTEC kernel trees.

.. END:main_content:0:0

.. START:table:0:0:0

.. csv-table:: Table 1. PHYTEC reference platforms and kernel versions
   :header: "Board", "SoC", "Kernel"
   :align: center
   :class: align-center

   "phyBOARD-Segin", "NXP i.MX6UL", "5.10.76"
   "phyBOARD-Pollux", "NXP i.MX8M Plus", "6.6.23"
   "phyBOARD-Wega", "TI AM335x", "5.15.82"
   "phyBOARD-Lyra", "TI AM625", "6.1.46"

.. END:table:0:0:0

Guide map
---------

.. START:table:0:0:2

.. csv-table:: Table 2. Reset controller learning topics
   :header: "Topic group", "Coverage"
   :align: center
   :class: align-center

   "Fundamentals", "Reset fundamentals, framework and device tree"
   "NXP platforms", "Segin and Pollux SRC, PCIe and GPIO reset"
   "TI platforms", "Wega PRM/SYSC and Lyra TI SCI"
   "Configuration", "Driver usage, build configuration, runtime debugging"
   "Troubleshooting", "Troubleshooting and source register"

.. END:table:0:0:2

.. START:note:0:0:3

.. note::

   |  Source-based guide. No target-board measurements, firmware loading, kernel builds or reset experiments were performed. All source snippets are from the supplied archives; proposed commands are procedures, not captured results.

.. END:note:0:0:3

Prerequisites: matching board and BSP release, Linux host, access to the kernel source, serial console, appropriate hardware documentation, and a recoverable test image.

.. START:section:0:1
Reset fundamentals
==================

.. END:section:0:1

.. START:main_content:0:1
A reset places a hardware block into a defined initial state. It can clear state machines, reset internal registers, stop ongoing operations or hold a block inactive until its clock and supply are stable. The exact state after reset is hardware-specific; RAM and other domains are not necessarily erased.

.. END:main_content:0:1

.. START:table:0:1:0

.. csv-table:: Table 3. Hardware reset categories and scope
   :header: "Reset category", "Purpose and scope"
   :align: center
   :class: align-center

   "Power-on reset (POR)", "Initial state after power becomes valid; typically coordinated by reset and power hardware."
   "Cold reset", "Restarts broad hardware domains; exact effect on power rails and retained memory is platform-specific."
   "Warm reset", "Restarts selected system domains without necessarily removing power."
   "Peripheral/module reset", "Reinitializes one controller or subsystem without intentionally rebooting Linux."
   "External device reset", "A GPIO, PMIC or supervisor controls a separate IC or connector reset input."
   "Watchdog reset", "Triggered when a watchdog expires or when a restart handler requests reset."

.. END:table:0:1:0

Assert versus deassert
----------------------

Assert means activate the reset condition; deassert means release it. The physical voltage depends on polarity. For an active-low RESET_N input, low asserts and high releases. For active-high RESET, the meaning is reversed.

.. START:image:0:1:2

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Conceptual polarity diagram. Pulse duration and release timing are device-specific, not measured.

.. END:image:0:1:2

|

Clock, reset and power are different
------------------------------------

A clock provides timing, a regulator or power domain provides energy, and reset initializes state. A peripheral may be clocked but held in reset, or out of reset but inaccessible because its power domain is off. Follow the actual sequencing requirements instead of assuming one universal order.

.. START:warning:0:1:4

.. warning::

   |  Never assert a reset on DDR, storage, CPU, active network or power-management hardware to experiment. It can crash the system or corrupt data.

.. END:warning:0:1:4

.. START:section:0:2
Linux Reset Controller Framework
================================

.. END:section:0:2

.. START:main_content:0:2
The reset controller framework separates consumers (drivers that need reset) from providers (drivers that implement it). A reset control is a software handle for a hardware line or reset sequence. A provider can implement a register-based operation, a firmware request or another hardware-specific mechanism.

.. END:main_content:0:2

.. START:image:0:2:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Conceptual Linux reset framework. Not all hardware resets use this framework.

.. END:image:0:2:0

|

.. START:table:0:2:1

.. csv-table:: Table 4. Linux reset framework source files
   :header: "Source path", "Role"
   :align: center
   :class: align-center

   "include/linux/reset.h", "Consumer-facing API and managed acquisition helpers."
   "include/linux/reset-controller.h", "Provider structures, callbacks and registration interfaces."
   "drivers/reset/core.c", "Provider registration, lookup, ownership and callback dispatch."
   "drivers/reset/Kconfig and Makefile", "Framework/provider build selection."
   "Documentation/driver-api/reset.rst", "API semantics in the supplied Pollux kernel."

.. END:table:0:2:1

Provider registration and lookup
--------------------------------

A provider populates struct reset_controller_dev with operations, device-tree node, reset count or translation callback, then registers it. The core uses the consumer reset specifier to locate the matching provider and translate the arguments into a control ID.

.. START:code:0:2:3

.. code-block:: c

   ret = of_parse_phandle_with_args(node, "resets", "#reset-cells",
                    index, &args);
   if (ret == -EINVAL)
       return ERR_PTR(ret);
   if (ret)
       return optional ? NULL : ERR_PTR(ret);
   
   mutex_lock(&reset_list_mutex);
   rcdev = NULL;
   list_for_each_entry(r, &reset_controller_list, list) {
       if (args.np == r->of_node) {
           rcdev = r;
           break;
       }
   }
   
   if (!rcdev) {
       rstc = ERR_PTR(-EPROBE_DEFER);
       goto out;
   }

.. END:code:0:2:3

Source: Pollux / drivers/reset/core.c, lines 838–857.

If the provider has not registered yet, lookup returns -EPROBE_DEFER. This is not proof of a damaged circuit: the missing dependency must be investigated first.

.. START:section:0:3
Device tree reset properties
============================

.. END:section:0:3

.. START:main_content:0:3
Device tree describes which reset input is connected to which controller. It does not itself assert or release a reset; the driver must request and use the resource. A phandle identifies the provider node, while the binding defines how many arguments follow it.

.. END:main_content:0:3

.. START:table:0:3:0

.. csv-table:: Table 5. Device tree reset properties
   :header: "Property", "Meaning"
   :align: center
   :class: align-center

   "compatible", "Matches the provider or consumer driver."
   "#reset-cells", "Number of reset-specifier argument cells after the provider phandle."
   "resets", "List of reset controller references and arguments."
   "reset-names", "Optional names matched by the consumer driver; order corresponds to resets."
   "reset-gpios / reset-gpio", "Device-specific GPIO property; distinct from resets. Use the exact binding and driver."
   "status", "Controls availability of a node; it is not the instantaneous reset state."

.. END:table:0:3:0

Example: actual Pollux SoC definition
-------------------------------------

.. START:code:0:3:2

.. code-block:: console

   src: reset-controller@30390000 {
       compatible = "fsl,imx8mp-src", "syscon";
       reg = <0x30390000 0x10000>;
       interrupts = <GIC_SPI 89 IRQ_TYPE_LEVEL_HIGH>;
       #reset-cells = <1>;
   };

.. END:code:0:3:2

Source: Pollux / arch/arm64/boot/dts/freescale/imx8mp.dtsi, lines 758–763.

.. START:code:0:3:4

.. code-block:: console

   pcie_phy: pcie-phy@32f00000 {
       compatible = "fsl,imx8mp-pcie-phy";
       reg = <0x32f00000 0x10000>;
       resets = <&src IMX8MP_RESET_PCIEPHY>,
            <&src IMX8MP_RESET_PCIEPHY_PERST>;
       reset-names = "pciephy", "perst";
       power-domains = <&hsio_blk_ctrl IMX8MP_HSIOBLK_PD_PCIE_PHY>;
       #phy-cells = <0>;
       status = "disabled";
   };

.. END:code:0:3:4

Source: Pollux / arch/arm64/boot/dts/freescale/imx8mp.dtsi, lines 1512–1521.

The first reset is named pciephy and the second perst. Both reference src with one argument. A driver requests the names rather than relying on a board-specific register address. The base node is disabled; the board DTS enables it later.

Where to look next
------------------

.. START:code:0:3:8

.. code-block:: bash

   $ grep -nE "#reset-cells|resets|reset-names|reset-gpio" arch/arm64/boot/dts/freescale/imx8mp.dtsi
   $ grep -n "IMX8MP_RESET_PCIEPHY" include/dt-bindings/reset/imx8mp-reset.h

.. END:code:0:3:8

.. START:note:0:3:9

.. note::

   |  Run these commands from the Pollux kernel root. A GPIO reset property may have additional delay and polarity fields; do not rename properties by analogy.

.. END:note:0:3:9

.. START:section:0:4
Segin — i.MX6UL legacy SRC and watchdog
=======================================

.. END:section:0:4

.. START:main_content:0:4
Reference board: phyBOARD-Segin Full Featured NAND. The board file includes imx6ul.dtsi and PHYTEC SoM/carrier includes. It inherits the legacy SRC provider and watchdog nodes from the SoC description; this does not mean that every peripheral has an explicit resets property.

.. END:main_content:0:4

.. START:code:0:4:0

.. code-block:: console

   /dts-v1/;
   #include "imx6ul.dtsi"
   #include "imx6ul-phytec-phycore-som.dtsi"
   #include "imx6ul-phytec-segin.dtsi"
   #include "imx6ul-phytec-segin-peb-av-02.dtsi"
   #include "imx6ul-phytec-segin-peb-eval-01.dtsi"
   #include "imx6ul-phytec-segin-phycam.dtsi"
   #include "imx6ul-phytec-peb-wlbt-05.dtsi"
   
   / {
       model = "PHYTEC phyBOARD-Segin i.MX6 UltraLite Full Featured with NAND";
       compatible = "phytec,imx6ul-pbacd10-nand", "phytec,imx6ul-pbacd10",
                "phytec,imx6ul-pcl063", "fsl,imx6ul";

.. END:code:0:4:0

Source: Segin / arch/arm/boot/dts/imx6ul-phytec-segin-ff-rdk-nand.dts, lines 7–19.

.. START:code:0:4:2

.. code-block:: console

   src: reset-controller@20d8000 {
       compatible = "fsl,imx6ul-src", "fsl,imx51-src";
       reg = <0x020d8000 0x4000>;
       interrupts = <GIC_SPI 91 IRQ_TYPE_LEVEL_HIGH>,
                <GIC_SPI 96 IRQ_TYPE_LEVEL_HIGH>;
       #reset-cells = <1>;
   };

.. END:code:0:4:2

Source: Segin / arch/arm/boot/dts/imx6ul.dtsi, lines 705–711.

Legacy SRC mechanism
--------------------

arch/arm/mach-imx/src.c matches the fallback fsl,imx51-src, maps the register region and conditionally registers a reset controller. Its operations table implements a self-clearing reset pulse, not explicit assert/deassert callbacks.

.. START:code:0:4:5

.. code-block:: c

       bit = 1 << sw_reset_bits[sw_reset_idx];
   
       spin_lock_irqsave(&scr_lock, flags);
       val = readl_relaxed(src_base + SRC_SCR);
       val |= bit;
       writel_relaxed(val, src_base + SRC_SCR);
       spin_unlock_irqrestore(&scr_lock, flags);
   
       timeout = jiffies + msecs_to_jiffies(1000);
       while (readl(src_base + SRC_SCR) & bit) {
           if (time_after(jiffies, timeout))
               return -ETIME;
           cpu_relax();
       }
   
       return 0;
   }

.. END:code:0:4:5

Source: Segin / arch/arm/mach-imx/src.c, lines 49–65.

The code sets a selected reset bit in SRC_SCR and waits for the hardware to clear it, with a 1000 ms timeout. The shared legacy table lists GPU/VPU/IPU-related controls; it is not evidence that those blocks exist on i.MX6UL. Do not assign those IDs to an arbitrary Segin UART or I²C node.

Additional source: arch/arm/mach-imx/src.c, lines 109–132 (provider registration and warm-reset configuration).

.. START:note:0:4:9

.. note::

   |  Segin .config is missing. The source and DT are verified; whether this framework was enabled in the deployed build is unknown.

.. END:note:0:4:9

.. START:section:0:5
Segin — watchdog and system restart
===================================

.. END:section:0:5

.. START:main_content:0:5
System restart differs from the reset consumer API. On this kernel the watchdog node inherits its clock from the i.MX6UL CCM. WDOG1 has no disabled status in the SoC excerpt; WDOG2 is disabled. The active running DT and driver binding still need confirmation.

.. END:main_content:0:5

.. START:code:0:5:0

.. code-block:: console

   wdog1: watchdog@20bc000 {
       compatible = "fsl,imx6ul-wdt", "fsl,imx21-wdt";
       reg = <0x020bc000 0x4000>;
       interrupts = <GIC_SPI 80 IRQ_TYPE_LEVEL_HIGH>;
       clocks = <&clks IMX6UL_CLK_WDOG1>;
   };
   
   wdog2: watchdog@20c0000 {
       compatible = "fsl,imx6ul-wdt", "fsl,imx21-wdt";
       reg = <0x020c0000 0x4000>;
       interrupts = <GIC_SPI 81 IRQ_TYPE_LEVEL_HIGH>;
       clocks = <&clks IMX6UL_CLK_WDOG2>;
       status = "disabled";
   };

.. END:code:0:5:0

Source: Segin / arch/arm/boot/dts/imx6ul.dtsi, lines 550–563.

.. START:code:0:5:2

.. code-block:: c

   static int imx2_wdt_restart(struct watchdog_device *wdog, unsigned long action,
                   void *data)
   {
       struct imx2_wdt_device *wdev = watchdog_get_drvdata(wdog);
       unsigned int wcr_enable = IMX2_WDT_WCR_WDE;
   
       /* Use internal reset or external - not both */
       if (wdev->ext_reset)
           wcr_enable |= IMX2_WDT_WCR_SRS; /* do not assert int reset */
       else
           wcr_enable |= IMX2_WDT_WCR_WDA; /* do not assert ext-reset */
   
       /* Assert SRS signal */
       regmap_write(wdev->regmap, IMX2_WDT_WCR, wcr_enable);

.. END:code:0:5:2

Source: Segin / drivers/watchdog/imx2_wdt.c, lines 91–104.

The watchdog restart callback selects internal or external reset behavior according to ext_reset, writes the watchdog control register and waits for the reset. The driver reads fsl,ext-reset-output during probe (line 307 onward). A watchdog reset is not an ordinary peripheral reset_control_reset() request.

Practical source investigation — Linux host
-------------------------------------------

.. START:code:0:5:6

.. code-block:: bash

   $ cd ~/HDD/doc-ref-kernel/linux-mainline-5.10.76-phy5_segin_imx6ul
   $ grep -n "fsl,imx51-src" arch/arm/mach-imx/src.c
   $ grep -nE "wdog1:|wdog2:|wdog3:" arch/arm/boot/dts/imx6ul.dtsi
   $ grep -nE "ext-reset-output|imx2_wdt_restart" drivers/watchdog/imx2_wdt.c

.. END:code:0:5:6

Read-only target checks
-----------------------

.. START:code:0:5:8

.. code-block:: bash

   $ ls -l /dev/watchdog* 2>/dev/null
   $ for f in /sys/class/watchdog/watchdog*/identity; do
       [ ! -r "$f" ] || cat "$f"
   done
   $ dmesg | grep -iE "watchdog|wdog|reset"

.. END:code:0:5:8

These commands only inspect reported watchdog devices and kernel logs. The presence of a watchdog device does not establish the external reset wiring or reset cause. Verify the board schematic and bootloader logs before interpreting restart behavior.

.. START:warning:0:5:10

.. warning::

   |  Do not open /dev/watchdog simply to test whether it works: opening a watchdog may arm it. Do not intentionally starve the watchdog on a production board.

.. END:warning:0:5:10

.. START:section:0:6
Pollux — SRC provider and PCIe PHY
==================================

.. END:section:0:6

.. START:main_content:0:6
Reference: imx8mp-phyboard-pollux-rdk.dts includes the PHYTEC SoM file, which includes imx8mp.dtsi. The SRC provider matches fsl,imx8mp-src in the i.MX7/8 reset driver. PCIe is a concrete reset consumer in this board family.

.. END:main_content:0:6

.. START:code:0:6:0

.. code-block:: c

   #define IMX8MP_RESET_PCIEPHY            24
   #define IMX8MP_RESET_PCIEPHY_PERST      25
   #define IMX8MP_RESET_PCIE_CTRL_APPS_EN      26
   #define IMX8MP_RESET_PCIE_CTRL_APPS_TURNOFF 27

.. END:code:0:6:0

Source: Pollux / include/dt-bindings/reset/imx8mp-reset.h, lines 33–36.

.. START:code:0:6:2

.. code-block:: c

   [IMX8MP_RESET_PCIEPHY]          = { SRC_PCIEPHY_RCR, BIT(2) },
   [IMX8MP_RESET_PCIEPHY_PERST]        = { SRC_PCIEPHY_RCR, BIT(3) },
   [IMX8MP_RESET_PCIE_CTRL_APPS_EN]    = { SRC_PCIEPHY_RCR, BIT(6) },
   [IMX8MP_RESET_PCIE_CTRL_APPS_TURNOFF]   = { SRC_PCIEPHY_RCR, BIT(11) },

.. END:code:0:6:2

Source: Pollux / drivers/reset/reset-imx7.c, lines 298–301.

.. START:table:0:6:4

.. csv-table:: Table 6. Pollux PCIe PHY reset IDs and register bits
   :header: "Reset name / ID", "Register bit", "Assert behavior"
   :align: center
   :class: align-center

   "pciephy / 24", "SRC_PCIEPHY_RCR bit 2", "Set bit; release path waits 10 µs."
   "perst / 25", "SRC_PCIEPHY_RCR bit 3", "Clear bit to assert."
   "apps / 26", "SRC_PCIEPHY_RCR bit 6", "Clear bit to assert."
   "turnoff / 27", "SRC_PCIEPHY_RCR bit 11", "Set bit to assert."

.. END:table:0:6:4

These values are derived from the variant table and the reset-set function. Logical reset assertion does not imply writing a 1 for every hardware bit.

.. START:code:0:6:6

.. code-block:: c

   static int imx8mp_reset_set(struct reset_controller_dev *rcdev,
                   unsigned long id, bool assert)
   {
       struct imx7_src *imx7src = to_imx7_src(rcdev);
       const unsigned int bit = imx7src->signals[id].bit;
       unsigned int value = assert ? bit : 0;
   
       switch (id) {
       case IMX8MP_RESET_PCIEPHY:
           /*
            * wait for more than 10us to release phy g_rst and
            * btnrst
            */
           if (!assert)
               udelay(10);
           break;
   
       case IMX8MP_RESET_PCIE_CTRL_APPS_EN:
       case IMX8MP_RESET_PCIEPHY_PERST:
           value = assert ? 0 : bit;
           break;
       }
   
       return imx7_reset_update(imx7src, id, value);
   }

.. END:code:0:6:6

Source: Pollux / drivers/reset/reset-imx7.c, lines 314–338.

Provider registration: reset-imx7.c, lines 361–394; register access uses regmap_update_bits(), lines 48–55.

.. START:warning:0:6:9

.. warning::

   |  Do not write SRC registers from /dev/mem. The provider driver handles bit polarity, locking through regmap and hardware-specific sequencing.

.. END:warning:0:6:9

.. START:section:0:7
Pollux — board-level and GPIO reset
===================================

.. END:section:0:7

.. START:code:0:7:0

.. code-block:: console

   &pcie_phy {
       clocks = <&hsio_blk_ctrl>;
       clock-names = "ref";
       fsl,refclk-pad-mode = <IMX8_PCIE_REFCLK_PAD_OUTPUT>;
       fsl,clkreq-unsupported;
       status = "okay";
   };
   
   /* Mini PCIe */
   &pcie {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_pcie0>;
       reset-gpio = <&gpio1 8 GPIO_ACTIVE_LOW>;
       host-wake-gpio = <&gpio1 10 GPIO_ACTIVE_LOW>;
       vpcie-supply = <&reg_vcc_3v3_sw>;
       status = "okay";
   };

.. END:code:0:7:0

Source: Pollux / arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts, lines 345–361.

The board enables both the PCIe PHY and controller. The external PCIe endpoint uses GPIO1 line 8 (active-low), distinct from the internal SRC PHY PERST reset control. The carrier power supply is also described. The exact singular reset-gpio property is consumed by this kernel.

Source cross-check: drivers/pci/controller/dwc/pci-imx6.c, lines 1874–1890; GPIO polarity uses reset-gpio-active-high, absent in the board excerpt. PHY reset lookup: drivers/phy/freescale/phy-fsl-imx8m-pcie.c, lines 335–346.

Second example: optional WLAN/Bluetooth expansion overlay
---------------------------------------------------------

.. START:code:0:7:5

.. code-block:: console

   &{/} {
       usdhc1_pwrseq: pwr_seq {
           compatible = "mmc-pwrseq-simple";
           post-power-on-delay-ms = <100>;
           power-off-delay-us = <60>;
           reset-gpios = <&gpio5 5 GPIO_ACTIVE_LOW>;
       };
   };

.. END:code:0:7:5

Source: Pollux / arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-peb-wlbt-05.dtso, lines 21–28.

If this specific PEB-WLBT-05 overlay is enabled, USDHC1 references usdhc1_pwrseq (lines 55–64). The MMC power-sequence driver asserts the GPIO before power-on, releases it after power-on and waits 100 ms; at power-off it asserts the reset and waits at least the configured 60 µs delay.

.. START:code:0:7:8

.. code-block:: c

   static void mmc_pwrseq_simple_post_power_on(struct mmc_host *host)
   {
       struct mmc_pwrseq_simple *pwrseq = to_pwrseq_simple(host->pwrseq);
   
       mmc_pwrseq_simple_set_gpios_value(pwrseq, 0);
   
       if (pwrseq->post_power_on_delay_ms)
           msleep(pwrseq->post_power_on_delay_ms);
   }

.. END:code:0:7:8

Source: Pollux / drivers/mmc/core/pwrseq_simple.c, lines 73–81.

Power-off implementation: the same file, lines 83–94.

.. START:note:0:7:11

.. note::

   |  The overlay is optional; do not assume it is active on every Pollux board. Do not manually toggle GPIO1_IO08 or GPIO5_IO05 while the owning driver is bound. The hardware manual and active DT must match the fitted peripheral.

.. END:note:0:7:11

.. START:section:0:8
Wega — PRM and TI SYSC reset mechanisms
=======================================

.. END:section:0:8

.. START:main_content:0:8
Reference: am335x-wega-rdk.dts and its SoM/carrier includes. AM335x represents hard-reset controls in PRM nodes and also exposes module-level soft-reset behavior through TI SYSC target modules. These are related, but distinct, mechanisms.

.. END:main_content:0:8

.. START:code:0:8:0

.. code-block:: console

   &prcm {
       prm_per: prm@c00 {
           compatible = "ti,am3-prm-inst", "ti,omap-prm-inst";
           reg = <0xc00 0x100>;
           #reset-cells = <1>;
           #power-domain-cells = <0>;
       };

.. END:code:0:8:0

Source: Wega / arch/arm/boot/dts/am33xx.dtsi, lines 643–649.

.. START:code:0:8:2

.. code-block:: console

   clocks = <&pruss_ocp_clkctrl AM3_PRUSS_OCP_PRUSS_CLKCTRL 0>;
   clock-names = "fck";
   resets = <&prm_per 1>;
   reset-names = "rstctrl";
   #address-cells = <1>;
   #size-cells = <1>;
   ranges = <0x0 0x300000 0x80000>;
   status = "disabled";

.. END:code:0:8:2

Source: Wega / arch/arm/boot/dts/am33xx-l4.dtsi, lines 848–855.

The PRUSS target module requests reset index 1 from prm_per using name rstctrl. The supplied base node is disabled; the selected Wega board sources reviewed do not enable it. Treat this as an inherited SoC example, not a working Wega PRUSS configuration.

.. START:code:0:8:5

.. code-block:: c

   static int sysc_init_resets(struct sysc *ddata)
   {
       ddata->rsts =
           devm_reset_control_get_optional_shared(ddata->dev, "rstctrl");
   
       return PTR_ERR_OR_ZERO(ddata->rsts);
   }

.. END:code:0:8:5

Source: Wega / drivers/bus/ti-sysc.c, lines 629–635.

Actual enabled Wega UART0
-------------------------

.. START:code:0:8:8

.. code-block:: console

   &uart0 {
       pinctrl-names = "default";
       pinctrl-0 = <&uart0_pins>;
       status = "okay";
   };

.. END:code:0:8:8

Source: Wega / arch/arm/boot/dts/am335x-wega.dtsi, lines 197–201.

UART0 is enabled in the carrier include. Its parent target-module@9000 advertises SYSC_OMAP2_SOFTRESET and a functional clock in am33xx-l4.dtsi lines 182–210; UART0 has no separate resets property here. sysc_reset() checks quirks and support, sets the soft-reset bit, then waits for completion (ti-sysc.c, lines 2071–2108).

.. START:note:0:8:11

.. note::

   |  The export lacks drivers/soc/ti/omap-prm.c. Legacy arch/arm/mach-omap2/prm33xx.c lines 122–146 shows hard-reset release and status polling, but this is not verification of the modern PRM provider registration or ID mapping. Wega .config and Git commit are also unavailable.

.. END:note:0:8:11

.. START:section:0:9
Lyra — TI SCI firmware-managed resets
=====================================

.. END:section:0:9

.. START:main_content:0:9
Reference: k3-am625-phyboard-lyra-rdk.dts includes k3-am625.dtsi and k3-am62-phycore-som.dtsi. k3-am62.dtsi includes the main, MCU and wakeup subsystem descriptions. On AM625, system firmware manages reset resources via TI SCI.

.. END:main_content:0:9

.. START:code:0:9:0

.. code-block:: console

   dmsc: system-controller@44043000 {
       compatible = "ti,k2g-sci";
       ti,host-id = <12>;
       mbox-names = "rx", "tx";
       mboxes = <&secure_proxy_main 12>,
            <&secure_proxy_main 13>;
       reg-names = "debug_messages";
       reg = <0x00 0x44043000 0x00 0xfe0>;
   
       k3_pds: power-controller {
           compatible = "ti,sci-pm-domain";
           #power-domain-cells = <2>;
       };
   
       k3_clks: clock-controller {
           compatible = "ti,k2g-sci-clk";
           #clock-cells = <2>;
       };
   
       k3_reset: reset-controller {
           compatible = "ti,sci-reset";
           #reset-cells = <2>;
       };

.. END:code:0:9:0

Source: Lyra / arch/arm64/boot/dts/ti/k3-am62-main.dtsi, lines 172–194.

.. START:code:0:9:2

.. code-block:: console

   mcu_m4fss: m4fss@5000000 {
       compatible = "ti,am64-m4fss";
       reg = <0x00 0x5000000 0x00 0x30000>,
       <0x00 0x5040000 0x00 0x10000>;
       reg-names = "iram", "dram";
       ti,sci = <&dmsc>;
       ti,sci-dev-id = <9>;
       ti,sci-proc-ids = <0x18 0xff>;
       resets = <&k3_reset 9 1>;
       firmware-name = "am62-mcu-m4f0_0-fw";
       wakeup-source;
   };

.. END:code:0:9:2

Source: Lyra / arch/arm64/boot/dts/ti/k3-am62-mcu.dtsi, lines 151–162.

The M4F consumer uses device ID 9 and reset mask 1 (bit 0), not reset index 1. The SoM include supplies mailbox and reserved-memory references at lines 383–387. The remoteproc driver obtains the exclusive reset control at line 435 and queries status at line 490.

.. START:image:0:9:5

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Source-derived AM625 M4F reset path (conceptual, not a runtime trace).

.. END:image:0:9:5

|

Additional sources: drivers/remoteproc/ti_k3_m4_remoteproc.c; Documentation/devicetree/bindings/reset/ti,sci-reset.yaml.

.. START:section:0:10
Lyra — provider translation and firmware calls
==============================================

.. END:section:0:10

.. START:main_content:0:10
The TI SCI reset provider uses a custom OF translation callback rather than treating the specifier as a single integer. It creates an internal control containing the firmware device ID and reset bitmask. The reset core receives an allocated ID for later operations.

.. END:main_content:0:10

.. START:code:0:10:0

.. code-block:: c

   control->dev_id = reset_spec->args[0];
   control->reset_mask = reset_spec->args[1];
   mutex_init(&control->lock);
   
   return idr_alloc(&data->idr, control, 0, 0, GFP_KERNEL);

.. END:code:0:10:0

Source: Lyra / drivers/reset/reset-ti-sci.c, lines 197–201.

.. START:code:0:10:2

.. code-block:: c

       control = idr_find(&data->idr, id);
       if (!control)
           return -EINVAL;
   
       mutex_lock(&control->lock);
   
       ret = dev_ops->get_device_resets(sci, control->dev_id, &reset_state);
       if (ret)
           goto out;
   
       if (assert)
           reset_state |= control->reset_mask;
       else
           reset_state &= ~control->reset_mask;
   
       ret = dev_ops->set_device_resets(sci, control->dev_id, reset_state);
   out:
       mutex_unlock(&control->lock);
   
       return ret;

.. END:code:0:10:2

Source: Lyra / drivers/reset/reset-ti-sci.c, lines 72–91.

The provider reads the device reset state, sets or clears only the requested mask and sends the updated state through the TI SCI device operations. The firmware protocol driver implements the set/get calls in drivers/firmware/ti_sci.c, lines 895 onward and 950 onward. A mutex protects the selected control read-modify-write path.

How to inspect the remote processor without changing its state
--------------------------------------------------------------

.. START:code:0:10:6

.. code-block:: bash

   $ for r in /sys/class/remoteproc/remoteproc*; do
       [ -d "$r" ] || continue
       printf "\n%s\n" "$r"
       for a in name state firmware; do
           [ ! -r "$r/$a" ] || cat "$r/$a"
       done
   done
   $ dmesg | grep -iE "remoteproc|m4f|ti.sci|reset"

.. END:code:0:10:6

Match the reported name to the actual M4F device. An index such as remoteproc0 may change between boots. A running or attached state is not a direct read of all reset bits. Use logs and the remoteproc lifecycle to understand the result.

.. START:warning:0:10:8

.. warning::

   |  Do not stop/start remote processors or send raw TI SCI commands as a reset experiment. The wakeup R5F is reserved for Device Management firmware in the supplied SoM source (lines 389–392).

.. END:warning:0:10:8

.. START:section:0:11
Reset consumer APIs and safe driver integration
===============================================

.. END:section:0:11

.. START:table:0:11:0

.. csv-table:: Table 7. Linux reset consumer APIs and behavior
   :header: "API", "Behavior"
   :align: center
   :class: align-center

   "devm_reset_control_get_exclusive(dev, id)", "Get an exclusive managed handle. Check IS_ERR and propagate error."
   "devm_reset_control_get_optional_exclusive(dev, id)", "Missing optional resource may yield NULL; other errors still propagate."
   "devm_reset_control_get_shared(dev, id)", "Reference-counted release of shared line; balance assert/deassert."
   "reset_control_assert / deassert", "Activate or release reset; supported semantics depend on provider."
   "reset_control_reset", "Request a reset pulse; requires provider .reset callback."
   "reset_control_status", "0 = released; positive = asserted; negative = error/unsupported."

.. END:table:0:11:0

The Pollux and Lyra providers shown here implement assert/deassert, not necessarily pulse reset. The Segin legacy provider implements pulse reset. The reset core returns -ENOTSUPP for unsupported pulse operations (core.c lines 327–359) and for missing status callbacks (605–618). Shared resets must not be treated as an exclusive physical line.

Illustrative consumer fragment — not a patch for any board
----------------------------------------------------------

.. START:code:0:11:3

.. code-block:: c

   /* Only for a device requiring a level-controlled reset. */
   struct reset_control *rst;
   int ret;
   
   rst = devm_reset_control_get_exclusive(dev, "core");
   if (IS_ERR(rst))
       return dev_err_probe(dev, PTR_ERR(rst), "reset lookup\n");
   
   /* Supplies/clocks must already be in the required state. */
   ret = reset_control_assert(rst);
   if (ret)
       return ret;
   usleep_range(min_reset_us, min_reset_us + 100);
   ret = reset_control_deassert(rst);
   if (ret)
       return ret;
   /* Wait required settling time before accessing registers. */

.. END:code:0:11:3

The reset name and minimum delay are placeholders for values from the device binding and data sheet. A real probe also handles clock, regulator and PM cleanup on every error path. Managed acquisition releases the handle at detach, but does not guarantee that hardware is returned to a safe state.

.. START:section:0:12
Kernel configuration, build and runtime verification
====================================================

.. END:section:0:12

Configuration evidence from the archives
----------------------------------------

.. START:table:0:12:1

.. csv-table:: Table 8. Verified kernel reset configuration options
   :header: "Kernel", "Verified .config values"
   :align: center
   :class: align-center

   "Pollux 6.6.23", "RESET_CONTROLLER=y; RESET_IMX7=y; PCI_IMX6=y; PHY_FSL_IMX8M_PCIE=y; PWRSEQ_SIMPLE=y; IMX2_WDT=y; DEBUG_FS=y"
   "Lyra 6.1.46", "RESET_CONTROLLER=y; RESET_TI_SCI=y; TI_SCI_PROTOCOL=y; TI_K3_M4_REMOTEPROC=m; DEBUG_FS=y"
   "Segin and Wega", "No .config available; inspect the actual build configuration."

.. END:table:0:12:1

Values above have CONFIG_ prefix in .config. Pollux reset Kconfig line 85; Lyra reset Kconfig line 258. A source .config is not proof of the running kernel configuration.

Host: locate actual reset-related sources
-----------------------------------------

.. START:code:0:12:4

.. code-block:: bash

   $ grep -nE "^CONFIG_(RESET|TI_SCI|TI_SYSC|IMX2_WDT)" .config
   $ grep -R -nE "#reset-cells|reset-names|reset-gpios|reset-gpio" \
       arch/arm/boot/dts/imx6ul* 2>/dev/null
   # For arm64, use the matching freescale/ or ti/ DTS directory.

.. END:code:0:12:4

Use the existing PHYTEC BSP build environment, defconfig, and toolchain. Make the smallest board-level change possible. Build the actual board DTB and kernel/modules only if required. For Yocto, preserve changes in a layer and recipe patch; do not edit the deployed DTB blindly. Retain a known-good boot entry and serial console for rollback.

Target: identify the active model and inspect dependencies
----------------------------------------------------------

.. START:code:0:12:7

.. code-block:: bash

   $ uname -r
   $ tr -d "\000" </proc/device-tree/model; echo
   $ dmesg | grep -iE "reset|defer|sysc|prm|ti.sci|pcie|watchdog"
   $ find /sys/firmware/devicetree/base -type f \
       \( -name resets -o -name reset-names -o -name reset-gpios \)
   # Optional if debugfs is mounted and readable:
   $ cat /sys/kernel/debug/devices_deferred 2>/dev/null
   $ cat /sys/kernel/debug/clk/clk_summary 2>/dev/null

.. END:code:0:12:7

.. START:note:0:12:8

.. note::

   |  No universal reset_summary debugfs interface is established by the supplied kernels. Clock summaries and deferred-device lists are supporting evidence, not reset-state readouts. Missing files may reflect kernel configuration or permissions.

.. END:note:0:12:8

.. START:section:0:13
Troubleshooting and verification checklist
==========================================

.. END:section:0:13

.. START:table:0:13:0

.. csv-table:: Table 9. Reset troubleshooting and corrective actions
   :header: "Symptom", "Investigation and corrective action"
   :align: center
   :class: align-center

   "Probe deferred", "Check provider compatible, enabled node, Kconfig, driver registration and dependent firmware. Do not blindly retry forever."
   "Invalid reset specifier", "Check #reset-cells, phandle, reset-names order, and platform-specific ID or mask."
   "Reset operation unsupported", "Inspect reset_control_ops for .reset, .assert, .deassert and .status; use the documented operation."
   "Peripheral fails after release", "Verify clock rate/enable, power domain, supply, polarity, pinctrl and required settling time."
   "Wega OCP softreset timeout", "Inspect parent target-module registers, clock and reset quirks; see sysc_reset()."
   "Pollux PCIe link fails", "Check external endpoint GPIO versus internal PHY resets, reference clock, supply and hardware seating."
   "Lyra firmware reset failure", "Check TI SCI transport, device ID, mask, ownership and remoteproc state; consult firmware logs."

.. END:table:0:13:0

Before approving a BSP change
-----------------------------

.. START:list:0:13:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["Confirm board model and PCB revision.", "Confirm active kernel, DTB and overlays.", "Identify reset type and owning driver.", "Verify specifier, polarity, delay and hardware wiring.", "Verify clocks, regulators and power domains.", "Build the intended artifact and record source revision.", "Test only on a recoverable board; preserve a working image.", "Record actual logs and functional test results."]}

- Confirm board model and PCB revision.
- Confirm active kernel, DTB and overlays.
- Identify reset type and owning driver.
- Verify specifier, polarity, delay and hardware wiring.
- Verify clocks, regulators and power domains.
- Build the intended artifact and record source revision.
- Test only on a recoverable board; preserve a working image.
- Record actual logs and functional test results.

.. END:list:0:13:2

Key learning
------------

Do not add a resets property merely because a controller exists. The driver binding must require or support that property. Many peripherals are reset through a bus wrapper, internal register operation, power sequence or firmware-managed path. Reset analysis starts with the active board description and follows the consumer to the actual provider.

.. START:section:0:14
Source register and references
==============================

.. END:section:0:14

.. START:main_content:0:14
Primary inputs: DOC08_Reset_References.zip (reset framework, drivers, headers and bindings) and DOC07_Clock_References.zip (PHYTEC board DTS/DTSI, common SoC includes, configuration and clock dependencies). All line references are relative to the exact kernel tree in these exports.

.. END:main_content:0:14

.. START:table:0:14:0

.. csv-table:: Table 10. Kernel archive versions and revision evidence
   :header: "Board / archive tree", "Version and revision evidence"
   :align: center
   :class: align-center

   "linux-mainline-5.10.76-phy5_segin_imx6ul", "5.10.76 / 3606471f1771318654764114aef2ce51db955a36"
   "linux-phytec-imx8mp_pollux", "6.6.23 / f296dd2cafa2c1c47e9c190711d9bfb2ce16b1b8"
   "linux-mainline-5.15.82-phy2_am335x_wega", "5.15.82 / Git information unavailable"
   "linux-phytec-ti_am62x_lyra", "6.1.46 / 028152c46ae782a29fb6b1f7e9f1d8f2e4024f5d"

.. END:table:0:14:0

Kernel documentation to read
----------------------------

Pollux: Documentation/driver-api/reset.rst; Documentation/devicetree/bindings/reset/reset.txt; fsl,imx7-src.yaml in the same binding directory. Segin: fsl,imx-src binding in its reset binding directory (inspect the local format). Lyra: Documentation/devicetree/bindings/reset/ti,sci-reset.yaml. Wega: Documentation/devicetree/bindings/bus/ti-sysc* and local PRM binding if present.

Useful source paths for independent study
-----------------------------------------

Segin: arch/arm/mach-imx/src.c; drivers/watchdog/imx2_wdt.c. Pollux: drivers/reset/reset-imx7.c; include/dt-bindings/reset/imx8mp-reset.h; drivers/phy/freescale/phy-fsl-imx8m-pcie.c; drivers/mmc/core/pwrseq_simple.c. Wega: drivers/bus/ti-sysc.c; arch/arm/mach-omap2/prm33xx.c. Lyra: drivers/reset/reset-ti-sci.c; drivers/firmware/ti_sci.c; drivers/remoteproc/ti_k3_m4_remoteproc.c.

Verification limitations
------------------------

The Wega modern PRM provider file was not collected; Segin and Wega .config were missing. The guide therefore does not claim provider registration details for Wega or runtime configuration for either board. No target hardware or actual reset output was supplied. Diagrams are original explanatory figures; no fabricated screenshots or terminal outputs are included.

Related guides: Document 04 — Schematic Reading and Signal Tracing; Document 05 — Connector Pin Mapping and Voltage-Level Identification; Document 06 — Carrier Board Hardware Interface Configuration; Document 07 — Linux Clock Framework and Clock Configuration. Next: Document 09 — Linux Regulator and PMIC Configuration.
