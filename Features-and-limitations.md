### Features

- Provide PIC16F84 register file map and SRAM configuration. Which includes 1024 words of flash (program) memory, 68 bytes of SRAM, and two 8 bit GPIO ports. 
- Dump options are available for SFR (Special Function Registers), Stack, PC, SRAM, and ports.
- Support for _Linux_, _Windows_, _Arduino Uno_, and _Arduino Mega 2560_ platforms. 
- HEX file to binary file conversion utility.
- C source code with minimum system dependencies.

### Limitations

- Not support for built-in peripherals such as timers, ADC/DAC, CCP, USART, etc. This simulator provides only PICmicro CPU and ALU functionalities only. 
- Not support for interrupts.
- Ignore `SLEEP`, `RETFIE`, and `CLRWDT` instructions.