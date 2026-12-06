# BC847B,215

NPN, bin B, SOT-23. Na longfred-v1a to **Q4**. Włącza Q3, gdy `/STAT` jest w stanie wysokim, czyli gdy ładowarka nie świeci diody „ładuję”. Razem z Q2 i Q3 steruje dwukolorową D3.

Producent: Nexperia. Numer fabryczny: **BC847B,215**. Oznaczenie na korpusie: **1F** plus kod fabryki. LCSC: [C57668](https://www.lcsc.com/product-detail/C57668.html).

- Karta BC847x, rew. 13, 1 lipca 2022.

Ta nota jest z 15 listopada 2026. Połączenie: [charging-led.md](../../plans/charging-led.md).

## Co z tego wynika dla pilota

Pin 1 baza, pin 2 emiter, pin 3 kolektor. Symbol `Q_NPN_BEC`.

Baza Q4 dostaje `/STAT` przez R51, 442 kΩ. Gdy STAT jest wysoko (koniec ładowania, uśpienie, brak źródła), Q4 przewodzi i ściąga bazę Q3. Gdy STAT jest nisko, Q4 jest zatkany. Prąd bazy przy 4,5 V na STAT i 442 kΩ to około 10 µA. hFE binu B przy 2 mA kolektora zaczyna się od 200, więc 10 µA bazy wystarcza na kolektor rzędu 1 mA, a gałąź bazy Q3 jest jeszcze lżejsza.

## Elektryka

Tamb = 25 °C.

| Wielkość | Wartość | Warunki |
| --- | --- | --- |
| VCEO | 45 V | baza otwarta |
| IC | 100 mA | |
| hFE, bin B | 200 / 290 / 450 | min / typ / maks, VCE = 5 V, IC = 2 mA |
| hFE, cała rodzina bez binu | 110 do 800 | ten sam punkt |
| VCE(sat) | typ 90 mV, maks. 200 mV | IC = 10 mA, IB = 0,5 mA |
| VCE(sat) | typ 200 mV, maks. 400 mV | IC = 100 mA, IB = 5 mA |
| VBEsat | typ 700 mV | IC = 10 mA, IB = 0,5 mA |
| fT | minimum 100 MHz | VCE = 5 V, IC = 10 mA |
| Ptot | 250 mW | Tamb ≤ 25 °C |
| Praca, atrybut LCSC | −65 °C do 150 °C | |

Komplementarny PNP to BC857B, Q2 i Q3.

## Obudowa

SOT-23 (TO-236AB), ten sam land co BC857B. Rysunek obrysu 04-11-04, tabela lutowania z padami 0,7 mm.
