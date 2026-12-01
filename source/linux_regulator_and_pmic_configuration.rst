.. _linux-regulator-and-pmic-configuration:

======================================
Linux Regulator and PMIC Configuration
======================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:main_content:0:0
Identify fixed and variable regulators; distinguish a power rail from a regulator provider and consumer; follow a supply phandle to its driver; understand voltage constraints, enable control and dependency chains; inspect PMIC status and troubleshoot peripheral power issues without disrupting critical rails.

.. END:main_content:0:0

Guide map
---------

.. START:table:0:0:1

.. csv-table:: Table 2. Regulator and PMIC learning topics
   :header: "Topic group", "Coverage"
   :align: center
   :class: align-center

   "Fundamentals", "Power fundamentals, framework, DT properties"
   "Segin", "Segin GPIO DVFS and fixed regulators"
   "Pollux", "Pollux PMIC, CPU rail and SD-card supplies"
   "Wega and Lyra", "Wega TPS65910 and Lyra TPS65219"
   "Configuration", "Lyra SD card, kernel APIs and configuration"
   "Verification", "Runtime inspection, troubleshooting and source register"

.. END:table:0:0:1

.. START:note:0:0:2

.. note::

   |  Internal reference. Uses supplied PHYTEC kernel exports and confidential schematic excerpts. No hardware measurement, kernel build, deployment or live PMIC operation was performed. Source excerpts retain original line references; commands are proposed verification procedures.

.. END:note:0:0:2

.. START:section:0:1
Power rails, regulators and PMICs
=================================

.. END:section:0:1

.. START:main_content:0:1
A power rail is a named electrical supply net, such as VDD_ARM or VDD_3V3. A regulator creates or maintains a controlled voltage or current for a load. The input rail, output rail, enable signal and feedback path are distinct. A PMIC combines multiple power functions in one IC, often with sequencing, fault reporting and an I²C control interface.

.. END:main_content:0:1

.. START:table:0:1:0

.. csv-table:: Table 3. Voltage regulator types and operating principles
   :header: "Type", "How it works / BSP implication"
   :align: center
   :class: align-center

   "Fixed voltage", "Output is nominally constant. Linux may describe an always-present rail or a GPIO-controlled load switch."
   "LDO", "Linear pass element regulates down from input; requires headroom and dissipates heat."
   "BUCK", "Switching step-down converter using an inductor and capacitors; common for higher-current rails."
   "GPIO selector", "External circuit selects a discrete voltage based on GPIO state; not an analog voltage output from the GPIO."
   "PMIC", "Multiple BUCK/LDO outputs, enable controls and sequencing; may use register maps and interrupts."

.. END:table:0:1:0

.. START:image:0:1:1

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Conceptual power supply path. Different rails can share a common upstream supply.

.. END:image:0:1:1

|

Voltage, current and sequencing
-------------------------------

Linux DT voltage properties use microvolts: 3300000 means 3.3 V; 1800000 means 1.8 V. Current properties use microamps. A regulator voltage range is an allowed software constraint, not a voltage measurement or an assertion of electrical tolerance. A rail may be enabled before Linux starts; hardware sequencing and boot firmware can establish initial values.

For a peripheral, power supply, signal I/O voltage, clock, reset and power domain all need to be considered. A PMIC output cannot be assumed safe to change just because a driver supports more voltage selectors.

.. START:warning:0:1:3

.. warning::

   |  Do not alter CPU, DDR, SoC, PMIC or boot-storage voltage constraints as a learning experiment. Wrong voltage or sequencing can cause permanent damage, unstable operation or data corruption.

.. END:warning:0:1:3

.. START:section:0:2
Linux Regulator Framework architecture
======================================

.. END:section:0:2

.. START:main_content:0:2
The regulator core provides a common interface between a consumer driver and hardware-specific regulator providers. Providers register regulator descriptors and operations. A consumer acquires a handle by supply name, not by writing PMIC registers directly. The framework manages constraints, supply dependencies and enable references.

.. END:main_content:0:2

.. START:image:0:2:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Conceptual Linux regulator framework. MFD is used by some PMICs, not all.

.. END:image:0:2:0

|

.. START:table:0:2:1

.. csv-table:: Table 4. Linux regulator framework source files
   :header: "Kernel source path", "Purpose"
   :align: center
   :class: align-center

   "drivers/regulator/core.c", "Core registration, consumer lookup, enable/disable, voltage changes and debugfs."
   "drivers/regulator/of_regulator.c", "Device tree constraints and matching."
   "drivers/regulator/devres.c", "Managed consumer acquisition and resource lifetime."
   "include/linux/regulator/consumer.h", "Consumer APIs."
   "include/linux/regulator/driver.h", "Provider descriptors, registration and operations."
   "drivers/regulator/helpers.c", "Common register-map helpers and voltage selector helpers."
   "drivers/mfd/ and drivers/base/regmap/", "PMIC parent/child devices and register access, when applicable."

.. END:table:0:2:1

Registration and control flow
-----------------------------

A provider describes voltage ranges or tables, enable registers, selector registers and callbacks. devm_regulator_register() returns a regulator device or error pointer. The consumer’s regulator_enable() call is reference-counted and can enable an upstream supply. A successful call does not prove the actual voltage is within tolerance; it proves the driver accepted the operation.

The PMIC communication path can be direct I²C/regmap or an MFD parent with children that share regmap and interrupt resources. Pollux uses the former; Wega and Lyra demonstrate the latter.

Source: Pollux drivers/regulator/core.c lines 2947 and 4179 (enable and set voltage entry points); devres.c lines 51–55 (managed get).

.. START:section:0:3
Device tree regulator configuration
===================================

.. END:section:0:3

.. START:main_content:0:3
A provider node describes a supply. A consumer property such as vmmc-supply references that provider with a phandle. Property names depend on the specific consumer binding: the driver requests the matching string without the -supply suffix.

.. END:main_content:0:3

.. START:table:0:3:0

.. csv-table:: Table 5. Device tree regulator properties
   :header: "Property", "Interpretation"
   :align: center
   :class: align-center

   "regulator-name", "Human-readable rail name, not a universal consumer lookup key."
   "regulator-min-microvolt / max", "Allowed voltage bounds. Equal values describe a fixed constraint."
   "regulator-boot-on", "Rail is expected to be on at boot; does not forbid later disable."
   "regulator-always-on", "Rail must not be disabled by normal regulator control."
   "vin-supply / <name>-supply", "Upstream input or consumer supply reference, according to binding."
   "regulator-ramp-delay", "Voltage slew rate in µV/µs where supported."
   "startup-delay-us / off-on-delay-us", "Fixed regulator enable settling and minimum off/on time."
   "regulator-allow-bypass", "Permits bypass operation if supported; does not force bypass."

.. END:table:0:3:0

How the framework reads constraints
-----------------------------------

.. START:code:0:3:2

.. code-block:: c

   constraints->name = of_get_property(np, "regulator-name", NULL);
   
   if (!of_property_read_u32(np, "regulator-min-microvolt", &pval))
       constraints->min_uV = pval;
   
   if (!of_property_read_u32(np, "regulator-max-microvolt", &pval))
       constraints->max_uV = pval;
   
   /* Voltage change possible? */
   if (constraints->min_uV != constraints->max_uV)
       constraints->valid_ops_mask |= REGULATOR_CHANGE_VOLTAGE;
   
   /* Do we have a voltage range, if so try to apply it? */
   if (constraints->min_uV && constraints->max_uV)
       constraints->apply_uV = true;

.. END:code:0:3:2

Source: Pollux / drivers/regulator/of_regulator.c, lines 97–111.

.. START:code:0:3:4

.. code-block:: c

   constraints->boot_on = of_property_read_bool(np, "regulator-boot-on");
   constraints->always_on = of_property_read_bool(np, "regulator-always-on");
   if (!constraints->always_on) /* status change should be possible. */
       constraints->valid_ops_mask |= REGULATOR_CHANGE_STATUS;
   
   constraints->pull_down = of_property_read_bool(np, "regulator-pull-down");
   
   if (of_property_read_bool(np, "regulator-allow-bypass"))
       constraints->valid_ops_mask |= REGULATOR_CHANGE_BYPASS;

.. END:code:0:3:4

Source: Pollux / drivers/regulator/of_regulator.c, lines 128–136.

The core permits voltage changes only where constraints allow them. A range does not guarantee that every intermediate voltage is supported; the provider selects a representable value. Always check the actual binding and supported voltage table.

.. START:note:0:3:7

.. note::

   |  Do not add arbitrary supply property names or copy another platform’s voltage constraints. They must agree with the hardware and consumer driver.

.. END:note:0:3:7

.. START:section:0:4
Segin — GPIO-selected voltage regulator
=======================================

.. END:section:0:4

.. START:main_content:0:4
The supplied i.MX6UL PHYTEC SoM DTS declares a regulator-gpio provider. It selects an external DC supply using GPIO4 line 14. The CPU node references this regulator through dc-supply, separate from the internal ARM and SoC supplies inherited from imx6ul.dtsi.

.. END:main_content:0:4

.. START:code:0:4:0

.. code-block:: console

       reg_gpio_dvfs: regulator-gpio {
           compatible = "regulator-gpio";
           pinctrl-names = "default";
           pinctrl-0 = <&pinctrl_dvfs>;
           regulator-min-microvolt = <1300000>;
           regulator-max-microvolt = <1400000>;
           regulator-ramp-delay = <500>;
           regulator-name = "gpio_dvfs";
           regulator-type = "voltage";
           gpios = <&gpio4 14 GPIO_ACTIVE_HIGH>;
           gpios-states = <0>;
           states = <1300000 0x1 1400000 0x0>;
           enable-at-boot;
       };
   };
   
   &cpu0 {
       dc-supply = <&reg_gpio_dvfs>;

.. END:code:0:4:0

Source: Segin / arch/arm/boot/dts/imx6ul-phytec-phycore-som.dtsi, lines 39–56.

.. START:table:0:4:2

.. csv-table:: Table 6. Segin GPIO DVFS voltage selection
   :header: "GPIO selector state", "Requested rail voltage"
   :align: center
   :class: align-center

   "Logical 0", "1.4 V"
   "Logical 1", "1.3 V"

.. END:table:0:4:2

The initial GPIO state is 0, and the states property maps voltage to a GPIO bitmask. GPIO_ACTIVE_HIGH indicates logical and physical levels agree for this selector. The regulator-type is voltage. These are source descriptions, not physical measurements.

Provider implementation
-----------------------

.. START:code:0:4:5

.. code-block:: c

   for (ptr = 0; ptr < data->nr_states; ptr++)
       if (data->states[ptr].value < best_val &&
           data->states[ptr].value >= min_uV &&
           data->states[ptr].value <= max_uV) {
           target = data->states[ptr].gpios;
           best_val = data->states[ptr].value;
           if (selector)
               *selector = ptr;
       }
   
   if (best_val == INT_MAX)
       return -EINVAL;
   
   for (ptr = 0; ptr < data->nr_gpios; ptr++) {
       state = (target & (1 << ptr)) >> ptr;
       gpiod_set_value_cansleep(data->gpiods[ptr], state);
   }
   data->state = target;
   
   return 0;

.. END:code:0:4:5

Source: Segin / drivers/regulator/gpio-regulator.c, lines 64–83.

The driver searches supported states within min_uV and max_uV, then sets GPIO descriptors. If no compatible state exists it returns -EINVAL. It does not synthesize intermediate voltages. The regulator is registered at line 332 and matches regulator-gpio at lines 345–349.

.. START:warning:0:4:8

.. warning::

   |  Segin .config and the actual imx6q-cpufreq.c consumer source were absent in the new export. The board DT links dc-supply, but the deployed CPU frequency control path is not verified. Do not toggle GPIO4_IO14 manually.

.. END:warning:0:4:8

.. START:section:0:5
Segin — fixed supplies and internal regulators
==============================================

.. END:section:0:5

.. START:main_content:0:5
In the SoC description, CPU arm-supply and soc-supply reference internal ANATOP regulators. The carrier DTS adds fixed-voltage regulators for audio and ADC reference, and a GPIO-controlled fixed regulator for the CAN transceiver.

.. END:main_content:0:5

.. START:code:0:5:0

.. code-block:: console

   arm-supply = <&reg_arm>;
   soc-supply = <&reg_soc>;

.. END:code:0:5:0

Source: Segin / arch/arm/boot/dts/imx6ul.dtsi, lines 89–90.

.. START:code:0:5:2

.. code-block:: console

   reg_can1_en: regulator-can1 {
       compatible = "regulator-fixed";
       pinctrl-names = "default";
       pinctrl-0 = <&princtrl_flexcan1_en>;
       regulator-name = "Can";
       regulator-min-microvolt = <3300000>;
       regulator-max-microvolt = <3300000>;
       gpio = <&gpio5 2 GPIO_ACTIVE_HIGH>;
       enable-active-high;
       status = "disabled";
   };

.. END:code:0:5:2

Source: Segin / arch/arm/boot/dts/imx6ul-phytec-segin.dtsi, lines 32–42.

.. START:code:0:5:4

.. code-block:: console

   &can1 {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_flexcan1>;
       xceiver-supply = <&reg_can1_en>;
       status = "disabled";
   };

.. END:code:0:5:4

Source: Segin / arch/arm/boot/dts/imx6ul-phytec-segin.dtsi, lines 94–99.

The CAN supply uses GPIO5 line 2 as an active-high enable. Both the provider and CAN node are disabled in these base fragments, so the reference alone does not establish that a selected Segin variant enables CAN. Inspect the final board DTS and live DT before testing. A fixed regulator may represent transceiver control rather than a programmable converter.

Find related source from the kernel root
----------------------------------------

.. START:code:0:5:8

.. code-block:: bash

   $ grep -nE "reg_gpio_dvfs|dc-supply|pinctrl_dvfs" \
     arch/arm/boot/dts/imx6ul-phytec-phycore-som.dtsi
   $ grep -nE "reg_arm:|reg_soc:|arm-supply|soc-supply" \
     arch/arm/boot/dts/imx6ul.dtsi
   $ grep -nE "reg_can1_en|xceiver-supply|reg_sound" \
     arch/arm/boot/dts/imx6ul-phytec-segin.dtsi
   $ grep -n "regulator-gpio" drivers/regulator/gpio-regulator.c

.. END:code:0:5:8

Follow the consumer’s phandle to the provider, locate compatible, and find the matching driver. For internal rails, inspect drivers/regulator/anatop-regulator.c and CONFIG_REGULATOR_ANATOP. A GPIO-controlled fixed supply uses drivers/regulator/fixed.c; a GPIO voltage selector uses gpio-regulator.c.

.. START:note:0:5:10

.. note::

   |  No matching Segin schematic was provided. Physical rail test points, external regulator part numbers and actual CAN population are not inferred.

.. END:note:0:5:10

.. START:section:0:6
Pollux — PCA9450C PMIC and I²C binding
======================================

.. END:section:0:6

.. START:main_content:0:6
The PCM-070 SoM uses PCA9450CHN (U3). On the supplied schematic, I2C1_SCL and I2C1_SDA connect to PMIC pins 41 and 42 respectively. The schematic marks the 7-bit slave address 0x25. The matching DTS describes an enabled I²C1 controller and a PMIC interrupt on GPIO4 line 18, level low.

.. END:main_content:0:6

.. START:code:0:6:0

.. code-block:: console

   status = "okay";
   
   pmic: pmic@25 {
       compatible = "nxp,pca9450c";
       reg = <0x25>;
       interrupts = <18 IRQ_TYPE_LEVEL_LOW>;
       interrupt-parent = <&gpio4>;
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_pmic>;

.. END:code:0:6:0

Source: Pollux / arch/arm64/boot/dts/freescale/imx8mp-phycore-som.dtsi, lines 120–129.

.. START:image:0:6:2

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. PCM-070 PCB 1549.3 rev 002, sheet 3: PCA9450CHN U3, I²C and reset/power control connections. Original excerpt, internal use.

.. END:image:0:6:2

|

Linux binding path
------------------

nxp,pca9450c matches pca9450_of_match in drivers/regulator/pca9450-regulator.c (1133–1134). The driver initializes I²C regmap at lines 962–967 and registers regulators at 1043–1050. This is a direct I²C regulator driver; a separate MFD child is not required in this implementation.

.. START:note:0:6:4

.. note::

   |  I²C address 0x25 is not a Linux adapter number. Do not scan or write a live PMIC bus merely to prove the address; use driver binding and logs.

.. END:note:0:6:4

.. START:section:0:7
Pollux — CPU and PMIC rail constraints
======================================

.. END:section:0:7

.. START:code:0:7:0

.. code-block:: console

   buck2: BUCK2 {
       nxp,dvs-run-voltage = <950000>;
       nxp,dvs-standby-voltage = <850000>;
       regulator-always-on;
       regulator-boot-on;
       regulator-max-microvolt = <1050000>;
       regulator-min-microvolt = <805000>;
       regulator-name = "VDD_ARM (BUCK2)";
       regulator-ramp-delay = <3125>;
   };

.. END:code:0:7:0

Source: Pollux / arch/arm64/boot/dts/freescale/imx8mp-phycore-som.dtsi, lines 140–149.

The CPU nodes reference buck2 at lines 34–48. The run and standby settings are 950000 and 850000 µV. The board constraint permits 805000–1050000 µV; these values are not a recommendation to change the CPU voltage. Actual DVFS uses the deployed CPU/OPP configuration and regulator driver.

.. START:image:0:7:3

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. PCM-070 sheet 3: BUCK2 VDD_ARM (L2, TP19) and BUCK1 VDD_SOC (L3, TP20), original schematic excerpt.

.. END:image:0:7:3

|

.. START:table:0:7:4

.. csv-table:: Table 7. Pollux PMIC regulator voltage constraints
   :header: "DT regulator", "Allowed voltage (V)"
   :align: center
   :class: align-center

   "BUCK1 / VDD_SOC", "0.805–1.000"
   "BUCK2 / VDD_ARM", "0.805–1.050"
   "BUCK4 / VDD_3V3", "3.3"
   "BUCK5 / VDD_1V8", "1.8"
   "BUCK6 / NVCC_DRAM_1V1", "1.045–1.155"
   "LDO1 / NVCC_SNVS_1V8", "1.71–1.95"
   "LDO3 / VDDA_1V8", "1.8"
   "LDO5 / NVCC_SD2", "1.8–3.3"

.. END:table:0:7:4

Source: Pollux SoM DTSI, lines 130–198. Schematic sheet 3 marks BUCK4 disabled / feedback connected to VIN_3V3. The logical DT rail name alone does not establish that BUCK4 physically generates VDD_3V3; check assembly options and driver handling.

.. START:section:0:8
Pollux — SD-card power and signaling
====================================

.. END:section:0:8

.. START:main_content:0:8
The SD-card interface separates card power (VMMC) from the host signaling supply (VQMMC). In Pollux, the carrier DTS represents VSD_3V3 as a GPIO-controlled fixed regulator. LDO5 from the SoM PMIC is the signaling supply. This is an example of two providers supplying one peripheral.

.. END:main_content:0:8

.. START:code:0:8:0

.. code-block:: console

   reg_usdhc2_vmmc: regulator-usdhc2 {
       compatible = "regulator-fixed";
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_reg_usdhc2_vmmc>;
       regulator-name = "VSD_3V3";
       regulator-min-microvolt = <3300000>;
       regulator-max-microvolt = <3300000>;
       gpio = <&gpio2 19 GPIO_ACTIVE_HIGH>;
       enable-active-high;
       startup-delay-us = <100>;
       off-on-delay-us = <12000>;
   };

.. END:code:0:8:0

Source: Pollux / arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts, lines 105–116.

.. START:code:0:8:2

.. code-block:: console

       cd-gpios = <&gpio2 12 GPIO_ACTIVE_LOW>;
       disable-wp;
       vmmc-supply = <&reg_usdhc2_vmmc>;
       vqmmc-supply = <&ldo5>;
       bus-width = <4>;
       status = "okay";
   };

.. END:code:0:8:2

Source: Pollux / arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts, lines 430–436.

.. START:image:0:8:4

.. figure:: _images/figure_05.png
   :width: 100%
   :align: center

   Figure 5. Conceptual VMMC path from the actual Pollux DTS. VQMMC comes separately from PMIC LDO5.

.. END:image:0:8:4

|

Startup delay is 100 µs and off-on delay is 12000 µs. The host uses a card-detect GPIO and a four-bit bus. The SoM schematic sheet 3 shows PMIC LDO5 / NVCC_SD2 and a switched card supply X_VDDSW_SD2; the carrier sheet 20 labels VCC_3V3_SD2. Follow the actual schematic and selected BSP before modifying either voltage.

Consumer driver source
----------------------

.. START:code:0:8:7

.. code-block:: c

   mmc->supply.vmmc = devm_regulator_get_optional(dev, "vmmc");
   mmc->supply.vqmmc = devm_regulator_get_optional(dev, "vqmmc");

.. END:code:0:8:7

Source: Pollux / drivers/mmc/core/regulator.c, lines 253–254.

MMC obtains vmmc and vqmmc as optional regulators, then sets/enables supplies according to the host/card operating state. See regulator.c lines 119–128 and 193–221 for voltage and enable paths. Do not infer that a 1.8 V signaling mode is active from the allowed LDO5 range alone.

.. START:warning:0:8:10

.. warning::

   |  Do not force a voltage transition or power-cycle the card containing the running root filesystem. Use an approved test image and a noncritical test card.

.. END:warning:0:8:10

.. START:section:0:9
Wega — TPS65910 and MFD architecture
====================================

.. END:section:0:9

.. START:main_content:0:9
The AM335x PHYTEC SoM describes PMIC address 0x2d on I²C0, with compatible supplied by the included tps65910.dtsi. The fixed upstream vcc5v rail is referenced by PMIC input supplies. The CPU node uses cpu0-supply to reference vdd1_reg.

.. END:main_content:0:9

.. START:code:0:9:0

.. code-block:: console

   #include "tps65910.dtsi"
   
   &tps {
       vcc1-supply = <&vcc5v>;
       vcc2-supply = <&vcc5v>;
       vcc3-supply = <&vcc5v>;
       vcc4-supply = <&vcc5v>;
       vcc5-supply = <&vcc5v>;
       vcc6-supply = <&vcc5v>;
       vcc7-supply = <&vcc5v>;
       vccio-supply = <&vcc5v>;

.. END:code:0:9:0

Source: Wega / arch/arm/boot/dts/am335x-phycore-som.dtsi, lines 237–248.

.. START:code:0:9:2

.. code-block:: console

   vdd1_reg: regulator@2 {
       /* VDD_MPU voltage limits 0.95V - 1.325V with +/-4% tolerance */
       regulator-name = "vdd_mpu";
       regulator-min-microvolt = <912500>;
       regulator-max-microvolt = <1378000>;
       regulator-boot-on;
       regulator-always-on;
   };
   
   vdd2_reg: regulator@3 {
       /* VDD_CORE voltage limits 0.95V - 1.1V with +/-4% tolerance */
       regulator-name = "vdd_core";
       regulator-min-microvolt = <912500>;
       regulator-max-microvolt = <1150000>;
       regulator-boot-on;
       regulator-always-on;
   };

.. END:code:0:9:2

Source: Wega / arch/arm/boot/dts/am335x-phycore-som.dtsi, lines 258–274.

.. START:image:0:9:4

.. figure:: _images/figure_06.png
   :width: 100%
   :align: center

   Figure 6. Wega driver relationship from the supplied kernel.

.. END:image:0:9:4

|

drivers/mfd/tps65910.c initializes regmap (483) and adds child devices (515). The child tps65910-pmic is named at line 37. drivers/regulator/tps65910-regulator.c parses DT regulator data at 1083–1086 and uses the parent regmap to register each provider at 1204–1217.

The DTS constrains MPU to 0.9125–1.378 V and CORE to 0.9125–1.150 V; its comments explain these bounds include tolerance. They do not mean all voltages in the range are valid for every CPU operating point. The SoM also references vmmc_reg for storage (line 71).

.. START:note:0:9:6

.. note::

   |  Wega .config, Git commit and corresponding hardware schematics were not supplied. The MFD and regulator source code is verified, but actual assembly and deployed kernel configuration are not.

.. END:note:0:9:6

.. START:section:0:10
Lyra — TPS65219 PMIC and rail mapping
=====================================

.. END:section:0:10

.. START:main_content:0:10
The PCM-071 SoM schematic identifies TPS6521901RSMR (U31). The PMIC SCL/SDA pins 10/9 connect to X_I2C0_SCL and X_I2C0_SDA. The non-rev0 Lyra SoM DTS binds ti,tps65219 at address 0x30 under main_i2c0. The regulator child is created by the MFD parent.

.. END:main_content:0:10

.. START:image:0:10:0

.. figure:: _images/figure_07.png
   :width: 100%
   :align: center

   Figure 7. PCM-071 PCB 1573.2 rev 001, sheet 3: U31 BUCK and LDO output nets, I²C and power-good signals. Original internal schematic excerpt.

.. END:image:0:10:0

|

.. START:table:0:10:1

.. csv-table:: Table 8. Lyra PMIC outputs and schematic power rails
   :header: "Provider label / output", "DTS voltage", "Schematic net / TP"
   :align: center
   :class: align-center

   "vdd_core / buck1", "0.75 V", "VDD_CORE / TP23"
   "vdd_3v3 / buck2", "3.3 V", "VDD_3V3 / TP8"
   "vdd_ddr4 / buck3", "1.2 V", "VDD_DDR4 / TP22"
   "vddshv5_sdio / ldo1", "3.3 V", "SoC_VDDSHV5_SDIO / TP16"
   "vddr_core / ldo2", "0.85 V", "VDDR_CORE / TP12"
   "vdda_1v8 / ldo3", "1.8 V", "VDDA_1V8 / TP14"
   "vdd_2v5 / ldo4", "2.5 V", "VDD_2V5 / TP13"

.. END:table:0:10:1

Source: Lyra k3-am62-phycore-som.dtsi lines 251–335; PCM-071 sheet 3. Voltages are DTS constraints, not readings at the listed test points.

.. START:section:0:11
Lyra — supply dependencies and SD card
======================================

.. END:section:0:11

.. START:code:0:11:0

.. code-block:: console

   pmic@30 {
       compatible = "ti,tps65219";
       reg = <0x30>;
       buck1-supply = <&vcc_5v0_som>;
       buck2-supply = <&vcc_5v0_som>;
       buck3-supply = <&vcc_5v0_som>;
       ldo1-supply = <&vdd_3v3>;
       ldo2-supply = <&vdd_1v8>;
       ldo3-supply = <&vcc_5v0_som>;
       ldo4-supply = <&vcc_5v0_som>;

.. END:code:0:11:0

Source: Lyra / arch/arm64/boot/dts/ti/k3-am62-phycore-som.dtsi, lines 257–266.

BUCK1–3 receive the fixed 5 V SoM supply; LDO1 uses VDD_3V3, LDO2 uses VDD_1V8, and LDO3/4 reference the 5 V rail in the DTS. The parent MFD driver initializes regmap at 243, adds IRQ handling at 250–252 and creates the child devices at 262–264. The regulator child uses the shared parent regmap:

.. START:code:0:11:3

.. code-block:: c

   config.dev = tps->dev;
   config.driver_data = tps;
   config.regmap = tps->regmap;
   
   for (i = 0; i < ARRAY_SIZE(regulators); i++) {
       dev_dbg(tps->dev, "%s regul i= %d START", __func__, i);
       rdev = devm_regulator_register(&pdev->dev, &regulators[i],
                          &config);
       if (IS_ERR(rdev)) {
           dev_err(tps->dev, "failed to register %s regulator\n",
               pdev->name);
           return PTR_ERR(rdev);
       }

.. END:code:0:11:3

Source: Lyra / drivers/regulator/tps65219-regulator.c, lines 317–329.

SD-card signaling configuration
-------------------------------

.. START:code:0:11:6

.. code-block:: console

   &sdhci1 {
       vmmc-supply = <&vcc_3v3_mmc>;
       vqmmc-supply = <&vddshv5_sdio>;
       pinctrl-names = "default";
       pinctrl-0 = <&main_mmc1_pins_default>;
       ti,driver-strength-ohm = <50>;
       disable-wp;
       no-1-8-v;
       status = "okay";

.. END:code:0:11:6

Source: Lyra / arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts, lines 479–487.

Unlike the Pollux example, the supplied Lyra board DTS contains no-1-8-v and the LDO1 constraint is 3.3 V (SoM lines 302–309). Do not enable 1.8 V signaling by deleting the property alone. Check SoM hardware revision, electrical design, PMIC configuration and host support first. Deprecated rev0 SoM uses a separate include; the guide uses the non-rev0 board DTS.

.. START:section:0:12
Kernel APIs and build configuration
===================================

.. END:section:0:12

.. START:table:0:12:0

.. csv-table:: Table 9. Linux regulator consumer APIs
   :header: "Consumer API", "Use"
   :align: center
   :class: align-center

   "devm_regulator_get(dev, ""vcc"")", "Acquire named supply; check IS_ERR and return error."
   "devm_regulator_get_optional()", "Acquire optional supply; distinguish -ENODEV and -EPROBE_DEFER."
   "regulator_enable() / disable()", "Balanced enable reference management; shared rail may remain on."
   "regulator_get_voltage()", "Reported/configured voltage in µV or negative error, not necessarily measured."
   "regulator_set_voltage()", "Request supported voltage in a permitted range; only for approved variable rails."
   "regulator_bulk_get / enable / disable", "Manage multiple supplies with error handling."

.. END:table:0:12:0

Illustrative consumer fragment — not a PHYTEC driver patch
----------------------------------------------------------

.. START:code:0:12:2

.. code-block:: c

   /* Inside probe: an approved consumer with vcc-supply */
   struct regulator *vcc;
   int ret;
   vcc = devm_regulator_get(dev, "vcc");
   if (IS_ERR(vcc))
       return dev_err_probe(dev, PTR_ERR(vcc), "vcc unavailable\n");
   ret = regulator_enable(vcc);
   if (ret)
       return ret;
   /* Disable on later probe failure and in remove path. */

.. END:code:0:12:2

Managed get releases the handle, not a manually acquired enable reference. Balance enable/disable on all exit paths or use a suitable managed enable helper supported by that kernel. The example is not a complete driver.

.. START:table:0:12:4

.. csv-table:: Table 10. Regulator configuration by platform
   :header: "Platform", "Relevant configuration"
   :align: center
   :class: align-center

   "Segin", "REGULATOR, REGULATOR_GPIO, REGULATOR_FIXED_VOLTAGE, REGULATOR_ANATOP; build not verified."
   "Pollux", "REGULATOR=y, REGULATOR_FIXED_VOLTAGE=y, REGULATOR_GPIO=y, REGULATOR_PCA9450=y."
   "Wega", "REGULATOR_TPS65910 and MFD_TPS65910; build not verified."
   "Lyra", "REGULATOR=y, REGULATOR_TPS65219=y, MFD_TPS65219=y, fixed/GPIO regulators=y."

.. END:table:0:12:4

Configuration status from supplied .config and Kconfig; Pollux/Lyra also contain CONFIG_DEBUG_FS=y. Segin/Wega .config absent.

.. START:section:0:13
Runtime regulator inspection — target board
===========================================

.. END:section:0:13

.. START:main_content:0:13
Run these commands on the PHYTEC target, not the development PC. Capture the board model and kernel release first. Use read-only interfaces and retain serial console access. DebugFS may be unavailable or restricted by the kernel configuration or security policy.

.. END:main_content:0:13

.. START:code:0:13:0

.. code-block:: bash

   $ uname -r
   $ tr -d "\000" </proc/device-tree/model; echo
   $ mount | grep debugfs
   # Only if permitted and not already mounted:
   # sudo mount -t debugfs debugfs /sys/kernel/debug
   $ sudo cat /sys/kernel/debug/regulator/regulator_summary
   $ sudo cat /sys/kernel/debug/regulator/supply_map
   $ for r in /sys/class/regulator/regulator.*; do
       [ -d "$r" ] || continue
       printf "%s: " "$r"; cat "$r/name" 2>/dev/null
       for a in microvolts state; do
           [ ! -r "$r/$a" ] || cat "$r/$a"
       done
   done

.. END:code:0:13:0

The summary may report use/open counts, bypass, operating mode, voltage and constraints, with nested supply/consumer relationships. A zero use count does not prove the output is electrically off. Attributes vary by driver and kernel. Compare to the actual schematic, not just a name.

.. START:code:0:13:2

.. code-block:: bash

   $ dmesg | grep -iE "regulator|pmic|pca9450|tps65910|tps65219|defer"
   $ for n in /sys/bus/i2c/devices/*-0025 /sys/bus/i2c/devices/*-002d \
            /sys/bus/i2c/devices/*-0030; do
       [ -d "$n" ] || continue
       echo "$n"; readlink "$n/driver"
   done
   # If dtc is available, inspect the running device tree:
   $ dtc -I fs -O dts /sys/firmware/devicetree/base > /tmp/live.dts

.. END:code:0:13:2

Source: Pollux drivers/regulator/core.c lines 6162–6196 creates regulator_summary and supply_map in debugfs. No captured terminal output is claimed.

.. START:warning:0:13:4

.. warning::

   |  A missing debugfs file may indicate configuration or permissions, not a PMIC failure. Never use i2cset, raw register writes or forced regulator toggling on critical rails.

.. END:warning:0:13:4

.. START:section:0:14
Troubleshooting, validation and references
==========================================

.. END:section:0:14

.. START:table:0:14:0

.. csv-table:: Table 11. Regulator and PMIC troubleshooting
   :header: "Symptom", "Investigation / action"
   :align: center
   :class: align-center

   "Probe deferred", "Check provider driver, enabled parent bus, compatible, supply phandle and earlier logs. Deferred probe can be normal until dependency resolves."
   "Dummy regulator", "Check whether consumer expects a real supply; verify exact binding and final DT. Do not assume absence is safe."
   "Voltage request rejected", "Compare allowed constraint, selector table, requested range, coupled rails and OPP. Never widen limits to suppress errors."
   "Peripheral fails after suspend", "Check suspend-state constraints, upstream supply, power/reset timing and clock dependencies."
   "PMIC probe fails", "Check I²C controller, address, IRQ mapping, driver config and actual assembly. Avoid active bus probing on live critical devices."
   "Rail appears on but device fails", "Check I/O voltage, reset, pinctrl, clock and power-good. Use approved measurements at documented test points only."

.. END:table:0:14:0

Safe BSP workflow
-----------------

Confirm PCB revision and current DTB; trace consumer supply to provider, binding and schematic; inspect the running system; make only reviewed board-specific changes; build with the matching PHYTEC BSP and check DT schema where available; preserve a known-good boot image and recovery console; verify on an approved test board. Restore the known-good image if the new configuration fails.

Source register
---------------

DOC07_Clock_References.zip: board DTS/DTSI and SoC includes. DOC09_Regulator_References.zip: regulator core, provider drivers, MFD drivers, Kconfig, bindings and available .config. Kernel versions are from supplied Makefiles. Wega Git metadata was unavailable.

Binding references in supplied trees: Documentation/devicetree/bindings/regulator/ (regulator.yaml, gpio-regulator.yaml, nxp,pca9450-regulator.yaml, ti,tps65219.yaml where present), and Documentation/devicetree/bindings/mfd/ (TPS65910). Consult the exact branch before editing.

Hardware references: PCM-070-1549-3-002_release.pdf, sheet 3; PCM-071-1573-2-001_release.pdf, sheet 3; PBA-C-17-1552-2-002_release.pdf, sheet 20; PHYTEC Hardware Manual L-1009e.A3, section 7 (Power). Confidential excerpts are for internal reference only.
