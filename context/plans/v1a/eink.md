# E-papier 1,54" FPC — podłączenie ER-EPD0154-2B

Szkło: [BuyDisplay 1,54", 200×200, czarno-białe, FPC](https://www.buydisplay.com/1-54-inch-epaper-200x200-spi-e-ink-display-panel-white-black), symbol katalogowy **ER-EPD0154-2B**. Karta szkła: [ER-EPD0154-2](https://www.buydisplay.com/download/manual/ER-EPD0154-2_Datasheet.pdf), pinout na stronie 7. Kondensatory, dławik, MOSFET i diody: karta kontrolera **SSD1681 rev 0.13**, rysunek 12-1 i tabela 12-1. Karta EastRising tych elementów nie podaje.

Szkło ma 31,80 × 37,32 × 0,90 mm (bez folii maskującej). Oś 37,32 mm jest szersza niż płytka 35,35 mm, więc ten dokument opisuje podłączenie, nie miejsce na obrysie. Szkło zostaje w obudowie, ogon przechodzi otworem i wpina się w ZIF. Footprint `longfred:EPD_ER-EPD0154-2B_31.8x37.32mm` nie idzie na miedź: jego pady to złocenia taśmy, nie luty.

To surowy panel SSD1681, nie moduł z pompą na własnej płytce. GDEM0097T61 z [002-sbom.md](002-sbom.md) zostawia boost na adapterze. Tutaj piny GDR, RESE, VGH, VGL, VSH i VSL wychodzą na taśmę, więc dławik, MOSFET i diody lądują przy gnieździe.

Mapa GPIO i obecne złącza: [004-schematic.md](004-schematic.md) §3 i §5. Ten plan ich nie zastępuje. J5, J9 i J10 z [oled.md](oled.md) zostają na papierze, a przy tym szkle nie są obsadzane. Jedna obsada wyświetlacza naraz. Numery poniżej są wolne po planie OLED (J10, C29–C35, R43–R45) i po tym, co już jest na schemacie.

## 1. Interfejs

4-wire SPI. BS1 na stałe do GND. Bez zworki.

| BS1 (8) | Tryb |
|---------|------|
| 0 (GND) | 4-wire SPI, bajt 8-bit, D/C# osobno — ten plan |
| 1 (+3V3) | 3-wire SPI, 9 bitów, D/C# na stałe w stanie niskim |

Zapis: bity wchodzą na SDA przy narastającym zboczu SCL, D/C# trzyma poziom przez cały bajt (SSD1681, tabela 6-2). Pin 13 na karcie EastRising nazywa się CSL, na karcie Solomon SCL. To zegar SPI. Pin 14 nazywa się SDA i jest danymi SPI, nie magistralą I2C płytki.

BUSY jest wyjściem. Wysoki poziom oznacza, że kontroler odświeża obraz albo czyta czujnik temperatury. W tym czasie SPI milczy.

## 2. Co dodać na schemat

J11 to gniazdo. Reszta siedzi przy nim. Pętle pompy bez długich ścieżek, na F.Cu, nie na licu z przyciskami. Kolumna „Solomon” to nazwa z rysunku 12-1.

| Ref | Solomon | Wartość | Sieć | Rola |
|-----|---------|---------|------|------|
| J11 | U1 | ZIF 24 pin, raster 0,5 mm, **top contact**, poziomy, zamek | tabela §4 | Gniazdo ogona. Styk od góry, tak jak złocenie ER-EPD0154-2B |
| L5 | L1 | 47 µH, prąd 500 mA | +3V3 → węzeł klucza | Dławik pompy. W tabeli 12-1: CDRH2D18 albo LDNP-470NC. CDRH2D18 ma ok. 2 mm wysokości; konkretny dławik wchodzi do SBOM |
| Q2 | Q1 | NMOS, Vds ≥ 30 V, Vgs(th) typ. 0,9 V / maks. 1,3 V, Rds(on) ≤ 2,1 Ω przy 2,5 V | G = GDR, D = węzeł klucza, S = RESE | Klucz pompy. W tabeli: Si1304BDL albo NX3008NBK |
| D4 | D1 | Schottky, Vr ≥ 30 V, If ≥ 500 mA, Vf ≤ 430 mV | anoda: węzeł klucza, katoda: VGH | Prostownik VGH. W tabeli: MBR0530 |
| D5 | D3 | jw. | anoda: VGL, katoda: węzeł C39 | Pompa ujemna, od strony VGL |
| D6 | D2 | jw. | anoda: węzeł C39, katoda: GND | Pompa ujemna, od strony masy |
| R46 | R1 | 2,2 Ω, 1%, ≥ 0,05 W | RESE → GND | Rezystor pomiaru prądu klucza. Źródło Q2 nie idzie wprost do GND |
| C36 | C0 | 1 µF, X5R/X7R, 10 V | VCI → GND | Bulk VCI. Tabela dopuszcza 6 V albo 25 V |
| C37 | C1 | 1 µF, X5R/X7R, 10 V | VDD → GND | Wyjście regulatora 1,8 V. To nie jest +3V3 |
| C38 | C2 | 1 µF, X5R/X7R, 25 V | VGH → GND | VGH dochodzi do 20 V |
| C39 | C3 | 1 µF, X5R/X7R, 25 V | węzeł klucza ↔ środek D5–D6 | Kondensator latający pompy ujemnej |
| C40 | C4 | 1 µF, X5R/X7R, 25 V | VGL → GND | VGL to około −VGH |
| C41 | C5 | 1 µF, X5R/X7R, 25 V | VSH1 → GND | Źródło dodatnie, do 17 V |
| C42 | C6 | 1 µF, X5R/X7R, 25 V | VSH2 → GND | Drugie źródło dodatnie |
| C43 | C7 | 1 µF, X5R/X7R, 25 V | VSL → GND | Źródło ujemne, do −17 V |
| C44 | C8 | 1 µF, X7R, 25 V | VCOM → GND | Tabela 12-1 chce tu X7R |
| C45 | — | 100 nF | +3V3 przy J11 → GND | Odprzężenie przy gnieździe, obok C36. Poza tabelą 12-1 |
| R47 | — | 10 kΩ | CS# → +3V3 | Panel odznaczony, zanim GPIO wstaną. Nie ma go na rysunku 12-1 |
| R48 | — | 10 kΩ | RES# → +3V3 | Reset nie wisi w czasie startu. Nie ma go na rysunku 12-1 |

Złocenie taśmy jest od góry, więc gniazdo musi łapać stronę top. FH12 i złącza tylko bottom contact tej taśmy nie złapią. Przykład, który łapie: Hirose FH34SRJ-24S-0.5SH (styki z obu stron). Numer LCSC dobiera się przy dopisaniu do [002-sbom.md](002-sbom.md).

Symbol szkła `longfred:EPD_ER-EPD0154-2B` nie wchodzi na arkusz jako drugi element na tych samych pinach. Mapę pinów trzyma ta tabela, a lutowaną częścią jest J11.

Rysunek 12-1 numeruje ZIF od GDR i pomija dwa piny NC. Numery w §4 są numerami palców EastRising, strona 7.

## 3. Pompa

Węzeł klucza to jeden punkt: koniec L5 od strony pompy, dren Q2, anoda D4 i dolna okładka C39. Drugi koniec L5 idzie na +3V3 (VCI). Dławik nie ma polaryzacji.

```
+3V3 ---- L5 ---- węzeł klucza ---- D4 (anoda→katoda) ---- VGH ---- C38 ---- GND
                      |  |
                      |  C39
                      |  |
                      |  +---- D6 (anoda→katoda) ---- GND
                      |  |
                      |  +---- D5 (katoda) ; anoda D5 = VGL ---- C40 ---- GND
                      |
                     dren Q2
                     bramka Q2 = GDR (pin 2)
                     źródło Q2 = RESE (pin 3) ---- R46 2,2 Ω ---- GND
```

VDDIO (pin 15) jest zwarte z VCI (pin 16) i oba idą na +3V3. VDD (pin 18) zostaje przy C37. VPP (pin 19) zostaje otwarty: to napięcie programowania OTP, około 7,5 V, i ten plan OTP nie programuje.

## 4. Piny J11

Numer pinu J11 = numer palca taśmy. Pin 1 taśmy jest z lewej, gdy strona świecąca jest do góry, a ogon w dół. Obrót J11 na płytce da się zamknąć dopiero po rysunku zagięcia przez otwór, bo obrót ogona potrafi przenieść pin 1 na drugi koniec rzędu.

| Pin | Nazwa | Dokąd |
|-----|--------|--------|
| 1 | NC | otwarty. Nie zwierać z pinem 4 |
| 2 | GDR | bramka Q2 |
| 3 | RESE | źródło Q2 i R46 |
| 4 | NC | otwarty. Nie zwierać z pinem 1 |
| 5 | VSH2 | C42 do GND |
| 6 | TSCL | otwarty. Czujnik temperatury jest w kontrolerze |
| 7 | TSDA | otwarty. To nie jest `I2C_SDA` |
| 8 | BS1 | GND |
| 9 | BUSY | `EPD_BUSY` (GPIO23) |
| 10 | RES# | `EPD_RST` (GPIO22), R48 do +3V3 |
| 11 | D/C# | `EPD_DC` (GPIO21) |
| 12 | CS# | `EPD_CS` (GPIO20), R47 do +3V3 |
| 13 | CSL / SCL | `EPD_SCK` (GPIO19) |
| 14 | SDA | `EPD_MOSI` (GPIO18). Dane SPI w stronę panelu |
| 15 | VDDIO | +3V3, zwarte z pinem 16 |
| 16 | VCI | +3V3, C36 i C45 do GND, drugi koniec L5 |
| 17 | VSS | GND |
| 18 | VDD | C37 do GND. Wyjście 1,8 V, nigdzie dalej |
| 19 | VPP | otwarty |
| 20 | VSH1 | C41 do GND |
| 21 | VGH | katoda D4, C38 do GND |
| 22 | VSL | C43 do GND |
| 23 | VGL | anoda D5, C40 do GND |
| 24 | VCOM | C44 do GND |

## 5. Jakie linie pociągnąć

Sześć linii już jest na J5. J11 wpina się w te same sieci, bez nowych GPIO. J9 niesie pięć z nich, bez BUSY.

| Sieć | Skąd | Dokąd na J11 |
|------|------|----------------|
| `EPD_SCK` | GPIO19, już na J5.5 i J9.4 | pin 13, CSL |
| `EPD_MOSI` | GPIO18, już na J5.6 i J9.5 | pin 14, SDA |
| `EPD_CS` | GPIO20, już na J5.7 i J9.3 | pin 12, CS# |
| `EPD_DC` | GPIO21, już na J5.8 i J9.2 | pin 11, D/C# |
| `EPD_RST` | GPIO22, już na J5.9 i J9.1 | pin 10, RES# |
| `EPD_BUSY` | GPIO23, już na J5.10 | pin 9, BUSY |
| `+3V3` | szyna za U4, klasa 0,4 mm z [nets.md](nets.md) | pin 15, pin 16 i L5 |
| GND | strefa | pin 8, pin 17, R46, katoda D6 oraz drugie końce C36–C38 i C40–C45 |

Sześć linii GPIO zostaje przy 0,2 mm. Średni prąd odświeżania szkła to 2 mA (karta EastRising, I UPDATE). Impuls klucza jest lokalny: tabela 12-1 wymiaruje L5, Q2 i diody na 500 mA, a pętla L5–Q2–D4–C39 zostaje przy J11.

Przy J11 zostają, i nie idą przez płytkę: L5, Q2, D4, D5, D6, R46, C37–C44 oraz sieci VDD, VGH, VGL, VSH1, VSH2, VSL, VCOM, GDR i RESE. VGH to do 20 V, VGL do około −20 V, VSH do 17 V, VSL do −17 V.

Zostają odłączone od tego panelu:

- `I2C_SDA` / `I2C_SCL` (GPIO6/7). Zostają przy MCP i SGM41511. TSCL i TSDA to osobny port czujnika w SSD1681, tu otwarty.
- VDD z +3V3. Pin 18 jest wyjściem regulatora.
- Piny 1, 4 i 19. Zostają otwarte, a 1 i 4 osobno.

## 6. Firmware

Dziś `variant-longfred-v1` rysuje SSD1306 po I2C, adres 0x3C, bufor 128×32 (`DisplaySize128x32` w `crates/firmware/src/board/variants/mod.rs`). GPIO18–23 są nazwane pod e-papier w `longfred_v1.rs` i przy obsadzonym OLED nie są używane. Sterownika SSD1681 w drzewie nie ma. Samo podłączenie tego szkła go nie zapali.

Odświeżenie czeka na opadnięcie BUSY. Przebieg fali siedzi w OTP panelu. Odczyt statusu po SPI wraca tym samym pinem SDA; do zwykłego rysowania wystarcza zapis na `EPD_MOSI`.
