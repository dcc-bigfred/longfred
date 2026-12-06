# TCA9555PWR

Ekspander 16 linii na I²C, z rezystorem 100 kΩ do VCC na każdym porcie. Na longfred-v1a są dwa: **U5** pod adresem 0x20 i **U6** pod adresem 0x21. Obudowa TSSOP-24. Raster 0,65 mm.

Producent: Texas Instruments. Numer fabryczny: **TCA9555PWR**. Przyrostek PW to TSSOP, R to taśma. LCSC: [C465732](https://www.lcsc.com/product-detail/C465732.html).

- Karta TI, SCPS200E, lipiec 2009, rewizja kwiecień 2019. PDF przy C465732.

Ta nota jest z 15 listopada 2026. Mapa pinów: [b2-tca9555.md](../../plans/b2-tca9555.md).

## Co z tego wynika dla pilota

TCA9555 różni się od TCA9535 wewnętrznym pull-upem 100 kΩ na każdym P-porcie. Rysunek struktury wyjścia w karcie pokazuje ten rezystor od VCC do pinu, za rejestrem konfiguracji. Po podaniu zasilania porty są wejściami, a rezystor już ciągnie w górę. Podstawienie TCA9535PWR zostawia klawisze bez tego pull-upu.

Adres to 0100 oraz A2, A1, A0. Osiem układów na jednej magistrali. U5 i U6 dzielą SCL i SDA z U3 i z wyświetlaczem. Pull-up magistrali jest jeden: R17 i R18, 2,2 kΩ. Wewnętrzne 100 kΩ ekspandera są na portach P, nie na SCL i SDA. Karta i tak każe podciągnąć SCL, SDA i INT do VCC.

INT obu układów to otwarty dren. Na płytce wiszą razem na `/MCP_INTA` z GPIO11 i z R22, 10 kΩ.

Wolnego pinu nie zwierać do masy. Każdy taki pin bierze prąd z wewnętrznych 100 kΩ, około 33 µA przy 3,3 V. U5 ma wolne P07 i P17, U6 ma wolne P00–P07 i P17.

RESET-u nie ma. R21 z dawnego opisu MCP23017 na tej płytce nie istnieje.

## Obudowa

TSSOP-24 (PW): 7,80 mm × 4,40 mm, z tabeli obudów na pierwszej stronie. VCC to pin 24, GND pin 12, w numeracji TSSOP. Kondensator 100 nF: C26 przy U5, C27 przy U6.

| Wielkość | Wartość |
| --- | --- |
| VCC, praca | 1,65 V do 5,5 V |
| VCC, VI, VO, maksimum absolutne | −0,5 V do 6 V |
| Prąd ciągły przez VCC | 160 mA |
| Prąd ciągły przez GND | −250 mA |
| Tj maks. | 100 °C |
| Składowanie | −65 °C do 150 °C |
| ESD HBM | ±2000 V |
| ESD CDM | ±1000 V |
| Prąd spoczynkowy, maksimum z okładki | 3,5 µA |
| Zegar | do 400 kHz, fast-mode |
| IOH, prąd źródła | −10 mA |
| IOL przy Tj ≤ 85 °C | 18 mA |
| Limit zewnętrzny jednego pinu | 25 mA |
| Suma prądów źródła wszystkich IO | 160 mA, po 80 mA na oktet |
| VIH | 0,7 × VCC |
| VIL | 0,3 × VCC |
| Praca | −40 °C do 85 °C |

Przy VCC 3,3 V próg wysoki to 2,31 V. GPIO ESP32-C6 ma VIH 0,75 × 3,3 V = 2,48 V, gdy czyta INT. INT jest otwartym drenem i w spoczynku siedzi na R22, czyli na 3,3 V.

Klawisze tact zwierają port do masy. 100 kΩ wewnętrzne wystarcza do trzymania stanu wysokiego. Prąd zwartego klawisza to 3,3 V / 100 kΩ ≈ 33 µA, bez rezystora szeregowego na tych liniach. Enkoder ma osobno 100 Ω i 10 nF, bo wałek jest metalowy.

## Adresy

| A2 | A1 | A0 | Adres 7-bit |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0x20, U5 |
| 0 | 0 | 1 | 0x21, U6 |

Zapis na magistrali to adres przesunięty w lewo o bit R/W. 0x20 zapis to 0x40 na drucie.
