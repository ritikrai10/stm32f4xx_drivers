# Mastering Microcontroller and Embedded Driver Development (MCU1)

This repository contains custom bare-metal peripheral drivers, Board Support Packages (BSP), and hardware-verified embedded C exercises developed for the **STM32F407G-DISC1 (Discovery)** board while completing *"Mastering Microcontroller and Embedded Driver Development (MCU1)"* on Udemy by **FastBit Embedded Brain Academy** (**Kiran Nayak**).


**Completed:** December 2, 2026 | **Course Length:** 28.5 Total Hours | **IDE:** STM32CubeIDE

- **Verified Certificate:** [View Udemy Certificate](https://ude.my/UC-94e9091d-adcb-4f63-b234-cddcf6b3c235) (`UC-94e9091d-adcb-4f63-b234-cddcf6b3c235`)
- **Bare-Metal Peripheral Drivers:** Custom **GPIO, SPI, I2C, USART, and RCC** drivers written from scratch for the **STM32F407VGTx (ARM Cortex-M4)** without HAL or Standard Peripheral Libraries.
- **Board Support Packages (BSP):** Custom drivers for the **JHD 162A (16x2 Character LCD)** and **HW-111 (DS1307 I2C RTC)** module.
- **Hardware-Verified Exercises:** Polling and interrupt-driven **STM32F407 ↔ Arduino Uno** master-slave communication tests, button interrupts, and real-time clock display.
- **Debugging & Protocol Analysis:** Signal verification using an **8-channel USB Logic Analyzer (PulseView)** and **SWV ITM Data Console**.

---

## Description

This project demystifies the internal architecture of ARM Cortex-M4 microcontrollers and their on-chip peripherals by writing register-level firmware entirely from scratch using the **STM32F407 Reference Manual (RM0090)** and device datasheets.

Every peripheral driver—covering **GPIO, SPI, I2C, USART, and RCC**—along with external BSP drivers for the **16x2 LCD (4-bit parallel mode)** and **DS1307 I2C RTC** is implemented directly through memory-mapped peripheral registers, followed by real-hardware testing, interrupt handling, and logic-analyzer protocol decoding.

---

## Hardware & Toolchain

| Component | Details |
| :--- | :--- |
| **Target Board** | STM32F407G-DISC1 Discovery (STM32F407VGT6, ARM Cortex-M4) |
| **Test Peer Board** | Arduino Uno (SPI, I2C, and USART Master/Slave verification) |
| **External Modules** | JHD 162A 16x2 LCD (HD44780), HW-111 DS1307 I2C RTC, Logic Level Converter |
| **IDE & Compiler** | STM32CubeIDE (ARM GCC `arm-none-eabi-gcc`) |
| **Debugging & Analysis** | On-board ST-LINK/V2 (SWD / SWV ITM), 8-Channel USB Logic Analyzer (PulseView) |

---

## Repository Structure

- `drivers/Inc` & `drivers/Src` — Bare-metal register-level drivers (`stm32f407xx.h`, GPIO, SPI, I2C, USART, RCC).
- `bsp/` — Board Support Packages for `ds1307` (I2C RTC) and `lcd` (16x2 parallel 4-bit mode).
- `Src/` — Application exercises (`001`–`017rtc_lcd.c`) covering LEDs, button interrupts, STM32-to-Arduino communication, and real-time clock display.
- `assets/` — Course completion certificate, hardware setup photos, and logic analyzer captures.

---

## Course Certificate

- **Recipient:** Ritik Rai
- **Course:** Mastering Microcontroller and Embedded Driver Development
- **Instructors:** FastBit Embedded Brain Academy, Kiran Nayak
- **Completion Date:** December 2, 2026 (28.5 Total Hours)
- **Certificate ID:** `UC-94e9091d-adcb-4f63-b234-cddcf6b3c235`
- **Verification Link:** [ude.my/UC-94e9091d-adcb-4f63-b234-cddcf6b3c235](https://ude.my/UC-94e9091d-adcb-4f63-b234-cddcf6b3c235)
- **PDF Copy:** [Download Certificate (PDF)](assets/FASTBIT_MCU1_CERTIFICATE.pdf)

<img src="assets/certificate.png" width="600" alt="FastBit MCU1 Certificate of Completion" />

---

## Hardware Setup & Outputs

| STM32F407 + DS1307 RTC & 16x2 LCD | PulseView Logic Analyzer Capture |
| :---: | :---: |
| <img src="assets/rtc_lcd_output.jpg" width="380" alt="RTC LCD Output" /> | 
<img width="1470" height="956" alt="Screenshot 2026-09-25 at 12 50 32 PM" src="https://github.com/user-attachments/assets/c9a52702-b299-4b76-8ad4-e059c64178f5" />
[FASTBIT_MCU1_CERTIFICATE.pdf](https://github.com/user-attachments/files/35755456/FASTBIT_MCU1_CERTIFICATE.pdf)
<img width="1470" height="956" alt="Screenshot 2026-10-02 at 5 30 08 PM" src="https://github.com/user-attachments/assets/ff5cebe4-df83-4465-a9f0-2e9fc590640d" />
<img width="1470" height="956" alt="USART_CKT" src="https://github.com/user-attachments/assets/3b36c318-434a-47fe-bd9a-783ef8580b13" />
[FASTBIT_MCU1_CERTIFICATE.pdf](https://github.com/user-attachments/files/35755425/FASTBIT_MCU1_CERTIFICATE.pdf)
<img width="313" height="288" alt="rtc_test" src="https://github.com/user-attachments/assets/d8becfb0-5bf0-4da3-8c0f-a08e3eb0e331" />
<img width="1280" height="960" alt="stm32_arduino_comm" src="https://github.com/user-attachments/assets/fbb5cfe9-15de-4d0c-92ad-c574caa66a5b" />
<img width="960" height="1280" alt="rtc_lcd_setup" src="https://github.com/user-attachments/assets/d482eb42-be10-4e04-9eb4-4d26f105434c" />
