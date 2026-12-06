# SM02B-GHS-TB(LF)(SN)

Gniazdo JST serii GH, 2 piny, raster 1,25 mm, SMT kątowe, wejście z boku. Na longfred-v1a to **J3**, kołyska w szeregu między SYS a `/VIN_LDO`.

Producent: JST. Numer fabryczny: **SM02B-GHS-TB(LF)(SN)**. (LF)(SN) to bezołowiowe wykonanie i cyna. LCSC: [C189893](https://www.lcsc.com/product-detail/C189893.html). Tego numeru jest 3 sztuki, więc na schemacie J3 ma zamiennik [Bossie BX-GH1.25-2PWT, C18077718](../C18077718-BX-GH1.25-2PWT/Bossie-BX-GH1.25-2PWT.md). Footprint zostaje ten z tej karty.

- Karta serii GH, arkusz eGH, z PDF przy C189893.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Kołyska siedzi na SYS, za BATFET ładowarki i przed LDO. Prąd tej gałęzi to prąd systemu, około 350 mA. Znamionowy prąd gniazda to 1,0 A przy przewodzie AWG 26, więc zapas jest.

GH nie jest zamiennikiem PicoBlade. J2 zostaje Molex 53261. Ten sam raster 1,25 mm nie oznacza tej samej zapadki.

Wtyk kołyski to gniazdowa strona GH, dwa przewody. Pin 1 i pin 2 rozcinają `/SYS` i `/VIN_LDO`. Polaryzacja wyłącznika mechanicznego nie ma znaczenia, byle szeregowo.

## Specyfikacja z karty GH

| Wielkość | Wartość |
| --- | --- |
| Prąd | 1,0 A AC/DC przy AWG 26 |
| Napięcie | 50 V AC/DC |
| Temperatura | −25 °C do +85 °C, razem ze wzrostem od prądu |
| Rezystancja styku | 30 mΩ na początku, 50 mΩ po testach |
| Rezystancja izolacji | 100 MΩ min |
| Wytrzymałość | 500 V AC przez minutę |
| Przewód | AWG 30 do 26, średnica izolacji 0,76 mm do 1,0 mm |
| Obudowa | PA9T, UL 94V-0, biała, z atrybutów LCSC |
| Styk | brąz fosforowy, cyna |

Wysokość wersji side-entry na rysunku złożeniowym karty: 4,25 mm. Atrybut LCSC podaje tę samą wysokość 4,25 mm, długość wzdłuż pinów 5,75 mm, szerokość 4,13 mm.

Raster 1,25 ± 0,05 mm. Dwa piny, jeden rząd. Piny pomocnicze do lutowania trzymają korpus przy montażu.

Kontakt z karty, do przewodu, to seria SSHL. Na płytkę lutuje się tylko gniazdo. Przewody kołyski zaciska się osobno.
