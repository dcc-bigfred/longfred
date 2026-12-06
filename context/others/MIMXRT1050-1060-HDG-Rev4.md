# Hardware Development Guide for the MIMXRT1050/MIMXRT1060, Rev 4 (10/2019)

Pełny tekst dokumentu przeniesiony do workspace, żeby nie sięgać do PDF-a.

| Pole | Wartość |
|---|---|
| Źródło | https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imxrt/23845/1/MIMXRT105060HDUG.pdf |
| Tytuł w metadanych | Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Processor |
| Strony | 22 |
| SHA-256 PDF | `ec0b50f69cd625fcd2863d2ccd01be5375d263f55a8319a1ee2cd8cd2dde2c4c` |
| Konwersja | `pdftotext -layout` (poppler), 2026-11-21, stopki prawne usunięte |

> **Ograniczenia konwersji:** rysunki, schematy, wykresy i rysunki obudów nie są przeniesione — zostają tylko ich podpisy i teksty osadzone w grafice, jeśli były tekstem. Tabele są w układzie kolumn z PDF-a; komórki wieloliniowe bywają rozbite na kilka wierszy. Wzory mogą być zniekształcone. Przy liczbie krytycznej sprawdzić stronę w PDF-ie.

## Strona 1

```text
NXP Semiconductors                                   Document Number: MIMXRT105060HDUG
User’s Guide                                                                                                 Rev.4 10/2019

Hardware Development Guide for the
MIMXRT1050/MIMXRT1060 Processor

1. Introduction                                                                               Contents
This document’s purpose is to help hardware engineers      1.  Introduction........................................................................ 1
design and test their MIMXRT1050/MIMXRT1060                2.  Background ........................................................................ 2
                                                           3.  Power supply...................................................................... 2
processor-based designs. It provides information about     4.  Clocks ................................................................................ 7
board layout recommendations and design checklists to      5.  Debugging and programming ............................................ 9
ensure first-pass success and avoidance of board bring-    6.  Boot, reset, and miscellaneous ......................................... 11
                                                           7.  Layout recommendations ................................................. 16
up problems. At the same time, as MIMXRT1060 is              7.1.     Stackup ................................................................. 16
pin-to-pin compatible with MIMXRT1050, thus                  7.2.     Placement of bulk and decoupling capacitors ....... 17
IMXRT1050-EVKB shared the same design with                   7.3.     FlexSPI ................................................................. 17
                                                             7.4.     SDRAM ................................................................ 18
MIMXRT1060-EVK, and all the following hardware               7.5.     USB ...................................................................... 18
design guide for MIMXRT1050 is applicable to                 7.6.     High-speed signal routing recommendations ........ 19
MIMXRT1060 too. At the same time, MIMXRT1064 is            8. Revision history ............................................................... 20
just the SIP version of RT1060, so RT1064 can also
reuse this hardware design guide. This guide is released
along with the relevant device-specific hardware
documentation such as data sheets, reference manuals,
and application notes available on nxp.com.

© 2018-2019 NXP B.V.
```

## Strona 2

```text
Power supply

2. Background
The MIMXRT1050/MIMXRT1060 processors are NXP's latest additions to a growing family of real-
time processing products, offering high-performance processing optimized for lowest power
consumption and best real-time response. The MIMXRT1050/MIMXRT1060 processors feature NXP’s
advanced implementation of the Arm® Cortex®-M7 core which operates at speeds of up to 600 MHz.
The MIMXRT1050/MIMXRT1060 processors are specifically useful for applications such as:
       • Industrial Human Machine Interfaces (HMI)
       • Motor control
       • Home appliances

3. Power supply
See Table 1 and Table 2 for the power domains and power supply decoupling recommendations. Note
that the power control diagram is applicable to MIMXRT1050 A1 and MIMXRT1060 silicon.
                                                Table 1.        Power domains
                                                MIN     TYP       MAX
                 Power rail                                                                Description
                                                 (V)     (V)      (V)
           VDD_SOC_IN                           0.925    —        1.3¹   Power for the core supply
           VDD_HIGH_IN                           2.8     3.3      3.6    VDD_HIGH_IN supply voltage
             DCDC_IN                             3.0     3.3      3.6    Power for the DCDC
           VDD_SNVS_IN                           2.4      3       3.6    Power for the SNVS and RTC
USB_OTG1_VBUS USB_OTG2_VBUS                      4.4      5       5.5    Power for the USB VBUS
          VDDA_ADC_3P3                            3      3.3      3.6    Power for the 12-bit ADC
                                                                         Power for the GPIO in the SDIO1 bank (3.3 V
                                                  3      3.3      3.6
                                                                         mode)
                NVCC_SD0
                                                                         Power for the GPIO in the SDIO1 bank (1.8 V
                                                1.65     1.8      1.95
                                                                         mode)
                                                                         Power for the GPIO in the SDIO2 bank (3.3 V
                                                  3      3.3      3.6
                                                                         mode)
                NVCC_SD1
                                                                         Power for the GPIO in the SDIO2 bank (1.8 V
                                                1.65     1.8      1.95
                                                                         mode)
                                                                         IO supply for the GPIO in the EMC bank (3.3 V
                                                  3      3.3      3.6
                                                                         mode)
                NVCC_EMC
                                                                         IO supply for the GPIO in the EMC bank (1.8 V
                                                1.65     1.8      1.95
                                                                         mode)

                NVCC_GPIO                         3      3.3      3.6    IO power for the GPIO
1. Maximum voltage is 1.26 V for the industrial part numbers.

       Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
2                                                                                                        NXP Semiconductors
```

## Strona 3

```text
                                                                                                              Power supply

                              Table 2.     Power supply decoupling recommendations
                                     Decoupling and bulk capacitors
         Power rail                                                                           Description
                                                 (min qty)
                                                                               Place at least one 4.7 F capacitor and
       VDD_SOC_IN                  5 × 0.22 F² + 1 × 4.7 F¹ + 1 × 22 F³     three 0.22 F capacitors next to balls F6,
                                                                               F7, F8, and so on.
       VDD_HIGH_IN                       1 × 0.22 F² + 1 × 4.7 F¹                                 —
                                                                               VDD_HIGH_CAP is restricted to the
      VDD_HIGH_CAP                       1 × 0.22 F² + 1 × 4.7 F¹
                                                                               RT1050/RT1060 loads.
                                                                               Place at least one 4.7 F capacitor and
         DCDC_IN                   3 × 0.22 F² + 1 × 4.7 F¹ + 1 × 22 F³     one 0.22 F capacitor next to ball L1,L2
                                                                               and K4.
      VDD_SNVS_IN                               1 × 0.22 F²                                        —
                                                                               Select a small capacitor with low ESR. Do
     VDD_SNVS_CAP                        1 × ,22  F² + 1 × 4.7 F¹            not connect any loads to
                                                                               VDD_SNVS_CAP.
     USB_OTG1_VBUS
                                                 1 × 1 F¹                     10-V rated.
     USB_OTG2_VBUS
                                                                               Place the bypass capacitors next to ball
      VDDA_ADC_3P3                           1 × 0.22 F² + 1 × 1 F¹
                                                                               N14.
        NVCC_SD0                          1 × 0.1 F + 1 × 4.7 F¹             Place the bypass capacitors next to ball J6.
                                                                               Place the bypass capacitors next to ball
        NVCC_SD1                          1 × 0.1 F + 1 × 4.7 F¹
                                                                               K5.
                                                                               Place the bypass capacitors next to balls
        NVCC_EMC                          2 × 0.1 F + 1 × 4.7 F¹
                                                                               F5 and E6.
                                                                               Place the bypass capacitors next to balls
        NVCC_GPIO                         3 × 0.1 F + 1 × 4.7 F¹             E9, F10, and J10.

1. For the 4.7-μF capacitors, use the 0402 package.
2. For the 0.22-μF capacitors, use the 0402 package.
3. For the 22-μF capacitors, the 0603 package is preferred; 0805 and 1206 packages are acceptable.

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
NXP Semiconductors                                                                                                          3
```

## Strona 4

```text
Power supply

                             Table 3.      Power sequence and recommendations
            Item                         Recommendation                                       Description
                                                                               Any deviation from these sequences may
                                                                               result in these situations:
                           Comply with the power-up/power-down
                                                                               • Excessive current during the power-up
                           sequence guidelines (as described in the data
1. Power sequence                                                              phase
                           sheet) to guarantee a reliable operation of the
                                                                               • Prevention of the device from booting
                           device.
                                                                               • Irreversible damage to the processor
                                                                               (worst-case scenario)
                                                                               Concerning i.MX RT1050/RT1060:
                           Do not overload the coin cell backup power rail     • When VDD_SNVS_IN = VDD_HIGH_IN
                           VDD_SNVS_IN.                                        in the SNVS domain, the current is drawn
                           Note that these I/Os are associated with            from both equally.
                           VDD_SNVS_IN (most inputs have on-chip pull          • When VDD_HIGH_IN > VDD_SNVS_IN,
                           resistors and do not require external resistors):   VDD_HIGH_IN supplies all the SNVS
2. SNVS domain signals     • PMIC_STBY_REQ—configurable output                 domain current and the current flows into
                           • PMIC_ON_REQ—push-pull output                      VDD_SNVS_IN to charge the coin cell
                           • TEST_MODE—on-chip pulldown                        battery.
                           • WAKEUP—the GPIO that wakes the SoC up             • When VDD_SNVS_IN > VDD_HIGH_IN,
                           in the SNVS mode                                    VDD_SNVS_IN supplies current to SNVS,
                                                                               and a small leakage current flows into
                                                                               VDD_HIGH_IN.
                                                                               The common limitation for the ripple noise
                                                                               shall be less than 5 % Vp-p of the supply
3. Power ripple            Maximum ripple voltage limitation.                  voltage average value. The related power
                                                                               rails affected are VDD_xxx_IN and
                                                                               VDD_xxx_CAP.
                           If VDD_SNVS_IN is directly supplied by a coin       When no power is supplied to
                           cell battery, a schottky diode is required          VDD_SNVS_IN, the diode limits the
                           between VDD_HIGH_IN and VDD_SNVS_IN.                voltage difference between the two on-chip
4. VDD_SNVS_IN and         The cathode is connected to VDD_SNVS_IN.            SNVS power domains to approximately
VDD_HIGH_IN                Alternately, VDD_HIGH_IN                            0.3 V. The processor allows the current to
                           and VDD_SNVS_IN can be tied together if the         flow between the two SNVS power
                           real-time clock function is not needed during       domains, proportionally to the voltage
                           the system power-down.                              difference.
        • Power Up Sequence Requirement
          — VDD_SNVS_IN supply must be turned on before any other power supply or be
             connected (shorted) with VDD_HIGH_IN supply
          — If a coin cell is used to power VDD_SNVS_IN, then ensure that it is connected before
             any other supply is switched on
          — When internal DCDC is enabled, external delay circuit is required to delay the
             “DCDC_PSWITCH” signal at least 1 ms after DCDC_IN is stable
          — POR_B must be held low during the entire power up sequence
        • Power Down Sequence Requirement
          — VDD_SNVS_IN supply must be turned off after any other power supply or be connected
             (shorted) with VDD_HIGH_IN supply
          — If a coin cell is used to power VDD_SNVS_IN, then ensure that it is removed after any
             other supply is switched off

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
4                                                                                                     NXP Semiconductors
```

## Strona 5

```text
                                                                                               Power supply

                             Figure 1. Power up and power down sequence

        • For IMXRT1050-EVKB /MIMXRT1060-EVK, see Figure 2.
          — First, it powers up SNVS.
          — PMIC_REQ_ON is then switched on to enable the external DC/DC to power up other
             power domains.
          — DCDC_PSWITCH is delayed more than 1ms to switch the internal DCDC on.
          — DCDC_OUT output powers the VDD_SOC_IN.
          — The ON/OFF button is used to switch PMIC_REQ_ON on/off to control power modes.
          — The RESET button and the WDOG output are used to reset the system power.

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
NXP Semiconductors                                                                                       5
```

## Strona 6

```text
Power supply

                                    Figure 2. Power control diagram

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
6                                                                                         NXP Semiconductors
```

## Strona 7

```text
                                                                                                       Clocks

        • About on chip DC/DC module
        The internal DC/DC switching frequency is about 1.5 MHz.The DC/DC requires external
        inductor and capacitors, the illustration is as below Figure 3, please pay attention to below items:
           — The recommended value for the external inductor is about 4.7~10 uH ，saturation
               current >1A，ESR < 0.2 Ohm.
           — The external buck capacitor total is about 33uF, this includes all the capacitors used on
               DCDC_OUT and VDD_SOC_IN.
           — DCDC_PSWITCH should delay 1ms with respect to DCDC_IN to guarantee that
               DCDC_IN is stable before the DC/DC starts up.
           — If you want to bypass internal DC/DC, you still need to power DCDC_IN.
               DCDC_PSWITCH should be grounded to disable the DC/DC, and DCDC_LP should be
               left floating.
           — Try to keep the DC/DC current loop as small as possible to avoid EMI issues.

                                    Figure 3. DC/DC function diagram

4. Clocks
See Table 4 for the clock configuration. The 32.768-kHz and 24-MHz oscillators are used for the EVK
design.

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
NXP Semiconductors                                                                                         7
```

## Strona 8

```text
Clocks

                                           Table 4.      Clocks’ configurations
         Signal name                      Recommended connections                                      Description

                                                                                           To hit the exact oscillation
                                                                                           frequency, the board capacitors
                                                                                           must be reduced to account for the
                                                                                           board and chip parasitics. The
                                                                                           integrated oscillation amplifier is
                                                                                           self-biasing, but relatively weak.
                                                                                           Care must be taken to limit the
                                                                                           parasitic leakage from RTC_XTALI
                                                                                           and RTC_XTALO to either the
                             For the precision 32.768-kHz oscillator, connect a            power or the ground (>100 M). This
                             crystal between RTC_XTALI and RTC_XTALO. Choose               de-biases the amplifier and reduces
                             a crystal with a maximum ESR (Equivalent Series               the start-up margin.
                             Resistance) of 100 k and follow the manufacturer’s
                             recommendation for the loading capacitance. Do not use
                             an external biasing resistor because the bias circuit is on
                             the chip.
1.RTC_XTALI/RTC_XTALO                                                                      If you want to feed an external
                                                                                           low-frequency clock into
                                                                                           RTC_XTALI, the RTC_XTALO pin
                             For the external kHz source (if feeding an external clock     must remain unconnected or driven
                             into the device), RTC_XTALI can be driven DC-coupled          by a complementary signal. The
                             with RTC_XTALO floating or driven by a complimentary          logic level of this forcing clock
                             signal.                                                       must not exceed the
                                                                                           VDD_SNVS_CAP level and the
                                                                                           frequency shall be <100 kHz under
                                                                                           the typical conditions.
                                                                                           When a high-accuracy real-time
                                                                                           clock is not required, the system
                                                                                           may use the on-chip 40-kHz
                                                                                           oscillator. The tolerance is ±50 %.
                             An on-chip loose-tolerance ring oscillator of
                                                                                           The ring oscillator starts faster than
                             approximately 40 kHz is available. If RTC_XTALI is tied
                                                                                           the external crystal and is used until
                             to GND and RTC_XTALO is floating, the on-chip
                                                                                           the external crystal reaches a
                             oscillator is engaged automatically.
                                                                                           stable oscillation. The ring oscillator
                                                                                           also starts automatically if no clock
                                                                                           is detected at RTC_XTALI at any
                                                                                           time.
                                                                                           The SDK software requires 24 MHz
                                                                                           on XTALI/XTALO.
                                                                                           The crystal can be eliminated if an
                                                                                           external 24-MHz oscillator is
                             For the precision 24-MHz oscillator, connect a                available in the system. In this
                             fundamental-mode crystal between XTALI and XTALO.             case, please refer to section of
                             An typical 80 ESR crystal rated for a maximum drive           Bypass Configuration (24 MHz)
2. XTALI/XTALO
                             level of 250 μW is acceptable.                                from the reference manual. There
                             Alternately, a typical 50 ESR crystal rated for a             are three configurations that can be
                             maximum drive level of 200 μW may be used.                    utilized, but configuration 2 is
                                                                                           recommended.
                                                                                           The logic level of this forcing clock
                                                                                           must not exceed the NVCC_PLL
                                                                                           level.

         Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
8                                                                                                            NXP Semiconductors
```

## Strona 9

```text
                                                                                        Debugging and programming

                                          Table 4.    Clocks’ configurations
       Signal name                        Recommended connections                           Description
                                                                                If this clock is used as a reference
                                                                                for the USB, then there are strict
                                                                                frequency tolerance and jitter
                                                                                requirements. See the OSC24M
                                                                                chapter and the relevant interface
                                                                                specifications chapters for details.
                                                                                The XTALI bias must be adjusted
                          Bias XTALI with a 2.2-M resistor to GND.
                                                                                externally to ensure a reasonable
                          Mount the resistor close to the XTALI ball.
                                                                                start-up time.
                                                                                It is used only for internal test,
                          One general-purpose differential high-speed clock     please make CLK1_N/P pairs
3.CCM_CLK1_P/             input/output (LVDS I/O) is provided.                  remain unconnected.
CCM_CLK1_N                It is for internal use only

5. Debugging and programming
See Table 5 for the JTAG interface summary and recommendation.
                                                NOTE
      For RT1050/RT1060 silicon, it defaults to be in SWD mode instead of JTAG.

In order to enable RT1050EVKB/RT1060EVK JTAG instead of SWD port(by default), please follow
below steps:
    1. Burn fuse DAP_SJC_SWD_SEL from ‘0’ to ‘1’ to choose JTAG.
    2. DNP R323,R309,R152 to isolate JTAG multiplexed signals.
    3. Keep off J47 to J50 to isolate board level debugger.

The IMXRT1050-EVKB /MIMXRT1060-EVK, also features an OpenSDA, which makes it easier to
debug without an external debugger. At the same time, next version EVK board will change to LPC4322
based FREELINK which implement the same function as K20 based OpenSDA.
                                      Table 5.       JTAG interface summary
   JTAG signals                I/O type                  On-chip termination          External termination
    JTAG_TCK                    Input                         47 k pull-up    Not required; can use 10 k pull-up
    JTAG_TMS                    Input                         47 k pull-up    Not required; can use 10 k pull-up
     JTAG_TDI                   Input                         47 k pull-up    Not required; can use 10 k pull-up
    JTAG_TDO                3-state output                   100 k pull-up    Do not use pull-up or pull-down
   JTAG_TRSTB                   Input                         47 k pull-up    Not required; can use 10 k pull-up
    JTAG_MOD                    Input                        100 k pull-up    Use 4.7 k pull-down or tie to GND

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
NXP Semiconductors                                                                                                     9
```

## Strona 10

```text
Debugging and programming

                                        Table 6.       JTAG recommendation
          Signals                          Recommendation                                    Description
                                                                              JTAG_TDO is configured with an on-chip
                                                                              keeper circuit, such that the floating
                                                                              condition is actively eliminated if an
                            Do not add external pull-up or
1. JTAG_TDO                                                                   external pull resistor is not present. An
                            pull-down resistors on JTAG_TDO.
                                                                              external pull resistor on JTAG_TDO is
                                                                              detrimental. See Table 5 for a summary of
                                                                              the JTAG interface.
                            Ensure that the on-chip pull-up/pull-down
                            configuration is followed if external resistors   External resistors can be used with all
                            are used with the JTAG signals (except for        JTAG signals except for JTAG_TDO, but
2. All JTAG Signals
                            JTAG_TDO). For example, do not use an             they are not required. See Table 5 for a
                            external pull-down on an input that has an        summary of the JTAG interface.
                            on-chip pull-up.
                            JTAG_MOD is called SJC_MOD in some                When JTAG_MOD is low, the JTAG
                            documents. Both names refer to the same           interface is configured for a common
                            signal. JTAG_MOD shall be externally              software debug, adding all the system
3. JTAG_MOD                 connected to GND for normal operation in a        TAPs to the chain.
                            system. The termination to GND through an         When JTAG_MOD is high, the JTAG
                            external pull-down resistor is allowed. Use a     interface is configured to a mode compliant
                            4.7-k resistor.                                  with the IEEE 1149.1 standard.

                                      Table 7.      OpenSDA recommendation
          Signals                          Recommendation                                    Description
                            Connect to the K20/LPC4322 signal through a
1. SWD_DIO                                                                    The OpenSDA in the EVK board is
                            buffer
                                                                              implemented as a debugger, which
                            Connect to the K20/LPC4322 signal through a
2. SWD_CLK                                                                    eliminates the cost for the users.
                            buffer
                                                                              The UART signals connected to
                            Connect to the K20/LPC4322 signal through a
3.UART_TXD/UART_RXD                                                           K20/LPC4322 realize a virtual COM port for
                            buffer
                                                                              the OpenSDA USB for debugging.

The ROM’s Serial Downloader mode provides a means to download a program image to the chip over
USB or UART serial connection. In this mode, typically a host PC can communicate to
the ROM bootloader using serial download protocol. NXP’s ROM flashloader also uses these same
serial connections. It is strongly recommended for all boards to make at least one of the serial
downloader ports (USB1 or UART1) available to be able to make use of NXP’s image and fuse
programming enablement.

                                     Table 8.       Serial downloader I/Os table
          Signals                          Recommendation                                    Description

       Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
10                                                                                                    NXP Semiconductors
```

## Strona 11

```text
                                                                                                 Boot, reset, and miscellaneous

                               The Serial Downloader provides a means to           First, the ROM code polls the UART1
                               download a program image to the chip over           signals from TXD1/RXD1.
                               the USB and UART serial connections.                Add a 10-k pull up resistor to the
1.UART1
                               In this mode, ROM programs WDOG1 for a              TXD1/RXD1 pins to avoid an invalid trigger
                               time-out specified by the fuse WDOG                 of the UART port in the serial download
                               Time-out Select (See the Fusemap chapter for        mode.
                               details) if the WDOG_ENABLE eFuse is 1
                               and continuously polls for the USB and UART         If there is no polling activity from UART1 in
2. USB1                        connection.                                         the serial download mode, the ROM code
                                                                                   acts as an HID device for PC downloading.

6. Boot, reset, and miscellaneous
See Table 9 for the boot, reset, and miscellaneous configurations, such as ON/OFF, TEST_MODE, NC
pins, and other.
                                              Table 9.      Boot configuration
            Item                                 Recommendation                                       Description
                                                                                          See the “System Boot” chapter in
                               The BT_CFG[] signals are required for a proper
                                                                                          your chip reference manual for the
                               functionality and operation and shall not be left
1. BOOT_CFG[11:0]                                                                         correct boot configuration. Note that
                               floating during development if BT_CFG[] fuses and
                                                                                          an incorrect setting may result in an
                               BT_FUSE_SEL are not configured.
                                                                                          improper boot sequence.
                               For BOOT_MODE1 and BOOT_MODE0, use one of
                               these options to achieve logic 0:
                               • Tie to GND through any-value external resistor           BOOT_MODE1 and BOOT_MODE0
                               • Tie directly to GND                                      each have on-chip pull-down
                               For logic 1, use one of these options:                     devices with a nominal value of
                               • Tie directly to the NVCC_GPIO_XX rail                    100 k, a projected minimum of
2. BOOT_MODE[1:0]              • Tie to the NVCC_GPIO_XX rail through an external         60 k, and a projected maximum of
                               10-k resistor.                                            140 k.
                               A value of 4.7 k is preferred for high-noise              When the on-chip fuses determine
                               environments.                                              the boot configuration, both boot
                               If a switch control is desired, no external pull-down      mode inputs can be disconnected.
                               resistors are necessary. Simply connect the SPST
                               switches directly to the NVCC_GPIO_XX rail.
                                                                                          Using the LCD boot interface lines
                                                                                          as inputs may result in a wrong boot
                               To reduce incorrect boot-up mode selections, do one        because of the source overcoming
                               of the following:                                          the pull resistor value.
                               • Use the LCD boot interface lines only as processes       A peripheral device may require the
                               or outputs. Make sure that the LCD boot interface          LCD signal to have an external or
                               lines are not loaded down (such that the level is          on-chip resistor to minimize signal
3. BOOT_CFG and
                               interpreted as low during the powerup) when the            floating. If the usage of the LC boot
BOOT_MODE signals
                               intent is to be at a high level, or the other way round.   signal affects the peripheral device,
multiplexed with LCD signals
                               • If the LCD boot signal must be configured as an          then an analog switch, an open
                               input, isolate the LCD signal from the target driving      collector buffer, or an equivalent
                               source with an analog switch and apply the logic           shall isolate the path. A pull-up or
                               value with a second analog switch. Alternately, the        pull-down resistor at the peripheral
                               peripheral devices with 3-state outputs may                device may be required to maintain
                               be used. Ensure that the output is high-impedance.         the desired logic level. See the
                                                                                          switch or device data sheet for the
                                                                                          operating specifications.

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
NXP Semiconductors                                                                                                            11
```

## Strona 12

```text
Boot, reset, and miscellaneous

                                           DCDC_3V3

                                                1K              1K
                                                                1K              1K
                                                1K
                                                1K              1K
                                                                1K              1K
                                                                                1K          1K
                                                1K                              1K          1K

                                                                                            R325 DNP
                                                R235            R239            R243
                                                                                            R324 DNP
                                                R236            R240            R244
                                                R237            R241            R245
                                                R238            R242            R246

                                                8
                                                7
                                                6               8
                                                                7
                                                                6
                                                                5               8
                                                                                7
                                                                                6
                                                                                5
                                                5
                                                       SW5             SW6             SW7
                                                       DHN-04          DHN-04          DHN-04
                                          DNP            DNP
                                                1
                                                2
                                                3               1
                                                                2
                                                                3
                                                                4               1
                                                                                2
                                                                                3
                                                                                4
                                                4

                     R247   10K                                        BT_CFG[0]
                                                                                                                 GPIO_B0_04         {5,6}
                     R248   10K                                        BT_CFG[1]
                                                                                                                 GPIO_B0_05         {5,6}
                     R249   10K                                        BT_CFG[2]
                                                                                                                 GPIO_B0_06         {5,6}
                     R250   10K                                        BT_CFG[3]
                                                                                                                 GPIO_B0_07         {5,6}
                     R251   10K                                        BT_CFG[4]
                                                                                                                 GPIO_B0_08         {5,6}
                     R252   10K                                        BT_CFG[5]
                                                                                                                 GPIO_B0_09         {5,6}
                     R253   10K                                        BT_CFG[6]
                                                                                                                 GPIO_B0_10         {5,6}
                     R254   10K                                        BT_CFG[7]
                                                                                                                 GPIO_B0_11         {5,6}

                     R255   10K                                        BT_CFG[8]
                                                                                                                 GPIO_B0_12         {5,6}
                     R256   10K                                        BT_CFG[9]
                                                                                                                 GPIO_B0_13         {5,6}
                     R257   10K                                        BT_CFG[10]                                GPIO_B0_14         {5,6}
                     R258   10K                                        BT_CFG[11]
                                                                                                                 GPIO_B0_15         {5,6}

                     R259   10K                                        BOOT_MODE[0]
                                                                                                                 GPIO_AD_B0_04          {5,15}
                     R260   10K                                        BOOT_MODE[1]
                                                                                                                 GPIO_AD_B0_05          {4,5,8,11}

               GND

                                                  Figure 4. Boot mode setting

                                  Table 10.       Reset and miscellaneous recommendations
             Item                                 Recommendation                                                              Description
                                                                                                       See the “System Boot” chapter in your chip
                                                                                                       reference manual for the correct boot
                                                                                                       configuration. Note that an incorrect setting
                                                                                                       may result from an improper boot sequence.
                                                                                                       POR_B signal has internal 100K pull up to
                                                                                                       SNVS domain, should pull up to
                                                                                                       VDD_SNVS_IN if need to add external pull
                                                                                                       up resistor, otherwise it will cause additional
                                                                                                       leakage during SNVS mode.
                                  If the external POR_B signal is used to
                                                                                                       It's recommended to add the external reset
                                  control the processor POR, then POR_B
                                                                                                       IC to the circuit to guarantee POR_B is
                                  must be immediately asserted at the powerup
                                                                                                       properly processed during power up/down,
                                  and remain asserted until the
1. POR_B                                                                                               please refer to the EVK design for details.
                                  VDD_HIGH_CAP and VDD_SNVS_CAP
                                                                                                       Note:
                                  supplies are stable. VDD_SOC_IN may be
                                                                                                             1. As the Low DCDC_IN detection
                                  applied in either order with no restrictions.
                                                                                                                 threshold is 2.6 V, the reset IC's
                                  external reset IC is required to feed the
                                                                                                                 reset threshold must be higher than
                                  SRC_POR_B.
                                                                                                                 2.6 V, then the whole chip is reset
                                                                                                                 before the internal DCDC module
                                                                                                                 reset to guarantee the chip safety
                                                                                                                 during power down.
                                                                                                             2. For power on reset, on any
                                                                                                                 conditions ones need to make sure
                                                                                                                 the voltage on DCDC_PSWITCH
                                                                                                                 PIN is below 0.5 V before power
                                                                                                                 up.

       Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
12                                                                                                                                      NXP Semiconductors
```

## Strona 13

```text
                                                                                                 Boot, reset, and miscellaneous

                                                                                  A brief connection to GND in the OFF mode
                                For portable applications, the ON/OFF             causes the internal power management
                                input may be connected to the ON/OFF              state machine to change the state to ON.
                                SPST push-button. The on-chip debouncing          In the ON mode, a brief connection to GND
2. ON/OFF                       is provided, and this input has an on-chip        generates an interrupt (intended to be a
                                pullup. If not used, ON/OFF can be a              software-controllable power-down).
                                no-connect. A 4.7-k to 10-k series resistor     Approximately five seconds (or more) to
                                can be used when the current drain is critical.   GND causes a forced OFF. Both boot mode
                                                                                  inputs can be disconnected.
                                The TEST_MODE input is internally
                                connected to an on-chip pull-down device.         This input is reserved for NXP
3. TEST_MODE
                                You may either float this signal or tie it to     manufacturing use.
                                GND.
                                                                                  This output is reserved for NXP
4. GPANAIO                      GPANAIO must be a no-connect.
                                                                                  manufacturing use.
                                                                                  Depending on the feature set, some
                                The NC contacts are no-connect and shall
5. NC pin                                                                         versions of ICs may have the NC contacts
                                float.
                                                                                  connected inside the BGA.
                 .

                                    Table 11.      ROM Bootloader Peripheral PinMux
 Peripheral         Instance    Port (IO function)                   PAD              Mode                   Use
LPUART          1              LPUART1_TX                 GPIO_AD_B0_12               ALT2     Can be used for serial
                               LPUART1_RX                 GPIO_AD_B0_13               ALT2     downloader mode Refer to
                                                                                               Serial Downloader in
                                                                                               Reference Manual for more
                                                                                               information.
LPSPI           1              LPSPI1_SCK                 GPIO_SD_B0_00               ALT4     Serial NOR/EEPROM
                               LPSPI1_SDO                 GPIO_SD_B0_02               ALT4     connected to one of the LPSPI
                               LPSPI1_SDI                 GPIO_SD_B0_03               ALT4     ports can be used as a
                               LPSPI1_PCS0                GPIO_SD_B0_01               ALT4     recovery device.
                2              LPSPI2_SCK                 GPIO_SD_B1_07               ALT4
                               LPSPI2_SDO                 GPIO_SD_B1_08               ALT4     Refer to Recovery devices in
                               LPSPI2_SDI                 GPIO_SD_B1_09               ALT4     Reference Manual for more
                               LPSPI2_PCS0                GPIO_SD_B1_06               ALT4     information.
                3              LPSPI3_SCK                 GPIO_AD_B0_00               ALT7
                               LPSPI3_SDO                 GPIO_AD_B0_01               ALT7
                               LPSPI3_SDI                 GPIO_AD_B0_02               ALT7
                               LPSPI3_PCS0                GPIO_AD_B0_03               ALT7
                4              LPSPI4_SCK                 GPIO_B0_03                  ALT3     Note: recovery device boot is
                               LPSPI4_SDO                 GPIO_B0_02                  ALT3     disabled by default. Fuses
                               LPSPI4_SDI                 GPIO_B0_01                  ALT3     must be blown to enable and
                               LPSPI4_PCS0                GPIO_B0_00                  ALT3     configure this option.
SEMC NAND       N/A            SEMC_DATA00                GPIO_EMC_00                 ALT0     Parallel NAND flash connected
                               SEMC_DATA01                GPIO_EMC_01                 ALT0     to the SEMC is a primary boot
                               SEMC_DATA02                GPIO_EMC_02                 ALT0     option. Refer to Parallel NAND
                               SEMC_DATA03                GPIO_EMC_03                 ALT0     flash Boot over SEMC in
                               SEMC_DATA04                GPIO_EMC_04                 ALT0     Reference Manual for more
                               SEMC_DATA05                GPIO_EMC_05                 ALT0     information.
                               SEMC_DATA06                GPIO_EMC_06                 ALT0
                               SEMC_DATA07                GPIO_EMC_07                 ALT0     Note: By default SEMC_CSX0
                               SEMC_DATA08                GPIO_EMC_30                 ALT0     is used as the chip select.
                               SEMC_DATA09                GPIO_EMC_31                 ALT0     Other chip selects can be used,
                               SEMC_DATA10                GPIO_EMC_32                 ALT0     but fuses must be blown to
                               SEMC_DATA11                GPIO_EMC_33                 ALT0     select these configurations
                               SEMC_DATA12                GPIO_EMC_34                 ALT0     (GPIO overrides cannot be

        Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
NXP Semiconductors                                                                                                             13
```

## Strona 14

```text
Boot, reset, and miscellaneous

                                 SEMC_DATA13      GPIO_EMC_35            ALT0   used to configure this option).
                                 SEMC_DATA14      GPIO_EMC_36            ALT0
                                 SEMC_DATA15      GPIO_EMC_37            ALT0
                                 SEMC_ADDR09      GPIO_EMC_18            ALT0
                                 SEMC_ADDR11      GPIO_EMC_19            ALT0
                                 SEMC_ADDR12      GPIO_EMC_20            ALT0
                                 SEMC_BA1         GPIO_EMC_22            ALT0
                                 SEMC_RDY         GPIO_EMC_40            ALT0
                                 SEMC_CSX0        GPIO_EMC_41            ALT0
                                 SEMC_CSX1        GPIO_B0_00             ALT6
                                 SEMC_CSX2        GPIO_B0_01             ALT6
                                 SEMC_CSX3        GPIO_B0_02             ALT6
                                 SEMC_ADDR08      GPIO_EMC_17            ALT0
SEMC NOR         N/A             SEMC_DATA00      GPIO_EMC_00            ALT0   Parallel NOR flash connected
                                 SEMC_DATA01      GPIO_EMC_01            ALT0   to the SEMC is a primary boot
                                 SEMC_DATA02      GPIO_EMC_02            ALT0   option. Refer to Parallel NOR
                                 SEMC_DATA03      GPIO_EMC_03            ALT0   flash Boot over SEMC in
                                 SEMC_DATA04      GPIO_EMC_04            ALT0   Reference Manula for more
                                 SEMC_DATA05      GPIO_EMC_05            ALT0   information.
                                 SEMC_DATA06      GPIO_EMC_06            ALT0
                                 SEMC_DATA07      GPIO_EMC_07            ALT0   Note: By default SEMC_CSX0
                                 SEMC_DATA08      GPIO_EMC_30            ALT0   is used as the chip select.
                                 SEMC_DATA09      GPIO_EMC_31            ALT0   Other chip selects can be used,
                                 SEMC_DATA10      GPIO_EMC_32            ALT0   but fuses must be blown to
                                 SEMC_DATA11      GPIO_EMC_33            ALT0   select these configurations
                                 SEMC_DATA12      GPIO_EMC_34            ALT0   (GPIO overrides cannot be
                                 SEMC_DATA13      GPIO_EMC_35            ALT0   used to configure this option).
                                 SEMC_DATA14      GPIO_EMC_36            ALT0
                                 SEMC_DATA15      GPIO_EMC_37            ALT0
                                 SEMC_ADDR00      GPIO_EMC_09            ALT0
                                 SEMC_ADDR01      GPIO_EMC_10            ALT0
                                 SEMC_ADDR02      GPIO_EMC_11            ALT0
                                 SEMC_ADDR03      GPIO_EMC_12            ALT0
                                 SEMC_ADDR04      GPIO_EMC_13            ALT0
                                 SEMC_ADDR05      GPIO_EMC_14            ALT0
                                 SEMC_ADDR06      GPIO_EMC_15            ALT0
                                 SEMC_ADDR07      GPIO_EMC_16            ALT0
                                 SEMC_ADDR11      GPIO_EMC_19            ALT0
                                 SEMC_ADDR12      GPIO_EMC_20            ALT0
                                 SEMC_BA0         GPIO_EMC_21            ALT0
                                 SEMC_BA1         GPIO_EMC_22            ALT0
                                 SEMC_CSX0        GPIO_EMC_41            ALT0
                                 SEMC_CSX1        GPIO_B0_00             ALT6
                                 SEMC_CSX2        GPIO_B0_01             ALT6
                                 SEMC_CSX3        GPIO_B0_02             ALT6
                                 SEMC_ADDR08      GPIO_EMC_17            ALT0
SD               1               USDHC1_CD_B      GPIO_SD_B1_12          ALT6   eMMC/MMC or SD/eSD
                                 USDHC1_VSELECT   GPIO_B1_14             ALT6   connected to one of the
                                 USDHC1_RESET_B   GPIO_B1_15             ALT6   USDHC ports is a primary boot
                                 USDHC1_CMD       GPIO_SD_B0_00          ALT0   option. Refere to Expansion
                                 USDHC1_CLK       GPIO_SD_B0_01          ALT0   device in Reference Manual for
                                 USDHC1_DATA0     GPIO_SD_B0_02          ALT0   more information.
                                 USDHC1_DATA1     GPIO_SD_B0_03          ALT0
                                 USDHC1_DATA2     GPIO_SD_B0_04          ALT0
                                 USDHC1_DATA3     GPIO_SD_B0_05          ALT0
                 2               USDHC2_RESET_B   GPIO_SD_B1_06          ALT0
                                 USDHC2_CMD       GPIO_SD_B1_05          ALT0
                                 USDHC2_CLK       GPIO_SD_B1_04          ALT0
                                 USDHC2_DATA0     GPIO_SD_B1_03          ALT0

       Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
14                                                                                           NXP Semiconductors
```

## Strona 15

```text
                                                                                 Boot, reset, and miscellaneous

                          USDHC2_DATA1          GPIO_SD_B1_02           ALT0
                          USDHC2_DATA2          GPIO_SD_B1_01           ALT0
                          USDHC2_DATA3          GPIO_SD_B1_00           ALT0
                          USDHC2_DATA4          GPIO_SD_B1_08           ALT0
                          USDHC2_DATA5          GPIO_SD_B1_09           ALT0
                          USDHC2_DATA6          GPIO_SD_B1_10           ALT0
                          USDHC2_DATA7          GPIO_SD_B1_11           ALT0
FlexSPI NOR     1         FLEXSPI_B_DATA3       GPIO_SD_B1_00           ALT1   QSPI memory attached to
Flash - QSPI              FLEXSPI_B_DATA2       GPIO_SD_B1_01           ALT1   FlexSPI is a primary boot
                          FLEXSPI_B_DATA1       GPIO_SD_B1_02           ALT1   option. Refer to Serial NOR
                          FLEXSPI_B_DATA0       GPIO_SD_B1_03           ALT1   Flash Boot via FlexSPI in
                          FLEXSPI_B_SCLK        GPIO_SD_B1_01           ALT1   Reference Manual for more
                          FLEXSPI_B_DQS         GPIO_SD_B0_05           ALT4   information.The ROM will read
                          FLEXSPI_B_SS0_B       GPIO_SD_B0_04           ALT4   the 512-byte FlexSPI described
                          FLEXSPI_B_SS1_B       GPIO_SD_B0_01           ALT6   in FlexSPI Serial NOR Flash
                          FLEXSPI_A_DQS         GPIO_SD_B1_05           ALT1   Boot Operation in Reference
                          FLEXSPI_A_SS0_B       GPIO_SD_B1_06           ALT1   Manual using the non italicized
                                                                               pins.
                          FLEXSPI_A_SS1_B       GPIO_SD_B0_00           ALT6
                          FLEXSPI_A_SCLK        GPIO_SD_B1_07           ALT1
                          FLEXSPI_A_DATA0       GPIO_SD_B1_08           ALT1   Note: ROM can configure the
                          FLEXSPI_A_DATA1       GPIO_SD_B1_09           ALT1   italicized signals based on the
                          FLEXSPI_A_DATA2       GPIO_SD_B1_10           ALT1   FlexSPI NOR configuration
                          FLEXSPI_A_DATA3       GPIO_SD_B1_11           ALT1   parameters provided.
FlexSPI NOR     1         FLEXSPI_A_SS0_B       GPIO_AD_B1_15           ALT0   QSPI memory attached to
- QSPI - 2nd              FLEXSPI_A_SCLK        GPIO_AD_B1_14           ALT0   FlexSPI is a primary boot
Option                    FLEXSPI_A_DQS         GPIO_AD_B1_09           ALT0   option. Refer to Serial NOR
                          FLEXSPI_A_DATA0       GPIO_AD_B1_13           ALT0   Flash Boot via FlexSPI in
                          FLEXSPI_A_DATA1       GPIO_AD_B1_12           ALT0   Reference Manual for more
                          FLEXSPI_A_DATA2       GPIO_AD_B1_11           ALT0   information. The ROM will read
                          FLEXSPI_A_DATA3       GPIO_AD_B1_10           ALT0   the 512-byte FlexSPI NOR
                                                                               configuration parameters
                                                                               described in FlexSPI Serial
                                                                               NOR Flash Boot Operation
                                                                               Reference Manual using the
                                                                               non-italicized pins.

                                                                               Note: These pins are a
                                                                               secondary pinout option for
                                                                               FlexSPI serial NOR flash boot.
FlexSPI NOR     1         FLEXSPI_B_DATA3       GPIO_SD_B1_00           ALT1   Octal serial NOR flash memory
Flash - Octal             FLEXSPI_B_DATA2       GPIO_SD_B1_01           ALT1   attached to FlexSPI is a
                          FLEXSPI_B_DATA1       GPIO_SD_B1_02           ALT1   primary boot option. Refer
                          FLEXSPI_B_DATA0       GPIO_SD_B1_03           ALT1   to Serial NOR Flash Boot via
                          FLEXSPI_B_SCLK        GPIO_SD_B1_01           ALT1   FlexSPI in Reference Manual
                          FLEXSPI_B_DQS         GPIO_SD_B0_05           ALT4    for more information. The
                          FLEXSPI_B_SS0_B       GPIO_SD_B0_04           ALT4   ROM will read the 512-byte
                          FLEXSPI_B_SS1_B       GPIO_SD_B0_01           ALT6   FlexSPI NOR configuration
                          FLEXSPI_A_DQS         GPIO_SD_B1_05           ALT1   parameters described
                          FLEXSPI_A_SS0_B       GPIO_SD_B1_06           ALT1
                                                                               in FlexSPI Serial NOR Flash
                          FLEXSPI_A_SS1_B       GPIO_SD_B0_00           ALT6
                                                                               Boot Operation in Reference
                          FLEXSPI_A_SCLK        GPIO_SD_B1_07           ALT1
                          FLEXSPI_A_DATA0       GPIO_SD_B1_08           ALT1   Manual using the non-italicized
                          FLEXSPI_A_DATA1       GPIO_SD_B1_09           ALT1   pins
                          FLEXSPI_A_DATA2       GPIO_SD_B1_10           ALT1
                          FLEXSPI_A_DATA3       GPIO_SD_B1_11           ALT1   For 8-bit wide memories the
                                                                               FLEXSPI_B_DATA[3:0] pins
                                                                               are combined with the
                                                                               FLEXSPI_A_DATA[3:0] lines to

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
NXP Semiconductors                                                                                           15
```

## Strona 16

```text
Layout recommendations

                                                                                    get the full 8-bit port.

                                                                                    Note: ROM can configure the
                                                                                    italicized signals based on the
                                                                                    FlexSPI NOR configuration
                                                                                    parameters provided.
FlexSPI        1              FLEXSPI_A_DQS         GPIO_SD_B1_05           ALT1    Serial NAND memory attached
NAND Flash                    FLEXSPI_A_SS0_B       GPIO_SD_B1_06           ALT1    to FlexSPI is a primary boot
                              FLEXSPI_A_SCLK        GPIO_SD_B1_07           ALT1    option. Refer to Serial NAND
                              FLEXSPI_A_DATA0       GPIO_SD_B1_08           ALT1    Flash Boot over FlexSPI in
                              FLEXSPI_A_DATA1       GPIO_SD_B1_09           ALT1    Reference Manual for more
                              FLEXSPI_A_DATA2       GPIO_SD_B1_10           ALT1    information.
                              FLEXSPI_A_DATA3       GPIO_SD_B1_11           ALT1
FlexSPI        .              GPIO1_IO29            GPIO_AD_B1_13           ALT5    .
RESET

                                                     NOTE
                   ROM does not support boot from FLEXSPI_B port directly. ROM always
                   seeks a valid Flash Configuration Block from the FLEXSPI_A port and
                   then re-configures the FLEXSPI controller using the valid parameters in
                   the block read-out. This reconfiguration can include, but is not limited to,
                   FLEXSPI_B port support.

7. Layout recommendations

7.1. Stackup
A high-speed design requires a good stackup to have the right impedance for the critical traces.

                                       Figure 5. IMXRT1050-EVKB stackup

The constraints for the trace width depend on many factors, such as the board stackup and the associated
dielectric and copper thickness, required impedance, and required current (for power traces). The
stackup also determines the constraints for routing and spacing. Consider the following when designing
the stackup and selecting the material for your board:
        • The board stackup is critical for the high-speed signal quality.
        • Preplan the impedance of the critical traces.

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
16                                                                                                NXP Semiconductors
```

## Strona 17

```text
                                                                                      Layout recommendations

        •   The high-speed signals must have reference planes on adjacent layers to minimize crosstalk.
        •   The NXP reference design equals Isola FR4.
        •   The NXP validation boards equal Isola FR4.
        •   The recommended stackup is four layers, with the layer stack shown in Figure 5.The left-
            hand image shows the detail provided by NXP inside the fabrication detail as a part of the
            Gerber files. The right-hand side shows the solution suggested by the PCB fabrication
            company for the requirements. Figure 6 shows the IMXRT1050-EVKB PCB stackup
            implementation:

                           Figure 6. IMXRT1050-EVKB stackup implementation

7.2. Placement of bulk and decoupling capacitors
Place the small decoupling capacitors and the larger bulk capacitors on the bottom side of the CPU. The
0402 decoupling capacitors and the 0603 bulk capacitors must be placed as close as possible to the
power balls. Placing the decoupling capacitors close to the power balls is critical to minimize inductance
and ensure the high-speed transient current demand of the processor. The correct via size, trace width,
and trace space are critical to preserve the adequate routing space. The recommended geometry is as
follows:
        • For the BGA constraint area:
          — The via type is 14/8 mils, the trace width is 4 mils, and the trace space is 3.79 mils.
        • For the default area (except for the BGA):
          — The via type is 18/8 mils, the trace width is 5 mils, and the trace space is 7 mils.
          — The preferred BGA power-decoupling design layout is available at nxp.com.
          — Use the NXP design strategy for power and decoupling.

7.3. FlexSPI
FlexSPI is a flexible SPI (Serial Peripheral Interface) host controller which supports two SPI channels
and up to 4 external devices. Each channel supports Single/Dual/Quad/ Octal mode data transfer (1/2/4/8
bidirectional data lines). FlexSPI is the most commonly used external memory.
Please refer to section FlexSPI parameters from the datasheet, there are several sources for the internal
sample clock for FlexSPI read data:
• Dummy read strobe generated by FlexSPI controller and looped back internally
(FlexSPIn_MCR0[RXCLKSRC] = 0x0)
• Dummy read strobe generated by FlexSPI controller and looped back through the

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
NXP Semiconductors                                                                                          17
```

## Strona 18

```text
Layout recommendations

DQS pad (FlexSPIn_MCR0[RXCLKSRC] = 0x1)
• Read strobe provided by memory device and input from DQS pad
(FlexSPIn_MCR0[RXCLKSRC] = 0x3)
So for QSPI Flash without a DQS provided by the memory, only the option of FlexSPIn_MCR0[RXCLKSRC]
= 0x1 can achieve 133 MHz SDR R/W speed, and FlexSPI_DQS pin should be left floating.
For Octal Flash where a DQS signal is provided by the memory, need to use the option of
FlexSPIn_MCR0[RXCLKSRC] = 0x3 which can achieve 166 MHz DDR R/W, in such case
FlexSPI_DQS pin should be connected to the flash directly.

7.4. SDRAM
The SDRAM interface (running at up to 166 MHz) is one of the critical interfaces for the chip routing.
The controlled impedance for the single-ended traces must be 50 . Ideally, route all signals at the same
length as the EVK board. See the layout to route all signals at the same length (±50 mils).
The SDRAM routing must be separated into two groups: data and address/control. See the EVK layout
to separate all SDRAM signals into two groups:
        • SEMC_DQS signal line should be left floating.
        • All data lines and DM[x]
        • All address lines and control lines

For i.MX RT1050, the SDRAMs that SEMC can support need at least 9 column address lines and only 4
banks.
For i.MX RT1060, the SDRAMs that SEMC can support need at least 8 column address lines and both 2
and 4 banks.
For example:
ISSI_SDRAM_IS42S16100C1_6_5_x16_16Mb and WINBOND_SDRAM_x16_w9816g6ch_6_16Mb,
both two SDRAMs can be used on i.MX RT1060, but cannot be used on i.MX RT1050.
Because the IMXRT1050-EVKB is a 4-layer board design, both routing groups refer to the GND plane
for the impedance control. One group is routed at the top layer (the reference plane is the second layer),
while the other group is routed at the bottom layer (the reference plane is the third layer).

7.5. USB
Use these recommendations for the USB:
       • Route the high-speed clocks and the DP and DM differential pair first.
       • Route the DP and DM signals on the top (or bottom) layer of the board.
       • The trace width and spacing of the DP and DM signals must meet the differential impedance
           requirement of 90 Ω.
       • Route the traces over the continuous planes (power and ground):
           — They must not pass over any power/GND plane slots or anti-etch.

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
18                                                                                         NXP Semiconductors
```

## Strona 19

```text
                                                                                      Layout recommendations

            — When placing the connectors, make sure that the ground plane clearouts around each pin
                have ground continuity between all pins.
        •   Maintain the parallelism (skew-matched) between DP and DM, and match the overall
            differential length difference to less than 5 mils.
        •   Maintain the symmetric routing for each differential pair.
        •   Do not route the DP and DM traces under the oscillators or parallel to the clock traces
            (and/or data buses).
        •   Minimize the lengths of the high-speed signals that run parallel to the DP and DM pair.
        •   Keep the DP and DM traces as short as possible.
        •   Route the DP and DM signals with a minimum amount of corners. Use 45-degree turns
            instead of 90-degree turns.
        •   Avoid layer changes (vias) on the DP and DM signals. Do not create stubs or branches.
        •   Provide the ground return vias within a 50-mil distance from the signal layer-transition vias
            when transitioning between different reference ground planes.
        •   When the USB signals are not used, it is recommended that not to connect
            USB_OTG1_CHD_B, USB_OTG1_DN, USB_OTG1_DP, USB_OTG1_VBUS,
            USB_OTG2_DN, USB_OTG2_DP, USB_OTG2_VBUS pads.

7.6. High-speed signal routing recommendations
The following list provides recommendations for routing the traces for high-speed signals. Note that the
propagation delay and the impedance control must match to have a correct communication with the
devices.
       • The high-speed signals (SDRAM, RMII, Display, Hyperflash, SD card) must not cross gaps
          in the reference plane.
       • Avoid creating slots, voids, and splits in the reference planes. Review the via voids to ensure
          that they do not create splits (space out vias).
       • Provide the ground return vias within a 100-mil distance from the signal layer-transition vias
          when transitioning between different reference ground planes.
       • A solid GND plane must be directly under the crystal-associated components, and traces.
       • The clocks or strobes that are on the same layer need at least 2.5× spacing from the adjacent
          traces (2.5× height from the reference plane) to reduce crosstalk.
       • Provide the ground return vias within a 100-mil distance from the signal layer-transition vias
          when transitioning between different reference ground planes.
       • All synchronous modules must have the bus length matching and relative clock length
          control.
       • For the SD module interfaces:
          — Match the data, clock, and CMD trace lengths (length delta depends on the bus rates).
          — Follow similar SDRAM rules for data, address, and control as for the SD module
              interfaces.

      Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
NXP Semiconductors                                                                                       19
```

## Strona 20

```text
Revision history

         • For the RT1050/RT1060 SEMC module to support SDRAM, SEMC_DQS
           pin(GPIO_EMC_39) should be kept floating to achieve high-speed access.
         • For the RT1050/RT1060 FlexSPI module to support QSPI flash, FlexSPI_DQS
           pin(GPIO_SD_B1_05) should be kept floating to achieve high-speed access.

8. Revision history
Table summarizes the changes done to this document since the initial release.
                                          Table 12.    Revision history
  Revision number       Date                                   Substantive changes
          0            08/2018   Initial release
          1            01/2019   Updated Section 7.6, “High-speed signal routing recommendations”.
          2            02/2019   Updated Section 7.6, “High-speed signal routing recommendations”.
          3            07/2019   Added FlexSPI section, updated 0able 11,”Rom Bootloader Peripheral PinMux” and
                                 other updates.
          4            10/2019   Updated Section 1, 5 and 7.4

       Hardware Development Guide for the MIMXRT1050/MIMXRT1060 Applications Processor, Rev., 10/2019
20                                                                                               NXP Semiconductors
```

## Strona 21

_(strona bez tekstu — tylko grafika)_

## Strona 22

```text
How to Reach Us:   Information in this document is provided solely to enable system and software
                   implementers to use NXP products. There are no express or implied copyright licenses
Home Page:
                   granted hereunder to design or fabricate any integrated circuits based on the
nxp.com
                   information in this document. NXP reserves the right to make changes without further
Web Support:       notice to any products herein.
nxp.com/support
                   NXP makes no warranty, representation, or guarantee regarding the suitability of its
                   products for any particular purpose, nor does NXP assume any liability arising out of
                   the application or use of any product or circuit, and specifically disclaims any and all
                   liability, including without limitation consequential or incidental damages. “Typical”
                   parameters that may be provided in NXP data sheets and/or specifications can and do
                   vary in different applications, and actual performance may vary over time. All operating
                   parameters, including “typicals,” must be validated for each customer application by
                   customer’s technical experts. NXP does not convey any license under its patent rights
                   nor the rights of others. NXP sells products pursuant to standard terms and conditions
                   of sale, which can be found at the following address:
                   nxp.com/SalesTermsandConditions.

                   While NXP has implemented advanced security features, all products may be subject to
                   unidentified vulnerabilities. Customers are responsible for the design and operation of
                   their applications and products to reduce the effect of these vulnerabilities on
                   customer’s applications and products, and NXP accepts no liability for any vulnerability
                   that is discovered. Customers should implement appropriate design and operating
                   safeguards to minimize the risks associated with their applications and products.

                   NXP, the NXP logo, NXP SECURE CONNECTIONS FOR A SMARTER WORLD,
                   COOLFLUX, EMBRACE, GREENCHIP, HITAG, I2C BUS, ICODE, JCOP, LIFE VIBES,
                   MIFARE, MIFARE CLASSIC, MIFARE DESFire, MIFARE PLUS, MIFARE FLEX,
                   MANTIS, MIFARE ULTRALIGHT, MIFARE4MOBILE, MIGLO, NTAG, ROADLINK,
                   SMARTLX, SMARTMX, STARPLUG, TOPFET, TRENCHMOS, UCODE, Freescale, the
                   Freescale logo, AltiVec, C 5, CodeTEST, CodeWarrior, ColdFire, ColdFire+, C Ware,
                   the Energy Efficient Solutions logo, Kinetis, Layerscape, MagniV, mobileGT, PEG,
                   PowerQUICC, Processor Expert, QorIQ, QorIQ Qonverge, Ready Play, SafeAssure, the
                   SafeAssure logo, StarCore, Symphony, VortiQa, Vybrid, Airfast, BeeKit, BeeStack,
                   CoreNet, Flexis, MXC, Platform in a Package, QUICC Engine, SMARTMOS, Tower,
                   TurboLink, and UMEMS are trademarks of NXP B.V. All other product or service names
                   are the property of their respective owners. Arm, AMBA, Arm Powered, Artisan, Cortex,
                   Jazelle, Keil, SecurCore, Thumb, TrustZone, and μVision are registered trademarks of
                   Arm Limited (or its subsidiaries) in the EU and/or elsewhere. Arm7, Arm9, Arm11,
                   big.LITTLE, CoreLink, CoreSight, DesignStart, Mali, Mbed, NEON, POP, Sensinode,
                   Socrates, ULINK and Versatile are trademarks of Arm Limited (or its subsidiaries) in the
                   EU and/or elsewhere. All rights reserved. Oracle and Java are registered trademarks of
                   Oracle and/or its affiliates. The Power Architecture and Power.org word marks and the
                   Power and Power.org logos and related marks are trademarks and service marks
                   licensed by Power.org.

                   © 2018-2019 NXP B.V.
                                            Document Number: MIMXRT105060HDUG
                                                                          Rev.4
                                                                        10/2019
```

