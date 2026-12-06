# PZ254V-12-10P

Goldpin męski 2 × 5, raster 2,54 mm, prosty, kwadratowe piny. Na longfred-v1a to **J5**, DNP. Na nim może wisieć e-papier albo OLED 0,91" na kablu. Przy szkle OLED w J10 listwa zostaje pusta.

Producent: XFCN (兴飞). Numer fabryczny: **PZ254V-12-10P**. XX w rodzinie PZ254V-12-XX to liczba pinów; 10P to 2 × 5. LCSC: [C492422](https://www.lcsc.com/product-detail/C492422.html).

- Rysunek XFCN, rew. A1, 4 czerwca 2024, „2.54 mm Pin Header Connectors”.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

J5 jest w zamówieniu THT i w BOM-ie jako DNP: footprint jest, części montaż JLCPCB nie kładzie. Wlutowanie jest ręczne, gdy pilot ma iść na goldpin, nie na taśmę J10.

Pasuje do gniazda żeńskiego XFCN PM254, dwurzędowego, z tego samego rysunku.

## Wymiary dla 2 × 5

Z tabeli rysunku, milimetry.

| Wielkość | 2 × 5 |
| --- | --- |
| A, rozstaw skrajnych pinów w rzędzie | 10,16 ± 0,25 |
| B, długość izolatora | 12,70 ± 0,35 |
| Raster | 2,54 ± 0,05 |
| Rozstaw rzędów | 2,54 ± 0,05 |
| Przekrój pinu | 0,64 × 0,64 |
| Pin nad izolatorem | 6,0 ± 0,20 |
| Pin pod izolatorem, w otwór | 3,0 ± 0,20 |
| Wysokość izolatora | 2,50 |
| Otwór w PCB | 1,0 ± 0,05, na rysunku „PCB hole” |
| Izolator | PA6T, UL 94V-0, czarny |
| Styk | mosiądz, cyna matowa albo złoto na niklu |

Wzór: A = 2,54 × (liczba pinów w rzędzie − 1), B = 2,54 × liczba pinów w rzędzie.

## Elektryka

| Wielkość | Wartość |
| --- | --- |
| Prąd | 3 A |
| Temperatura | −40 °C do +105 °C |
| Rezystancja izolacji | 1000 MΩ min |
| Wytrzymałość | 600 V AC, 1 minuta |
| Rezystancja styku | 20 mΩ maks. |

3 A to parametr pinu. Sygnały na J5 to SPI albo I²C i zasilanie wyświetlacza, miliampery.

J7 (1 × 5) i J8 (1 × 3) są innymi listwami, bez numeru LCSC w tabeli SBOM. Ten rysunek ich nie opisuje.
