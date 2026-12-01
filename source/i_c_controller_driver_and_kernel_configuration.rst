.. _i-c-controller-driver-and-kernel-configuration:

==============================================
I²C Controller Driver and Kernel Configuration
==============================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:main_content:0:0
Explain open-drain signaling, addressing and ACK; identify MMIO, clocks and interrupts; follow adapter registration, transfer callbacks and client-driver operations; compare NXP and TI register models; select and verify kernel configuration.

.. END:main_content:0:0

Guide map
---------

.. START:table:0:0:1

.. csv-table:: Table 2. I²C controller learning topics
   :header: "Topic group", "Learning path"
   :align: center
   :class: align-center

   "Hardware", "Electrical bus, protocol and SoC hardware"
   "Linux framework", "Linux I²C stack, core and probe"
   "NXP implementation", "NXP registers, transfers and board examples"
   "TI implementation", "TI registers, transfers and board examples"
   "Verification", "EEPROM read trace, kernel configuration, runtime verification"

.. END:table:0:0:1

.. START:note:0:0:2

.. note::

   |  Source review only: no board test or kernel compilation was performed. Document 14 will cover pinmux and device integration; Document 15 will cover bus testing and waveform diagnosis.

.. END:note:0:0:2

.. START:section:0:1
I²C fundamentals and electrical operation
=========================================

.. END:section:0:1

.. START:main_content:0:1
I²C (Inter-Integrated Circuit) is a synchronous shared serial bus. A controller starts a transaction, generates the serial clock (SCL) and addresses a target. SDA carries address, data and acknowledgement bits in both directions. Many targets can share the same two signals if their addresses, electrical levels and timing are compatible.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Conceptual open-drain topology. Both signals have separate pull-ups; all participants share the same bus and ground.

.. END:image:0:1:0

|

Open-drain outputs actively sink current for logic 0, but release the line for logic 1. External pull-up resistors charge bus capacitance; a high level is not driven by the controller in normal I²C operation. When any participant holds a line low, the bus remains low. A target may stretch the clock by holding SCL low if the controller and timing support it.

Bus timing and pull-up selection
--------------------------------

Standard-mode is up to 100 kHz and Fast-mode up to 400 kHz. Fast-mode Plus reaches 1 MHz on supporting hardware. Rise time depends on resistance and total bus capacitance. Approximate 30–70% rise time is 0.8473 × R × C. For an illustrative 4.7 kΩ and 100 pF bus, rise time is about 398 ns, longer than the Fast-mode 300 ns limit. Check target sink current, capacitance and voltage before selecting resistors.

.. START:warning:0:1:3

.. warning::

   |  Never connect a 5 V pull-up to an unverified 1.8 V or 3.3 V pad. Do not add pull-ups blindly: existing resistors appear in parallel. Check the matching PHYTEC schematic and fitted components.

.. END:warning:0:1:3

.. START:section:0:2
Protocol: START, address, ACK and data
======================================

.. END:section:0:2

.. START:main_content:0:2
The bus is idle when SDA and SCL are high. START is a high-to-low SDA transition while SCL is high; STOP is the opposite. During data bits, SDA is stable while SCL is high. Bits are sent most significant first. Each byte is followed by a ninth clock for acknowledgement. The receiver pulls SDA low for ACK and releases it for NACK.

.. END:main_content:0:2

.. START:image:0:2:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Conceptual address-only transfer to 7-bit address 0x52 (write), followed by ACK and STOP. Not a hardware capture or a recommended probe command.

.. END:image:0:2:0

|

Address vs. register offset
---------------------------

A 7-bit target address 0x52 is encoded as 0xA4 on the wire for write and 0xA5 for read. In a Linux i2c_msg or device-tree reg property use 0x52, not the shifted byte. A register offset inside the target (for example an EEPROM memory address) is separate from the bus address. Ten-bit addressing has a different address sequence; use only if the controller reports support.

.. START:table:0:2:2

.. csv-table:: Table 3. I²C read, write and combined transaction sequences
   :header: "Transaction", "Wire sequence (S=START, Sr=repeated START, P=STOP)"
   :align: center
   :class: align-center

   "Write data", "S → address+W → ACK → data → ACK → P"
   "Read one byte", "S → address+R → ACK → data from target → NACK → P"
   "Combined register read", "S → address+W → ACK → register byte(s) → ACK(s) → Sr → address+R → ACK → data → NACK → P"

.. END:table:0:2:2

A final read NACK from the controller is normal: it tells the target no more bytes are wanted. A NACK from a target during addressing or writing may indicate absence, busy state or a rejected transfer. Arbitration occurs if multiple controllers attempt to use the bus; a controller that releases SDA but sees low while transmitting a high bit loses arbitration.

.. START:section:0:3
Inside the SoC: controller hardware
===================================

.. END:section:0:3

.. START:main_content:0:3
The CPU accesses the I²C peripheral through the internal SoC interconnect. The controller contains timing logic, control/status registers and a serial state machine that generates the transaction. A data register or FIFO moves bytes between the CPU and the state machine. Pinmux selects the peripheral function on the physical SDA/SCL pads.

.. END:main_content:0:3

.. START:image:0:3:0

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Conceptual I²C controller. FIFO and DMA support depend on the hardware and driver; arrows simplify control and data paths.

.. END:image:0:3:0

|

Clock, reset and power dependencies
-----------------------------------

The peripheral functional clock is not the I²C bus rate. A divider or prescaler derives SCL from it. The bus can be slower because of clock stretching and software latency. The controller must be powered, clocked and out of reset. A configured device tree can still fail if the pad routing is wrong or a target has no supply.

Polling repeatedly reads status; interrupt-driven transfers sleep or wait for controller events; DMA can move blocks between memory and a data register where supported. An IRQ is not the same as one SCL edge: controllers usually report byte/FIFO or completion events. In this guide the i.MX DMA path is optional, while the supplied OMAP driver uses IRQ-driven FIFO transfers and an atomic polling path.

.. START:section:0:4
Linux I²C subsystem architecture
================================

.. END:section:0:4

.. START:image:0:4:0

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. Two software entry points share the controller driver. The data response travels back through the same layers.

.. END:image:0:4:0

|

.. START:table:0:4:1

.. csv-table:: Table 4. Linux I²C subsystem structures
   :header: "Structure", "Role"
   :align: center
   :class: align-center

   "struct i2c_adapter", "One registered bus controller (or logical bus segment)."
   "struct i2c_algorithm", "Callbacks for master_xfer and advertised functionality."
   "struct i2c_client", "One addressed device on an adapter."
   "struct i2c_driver", "Client driver matched to devices, with probe/remove."
   "struct i2c_msg", "Address, flags, length and data-buffer pointer for a message."

.. END:table:0:4:1

Controller drivers are platform drivers, while EEPROM and PMIC drivers are I²C client drivers. An adapter can be registered even with no external targets. A device node in /dev represents the adapter, not an individual EEPROM. A client may bind without i2c-dev being enabled.

.. START:section:0:5
I²C core: registration and transfer APIs
========================================

.. END:section:0:5

.. START:main_content:0:5
Adapter registration makes a controller available to the I²C core. The core enumerates firmware-described clients (including DT children), allocates a bus number or honors an available alias, and matches devices to I²C client drivers. Registration does not prove electrical communication.

.. END:main_content:0:5

.. START:code:0:5:0

.. code-block:: c

       /* Retry automatically on arbitration loss */
       orig_jiffies = jiffies;
       for (ret = 0, try = 0; try <= adap->retries; try++) {
           if (i2c_in_atomic_xfer_mode() && adap->algo->master_xfer_atomic)
               ret = adap->algo->master_xfer_atomic(adap, msgs, num);
           else
               ret = adap->algo->master_xfer(adap, msgs, num);
   
           if (ret != -EAGAIN)
               break;
           if (time_after(jiffies, orig_jiffies + adap->timeout))
               break;
       }
   Source: Pollux | drivers/i2c/i2c-core-base.c, lines 2221–2233.

.. END:code:0:5:0

The core chooses the atomic transfer callback if required and available; otherwise it calls master_xfer. Normal i2c_transfer() locks the bus, invokes __i2c_transfer() and unlocks it. The return value is a message count or a negative error, not a byte count. Retry behavior depends on the adapter and failure code.

.. START:table:0:5:2

.. csv-table:: Table 5. Linux I²C APIs and success conditions
   :header: "API", "Purpose / success condition"
   :align: center
   :class: align-center

   "i2c_transfer(adap, msgs, n)", "Returns n on full success; fewer messages or negative error require handling."
   "i2c_master_send(client, buf, len)", "Returns bytes written or negative error."
   "i2c_master_recv(client, buf, len)", "Returns bytes read or negative error."
   "i2c_smbus_read_byte_data(client, cmd)", "Returns 0–255 or negative error, if supported."
   "i2c_add_numbered_adapter(adap)", "Registers adapter; numbering can fall back to dynamic allocation."

.. END:table:0:5:2

Example: a combined read in a kernel client driver
--------------------------------------------------

.. START:code:0:5:4

.. code-block:: c

   /* Illustrative 8-bit register read, not a complete driver. */
   u8 reg = 0x10, value;
   struct i2c_msg msg[2] = {
       { .addr = client->addr, .len = 1, .buf = &reg },
       { .addr = client->addr, .flags = I2C_M_RD,
         .len = 1, .buf = &value },
   };
   int ret = i2c_transfer(client->adapter, msg, 2);
   if (ret != 2)
       return ret < 0 ? ret : -EIO;

.. END:code:0:5:4

.. START:note:0:5:5

.. note::

   |  This example assumes a device with an 8-bit register address and 7-bit I²C address. Do not use it unchanged for EEPROMs with 16-bit memory addresses or arbitrary PMIC registers.

.. END:note:0:5:5

.. START:section:0:6
From device tree to controller probe
====================================

.. END:section:0:6

.. START:main_content:0:6
A SoC DTSI defines the controller address range, IRQ, clocks and compatible strings. A PHYTEC SoM/carrier DTS enables it and adds target devices. The kernel platform bus matches the compatible string with a controller driver. Probe acquires resources, configures the controller and registers an adapter. Only then can client devices use the bus.

.. END:main_content:0:6

.. START:image:0:6:0

.. figure:: _images/figure_05.png
   :width: 100%
   :align: center

   Figure 5. Conceptual probe sequence; exact order and error handling differ by driver.

.. END:image:0:6:0

|

.. START:code:0:6:1

.. code-block:: c

   
       irq = platform_get_irq(pdev, 0);
       if (irq < 0)
           return irq;
   
       base = devm_platform_get_and_ioremap_resource(pdev, 0, &res);
       if (IS_ERR(base))
           return PTR_ERR(base);
   
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 1687–1695.

.. END:code:0:6:1

platform_get_irq() translates the interrupt resource. devm_platform_get_and_ioremap_resource() reserves and maps the MMIO region. The driver uses the mapped virtual address, never directly dereferences the physical address. A negative probe result prevents successful adapter registration; -EPROBE_DEFER allows a dependency to become available later.

.. START:code:0:6:3

.. code-block:: c

       /* Add I2C adapter */
       ret = i2c_add_numbered_adapter(&i2c_imx->adapter);
       if (ret < 0)
           goto clk_notifier_unregister;
   
       pm_runtime_mark_last_busy(&pdev->dev);
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 1795–1800.

.. END:code:0:6:3

.. START:section:0:7
NXP i.MX: registers and clock divider
=====================================

.. END:section:0:7

.. START:main_content:0:7
The classic i.MX controller uses five principal byte-wide registers spaced four bytes apart. The driver declares register indices rather than byte offsets and shifts by the hardware regshift. For Segin and Pollux the shift is 2, giving an index multiplied by four.

.. END:main_content:0:7

.. START:code:0:7:0

.. code-block:: c

   static inline void imx_i2c_write_reg(unsigned int val,
           struct imx_i2c_struct *i2c_imx, unsigned int reg)
   {
       writeb(val, i2c_imx->base + (reg << i2c_imx->hwdata->regshift));
   }
   
   static inline unsigned char imx_i2c_read_reg(struct imx_i2c_struct *i2c_imx,
           unsigned int reg)
   {
       return readb(i2c_imx->base + (reg << i2c_imx->hwdata->regshift));
   }
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 395–405.

.. END:code:0:7:0

.. START:table:0:7:1

.. csv-table:: Table 6. NXP I²C register offsets and functions
   :header: "Register", "Offset", "Function"
   :align: center
   :class: align-center

   "IADR", "0x00", "Own target-mode address register, not remote target address."
   "IFDR", "0x04", "Frequency divider code from lookup table."
   "I2CR", "0x08", "Enable, controller mode, TX/RX, repeated START, ACK control."
   "I2SR", "0x0C", "Busy, arbitration loss, interrupt and received ACK status."
   "I2DR", "0x10", "Address byte and transmit/receive data."

.. END:table:0:7:1

Source: Pollux i2c-imx.c:81–108, 395–405. Physical example: Pollux I2C1 I2DR = 0x30A20000 + 0x10 = 0x30A20010.

Timing and status
-----------------

.. START:code:0:7:4

.. code-block:: c

   
       i2c_imx->cur_clk = i2c_clk_rate;
   
       div = DIV_ROUND_UP(i2c_clk_rate, i2c_imx->bitrate);
       if (div < i2c_clk_div[0].div)
           i = 0;
       else if (div > i2c_clk_div[i2c_imx->hwdata->ndivs - 1].div)
           i = i2c_imx->hwdata->ndivs - 1;
       else
           for (i = 0; i2c_clk_div[i].div < div; i++)
               ;
   
       /* Store divider value */
       i2c_imx->ifdr = i2c_clk_div[i].val;
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 671–684.

.. END:code:0:7:4

The driver rounds the requested division upward and selects a supported table entry, rather than writing a raw frequency to IFDR. For example, a hypothetical 24 MHz parent and 100 kHz request need a divide ratio of at least 240; the actual supported entry determines the achieved bus rate. This is not a measurement. I2CR_IEN enables the module, MSTA selects controller mode and RSTA requests repeated START. I2SR_RXAK reports a received NACK when set.

.. START:warning:0:7:6

.. warning::

   |  Do not use devmem to modify IFDR, I2CR or I2DR while the kernel driver owns this bus. A failed transaction on a PMIC bus can disrupt system power.

.. END:warning:0:7:6

.. START:section:0:8
NXP i.MX: follow a transaction in the driver
============================================

.. END:section:0:8

.. START:main_content:0:8
In Pollux, i2c_imx_xfer() manages runtime PM and calls i2c_imx_xfer_common(). The common function starts the controller, iterates through messages, chooses read/write or optional DMA, and issues STOP on exit. A repeated START is requested between messages. The controller driver checks bus state and the target ACK.

.. END:main_content:0:8

.. START:code:0:8:0

.. code-block:: c

       /* write slave address */
       imx_i2c_write_reg(i2c_8bit_addr_from_msg(msgs), i2c_imx, IMX_I2C_I2DR);
       result = i2c_imx_trx_complete(i2c_imx, atomic);
       if (result)
           return result;
       result = i2c_imx_acked(i2c_imx);
       if (result)
           return result;
       dev_dbg(&i2c_imx->adapter.dev, "<%s> write data\n", __func__);
   
       /* write data */
       for (i = 0; i < msgs->len; i++) {
           dev_dbg(&i2c_imx->adapter.dev,
               "<%s> write byte: B%d=0x%X\n",
               __func__, i, msgs->buf[i]);
           imx_i2c_write_reg(msgs->buf[i], i2c_imx, IMX_I2C_I2DR);
           result = i2c_imx_trx_complete(i2c_imx, atomic);
           if (result)
               return result;
           result = i2c_imx_acked(i2c_imx);
           if (result)
               return result;
       }
       return 0;
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 1192–1215.

.. END:code:0:8:0

The remote address is formed by i2c_8bit_addr_from_msg() and written into I2DR. The driver waits for transfer completion then checks ACK. In the byte loop it repeats those operations for each data byte. In the read path it switches to receive mode, performs the required dummy read and controls the last-byte NACK and STOP sequence.

Interrupt and DMA path
----------------------

The interrupt handler i2c_imx_isr() (line 1004) handles status events; normal transfers wait for completion rather than generating every clock edge in software. Atomic callbacks use polling. The optional DMA path is selected only when applicable, including DMA availability, threshold and buffer suitability in the write path (lines 1387–1396). The controller still generates protocol signals.

.. START:code:0:8:3

.. code-block:: c

   static u32 i2c_imx_func(struct i2c_adapter *adapter)
   {
       return I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL
           | I2C_FUNC_SMBUS_READ_BLOCK_DATA;
   }
   
   static const struct i2c_algorithm i2c_imx_algo = {
       .master_xfer = i2c_imx_xfer,
       .master_xfer_atomic = i2c_imx_xfer_atomic,
       .functionality = i2c_imx_func,
       .reg_slave  = i2c_imx_reg_slave,
       .unreg_slave    = i2c_imx_unreg_slave,
   };
   Source: Pollux | drivers/i2c/busses/i2c-imx.c, lines 1664–1676.

.. END:code:0:8:3

The driver advertises plain I²C and emulated SMBus operations, not I2C_FUNC_10BIT_ADDR. Do not infer that every protocol feature is supported merely because it exists in the I²C specification.

.. START:section:0:9
PHYTEC NXP examples: Segin and Pollux
=====================================

.. END:section:0:9

Segin: i.MX6UL I2C1
-------------------

.. START:code:0:9:1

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
   Source: DOC07 / Segin | arch/arm/boot/dts/imx6ul.dtsi, lines 929–937.

.. END:code:0:9:1

.. START:code:0:9:2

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
   Source: DOC07 / Segin | arch/arm/boot/dts/imx6ul-phytec-phycore-som.dtsi, lines 96–110.

.. END:code:0:9:2

The SoC node is disabled by default. The PHYTEC SoM enables it at 100 kHz and describes an EEPROM at 0x52 and GPIO recovery pins. The supplied 5.10.76 driver matches the fallback fsl,imx21-i2c (i2c-imx.c:251). Its driver probe is at line 1145 and adapter registration at 1248. The Linux bus number must be verified on the target.

Pollux: i.MX8MP I2C1
--------------------

.. START:code:0:9:5

.. code-block:: console

               i2c1: i2c@30a20000 {
                   compatible = "fsl,imx8mp-i2c", "fsl,imx21-i2c";
                   #address-cells = <1>;
                   #size-cells = <0>;
                   reg = <0x30a20000 0x10000>;
                   interrupts = <GIC_SPI 35 IRQ_TYPE_LEVEL_HIGH>;
                   clocks = <&clk IMX8MP_CLK_I2C1_ROOT>;
                   status = "disabled";
               };
   Source: DOC07 / Pollux | arch/arm64/boot/dts/freescale/imx8mp.dtsi, lines 1159–1167.

.. END:code:0:9:5

.. START:code:0:9:6

.. code-block:: console

   &i2c1 {
       clock-frequency = <400000>;
       pinctrl-names = "default", "gpio";
       pinctrl-0 = <&pinctrl_i2c1>;
       pinctrl-1 = <&pinctrl_i2c1_gpio>;
       scl-gpios = <&gpio5 14 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
       sda-gpios = <&gpio5 15 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>;
       status = "okay";
   
       pmic: pmic@25 {
           compatible = "nxp,pca9450c";
           reg = <0x25>;
   Source: DOC07 / Pollux | arch/arm64/boot/dts/freescale/imx8mp-phycore-som.dtsi, lines 113–124.

.. END:code:0:9:6

The newer driver directly matches fsl,imx8mp-i2c (line 366), and uses the I2C1 root clock. The SoM requests 400 kHz, adds GPIO recovery states and describes the PCA9450C PMIC at 0x25. These are configured values, not measurements.

.. START:warning:0:9:8

.. warning::

   |  Both are critical onboard buses. Do not scan, force access or change speed on them as a beginner exercise. Use only approved noncritical hardware for live transfer tests.

.. END:warning:0:9:8

.. START:section:0:10
TI OMAP: register map and timing
================================

.. END:section:0:10

.. START:main_content:0:10
Wega and Lyra use the OMAP controller driver. The driver supports multiple IP revisions and chooses a register map after reading the revision scheme. Both DTs use ti,omap4-i2c compatibility (Lyra through fallback). The IP v2 table below gives byte offsets; the corresponding match data does not set a register shift.

.. END:main_content:0:10

.. START:table:0:10:0

.. csv-table:: Table 7. TI OMAP I²C IP v2 register offsets and functions
   :header: "Register", "IP v2 offset", "Purpose"
   :align: center
   :class: align-center

   "STAT", "0x28", "Interrupt/status events, NACK, arbitration and FIFO events"
   "BUF", "0x94", "FIFO thresholds / clear"
   "CNT", "0x98", "Message byte count"
   "DATA", "0x9C", "Transmit or receive data"
   "CON", "0xA4", "Module enable, controller mode, TX/RX, START/STOP"
   "SA", "0xAC", "Remote target address, unshifted"
   "PSC", "0xB0", "Functional clock prescaler"
   "SCLL / SCLH", "0xB4 / 0xB8", "Low and high timing counts"
   "BUFSTAT", "0xC0", "FIFO status and depth encoding"

.. END:table:0:10:0

Source: Lyra drivers/i2c/busses/i2c-omap.c:237–275, 1244–1252, 1420–1435. Wega and Lyra supplied driver files have the same relevant map.

Prescaler and SCL timing
------------------------

omap_i2c_init() obtains fck and computes a prescaler plus high/low counters. For the normal Fast-mode branch it selects an internal clock target of 9600 kHz, computes psc = fclk_rate / internal_clk - 1, and sets SCL low/high values using hardware-specific offsets. Do not reuse i.MX IFDR values for TI.

.. START:code:0:10:3

.. code-block:: c

   
               /* Fast mode */
               scl = internal_clk / omap->speed;
               fsscll = scl - (scl / 3) - 7;
               fssclh = (scl / 3) - 5;
           } else {
               /* Standard mode */
               fsscll = internal_clk / (omap->speed * 2) - 7;
               fssclh = internal_clk / (omap->speed * 2) - 5;
           }
   Source: Lyra | drivers/i2c/busses/i2c-omap.c, lines 442–451.

.. END:code:0:10:3

For illustration, if fck is 48 MHz and requested speed is 400 kHz, the normal branch yields psc=4, scl=24, low count=9 and high count=3. The controller adds its hardware timing offsets. This arithmetic is derived from the source and is not a Wega/Lyra measured clock rate.

.. START:section:0:11
TI OMAP: message execution and FIFO service
===========================================

.. END:section:0:11

.. START:main_content:0:11
Unlike the i.MX byte-address write into I2DR, OMAP programs SA with the unshifted target address, CNT with the byte count and CON with the transaction flags. The hardware performs address transmission and generates SCL. The driver services FIFO events and waits for completion.

.. END:main_content:0:11

.. START:code:0:11:0

.. code-block:: c

   
       omap->receiver = !!(msg->flags & I2C_M_RD);
       omap_i2c_resize_fifo(omap, msg->len, omap->receiver);
   
       omap_i2c_write_reg(omap, OMAP_I2C_SA_REG, msg->addr);
   
       /* REVISIT: Could the STB bit of I2C_CON be used with probing? */
       omap->buf = msg->buf;
       omap->buf_len = msg->len;
   
       /* make sure writes to omap->buf_len are ordered */
       barrier();
   
       omap_i2c_write_reg(omap, OMAP_I2C_CNT_REG, omap->buf_len);
   
       /* Clear the FIFO Buffers */
       w = omap_i2c_read_reg(omap, OMAP_I2C_BUF_REG);
       w |= OMAP_I2C_BUF_RXFIF_CLR | OMAP_I2C_BUF_TXFIF_CLR;
       omap_i2c_write_reg(omap, OMAP_I2C_BUF_REG, w);
   
   Source: Lyra | drivers/i2c/busses/i2c-omap.c, lines 669–688.

.. END:code:0:11:0

.. START:code:0:11:1

.. code-block:: c

       w = OMAP_I2C_CON_EN | OMAP_I2C_CON_MST | OMAP_I2C_CON_STT;
   
       /* High speed configuration */
       if (omap->speed > 400)
           w |= OMAP_I2C_CON_OPMODE_HS;
   
       if (msg->flags & I2C_M_STOP)
           stop = 1;
       if (msg->flags & I2C_M_TEN)
           w |= OMAP_I2C_CON_XA;
       if (!(msg->flags & I2C_M_RD))
           w |= OMAP_I2C_CON_TRX;
   
       if (!omap->b_hw && stop)
           w |= OMAP_I2C_CON_STP;
       /*
        * NOTE: STAT_BB bit could became 1 here if another master occupy
        * the bus. IP successfully complete transfer when the bus will be
        * free again (BB reset to 0).
        */
       omap_i2c_write_reg(omap, OMAP_I2C_CON_REG, w);
   Source: Lyra | drivers/i2c/busses/i2c-omap.c, lines 693–713.

.. END:code:0:11:1

MST and STT request controller mode and START; TRX selects transmission; STP requests STOP for the last message (with hardware-specific handling). omap_i2c_xfer_common() loops over messages (line 815), and passes the last-message indication. The normal adapter callback is omap_i2c_xfer_irq; atomic mode uses omap_i2c_xfer_polling (1215–1217).

How FIFO depth is discovered
----------------------------

At probe, BUFSTAT bits 15:14 encode depth. The driver computes 8 << s and then stores half the total as a notification threshold (lines 1446–1459). Thus the field named fifo_size is not the full hardware FIFO depth after this step. Do not claim a particular detected depth without a runtime register or hardware manual. The threaded IRQ handler calls omap_i2c_xfer_data() to service events and signal completion (1202–1207).

.. START:section:0:12
PHYTEC TI examples: Wega and Lyra
=================================

.. END:section:0:12

Wega: AM335x I2C0
-----------------

.. START:code:0:12:1

.. code-block:: console

               ti,syss-mask = <1>;
               /* Domains (P, C): wkup_pwrdm, l4_wkup_clkdm */
               clocks = <&l4_wkup_clkctrl AM3_L4_WKUP_I2C1_CLKCTRL 0>;
               clock-names = "fck";
               #address-cells = <1>;
               #size-cells = <1>;
               ranges = <0x0 0xb000 0x1000>;
   
               i2c0: i2c@0 {
                   compatible = "ti,omap4-i2c";
                   #address-cells = <1>;
                   #size-cells = <0>;
                   reg = <0x0 0x1000>;
                   interrupts = <70>;
                   status = "disabled";
               };
   Source: DOC07 / Wega | arch/arm/boot/dts/am33xx-l4.dtsi, lines 227–242.

.. END:code:0:12:1

.. START:code:0:12:2

.. code-block:: console

   &i2c0 {
       pinctrl-names = "default";
       pinctrl-0 = <&i2c0_pins>;
       clock-frequency = <400000>;
       status = "okay";
   
       tps: pmic@2d {
           reg = <0x2d>;
       };
   Source: DOC07 / Wega | arch/arm/boot/dts/am335x-phycore-som.dtsi, lines 136–144.

.. END:code:0:12:2

The child reg starts at zero relative to target-module@b000; the parent and L4 ranges translate it to 0x44E0B000 (comment at line 213). Its functional clock comes from the TI SYSC parent; IRQ 70 is declared. The SoM enables I2C0 at 400 kHz with a TPS65910 PMIC at 0x2D. Carrier DTSI also adds an audio codec at 0x18. Driver match: ti,omap4-i2c.

Lyra: AM625 MAIN_I2C0
---------------------

.. START:code:0:12:5

.. code-block:: console

       main_i2c0: i2c@20000000 {
           compatible = "ti,am64-i2c", "ti,omap4-i2c";
           reg = <0x00 0x20000000 0x00 0x100>;
           interrupts = <GIC_SPI 161 IRQ_TYPE_LEVEL_HIGH>;
           #address-cells = <1>;
           #size-cells = <0>;
           power-domains = <&k3_pds 102 TI_SCI_PD_EXCLUSIVE>;
           clocks = <&k3_clks 102 2>;
           clock-names = "fck";
           status = "disabled";
       };
   Source: DOC07 / Lyra | arch/arm64/boot/dts/ti/k3-am62-main.dtsi, lines 414–424.

.. END:code:0:12:5

.. START:code:0:12:6

.. code-block:: console

   &main_i2c0 {
       pinctrl-names = "default";
       pinctrl-0 = <&main_i2c0_pins_default>;
       clock-frequency = <400000>;
       status = "okay";
   
       pmic@30 {
           compatible = "ti,tps65219";
           reg = <0x30>;
   Source: DOC07 / Lyra | arch/arm64/boot/dts/ti/k3-am62-phycore-som.dtsi, lines 251–259.

.. END:code:0:12:6

Lyra uses TI SCI device 102, clock 2 (fck), and an exclusive power domain. The SoM enables 400 kHz and TPS65219 at 0x30. The supplied driver matches ti,omap4-i2c fallback; its probe starts at line 1354 and registers the adapter at 1500. Both TI examples use the same core controller driver but different platform resource management.

.. START:section:0:13
Worked example: Segin EEPROM read, end to end
=============================================

.. END:section:0:13

.. START:main_content:0:13
The Segin SoM describes a 24C32 EEPROM at 0x52 on I2C1. The AT24 driver maps the compatible string to 4096 bytes of storage and AT24_FLAG_ADDR16. This means the memory offset takes two bytes, independent of the 7-bit bus address. Source: Segin drivers/misc/eeprom/at24.c:190,249,675–678,741.

.. END:main_content:0:13

Read one byte at memory offset 0x0010
-------------------------------------

Conceptual transaction: START → 0xA4 → ACK → 0x00 → ACK → 0x10 → ACK → repeated START → 0xA5 → ACK → data byte → NACK → STOP. The value of the byte is unknown until read. This example illustrates the hardware sequence, not a command to access board identity storage.

.. START:code:0:13:1

.. code-block:: c

       struct i2c_msg xfer[2];
       int ret;
   
       xfer[0].addr = i2c->addr;
       xfer[0].flags = 0;
       xfer[0].len = reg_size;
       xfer[0].buf = (void *)reg;
   
       xfer[1].addr = i2c->addr;
       xfer[1].flags = I2C_M_RD;
       xfer[1].len = val_size;
       xfer[1].buf = val;
   
       ret = i2c_transfer(i2c->adapter, xfer, 2);
       if (ret == 2)
           return 0;
       else if (ret < 0)
           return ret;
       else
           return -EIO;
   Source: Segin | drivers/base/regmap/regmap-i2c.c, lines 178–197.

.. END:code:0:13:1

The first message writes the encoded memory offset and the second reads the requested data. The messages are submitted together so the controller can issue a repeated START. The Regmap function requires both messages to succeed and converts a short transfer to -EIO.

Trace the actual software call chain
------------------------------------

.. START:table:0:13:4

.. csv-table:: Table 8. EEPROM read software call chain
   :header: "Layer", "Source path and function"
   :align: center
   :class: align-center

   "NVMEM / AT24", "drivers/misc/eeprom/at24.c:420,348,741: at24_read → at24_regmap_read → regmap_bulk_read"
   "Regmap I²C", "drivers/base/regmap/regmap-i2c.c:172–198: regmap_i2c_read → i2c_transfer"
   "I²C core", "drivers/i2c/i2c-core-base.c: bus locking and adapter algorithm dispatch"
   "i.MX controller", "drivers/i2c/busses/i2c-imx.c:1033,949,806,840: xfer → common → write/read"
   "Wire", "I2DR, I2CR and I2SR coordinate address, data and ACK/STOP."

.. END:table:0:13:4

.. START:warning:0:13:5

.. warning::

   |  The AT24 read path may choose an appropriate Regmap bus implementation according to adapter capabilities. For the full-I²C example shown here, the combined two-message path is applicable. Do not bypass the bound AT24 driver or write to a board identification EEPROM.

.. END:warning:0:13:5

.. START:section:0:14
Kernel configuration, build and source inspection
=================================================

.. END:section:0:14

.. START:main_content:0:14
Enable the core, the correct SoC controller driver, and optionally the userspace character interface. A client driver is a separate Kconfig selection. If a PMIC is needed during early boot, preserve the BSP’s working built-in/module strategy and dependencies.

.. END:main_content:0:14

.. START:table:0:14:0

.. csv-table:: Table 9. I²C kernel configuration options and verified values
   :header: "Option", "Purpose", "Pollux", "Lyra"
   :align: center
   :class: align-center

   "CONFIG_I2C", "I²C core", "y", "y"
   "CONFIG_I2C_IMX", "NXP controller", "y", "Not required"
   "CONFIG_I2C_OMAP", "TI controller", "Not required", "y"
   "CONFIG_I2C_CHARDEV", "/dev/i2c-N", "y", "y"
   "CONFIG_EEPROM_AT24", "AT24 EEPROM client", "m", "m"

.. END:table:0:14:0

Source: supplied DOC13 .config files. Segin and Wega .config were not supplied. Not required is a platform recommendation, not a reported config value.

drivers/i2c/Makefile:14 maps CONFIG_I2C_CHARDEV to i2c-dev.o. drivers/i2c/busses/Makefile:74 and :92 map CONFIG_I2C_IMX and CONFIG_I2C_OMAP to their object files in Pollux. Kconfig declarations are in drivers/i2c/Kconfig:51 and drivers/i2c/busses/Kconfig:715,904.

.. START:code:0:14:3

.. code-block:: bash

   # Host: enter the matching kernel tree, then inspect
   $ grep -nE "config I2C_(IMX|OMAP|CHARDEV)" \
       drivers/i2c/{Kconfig,busses/Kconfig}
   $ grep -E "^CONFIG_(I2C|EEPROM_AT24)" .config
   # Use the configured BSP environment and saved configuration.
   # ARM for Segin/Wega; ARM64 for Pollux/Lyra.
   $ make ARCH=arm64 menuconfig  # example for Pollux or Lyra
   # In menuconfig use / to search I2C_IMX or I2C_OMAP.
   $ make ARCH=arm64 olddefconfig
   # Build via the BSP recipe or configured cross-toolchain.
   # Yocto build environment example:
   $ bitbake virtual/kernel

.. END:code:0:14:3

Use the matching PHYTEC release, cross compiler, build directory and configuration fragments. y builds into the kernel; m builds a loadable module; n excludes the option. Do not regenerate a production .config without backup. For Yocto, preserve configuration changes in the layer/recipe, not just the temporary build directory. Deploy the matching image/modules/DTB as a set and keep a recovery image.

.. START:section:0:15
Runtime verification, troubleshooting and references
====================================================

.. END:section:0:15

.. START:code:0:15:0

.. code-block:: bash

   # Target PHYTEC Linux, read-only inspection
   $ uname -r
   $ tr -d "\0" </proc/device-tree/model; echo
   $ ls -l /sys/class/i2c-adapter/ /dev/i2c-* 2>/dev/null
   $ for a in /sys/class/i2c-adapter/i2c-*; do
       [ -e "$a" ] || continue
       echo "$a"; cat "$a/name"; readlink -f "$a/device"
   done
   $ dmesg | grep -Ei "i2c|omap.*i2c|imx.*i2c|defer"
   # If installed: list adapters and query functionality (no scan)
   $ i2cdetect -l
   # Replace N with the verified adapter number: i2cdetect -F N

.. END:code:0:15:0

If the adapter appears but /dev/i2c-N is absent, inspect CONFIG_I2C_CHARDEV and module loading. Check the live DT, driver symlink, kernel logs and clock/power dependencies if no adapter registers. Adapter numbering can vary, especially with muxes. Do not assume that a controller label I2C1 always becomes /dev/i2c-1.

.. START:table:0:15:2

.. csv-table:: Table 10. I²C controller troubleshooting checks
   :header: "Symptom", "Next check"
   :align: center
   :class: align-center

   "-EPROBE_DEFER", "Clock, regulator, GPIO or power-domain provider not ready."
   "NACK / -ENXIO or -EREMOTEIO", "Address, target supply, wiring or busy state; errno depends on driver."
   "-ETIMEDOUT", "Stuck bus, interrupt, timing or power; inspect before recovery."
   "-EAGAIN", "Arbitration loss or retryable contention; check driver logs."
   "Adapter exists, no client", "DT child status, compatible string and client Kconfig."

.. END:table:0:15:2

Source references and next steps
--------------------------------

| DOC13_I2C_References.zip: four kernel trees, drivers/i2c/busses/i2c-imx.c, i2c-omap.c, i2c-core-base.c, i2c-dev.c, include/linux/i2c.h, bindings and Kconfig.
| DOC07_Clock_References.zip: PHYTEC SoC/SoM/carrier device trees.
| DOC09/DOC11 archives: regulator and pinctrl dependencies.
| `NXP I²C-bus specification UM10204 <https://www.nxp.com/docs/en/user-guide/UM10204.pdf>`_ (protocol background).

.. START:note:0:15:4

.. note::

   |  No physical transfers, bus speeds, FIFO depths or build results were measured. Documents 14–15 cover client integration and safe testing. Verify the matching SoC TRM before interpreting registers beyond the supplied driver definitions.

.. END:note:0:15:4
