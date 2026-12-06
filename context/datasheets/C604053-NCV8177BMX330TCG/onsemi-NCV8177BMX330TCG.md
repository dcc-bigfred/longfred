# NCV8177BMX330TCG

LDO 3,3 V, 500 mA, bez rozładowania wyjścia po wyłączeniu, obudowa XDFN4 1,0 × 1,0 mm. Na longfred-v1a to **U4**. Wejście to `/VIN_LDO`: SYS za kołyską J3. Wyjście to +3V3 dla U1, U2, U5, U6 i logiki wyświetlacza.

Producent: onsemi. Numer fabryczny: **NCV8177BMX330TCG**. Litera B w środku numeru to wariant bez rezystora rozładowania wyjścia. 330 to 3,30 V. LCSC: [C604053](https://www.lcsc.com/product-detail/C604053.html).

- Karta onsemi NCV8177, ta sama treść co PDF przy C604053. Symbol mikro w ekstrakcji tekstu bywa drukowany jako „m”; jednostki poniżej są zgodne z nagłówkiem karty (60 µA, 1,0 µF, 54 µVRMS) i z atrybutami LCSC.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Pin 3, EN, jest zwarty z pinem 4, IN. Próg stanu wysokiego to minimum 1,0 V. `/VIN_LDO` przy ogniwie jest od okolic odcięcia pakietu do 4,2 V, więc EN jest wysoko, dopóki kołyska podaje SYS. Otwarta kołyska odcina wejście i EN razem.

Wariant B nie ściąga wyjścia do masy po zaniku EN. Szyna +3V3 opada wtedy pojemnością i poborem, bez dodatkowego rezystora 60 Ω, który ma tylko wariant A.

Karta mierzy stabilność przy CIN = COUT = 1,0 µF. Na płytce wejście ma C4, 4,7 µF, 25 V, X7R, 0805. Wyjście ma C5, 10 µF, 10 V, X5R, 0805, przy pinach VDDA ESP32, oraz 100 nF przy pinach. Warunek projektu, z tej karty i z DC bias ceramiki, to co najmniej 0,8 µF pojemności efektywnej na wyjściu i ESR poniżej 0,5 Ω. 1 µF w 0402 na wyjściu tego warunku nie spełnia.

θJA dla XDFN4 to 223 °C/W (płytka JEDEC JESD51-7). Przy 500 mA i dropout 110 mV straty są około 55 mW, a przy większej różnicy VIN−VOUT rosną liniowo. Wejście z SYS, nie z VBUS 5 V, trzyma tę różnicę przy napięciu ogniwa albo przy VSYS_MIN, czyli w okolicach pół wolta, nie przy dwóch woltach z USB.

## Piny XDFN4

| Pin | Nazwa | Na longfred-v1a |
| --- | --- | --- |
| 1 | OUT | +3V3 |
| 2 | GND | masa |
| 3 | EN, aktywny wysoki | zwarty z IN, `/VIN_LDO` |
| 4 | IN | `/VIN_LDO`, C4 |
| EPAD | — | masa |

Wysokość obudowy z pierwszej strony karty: 0,4 mm. Obrys 1,0 × 1,0 mm.

## Elektryka

Warunki tabeli, o ile wiersz nie mówi inaczej: VIN = VOUT + 0,5 V albo 1,6 V, co wyższe; VEN = 1,2 V; IOUT = 1 mA; CIN = COUT = 1,0 µF; TJ = 25 °C. Wartości pogrubione w karcie obowiązują od −40 °C do 125 °C.

| Wielkość | Min | Typ | Maks | Warunki |
| --- | --- | --- | --- | --- |
| VIN, maksimum absolutne | −0,3 V | — | 6,0 V | |
| EN, maksimum absolutne | −0,3 V | — | 6,0 V | |
| VIN, praca | 1,6 V | — | 5,5 V | |
| TJ | −40 °C | — | 125 °C | |
| TA | −40 °C | — | 125 °C | maksimum absolutne |
| TJ(max) | — | — | 150 °C | |
| VOUT, 3,3 V nominalnie | −0,8 % | 3,3 V | +0,8 % | TJ 25 °C, VOUT ≥ 1,8 V |
| VOUT w pełnym TJ | −2,0 % | — | +1,0 % | |
| Regulacja linii | — | 0,02 %/V | 0,15 %/V | |
| Regulacja obciążenia | — | 1 mV | 10 mV | 1 mA do 500 mA |
| Dropout | — | 110 mV | 190 mV | 500 mA, 3,0 V ≤ VOUT < 3,6 V |
| IQ | — | 60 µA | 90 µA | IOUT = 0 |
| Prąd standby | — | 0,1 µA | 1,5 µA | VEN = 0 |
| Limit prądu | 510 mA | 800 mA | — | VOUT o 100 mV poniżej nominalnego, VIN ≥ 1,75 V |
| Prąd zwarcia | 510 mA | 800 mA | — | VOUT = 0, VIN ≥ 1,75 V |
| VEN wysoki | 1,0 V | — | — | |
| VEN niski | — | — | 0,4 V | |
| PSRR | — | 75 dB | — | 1 kHz, tętnienie 0,2 Vpp, IOUT 30 mA |
| Szum wyjścia | — | 54 µVRMS | — | 10 Hz do 100 kHz |
| Wyłączenie termiczne | — | 175 °C | — | histereza 20 °C |

Dropout 110 / 190 mV przy 3,3 V oznacza, że przy 500 mA wejście ma być co najmniej około 3,41 V typowo i 3,49 V w maksimum. Domyślne VSYS_MIN ładowarki to 3,5 V. Koniec ogniwa przy 3,4 V jest już na granicy tej liczby, zanim U1 wejdzie w brązowe 3,0 V.

Limit prądu zaczyna się od 510 mA. Szczyt nadawania ESP32-C6 z karty v1.6 to 354 mA przy 21 dBm 802.11b. Zostaje zapas na ekspandery i wyświetlacz, dopóki firmware nie trzyma radia na pełnej mocy razem z białym OLED-em.

θJA 223 °C/W jest liczbą płytki JEDEC, nie obudowy pilota. Przy stratach rzędu 0,1 W przyrost złącza nad otoczeniem jest rzędu dwudziestu stopni na tej liczbie i mniej, gdy pad siedzi na płaszczyźnie masy czterowarstwowej płytki.
