# SGM41511YTQF24G/TR

Ładowarka 1S, buck synchroniczny 1,5 MHz, do 3 A, ze ścieżką NVDC i rejestrami I²C. Na longfred-v1a to **U3**. Zastępuje osobną ładowarkę liniową i tranzystor dzielenia prądu: ogniwo i system spotykają się w BATFET wewnątrz układu.

Producent: SG Micro. Numer zamówienia: **SGM41511YTQF24G/TR**. Obudowa TQFN-4×4-24L, taśma 3000 sztuk. Oznaczenie na korpusie: SGM41511, potem YTQF24 i kod daty. LCSC: [C699848](https://www.lcsc.com/product-detail/C699848.html).

- Karta z pliku PDF przypiętego do C699848. Nagłówki stron drukują wrzesień 2019. Strona produktu SG Micro podaje też nowsze rewizje; przy sporze liczy się PDF, z którego wzięte są liczby poniżej.

Ta nota jest z 15 listopada 2026. Mapa rejestrów i okno NTC: [charging.md](../../plans/charging.md).

## Co z tego wynika dla pilota

Po resecie układ ładuje domyślnymi rejestrami: **VREG = 4,208 V**, **ICHG = 2,04 A** (tabela profilu ładowania i opis bitów: ICHG[5:0] domyślnie 2040 mA, kod 100010; VREG[4:0] domyślnie 4,208 V, kod 01011). Ogniwo LP503759 ma 1200 mAh i sufit 1C. 2,04 A jest powyżej tego sufitu. Firmware ma najpierw skasować watchdog, potem wpisać ICHG i VREG, potem wyłączyć watchdog albo go karmić. Wygaśnięcie watchdoga wraca do tych domyślnych, poza IINDPM, który karta zostawia.

PSEL (pin 2) w trybie domyślnym ustawia limit prądu wejścia na żywo. Stan wysoki to **500 mA** (USB 2.0), stan niski to **2,4 A** (zasilacz). Na płytce PSEL idzie przez R36 do REGN, więc jest wysoki. REGN to około 4,5–5 V, w zakresie absolutnym pinu PSEL (6 V). Do +3V3 i do masy ten pin nie idzie.

nCE (pin 9) jest na masie. Ładowanie jest włączone sprzętowo, gdy bit CHG_CONFIG jest 1. Wyłączenie ładowania jest sprawą rejestru, nie zworki.

VAC (pin 1) karta każe zewrzeć z VBUS (pin 24). Na płytce oba siedzą na `/VBUS_FILT`, za ferrytem FB1. Piny 8 i 10 są NC i zostają otwarte. Pad odsłonięty i piny 17, 18 idą na masę, z przelotkami pod padem.

Adres I²C, 7 bitów: **0x6B**. Magistrala jest wspólna z U5, U6 i wyświetlaczem. Pull-upy to R17 i R18, 2,2 kΩ, jedna para na całą szynę. nINT (pin 7) daje impuls 256 µs w dół i ma pull-up 10 kΩ: na płytce R38 do +3V3, dalej GPIO10. nPG (pin 3) karta każe podciągnąć 10 kΩ. Na płytce wisi bez pull-upu. Status zasilania czytamy z VBUS_STAT, nie z tego pinu.

STAT (pin 4) jest otwartym drenem: w trakcie ładowania nisko, po naładowaniu i w uśpieniu wysoko, przy błędzie miga 1 Hz. Anoda D2 siedzi na REGN, katoda przez R6 2,2 kΩ na STAT. Świeci, gdy układ ładuje, także przy otwartej kołysce, bo kołyska jest na SYS, a STAT jest przy ładowarce.

## Obudowa i termika

TQFN-4×4-24L. Raster 0,5 mm plus pad. To reflow, nie lutowanie ręczne.

| Wielkość | Wartość |
| --- | --- |
| θJA | 37 °C/W |
| θJC | 24 °C/W |
| Złącze, maksimum | 150 °C |
| Praca | −40 °C do 85 °C |
| Składowanie | −65 °C do 150 °C |
| ESD, HBM | 4000 V |
| ESD, CDM | 1000 V |
| MSL z karty produktu LCSC | 3 |

## Maksimum absolutne i zakres pracy

Napięcia względem masy.

| Pin | Maksimum absolutne |
| --- | --- |
| VAC, VBUS, konwerter nie przełącza | −2 V do 20 V (przez 10 s do 28 V) |
| BTST, PMID, konwerter nie przełącza | −0,3 V do 20 V |
| SW | −2 V do 16 V; szczyt 10 ns: −3 V do 16 V |
| BTST względem SW | −0,3 V do 6 V |
| REGN, TS, nCE, nPG, BAT, SYS | −0,3 V do 6 V |
| PSEL, SDA, SCL, nINT, nQON, STAT | −0,3 V do 6 V |
| Prąd wpływający w STAT i w nINT | 6 mA |

| Wielkość | Wartość |
| --- | --- |
| VBUS, praca | 3,9 V do 13,5 V |
| Prąd wejścia i prąd DC węzła SW | 3,25 A |
| Napięcie ogniwa, praca | do 4,624 V |
| Prąd szybkiego ładowania | do 3 A |
| Prąd rozładowania ciągły przez BATFET | do 6 A |
| Częstotliwość PWM, buck i boost, 25 °C | 1400 / 1500 / 1600 kHz |
| Napięcie systemu, minimum domyślne | 3,5 V |
| Napięcie ładowania, domyślne | 4,208 V (dokładność przy 25 °C: 4,192–4,224 V) |
| Prąd ładowania, domyślny | 2,04 A |

VBUS z USB-C po ferrycie 220 Ω / 2 A siedzi w zakresie 3,9–13,5 V przy zasilaniu 5 V. 20 V z PD na to gniazdo jest już w maksimum absolutnym, a zalecane kończy się na 13,5 V. Płytka nie negocjuje PD. Rezystory CC 5,1 kΩ proszą o 5 V.

## Elementy, których karta chce przy układzie

| Element karty | Wartość z karty | Na longfred-v1a |
| --- | --- | --- |
| Kondensator VBUS | 1 µF przy pinie 24 | C2, 1 µF, 0603, 25 V |
| Kondensator PMID | 10 µF | C21, 22 µF, 0805, 10 V |
| Kondensator SYS | 20 µF, blisko pinów 15/16 | C22 i C25, po 22 µF |
| Kondensator BAT | 10 µF | C3, 10 µF, 0805, 10 V |
| Kondensator REGN | 4,7 µF, 10 V | C23, 4,7 µF, 0603, 10 V |
| Bootstrap BTST–SW | 47 nF | C24, 47 nF, 0402, 25 V |
| Dławik SW → SYS | — | L4, 1 µH, ekranowany, Isat gwarantowane 3,1 A |
| Dzielnik TS | NTC do masy, bias z REGN | RT1 9,31 kΩ z REGN, RT2 442 kΩ do masy, NTC z J2 |
| Pull-up STAT | 10 kΩ albo LED z rezystorem | D2 i R6 2,2 kΩ do REGN |
| Pull-up nINT, SCL, SDA | po 10 kΩ w tekście pinów | nINT: R38 10 kΩ; SCL/SDA: R17/R18 2,2 kΩ na całej magistrali |

PMID na płytce ma 22 µF, SYS ma dwa razy 22 µF. Karta optymalizuje pętlę pod pojemność systemu powyżej 20 µF. X5R 22 µF / 10 V w 0805 traci pojemność pod napięciem stałym; dwa równolegle zostawiają zapas względem jednego 20 µF z rysunku.

REGN zasila driver dolnego klucza i jest biasem TS oraz PSEL. Typowo 4,5 V do 5 V. Stąd anoda diody stanu, a nie z +3V3.

## Ścieżka mocy

Cztery klucze w środku: RBFET na wejściu (VBUS–PMID), HSFET, LSFET i BATFET między SYS a BAT. SYS trzyma się lekko powyżej ogniwa i nie schodzi poniżej programowalnego minimum. Gdy port nie wyrabia, prąd ładowania spada do zera, a resztę obciążenia dopycha ogniwo. To jest supplement. Kołyska J3 siedzi na SYS, przed U4. Ogniwo na J2 jest na BAT, przed kołyską, więc ładowanie trwa przy otwartym wyłączniku.

nQON (pin 12) ma wewnętrzny pull-up. Impuls niski około 1 s wyprowadza z trybu ship. Impuls około 16 s bez VBUS resetuje SYS na około 250 ms. Na płytce pin idzie tylko na TP4. Do masy go nie zwierać na stałe.

TS karta opisuje pod termistor 103AT-2. Gdy NTC nie ma, każe dać 10 kΩ / 10 kΩ. Na płytce jest NTC z pakietu i dzielnik RT1/RT2 dobrany pod okno 0–45 °C. Szczegóły liczb są w [charging.md](../../plans/charging.md).

OTG, boost do 5,15 V na VBUS, na tej płytce zostaje wyłączony. Port jest urządzeniem USB, nie hostem.
