# SDCL1005C24NJTDF

Cewka wielowarstwowa 24 nH ± 5 %, 0402. Na longfred-v1a to **L2**, szeregowo na XTAL_P, między pinem 3 kwarcu a pinem 39 ESP32-C6. Checklist Espressifa chce dławika na tej linii, żeby harmoniczne kwarcu nie wchodziły w pasmo 2,4 GHz.

Producent: Sunlord. Numer fabryczny: **SDCL1005C24NJTDF**. 1005 to 0402 (1,0 × 0,5 mm), 24N to 24 nH, J to ±5 %. LCSC: [C74301](https://www.lcsc.com/product-detail/C74301.html).

- Katalog Multilayer Chip Ceramic Inductor, seria SDCL, rewizja 20230601. Wiersz z tabeli SDCL1005-D.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Prąd kwarcu jest mikrowatowy. DCR 0,70 Ω przy ESR kwarcu do 40 Ω nie przesuwa punktu pracy. Prąd znamionowy 300 mA jest parametrem cewki jako elementu RF, nie ograniczeniem tej linii.

SRF minimum 1600 MHz. Poniżej tej częstotliwości część jest indukcyjna. Harmoniczne 40 MHz w okolicach 1–1,5 GHz jeszcze widzą indukcyjność. Sama wartość 24 nH jest startowa; po teście RF może się zmienić, obudowa zostaje 0402.

## Wymiary SDCL1005

Dla 24 nH (≥ 12 nH, figura 2 katalogu), milimetry.

| Wielkość | Wartość |
| --- | --- |
| L | 1,0 ± 0,15 |
| W | 0,5 ± 0,15 |
| T | 0,5 ± 0,15 |
| a, wyprowadzenie | 0,25 ± 0,1 |
| Praca | −55 °C do +125 °C |

## Wiersz 24 nH

| Wielkość | Wartość |
| --- | --- |
| L | 24 nH |
| Tolerancja J | ±5 % (dla L ≥ 6,2 nH katalog daje H ±3 %, J ±5 %, K ±10 %) |
| Q minimum | 8, pomiar przy 100 MHz |
| Q typowe | 10 / 25 / 23 przy 100 / 800 / 1000 MHz |
| SRF minimum | 1600 MHz |
| DCR maksimum | 0,70 Ω |
| Prąd | 300 mA |
