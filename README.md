# Yassine Chouk

**Embedded hardware & firmware engineering student at INSAT (Tunis)**

I design the hardware and write the firmware that runs on it: power stages, control loops, bootloaders and real-time code. I care about measured behavior, not just working demos.

[Portfolio](https://yassinechouk.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/yassine-chouk-8ba806312/) · [Email](mailto:yassine.chouk@insat.ucar.tn)

---

## Focus

- **Hardware design:** analog and power electronics, schematic capture and PCB layout in KiCad, validation in LTspice
- **Firmware:** bare-metal drivers, RTOS timing analysis, motor control, bootloaders
- **In progress:** closed-loop motor control on TI C2000, a three-phase gate-driver and inverter board, a CAN bus analyzer

## Stack

| | |
|---|---|
| **Languages** | C, C++, Python |
| **MCUs / DSPs** | STM32, TI C2000 (TMS320F28379D), ESP32-S3 |
| **Firmware** | Bare-metal C, FreeRTOS, DMA, interrupts, timers/PWM, ADC |
| **Hardware** | KiCad (schematic, PCB layout), LTspice, KiBot, power electronics, analog control loops |
| **Interfaces** | UART, SPI, I²C, CAN |
| **Lab & workflow** | Oscilloscope, logic analyzer, Linux, Git |

---

## Featured projects

### [Analog buck converter for Raspberry Pi 5](https://github.com/yassinechouk/buck-pi5)
100 kHz, 5.17 V / 5 A buck from a 2S–6S LiPo (7–26 V), built from analog circuitry only (no MCU, no controller IC): type III compensation, latched OVP, SCR crowbar, latched current limit, reverse-polarity protection.
- **Hardware:** KiCad 10, 8 hierarchical sheets (ERC clean), 4-layer 100 × 60 mm PCB (DRC clean), 93-part BOM with real part numbers, Gerbers ready
- **Validation:** LTspice design model, then an ngspice run of the KiCad netlist with real-part models: 7–12 mV p-p ripple and 91.6–94.7 % efficiency at 5 A, output held ≤ 6.1 V even with the MOSFET shorted
- **Status:** designed and simulated, not built yet

### [STM32 dual-slot OTA bootloader](https://github.com/yassinechouk/BOOTLOADER_OTA)
Bare-metal bootloader for the STM32L476RG with two firmware slots, image verification, watchdog-backed automatic rollback and Wi-Fi updates.

### [FreeRTOS Inspector](https://github.com/yassinechouk/Freertos-inspector)
Live timing inspector that measures task response times and checks deadlines on real hardware, with a web dashboard.

### [TI C2000 V/f motor control](https://github.com/yassinechouk/c2000-vf-motor-control)
Open-loop V/f control of a three-phase induction motor on a TMS320F28379D, with hardware-synchronized PWM for the inverter. Closed-loop version in progress.

---

*Designing reliable firmware. Designing the hardware it runs on. Measuring real behavior.*
