# LQP03TN2N4B02D

Cewka warstwowa 2,4 nH, 0201, tolerancja ±0,1 nH. Na longfred-v1a to **L1**, szeregowy element sieci CLCCL przy LNA_IN. Zakres z checklisty Espressifa to 2,0–3,0 nH. 2,4 nH jest w środku tego zakresu, do korekty po pomiarze.

Producent: Murata. Numer fabryczny: **LQP03TN2N4B02D**. LCSC: [C98042](https://www.lcsc.com/product-detail/C98042.html).

- Specyfikacja odniesienia LQP03TN_02D, Spec No. JELF243C-0015T-01.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Obudowa ma zostać 0201. 0402 w tym miejscu dodaje indukcyjność ścieżki i psuje dopasowanie. Prąd znamionowy 500 mA jest o rzędy powyżej prądu pinu LNA.

DCR maksymalny 0,20 Ω nie wnosi nic do tłumienia toru 50 Ω.

## Wymiary

Dla indukcyjności od 0,6 nH do 62 nH, milimetry.

| Wielkość | Wartość |
| --- | --- |
| Długość | 0,6 ± 0,03 |
| Szerokość | 0,3 ± 0,03 |
| Wysokość | 0,3 ± 0,03 |
| Wyprowadzenie | 0,15 ± 0,05 |
| Masa typowa | 0,2 mg |

## Wiersz 2,4 nH

Kod B to ±0,1 nH, kod C byłby ±0,2 nH. Na płytce jest B.

| Wielkość | Wartość |
| --- | --- |
| L | 2,4 nH |
| Tolerancja | ±0,1 nH |
| Q, minimum | 14 |
| DCR | 0,20 Ω maks. |
| SRF, minimum | 10 000 MHz |
| SRF, typ | 12 200 MHz |
| Prąd | 500 mA |
| Praca i składowanie | −55 °C do +125 °C |

Q, DCR i prąd w tabeli karty są wspólne dla grupy wokół 2,4 nH (wiersze od 2,4 nH w górę, aż do zmiany DCR). Atrybuty LCSC dla tego numeru podają to samo: Q 14 przy 500 MHz, DCR 200 mΩ, 500 mA, SRF 10 GHz.
