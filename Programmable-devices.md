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

### Embedded devices architectures: 
- Hardware organization (pinout - architectural diagrams).
- Event triggered architecture.
- Time triggered architecture.
- Polling architecture.
- Programmable logic.
- Mapping the device architectures to software design patterns.

### Tools used:
- Compilers and linkers.
- Debuggers.
- ISP Programmers (In-Serial Programmers).

### Where to study more about the differences to decide your work ? 
| General | Specific Architectures | 
|---------|------------------------|
| ![image](https://user-images.githubusercontent.com/60224159/195674766-3cb08c34-c51d-400e-98b7-a5c65964e540.png) | ![image](https://user-images.githubusercontent.com/60224159/195673331-103d4f5d-2d06-4fb8-9edb-886fb4dcbeb0.png) | 
|  | ![image](https://user-images.githubusercontent.com/60224159/195674373-88a241c6-4b7b-4e3b-a8ad-53d8ebc095e9.png) |
|  | ![image](https://user-images.githubusercontent.com/60224159/195676409-a585b107-6c63-475b-aee5-0ede2840b181.png) |


