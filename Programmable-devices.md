## Programmable devices represent the core for operating the embedded projects

They can be categorized into MCUs (Microcontroller uints) and MPUs (Microprocessing uints) in general.

### Here is a short comparison of the major differences: 
| MCU | MPU |
|-------------|-----------|
| Simple reduced instruction set (RISC) | Extended instruction set | 
| Cheap | Expensive |
| All the components are on the same package | Components (ram and gpu) are separated around the cpu | 
| On-chip Flash memory and EEPROM | External flash ROM (SdCard, BIOS/UEFI CHIPs) |
| Doesn't support an OS bootloader | Supports an OS bootloader (the Arm-A genre) |
| Doesn't support GPU and monitor processing | Supports GPU and monitor processing |
| `Arduino Uno/Nano/Mega - ATMega32A/328p/16/128 - PIC` | `Arduino Due/Protenta - Arm Cortex M0/0+/3/3+/5/5+ - Raspberry Pi4b Arm-A - Beaglebone` |
| ![image](https://user-images.githubusercontent.com/60224159/195670685-5152a002-609a-4997-b85f-090e82aa7532.png) | ![image](https://user-images.githubusercontent.com/60224159/195670436-ed148675-95db-4383-848b-486a18a85d40.png) |
| [![image](https://user-images.githubusercontent.com/60224159/195950852-b74fb7a4-3e33-4d9b-86e7-4ad4954ff8e0.png)](https://store-usa.arduino.cc/products/arduino-uno-rev3) | [![image](https://user-images.githubusercontent.com/60224159/195950265-bd7df2a8-753f-4c9d-8dfb-5bc6be55417c.png)](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) |
| [![image](https://user-images.githubusercontent.com/60224159/195949184-e9eca22a-3f75-41a3-9bb1-084244eb0b71.png)](https://www.microchip.com/en-us/development-tool/EV09Z19A) | [![image](https://user-images.githubusercontent.com/60224159/195950189-8ecd7eb7-4727-4959-8e8c-429674878137.png)](https://beagleboard.org/ai-64) |
| [![image](https://user-images.githubusercontent.com/60224159/195949536-fb38cbc8-5751-4465-8ce6-d96c3730b670.png)](https://www.microchip.com/en-us/product/ATmega32) | [![image](https://user-images.githubusercontent.com/60224159/195950757-dda3f01b-15c3-444d-9a66-d02913ff47cc.png)](https://store.arduino.cc/products/portenta-h7) |
| ![image](https://user-images.githubusercontent.com/60224159/195950446-b70e2ce8-f8d3-44d9-ae68-9016eb5106e4.png) |

### Embedded devices architectures: 
- Hardware organization (pinout - architectural diagrams).
- Event triggered architecture.
- Time triggered architecture.
- Polling architecture.
- Programmable logic.
- Mapping the device architectures to software design patterns.

### Popular drivers and protocols: 
- GPIO (General purpose input/output).
- USART or RS232 interface (Universal Synchronous/Asynchronous Receiver Transmitter).
- SPI (Serial Peripheral interface).
- ADC Protocol (Analog-Digital Converters, uses SPI internally).
- I2C or TWI (Two wire serial interface).
- PWM (Pulse width modulation).
- ISP (In-serial programming interface, uses SPI).
- File Systems.
- Server sockets.

### Tools used:
- Compilers and linkers.
- Debuggers.
- ISP Programmers (In-Serial Programmers).
- IDEs (Integrated development environments), e.g: Arduino IDE, MPLab.X IDE, Eclipse and CLion...

### Where to study more about the differences to decide your work ? 
| General | Specific Architectures | 
|---------|------------------------|
| ![image](https://user-images.githubusercontent.com/60224159/195674766-3cb08c34-c51d-400e-98b7-a5c65964e540.png) | ![image](https://user-images.githubusercontent.com/60224159/195673331-103d4f5d-2d06-4fb8-9edb-886fb4dcbeb0.png) | 
|  | ![image](https://user-images.githubusercontent.com/60224159/195674373-88a241c6-4b7b-4e3b-a8ad-53d8ebc095e9.png) |
|  | ![image](https://user-images.githubusercontent.com/60224159/195676409-a585b107-6c63-475b-aee5-0ede2840b181.png) |

### Which one to choose ? 
According to your preferences and some other factors (for example what's the programming language you want to use, the type of projects you do and the expertise level you are currently in).


