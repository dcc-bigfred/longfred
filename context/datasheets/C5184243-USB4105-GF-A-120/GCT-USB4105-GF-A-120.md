# USB4105-GF-A-120

Gniazdo USB Type-C, 16 pinów, USB 2.0, montaż na wierzchu laminatu, zaczep obudowy 1,20 mm, złoto flash. Na longfred-v1a to **J1**, na F.Cu, czołem do lewej krawędzi płytki.

Producent: GCT (Global Connector Technology). Numer fabryczny: **USB4105-GF-A-120**. LCSC: [C5184243](https://www.lcsc.com/product-detail/C5184243.html).

- Rysunek USB4105, „USB Type C Receptacle for USB 2.0, SMT Type, PCB Top Mount”, data rysunku 4 października 2019. Siatka zamówienia na tym rysunku.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Kod z siatki rysunku:

| Pole | Znaczenie | Ten wyrób |
| --- | --- | --- |
| USB4105 | rodzina, top mount | tak |
| GF | złoto flash, standard | tak |
| A | taśma | tak |
| 120 | długość zaczepu obudowy S = 1,20 mm | tak |

Inne długości zaczepu na rysunku: 060 = 0,60 mm, 075 = 0,75 mm. Footprint `USB4105-xx-A` jest wspólny. Zmienia się tylko to, jak głęboko zaczep wchodzi w otwór laminatu 1,6 mm. 1,20 mm nie przebija płytki na wylot tak jak dłuższy zaczep.

Gniazdo stoi na stronie elektroniki. Lico z przyciskami zostaje płaskie. Czoło jest równo z lewą krawędzią, więc otwór w obudowie liczy się od krawędzi laminatu, z przesunięciem w stronę F.Cu, bo korpus jest na wierzchu, nie w osi 1,6 mm.

Piny CC1 i CC2 (A5, B5) idą przez R1 i R2, 5,1 kΩ, do masy. Odczep do ADC to osobne 10 kΩ. D+ i D− (A6/B6, A7/B7) idą na D1. VBUS (A4, A9, B4, B9) idzie na FB1. Obudowa i piny GND na masę.

## Wymiary z rysunku

Milimetry. Tolerancja rysunku, o ile wymiar jej nie ma: według tabliczki X.X ± 0,30, X.XX ± 0,20, X.XXX ± 0,1.

| Wielkość | Wartość |
| --- | --- |
| Korpus, szerokość wzdłuż krawędzi PCB | 8,94 |
| Korpus, głębokość w głąb płytki | 7,35 |
| Wysokość nad laminatem | 3,21 |
| Język, szerokość | 8,34 |
| Odsunięcie czoła od krawędzi PCB | według rysunku „PCB edge”; czoło pilota jest na krawędzi |
| Zaczep S | 1,20 |
| Siła wtykania | 5 N do 20 N |
| Siła wypinania | 8 N do 20 N po teście trwałości |

Zalecany land jest na rysunku, widok od strony elementu. Pady sygnałowe i cztery otwory mechaniczne obudowy są częścią footprintu KiCad `USB_C_Receptacle_GCT_USB4105-xx-A`.

## Elektryka i mechanika

| Wielkość | Wartość |
| --- | --- |
| Prąd VBUS | 5,00 A łącznie na pinach VBUS |
| Prąd CC (A5/B5) | 1,25 A |
| Prąd pozostałych pinów | 0,25 A na pin |
| Napięcie | 48 V DC |
| Moc | 240 W w tabeli rysunku |
| Rezystancja styku | 40 mΩ na początku, 50 mΩ po teście |
| Wytrzymałość dielektryczna | 100 V AC |
| Rezystancja izolacji | 100 MΩ min |
| Praca | −40 °C do +85 °C |
| Trwałość | 20 000 cykli |
| Izolator | LCP, UL 94V-0, czarny |
| Styk | stop miedzi, złoto flash, podkład niklu min. 50 µin |
| Obudowa | stal nierdzewna, nikiel min. 30 µin |
| Płytka środkowa | stal nierdzewna |

5 A i 48 V to parametry gniazda. Ścieżka VBUS na płytce, ferryt 2 A i ładowarka z limitem 500 mA na PSEL są dużo niżej. 240 W z tabeli rysunku na tej płytce nie występuje.

Rolka: 800 sztuk, według drugiej strony rysunku.
