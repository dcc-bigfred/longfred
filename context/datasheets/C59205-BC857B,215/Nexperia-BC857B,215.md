# BC857B,215

PNP, bin B, SOT-23. Na longfred-v1a to **Q2** i **Q3**. Q2 włącza czerwoną połówkę D3, Q3 zieloną. Oba są sterowane od strony `/STAT` i `/REGN`, opis w [charging-led.md](../../plans/charging-led.md).

Producent: Nexperia. Numer fabryczny: **BC857B,215**. Przyrostek ,215 to taśma. Oznaczenie na korpusie: **3F** plus kod fabryki. LCSC: [C59205](https://www.lcsc.com/product-detail/C59205.html).

- Karta BC856/BC857/BC858, rew. 9, 1 lipca 2022. Tytuł serii mówi 65 V, bo BC856 ma VCEO −65 V. BC857 ma −45 V.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Kolektor Q2 idzie przez R46 2,2 kΩ na anodę czerwoną D3 (pin 1). Kolektor Q3 przez R47 2,2 kΩ na anodę zieloną (pin 3). Katoda D3 jest na masie. Prąd diody przy REGN około 4,65 V, VCE(sat) rzędu 0,1 V i Vf 2,0–2,2 V wychodzi około 1 mA. To jest dwa rzędy poniżej IC = 100 mA i poniżej warunku VCE(sat) przy 10 mA.

Bin B: hFE 220 do 475 przy VCE = −5 V i IC = −2 mA. Przy prądzie bazy z R48/R50/R51 tranzystor jest w nasyceniu, nie we wzmacniaczu. Zamiana na bin A (125–250) albo C (420–800) nadal nasyci się przy tym prądzie bazy. Zostaje B, bo taki jest numer w BOM.

Pin 1 baza, pin 2 emiter, pin 3 kolektor. Symbol `Q_PNP_BEC` ma tę kolejność.

## Elektryka

Tamb = 25 °C, o ile wiersz nie mówi inaczej. Prądy PNP w karcie są ujemne; poniżej wartości bezwzględne tam, gdzie kierunek jest oczywisty, i ze znakiem przy napięciach nasycenia.

| Wielkość | Wartość | Warunki |
| --- | --- | --- |
| VCEO, BC857 / A / B / C | −45 V | baza otwarta |
| IC | 100 mA | |
| ICM | 200 mA | |
| hFE, bin B | 220 do 475 | VCE = −5 V, IC = −2 mA |
| VCE(sat) | typ −75 mV, maks. −300 mV | IC = −10 mA, IB = −0,5 mA |
| VCE(sat) | typ −250 mV, maks. −650 mV | IC = −100 mA, IB = −5 mA |
| fT | minimum 100 MHz | |
| Ptot | 250 mW | Tamb ≤ 25 °C |
| Praca, atrybut LCSC | −65 °C do 150 °C | |

Komplementarny NPN to BC847B, na płytce Q4.

## Obudowa

SOT-23 (TO-236AB). Rysunek obrysu w karcie ma datę 04-11-04. Land z tabeli lutowania: pady 0,7 mm, odstęp 0,6 mm, obrys pasty rzędu 2,9 mm na 1,9 mm. Dokładny obrys korpusu jest na figurze 14 karty, nie w tabeli landu.
