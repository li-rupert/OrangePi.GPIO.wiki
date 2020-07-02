# The 26 Pins Assignment of Orange Pi 3

```
              VCC_IO ( 1) 3.3V1           5.0V1 ( 2) VCC_5V
 TWI0_SDA / PD26#122 ( 3) SDA             5.0V2 ( 4) VCC_5V
 TWI0_SCK / PD25#121 ( 5) SCL              GND3 ( 6) GND
     PWM0 / PD22#118 ( 7) S_PWM1           TXD0 ( 8) PL02#354 / S_UART_TX
                 GND ( 9) GND1             RXD0 (10) PL03#355 / S_UART_RX
 UART3_RX / PD24#120 (11) IO_0             IO_1 (12) PD18#114
 UART3_TX / PD23#119 (13) IO_2             GND4 (14) GND
            PL10#362 (15) IO_3             IO_4 (16) PD15#111
              VCC_IO (17) 3.3V2            IO_5 (18) PD16#112
SPI1_MOSI / PH05#229 (19) SPI_MOSI         GND5 (20) GND
SPI1_MISO / PH06#230 (21) SPI_MISO         IO_6 (22) PD21#117
 SPI1_CLK / PH04#228 (23) SPI_CLK       SPI_CE0 (24) PH03#227 / SPI1_CS
                 GND (25) GND2           S_PWM0 (26) PL08#360
```