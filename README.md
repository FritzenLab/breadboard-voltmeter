# Breadboard voltmeter

## Project description

Breadboard-connected voltmeter that can measure up to 22V (68k in series with 12k Ohm). It uses a resistor divider.

## Schematic diagram and assembly

![voltmeter-pcb.png](voltmeter-pcb.png)

CH32V003J4M6 pinout: [https://github.com/openwch/arduino_core_ch32/issues/157](https://github.com/openwch/arduino_core_ch32/issues/157 "smartCard-inline")

Component datasheet: [https://akizukidenshi.com/goodsaffix/CH32V003.pdf](https://akizukidenshi.com/goodsaffix/CH32V003.pdf "‌")

## Firmware

My code and PCB repo:  [https://github.com/FritzenLab/breadboard-voltmeter](https://github.com/FritzenLab/breadboard-voltmeter "smartCard-inline")

## Software

VScode with PlatformIO plugin installed.

## Building details

- Diode for reverse voltage protection
- 3.3V supply without regulator.
- Analog readings between 0-3.3V? to be safe. This can change depending on the resistors that are calculated.
- Capable of reading up to 22V (resistor divider for signal conditioning).

## Testing details

Connect the build to a breadboard with a potentiometer. Measure up to 22Vdc.

![20261004_221329.jpg](20261004_221329.jpg)

## References

[https://www.instagram.com/p/DDm53d0ulhL/?img_index=2&igsh=dmw0Z2ZuamNseHhh](https://www.instagram.com/p/DDm53d0ulhL/?img_index=2&igsh=dmw0Z2ZuamNseHhh "‌")

[https://curiousscientist.tech/blog/breadboard-voltmeter](https://curiousscientist.tech/blog/breadboard-voltmeter "smartCard-inline")

reference code: [https://github.com/CuriousScientist0/CH32_Microcontroller_Tutorials/tree/main/Part%207%20-%20Bit-banged%20OLED%20display](https://github.com/CuriousScientist0/CH32_Microcontroller_Tutorials/tree/main/Part%207%20-%20Bit-banged%20OLED%20display "smartCard-inline")

Or CH32V003J4M6: [https://github.com/rotura/CH32V003-SSD1306-OLED-Library](https://github.com/rotura/CH32V003-SSD1306-OLED-Library "smartCard-inline") [https://www.hackster.io/patrick-fitzgerald2/i2c-oled-demo-risc-v-ch32v003-mcu-c-c-program-embeetle-ide-d6e579](https://www.hackster.io/patrick-fitzgerald2/i2c-oled-demo-risc-v-ch32v003-mcu-c-c-program-embeetle-ide-d6e579 "smartCard-inline")  [https://pallavaggarwal.in/2023/10/08/ch32v003-oled-display-bit-banging/](https://pallavaggarwal.in/2023/10/08/ch32v003-oled-display-bit-banging/ "smartCard-inline")  [https://curiousscientist.tech/blog/ch32v003f4p6-i2c-bit-banging-oled-display](https://curiousscientist.tech/blog/ch32v003f4p6-i2c-bit-banging-oled-display "smartCard-inline") (works from 3.3V).

Programming it and using a display: [https://github.com/wagiminator/CH32V003-GameConsole](https://github.com/wagiminator/CH32V003-GameConsole "smartCard-inline") (this project powers it with s CR2032).

Details: This is the only section that will not show up on the final [readme.md](http://readme.md/ "‌") file. You can put the “garbage” (unstructured) stuff here.

Inspirations:

---

## License

This project is provided for educational and personal use.

If you use or adapt it, a reference is always appreciated 🙂

## Author

**Clóvis Fritzen**
[FritzenLab.net](https://fritzenlab.net)
