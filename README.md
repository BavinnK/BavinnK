# Bavin Kawa — Embedded Systems & Industrial Automation

Final-year Computer Engineering student working across **bare-metal embedded systems**, **industrial PLC automation**, and **hardware diagnostics**. I build register-level firmware in C and assembly without HAL abstractions, program Siemens PLC/HMI control systems, and back it up with 3+ years of hands-on electrical fault-tracing and industrial low-voltage panel wiring.

---

## Core Focus

- **Bare-Metal Firmware & RTOS:** Register-level peripheral drivers in C and Assembly (ARM Cortex-M, AVR, PIC) and deterministic FreeRTOS architectures
- **Industrial Automation & Control:** Siemens S7-1200 & LOGO! programming (LAD/SCL), WinCC HMI, analog signal scaling, PID/proportional loops, and motor drive operation
- **Memory & Real-Time Systems:** DMA pipelines, double buffering, cache coherency, and latency/jitter benchmarking (Bare-Metal vs. PREEMPT_RT Linux)
- **Hardware, PCB & Electrical Systems:** Custom schematic capture and PCB layout in EasyEDA, low-voltage switchgear/panel wiring, and oscilloscope/multimeter diagnostics

---

## Technical Stack

| Domain | Details |
| :--- | :--- |
| **PLC & Industrial Control** | Siemens TIA Portal (V20/V21), S7-1200, STEP 7, LOGO!, WinCC HMI, PLCSIM, Factory I/O, LAD, SCL, `NORM_X`/`SCALE_X`, PID Control |
| **Drives & Switchgear** | Local commissioning of VFDs, AC/DC servo & BLDC drivers; stepper HMI/analog control; MCBs, MCCBs, contactors, relays, busbars |
| **Languages** | C (primary), C++, Assembly (ARM Cortex-M, AVR, PIC), Structured Text (SCL) |
| **MCUs & Platforms** | STM32H723ZGT6 (Cortex-M7), STM32F446RE (Cortex-M4), RP2350A, ATmega328P, PIC16F887, Raspberry Pi 4B |
| **Peripherals & Buses** | GPIO, UART/USART, SPI, I2C, PWM, ADC, Timers (IC/OC), EXTI/NVIC, DMA/MDMA, DCMI (Camera), AXI/AHB/DTCM/ITCM |
| **RTOS, Tools & EDA** | FreeRTOS, STM32CubeIDE, GCC Toolchain, MPLAB X, EasyEDA, MATLAB/Simulink, Git & GitHub |
| **Lab & Diagnostics** | ST-LINK/V2 (SWD/JTAG), Oscilloscope, Logic Analyzer, Multimeter, Schematic Reading, Soldering |

---

## Engineering Work

- **Vision-Based Conveyor Sorting Benchmark (Capstone):** Measuring end-to-end vision-to-actuation latency, jitter, and deadline reliability across bare-metal STM32H723 (OV7670 over DCMI + DMA at 550 MHz) vs. Linux/PREEMPT_RT on Raspberry Pi 4B driving pneumatic actuators.
- **PLC Process Control, Motion & HMI Systems:** Built Siemens S7-1200 LAD/SCL routines in TIA Portal V21 and Factory I/O for `NORM_X`/`SCALE_X` analog scaling, proportional level control, WinCC HMI Data Blocks, emergency interlocks, and stepper motion control (`MC_Power`, `MC_MoveVelocity`, `MC_Halt`).
- **Ignition V2.0 — Bare-Metal STM32 Controller & FreeRTOS:** Engineered a 5-task FreeRTOS controller on STM32F446RE (180 MHz manual PLL) with zero-HAL register drivers for ADC-DMA sensor sampling, RPM/cooling logic, 3-stage relay fan actuation, and an ILI9341 TFT diagnostic display.
- **STM32F446RE Bare-Metal Driver SDK:** Standalone register-level C peripheral library (`GPIO`, `USART`, `SPI`, `I2C`, `ADC`, `DMA`, `TIM`, `EXTI`) written directly from reference manuals with zero HAL/LL dependencies.
- **Hardware & PCB Design:** Designed a custom RP2350A development board (USB-C, 128-Mbit QSPI flash, optional PSRAM, castellated headers) and a PCBWay-sponsored LED Sequencer V2.0 in EasyEDA, plus discrete 18-transistor BJT flip-flop logic and LOGO! industrial sensor interfacing.

---

## Links

[LinkedIn](https://www.linkedin.com/in/bavin-kawa-100836347) · [Email](mailto:Bavinkurd9@gmail.com)
