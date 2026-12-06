# GD25Q64ESIGR

Pamięć NOR flash 64 Mbit, SPI / Dual / Quad, obudowa SOP-8 208 mil. Na longfred-v1a to **U2**, program ESP32-C6. Linie idą na piny 20, 21, 22, 24, 25 i 26 U1 przez zwory 0 Ω R23–R28.

Producent: GigaDevice. Numer fabryczny: **GD25Q64ESIGR**. LCSC: [C2831359](https://www.lcsc.com/product-detail/C2831359.html).

- Karta z biblioteki LCSC dla C2831359, 62 strony, GD25Q64E. Nagłówek stron: Uniform Sector, Dual and Quad Serial Flash.

Ta nota jest z 15 listopada 2026. Pinout SOP-8 jest ten sam co W25Q64JVSS. Symbol na schemacie zostaje `W25Q32JVSS`.

## Co z tego wynika dla pilota

Czip U1 w QFN40 nie ma flasha w obudowie. Bez U2 nie ma z czego wystartować w SPI boot. Karta ESP32-C6 v1.6 w tabeli 5-12, dla pamięci 3,3 V, podaje zakres zasilania flasha 2,7 V do 3,6 V i co najmniej 100 000 cykli oraz 20 lat retencji. Te same liczby są w karcie GigaDevice.

Napięcie U2 to +3V3 z U4. Kondensator przy pinie 8 to C9, 100 nF. Ten sam kondensator pełni też rolę 100 nF przy VDD_SPI, obok C12 1 µF.

Pin 7 to HOLD# (IO3). Po resecie jest wejściem HOLD#, dopóki bit Quad Enable nie przełączy go na IO3. R29, 10 kΩ do +3V3, trzyma ten pin wysoko, żeby odczyt nie wpadał w HOLD.

Sufit zegara w karcie to 133 MHz. ESP32-C6 w tabeli 5-12 podaje maksymalny zegar flasha 80 MHz. Ogranicza kontroler, nie kość.

## Piny SOP-8

Widok z karty, obudowa 8-lead SOP. Numeracja przeciwna do ruchu wskazówek, pin 1 przy ścięciu.

| Pin | Nazwa | Kierunek | Na longfred-v1a |
| --- | --- | --- | --- |
| 1 | CS# | wejście | SPICS0, R23 |
| 2 | SO (IO1) | we/wy | SPIQ, R24 |
| 3 | WP# (IO2) | we/wy | SPIWP, R25 |
| 4 | VSS | masa | GND |
| 5 | SI (IO0) | we/wy | SPID, R28 |
| 6 | SCLK | wejście | SPICLK, R27 |
| 7 | HOLD# (IO3) | we/wy | SPIHD, R26, pull-up R29 |
| 8 | VCC | zasilanie | +3V3, C9 |

Quad SPI używa IO0–IO3. WP# i HOLD# stają się wtedy dwukierunkowe. Komendy Quad wymagają nieulotnego bitu Quad Enable.

## Elektryka

Rozdział 8.5, TA od −40 °C do 85 °C, VCC 2,7 V do 3,6 V. Pierwsza tabela DC w tym rozdziale.

| Symbol | Wielkość | Warunki | Typ | Maks |
| --- | --- | --- | --- | --- |
| VCC | zasilanie, maksimum absolutne | — | — | −0,6 V do 4,2 V |
| | zakres pracy, pełne napięcie z pierwszej strony karty | — | — | 2,7 V do 3,6 V |
| ICC1 | standby | CS# = VCC, wejścia na VCC albo VSS | 12 µA | 40 µA |
| ICC2 | deep power-down | j.w. | 1 µA | 8 µA |
| ICC3 | odczyt | 133 MHz, Quad, Q otwarte | 12 mA | 20 mA |
| ICC3 | odczyt | 80 MHz, Quad, Q otwarte | 8 mA | 13 mA |
| ICC4–ICC8 | programowanie strony, zapis statusu, kasowanie | CS# = VCC | 15 mA | 25 mA |
| ILI, ILO | upływ wejścia i wyjścia | — | — | ±2 µA |

Kolejne tabele w tym samym rozdziale podają wyższe maksima standby (80 µA i 120 µA) przy innych warunkach zegara. Wiersz 12 / 40 µA jest tym z zakresu 2,7–3,6 V i CS# wysoko.

| Wielkość | Wartość |
| --- | --- |
| Pojemność | 64 Mbit |
| Interfejs | Standard SPI, Dual, Quad |
| Zegar | do 133 MHz |
| Cykle programowania i kasowania | minimum 100 000 |
| Retencja | 20 lat |
| Czas od VCC(min) do gotowości, tVSL | 1,8 ms |
| Wejście/wyjście, zakres absolutny | −0,6 V do VCC + 0,4 V |
| Przerzut na wejściu/wyjściu | −2,0 V do VCC + 2,0 V |
| Temperatura pracy z nagłówka tabeli DC | −40 °C do 85 °C |

Deep power-down wchodzi komendą B9h. Po zasileniu kość jest w standby, nie w deep power-down. Firmware pilota z tego trybu nie korzysta przy normalnym starcie.

## Obudowa

Karta ma rysunki SOP-8 150 mil, SOP-8 208 mil i SOP-16. Numer na LCSC i footprint na płytce to **208 mil**: szerszy korpus, ten sam rozstaw pinów 1,27 mm co JEDEC SOIC-8. Podmiana na 150 mil zmienia szerokość korpusu i nie siada na tym footprincie.

RoHS: tak, z karty produktu LCSC.
