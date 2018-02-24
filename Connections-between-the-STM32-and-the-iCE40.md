

The BlackIce board has a pretty powerful STM32 microcontroller. By default, it's used to program the FPGA bitstream and then just sit idle, but
it can be used for any kind of application that needs a processor and some custom hardware.

So if we want to use it for that, we need to know which options are available to exchange data between the STM32 and the FPGA.

| Schematic Signal | STM32 Functional Pin | iCE40 User Name | Special Board Function        | Comments                                                                                          |
|------------------|----------------------|-----------------|-------------------------------|---------------------------------------------------------------------------------------------------|
| DIG16            | PD2                  | PMOD[51]        | Switch SW2.1                  | This pin can only be used as input, since the switch will force a hard GND when closed.           |
| DIG17            | PC10                 | PMOD[50]        | Switch SW2.2                  | This pin can only be used as input, since the switch will force a hard GND when closed.           |
| DIG18            | PC11                 | PMOD[49]        | Switch SW1.2                  | This pin can only be used as input, since the switch will force a hard GND when closed.           |
| DIG19            | PC12                 | PMOD[48]        | Switch SW1.1                  | This pin can only be used as input, since the switch will force a hard GND when closed.           |
| B1               | PC8                  | B1              | Button S3                     | This pin can only be used as input, since the button will force a hard GND when closed.           |
| B2               | PC9                  | B2              | Button S4                     | This pin can only be used as input, since the button will force a hard GND when closed.           |
| DBG1             | PC13-TAMPER-RTC      | DBG1            |                               |                                                                                                   |
| DONE             | PB7                  | DONE            |                               |                                                                                                   |
| RESET            | PB6                  | <CRESET_B>      | iCE40 global reset            | This pin is used by the STM32 to completely reset the iCE40. It cannot be used for anything else. |
| SS#              | PA15                 | PMOD[52]        | SPI FPGA bitstream download   | At bootup, configured as SPI slave by FPGA. After that, usable as GPIO between STM32 and FPGA.    |
| SCK              | PB3                  | PMOD[53]        | SPI FPGA bitstream download   | At bootup, configured as SPI slave by FPGA. After that, usable as GPIO between STM32 and FPGA.    |
| MISO             | PB4                  | PMOD[54]        | SPI FPGA bitstream download   | At bootup, configured as SPI slave by FPGA. After that, usable as GPIO between STM32 and FPGA.    |
| MOSI             | PB5                  | PMOD[55]        | SPI FPGA bitstream download   | At bootup, configured as SPI slave by FPGA. After that, usable as GPIO between STM32 and FPGA.    |
| QCS#             | PA2/QUADSPI\_BK1\_NCS  | <IOR_117>       | High-speed QUAD SPI interface | Usable as GPIO, or as QUADSPI slave.                                                              |
| QCK              | PA3/QUADSPI\_CLK      | <IOR_118>       | High-speed QUAD SPI interface | Usable as GPIO, or as QUADSPI slave.                                                              |
| QD0              | PB1/QUADSPI\_BK1\_IO0  | <IOR_119>       | High-speed QUAD SPI interface | Usable as GPIO, or as QUADSPI slave.                                                              |
| QD1              | PB0/QUADSPI\_BK1\_IO1  | <IOR_120>       | High-speed QUAD SPI interface | Usable as GPIO, or as QUADSPI slave.                                                              |
| QD2              | PA7/QUADSPI\_BK1\_IO2  | <IOR_115>       | High-speed QUAD SPI interface | Usable as GPIO, or as QUADSPI slave.                                                              |
| QD3              | PA6/QUADSPI\_BK1\_IO3  | <IOR_116>       | High-speed QUAD SPI interface | Usable as GPIO, or as QUADSPI slave.                                                              |


