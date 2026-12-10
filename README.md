# PicoIO

A low-voltage peripheral interface board, featuring:

- 8x Direction Controlled IO's, arranged in 2 groups of 4
  - Driven using 2x SN74AXC4T774
  - 0.65V to 3.6V logic level
- 2x Bidirectional IO's
  - Driven using 1x LSF0102
  - 0.95V to 2.5V logic level
- 8x 3.3V GPIO
  - 4 can be used as ADC inputs
- Powerful RP2350A MCU
  - Simple programming with a driverless USB DFU mode
  - Wide range of programming options including Arduino and Micropython
  - Flexible peripherals including:
    - 2x UART
    - 2x SPI
    - 2x I2C
    - 12x PIO (Programmable IO) - useful for bitbanging custom protocols


![PicoIO Diagram](<PicoIO Labelled.png>)

![Back PCB Render](<PicoIO Back.png>)

> 🌐 [Schematic](PicoIO.pdf)

> 🌐 [Interactive BOM](bom/ibom.html)
