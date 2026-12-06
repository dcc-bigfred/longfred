# L-115WEGW

Dioda T-1, Ø 3 mm, dwukolorowa, czerwona wysokiej sprawności i zielona, soczewka biała rozpraszająca, trzy wyprowadzenia. Na longfred-v1a to **D3**, lutowana ręcznie na spodzie, przy złączu ogniwa. Poza montażem JLCPCB.

Producent: Kingbright. Numer fabryczny: **L-115WEGW**. LCSC: [C5879164](https://www.lcsc.com/product-detail/C5879164.html). Na LCSC nie ma PDF; karta jest ze specyfikacji DSAB9091 / 1101022771, rew. V.20A, 31 lipca 2018.

- [L-115WEGW V.20A](https://doc.platan.ru/pdf/datasheets/kingbright/L-115WEGW_V20A.pdf)

Ta nota jest z 15 listopada 2026. Połączenie i prądy: [charging-led.md](../../plans/charging-led.md).

## Co z tego wynika dla pilota

Wspólna jest katoda, pin 2, na masie. Pin 1 to anoda czerwona, przez R46 2,2 kΩ i Q2. Pin 3 to anoda zielona, przez R47 2,2 kΩ i Q3. Symbol `Device:LED_Dual_AKA` ma tę kolejność (anoda, katoda, anoda). Zamiana skrajnych nóżek zamienia kolory. Footprint `LED_D3.0mm-3`, raster 2,54 mm.

Prąd na płytce to około 1 mA. Karta mierzy jasność przy 20 mA: typowo 40 mcd, minimum 20 mcd, kąt 60°. Przy 1 mA dioda jest wskaźnikiem w rogu obudowy, nie podświetleniem.

VF przy 20 mA: czerwona typ 2,0 V, maks. 2,5 V; zielona typ 2,2 V, maks. 2,5 V. Rachunek rezystora w charging-led używa tych typów.

Maksimum prądu stałego to 30 mA dla czerwonej i 25 mA dla zielonej. 1 mA jest głęboko poniżej. Moc maksymalna 75 mW (czerwona) i 62,5 mW (zielona) przy 25 °C.

## Optyka i elektryka, TA = 25 °C

Materiał: czerwona GaAsP/GaP, zielona GaP. Soczewka biała, rozpraszająca.

| Wielkość | Czerwona | Zielona |
| --- | --- | --- |
| λ szczyt, 20 mA | 627 nm | 565 nm |
| λ dominująca, 20 mA | 617 nm | 568 nm |
| Szerokość połówkowa | 45 nm | 30 nm |
| Pojemność | 15 pF | 15 pF |
| VF typ / maks, 20 mA | 2,0 / 2,5 V | 2,2 / 2,5 V |
| IR maks, VR = 5 V | 10 µA | 10 µA |
| Iv min / typ, 20 mA | 20 / 40 mcd | 20 / 40 mcd |
| Kąt 2θ½ | 60° | 60° |
| Moc, maksimum | 75 mW | 62,5 mW |
| Prąd stały | 30 mA | 25 mA |
| Prąd szczytowy | 160 mA | 140 mA |
| Praca | −40 °C do +85 °C | tak samo |
| Lutowanie nóżek | 260 °C, 3 s i osobna nota 5 s | |

Tolerancja rysunku, gdy wymiar jej nie ma: ±0,25 mm. Obudowa T-1, średnica 3 mm. Raster nóżek mierzy się przy wyjściu z korpusu. Karta każe zostawić co najmniej 3 mm między podstawą soczewki a pierwszym zagięciem nóżki i nie giąć nóżki więcej niż dwa razy. Na płytce nóżki idą prosto w otwory, bez doginania.

Jasność ze znakiem * w tabeli karty jest odniesiona do CIE127-2007. Rozrzut jasności ±15 %.
