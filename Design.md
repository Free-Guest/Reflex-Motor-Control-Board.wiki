# Schematic capture, focus on each section of the board and explain why something was done, formulas, justification, verification/simulation.

# RF_WiFi
I started with connecting power. The ESP8285 takes 3.3V for all of it's supply pins. Looking at the pinout excel sheet, VDDA, VDD3P3, VDDD, and VDDPST were all routed to ESP_3V3. Since the ADC on this chip was not going to be used, VDDA was connected directly to digital power. Decade decoupling using 10uF, 1uF, and 0.1uF capacitors were used to filter out power supply noise and will be placed close to the power pins during layout. 

Since the ESP8285 only has 1MB of flash, 4 MB of external flash was added to the design as recommended by the datasheet in order to add additional space for larger programs. The flash IC uses the ESP8285 SDIO port in SPI mode. A 200 ohm series resistor was added to the SPI clock to reduce the drive current and eliminate external interruptions.

UART0 is used for flashing the device. An auto reset circuit developed by NODEMCU was used as inspiration https://github.com/nodemcu/nodemcu-devkit-v1.0/blob/master/NODEMCU_DEVKIT_V1.0.PDF. This circuit uses two N-Type BJTs each connected to EXT_RSTB and GPIO0. The 12K ohm resistors are used limit the base current. Using a FTDI usb to uart convertor, we can manipulate the (CTS) and ready to send (RTS) signals in software to flash the device. 




