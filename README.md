# 🧠 STM32F103C8T6 Mini Project (KiCad)

![Front View](assets/3D_View.png)

This project is a **custom STM32F103C8T6 microcontroller development board** designed entirely in **KiCad**.  
It serves as a learning platform and foundation for my upcoming large-scale embedded hardware project — **CustomBoot32**.

The objective behind this mini project was to get hands-on experience with **schematic design**, **footprint assignment**, **3D modeling**, and **PCB layout workflow** inside KiCad before moving to more complex system boards.

---

## 🚀 Overview

- **Microcontroller:** STM32F103C8T6 (ARM Cortex-M3)
- **Board Type:** Custom single-board MCU design
- **Toolchain:** KiCad
- **Power Supply:** 5V via USB Type-C
- **Primary Goal:** Learn complete PCB design flow and design a functional STM32 board for firmware testing and bootloader experiments.

---

## ⚙️ Features

- Complete STM32F103C8T6 core design (3.3V operation)
- On-board 8 MHz crystal oscillator for stable clock input
- BOOT0 & RESET button circuit for programming flexibility
- **SWD (Serial Wire Debug)** header for firmware upload and debugging
- **USB Type-C connector** for power and serial communication
- Power LED and status LED for easy indication
- Access headers for **UART** and **I²C**
- Proper **decoupling capacitors** and ground planes per ST reference design
- **3D STEP model** for visuals

---

## Schematic
![Front View](assets/Sch.png)

---

## Layout
![Front View](assets/layout.png)

## 📚 Reference & Learning Material

To build a strong understanding of PCB design and KiCad fundamentals, I followed structured tutorials from trusted sources:

### 🎓 Tutorials

- [**Digi-Key KiCad Series**](https://www.youtube.com/playlist?list=PLEBQazB0HUyR24ckSZ5u05TZHV9khgA1O)  
  A complete step-by-step introduction to KiCad’s schematic, layout, and design rule workflow.

- [**Phill’s Lab — Custom Blue Pill Board Design**](https://www.youtube.com/watch?v=aVUqaB0IMh4)  
  Used as a practical reference to recreate and analyze a minimal STM32F103 board design.

---