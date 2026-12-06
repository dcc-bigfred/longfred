# EC11E15244B2

Enkoder inkrementalny z przyciskiem, wałek pionowy 20 mm, 30 zatrzasków, 15 impulsów na obrót. Na longfred-v1a to **SW15**, pozycja RV201, THT, lutowany ręcznie. Odczep na J7: pin 1 = B, 2 = A, 3 = masa, 4 = masa, 5 = przycisk.

Producent: Alps Alpine. Numer fabryczny: **EC11E15244B2**. LCSC: [C470754](https://www.lcsc.com/product-detail/C470754.html).

- Katalog EC11 z PDF przy C470754. Wiersz zamówienia i tabela „główne specyfikacje”.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Wiersz EC11E15244B2 siedzi w bloku wałka pionowego o długości części operacyjnej 20 mm. W tym wierszu: 30 zatrzasków, 15 impulsów. Grupa ma przycisk (w tabeli „有”).

15 impulsów na obrót to 15 okresów kwadratury, 60 zboczy, jeśli liczyć każde. Firmware, które liczy pełne cykle, widzi 15 kroków na obrót. 30 zatrzasków oznacza dwa zatrzaski na impuls.

Sygnały A i B idą przez R33–R35, 100 Ω, i C18–C20, 10 nF do masy. Stała czasowa 100 Ω × 10 nF to 1 µs przy samym RC; z rezystancją źródła i pull-upem jest dłuższa. SBOM trzyma 10 nF, bo 100 nF dawało τ porównywalne z okresem odpytywania.

Wałek jest metalowy i wychodzi z obudowy. Szeregowe 100 Ω są ochroną tych GPIO, nie częścią enkodera.

Znamionowo styk ma 10 mA przy 5 V. GPIO i pull-upy są na 3,3 V, prąd styku jest daleko poniżej 10 mA.

## Specyfikacja z tabeli głównej

| Wielkość | Wartość |
| --- | --- |
| Wyjście | dwie fazy, A i B |
| Przycisk | jest, w tej grupie EC11E |
| Prąd i napięcie | 10 mA, 5 V DC |
| Żywotność | 15 000 cykli; 100 000 dla serii EC11K / EC11J, nie dla tego numeru |
| Temperatura | −40 °C do +85 °C |
| Zatrzaski / impulsy | 30 / 15 |
| Wałek | pionowy, długość części operacyjnej 20 mm |
| Montaż | prosty, THT |

Minimalne zamówienie z kolumn tabeli (Japonia / eksport) to 1200 / 2400 sztuk u Alpsa. LCSC sprzedaje sztukę z własnego magazynu; te liczby są progiem fabryki, nie płytki.

Gałka 6 mm z SBOM nasuwa się na ten wałek. Średnica wałka jest na rysunku mechanicznym katalogu (typ EC11 to 6 mm pod gałkę). Przed zakupem gałki sprawdzić rysunek wałka przy tym numerze, nie przy EC11 z osią izolowaną.
