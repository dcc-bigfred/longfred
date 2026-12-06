# AN12094 — Power Consumption and Measurement of i.MX RT1050, Rev 1 (07/2020)

Pełny tekst dokumentu przeniesiony do workspace, żeby nie sięgać do PDF-a.

| Pole | Wartość |
|---|---|
| Źródło | https://www.nxp.com/docs/en/application-note/AN12094.pdf |
| Tytuł w metadanych | Power Consumption and Measurement of i.MX RT1050 |
| Strony | 13 |
| SHA-256 PDF | `2e4fe91785e10c15925030d6a0978beecf5563760dd486f554b2fd5ed5ce3153` |
| Konwersja | `pdftotext -layout` (poppler), 2026-11-21, stopki prawne usunięte |

> **Ograniczenia konwersji:** rysunki, schematy, wykresy i rysunki obudów nie są przeniesione — zostają tylko ich podpisy i teksty osadzone w grafice, jeśli były tekstem. Tabele są w układzie kolumn z PDF-a; komórki wieloliniowe bywają rozbite na kilka wierszy. Wzory mogą być zniekształcone. Przy liczbie krytycznej sprawdzić stronę w PDF-ie.

## Strona 1

```text
   AN12094
   Power Consumption and Measurement of i.MX RT1050
   Rev. 1 — 07/2020                                                                                                       Application Note

                                                                                   Contents
1 Introduction                                                                     1 Introduction............................................ 1
This document discusses about the power consumption of i.MX RT1050,                2 i.MX RT chip overview........................... 1
including the following contents:
                                                                                   3 Low power overview.............................. 1
  • i.MX RT1050 overview                                                                     3.1 Power supply................ 1
                                                                                             3.2 Run mode..................... 2
  • Run mode definition and configuration
                                                                                             3.3 Low-power mode.......... 4
  • Low-power mode definition and configuration                                    4 How to measure power
  • How to measure power consumption based on MIMXRT1050 EVK                          consumption on IMXRT1050 EVKB.... 7
    board                                                                                    4.1 IMXRT1050 EVKB
                                                                                                (REV A1) board
  • Power consumption under different power modes                                               overview.........................7
The development environment in this application note is IAR Embedded               5 Power consumption results....................9
Workbench. Software is based on SDK 2.7.0. The hardware environment is                       5.1 RUN mode....................9
MIMXRT1050 EVKB board (Rev A1).                                                              5.2 Low-power mode........ 11
                                                                                   6 Conclusion........................................... 12
2 i.MX RT chip overview                                                            7 Revision history................................... 12

The i.MX RT chip is a Cortex-M7 based chip that operates at speed up to 600 MHz to provide high CPU performance and best
real-time response.
  • Cortex-M7 based processor, which can operate at speed up to 600 MHz.
  • Up to 512 KB configurable as Tightly Coupled Memory (TCM).
  • Advanced power management module with DCDC and LDO to reduce complexity of external power supply and simplifies
    power sequencing.
  • Various memory interfaces, including SDRAM, Raw NAND FLASH, NOR flash, SD/eMMC, Quad SPI.
  • A wide range of other interfaces for connecting peripherals, such as WLAN, Bluetooth™, GPS, displays, and camera
    sensors.
  • Rich audio & video features, including LCD display, basic 2D graphics, camera interface, S/PDIF, and I2S audio interface.
  • Provide rich peripheral modules, such as SPI, I2C, Can, Ethernet, Flex-Timers, and ADC.
  • Target at Industrial HMI, Motor Control, and Home Appliance areas.

3 Low power overview
  • Power supply
  • Run mode
  • Low-power mode

3.1 Power supply
Table 1 describes the power supply rails of i.MX RT1050.
```

## Strona 2

```text
NXP Semiconductors
                                                                                                        Low power overview

Table 1. External power supply rails

               Power rail                                                    Description

               DCDC_IN                 Power for DCDC.

                   SOC_IN              Power for SOC.

            VDD_HIGH_IN                Power for Analog.

            VDD_SNVS_IN                Power for SNVS and RTC.

          USB_OTG1_VBUS
                                       Power for USB VBUS.
          USB_OTG2_VBUS

           VDDA_ADC_3P3                Power for 12-bit ADC.

                                       Power for GPIO in SDIO1 bank (3.3 V mode).
              NVCC_SD0
                                       Power for GPIO in SDIO1 bank (1.8 V mode).

                                       Power for GPIO in SDIO2 bank (3.3 V mode).
              NVCC_SD1
                                       Power for GPIO in SDIO2 bank (1.8 V mode).

             NVCC_GPIO                 IO Power for GPIO in GPIO bank.

                                       IO Power for GPIO in EMC bank. (3.3 V mode)
              NVCC_EMC
                                       IO Power for GPIO in EMC bank. (1.8 V mode)

3.2 Run mode
  • Run mode definition
  • Run mode configurations

3.2.1 Run mode definition
Table 2. Run mode definition

               Run mode                                                       Definition

                                         • CPU runs at 600 MHz, overdrive voltage to 1.275 V
                                         • Bus frequency at 150 MHz
             Overdrive run
                                         • All the peripheral is enabled and runs at target frequency
                                         • All PLLs are enabled

                                         • CPU runs at 528 MHz, full loading, lower voltage to 1.15 V
                                         • Bus frequency at 132 MHz
             Full-speed run
                                         • All the peripheral is enabled and runs at target frequency
                                         • All PLLs are enabled

                                             Table continues on the next page...

                               Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                     2 / 13
```

## Strona 3

```text
NXP Semiconductors
                                                                                                       Low power overview

Table 2. Run mode definition (continued)

               Run mode                                                       Definition

                                         • CPU runs at 132 MHz, lower voltage to 1.15 V
                                         • Internal bus frequency at 33 MHz
            Low-speed run
                                         • All PLL and PFDs are disabled except SYSPLL and SYSPLLPFD2
                                         • 20 % peripheral are active, others are in low-power mode

                                         • CPU runs at 24 MHz, lower voltage to 0.95 V
                                         • Internal bus frequency at 12 MHz
            Low-power run
                                         • All PLLs are powered down, OSC24M powered down, RCOSC24 enabled
                                         • High-speed peripherals are power down

3.2.2 Run mode configurations
Table 3. Run mode configurations

                              Overdrive run             Full-speed run              Low-speed run     Low-power run

    CCM LPM mode                   RUN                       RUN                        RUN               RUN

        CPU Core                600 MHz                    528 MHz                    132 MHz            24 MHz

        L1 Cache                   ON                        ON                          ON                ON

         IPG CLK                150 MHz                    132 MHz                     33 MHz            12 MHz

        PER CLK                  75 MHz                    66 MHz                      33 MHz            12 MHz

        FlexRAM                    ON                        ON                          ON                ON

      SOC Voltage                1.275 V                    1.15 V                     1.15 V            0.95 V

       Analog LDO                  ON                        ON                          ON           In Weak Mode

   24 MHz XTAL OSC                 ON                        ON                          ON               OFF

    24 MHz RC OSC                  OFF                       OFF                        OFF                ON

        ARM PLL                    ON                        ON                     Power Down        Power Down

        SYS PLL                    ON                        ON                          ON           Power Down

       SYS PFD0                    ON                        ON                     Power Down        Power Down

       SYS PFD1                    ON                        ON                     Power Down        Power Down

       SYS PFD2                    ON                        ON                          ON           Power Down

       SYS PFD3                    ON                        ON                     Power Down        Power Down

                                              Table continues on the next page...

                              Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                      3 / 13
```

## Strona 4

```text
NXP Semiconductors
                                                                                                               Low power overview

Table 3. Run mode configurations (continued)

                             Overdrive run               Full-speed run             Low-speed run            Low-power run

        USB1 PLL                     ON                        ON                   Power Down                Power Down

       USB1 PFD0                     ON                        ON                   Power Down                Power Down

       USB1 PFD1                     ON                        ON                   Power Down                Power Down

       USB1 PFD2                     ON                        ON                   Power Down                Power Down

       USB1 PFD3                     ON                        ON                   Power Down                Power Down

        USB2 PLL                     ON                        ON                   Power Down                Power Down

        Audio PLL                    ON                        ON                   Power Down                Power Down

        Video PLL                    ON                        ON                   Power Down                Power Down

        ENET PLL                     ON                        ON                   Power Down                Power Down

      Module Clock                   ON                        ON                   On as needed           Peripheral clock off

         RTC32K                      ON                        ON                        ON                        ON

3.3 Low-power mode
  • Low-power mode definition
  • Low-power mode configurations
  • Wake-up source

3.3.1 Low-power mode definition
Table 4. Low-power mode definition

           Low-power mode                                                      Definition

                                          • CPU can automatically enter this mode when no thread running
                                          • All the peripherals can remain active
              System Idle
                                          • CPU only enters WFI mode, it has its state retained so the interrupt response can
                                            be very short

                                          • Much lower power than System Idle mode, with longer exit time
                                          • All PLLs are shut off, analog modules running in low-power mode
            Low-power idle
                                          • All high-speed peripherals are power gated, low speed peripherals can remain
                                            running at low frequency

                                          • The most power-saving mode with longest exit time
                   Suspend                • All PLLs are shut off, XTAL are off, all clocks are shut off except 32 K clock
                                          • All high-speed peripherals are power gated, low speed peripherals are clock gated

                                              Table continues on the next page...

                             Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                             4 / 13
```

## Strona 5

```text
NXP Semiconductors
                                                                                                         Low power overview

Table 4. Low-power mode definition (continued)

           Low-power mode                                                  Definition

                                        • All SOC digital logic, analog modules are shut off only except SNVS domain
                   SNVS                 • 32 KHz RTC is alive
                                        • VDD_HIGH_IN and VDD_DCDC_IN can be powered off

3.3.2 Low-power mode configurations
Table 5. Low-power mode configurations

                              System idle             Low-power idle               Suspend                 SNVS

    CCM LPM mode                 WAIT                     WAIT                      STOP                     —

   Arm Core (PDM7)                WFI                      WFI                    Power Down                OFF

        L1 Cache                  ON                       ON                     Power Down                OFF

   FlexRAM (PDRET)                ON                       ON                        ON                     OFF

  FlexRAM (PDRAM0)                ON                       ON                     Power down                OFF

  FlexRAM (PDRAM1)              ON/OFF                   ON/OFF                   Power down                OFF

 VDD_SOC_IN voltage              1.15 V                   0.95 V                   0.925 V                  OFF

        ARM PLL               Power down               Power down                 Power down                OFF

        SYS PLL                   ON                   Power down                 Power down                OFF

       SYS PFD0               Power down               Power down                 Power down                OFF

       SYS PFD1               Power down               Power down                 Power down                OFF

       SYS PFD2                   ON                   Power down                 Power down                OFF

       SYS PFD3               Power down               Power down                 Power down                OFF

        USB1 PLL              Power down               Power down                 Power down                OFF

       USB1 PFD0              Power down               Power down                 Power down                OFF

       USB1 PFD1              Power down               Power down                 Power down                OFF

       USB1 PFD2              Power down               Power down                 Power down                OFF

       USB1 PFD3              Power down               Power down                 Power down                OFF

        USB2 PLL              Power down               Power down                 Power down                OFF

        Audio PLL             Power down               Power down                 Power down                OFF

                                            Table continues on the next page...

                             Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                       5 / 13
```

## Strona 6

```text
NXP Semiconductors
                                                                                                                      Low power overview

Table 5. Low-power mode configurations (continued)

                                   System idle                Low-power idle                   Suspend                   SNVS

        Video PLL                 Power down                    Power down                   Power down                  OFF

        ENET PLL                  Power down                    Power down                   Power down                  OFF

   24 MHz XTAL OSC                      ON                          OFF                           OFF                    OFF

    24 MHz RC OSC                      OFF                           ON                           OFF                    OFF

         LDO2P5                         ON                          OFF                           OFF                    OFF

         LDO1P1                         ON                          OFF                           OFF                    OFF

        WEAK2P5                        OFF                           ON                           OFF                    OFF

        WEAK1P1                        OFF                           ON                           OFF                    OFF

        Bandgap                         ON                          OFF                           OFF                    OFF

  Low-Power bandgap                     ON                           ON                           ON                     OFF

        AHB clock                    33 MHz                       12 MHz                          OFF                    OFF

        IPG clock                    33 MHz                       12 MHz                          OFF                    OFF

        PER clock                    33 MHz                       12 MHz                          OFF                    OFF

      Module clocks              ON as needed                 ON as needed                        OFF                    OFF

         RTC32K                         ON                           ON                           ON                         ON

3.3.3 Wake-up source
Table 6. Wake-up source

                                   System idle                Low power idle                   Suspend                   SNVS

GPIO wake-up                           YES                          YES                           YES             YES (1 PIN only)

RTC wake-up                            YES                          YES                           YES                    YES

USB remote wake-up                     YES                          YES                           YES                        NO

Other peripheral wake-                 YES                          YES                           YES                        NO
up sources

                                                                    NOTE
              Irrespective of whether the system is in System Idle, Low-Power Idle or Suspend modes, the wake-up interrupt
              should be enabled in GPC module. The only pin that can wake up the system in SNVS is
              IOMUXC_SNVS_WAKEUP_GPIO5_IO00.

              Peripheral wake-up requires that the clock for the peripheral is available in the mode.

                                  Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                                   6 / 13
```

## Strona 7

```text
NXP Semiconductors
                                                                         How to measure power consumption on IMXRT1050 EVKB

4 How to measure power consumption on IMXRT1050 EVKB

4.1 IMXRT1050 EVKB (REV A1) board overview

 Figure 1. Overview of the IMXRT1050-EVKB board (Front side)

4.1.1 Current measurements on EVK
For this application note, measure the current value of DCDC_IN (J37), VDD_HIGH_IN (J4), and VDD_SNVS_IN (J5).

                              Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                      7 / 13
```

## Strona 8

```text
NXP Semiconductors
                                                                         How to measure power consumption on IMXRT1050 EVKB

 Figure 2. Test points for DCDC_IN, VDD_HIGH_IN and VDD_SNVS_IN

4.1.2 Hardware rework for the EVK
Because the POR_B pin has an internal pullup, R186 and R20 should be removed. Leaving these resistors populated causes
higher SNVS current than what is shown in this application note.

 Figure 3. Remove resistors R20 and R186

SNVS_PMIC_STBY_REQ_GPIO5_IO02 outputs a high-level signal under Suspend Mode (Stop Mode). On the EVK board, this pin is
used to control LCD Power switch and a resistor R31 is connected to this pin. When the chip is under the Suspend Mode, this
resistor consumes more current. To fix this issue, SNVS_PMIC_STBY_REQ is configured as a low-level output GPIO pin.

                              Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                       8 / 13
```

## Strona 9

```text
NXP Semiconductors
                                                                                                              Power consumption results

 Figure 4. LCD 3V3 power switch circuit

4.1.3 Run IAR-based project demo example - Power mode switch
  • The project file is located at:

      SDK_2.7.0_EVKB-IMXRT1050\boards\evkbimxrt1050\demo_apps\power_mode_switch_bm\iar

  • Download the project.
  • Select the target power mode on the terminal.

5 Power consumption results
                                                             NOTE
              To reduce power consumption, VDD_SNVS_IN is powered by VDD_HIGH_IN in all power modes except the SNVS
              mode.

              All power consumption values are typical silicon at 25 C.

              Discontinuous Conduction Mode (DCM) increases the efficiency of DCDC in case of low current loading and is
              always recommended.

5.1 RUN mode
The power consumption in Table 7 and Table 8 is measured with the default SDK low-power mode switch project.

                                 Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                                 9 / 13
```

## Strona 10

```text
NXP Semiconductors
                                                                                                  Power consumption results

Table 7. RUN mode on RAM (While 1)

      RT1050-EVK          Overdrive (600 MHz)       Full-speed run (528      Low-speed run (132     Low-power run (24
                                                           MHz)                    MHz)                  MHz)

Power rail    Voltage   Current      Power        Current      Power       Current     Power      Current     Power
              (V)       (mA)         (mW)         (mA)         (mW)        (mA)        (mW)       (mA)        (mW)

DCDC_IN       3.3       40.135       132.4455     29.92        98.736      10.95       36.135     2.03        6.699

VDD_HIGH_ 3.3           20.47        67.551       20.395       67.3035     4.6         15.18      0.304       1.0032
IN

VDD_SNVS_ 3.3           0.0105       0.03465      0.00895      0.029535    0.00195     0.006435   0.00515     0.016995
IN

Table 8. RUN mode XIP on Flash (While 1)

      RT1050-EVK          Overdrive (600 MHz)       Full-speed run (528      Low-speed run (132     Low-power run (24
                                                           MHz)                    MHz)                  MHz)

Power rail    Voltage   Current      Power        Current      Power       Current     Power      Current     Power
              (V)       (mA)         (mW)         (mA)         (mW)        (mA)        (mW)       (mA)        (mW)

DCDC_IN       3.3       34.885       115.1205     26.61        87.813      10.95       36.135     1.785       5.8905

VDD_HIGH_ 3.3           20.425       67.4025      20.47        67.551      4.59        15.147     0.2965      0.97845
IN

VDD_SNVS_ 3.3           0.0104       0.03432      0.0089       0.02937     0.0019      0.00627    0.00515     0.016995
IN

The power consumption in Table 9 and Table 10 is measured with the CoreMark which based on low-power mode switch project.

Table 9. CoreMark on RAM

      RT1050-EVK          Overdrive (600 MHz)       Full-speed run (528      Low-speed run (132     Low-power run (24
                                                           MHz)                    MHz)                  MHz)

Power rail    Voltage   Current      Power        Current      Power       Current     Power      Current     Power
              (V)       (mA)         (mW)         (mA)         (mW)        (mA)        (mW)       (mA)        (mW)

DCDC_ IN      3.3       68.67        226.611      50.05        165.165     15.705      51.8265    2.755       9.0915

VDD_H         3.3       20.51        67.683       20.37        67.221      4.55        15.015     0.305       1.0065
IGH_IN

VDD_S         3.3       0.01105      0.036465     0.00925      0.030525    0.0021      0.00693    0.00525     0.017325
NVS_IN

Table 10. CoreMark XIP on Flash

      RT1050-EVK          Overdrive (600 MHz)       Full-speed run (528      Low-speed run (132     Low-power run (24
                                                           MHz)                    MHz)                  MHz)

Power rail    Voltage   Current      Power        Current      Power       Current     Power      Current     Power
              (V)       (mA)         (mW)         (mA)         (mW)        (mA)        (mW)       (mA)        (mW)

DCDC_IN       3.3       62.65        206.745      43.98        145.134     15.54       51.282     2.45        8.085

                                             Table continues on the next page...

                             Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                      10 / 13
```

## Strona 11

```text
NXP Semiconductors
                                                                                                                Power consumption results

Table 10. CoreMark XIP on Flash (continued)

      RT1050-EVK                Overdrive (600 MHz)           Full-speed run (528       Low-speed run (132        Low-power run (24
                                                                     MHz)                     MHz)                     MHz)

Power rail    Voltage          Current       Power        Current          Power       Current   Power          Current      Power
              (V)              (mA)          (mW)         (mA)             (mW)        (mA)      (mW)           (mA)         (mW)

VDD_HIGH_ 3.3                  20.4          67.32        20.36            67.188      4.65      15.345         0.2965       0.97845
IN

VDD_SNVS_ 3.3                  0.01115       0.036795     0.00935          0.030855    0.002     0.0066         0.00525      0.017325
IN

5.2 Low-power mode
The power consumption in Table 11 and Table 12 is measured with the power mode switch project.

Table 11. Power consumption results

RT1050             System Wait mode              Low-power Idle mode                  Suspend mode            Shutdown the system
 -EVK

Power      Voltage Current Power              Voltage Current Power            Voltage Current Power      Voltage Current Power
rail       (V)     (mA)    (mW)               (V)     (mA)    (mW)             (V)     (mA)    (mW)       (V)     (mA)    (mW)

DCDC_I     3.3         4.13       13.629      3.3       0.885       2.9205     3.3      0.9      2.97     0          0         0
N

VDD_HI     3.3         4.675      15.427      3.3       0.3         0.99       3.3      0.036    0.1188   0          0         0
GH_IN                             5

VDD_SN     3.3         0.0573     0.1892      3.3       0.0051      0.0169     3.3      0.0004   0.0014   3.3        0.014     0.0462
VS_IN                  5          55                    5           95                  5        85

Table 12. Low power mode XIP on Flash

RT1050             System Wait mode              Low-power Idle mode                  Suspend mode            Shutdown the system
 -EVK

Power      Voltage Current Power              Voltage Current Power            Voltage Current Power      Voltage Current Power
rail       (V)     (mA)    (mW)               (V)     (mA)    (mW)             (V)     (mA)    (mW)       (V)     (mA)    (mW)

DCDC_I     3.3         5.67       18.711      3.3       0.985       3.2505     3.3      0.115    0.3795   0          0         0
N

VDD_HI     3.3         4.57       15.081      3.3       0.2915      0.9619     3.3      0.0355   0.1171   0          0         0
GH_IN                                                               5                            5

VDD_SN     3.3         0.0015     0.0049      3.3       0.0050      0.0166     3.3      0.0004   0.0014   3.3        0.014     0.0462
VS_IN                             5                     5           65                  5        85

                                      Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                                   11 / 13
```

## Strona 12

```text
NXP Semiconductors
                                                                                                                            Conclusion

                                                                    NOTE
              All power consumption values are typical silicon at 25 C.

              Discontinuous Conduction Mode (DCM) increases the efficiency of DCDC in case of low current loading and is
              always recommended.

              To reduce power consumption, VDD_SNVS_IN is powered by VDD_HIGH_IN in all power modes except the SNVS
              mode.

6 Conclusion
This document mainly describes how to measure power consumption on i.MX RT based on IMXRT1050 EVKB (Rev. A1). For
more design details in designing a low-power application, see How to use i.MX RT Low Power Feature (document AN12085).

7 Revision history
Table 13. Revision history

         Revision number                            Date                                     Substantive changes

                   0                               09/2018                 Initial release

                   1                               07/2020                 Replace A0 silicon data with B0 silicon's data

                                 Power Consumption and Measurement of i.MX RT1050, Rev. 1, 07/2020
Application Note                                                                                                               12 / 13
```

## Strona 13

```text
How To Reach Us   Information in this document is provided solely to enable system and software implementers to
                  use NXP products. There are no express or implied copyright licenses granted hereunder to
Home Page:
                  design or fabricate any integrated circuits based on the information in this document. NXP
nxp.com           reserves the right to make changes without further notice to any products herein.
Web Support:      NXP makes no warranty, representation, or guarantee regarding the suitability of its products for
nxp.com/support   any particular purpose, nor does NXP assume any liability arising out of the application or use
                  of any product or circuit, and specifically disclaims any and all liability, including without limitation
                  consequential or incidental damages. “Typical” parameters that may be provided in NXP data
                  sheets and/or specifications can and do vary in different applications, and actual performance
                  may vary over time. All operating parameters, including “typicals,” must be validated for each
                  customer application by customer's technical experts. NXP does not convey any license under
                  its patent rights nor the rights of others. NXP sells products pursuant to standard terms and
                  conditions of sale, which can be found at the following address: nxp.com/
                  SalesTermsandConditions.

                  While NXP has implemented advanced security features, all products may be subject to
                  unidentified vulnerabilities. Customers are responsible for the design and operation of their
                  applications and products to reduce the effect of these vulnerabilities on customer’s applications
                  and products, and NXP accepts no liability for any vulnerability that is discovered. Customers
                  should implement appropriate design and operating safeguards to minimize the risks associated
                  with their applications and products.

                  NXP, the NXP logo, NXP SECURE CONNECTIONS FOR A SMARTER WORLD, COOLFLUX,
                  EMBRACE, GREENCHIP, HITAG, I2C BUS, ICODE, JCOP, LIFE VIBES, MIFARE, MIFARE
                  CLASSIC, MIFARE DESFire, MIFARE PLUS, MIFARE FLEX, MANTIS, MIFARE ULTRALIGHT,
                  MIFARE4MOBILE, MIGLO, NTAG, ROADLINK, SMARTLX, SMARTMX, STARPLUG, TOPFET,
                  TRENCHMOS, UCODE, Freescale, the Freescale logo, AltiVec, C‑5, CodeTEST, CodeWarrior,
                  ColdFire, ColdFire+, C‑Ware, the Energy Efficient Solutions logo, Kinetis, Layerscape, MagniV,
                  mobileGT, PEG, PowerQUICC, Processor Expert, QorIQ, QorIQ Qonverge, Ready Play,
                  SafeAssure, the SafeAssure logo, StarCore, Symphony, VortiQa, Vybrid, Airfast, BeeKit,
                  BeeStack, CoreNet, Flexis, MXC, Platform in a Package, QUICC Engine, SMARTMOS, Tower,
                  TurboLink, UMEMS, EdgeScale, EdgeLock, eIQ, and Immersive3D are trademarks of NXP B.V.
                  All other product or service names are the property of their respective owners. AMBA, Arm,
                  Arm7, Arm7TDMI, Arm9, Arm11, Artisan, big.LITTLE, Cordio, CoreLink, CoreSight, Cortex,
                  DesignStart, DynamIQ, Jazelle, Keil, Mali, Mbed, Mbed Enabled, NEON, POP, RealView,
                  SecurCore, Socrates, Thumb, TrustZone, ULINK, ULINK2, ULINK-ME, ULINK-PLUS, ULINKpro,
                  µVision, Versatile are trademarks or registered trademarks of Arm Limited (or its subsidiaries) in
                  the US and/or elsewhere. The related technology may be protected by any or all of patents,
                  copyrights, designs and trade secrets. All rights reserved. Oracle and Java are registered
                  trademarks of Oracle and/or its affiliates. The Power Architecture and Power.org word marks
                  and the Power and Power.org logos and related marks are trademarks and service marks
                  licensed by Power.org.
                                    For more information, please visit: http://www.nxp.com
                                    For sales office addresses, please send an email to: salesaddresses@nxp.com

                                                                                                      Date of release: 07/2020
                                                                                                 Document identifier: AN12094
```

