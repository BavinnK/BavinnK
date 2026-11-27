# Bavin Kawa — Embedded Systems Engineer

Computer Engineering student focused on **bare-metal embedded systems** and hardware-software co-design. I build firmware from the ground up in C and assembly—writing register-level drivers, configuring clock trees and bus matrices, and debugging directly on silicon without HAL or framework bloat.

---

## Core Focus

- **Bare-Metal Firmware:** Register-level peripheral drivers in C and Assembly (ARM, AVR, PIC)
- **Memory & Bus Architecture:** DMA pipelines, zero-copy double buffering, cache coherency, linker scripts, and deterministic execution
- **Hardware & PCB Design:** Custom schematic capture and PCB layout in EasyEDA (RP2350A, USB-C, QSPI flash/PSRAM routing)
- **Real-Time & Industrial Control:** Latency/jitter benchmarking, RTOS/PREEMPT_RT Linux, and Siemens PLC integration
- **Hardware Bring-Up:** Manual pinout verification, SWD/JTAG debugging, oscilloscope and logic analyzer signal tracing

---

## Technical Stack

| Domain | Details |
| :--- | :--- |
| **Languages** | C (primary), C++, Assembly (ARM Cortex-M, AVR, PIC) |
| **MCUs & SoCs** | STM32H7 (Cortex-M7), STM32F4 (Cortex-M4), RP2350, ATmega328P, PIC16F887, Raspberry Pi 4 |
| **Peripherals & Buses** | UART, SPI, I2C, PWM, ADC, Timers, EXTI/NVIC, DMA/MDMA, DCMI (Camera), AXI/AHB/DTCM/ITCM |
| **Tools & EDA** | STM32CubeIDE, GCC Toolchain, MPLAB X, EasyEDA, Siemens TIA Portal, MATLAB/Simulink, Git |
| **Lab Gear** | ST-LINK/V2 (SWD/JTAG), Oscilloscope, Logic Analyzer, Multimeter |

---

## Engineering Work

- **Deterministic Vision-to-Actuation Benchmarking:** Measuring end-to-end latency and timing jitter across bare-metal STM32H723 (OV7670 over DCMI + DMA at 550 MHz) vs. Linux/PREEMPT_RT on Raspberry Pi 4 driving industrial pneumatic actuators.
- **Custom RP2350A Development Board:** Designing a custom microcontroller board from scratch in EasyEDA with USB-C, 128-Mbit QSPI flash, optional PSRAM isolation, and castellated headers.
- **STM32F446RE Bare-Metal Driver Library:** Built register-level C drivers (`GPIO`, `UART`, `SPI`, `I2C`, `ADC`, `DMA`, `TIM`, `EXTI`) directly from reference manuals with zero HAL dependency.
- **8-Bit Foundations (AVR & PIC16F887):** Register-level timers, interrupts, ADC, and assembly-level stack/execution control on ATmega328P and PIC16F887.
