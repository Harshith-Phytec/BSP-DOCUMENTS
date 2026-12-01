.. _uart-controller-driver-and-kernel-configuration:

================================================
UART Controller, Driver and Kernel Configuration
================================================

.. START:section:0:0
Learning objectives
===================

.. END:section:0:0

.. START:main_content:0:0
Explain frame timing and FIFOs; identify MMIO, IRQ and clock resources; understand how a platform driver probes and registers a UART; trace transmit and receive through Serial Core; select the correct Kconfig options; verify a built and running BSP without assuming a port number.

.. END:main_content:0:0

Guide map
---------

.. START:table:0:0:1

.. csv-table:: Table 2. UART controller learning topics
   :header: "Topic group", "Learning path"
   :align: center
   :class: align-center

   "Hardware", "UART protocol, SoC architecture, clocks and data movement"
   "Linux framework", "Linux TTY, Serial Core, matching and probe"
   "Board examples", "Actual controller examples on the four boards"
   "Build", "Kernel configuration and source/build workflow"
   "Verification", "Runtime inspection, troubleshooting and references"

.. END:table:0:0:1

.. START:note:0:0:2

.. note::

   |  Source-based guide, not a hardware test report. Pinmux and DT modifications are covered in Document 11; console setup and physical tests in Document 12.

.. END:note:0:0:2

.. START:section:0:1
UART communication fundamentals
===============================

.. END:section:0:1

.. START:main_content:0:1
A Universal Asynchronous Receiver/Transmitter (UART) converts bytes into timed serial bits and back. Asynchronous means that no separate clock wire accompanies the data; each end uses its own timing generator and synchronizes on the start bit. TX and RX can operate simultaneously when the link uses separate transmit and receive wires.

.. END:main_content:0:1

.. START:image:0:1:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Conceptual logic-level 8N1 frame for ASCII A (0x41); LSB first. Not an oscilloscope capture.

.. END:image:0:1:0

|

Frame format and timing
-----------------------

.. START:table:0:1:2

.. csv-table:: Table 3. UART frame elements and timing
   :header: "Element", "Meaning"
   :align: center
   :class: align-center

   "Idle / start", "Logic-level line normally high; falling edge starts a frame."
   "Data", "5–8 bits on typical controllers; 8-bit examples here."
   "Parity", "Optional error-detection bit; even or odd parity."
   "Stop", "One or more high bit periods according to configuration."
   "Baud", "Symbols per second; here one bit per symbol."

.. END:table:0:1:2

For 115200 baud, one bit lasts approximately 8.68 µs. An 8N1 frame uses 10 bits (one start, eight data, one stop); theoretical maximum is 11,520 bytes/s in one direction with no extra gaps or protocol overhead. A receiver with a mismatched baud rate may sample the wrong bit. Both ends must agree on framing and flow control.

.. START:warning:0:1:4

.. warning::

   |  UART is a controller/protocol, not a voltage standard. TTL/CMOS-level signals differ from RS-232 and RS-485; a carrier transceiver may invert or convert levels. Verify the hardware manual before connecting any cable.

.. END:warning:0:1:4

.. START:section:0:2
UART inside the SoC
===================

.. END:section:0:2

.. START:main_content:0:2
The UART is a memory-mapped peripheral on the SoC interconnect. CPU load/store operations access control, status and data registers. The peripheral clock drives the timing logic; an interrupt controller forwards UART events to the CPU. DMA, when present and enabled, transfers data between RAM and the peripheral without one CPU access per byte.

.. END:main_content:0:2

.. START:image:0:2:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. Conceptual internal UART blocks. The TX and RX paths are independent; RX data flows back toward RAM. Not a vendor block diagram.

.. END:image:0:2:0

|

How one byte moves through hardware
-----------------------------------

On TX, the CPU or DMA writes a byte to the data register; the FIFO queues it, and the shifter emits start, data, parity if configured, and stop bits using the baud clock. On RX, the receiver detects the start edge, samples data bits, checks framing and pushes the byte and status into its FIFO. An IRQ or DMA request signals that data needs attention.

Memory-mapped registers
-----------------------

The device tree reg resource specifies a physical address and region size. The driver maps that region to a kernel virtual I/O address (membase). Register offsets are relative to the base. For example, Pollux UART1 base 0x30860000 plus URTX0 offset 0x40 gives physical address 0x30860040. Linux uses I/O accessor functions instead of treating this as ordinary RAM.

.. START:note:0:2:3

.. note::

   |  Do not use devmem to modify live UART registers. The kernel driver owns the register state, and a change may break the active serial console.

.. END:note:0:2:3

.. START:section:0:3
Clocks, FIFO, interrupts and DMA
================================

.. END:section:0:3

Baud-rate generation
--------------------

The UART functional clock is not the baud rate. The controller divides or fractionally scales its clock to produce the bit timing and receiver sampling clock. The NXP i.MX driver calculates a rational ratio for UBIR/UBMR and a reference divider. The TI OMAP driver compares 13× and 16× oversampling modes and chooses the smaller baud error. A 48 MHz functional clock at 16× and integer divisor 26 yields about 115384.6 baud (0.16% above 115200). This is an illustrative calculation, not a measured Wega rate.

FIFO vs. software buffer
------------------------

The FIFO is hardware storage inside UART. The circular transmit buffer is in RAM and managed by Serial Core. A FIFO can become full while the software buffer still contains bytes. TX-empty does not necessarily mean the last stop bit has left the shift register; for half-duplex RS-485, the transmitter must remain enabled until actual transmission completes.

.. START:table:0:3:2

.. csv-table:: Table 4. UART data transfer mechanisms and trade-offs
   :header: "Mode", "How it works", "Trade-off"
   :align: center
   :class: align-center

   "Polling", "CPU reads status repeatedly.", "Simple but wastes CPU if busy-waiting."
   "Interrupt", "UART asserts IRQ at threshold or status change.", "CPU services batches; latency matters."
   "DMA", "DMA engine moves data to/from FIFO; completion or threshold events notify driver.", "Lower CPU overhead; requires channels and setup."

.. END:table:0:3:2

Actual Pollux example: imx_uart_dma_init() requests named rx and tx channels (imx.c:1360, 1387); its TX path prepares a scatter-gather descriptor (line 647), submits it and issues pending requests (667–668). Startup attempts DMA only for non-console ports (1480–1481). The source contains a programmed-I/O fallback; a DTS DMA request alone does not guarantee DMA operation.

Receive errors
--------------

.. START:table:0:3:5

.. csv-table:: Table 5. UART error conditions
   :header: "Error", "Meaning"
   :align: center
   :class: align-center

   "Overrun", "New byte arrives before hardware/driver can accept it."
   "Framing", "Expected stop bit is not detected."
   "Parity", "Received parity does not match configured rule."
   "Break", "Line stays low long enough to indicate a break condition."

.. END:table:0:3:5

Hardware RTS/CTS can throttle a peer when both sides implement it correctly. Software XON/XOFF uses reserved characters; it is a different mechanism. Power domain, reset release and clock availability are prerequisites for controller operation (Documents 07–09).

.. START:section:0:4
Linux TTY and Serial Core architecture
======================================

.. END:section:0:4

.. START:image:0:4:0

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. Linux serial stack. Receive data moves upward from the controller through the same layers.

.. END:image:0:4:0

|

TTY is the kernel subsystem that provides terminal devices, buffering and line disciplines. N_TTY can perform canonical line editing, echo and input/output processing. Serial Core supplies the common UART lifecycle and software transmit buffer; the controller driver implements hardware-specific operations. A serial device node is not a direct view of physical registers.

.. START:table:0:4:2

.. csv-table:: Table 6. Linux serial framework structures
   :header: "Structure", "Responsibility"
   :align: center
   :class: align-center

   "struct uart_driver", "Registers a family of UART ports and device name prefix."
   "struct uart_port", "One controller instance: MMIO, IRQ, UART clock, line index, FIFO, operations."
   "struct uart_ops", "Callbacks such as startup, shutdown, start_tx, set_termios."
   "struct uart_state", "Per-line serial core state; includes transmit buffer and TTY port."

.. END:table:0:4:2

Registration and startup are different
--------------------------------------

In Pollux serial_core.c:2786–2835, uart_register_driver() allocates per-port state and a TTY driver, sets the device name and operations, initializes each tty_port and calls tty_register_driver(). On opening a port, Serial Core calls the hardware startup callback (line 288). This is distinct from registering the platform driver or probing a device.

.. START:note:0:4:4

.. note::

   |  The exact structure members and registration internals can change between kernel versions. This guide uses the supplied trees; do not copy internal structures between releases.

.. END:note:0:4:4

.. START:section:0:5
Transmit and receive: source-level flow
=======================================

.. END:section:0:5

.. START:main_content:0:5
When a program writes to a serial device, TTY forwards the request through its line discipline. The Serial Core UART write callback copies bytes into the transmit ring and starts transmission. The controller-specific callback fills the hardware FIFO or starts DMA. The write return value reports accepted bytes, not necessarily completed wire transmission.

.. END:main_content:0:5

.. START:code:0:5:0

.. code-block:: c

       }
   
       while (port) {
           c = CIRC_SPACE_TO_END(circ->head, circ->tail, UART_XMIT_SIZE);
           if (count < c)
               c = count;
           if (c <= 0)
               break;
           memcpy(circ->buf + circ->head, buf, c);
           circ->head = (circ->head + c) & (UART_XMIT_SIZE - 1);
           buf += c;
           count -= c;
           ret += c;
       }
   
       __uart_start(state);
       uart_port_unlock(port, flags);
   Source: Pollux | drivers/tty/serial/serial_core.c, lines 603–619.

.. END:code:0:5:0

The circular head wraps around UART_XMIT_SIZE. __uart_start() triggers the hardware path; start_tx is a callback, not a new user-space interface.

.. START:code:0:5:2

.. code-block:: c

       while (!uart_circ_empty(xmit) &&
              !(imx_uart_readl(sport, imx_uart_uts_reg(sport)) & UTS_TXFULL)) {
           /* send xmit->buf[xmit->tail]
            * out the port here */
           imx_uart_writel(sport, xmit->buf[xmit->tail], URTX0);
           uart_xmit_advance(&sport->port, 1);
       }
   
       if (uart_circ_chars_pending(xmit) < WAKEUP_CHARS)
           uart_write_wakeup(&sport->port);
   Source: Pollux | drivers/tty/serial/imx.c, lines 560–569.

.. END:code:0:5:2

For interrupt-driven TX, the i.MX loop checks the hardware FIFO full flag before writing URTX0 and advances the software buffer. When space becomes available, uart_write_wakeup() notifies the upper layer.

RX data path
------------

The receive IRQ reads URXD0 while URXD_CHARRDY is set. It checks break, parity, framing and overrun flags, inserts data plus status into the TTY flip buffer, then pushes it toward the line discipline. A user-space read gets data when the line discipline and read settings permit it.

.. START:code:0:5:5

.. code-block:: c

   
           if (tty_insert_flip_char(port, rx, flg) == 0)
               sport->port.icount.buf_overrun++;
       }
   
       tty_flip_buffer_push(port);
   
       return IRQ_HANDLED;
   Source: Pollux | drivers/tty/serial/imx.c, lines 888–895.

.. END:code:0:5:5

.. START:note:0:5:6

.. note::

   |  Source navigation: tty_io.c:1107 (tty_write), n_tty.c:2353 (n_tty_write), serial_core.c:583 (uart_write), imx.c:839 (__imx_uart_rxint). All line numbers refer to the Pollux 6.6.23 export.

.. END:note:0:5:6

.. START:section:0:6
Platform device, matching and probe
===================================

.. END:section:0:6

.. START:main_content:0:6
A device-tree node describes the UART controller. Linux enumerates enabled nodes on the relevant bus as devices. A platform driver supplies a compatible match table; when an available node matches, the driver core invokes probe. Probe acquires resources and registers the port. Hardware startup may happen later when the port is opened; console initialization has additional paths.

.. END:main_content:0:6

.. START:image:0:6:0

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. Conceptual device-binding and registration sequence.

.. END:image:0:6:0

|

Why compatible lists matter
---------------------------

.. START:code:0:6:2

.. code-block:: c

   static const struct of_device_id imx_uart_dt_ids[] = {
       { .compatible = "fsl,imx6q-uart", .data = &imx_uart_devdata[IMX6Q_UART], },
       { .compatible = "fsl,imx53-uart", .data = &imx_uart_devdata[IMX53_UART], },
       { .compatible = "fsl,imx1-uart", .data = &imx_uart_devdata[IMX1_UART], },
       { .compatible = "fsl,imx21-uart", .data = &imx_uart_devdata[IMX21_UART], },
       { /* sentinel */ }
   };
   MODULE_DEVICE_TABLE(of, imx_uart_dt_ids);
   Source: Pollux | drivers/tty/serial/imx.c, lines 267–274.

.. END:code:0:6:2

Pollux DTS lists fsl,imx8mp-uart followed by fsl,imx6q-uart. The driver match table contains the fallback. Segin similarly uses fsl,imx6ul-uart followed by fsl,imx6q-uart. A fallback describes register-interface compatibility; it does not mean the two SoCs have identical pinmux or clocks.

.. START:note:0:6:4

.. note::

   |  Probe can return -EPROBE_DEFER when a provider is not ready. A compiled driver alone cannot guarantee an enabled device, correct pins, a working clock or successful probe.

.. END:note:0:6:4

.. START:section:0:7
NXP i.MX6UL – phyBOARD-Segin
============================

.. END:section:0:7

.. START:main_content:0:7
Segin kernel 5.10.76 uses the i.MX serial controller driver. UART1 is the first hardware UART in the SoC DTSI, while serial0 is its alias. The PHYTEC SoM-level include enables this controller; the Segin board inherits that configuration.

.. END:main_content:0:7

.. START:code:0:7:0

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
   Source: Segin | arch/arm/boot/dts/imx6ul.dtsi, lines 278–287.

.. END:code:0:7:0

.. START:code:0:7:1

.. code-block:: console

   &uart1 {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_uart1>;
       status = "okay";
   };
   Source: Segin | arch/arm/boot/dts/imx6ul-phytec-phycore-som.dtsi, lines 116–120.

.. END:code:0:7:1

.. START:table:0:7:2

.. csv-table:: Table 7. UART device tree hardware resources
   :header: "Resource", "Source-based interpretation"
   :align: center
   :class: align-center

   "reg", "0x02020000, region 0x4000."
   "interrupts", "GIC SPI specifier 26, level high; not necessarily Linux IRQ number 26."
   "clocks", "UART1_IPG for register interface; UART1_SERIAL for peripheral timing."
   "Alias", "serial0 = &uart1 (imx6ul.dtsi:35). Expected ttymxc0."
   "Driver", "imx.c; fallback fsl,imx6q-uart (line 286)."

.. END:table:0:7:2

Locate the real driver
----------------------

In Segin drivers/tty/serial/imx.c, start at imx_uart_probe() (line 2276). The driver records a FIFO size of 32 at line 2318 and obtains ipg and per clocks at lines 2329 and 2336. The reference source is present, but no .config was supplied; do not claim the running kernel is configured or the expected device node exists.

.. START:section:0:8
NXP i.MX8MP – phyBOARD-Pollux
=============================

.. END:section:0:8

.. START:code:0:8:0

.. code-block:: console

                   uart1: serial@30860000 {
                       compatible = "fsl,imx8mp-uart", "fsl,imx6q-uart";
                       reg = <0x30860000 0x10000>;
                       interrupts = <GIC_SPI 26 IRQ_TYPE_LEVEL_HIGH>;
                       clocks = <&clk IMX8MP_CLK_UART1_ROOT>,
                            <&clk IMX8MP_CLK_UART1_ROOT>;
                       clock-names = "ipg", "per";
                       dmas = <&sdma1 22 4 0>, <&sdma1 23 4 0>;
                       dma-names = "rx", "tx";
                       status = "disabled";
                   };
   Source: Pollux | arch/arm64/boot/dts/freescale/imx8mp.dtsi, lines 1061–1071.

.. END:code:0:8:0

.. START:code:0:8:1

.. code-block:: console

   &uart1 {
       pinctrl-names = "default";
       pinctrl-0 = <&pinctrl_uart1>;
       status = "okay";
   };
   Source: Pollux | arch/arm64/boot/dts/freescale/imx8mp-phyboard-pollux-rdk.dts, lines 374–378.

.. END:code:0:8:1

UART1 uses two clock consumer names mapped to the same UART1_ROOT clock in this DTSI, unlike Segin’s two distinct clock IDs. The SDMA entries describe RX/TX requests, not proof of active DMA. The board enables UART1; the SoC alias serial0 (imx8mp.dtsi:39) maps to expected ttymxc0.

Probe: register resources and clocks
------------------------------------

.. START:code:0:8:4

.. code-block:: c

       rtsirq = platform_get_irq_optional(pdev, 2);
   
       sport->port.dev = &pdev->dev;
       sport->port.mapbase = res->start;
       sport->port.membase = base;
       sport->port.type = PORT_IMX;
       sport->port.iotype = UPIO_MEM;
       sport->port.irq = rxirq;
       sport->port.fifosize = 32;
       sport->port.has_sysrq = IS_ENABLED(CONFIG_SERIAL_IMX_CONSOLE);
       sport->port.ops = &imx_uart_pops;
       sport->port.rs485_config = imx_uart_rs485_config;
   Source: Pollux | drivers/tty/serial/imx.c, lines 2302–2313.

.. END:code:0:8:4

.. START:code:0:8:5

.. code-block:: c

       sport->clk_per = devm_clk_get(&pdev->dev, "per");
       if (IS_ERR(sport->clk_per)) {
           ret = PTR_ERR(sport->clk_per);
           dev_err(&pdev->dev, "failed to get per clk: %d\n", ret);
           return ret;
       }
   
       sport->port.uartclk = clk_get_rate(sport->clk_per);
   
       /* For register access, we only need to enable the ipg clock. */
       ret = clk_prepare_enable(sport->clk_ipg);
       if (ret) {
   Source: Pollux | drivers/tty/serial/imx.c, lines 2331–2342.

.. END:code:0:8:5

mapbase stores the physical resource start; membase is the mapped address; uartclk comes from the per clock. Probe registers the port via uart_add_one_port() at line 2475. The source configuration also sets a 32-byte FIFO.

When the port starts
--------------------

In imx_uart_startup() at lines 1441–1497, the driver attempts a device reset when appropriate, enables per and ipg clocks, sets FIFO thresholds, tries DMA for non-console ports, resets FIFO/state machines, clears pending status and enables UART operation. This illustrates how earlier clock and reset framework topics become actual peripheral startup dependencies.

.. START:section:0:9
i.MX register-level driver operation
====================================

.. END:section:0:9

.. START:main_content:0:9
The controller driver defines its register offsets in imx.c. These values are offsets from the UART base and are not the SoC pin numbers.

.. END:main_content:0:9

.. START:table:0:9:0

.. csv-table:: Table 8. NXP i.MX UART register offsets and functions
   :header: "Register", "Offset", "Purpose"
   :align: center
   :class: align-center

   "URXD0", "0x00", "Receive data and status flags."
   "URTX0", "0x40", "Transmit data."
   "UCR1 / UCR2", "0x80 / 0x84", "Enable UART, IRQ/DMA, RX/TX, framing and soft reset."
   "UFCR", "0x90", "FIFO trigger and reference divider configuration."
   "USR1 / USR2", "0x94 / 0x98", "Status and interrupt conditions."
   "UBIR / UBMR", "0xA4 / 0xA8", "Fractional baud-rate modulation ratio."

.. END:table:0:9:0

Source: Pollux drivers/tty/serial/imx.c:40–52, 67–153. UCR1_UARTEN enables the UART; UCR2_TXEN and UCR2_RXEN separately enable transmit and receive. The driver uses its MMIO helper, which calls writel(val, membase + offset).

How termios becomes hardware timing
-----------------------------------

.. START:code:0:9:3

.. code-block:: c

       div = sport->port.uartclk / (baud * 16);
       if (div > 7)
           div = 7;
       if (!div)
           div = 1;
   
       rational_best_approximation(16 * div * baud, sport->port.uartclk,
           1 << 16, 1 << 16, &num, &denom);
   
       tdiv64 = sport->port.uartclk;
       tdiv64 *= num;
       do_div(tdiv64, denom * 16 * div);
       tty_termios_encode_baud_rate(termios,
                   (speed_t)tdiv64, (speed_t)tdiv64);
   
       num -= 1;
       denom -= 1;
   
       ufcr = imx_uart_readl(sport, UFCR);
       ufcr = (ufcr & (~UFCR_RFDIV)) | UFCR_RFDIV_REG(div);
       imx_uart_writel(sport, ufcr, UFCR);
   Source: Pollux | drivers/tty/serial/imx.c, lines 1773–1793.

.. END:code:0:9:3

The effective baud is uartclk × (UBIR+1) / [16 × divider × (UBMR+1)], following this driver’s arithmetic. The code approximates the ratio within register limits, reports the achieved baud, and writes UBIR and UBMR in order if changed (lines 1795–1809). set_termios() also configures word size, parity and stop bits. Do not write these registers from user space.

.. START:section:0:10
TI AM335x – phyBOARD-Wega
=========================

.. END:section:0:10

.. START:main_content:0:10
Wega kernel 5.15.82 describes UART0 as a child of a TI SYSC target-module. Its child reg address 0 is relative to the parent bus, not physical address zero. The parent ranges map the UART region; the target-module comment gives physical base 0x44E09000.

.. END:main_content:0:10

.. START:code:0:10:0

.. code-block:: console

           target-module@9000 {            /* 0x44e09000, ap 16 04.0 */
               compatible = "ti,sysc-omap2", "ti,sysc";
               reg = <0x9050 0x4>,
                     <0x9054 0x4>,
                     <0x9058 0x4>;
               reg-names = "rev", "sysc", "syss";
               ti,sysc-mask = <(SYSC_OMAP2_ENAWAKEUP |
                        SYSC_OMAP2_SOFTRESET |
                        SYSC_OMAP2_AUTOIDLE)>;
               ti,sysc-sidle = <SYSC_IDLE_FORCE>,
                       <SYSC_IDLE_NO>,
                       <SYSC_IDLE_SMART>,
                       <SYSC_IDLE_SMART_WKUP>;
               /* Domains (P, C): wkup_pwrdm, l4_wkup_clkdm */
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
                   dma-names = "tx", "rx";
               };
           };
   Source: Wega | arch/arm/boot/dts/am33xx-l4.dtsi, lines 182–211.

.. END:code:0:10:0

.. START:code:0:10:1

.. code-block:: console

   &uart0 {
       pinctrl-names = "default";
       pinctrl-0 = <&uart0_pins>;
       status = "okay";
   };
   Source: Wega | arch/arm/boot/dts/am335x-wega.dtsi, lines 197–201.

.. END:code:0:10:1

Parent clock fck refers to AM3_L4_WKUP_UART1_CLKCTRL (despite the child label uart0). The child supplies clock-frequency = 48000000, IRQ 72 and EDMA TX/RX requests. The 8250_omap driver matches ti,am3352-uart and ti,omap3-uart (lines 1276–1285), and reads clock-frequency at line 1368. serial0 = &uart0 in am33xx.dtsi:27; expected ttyS0 if using the 8250 driver.

Important distinction
---------------------

The export includes both 8250_omap.c and legacy omap-serial.c, and both Kconfig choices. With no actual Wega .config, the selected driver cannot be established. Use the running sysfs driver link and kernel configuration to verify; ttyO naming is possible with the legacy driver.

.. START:section:0:11
TI AM625 – phyBOARD-Lyra
========================

.. END:section:0:11

.. START:code:0:11:0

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
   Source: Lyra | arch/arm64/boot/dts/ti/k3-am62-main.dtsi, lines 344–352.

.. END:code:0:11:0

.. START:code:0:11:1

.. code-block:: console

   &main_uart0 {
       pinctrl-names = "default";
       pinctrl-0 = <&main_uart0_pins_default>;
       status = "okay";
   };
   Source: Lyra | arch/arm64/boot/dts/ti/k3-am625-phyboard-lyra-rdk.dts, lines 444–448.

.. END:code:0:11:1

MAIN_UART0 uses a TI SCI power-domain specifier for device 146 and a functional clock specifier with device 146, clock 0. The controller node has no DMA properties in this excerpt. The OMAP 8250 match table supports ti,am654-uart as fallback (8250_omap.c:1262–1270). The board explicitly assigns serial2 = &main_uart0 (DTS line 23), so the expected device is ttyS2, not ttyS0.

Driver probe and hardware access
--------------------------------

.. START:code:0:11:4

.. code-block:: c

       up.port.regshift = 2;
       up.port.fifosize = 64;
       up.tx_loadsz = 64;
       up.capabilities = UART_CAP_FIFO;
   Source: Lyra | drivers/tty/serial/8250/8250_omap.c, lines 1322–1325.

.. END:code:0:11:4

.. START:code:0:11:5

.. code-block:: c

       if (of_property_read_u32(np, "clock-frequency", &up.port.uartclk)) {
           struct clk *clk;
   
           clk = devm_clk_get(&pdev->dev, NULL);
           if (IS_ERR(clk)) {
               if (PTR_ERR(clk) == -EPROBE_DEFER)
                   return -EPROBE_DEFER;
           } else {
               up.port.uartclk = clk_get_rate(clk);
           }
       }
   Source: Lyra | drivers/tty/serial/8250/8250_omap.c, lines 1355–1365.

.. END:code:0:11:5

The TI driver configures register shift 2 (four-byte register spacing) and a 64-byte FIFO. It gets the functional clock rate when no clock-frequency is specified. It registers the port through serial8250_register_8250_port() at line 1446. The supplied .config enables SERIAL_8250_OMAP=y.

.. START:section:0:12
TI 8250 registers and driver flow
=================================

.. END:section:0:12

.. START:main_content:0:12
TI UARTs here use a 16550/8250-style programming interface with OMAP-specific extensions. Register numbers are not byte offsets: the OMAP driver uses regshift=2 and readl(membase + (reg << regshift)), so register index 5 corresponds to byte offset 0x14.

.. END:main_content:0:12

.. START:table:0:12:0

.. csv-table:: Table 9. TI OMAP UART register indices and functions
   :header: "Index", "Register", "Function"
   :align: center
   :class: align-center

   "0", "RX / TX / DLL", "Read receive, write transmit; divisor low when DLAB selects it."
   "1", "IER / DLM", "Interrupt enable or divisor high."
   "2", "IIR / FCR", "Interrupt identification (read) / FIFO control (write)."
   "3", "LCR", "Frame format and divisor-latch access."
   "4", "MCR", "Modem control."
   "5", "LSR", "Line status including RX-ready and TX status."

.. END:table:0:12:0

Source: Lyra include/uapi/linux/serial_reg.h:21–48, 99–160; 8250_omap.c:157, 1322. OMAP mode and enhanced feature registers add functions beyond the base register set.

.. START:code:0:12:2

.. code-block:: c

       div_13 = DIV_ROUND_CLOSEST(uartclk, 13 * baud);
       div_16 = DIV_ROUND_CLOSEST(uartclk, 16 * baud);
   
       if (!div_13)
           div_13 = 1;
       if (!div_16)
           div_16 = 1;
   
       abs_d13 = abs(baud - uartclk / 13 / div_13);
       abs_d16 = abs(baud - uartclk / 16 / div_16);
   
       if (abs_d13 >= abs_d16) {
           priv->mdr1 = UART_OMAP_MDR1_16X_MODE;
           priv->quot = div_16;
       } else {
           priv->mdr1 = UART_OMAP_MDR1_13X_MODE;
           priv->quot = div_13;
       }
   Source: Lyra | drivers/tty/serial/8250/8250_omap.c, lines 243–260.

.. END:code:0:12:2

The mode-selection calculation compares achieved baud error using 13× and 16× dividers. OMAP-specific set_termios and startup callbacks are assigned in probe, while shared 8250 code implements common operations. For RX/TX interrupt service, follow omap8250_irq() at line 607 to serial8250_handle_irq() in 8250_port.c:1927, then serial8250_rx_chars() at 1795 and serial8250_tx_chars() at 1812.

.. START:note:0:12:4

.. note::

   |  The same driver family does not imply identical clocks, power domains or pinmux. Wega uses SYSC; Lyra uses TI SCI-managed resources.

.. END:note:0:12:4

.. START:section:0:13
Kernel configuration and BSP build workflow
===========================================

.. END:section:0:13

.. START:table:0:13:0

.. csv-table:: Table 10. UART kernel configuration options
   :header: "Configuration", "Purpose"
   :align: center
   :class: align-center

   "CONFIG_TTY", "TTY subsystem."
   "CONFIG_SERIAL_CORE", "Common serial framework (selected by relevant drivers)."
   "CONFIG_SERIAL_IMX", "NXP i.MX controller; imx.o."
   "CONFIG_SERIAL_8250", "8250 serial core."
   "CONFIG_SERIAL_8250_OMAP", "TI OMAP/AM UART controller; 8250_omap.o."
   "CONFIG_SERIAL_8250_DMA", "8250 DMA support when dependencies permit."
   "CONFIG_SERIAL_IMX_CONSOLE / SERIAL_8250_CONSOLE", "Console support; configure built-in for early boot console."

.. END:table:0:13:0

Source: Pollux drivers/tty/serial/Kconfig:471–484 and Makefile:45–46; Lyra drivers/tty/serial/8250/Kconfig:85–89,124–130,412–420 and Makefile:34. The supplied Pollux .config has SERIAL_IMX=y, SERIAL_IMX_CONSOLE=y; Lyra has SERIAL_8250=y, SERIAL_8250_OMAP=y, SERIAL_8250_CONSOLE=y and 10 UART slots. Segin/Wega .config unavailable.

On the development host: inspect before changing
------------------------------------------------

.. START:code:0:13:3

.. code-block:: bash

   $ cd ~/HDD/doc-ref-kernel/linux-phytec-imx8mp_pollux
   $ grep -E "^CONFIG_(TTY|SERIAL_.*)=" .config
   $ grep -n "config SERIAL_IMX" drivers/tty/serial/Kconfig
   $ grep -n "CONFIG_SERIAL_IMX" drivers/tty/serial/Makefile

.. END:code:0:13:3

Use the matching BSP build environment (Yocto or configured cross-toolchain). For a standalone configured tree, set ARCH=arm for Segin/Wega or ARCH=arm64 for Pollux/Lyra, and set CROSS_COMPILE to the installed toolchain prefix. Back up .config, run make ARCH=<arch> menuconfig (replace <arch>), search / for SERIAL_IMX or SERIAL_8250_OMAP, save, then run olddefconfig and recheck dependencies. For Yocto, persist changes using the kernel recipe’s configuration fragments and build through the BSP workflow.

.. START:code:0:13:5

.. code-block:: bash

   # Example only: after sourcing the matching cross-toolchain environment
   # and restoring the correct Pollux BSP baseline .config:
   $ cp .config .config.before-uart
   $ make ARCH=arm64 menuconfig
   $ make ARCH=arm64 olddefconfig
   $ grep -E "^CONFIG_SERIAL_(IMX|CORE)" .config
   $ make ARCH=arm64 -j"$(nproc)" Image modules dtbs

.. END:code:0:13:5

For 32-bit ARM targets the analogous kernel image target is zImage. Use the BSP-specific installation/deployment procedure and keep the matching DTB and modules. The commands assume CROSS_COMPILE and any necessary build variables are already set.

.. START:warning:0:13:7

.. warning::

   |  y links into the kernel; m builds a module when supported; n disables it. Do not disable or unload the active console driver. Keep a bootable fallback; do not deploy a kernel from a different BSP release.

.. END:warning:0:13:7

.. START:section:0:14
Runtime verification and troubleshooting
========================================

.. END:section:0:14

.. START:main_content:0:14
Run these read-only checks on the target PHYTEC board, not the Ubuntu build host. Actual output depends on the active DTB, kernel configuration and driver binding. No fabricated output is shown.

.. END:main_content:0:14

.. START:code:0:14:0

.. code-block:: bash

   $ uname -r
   $ tr -d "\0" </proc/device-tree/model; echo
   $ ls -l /dev/ttymxc* /dev/ttyS* /dev/ttyO* 2>/dev/null
   $ cat /proc/cmdline
   $ dmesg | grep -Ei "uart|serial|ttymxc|ttyS|ttyO"
   # Replace ttyS2 with the actual identified device:
   $ readlink -f /sys/class/tty/ttyS2/device
   $ readlink -f /sys/class/tty/ttyS2/device/driver
   # If enabled in the running kernel:
   $ zcat /proc/config.gz | grep -E "CONFIG_SERIAL_(IMX|8250|8250_OMAP)"
   $ cat /proc/interrupts | grep -Ei "uart|serial|ttymxc|ttyS"

.. END:code:0:14:0

.. START:table:0:14:1

.. csv-table:: Table 11. UART driver troubleshooting checks
   :header: "Symptom", "Check first"
   :align: center
   :class: align-center

   "No expected device", "DT status and alias, correct driver config, probe error, active DTB."
   "Wrong tty number", "DT serial alias and actual driver (ttyS vs ttyO vs ttymxc)."
   "Probe deferred", "Clock, power-domain, DMA or other provider dependencies."
   "Corrupted characters", "Baud/format, clock rate, levels and ground; see Document 12."
   "RX overrun", "FIFO service latency, IRQ, flow control or DMA availability."

.. END:table:0:14:1

For clock/reset problems, use the read-only procedures in Documents 07–09. For pin routing and external transceivers, refer to Documents 04–06 and upcoming Document 11. A device node proves registration, not correct electrical communication.

References and scope
--------------------

Primary evidence: DOC10_UART_References.zip (UART/TTY, Kconfig, Makefiles, headers and local kernel documentation) and DOC07_Clock_References.zip (PHYTEC device trees). Refer to the exact board subdirectory and file/line numbers shown throughout. Local documentation: Documentation/driver-api/serial/driver.rst and Documentation/admin-guide/serial-console.rst where supplied; older trees may use Documentation/serial/driver. For full register semantics and timing use the corresponding NXP i.MX6UL/i.MX8MP or TI AM335x/AM62x Technical Reference Manual; those manuals were not supplied or independently validated for this guide.

.. START:note:0:14:4

.. note::

   |  The guide is source-verified only. Neither hardware testing nor kernel building/deployment was performed; Segin/Wega build configuration is unknown. The diagrams are conceptual illustrations, not hardware captures.

.. END:note:0:14:4
