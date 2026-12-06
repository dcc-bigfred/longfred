# LPC55S6x — fact sheet NXP

Pełny tekst dokumentu przeniesiony do workspace, żeby nie sięgać do PDF-a.

| Pole | Wartość |
|---|---|
| Źródło | https://www.farnell.com/datasheets/2724382.pdf |
| Tytuł w metadanych | LPC55S6x MCU Family Fact Sheet |
| Strony | 2 |
| SHA-256 PDF | `74651566ff485c7160a0670713cfe6a2ab280385ecdfcfceccc0468078e531c2` |
| Konwersja | `pdftotext -layout` (poppler), 2026-11-21, stopki prawne usunięte |

> **Ograniczenia konwersji:** rysunki, schematy, wykresy i rysunki obudów nie są przeniesione — zostają tylko ich podpisy i teksty osadzone w grafice, jeśli były tekstem. Tabele są w układzie kolumn z PDF-a; komórki wieloliniowe bywają rozbite na kilka wierszy. Wzory mogą być zniekształcone. Przy liczbie krytycznej sprawdzić stronę w PDF-ie.

## Strona 1

```text
                                                                                World’s first general
                                                                                purpose Arm®
                                                                                Cortex®-M33
                                                                                based MCU

LPC55S6x MCU Family

     The LPC55S6x MCU family brings to market advancements that stretch far beyond a new core technology,
     including advanced energy efficiency and real-time performance with breakthroughs in embedded security
     and protection, in addition, exceptional mixed-signal integration, leveraging NXP’s cost effective 40nm
     embedded flash technology.

TARGET APPLICATIONS                                             As part of the LPC5500 MCU series which provides a
  Consumer electronics
	                                                             comprehensive offering, scalable options and several families,
                                                                the LPC55S6x MCU family, like its related members, benefits
  Diagnostic equipment
	
                                                                from 40nm NVM based process technology cost advantages,
  Building control and automation
	                                                             broad scalable packages and memory options, as well as a
  Secure applications
	                                                             robust enablement including MCUXpresso Software and Tools
  Industrial IoT
	                                                             ecosystem and low-cost development boards.

  Machine learning
	                                                             BREAKTHROUGHS IN EMBEDDED SECURITY AND
                                                                PROTECTION
OVERVIEW
                                                                The LPC55S6x MCU devices feature a unique integrated
The LPC55S6x MCU family builds on the world’s first general
                                                                security ecosystem providing layers of protection for
purpose Cortex-M33 based microcontroller as the first family
                                                                embedded systems while protecting end products from
introduced as part of NXP’s new LPC5500 MCU series.
                                                                unknown or unexpected threats over its life cycle, including
This high efficiency family leverages the latest Armv8-M
                                                                SRAM PUF based root of trust and provisioning, real-time
architecture, introducing new levels of performance and
                                                                execution from encrypted images and debug authentication.
advanced security capabilities including TrustZone and
                                                                Furthermore, the LPC55S6x MCU family series introduces
co-processor extensions. The LPC55S6x MCU family enables
                                                                additional features from Armv8-M TrustZone providing a level
these co-processors extensions and leverages them to
                                                                of isolation within the MCU that creates trusted execution
bring significant signal processing efficiency gains from
                                                                environment with full access to the system memory map and
a proprietary DSP accelerator offering a 10x clock cycle
                                                                rich execution environment with no access to security critical
reduction. An optional second Cortex-M33 core offers
                                                                registers and data.
flexibility to balance high performance and power efficiency.
```

## Strona 2

```text
COMPREHENSIVE ENABLEMENT                                             LPC55S6X MCU FAMILY BLOCKDIAGRAM
                                                                                               DIAGRAM
                                                                  LPC55S6X MCU FAMILY  BLOCK
SOLUTIONS
                                                                                                          Core Platform                                                         Timers
Comprehensive MCUXpresso SDK
                                                                                                           Arm Cortex-M33                                 5 x 32 b Timers                        SCTimer/PWM
                                                                                                            Up to 100 MHz
	Extensive suite of robust peripheral                                                             TrustZone, MPU, FPU, SIMD                             Multi-Rate Timer                      Windowed WDT
   drivers, stacks, and middleware                                                               Arm Cortex-M33 (optional core)
                                                                                                                                                               RTC                                Micro Timer
                                                                                                         Up to 100 MHz
	Example code, including SHA/AES,                                                    DSP Accelerator                        Crypto Engine               OS Event Timer
   SRAM PUF, and secure boot startup
                                                                                                          System Control                                                      Interfaces
   enablement                                                                                             Power Control                                                     8 x FlexComm
                                                                                               Single VDD power supply, POR, BOD,                                      Supports UART, SPI, I2C, I2S
Integrated Development Environments                                                          reduced power modes - DC/DC converter
                                                                                                                                                             HS LSPI                                   SDIO
                                                                                                     Clock Generation Unit
(IDE)                                                                                             12/96M FRO, 2x PLLs, XTALs,                             HS USB + PHY                          FS USB + PHY
                                                                                                        FRO32k, FRO1M

 MCUXpresso IDE                                                                       Secure DMA0                           Secure DMA1                                       Security
                                                                                      Up to 23 channels                     Up to 10 channels
                                                                                                                                                             AES-256                                  SHA-2
 IAR    ®
             Embedded Workbench                                                                              Memory                                         SRAM PUF                                  PRINCE
                                                                                                              FLASH
 Arm Keil® Microcontroller                                                                                 Up to 640 KB                               Debug Authentication                            RNG

  Development Kit                                                                                               RAM
                                                                                                                                                               PFR                                     UID
                                                                                                            Up to 320 KB

ROM                                                                                                        ROM (128 KB)                                                         Analog
                                                                                                            Boot code
                                                                                                                                                         ADC 16 b 1MSPS                               ACMP
 Dedicated Bootloader for the LPC5500                                                             Programmable Features
                                                                                                    Programmable Logic Unit                                                                     Temp Sensor
  MCU Family                                                                                             6 input, 8 output

 In-system flash programming over serial
  connection: erase, program, verify
                                                                         LPCXPRESSO55S69 DEVELOPMENT
 ROM or flash-based bootloader with                                     BOARD (LPC55S69-EVK)
  open-source software and host-side
  programming utilities
Development Hardware

 LPCXpresso development boards
                                                                                                                                                                             MIFARE
                                                                                                                                                                             MCUXpresso
   – LPC55S69 dual-Cortex-M33 core
     processor
   – Onboard, high-speed USB, Link2
     debug probe
   – Flexible expansion – Arduino, Mikroe
     and PMod headers
   – Various on-board interfaces and
     components

LPC55S6X MCU FAMILY OPTIONS

 Part Number                  CPU Freq            Flash         SRAM           Dual           DSP                 TrustZone            Secure   Crypto      Real              FS&HS                   Package
                               (MHz)                                           Core        Accelerator                                  Boot     Accel      Time               USB
                                                                                                                                                           Decrypt
 LPC55S69JBD100                   100            640 KB         320 KB          Yes               Yes                  Yes                Yes    Yes        Internal            Yes          HLQFP100, 14x14,
                                                                                                                                                                                               0.5mm pitch
 LPC55S66JBD100                   100            256 KB         144 KB          Yes               Yes                  Yes                Yes    Yes        Internal            Yes          HLQFP100, 14x14,
                                                                                                                                                                                               0.5mm pitch
 LPC55S69JET98                    100            640 KB         320 KB          Yes               Yes                  Yes                Yes    Yes        Internal            Yes             VFBGA98, 7x7,
                                                                                                                                                                                                 0.5mm pitch
 LPC55S66JET98                    100            256 KB         144 KB          Yes               Yes                  Yes                Yes    Yes        Internal            Yes             VFBGA98, 7x7,
                                                                                                                                                                                                 0.5mm pitch

www.nxp.com/LPC55S6x
NXP and the NXP logo are trademarks of NXP B.V. All other product or service names are the property of
their respective owners. Arm, Cortex, and Keil are registered trademarks of Arm Limited (or its subsidiaries)
in the EU and/or elsewhere. All rights reserved. © 2018 NXP B.V.

Date of Release: October 2018
Document Number: LPC55S6XFS REV 2
```

