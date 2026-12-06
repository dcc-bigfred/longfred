# RC0201JR-070RL

Zworka grubowarstwowa 0 Ω, 0201. Na longfred-v1a to **L3**, ostatni szeregowy element sieci CLCCL, domyślnie zwarty. Pozycja zostaje, żeby po pomiarze wstawić inną indukcyjność bez cięcia płytki.

Producent: YAGEO. Numer fabryczny: **RC0201JR-070RL**. Kod J przy zworce jest sposobem zamówienia 0 Ω, nie tolerancją procentową rezystancji. LCSC: [C106228](https://www.lcsc.com/product-detail/C106228.html).

- Karta RC_L, 2 sierpnia 2022, V.12. MSL 1.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Espressif chce w tym miejscu 0201. Prąd pinu RF jest znikomy wobec 0,5 A znamionowego zworki. Rezystancja poniżej 50 mΩ nie rusza dopasowania 50 Ω.

Zakres temperatury 0201 w tej karcie kończy się na 125 °C, nie na 155 °C jak 0402 tej samej serii.

## Wymiary

| Wielkość | mm |
| --- | --- |
| L | 0,60 ± 0,03 |
| W | 0,30 ± 0,03 |
| H | 0,23 ± 0,03 |
| I1 | 0,10 ± 0,05 |
| I2 | 0,15 ± 0,05 |

Nadruku brak.

## Elektryka

| Wielkość | Wartość |
| --- | --- |
| Moc | 1/20 W |
| Praca | −55 °C do 125 °C |
| Napięcie pracy | 25 V |
| Napięcie przeciążenia | 50 V |
| Próba napięciowa | 50 V |
| Zworka | poniżej 50 mΩ |
| Prąd znamionowy zworki | 0,5 A |
| Prąd maksymalny zworki | 1,0 A |

Montaż JLCPCB tej pozycji jest Standard, nie Economic, bo 0201. Podmiana na 0402 psuje sieć RF.
