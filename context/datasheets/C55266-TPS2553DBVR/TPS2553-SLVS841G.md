# TPS2552/TPS2553 — karta katalogowa SLVS841G (TI)

Pełny tekst dokumentu przeniesiony do workspace, żeby nie sięgać do PDF-a.

| Pole | Wartość |
|---|---|
| Źródło | https://www.ti.com/lit/ds/symlink/tps2553.pdf |
| Tytuł w metadanych | TPS255xx Precision Adjustable Current-Limited Power-Distribution Switches datasheet (Rev. G) |
| Strony | 43 |
| SHA-256 PDF | `4ae6939ad1f5689495403495173f78888bc8fd9a6335d4be024195adfcae8006` |
| Konwersja | `pdftotext -layout` (poppler), 2026-11-21, stopki prawne usunięte |

> **Ograniczenia konwersji:** rysunki, schematy, wykresy i rysunki obudów nie są przeniesione — zostają tylko ich podpisy i teksty osadzone w grafice, jeśli były tekstem. Tabele są w układzie kolumn z PDF-a; komórki wieloliniowe bywają rozbite na kilka wierszy. Wzory mogą być zniekształcone. Przy liczbie krytycznej sprawdzić stronę w PDF-ie.

## Strona 1

```text
                                                                                                                   TPS2552, TPS2552-1, TPS2553, TPS2553-1
                                                                                                              SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

      TPS255xx Precision Adjustable Current-Limited Power-Distribution Switches
1 Features                                                                             3 Description
•   Up to 1.5A maximum load current                                                    The TPS255x and TPS255x-1 power-distribution
•   ±6% current-limit accuracy at 1.7A (Typical)                                       switches are intended for applications where precision
•   Meets USB current-limiting requirements                                            current limiting is required or heavy capacitive loads
•   Backwards compatible with TPS2550 and                                              and short circuits are encountered and provide up to
    TPS2551                                                                            1.5A of continuous load current. These devices offer
•   Adjustable Current Limit: 75mA to 1700mA                                           a programmable current-limit threshold from 75mA
    (Typical)                                                                          to 1.7A (typical) through an external resistor. Current-
•   Constant-current (TPS255x) and latch-off                                           limit accuracy as tight as ±6% can be achieved at
    (TPS255x-1) versions                                                               the higher current-limit settings. The power-switch
•   Fast overcurrent response - 2µs (Typical)                                          rise and fall times are controlled to minimize current
•   85mΩ high-side MOSFET (DBV package)                                                surges during turnon and turnoff.
•   100mΩ high-side MOSFET (DRV package)
                                                                                       TPS255x devices limit the output current to a
•   Reverse input-output voltage protection
                                                                                       safe level by using a constant-current mode
•   Operating range: 2.5V to 6.5V
                                                                                       when the output load exceeds the current-limit
•   Built-in soft start
                                                                                       threshold. TPS255x-1 devices provide circuit breaker
•   TPS25530-1 additional features:
                                                                                       functionality by latching off the power switch during
    – Quick Output Discharge (QOD)                                                     overcurrent or reverse-voltage situations. An internal
    – 2.5A continuous current in DRV package                                           reverse-voltage comparator disables the power-switch
    – ±6% current-limit accuracy at 2.64A (Typical)                                    when the output voltage is driven higher than the input
•   15kV ESD protection per IEC 61000-4-2 (with                                        to protect devices on the input side of the switch.
    external capacitance)                                                              The FAULT output asserts low during overcurrent and
•   Safety-related certifications:                                                     reverse-voltage conditions.
    – UL listed – File No. E169910                                                     The TPS25530-1 devices have an integrated quick
    – NEMKO IEC60950-1-am1 ed2.0                                                       output discharge path when the switch is turned off,
•   See the Load switches portfolio                                                    pulling the output down to ground. The current limit
                                                                                       range is also extended to 2.64A (typical) with the
2 Applications                                                                         10kΩ ILIM setting for this device.
•   USB ports and hubs                                                                                                  Package Information
•   Digital TVs                                                                              PART NUMBER                             PACKAGE(1)    PACKAGE SIZE(2)
•   Set-top boxes                                                                                                              SOT-23 (6)         2.90mm × 1.60mm
•   VOIP phones                                                                        TPS2552
                                                                                                                               WSON (6)           2.00mm × 2.00mm
                                                                                                                               SOT-23 (6)         2.90mm × 1.60mm
                                                                                       TPS2553
                                                                                                                               WSON (6)           2.00mm × 2.00mm

                                                                                       (1)      For all available packages, see the orderable addendum at
                                                                                                the end of the datasheet
                                                                                       (2)      The package size (length × width) is a nominal value and
                                                                                                includes pins, where applicable
                                                                       TPS2552/53
                                           5V USB        0.1 mF                                    USB Data             USB
                                             Input                IN           OUT                                      Port
                                                RFAULT
                                                100 kW
                                                                                                     120 mF
                                                                                ILIM
                                       Fault Signal               FAULT                  RILIM
                                                                                         20 kW    USB requirement only*
                                     Control Signal               EN           GND
                                                                                             *USB requirement that downstream
                                                                       Power Pad             facing ports are bypassed with at least
                                                                                             120 mF per hub

                                                              Typical Application

     An IMPORTANT NOTICE at the end of this data sheet addresses availability, warranty, changes, use in safety-critical applications,
     intellectual property matters and other important disclaimers. PRODUCTION DATA.
```

## Strona 2

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                                                                  www.ti.com

                                                                        Table of Contents
1 Features............................................................................1     8.4 Device Functional Modes..........................................16
2 Applications..................................................................... 1       8.5 Programming............................................................ 16
3 Description.......................................................................1     9 Application and Implementation.................................. 18
4 Device Comparison Table...............................................3                   9.1 Application Information............................................. 18
5 Pin Configuration and Functions...................................4                       9.2 Typical Applications.................................................. 18
6 Specifications.................................................................. 5        9.3 Power Supply Recommendations.............................24
  6.1 Absolute Maximum Ratings........................................ 5                    9.4 Layout....................................................................... 25
  6.2 ESD Ratings............................................................... 5        10 Device and Documentation Support..........................27
  6.3 Recommended Operating Conditions.........................5                            10.1 Device Support....................................................... 27
  6.4 Thermal Information....................................................6              10.2 Receiving Notification of Documentation Updates..27
  6.5 Electrical Characteristics.............................................6              10.3 Support Resources................................................. 27
  6.6 Typical Characteristics................................................ 8             10.4 Trademarks............................................................. 27
7 Parameter Measurement Information.......................... 12                            10.5 Electrostatic Discharge Caution..............................27
8 Detailed Description......................................................14              10.6 Glossary..................................................................27
  8.1 Overview................................................................... 14      11 Revision History.......................................................... 27
  8.2 Functional Block Diagram......................................... 14                12 Mechanical, Packaging, and Orderable
  8.3 Feature Description...................................................14              Information.................................................................... 28
```

## Strona 3

```text
                                                                                          TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                             SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

4 Device Comparison Table
                                                  Table 4-1. TPS255xx Device Comparison
                                                                                        Product Safety Certifications
                                         Overcurrent    Quick Output
       Device              Enable           Fault        Discharge                                                     Eurofins MET
                                                                                             UL Certifications
                                          Response         (QOD)     Certified RILIM Range                              Certifications
                                                                                              (Issuance Year)
                                                                                                                      (Issuance Year)
   TPS2552DxVx           Active low        Auto retry        No
                                                                                                UL Recognized       CB Certified (2023)
  TPS2552DxVx-1          Active low        Latch off         No                                                     IEC 62368-1:2018
                                                                          20kΩ to 210kΩ       UL 2367 Reference:
   TPS2553DxVx           Active high       Auto retry        No                                                    Reference: US-2406-
                                                                                              E169910-20090213     MET EN 124880M0A0
  TPS2553DxVx-1          Active high       Latch off         No                                  CB Certified
 TPS25530DxVx-1                                                                                  IEC 62368-1
          (1)            Active high       Latch off        Yes           10kΩ to 210kΩ                                     N/A

(1)    Product safety certifications for TPS25530DxVx-1 are pending.
```

## Strona 4

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                                       www.ti.com

5 Pin Configuration and Functions

                           IN        1        6    OUT                                            OUT     1     6 IN
                         GND         2        5    ILIM                                           ILIM    2 PAD 5 GND
                          EN         3        4    FAULT                                        FAULT     3     4 EN

           EN = Active Low for the TPS2552                                     EN = Active Low for the TPS2552
           EN = Active High for the TPS2553                                    EN = Active High for the TPS2553
           Add –1 to part number for latch-off version                         Add –1 to part number for latch-off version
           Add 0 to part number for QOD version                                Add 0 to part number for QOD version

         Figure 5-1. TPS255x DBV Package 6-Pin SOT-23                        Figure 5-2. TPS255x DRV Package 6-Pin WSON
                           Top View                                                            Top View

                                                               Table 5-1. Pin Functions
                                         PIN
                                   TPS2552                     TPS2553       TYPE(1)                        DESCRIPTION
          NAME
                         SOT-23          WSON         SOT-23        WSON
    EN                      3                 4          —               —       I     Enable input, logic low turns on power switch
    EN                      —                —             3             4       I     Enable input, logic high turns on power switch
                                                                                       Active-low open-drain output, asserted during
    FAULT                   4                 3            4             3      O      overcurrent, overtemperature, or reverse-voltage
                                                                                       conditions.
    GND                     2                 5            2             5      —      Ground connection; connect externally to PowerPAD™
                                                                                       External resistor used to set current-limit threshold;
    ILIM                    5                 2            5             2      O      recommended 15kΩ ≤ RILIM ≤ 232kΩ.
                                                                                       TPS25530-1: 10kΩ ≤ RILIM ≤ 232kΩ.
                                                                                       Input voltage; connect a 0.1µF or greater ceramic
    IN                      1                 6            1             6       I     capacitor from IN to GND as close to the IC as
                                                                                       possible.
    OUT                     6                 1            6             1      O      Power-switch output
                                                                                       Internally connected to GND; used to heat-sink the part
    PowerPAD                —                PAD         —           PAD        —      to the circuit board traces. Connect PowerPAD to GND
                                                                                       pin externally.

(1)        I = input, O = output

Add –1 for Latch-Off version
Add 0 to part number for QOD version
```

## Strona 5

```text
                                                                                            TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                               SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

6 Specifications
6.1 Absolute Maximum Ratings
over operating free-air temperature range (unless otherwise noted) (1)(2)
                                                                                                           MIN             MAX          UNIT
         Voltage range on IN, OUT, EN or EN, ILIM, FAULT                                                   –0.3              7            V
         Voltage range from IN to OUT                                                                      –7                7            V
 IO      Continuous output current                                                                          Internally Limited
         Continuous total power dissipation                                                         See the Thermal Information
         Continuous FAULT sink current                                                                      0               25           mA
         ILIM source current                                                                                0                1           mA
 TJ      Maximum junction temperature                                                                      –40              150          °C
 Tstg Storage temperature                                                                                  –65              150          °C

(1)      Operation outside the Absolute Maximum Ratings may cause permanent device damage. Absolute Maximum Ratings do not imply
         functional operation of the device at these or any other conditions beyond those listed under Recommended Operating Conditions.
         If used outside the Recommended Operating Conditions but within the Absolute Maximum Ratings, the device may not be fully
         functional, and this may affect device reliability, functionality, performance, and shorten the device lifetime.
(2)      Voltages are referenced to GND unless otherwise noted.

6.2 ESD Ratings
                                                                                                                        VALUE           UNIT
                                          Human body model (HBM), per ANSI/ESDA/JEDEC JS-001(1)                         ±2000
                                          Charged device model (CDM), per JEDEC specification JESD22-
                                                                                                                         ±500
 V(ESD)      Electrostatic discharge      C101(2)                                                                                        V
                                          IEC 61000-4-2 contact discharge(3)                                            ±8000
                                          IEC 61000-4-2 air-gap discharge(3)                                            ±15000

(1)      JEDEC document JEP155 states that 500V HBM allows safe manufacturing with a standard ESD control process.
(2)      JEDEC document JEP157 states that 250V CDM allows safe manufacturing with a standard ESD control process.
(3)      Surges per EN61000-4-2. 1999 applied to output terminals of EVM. These are passing test levels, not failure threshold.

6.3 Recommended Operating Conditions
over operating free-air temperature range (unless otherwise noted)
                                                                                                    MIN           NOM            MAX    UNIT
 VIN            Input voltage, IN                                                                    2.5                          6.5    V
 VEN            Enable voltage             TPS2552/52-1                                               0                           6.5    V
 VEN            Enable voltage             TPS2553/53-1                                               0                           6.5    V
 VIH            High-level input voltage on EN or EN                                                 1.1
                                                                                                                                         V
 VIL            Low-level input voltage on EN or EN                                                                              0.66
 IOUT                                      -40°C ≤ TJ ≤ 125°C                                                                     1.2    A
                Continuous output
 IOUT                                      -40°C ≤ TJ ≤ 105°C                                                                     1.5    A
                current, OUT
 IOUT                                      TPS25530-1 (DRV), -40°C ≤ TJ ≤ 105°C                                                   2.5    A
 RILIM          Current-limit threshold resistor range (nominal 1%) from ILIM to GND                 15                           232   kΩ
 RILIM          Current-limit threshold    TPS25530-1                                                10                           232   kΩ
 IO             Continuous FAULT sink current                                                         0                            10   mA
                Input de-coupling capacitance, IN to GND                                             0.1                                µF
```

## Strona 6

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                                              www.ti.com

over operating free-air temperature range (unless otherwise noted)
                                                                                                        MIN            NOM            MAX       UNIT
                                               IOUT ≤ 1.2A                                              -40                            125
                    Operating virtual
    TJ                                         IOUT ≤ 1.5A                                              -40                            105          °C
                    junction temperature(1)
                                               IOUT ≤ 2.5A, TPS25530-1 (DRV)                            -40                            105

(1)        See Section 9.3.3 for details on how to calculate maximum junction temperature for specific applications and packages.

6.4 Thermal Information
                                                                                     TPS2552                          TPS2553
                          THERMAL METRIC(1)                               DBV (SOT-23)     DRV (WSON) DBV (SOT-23) DRV (WSON)                   UNIT
                                                                             6 PINS            6 PINS      6 PINS            6 PINS
    RθJA        Junction-to-ambient thermal resistance                       182.6              72          182.6                72             °C/W
    Rθ
                Junction-to-case (top) thermal resistance                    122.2              85.3        122.2               85.3            °C/W
    JC(top)

    RθJB        Junction-to-board thermal resistance                          29.4              41.3          29.4              41.3            °C/W
    ψJT         Junction-to-top characterization parameter                    20.8              1.7           20.8               1.7            °C/W
    ψJB         Junction-to-board characterization parameter                  28.9              41.7          28.9              41.7            °C/W
    Rθ
                Junction-to-case (bottom) thermal resistance                   —                11.1          —                 11.1            °C/W
    JC(bot)

(1)        For more information about traditional and new thermal metrics, see the Semiconductor and IC Package Thermal Metrics application
           note.

6.5 Electrical Characteristics
over recommended operating conditions, VEN = 0V, or VEN = VIN, RFAULT = 10kΩ (unless otherwise noted)
                  PARAMETER                                       TEST CONDITIONS                                    MIN     TYP             MAX UNIT
    POWER SWITCH
                                              DBV package, TJ = 25°C                                                             85           95     mΩ
                                           DBV package, –40°C ≤ TJ ≤125°C                                                                    135     mΩ
                   Static drain-source on-
    rDS(on)                                DRV package, TJ = 25°C                                                               100          115     mΩ
                   state resistance
                                           DRV package, –40°C ≤ TJ ≤105°C                                                                    140     mΩ
                                              DRV package, –40°C ≤ TJ ≤125°C                                                                 150     mΩ

                                              CL = 1µF, RL = 100Ω, (see       VIN = 6.5V                                        1.1           1.5    ms
    tr             Rise time, output
                                              Figure 7-2)                     VIN = 2.5V                                        0.7            1     ms

                                              CL = 1µF, RL = 100Ω, (see       VIN = 6.5V                              0.2                     0.5    ms
    tf             Fall time, output
                                              Figure 7-2)                     VIN = 2.5V                              0.2                     0.5    ms
    ENABLE INPUT EN OR EN
                   Enable pin turn on/off
                                                                                                                     0.66                     1.1        V
                   threshold
    IEN            Input current              VEN = 0V or 6.5V, VEN = 0V or 6.5V                                     -0.5                     0.5    µA
    ton            Turnon time                CL = 1µF, RL = 100Ω, (see Figure 7-2)                                                            3     ms
    toff           Turnoff time               CL = 1µF, RL = 100Ω, (see Figure 7-2)                                                            3     ms
    CURRENT LIMIT
```

## Strona 7

```text
                                                                                             TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                               SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

over recommended operating conditions, VEN = 0V, or VEN = VIN, RFAULT = 10kΩ (unless otherwise noted)
            PARAMETER                                        TEST CONDITIONS                              MIN      TYP     MAX UNIT
                                        RILIM = 10kΩ, TPS25530-1       –40°C ≤ TJ ≤ 125°C                2510     2640     2800
                                        RILIM = 15kΩ, –40°C ≤ TJ ≤105°C                                  1610     1700     1800
              Current-limit threshold                                  TJ = 25°C                         1215     1295     1375
              (Maximum DC output        RILIM = 20kΩ
              current IOUT delivered                                   –40°C ≤ TJ ≤ 125°C                1200     1295     1375
 IOS                                                                                                                                mA
              to load) and Short-                                      TJ = 25°C                          490      520       550
              circuit current, OUT      RILIM = 49.9kΩ
              connected to GND                                         –40°C ≤ TJ ≤ 125°C                 475      520       565
                                        RILIM = 210kΩ                                                     110      130       150
                                        ILIM shorted to IN                                                 50       75       100
              Response time to short
 tIOS                                VIN = 5V (see Figure 7-3)                                                       2              µs
              circuit
 REVERSE-VOLTAGE PROTECTION
              Reverse-voltage
              comparator trip point                                                                        95      135       190    mV
              (VOUT – VIN)
              Time from reverse-
              voltage condition         VIN = 5V                                                            3        5         7    ms
              to MOSFET turn off
 SUPPLY CURRENT
              Supply current, low-
 IIN_off                                VIN = 6.5V, No load on OUT, VEN = 6.5V or VEN = 0V                          0.1        1    µA
              level output
                                                                       RILIM = 10kΩ, TPS25530-1                    140       170    µA
              Supply current, high-
 IIN_on                                 VIN = 6.5V, No load on OUT     RILIM = 20kΩ                                120       150    µA
              level output
                                                                       RILIM = 210kΩ                               100       130    µA
              Reverse leakage
 IREV                                   VOUT = 6.5V, VIN = 0V          TJ = 25°C                                   0.01        1    µA
              current
 UNDERVOLTAGE LOCKOUT
              Low-level input
 UVLO                                   VIN rising                                                                 2.35     2.45    V
              voltage, IN
              Hysteresis, IN            TJ = 25°C                                                                   25              mV
 FAULT FLAG
              Output low voltage,
 VOL                                    I/FAULT = 1mA                                                                        180    mV
              FAULT
              Off-state leakage         V/FAULT = 6.5V                                                                         1    µA
                                        FAULT assertion or de-assertion due to overcurrent condition        3       7.5       11    ms
              FAULT deglitch            FAULT assertion or de-assertion due to reverse-voltage
                                                                                                            2        4         7    ms
                                        condition
 THERMAL SHUTDOWN
              Thermal shutdown
                                                                                                          155                       °C
              threshold
              Thermal shutdown
              threshold in                                                                                135                       °C
              current-limit
              Hysteresis                                                                                            10              °C
 QUICK OUTPUT DISCHARGE (OUT)
              Quick Output              VEN = 0V, IOUT = 1mA, TJ =
 RQOD                                                                  VIN = 3.3V                                   33              Ω
              Discharge Resistance      25°C
```

## Strona 8

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                         www.ti.com

6.6 Typical Characteristics

            Figure 6-1. Turnon Delay and Rise Time                         Figure 6-2. Turnoff Delay and Fall Time

          Figure 6-3. Device Enabled into Short-Circuit           Figure 6-4. Full-Load to Short-Circuit Transient Response

    Figure 6-5. Short-Circuit to Full-Load Recovery Response      Figure 6-6. No-Load to Short-Circuit Transient Response
```

## Strona 9

```text
                                                                                                                           TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                                                              SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

6.6 Typical Characteristics (continued)

      Figure 6-7. Short-Circuit to No-Load Recovery Response                                                   Figure 6-8. No Load to 1Ω Transient Response

           Figure 6-9. 1Ω to No Load Transient Response                     Figure 6-10. Reverse-Voltage Protection Response
                                                                                                               2.40

                                                                                                               2.39     RILIM = 20 kW

                                                                                                               2.38

                                                                             UVLO - Undervoltage Lockout - V
                                                                                                               2.37

                                                                                                               2.36                 UVLO Rising

                                                                                                               2.35

                                                                                                               2.34
                                                                                                                                          UVLO Falling
                                                                                                               2.33

                                                                                                               2.32

                                                                                                               2.31

                                                                                                               2.30
                                                                                                                  -50               0                 50                 100   150
                                                                                                                                        TJ - Junction Temperature - °C

                                                                                                          Figure 6-12. UVLO – Undervoltage Lockout – V
          Figure 6-11. Reverse-Voltage Protection Recovery
```

## Strona 10

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                                                                                                                                                                                                                                                                                  www.ti.com

6.6 Typical Characteristics (continued)
                                                                            0.40                                                                                                                                                                                         150
                                                                                         RILIM = 20 kW
                                                                                                                                                                                                                                                                                               RILIM = 20 kW                VIN = 6.5 V
                                                                            0.36                                                                                                                                                                                         135                                                                 VIN = 5 V

             IIN - Supply Current, Output Disabled - mA                                                                                                                                IIN - Supply Current, Output Enabled - mA
                                                                            0.32                                                                                                                                                                                         120

                                                                            0.28                                                                                                                                                                                         105

                                                                            0.24                                                                                                                                                                                                      90

                                                                            0.20                                                    VIN = 6.5 V                                                                                                                                       75                                                               VIN = 3.3 V
                                                                                                                                                                                                                                                                                                                                      VIN = 2.5 V
                                                                            0.16                                                                                                                                                                                                      60

                                                                            0.12                                                                                                                                                                                                      45

                                                                            0.08                                                                                                                                                                                                      30
                                                                                                                                                       VIN = 2.5 V
                                                                            0.04                                                                                                                                                                                                      15

                                                                                 0                                                                                                                                                                                                     0
                                                                                 -50                      0                   50                     100                150                                                                                                            -50                      0                   50                         100                150
                                                                                                                TJ - Junction Temperature - °C                                                                                                                                                                        TJ - Junction Temperature - °C

       Figure 6-13. IIN – Supply Current, Output Disabled – µA                                                                                                                       Figure 6-14. IIN – Supply Current, Output Enabled – µA
                                                                            20                                                                                                                                                                                                        150

                                                                                                                                                                                                                             rDS(on) - Static Drain-Source On-State Resistance - mW
                                                                                     VIN = 5 V,
                                                                            18
                                                                                     RILIM = 20 kW,
                                                                                                                                                                                                                                                                                      125                           DRV Package
                                                                            16       TA = 25°C

          Current Limit Response - ms
                                                                            14                                                                                                                                                                                                        100

                                                                            12                                                                                                                                                                                                                                                                      DBV Package
                                                                                                                                                                                                                                                                                       75
                                                                            10

                                                                             8                                                                                                                                                                                                         50

                                                                             6
                                                                                                                                                                                                                                                                                       25
                                                                             4

                                                                             2
                                                                                                                                                                                                                                                                                           0
                                                                                                                                                                                                                                                                                           -50                  0                    50                     100                  150
                                                                             0                                                                                                                                                                                                                                         TJ - Junction Temperature - °C
                                                                                 0                       1.5                  3                      4.5                      6
                                                                                                                       Peak Current - A
                                                                                                                                                                                     Figure 6-16. MOSFET rDS(on) Vs. Junction Temperature
                                                                                 Figure 6-15. Current Limit Response – µs
                                                                            1400                                                                                                                                                                                    150
                                                                            1300                                                                                                                                                                                    140

                                                                            1200                                                                                                                                                                                    130

                                   IDS - Static Drain-Source Current - mA                                                                                                                IDS - Static Drain-Source Current - mA
                                                                            1100                          TA = -40°C                                                                                                                                                120
                                                                                                                                                                                                                                                                       110                        TA = -40°C              TA = 25°C
                                                                            1000
                                                                                                          TA = 25°C                                                                                                                                                                                                                                 TA = 125°C
                                                                             900                                                                                                                                                                                    100

                                                                             800                         TA = 125°C                                                                                                                                                                   90

                                                                             700                                                                                                                                                                                                      80

                                                                             600
                                                                                                                                                                                                                                                                                      70
                                                                                                                                                                                                                                                                                      60
                                                                             500
                                                                                                                                                                                                                                                                                      50
                                                                             400
                                                                                                                                                                                                                                                                                      40
                                                                             300
                                                                                                                                                                                                                                                                                      30
                                                                             200                                                                       VIN = 6.5 V,
                                                                                                                                                                                                                                                                                      20                                                                       VIN = 6.5 V,
                                                                             100                                                                       RILIM = 20 kW
                                                                                                                                                                                                                                                                                                                                                               RILIM = 200 kW
                                                                                                                                                                                                                                                                                      10
                                                                                 0
                                                                                     0       100    200        300     400    500      600     700     800     900     1000                                                                                                            0
                                                                                                                     VIN - VOUT - 100 mV/div                                                                                                                                               0      100     200       300      400    500      600         700         800   900   1000
                                                                                                                                                                                                                                                                                                                           VIN - VOUT - 100 mV/div
     Figure 6-17. Switch Current Vs. Drain-Source Voltage Across
                                                                                                                                                                                  Figure 6-18. Switch Current Vs. Drain-Source Voltage Across
                               Switch
                                                                                                                                                                                                            Switch
```

## Strona 11

```text
                                                                                                              TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                                               SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

6.6 Typical Characteristics (continued)
                                                              50
                                                                                                                -40C
                                                              45                                                25C
                                                                                                                125C

                                                              40

                                         QOD Resistance (W)
                                                              35

                                                              30

                                                              25

                                                              20

                                                              15
                                                                2.5     3    3.5    4      4.5      5   5.5     6   6.5
                                                                                    Input Voltage (V)
                                                                   Figure 6-19. QOD Resistance Vs. Input Voltage
```

## Strona 12

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                                          www.ti.com

7 Parameter Measurement Information
                                                                    TPS2552
                                          VIN       10mF
                                                                                                          VOUT
                                                             IN                  OUT

                                        R
                                          FAULT
                                                                                                          150mF
                                                                                 ILIM
                               Fault Signal                  FAULT
                           Control Signal                    EN                  GND

                                                                    Power Pad

                             Figure 7-1. Typical Characteristics Reference Schematic

                            OUT
                                                                                   tr                                      tf
                                                  RL         CL
                                                                          VOUT                  90%           90%
                                                                                              10%                 10%

                                              TEST CIRCUIT

            VEN          50%                50%                              VEN               50%              50%
                                                                                                                          toff
                  ton                                        toff                       ton                                       toff
                                  90%                                                                 90%
          VOUT                                                              VOUT
                                                    10%                                                                 10%

                                                         VOLTAGE WAVEFORMS

                                    Figure 7-2. Test Circuit and Voltage Waveforms

                                                                    IOS

                                                  IOUT

                                                    tIOS

                               Figure 7-3. Response Time to Short-Circuit Waveform
```

## Strona 13

```text
                                                                                      TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                          SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

                                                       Decreasing
                                                       Load Resistance

                                       VOUT

                                                                                   Decreasing
                                                                                   Load Resistance

                                                                                          IOUT

                                                                     IOS

                                     Figure 7-4. Output Voltage vs Current-Limit Threshold
```

## Strona 14

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                                             www.ti.com

8 Detailed Description
8.1 Overview
The TPS255x and TPS255x-1 are current-limited, power-distribution switches using N-channel MOSFETs for
applications where short circuits or heavy capacitive loads are encountered and provide up to 1.5A of continuous
load current. These devices allow the user to program the current-limit threshold from 75mA to 1.7A (typical)
through an external resistor. Additional device shutdown features include overtemperature protection and
reverse-voltage protection. The device incorporates an internal charge pump and gate drive circuitry necessary
to drive the N-channel MOSFET. The charge pump supplies power to the driver circuit and provides the
necessary voltage to pull the gate of the MOSFET above the source. The charge pump operates from input
voltages as low as 2.5V and requires little supply current. The driver controls the gate voltage of the power
switch. The driver incorporates circuitry that controls the rise and fall times of the output voltage. This is done
to limit large current and voltage surges and provides built-in soft-start functionality. There are two device
families that handle overcurrent situations differently. The TPS255x family enters constant-current mode while
the TPS255x-1 family latches off when the load exceeds the current-limit threshold.
The TPS25530-1 devices have an integrated quick output discharge path when the switch is turned off, pulling
the output down to ground. For these devices, the current limit range is also extended to 2.64A (typical) at the
10kΩ ILIM setting, with a maximum continuous current of 2.5A.
8.2 Functional Block Diagram
                                                                        –                           Reverse
                                                                                                    Voltage
                                                                        +                          Comparator

                      IN                                                       CS                                           OUT
                                                                    Current              4ms
                                                                    Sense
                                        Charge                                          Deglitch
                                        Pump                                                           Quick
                                                                                                      Output
                                                                            Current                  Discharge
                     EN                                  Driver
                                                                             Limit
                                                                                                      (Note B)
                                                                              (Note A)                                      FAULT
                                         UVLO
                   GND
                                                        Thermal
                                                                                       8ms
                                                         Sense
                                                                                      Deglitch
                   ILIM
A.   TPS255x parts enter constant current mode during current limit condition; TPS255x-1 parts latch off
B.   TPS25530-1 is the only variant with quick output discharge.

8.3 Feature Description
8.3.1 Overcurrent Conditions
The TPS255x and TPS255x-1 respond to overcurrent conditions by limiting the output current to the IOS levels
shown in Figure 8-1. When an overcurrent condition is detected, the device maintains a constant output current
and reduces the output voltage accordingly. Two possible overload conditions can occur.
The first condition is when a short circuit or partial short circuit is present when the device is powered-up or
enabled. The output voltage is held near zero potential with respect to ground and the TPS255x ramps the
output current to IOS. The TPS255xdevices limits the current to IOS until the overload condition is removed or
the device begins to thermal cycle. The TPS255x-1 devices limit the current to IOS until the overload condition is
removed or the internal deglitch time (7.5ms typical) is reached and the device is turned off. The device remains
off until power is cycled or the device enable is toggled.
```

## Strona 15

```text
                                                                                      TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                          SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

The second condition is when a short circuit, partial short circuit, or transient overload occurs while the device
is enabled and powered on. The device responds to the overcurrent condition within time tIOS (see Figure 7-3).
The current-sense amplifier is overdriven during this time and momentarily disables the internal current-limit
MOSFET. The current-sense amplifier recovers and limits the output current to IOS. Similar to the previous case,
the TPS255x limits the current to IOS until the overload condition is removed or the device begins to thermal
cycle; the TPS255x-1 limits the current to IOS until the overload condition is removed or the internal deglitch time
is reached and the device is latched off.
The TPS255x thermal cycles if an overload condition is present long enough to activate thermal limiting in any of
the above cases. The device turns off when the junction temperature exceeds 135°C (minimum) while in current
limit. The device remains off until the junction temperature cools 10°C (typical) and then restarts. The TPS255x
cycles on and off until the overload is removed (see Figure 6-5 and Figure 6-7).
8.3.2 Reverse-Voltage Protection
The reverse-voltage protection feature turns off the N-channel MOSFET whenever the output voltage exceeds
the input voltage by 135mV (typical) for 4ms (typical). A reverse current of (VOUT – VIN)/rDS(on)) is present when
this occurs. This prevents damage to devices on the input side of the TPS255x and TPS2552-1/TPS2553-1 by
preventing significant current from sinking into the input capacitance. The TPS255x devices allow the N-channel
MOSFET to turn on once the output voltage goes below the input voltage for the same 4ms deglitch time. The
TPS255x-1 devices keep the device turned off even if the reverse-voltage condition is removed. The TPS255x-1
devices do not allow the N-channel MOSFET to turn on until power is cycled or the device enable is toggled. The
reverse-voltage comparator also asserts the FAULT output (active-low) after 4ms.
8.3.3 FAULT Response
The FAULT open-drain output is asserted (active low) during an overcurrent, overtemperature, or reverse-
voltage condition. The TPS255x asserts the FAULT signal until the fault condition is removed and the device
resumes normal operation. The TPS255x-1 asserts the FAULT signal during a fault condition and remains
asserted while the part is latched-off. The FAULT signal is de-asserted once device power is cycled or the
enable is toggled and the device resumes normal operation. The TPS255x and TPS255x-1 are designed to
eliminate false FAULT reporting by using an internal delay de-glitch circuit for overcurrent (7.5ms typical) and
reverse-voltage (4ms typical) conditions without the need for external circuitry. This confirms that FAULT is
not accidentally asserted due to normal operation such as starting into a heavy capacitive load. The deglitch
circuitry delays entering and leaving fault conditions. Overtemperature conditions are not deglitched and assert
the FAULT signal immediately.
8.3.4 Undervoltage Lockout (UVLO)
The undervoltage lockout (UVLO) circuit disables the power switch until the input voltage reaches the UVLO
turnon threshold. Built-in hysteresis prevents unwanted on and off cycling due to input voltage drop from large
current surges.
8.3.5 ENABLE (EN or EN)
The logic enable controls the power switch, bias for the charge pump, driver, and other circuits to reduce the
supply current. The supply current is reduced to less than 1µA when a logic low is present on EN. A logic low
input on EN or a logic high input on EN enables the driver, control circuits, and power switch. The enable input is
compatible with both TTL and CMOS logic levels.
8.3.6 Thermal Sense
The TPS255x and TPS255x-1 have self-protection features using two independent thermal-sensing circuits
that monitor the operating temperature of the power switch and disable operation if the temperature exceeds
recommended operating conditions. The TPS255x device operates in constant-current mode during an
overcurrent conditions, which increases the voltage drop across power-switch. The power dissipation in the
package is proportional to the voltage drop across the power switch, which increases the junction temperature
during an overcurrent condition. The first thermal sensor turns off the power switch when the die temperature
```

## Strona 16

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                       www.ti.com

exceeds 135°C (minimum) and the part is in current limit. Hysteresis is built into the thermal sensor, and the
switch turns on after the device has cooled approximately 10°C.
The TPS255x and TPS255x-1 also have a second ambient thermal sensor. The ambient thermal sensor turns off
the power-switch when the die temperature exceeds 155°C (minimum) regardless of whether the power switch is
in current limit and turns on the power switch after the device has cooled approximately 10°C. The TPS255xand
TPS255x-1 families continue to cycle off and on until the fault is removed.
The open-drain fault reporting output FAULT is asserted (active low) immediately during an overtemperature
shutdown condition.
8.3.7 Quick Output Discharge
The TPS25530-1 integrates Quick Output Discharge (QOD). When the main power switch is turned off because
EN is pulled low (VEN < VIL), VIN falls below the undervoltage lockout (UVLO) threshold, thermal shutdown
occurs, an overcurrent condition persists longer than the overcurrent deglitch time (7.5ms typical), or a reverse-
voltage condition persists longer than the reverse-voltage deglitch time (4ms typical), an internal discharge FET
connects OUT to GND. The discharge FET has a typical on-resistance of 33Ω (VIN = 3.3V) and prevents the
output from floating while the switch is disabled.
8.4 Device Functional Modes
There are no other functional modes.
8.5 Programming
8.5.1 Programming the Current-Limit Threshold
The overcurrent threshold is user programmable through an external resistor. The TPS255x and TPS255x-1
use an internal regulation loop to provide a regulated voltage on the ILIM pin. The current-limit threshold is
proportional to the current sourced out of ILIM. The recommended 1% resistor range for RILIM is from 15kΩ
≤ RILIM ≤ 232kΩ to confirm stability of the internal regulation loop. TPS25530-1 supports a resistor range of
10kΩ ≤ RILIM ≤ 232kΩ. Many applications require that the minimum current limit is above a certain current level
or that the maximum current limit is below a certain current level, so it is important to consider the tolerance
of the overcurrent threshold when selecting a value for RILIM. The following equations and Figure 8-1 can
be used to calculate the resulting overcurrent threshold for a given external resistor value (RILIM). Figure 8-1
includes current-limit tolerance due to variations caused by temperature and process. However, the equations
do not account for tolerance due to external resistor variation, so it is important to account for this tolerance
when selecting RILIM. The traces routing the RILIM resistor to the TPS255x and TPS255x-1 must be as short as
possible to reduce parasitic effects on the current-limit accuracy.
RILIM can be selected to provide a current-limit threshold that occurs 1) above a minimum load current or 2)
below a maximum load current.
To design above a minimum current-limit threshold, find the intersection of RILIM and the maximum desired
load current on the IOS(min) curve and select a value of RILIM below this value. Programming the current limit
above a minimum threshold is important to confirm start-up into full load or heavy capacitive loads. The resulting
maximum current-limit threshold is the intersection of the selected value of RILIM and the IOS(max) curve.
To design below a maximum current-limit threshold, find the intersection of RILIM and the maximum desired load
current on the IOS(max) curve and select a value of RILIM above this value. Programming the current limit below a
maximum threshold is important to avoid current limiting upstream power supplies, causing the input voltage bus
to droop. The resulting minimum current-limit threshold is the intersection of the selected value of RILIM and the
IOS(min) curve.
Current-limit threshold equations (IOS):

                          22980V
         IOSmax mA =                                                                                                     (1)
                        RILIM0.94kΩ
```

## Strona 17

```text
                                                                                                                               TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                                                              SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

                                                            23950V
           IOSnom mA =                                                                                                                                          (2)
                                                         RILIM0.977kΩ

                                                           25230V
           IOSmin mA =                                                                                                                                          (3)
                                                        RILIM1.016kΩ

where
• 15kΩ ≤ RILIM ≤ 232kΩ
While the maximum recommended value of RILIM is 232kΩ, there is one additional configuration that allows for
a lower current-limit threshold. The ILIM pin can connect directly to IN to provide a 75mA (typical) current-limit
threshold. Additional low-ESR ceramic capacitance can be necessary from IN to GND in this configuration to
prevent unwanted noise from coupling into the sensitive ILIM circuitry. The equations above the graph below do
not consider the exclusive 10kΩ setting in the TPS25530-1. Use the electrical characteristic parameters for 10kΩ
when designing with TPS25530-1.
                                                        1800
                                                        1700
                                                        1600
                                                        1500
                                                        1400

                         Current Limit Threshold - mA
                                                        1300
                                                        1200
                                                        1100
                                                        1000
                                                         900
                                                                                    IOS(max)
                                                         800
                                                         700
                                                         600
                                                         500                                                    IOS(nom)
                                                         400
                                                         300
                                                         200           IOS(min)
                                                         100
                                                           0
                                                               15 25   35 45 55 65 75 85 95 105 115 125 135 145 155 165 175 185 195 205 215 225 235
                                                                                         RILIM - Current Limit Resistor - kW

                                                                          Figure 8-1. Current-Limit Threshold vs RILIM
```

## Strona 18

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                       www.ti.com

9 Application and Implementation
                                                          Note
      Information in the following applications sections is not part of the TI component specification,
      and TI does not warrant its accuracy or completeness. TI’s customers are responsible for
      determining suitability of components for their purposes, as well as validating and testing their design
      implementation to confirm system functionality.

9.1 Application Information
9.1.1 Constant-Current vs Latch-Off Operation and Impact on Output Voltage
Both the constant-current devices (TPS255x) and latch-off devices (TPS255x-1) operate identically during
normal operation, that is, the load current is less than the current-limit threshold and the devices are not limiting
current. During normal operation the N-channel MOSFET is fully enhanced, and:

         VOUT = VIN − IOUT × rDS on                                                                                      (4)

The voltage drop across the MOSFET is relatively small compared to VIN, and VOUT ≉ VIN.
Both the constant-current devices (TPS255x) and latch-off devices (TPS255x-1) operate identically during the
initial onset of an overcurrent event. Both devices limit current to the programmed current-limit threshold set
to RILIM by operating the N-channel MOSFET in the linear mode During current-limit operation, the N-channel
MOSFET is no longer fully-enhanced and the resistance of the device increases. This allows the device to
effectively regulate the current to the current-limit threshold. The effect of increasing the resistance of the
MOSFET is that the voltage drop across the device is no longer negligible (VIN ≠ VOUT), and VOUT decreases.
The amount that VOUT decreases is proportional to the magnitude of the overload condition. The expected VOUT
can be calculated by,

         IOS × RLOAD                                                                                                     (5)

where
•    IOS is the current-limit threshold
•    RLOAD is the magnitude of the overload condition
For example, if IOS is programmed to 1A and a 1Ω overload condition is applied, the resulting VOUT is 1V.
While both the constant-current devices (TPS255x ) and latch-off devices (TPS255x-1) operate identically
during the initial onset of an overcurrent event, the devices behave differently if the overcurrent event lasts
longer than the internal delay de-glitch circuit (7.5ms typical). The constant-current devices (TPS255x) assert
the FAULT flag after the deglitch period and continue to regulate the current to the current-limit threshold
indefinitely. In practical circuits, the power dissipation in the package increases the die temperature above
the overtemperature shutdown threshold (135°C minimum), and the device turns off until the die temperature
decreases by the hysteresis of the thermal shutdown circuit (10°C typical). The device turns on and continues
to thermal cycle until the overload condition is removed. The constant-current devices resume normal operation
once the overload condition is removed. The latch-off devices (TPS255x-1) assert the FAULT flag after the
deglitch period and immediately turn off the device. The device remains off regardless of whether the overload
condition is removed from the output. The latch-off devices remain off and do not resume normal operation until
the surrounding system either toggles the enable or cycles power to the device.
9.2 Typical Applications
9.2.1 Two-Level Current-Limit Circuit
Some applications require different current-limit thresholds depending on external system conditions. Figure 9-1
shows an implementation for an externally controlled, two-level current-limit circuit. The current-limit threshold
is set by the total resistance from ILIM to GND (see the Programming the Current-Limit Threshold section). A
```

## Strona 19

```text
                                                                                                    TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                                        SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

logic-level input enables or disables MOSFET Q1 and changes the current-limit threshold by modifying the total
resistance from ILIM to GND. Additional MOSFET and resistor combinations can be used in parallel to Q1/R2 to
increase the number of additional current-limit levels.

                                                                          Note
       ILIM must never be driven directly with an external signal.

                                            Input         0.1mF                                                    Output
                                                                  IN               OUT

                                            R
                                             FAULT                                         R1
                                                                                          210kW
                                                                                   ILIM
                                    Fault Signal                  FAULT                           R2
                                                                                                  22.1kW
                                  Control Signal                  EN               GND

                                                                       Power Pad                Q1          Current Limit
                                                                                              2N7002        Control Signal

                                                Figure 9-1. Two-Level Current-Limit Circuit

9.2.1.1 Design Requirements
For this example, use the parameters shown in Table 9-1.
                                                      Table 9-1. Design Requirements
                                         PARAMETER                                                     VALUE
                                          Input voltage                                                    5V
                                         Output voltage                                                    5V
                                 Above a minimum current limit                                         1000mA
                                 Below a maximum current limit                                         500mA

9.2.1.2 Detailed Design Procedures
9.2.1.2.1 Designing Above a Minimum Current Limit
Some applications require that current limiting cannot occur below a certain threshold. For this example, assume
that 1A must be delivered to the load so that the minimum desired current-limit threshold is 1000mA. Use the IOS
equations and Figure 8-1 to select RILIM.

           IOSmin mA = 1000mA
                                25230V
           IOSmin mA =
                             RILIM1.016kΩ
                                 1                                                                                                          (6)
           RILIM kΩ = I 25230V 1.016
                       OSminmA
           RILIM kΩ = 24kΩ

Select the closest 1% resistor less than the calculated value: RILIM = 23.7kΩ. This sets the minimum current-limit
threshold at 1A. Use the IOS equations, Figure 8-1, and the previously calculated value for RILIM to calculate the
maximum resulting current-limit threshold.
```

## Strona 20

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                            www.ti.com

            RILIM kΩ = 23.7kΩ
                            22980V
            IOSmax mA =
                          RILIM0.94kΩ
                                                                                                                              (7)
                           22980V
            IOSmax mA =
                          23.70.94kΩ
            IOSmax mA = 1172.4mA

The resulting maximum current-limit threshold is 1172.4mA with a 23.7kΩ resistor.
9.2.1.2.2 Designing Below a Maximum Current Limit
Some applications require that current limiting must occur below a certain threshold. For this example, assume
that the desired upper current-limit threshold must be below 500mA to protect an up-stream power supply. Use
the IOS equations and Figure 8-1 to select RILIM.

            IOSmax mA = 500mA
                            22980V
            IOSmax mA =
                          RILIM0.94kΩ
                                        1                                                                                     (8)
            RILIM kΩ = I 22980V 0.94
                        OSmaxmA
            RILIM kΩ = 58.7kΩ

Select the closest 1% resistor greater than the calculated value: RILIM = 59kΩ. This sets the maximum current-
limit threshold at 500mA. Use the IOS equations, Figure 8-1, and the previously calculated value for RILIM to
calculate the minimum resulting current-limit threshold.

            RILIM kΩ = 59kΩ
                             25230V
            IOSmin mA =
                          RILIM1.016kΩ
                                                                                                                              (9)
            IOSmin mA = 25230V
                         1.016
                          59    kΩ
            IOSmin mA = 400.6mA

The resulting minimum current-limit threshold is 400.6mA with a 59kΩ resistor.
9.2.1.2.3 Accounting for Resistor Tolerance
The previous sections described the selection of RILIM given certain application requirements and the importance
of understanding the current-limit threshold tolerance. The analysis focused only on the TPS255x and
TPS255x-1 performance and assumed an exact resistor value. However, resistors sold in quantity are not
exact and are bounded by an upper and lower tolerance centered around a nominal resistance. The additional
RILIM resistance tolerance directly affects the current-limit threshold accuracy at a system level. The following
table shows a process that accounts for worst-case resistor tolerance assuming 1% resistor values. Step one
follows the selection process outlined in the application examples above. Step two determines the upper and
lower resistance bounds of the selected resistor. Step three uses the upper and lower resistor bounds in the IOS
equations to calculate the threshold limits. It is important to use tighter tolerance resistors, for example, 0.5% or
0.1%, when precision current limiting is desired.
                                        Table 9-2. Common RILIM Resistor Selections
     DESIRED                                            RESISTOR TOLERANCE                        ACTUAL LIMITS
     NOMINAL        IDEAL           CLOSEST
     CURRENT       RESISTOR       1% RESISTOR
       LIMIT         (kΩ)             (kΩ)            1% LOW (kΩ)   1% HIGH (kΩ)   IOS MIN (mA)    IOS NOM (mA) IOS MAX (mA)
       (mA)
       75                                    SHORT ILIM to IN                          50.0              75.0              100.0
       120            226.1                 226           223.7        228.3          101.3             120.0              142.1
```

## Strona 21

```text
                                                                                       TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                           SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

                                   Table 9-2. Common RILIM Resistor Selections (continued)
    DESIRED                                               RESISTOR TOLERANCE                          ACTUAL LIMITS
    NOMINAL             IDEAL            CLOSEST
    CURRENT            RESISTOR        1% RESISTOR
      LIMIT              (kΩ)              (kΩ)        1% LOW (kΩ)    1% HIGH (kΩ)     IOS MIN (mA)   IOS NOM (mA) IOS MAX (mA)
      (mA)
        200               134.0               133          131.7          134.3           173.7           201.5          233.9
        300               88.5               88.7          87.8            89.6           262.1           299.4          342.3
        400               65.9               66.5          65.8            67.2           351.2           396.7          448.7
        500               52.5               52.3          51.8            52.8           448.3           501.6          562.4
        600               43.5               43.2          42.8            43.6           544.3           604.6          673.1
        700               37.2               37.4          37.0            37.8           630.2           696.0          770.8
        800               32.4               32.4          32.1            32.7           729.1           800.8          882.1
        900               28.7               28.7          28.4            29.0           824.7           901.5          988.7
       1000               25.8               26.1          25.8            26.4           908.3           989.1          1081.0
       1100               23.4               23.2          23.0            23.4           1023.7          1109.7         1207.5
       1200               21.4               21.5          21.3            21.7           1106.0          1195.4         1297.1
       1300               19.7               19.6          19.4            19.8           1215.1          1308.5         1414.9
       1400               18.3               18.2          18.0            18.4           1310.1          1406.7         1517.0
       1500               17.0               16.9          16.7            17.1           1412.5          1512.4         1626.4
       1600               16.0               15.8          15.6            16.0           1512.5          1615.2         1732.7
       1700               15.0               15.0          14.9            15.2           1594.5          1699.3         1819.4

9.2.1.2.4 Input and Output Capacitance
Input and output capacitance improves the performance of the device; optimize the actual capacitance for the
particular application. For all applications, TI recommends placing a 0.1µF or greater ceramic bypass capacitor
between IN and GND as close to the device as possible for local noise de-coupling. This precaution reduces
ringing on the input due to power-supply transients. Additional input capacitance can be needed on the input to
reduce voltage overshoot from exceeding the absolute maximum voltage of the device during heavy transient
conditions. This is especially important during bench testing when long, inductive cables are used to connect the
evaluation board to the bench power-supply.
TI recommends placing a high-value electrolytic capacitor on the output pin when large transient currents are
expected on the output.
9.2.1.3 Application Curves

          Figure 9-2. Turnon Delay and Rise Time                       Figure 9-3. Reverse-Voltage Protection Recovery
```

## Strona 22

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                                    www.ti.com

9.2.2 Auto-Retry Functionality
Some applications require that an overcurrent condition disables the part momentarily during a fault condition
and re-enables after a preset time. This auto-retry functionality can be implemented with an external resistor
and capacitor. During a fault condition, FAULT pulls low disabling the part. The part is disabled when EN is
pulled low, and FAULT goes high impedance, allowing CRETRY to begin charging. The part re-enables when the
voltage on EN reaches the turnon threshold, and the auto-retry time is determined by the resistor-capacitor time
constant. The device continues to cycle in this manner until the fault condition is removed.
                                                  0.1mF        TPS2553
                              Input                                                                   Output
                                                          IN               OUT
                                 R
                                    FAULT

                                                                           ILIM
                                                          FAULT                     R
                                                                                        ILIM
                                                          EN               GND
                               C
                                   RETRY                       Power Pad

                                                Figure 9-4. Auto-Retry Functionality

Some applications require auto-retry functionality and the ability to enable or disable with an external logic
signal. Figure 9-5 shows how an external logic signal can drive EN through RFAULT and maintain auto-retry
functionality. The resistor-capacitor time constant determines the auto-retry time-out period.
                                                                         TPS2553
                                             Input        0.1mF
                                                                                                               Output
                                                                  IN               OUT

                    External Logic                                                 ILIM
                    Signal and Driver       R                     FAULT                          R
                                                FAULT                                                ILIM

                                                                  EN               GND

                                            C
                                             RETRY                     Power Pad
                                                0.1mF

                           Figure 9-5. Auto-Retry Functionality With External EN Signal

9.2.2.1 Design Requirements
For this example, use the parameters shown in Table 9-3.
                                                  Table 9-3. Design Requirements
                                   PARAMETER                                                   VALUE
                                     Input voltage                                               5V
                                   Output voltage                                                5V
                                        Current                                                1200mA
```

## Strona 23

```text
                                                                                               TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                                  SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

9.2.2.2 Detailed Design Procedure
Refer to Programming the Current-Limit Threshold section for the current limit setting. For auto-retry
functionality, once FAULT asserted, EN is pulled low, TPS2553 is disabled, FAULT de-asserted, CRETRY is slowly
charged to EN logic high through RFAULT, then enable, after deglitch time, FAULT asserted again. In the event of
an overload, TPS2553 cycles and has output average current. ON-time with output current is decided by FAULT
deglitch time. OFF-time without output current is decided by RFAULT × CRETRY constant time to EN logic high and
ton time. Therefore, set the RFAULT × CRETRY to get the desired output average current during overload.
9.2.3 Typical Application as USB Power Switch
                                                                 TPS2552/53
                                 5V USB            0.1 mF                                  USB Data             USB
                                   Input                    IN           OUT                                    Port
                                     RFAULT
                                     100 kW
                                                                                             120 mF
                                                                          ILIM
                            Fault Signal                    FAULT                RILIM
                                                                                 20 kW   USB requirement only*
                         Control Signal                     EN           GND
                                                                                   *USB requirement that downstream
                                                                 Power Pad         facing ports are bypassed with at least
                                                                                   120 mF per hub

                                      Figure 9-6. Typical Application as USB Power Switch

9.2.3.1 Design Requirements
For this example, use the parameters shown in Table 9-4.
                                                       Table 9-4. Design Requirements
                                        PARAMETER                                                  VALUE
                                           Input voltage                                              5V
                                        Output voltage                                                5V
                                             Current                                              1200mA

9.2.3.1.1 USB Power-Distribution Requirements
USB can be implemented in several ways regardless of the type of USB device being developed. Several
power-distribution features must be implemented.
•    SPHs must:
     – Current limit downstream ports
     – Report overcurrent conditions
•    BPHs must:
     – Enable or disable power to downstream ports
     – Power up at <100mA
     – Limit inrush current (<44Ω and 10µF)
•    Functions must:
     – Limit inrush currents
     – Power up at <100mA
The feature set of the TPS255xand TPS255x-1 meets each of these requirements. The integrated current
limiting and overcurrent reporting is required by self-powered hubs. The logic-level enable and controlled rise
times meet the need of both input and output ports on bus-powered hubs and the input ports for bus-powered
functions.
```

## Strona 24

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                       www.ti.com

9.2.3.2 Detailed Design Procedure
9.2.3.2.1 Universal Serial Bus (USB) Power-Distribution Requirements
One application for this device is for current limiting in universal serial bus (USB) applications. The original
USB interface was a 12Mbps or 1.5Mbps, multiplexed serial bus designed for low-to-medium bandwidth
PC peripherals (for example, keyboards, printers, scanners, and mice). As the demand for more bandwidth
increased, the USB 2.0 standard was introduced increasing the maximum data rate to 480Mbps. The four-wire
USB interface is conceived for dynamic attach-detach (hot plug-unplug) of peripherals. Two lines are provided
for differential data, and two lines are provided for 5V power distribution.
USB data is a 3.3V level signal, but power is distributed at 5V to allow for voltage drops in cases where power
is distributed through more than one hub across long cables. Each function must provide its own regulated
3.3V from the 5V input or its own internal power supply. The USB specification classifies two different classes
of devices depending on its maximum current draw. A device classified as low-power can draw up to 100mA
as defined by the standard. A device classified as high-power can draw up to 500mA. It is important that the
minimum current-limit threshold of the current-limiting power-switch exceed the maximum current-limit draw of
the intended application. The latest USB standard must always be referenced when considering the current-limit
threshold
The USB specification defines two types of devices as hubs and functions. A USB hub is a device that contains
multiple ports for different USB devices to connect and can be self-powered (SPH) or bus-powered (BPH). A
function is a USB device that can transmit or receive data or control information over the bus. A USB function
can be embedded in a USB hub. A USB function can be one of three types included in the list below.
•    Low-power, bus-powered function
•    High-power, bus-powered function
•    Self-powered function
SPHs and BPHs distribute data and power to downstream functions. The TPS255x has higher current capability
than required for one USB port allowing it to power multiple downstream ports.
9.3 Power Supply Recommendations
9.3.1 Self-Powered and Bus-Powered Hubs
A SPH has a local power supply that powers embedded functions and downstream ports. This power supply
must provide from 4.75V to 5.25V to downstream facing devices under full-load and no-load conditions. SPHs
are required to have current-limit protection and must report overcurrent conditions to the USB controller. Typical
SPHs are desktop PCs, monitors, printers, and stand-alone hubs.
A BPH obtains all power from an upstream port and often contains an embedded function. It must power up
with less than 100mA. The BPH usually has one embedded function, and power is always available to the
controller of the hub. If the embedded function and hub require more than 100mA on power up, keep the power
to the embedded function off until enumeration is completed. This can be accomplished by removing power or
by shutting off the clock to the embedded function. Power-switching the embedded function is not necessary if
the aggregate power draw for the function and controller is less than 100mA. The total current drawn by the
bus-powered device is the sum of the current to the controller, the embedded function, and the downstream
ports. The total current is limited to 500mA from an upstream port.
9.3.2 Low-Power Bus-Powered and High-Power Bus-Powered Functions
Both low-power and high-power bus-powered functions obtain all power from upstream ports. Low-power
functions always draw less than 100mA. High-power functions must draw less than 100mA at power up and
can draw up to 500mA after enumeration. If the load of the function is more than the parallel combination of 44Ω
and 10µF at power up, the device must implement inrush current limiting.
9.3.3 Power Dissipation and Junction Temperature
The low ON-resistance of the N-channel MOSFET allows small surface-mount packages to pass large currents.
It is good design practice to estimate power dissipation and junction temperature. The below analysis gives an
approximation for calculating junction temperature based on the power dissipation in the package. However, it
```

## Strona 25

```text
                                                                                      TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                          SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

is important to note that thermal analysis is strongly dependent on additional system-level factors. Such factors
include air flow, board layout, copper thickness and surface area, and proximity to other devices dissipating
power. Good thermal design practice must include all system-level factors in addition to individual component
analysis.
Begin by determining the rDS(on) of the N-channel MOSFET relative to the input voltage and operating
temperature. As an initial estimate, use the highest operating ambient temperature of interest and read rDS(on)
from the typical characteristics graph. Using this value, the power dissipation can be calculated using Equation
10.

      PD = rDS(on) × IOUT2                                                                                               (10)

where
•    PD = Total power dissipation (W)
•    rDS(on) = Power switch on-resistance (Ω)
•    IOUT = Maximum current-limit threshold (A)
•    This step calculates the total power dissipation of the N-channel MOSFET.
Finally, calculate the junction temperature:

      TJ = PD × θJA + TA                                                                                                  (11)

where
•    TA = Ambient temperature (°C)
•    θJA = Thermal resistance (°C/W)
•    PD = Total power dissipation (W)
Compare the calculated junction temperature with the initial estimate. If the difference is not within a few
degrees, repeat the calculation using the refined rDS(on) from the previous calculation as the new estimate. Two
or three iterations are generally sufficient to achieve the desired result. The final junction temperature is highly
dependent on thermal resistance θJA, and thermal resistance is highly dependent on the individual package and
board layout. The Thermal Information table provides example thermal resistances for specific packages and
board layouts.
9.4 Layout
9.4.1 Layout Guidelines
•    TI recommends placing the 100nF bypass capacitor near the IN and GND pins, and make the connections
     using a low-inductance trace.
•    TI recommends placing a high-value electrolytic capacitor and a 100nF bypass capacitor on the output pin
     when large transient currents are expected on the output.
•    The traces routing the RILIM resistor to the device must be as short as possible to reduce parasitic effects on
     the current limit accuracy.
•    The PowerPAD must be directly connected to PCB ground plane using wide and short copper trace.
```

## Strona 26

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                       www.ti.com

9.4.2 Layout Example
                                                          /FAULT

                                       IN         1                    6   OUT

                                                  2                    5   ILIM

                                            EN    3                    4

                                        Figure 9-7. Layout Recommendation
```

## Strona 27

```text
                                                                                                         TPS2552, TPS2552-1, TPS2553, TPS2553-1
www.ti.com                                                                                           SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026

10 Device and Documentation Support
10.1 Device Support
For the TI Switch Portfolio, go here.
10.2 Receiving Notification of Documentation Updates
To receive notification of documentation updates, navigate to the device product folder on ti.com. Click on
Notifications to register and receive a weekly digest of any product information that has changed. For change
details, review the revision history included in any revised document.
10.3 Support Resources
TI E2E™ support forums are an engineer's go-to source for fast, verified answers and design help — straight
from the experts. Search existing answers or ask your own question to get the quick design help you need.
Linked content is provided "AS IS" by the respective contributors. They do not constitute TI specifications and do
not necessarily reflect TI's views; see TI's Terms of Use.
10.4 Trademarks
PowerPAD™ and TI E2E™ are trademarks of Texas Instruments.
All trademarks are the property of their respective owners.
10.5 Electrostatic Discharge Caution
                     This integrated circuit can be damaged by ESD. Texas Instruments recommends that all integrated circuits be handled
                     with appropriate precautions. Failure to observe proper handling and installation procedures can cause damage.
                     ESD damage can range from subtle performance degradation to complete device failure. Precision integrated circuits may
                     be more susceptible to damage because very small parametric changes could cause the device not to meet its published
                     specifications.

10.6 Glossary
 TI Glossary              This glossary lists and explains terms, acronyms, and definitions.

11 Revision History
NOTE: Page numbers for previous revisions may differ from page numbers in the current version.
Changes from Revision F (August 2016) to Revision G (October 2026)                                                                                          Page
• Updated the numbering format for tables, figures, and cross-references throughout the document................. 1
• Added 100mΩ high-side MOSFET (DRV package) to features......................................................................... 1
• Added TPS25530-1 throughout document......................................................................................................... 1
• Added Table 4-1................................................................................................................................................. 3
• Added add 0 to part number for QOD version....................................................................................................4
• Changed FAULT assertion or de-assertion due to overcurrent condition minimum from 2ms to 3ms............... 6
• Changed FAULT assertion or de-assertion due to overcurrent condition maximum from 10ms to 11ms...........6
• Changed FAULT assertion or de-assertion due to reverse-voltage condition maximum from 6ms to 7ms........6
• Changed supply current IIN_on RILIM = 20kΩ maximum from 140µA to 150µA................................................... 6
• Changed supply current IIN_on RILIM = 210kΩ maximum from 120µA to 130µA................................................. 6
• Changed junction temperature 135°C description from typical to minimum.....................................................14
• Added Quick Output Discharge section............................................................................................................16

Changes from Revision E (February 2012) to Revision F (August 2016)                                       Page
• Added ESD Rating table, Feature Description section, Device Functional Modes, Application and
  Implementation section, Power Supply Recommendations section, Layout section, Device and
  Documentation Support section, and Mechanical, Packaging, and Orderable Information section .................. 1
```

## Strona 28

```text
TPS2552, TPS2552-1, TPS2553, TPS2553-1
SLVS841G – NOVEMBER 2008 – REVISED OCTOBER 2026                                                                                                   www.ti.com

•    Changed 1300mA to 1700mA in the adjustable current limit bullet under the Features section........................ 1
•    Changed from 1.2A to 1.5A................................................................................................................................ 3

12 Mechanical, Packaging, and Orderable Information
The following pages include mechanical, packaging, and orderable information. This information is the most
current data available for the designated devices. This data is subject to change without notice and revision of
this document. For browser-based versions of this data sheet, refer to the left-hand navigation.
```

## Strona 29

```text
                                                                                                                                   PACKAGE OPTION ADDENDUM

  www.ti.com                                                                                                                                                     23-Oct-2026

PACKAGING INFORMATION

 Orderable part number   Status   Material type   Package | Pins     Package qty | Carrier   RoHS         Lead finish/       MSL rating/       Op temp (°C)   Part marking
                           (1)         (2)                                                    (3)         Ball material      Peak reflow                           (6)
                                                                                                               (4)                (5)

      TPS2552DBVR        Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       2552
     TPS2552DBVR-1       Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHX
    TPS2552DBVR-1.B      Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHX
     TPS2552DBVR.B       Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       2552
    TPS2552DBVR1G4       Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       2552
  TPS2552DBVR1G4.B       Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       2552
      TPS2552DBVT        Active    Production     SOT-23 (DBV) | 6     250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       2552
     TPS2552DBVT-1       Active    Production     SOT-23 (DBV) | 6     250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHX
    TPS2552DBVT-1.B      Active    Production     SOT-23 (DBV) | 6     250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHX
   TPS2552DBVT-11G4      Active    Production     SOT-23 (DBV) | 6     250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHX
  TPS2552DBVT-11G4.B     Active    Production     SOT-23 (DBV) | 6     250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHX
     TPS2552DBVT.B       Active    Production     SOT-23 (DBV) | 6     250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       2552
      TPS2552DRVR        Active    Production     WSON (DRV) | 6      3000 | LARGE T&R        Yes      NIPDAU | NIPDAUAG Level-1-260C-UNLIM     -40 to 125       CHR
     TPS2552DRVR-1       Active    Production     WSON (DRV) | 6      3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHY
    TPS2552DRVR-1.B      Active    Production     WSON (DRV) | 6      3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHY
     TPS2552DRVR.B       Active    Production     WSON (DRV) | 6      3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHR
    TPS2552DRVRG4        Active    Production     WSON (DRV) | 6      3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHR
   TPS2552DRVRG4.B       Active    Production     WSON (DRV) | 6      3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHR
      TPS2552DRVT        Active    Production     WSON (DRV) | 6       250 | SMALL T&R        Yes      NIPDAU | NIPDAUAG Level-1-260C-UNLIM      -40 to 85       CHR
     TPS2552DRVT-1       Active    Production     WSON (DRV) | 6       250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHY
    TPS2552DRVT-1.B      Active    Production     WSON (DRV) | 6       250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHY
   TPS2552DRVT-1G4       Active    Production     WSON (DRV) | 6       250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHY
  TPS2552DRVT-1G4.B      Active    Production     WSON (DRV) | 6       250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHY
     TPS2552DRVT.B       Active    Production     WSON (DRV) | 6       250 | SMALL T&R        Yes           NIPDAU        Level-1-260C-UNLIM     -40 to 85       CHR
    TPS25530DRVR-1       Active    Production     WSON (DRV) | 6      3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       4AVH
      TPS2553DBVR        Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       2553
     TPS2553DBVR-1       Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHZ
    TPS2553DBVR-1.B      Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHZ
   TPS2553DBVR-11G4      Active    Production     SOT-23 (DBV) | 6    3000 | LARGE T&R        Yes           NIPDAU        Level-1-260C-UNLIM    -40 to 125       CHZ

                                                                                     Addendum-Page 1
```

## Strona 30

```text
                                                                                                                                                                    PACKAGE OPTION ADDENDUM

       www.ti.com                                                                                                                                                                                                    23-Oct-2026

       Orderable part number          Status     Material type      Package | Pins     Package qty | Carrier       RoHS             Lead finish/             MSL rating/             Op temp (°C)               Part marking
                                        (1)            (2)                                                            (3)           Ball material            Peak reflow                                              (6)
                                                                                                                                          (4)                      (5)

       TPS2553DBVR-11G4.B             Active      Production       SOT-23 (DBV) | 6     3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHZ
          TPS2553DBVR.A               Active      Production       SOT-23 (DBV) | 6     3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    2553
          TPS2553DBVR.B               Active      Production       SOT-23 (DBV) | 6     3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    2553
          TPS2553DBVRG4               Active      Production       SOT-23 (DBV) | 6     3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    2553
        TPS2553DBVRG4.A               Active      Production       SOT-23 (DBV) | 6     3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    2553
        TPS2553DBVRG4.B               Active      Production       SOT-23 (DBV) | 6     3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    2553
           TPS2553DBVT                Active      Production       SOT-23 (DBV) | 6      250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    2553
          TPS2553DBVT-1               Active      Production       SOT-23 (DBV) | 6      250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHZ
         TPS2553DBVT-1.B              Active      Production       SOT-23 (DBV) | 6      250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHZ
          TPS2553DBVT.A               Active      Production       SOT-23 (DBV) | 6      250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    2553
          TPS2553DBVT.B               Active      Production       SOT-23 (DBV) | 6      250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    2553
           TPS2553DRVR                Active      Production       WSON (DRV) | 6       3000 | LARGE T&R             Yes        NIPDAU | NIPDAUAG Level-1-260C-UNLIM                   -40 to 125                    CHT
          TPS2553DRVR-1               Active      Production       WSON (DRV) | 6       3000 | LARGE T&R             Yes        NIPDAU | NIPDAUAG Level-1-260C-UNLIM                   -40 to 125                    CJZ
         TPS2553DRVR-1.B              Active      Production       WSON (DRV) | 6       3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CJZ
          TPS2553DRVR.A               Active      Production       WSON (DRV) | 6       3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHT
          TPS2553DRVR.B               Active      Production       WSON (DRV) | 6       3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHT
         TPS2553DRVRG4                Active      Production       WSON (DRV) | 6       3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHT
        TPS2553DRVRG4.A               Active      Production       WSON (DRV) | 6       3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHT
        TPS2553DRVRG4.B               Active      Production       WSON (DRV) | 6       3000 | LARGE T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHT
           TPS2553DRVT                Active      Production       WSON (DRV) | 6        250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHT
          TPS2553DRVT-1               Active      Production       WSON (DRV) | 6        250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CJZ
         TPS2553DRVT-1.B              Active      Production       WSON (DRV) | 6        250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CJZ
         TPS2553DRVT-1G4              Active      Production       WSON (DRV) | 6        250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CJZ
        TPS2553DRVT-1G4.B             Active      Production       WSON (DRV) | 6        250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CJZ
          TPS2553DRVT.A               Active      Production       WSON (DRV) | 6        250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHT
          TPS2553DRVT.B               Active      Production       WSON (DRV) | 6        250 | SMALL T&R             Yes               NIPDAU            Level-1-260C-UNLIM            -40 to 125                    CHT

(1)
      Status: For more details on status, see our product life cycle.

(2)
   Material type: When designated, preproduction parts are prototypes/experimental devices, and are not yet approved or released for full production. Testing and final process, including without limitation quality assurance,
reliability performance testing, and/or process qualification, may not yet be complete, and this item is subject to further changes or possible discontinuation. If available for ordering, purchases will be subject to an additional
waiver at checkout, and are intended for early internal evaluation purposes only. These items are sold without warranties of any kind.

                                                                                                         Addendum-Page 2
```

## Strona 31

```text
                                                                                                                                                                      PACKAGE OPTION ADDENDUM

       www.ti.com                                                                                                                                                                                                  23-Oct-2026

(3)
      RoHS values: Yes, No, RoHS Exempt. See the TI RoHS Statement for additional information and value definition.

(4)
   Lead finish/Ball material: Parts may have multiple material finish options. Finish options are separated by a vertical ruled line. Lead finish/Ball material values may wrap to two lines if the finish value exceeds the maximum
column width.

(5)
  MSL rating/Peak reflow: The moisture sensitivity level ratings and peak solder (reflow) temperatures. In the event that a part has multiple moisture sensitivity ratings, only the lowest level per JEDEC standards is shown.
Refer to the shipping label for the actual reflow temperature that will be used to mount the part to the printed circuit board.

(6)
      Part marking: There may be an additional marking, which relates to the logo, the lot trace code information, or the environmental category of the part.

Multiple part markings will be inside parentheses. Only one part marking contained in parentheses and separated by a "~" will appear on a part. If a line is indented then it is a continuation of the previous line and the two
combined represent the entire part marking for that device.

Important Information and Disclaimer:The information provided on this page represents TI's knowledge and belief as of the date that it is provided. TI bases its knowledge and belief on information provided by third parties, and
makes no representation or warranty as to the accuracy of such information. Efforts are underway to better integrate information from third parties. TI has taken and continues to take reasonable steps to provide representative
and accurate information but may not have conducted destructive testing or chemical analysis on incoming materials and chemicals. TI and TI suppliers consider certain information to be proprietary, and thus CAS numbers
and other limited information may not be available for release.

In no event shall TI's liability arising out of such information exceed the total purchase price of the TI part(s) at issue in this document sold by TI to Customer on an annual basis.

OTHER QUALIFIED VERSIONS OF TPS2553, TPS2553-1 :

• Automotive : TPS2553-Q1, TPS2553-Q1

NOTE: Qualified Version Definitions:

           • Automotive - Q100 devices qualified for high-reliability automotive applications targeting zero defects

                                                                                                            Addendum-Page 3
```

## Strona 32

```text
                                                                               PACKAGE MATERIALS INFORMATION

www.ti.com                                                                                                                                          22-Oct-2026

TAPE AND REEL INFORMATION

       REEL DIMENSIONS                                                                      TAPE DIMENSIONS
                                                                                       K0         P1

                                                                                                                         B0 W
                                         Reel
                                       Diameter
                                                                                    Cavity             A0
                                                                A0   Dimension designed to accommodate the component width
                                                                B0   Dimension designed to accommodate the component length
                                                                K0   Dimension designed to accommodate the component thickness
                                                                W    Overall width of the carrier tape
                                                                P1   Pitch between successive cavity centers

                                        Reel Width (W1)
                              QUADRANT ASSIGNMENTS FOR PIN 1 ORIENTATION IN TAPE

                                                                                                        Sprocket Holes

                                                  Q1       Q2          Q1    Q2

                                                  Q3       Q4          Q3    Q4                    User Direction of Feed

                                                            Pocket Quadrants

*All dimensions are nominal
             Device           Package Package Pins              SPQ        Reel   Reel   A0                    B0         K0     P1     W     Pin1
                               Type Drawing                              Diameter Width (mm)                  (mm)       (mm)   (mm)   (mm) Quadrant
                                                                           (mm) W1 (mm)
      TPS2552DBVR             SOT-23     DBV           6        3000        179.0           8.4        3.2     3.2       1.4    4.0    8.0     Q3
      TPS2552DBVR             SOT-23     DBV           6        3000        180.0           8.4        3.2     3.2       1.4    4.0    8.0     Q3
      TPS2552DBVR             SOT-23     DBV           6        3000        178.0           9.0        3.23   3.17       1.37   4.0    8.0     Q3
     TPS2552DBVR-1            SOT-23     DBV           6        3000        178.0           9.0        3.23   3.17       1.37   4.0    8.0     Q3
   TPS2552DBVR1G4             SOT-23     DBV           6        3000        180.0           8.4        3.2     3.2       1.4    4.0    8.0     Q3
      TPS2552DBVT             SOT-23     DBV           6         250        180.0           8.4        3.2     3.2       1.4    4.0    8.0     Q3
     TPS2552DBVT-1            SOT-23     DBV           6         250        178.0           9.0        3.23   3.17       1.37   4.0    8.0     Q3
     TPS2552DBVT-1            SOT-23     DBV           6         250        179.0           8.4        3.2     3.2       1.4    4.0    8.0     Q3
  TPS2552DBVT-11G4            SOT-23     DBV           6         250        178.0           9.0        3.23   3.17       1.37   4.0    8.0     Q3
      TPS2552DRVR             WSON       DRV           6        3000        180.0           8.4        2.3     2.3       1.15   4.0    8.0     Q2
      TPS2552DRVR             WSON       DRV           6        3000        180.0           8.4        2.3     2.3       1.15   4.0    8.0     Q2
    TPS2552DRVR-1             WSON       DRV           6        3000        179.0           8.4        2.2     2.2       1.2    4.0    8.0     Q2
    TPS2552DRVRG4             WSON       DRV           6        3000        180.0           8.4        2.3     2.3       1.15   4.0    8.0     Q2
      TPS2552DRVT             WSON       DRV           6         250        180.0           8.4        2.3     2.3       1.15   4.0    8.0     Q2
     TPS2552DRVT-1            WSON       DRV           6         250        179.0           8.4        2.2     2.2       1.2    4.0    8.0     Q2
   TPS2552DRVT-1G4            WSON       DRV           6         250        179.0           8.4        2.2     2.2       1.2    4.0    8.0     Q2

                                                                       Pack Materials-Page 1
```

## Strona 33

```text
                                                           PACKAGE MATERIALS INFORMATION

www.ti.com                                                                                                         22-Oct-2026

             Device   Package Package Pins   SPQ       Reel   Reel   A0           B0     K0     P1     W     Pin1
                       Type Drawing                  Diameter Width (mm)         (mm)   (mm)   (mm)   (mm) Quadrant
                                                       (mm) W1 (mm)
    TPS25530DRVR-1    WSON     DRV     6     3000      180.0      8.4      2.3   2.3    1.15   4.0    8.0     Q1
     TPS2553DBVR      SOT-23   DBV     6     3000      180.0      8.4      3.2   3.2    1.4    4.0    8.0     Q3
    TPS2553DBVR-1     SOT-23   DBV     6     3000      180.0      8.4      3.2   3.2    1.4    4.0    8.0     Q3
  TPS2553DBVR-11G4    SOT-23   DBV     6     3000      180.0      8.4      3.2   3.2    1.4    4.0    8.0     Q3
    TPS2553DBVRG4     SOT-23   DBV     6     3000      180.0      8.4      3.2   3.2    1.4    4.0    8.0     Q3
     TPS2553DBVT      SOT-23   DBV     6     250       180.0      8.4      3.2   3.2    1.4    4.0    8.0     Q3
     TPS2553DBVT      SOT-23   DBV     6     250       179.0      8.4      3.2   3.2    1.4    4.0    8.0     Q3
    TPS2553DBVT-1     SOT-23   DBV     6     250       180.0      8.4      3.2   3.2    1.4    4.0    8.0     Q3
     TPS2553DRVR      WSON     DRV     6     3000      180.0      8.4      2.3   2.3    1.15   4.0    8.0     Q2
    TPS2553DRVR-1     WSON     DRV     6     3000      180.0      8.4      2.3   2.3    1.15   4.0    8.0     Q2
    TPS2553DRVR-1     WSON     DRV     6     3000      180.0      8.4      2.3   2.3    1.15   4.0    8.0     Q2
    TPS2553DRVRG4     WSON     DRV     6     3000      180.0      8.4      2.3   2.3    1.15   4.0    8.0     Q2
     TPS2553DRVT      WSON     DRV     6     250       180.0      8.4      2.3   2.3    1.15   4.0    8.0     Q2
    TPS2553DRVT-1     WSON     DRV     6     250       180.0      8.4      2.3   2.3    1.15   4.0    8.0     Q2
   TPS2553DRVT-1G4    WSON     DRV     6     250       180.0      8.4      2.3   2.3    1.15   4.0    8.0     Q2

                                                   Pack Materials-Page 2
```

## Strona 34

```text
                                                                PACKAGE MATERIALS INFORMATION

www.ti.com                                                                                                              22-Oct-2026

 TAPE AND REEL BOX DIMENSIONS

                                                               Width (mm)
                                                                              H

                      W                                   L

*All dimensions are nominal
             Device           Package Type   Package Drawing   Pins         SPQ    Length (mm)   Width (mm)   Height (mm)
      TPS2552DBVR               SOT-23            DBV           6           3000      200.0        183.0         25.0
      TPS2552DBVR               SOT-23            DBV           6           3000      210.0        185.0         35.0
      TPS2552DBVR               SOT-23            DBV           6           3000      180.0        180.0         18.0
     TPS2552DBVR-1              SOT-23            DBV           6           3000      180.0        180.0         18.0
    TPS2552DBVR1G4              SOT-23            DBV           6           3000      210.0        185.0         35.0
      TPS2552DBVT               SOT-23            DBV           6           250       210.0        185.0         35.0
     TPS2552DBVT-1              SOT-23            DBV           6           250       180.0        180.0         18.0
     TPS2552DBVT-1              SOT-23            DBV           6           250       203.0        203.0         35.0
   TPS2552DBVT-11G4             SOT-23            DBV           6           250       180.0        180.0         18.0
      TPS2552DRVR                WSON             DRV           6           3000      210.0        185.0         35.0
      TPS2552DRVR                WSON             DRV           6           3000      182.0        182.0         20.0
     TPS2552DRVR-1               WSON             DRV           6           3000      200.0        183.0         25.0
    TPS2552DRVRG4                WSON             DRV           6           3000      182.0        182.0         20.0
      TPS2552DRVT                WSON             DRV           6           250       182.0        182.0         20.0
     TPS2552DRVT-1               WSON             DRV           6           250       200.0        183.0         25.0
   TPS2552DRVT-1G4               WSON             DRV           6           250       200.0        183.0         25.0
    TPS25530DRVR-1               WSON             DRV           6           3000      210.0        185.0         35.0
      TPS2553DBVR               SOT-23            DBV           6           3000      210.0        185.0         35.0

                                                        Pack Materials-Page 3
```

## Strona 35

```text
                                                        PACKAGE MATERIALS INFORMATION

www.ti.com                                                                                                   22-Oct-2026

             Device   Package Type   Package Drawing   Pins     SPQ     Length (mm)   Width (mm)   Height (mm)
     TPS2553DBVR-1      SOT-23            DBV           6       3000       210.0        185.0         35.0
   TPS2553DBVR-11G4     SOT-23            DBV           6       3000       210.0        185.0         35.0
    TPS2553DBVRG4       SOT-23            DBV           6       3000       210.0        185.0         35.0
      TPS2553DBVT       SOT-23            DBV           6       250        210.0        185.0         35.0
      TPS2553DBVT       SOT-23            DBV           6       250        200.0        183.0         25.0
     TPS2553DBVT-1      SOT-23            DBV           6       250        210.0        185.0         35.0
      TPS2553DRVR        WSON             DRV           6       3000       182.0        182.0         20.0
     TPS2553DRVR-1       WSON             DRV           6       3000       210.0        185.0         35.0
     TPS2553DRVR-1       WSON             DRV           6       3000       182.0        182.0         20.0
    TPS2553DRVRG4        WSON             DRV           6       3000       182.0        182.0         20.0
      TPS2553DRVT        WSON             DRV           6       250        182.0        182.0         20.0
     TPS2553DRVT-1       WSON             DRV           6       250        182.0        182.0         20.0
   TPS2553DRVT-1G4       WSON             DRV           6       250        182.0        182.0         20.0

                                                Pack Materials-Page 4
```

## Strona 36

```text
                                                                                                          PACKAGE OUTLINE
DBV0006A                                                         SCALE 4.000
                                                                                                   SOT-23 - 1.45 mm max height
                                                                                                            SMALL OUTLINE TRANSISTOR

                                               3.0                                                                C
                                               2.6
                                            1.75                                                              0.1 C
                                                             B                      A
                                            1.45
               PIN 1
         INDEX AREA

                             1
                                                                               6

                   2X 0.95
                                                                                   3.05
                                                                                   2.75
          1.9                                                                  5
                             2

                                                                               4
                                 3
                   0.50
              6X
                   0.25
                                                                                                                           0.15
        0.2        C A B                                                                       4X 0 -15       (1.1)             TYP
                                                                                                                           0.00
                                                                                                               1.45
                                                                                                               0.90
                                                              4X 4 -15

              0.25
   GAGE PLANE                                                                           0.22
                                                                                             TYP
                                                                                        0.08

     8
       TYP                           0.6
     0                                   TYP           SEATING PLANE
                                     0.3

                                                                                                                      4214840/G 08/2024

NOTES:

1. All linear dimensions are in millimeters. Any dimensions in parenthesis are for reference only. Dimensioning and tolerancing
   per ASME Y14.5M.
2. This drawing is subject to change without notice.
3. Body dimensions do not include mold flash or protrusion. Mold flash and protrusion shall not exceed 0.25 per side.
4. Leads 1,2,3 may be wider than leads 4,5,6 for package orientation.
5. Refernce JEDEC MO-178.

                                                                               www.ti.com
```

## Strona 37

```text
                                                                               EXAMPLE BOARD LAYOUT
DBV0006A                                                                             SOT-23 - 1.45 mm max height
                                                                                                     SMALL OUTLINE TRANSISTOR

                                                                 PKG
                                                 6X (1.1)
                                             1

                                  6X (0.6)
                                                                                         6

                                                                                             SYMM
                                             2                                           5
                              2X (0.95)

                                             3                                           4

                             (R0.05) TYP                         (2.6)

                                                     LAND PATTERN EXAMPLE
                                                       EXPOSED METAL SHOWN
                                                            SCALE:15X

                                                                                                        SOLDER MASK
                 SOLDER MASK                     METAL                   METAL UNDER                    OPENING
                 OPENING                                                 SOLDER MASK

         EXPOSED METAL                                        EXPOSED METAL

                                          0.07 MAX                                           0.07 MIN
                                          ARROUND                                            ARROUND

                                NON SOLDER MASK                                        SOLDER MASK
                                    DEFINED                                              DEFINED
                                  (PREFERRED)

                                                      SOLDER MASK DETAILS

                                                                                                              4214840/G 08/2024

NOTES: (continued)

6. Publication IPC-7351 may have alternate designs.
7. Solder mask tolerances between and around signal pads can vary based on board fabrication site.

                                                                www.ti.com
```

## Strona 38

```text
                                                                               EXAMPLE STENCIL DESIGN
 DBV0006A                                                                              SOT-23 - 1.45 mm max height
                                                                                                      SMALL OUTLINE TRANSISTOR

                                                                 PKG
                                                 6X (1.1)
                                             1

                                  6X (0.6)
                                                                                         6

                                                                                             SYMM
                                             2                                           5
                             2X(0.95)

                                             3                                           4

                            (R0.05) TYP
                                                                (2.6)

                                                   SOLDER PASTE EXAMPLE
                                                 BASED ON 0.125 mm THICK STENCIL
                                                            SCALE:15X

                                                                                                                   4214840/G 08/2024

NOTES: (continued)

8. Laser cutting apertures with trapezoidal walls and rounded corners may offer better paste release. IPC-7525 may have alternate
    design recommendations.
9. Board assembly site may have different recommendations for stencil design.

                                                                  www.ti.com
```

## Strona 39

```text
                                                                    GENERIC PACKAGE VIEW
DRV 6                                                          WSON - 0.8 mm max height
                                                                            PLASTIC SMALL OUTLINE - NO LEAD

  Images above are just a representation of the package family, actual package may vary.
  Refer to the product data sheet for package details.

                                                                                                  4206925/F
```

## Strona 40

```text
                                                                                                               PACKAGE OUTLINE
DRV0006D                                                             SCALE 5.500
                                                                                                           WSON - 0.8 mm max height
                                                                                                               PLASTIC SMALL OUTLINE - NO LEAD

                                                        2.1                            A
                                        B
                                                        1.9

                 PIN 1 INDEX AREA
                                                                                       2.1
                                                                                       1.9

                                  0.8
                                  0.7                                                             C

                                                                                                      SEATING PLANE

                                                                                                      0.08 C

                                                                                                                                (0.2) TYP
                                                      1 0.1                                                        0.05
                           EXPOSED                                                                                 0.00
                        THERMAL PAD

                                            3
                                                                                   4

                            2X
                                                          7
                            1.3                                                         1.6 0.1

                                                                                   6
                                            1
                        4X 0.65
                                                                                                  0.35
                                                                                             6X
                                PIN 1 ID                       0.3                                0.25
                                                          6X
                             (OPTIONAL)                        0.2                                  0.1    C A B
                                                                                                    0.05    C

                                                                                                                              4225563/A 12/2019

NOTES:

1. All linear dimensions are in millimeters. Any dimensions in parenthesis are for reference only. Dimensioning and tolerancing
   per ASME Y14.5M.
2. This drawing is subject to change without notice.
3. The package thermal pad must be soldered to the printed circuit board for thermal and mechanical performance.

                                                                     www.ti.com
```

## Strona 41

```text
                                                                                    EXAMPLE BOARD LAYOUT
DRV0006D                                                                                      WSON - 0.8 mm max height
                                                                                                    PLASTIC SMALL OUTLINE - NO LEAD

                                 6X (0.45)
                                                                    (1)
                                              1                       7

                                   6X (0.3)                                                   6

                                                                                                  SYMM           (1.6)
                                                                                                         (1.1)

                                4X (0.65)

                                                                                              4
                                              3

                         (R0.05) TYP                              SYMM

                                 ( 0.2) VIA
                                       TYP                        (1.95)

                                                      LAND PATTERN EXAMPLE
                                                        EXPOSED METAL SHOWN
                                                             SCALE:25X

                                                  0.07 MAX                                            0.07 MIN
                                                  ALL AROUND                                          ALL AROUND

                      EXPOSED                                                  EXPOSED
                        METAL                                                    METAL

                      SOLDER MASK                        METAL               METAL UNDER                          SOLDER MASK
                      OPENING                                                SOLDER MASK                          OPENING
                                   NON SOLDER MASK
                                       DEFINED                                                    SOLDER MASK
                                     (PREFERRED)                                                    DEFINED

                                                          SOLDER MASK DETAILS

                                                                                                                         4225563/A 12/2019

NOTES: (continued)

4. This package is designed to be soldered to a thermal pad on the board. For more information, see Texas Instruments literature
   number SLUA271 (www.ti.com/lit/slua271).
5. Vias are optional depending on application, refer to device data sheet. If some or all are implemented, recommended via locations are shown.

                                                                     www.ti.com
```

## Strona 42

```text
                                                                               EXAMPLE STENCIL DESIGN
DRV0006D                                                                                  WSON - 0.8 mm max height
                                                                                               PLASTIC SMALL OUTLINE - NO LEAD

                                                                 SYMM
                                             6X (0.45)
                                                                                  METAL
                                         1                       7

                              6X (0.3)                                                          6

                                                                                                    (0.45)
                                                                                                                SYMM

                            4X (0.65)
                                                                                                        (0.7)
                                                                                                4
                                         3

                       (R0.05) TYP
                                                                     (1)

                                                                 (1.95)

                                                         SOLDER PASTE EXAMPLE
                                                     BASED ON 0.125 mm THICK STENCIL

                                                       EXPOSED PAD #7
                                     88% PRINTED SOLDER COVERAGE BY AREA UNDER PACKAGE
                                                          SCALE:30X

                                                                                                                       4225563/A 12/2019
NOTES: (continued)

6. Laser cutting apertures with trapezoidal walls and rounded corners may offer better paste release. IPC-7525 may have alternate
   design recommendations.

                                                                 www.ti.com
```

## Strona 43

```text
                                         IMPORTANT NOTICE AND DISCLAIMER
TI PROVIDES TECHNICAL AND RELIABILITY DATA (INCLUDING DATASHEETS), DESIGN RESOURCES (INCLUDING REFERENCE
DESIGNS), APPLICATION OR OTHER DESIGN ADVICE, WEB TOOLS, SAFETY INFORMATION, AND OTHER RESOURCES “AS IS”
AND WITH ALL FAULTS, AND DISCLAIMS ALL WARRANTIES, EXPRESS AND IMPLIED, INCLUDING WITHOUT LIMITATION ANY
IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE OR NON-INFRINGEMENT OF THIRD
PARTY INTELLECTUAL PROPERTY RIGHTS.
These resources are intended for skilled developers designing with TI products. You are solely responsible for (1) selecting the appropriate
TI products for your application, (2) designing, validating and testing your application, and (3) ensuring your application meets applicable
standards, and any other safety, security, regulatory or other requirements.
These resources are subject to change without notice. TI grants you permission to use these resources only for development of an
application that uses the TI products described in the resource. Other reproduction and display of these resources is prohibited. No license
is granted to any other TI intellectual property right or to any third party intellectual property right. TI disclaims responsibility for, and you fully
indemnify TI and its representatives against any claims, damages, costs, losses, and liabilities arising out of your use of these resources.
TI’s products are provided subject to TI’s Terms of Sale, TI’s General Quality Guidelines, or other applicable terms available either on
ti.com or provided in conjunction with such TI products. TI’s provision of these resources does not expand or otherwise alter TI’s applicable
warranties or warranty disclaimers for TI products. Unless TI explicitly designates a product as custom or customer-specified, TI products
are standard, catalog, general purpose devices.
TI objects to and rejects any additional or different terms you may propose.
IMPORTANT NOTICE

                                                                Last updated 10/2025
```

