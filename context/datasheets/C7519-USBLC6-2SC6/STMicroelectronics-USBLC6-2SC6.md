# USBLC6-2SC6

Podwójny ogranicznik ESD na linie danych i na VBUS, pojemność linii do masy maks. 3,5 pF. Na longfred-v1a to **D1**, między gniazdem USB-C a rezystorami 22 Ω.

Producent: STMicroelectronics. Numer fabryczny: **USBLC6-2SC6**. Obudowa SOT23-6L. LCSC: [C7519](https://www.lcsc.com/product-detail/C7519.html).

- Karta USBLC6-2, Doc ID 11265, rew. 5, październik 2011.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Układ jest liczony na USB 2.0 do 480 Mb/s. ESP32-C6 na tym porcie robi Full Speed, 12 Mb/s. Zapas pojemności jest duży. Para D+ / D− ma mieć zbliżoną pojemność: karta podaje różnicę pojemności I/O do masy typowo 0,015 pF.

VBUS ochrony to pin 5. Na płytce pin 5 siedzi na VBUS od strony gniazda, przed ferrytem albo na tej samej sieci co piny VBUS złącza, zgodnie ze schematem D1. Linie danych: piny 1 i 6 to jedna linia (strona złącza i strona układu), piny 3 i 4 to druga. Pin 2 to masa.

Idąc od J1: D+ i D− wchodzą w stronę złącza (piny 1 i 3), wychodzą w stronę MCU (piny 6 i 4), potem R3 i R4, potem GPIO13 i GPIO12.

## Piny, widok z góry

| Pin | Nazwa |
| --- | --- |
| 1 | I/O1 |
| 2 | GND |
| 3 | I/O2 |
| 4 | I/O2 |
| 5 | VBUS |
| 6 | I/O1 |

Obudowa SOT23-6L zajmuje do 9 mm². Jest też SOT-666 (USBLC6-2P6), mniejszy, o tym samym schemacie. Na płytce jest SOT-23-6.

## Elektryka

Tamb = 25 °C, tabela 2, o ile wiersz nie mówi inaczej.

| Wielkość | Min | Typ | Maks | Warunki |
| --- | --- | --- | --- | --- |
| IRM | — | 10 nA | 150 nA | VRM = 5,25 V |
| VBR, VBUS do masy | 6 V | — | — | IR = 1 mA |
| VF | — | — | 1,1 V | IF = 10 mA |
| VCL, dowolny I/O do masy | — | — | 12 V | IPP = 1 A, 8/20 µs |
| VCL, dowolny I/O do masy | — | — | 17 V | IPP = 5 A, 8/20 µs |
| Ci/o–GND | — | 2,5 pF | 3,5 pF | VR = 1,65 V |
| ΔCi/o–GND | — | 0,015 pF | — | |
| Ci/o–i/o | — | 1,2 pF | 1,7 pF | VR = 1,65 V |
| ΔCi/o–i/o | — | 0,04 pF | — | |

| Wielkość | Wartość |
| --- | --- |
| IEC 61000-4-2, powietrze | 15 kV |
| IEC 61000-4-2, styk | 15 kV w tabeli 1 (tekst korzyści mówi o 8 kV styk jako poziom 4; tabela 1 podaje 15 kV także dla styku) |
| MIL-STD-883, metoda 3015-7 | 25 kV |
| Tj | −40 °C do 125 °C |
| Składowanie | −55 °C do 150 °C |
| Lutowanie wyprowadzeń | 260 °C, 10 s |

VRWM 5,25 V z atrybutów LCSC pokrywa się z warunkiem upływu 5,25 V. VBUS z gniazda USB-C przy 5 V jest pod tym progiem. Przebicie VBUS–masa zaczyna się od 6 V, więc przy 5 V ogranicznik jeszcze nie przewodzi prądu stałego.

GPIO ESP32-C6 mają maksimum absolutne zasilania 3,6 V. Ogranicznik trzyma udar; napięcie zacisku przy 1 A i impulsie 8/20 µs to 12 V, czyli powyżej 3,6 V. Między D1 a czipem są tylko 22 Ω. To jest ochrona ESD złącza, nie zacisk na 3,6 V.
