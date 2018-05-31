### 'DE10-Nano basic functionality and documentation' milestone

#### HPS
* [ ] update U-Boot to v2018.05
* [ ] master U-Boot autoboot from SD-card
* [ ] use [barebox](https://www.barebox.org) instead of U-Boot, add instruction
* [ ] use Linux FPGA manager instead of U-Boot
* [ ] master USB Ethernet gadget (use g_ether, drivers/net/usb/cdc_ether.c)

#### Documentation
* [ ] fix all pending chapters in README;
* [ ] add picocom/microcom/screen /dev/tty* instruction
   * https://github.com/pengutronix/microcom

#### Bus Spider RISC-V SoC
* [ ] add one more UART interface

#### Bus Spider RISC-V SoC firmware
* [ ] add repeat command e.g. ```[ 0xd0 0x00 [ 0xd1 r:3 ]```
* [ ] add command history

#### JTAG master
* [ ] add simple JTAG master (openocd@HPS -> GPIO reg)
   * [openocd/src/jtag/drivers/bcm2835gpio.c](https://github.com/ntfreak/openocd/blob/master/src/jtag/drivers/bcm2835gpio.c)
   * [openocd/src/jtag/drivers/at91rm9200.c](https://github.com/ntfreak/openocd/blob/master/src/jtag/drivers/at91rm9200.c)
   * [openocd/src/jtag/drivers/imx_gpio.c](https://github.com/ntfreak/openocd/blob/master/src/jtag/drivers/imx_gpio.c)

#### Other
* [ ] add openocd instruction (use DE10-Nano USB JTAG gadget)