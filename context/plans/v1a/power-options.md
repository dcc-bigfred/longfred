# Opcje zasilania: wybór termistora i koszyczek 3×AAA

Plan zmian w longfred-v1a. Nie jest jeszcze na schemacie ani na PCB. Płytka nie jest zamówiona, więc zmiany wchodzą do v1a przed zamówieniem. Stan z 2026-11-14.

Powiązane: [charging.md](charging.md), [schematics.md](schematics.md), [components.md](components.md), [oled.md](oled.md), [review-7-pre-order.md](review-7-pre-order.md), [bateria.md](../docs/src/user-guide/bateria.md).

## Po co

- Pakietów Li-Po z NTC w akceptowalnych rozmiarach trudno dostać w Europie. Dziś pakiet bez termistora nie ładuje się wcale.
- Pilot ma dać się zasilić z koszyczka z paluszkami AAA, bez Li-Po.

## Decyzje

| # | Decyzja |
|---|---------|
| P1 | **Termistor wybiera zworka JP5.** Fabrycznie mostek na termistor płytki RT3. Druga pozycja to termistor pakietu (J2.3) albo termistor zewnętrzny na J12 |
| P2 | **Kontrola temperatury zostaje zawsze.** Nie ma pozycji „stały rezystor 10 kΩ” |
| P3 | **Koszyczek 3×AAA ma osobne wejście J13.** Nie wchodzi w J2 i nie dotyka ładowarki |
| P4 | **Dopuszczone NiMH i alkaliczne.** Ogranicznik U7 trzyma za sobą najwyżej około 3,86 V, więc J10 i U4 nie widzą świeżych alkalicznych |
| P5 | **Źródło wybiera JP6** przed kołyską: `/SYS` (Li-Po, pozycja fabryczna) albo wyjście U7. JP6 to zworka lutownicza 3-padowa jak JP5 i JP7. Rezystor 0 Ω przekładany między pozycjami został odrzucony jako zbyt trudny dla użytkownika; przed połączeniem obu źródeł chroni ostrzeżenie na sitodruku i w instrukcji oraz pomiar miernikiem po przestawieniu |
| P9 | **Wejście koszyczka chroni Q1 (P-MOS)** przed odwrotnie włożonymi paluszkami. Prądu wstecznego do paluszków Q1 nie blokuje; przed nim chroni wyłącznie poprawne przestawienie JP6 i ostrzeżenie na sitodruku oraz w instrukcji |
| P6 | **Detektor U8 odcina paluszki sprzętowo** przy 3,0 V (1,0 V na ogniwo), bez udziału firmware |
| P7 | **Zworka JP7 przełącza dzielnik R7** z ogniwa na paluszki, żeby firmware widział ich napięcie |
| P8 | **Tor Li-Po zostaje bez zmian.** U3, `nCE` na masie, RT1, RT2, U4, kołyska. W pozycjach fabrycznych JP6 i JP7 sieci są elektrycznie takie same jak dziś |

## Układ

```mermaid
flowchart LR
  J13["J13 koszyczek 3xAAA"] --> Q1["Q1 AO3401A"]
  Q1 --> AAA_IN
  AAA_IN --> U7["U7 TLV75801, 3,86 V"]
  AAA_IN --> U8["U8 detektor 3,0 V"]
  U8 -.->|EN| U7
  U7 --> JP6["JP6 wybor zrodla"]
  SYS["/SYS z U3"] --> JP6
  JP6 --> J3["J3 kolyska"]
  J3 --> VIN_LDO
  VIN_LDO --> U4["U4 LDO 3V3"]
  VIN_LDO --> J10["J10 szklo OLED"]
  BAT_CELL["/BAT_CELL"] --> JP7["JP7 zrodlo pomiaru"]
  AAA_IN --> JP7
  JP7 --> R7["R7/R8 do ADC"]
```

## Termistor: JP5 i RT3

```
U3.11 TS ── /TS ──┬── RT1.1 (9,31 kΩ do /REGN)
                  ├── RT2.2 (442 kΩ do GND)
                  └── JP5.2 (środkowy)
                        JP5.1 ── /NTC_INT ── RT3 10 kΩ NTC ── GND     mostek fabryczny 1–2, napis „INT”
                        JP5.3 ── /BAT_NTC ── J2.3, J12.3              napis „EXT”
```

`/BAT_NTC` zostaje przy J2.3 i J12.3. U3.11, RT1.1 i RT2.2 przechodzą na nową sieć `/TS`.

| Pozycja JP5 | Co mierzy | Kiedy |
|---|---|---|
| 1–2, z fabryki | RT3 na płytce: temperaturę wnętrza obudowy przy ogniwie | pakiet 2-przewodowy bez NTC |
| 2–3 | termistor pakietu przez J2.3 | pakiet 3-przewodowy z NTC |
| 2–3 | termistor zewnętrzny 10 kΩ B3435 na przewodach, między J12.3 a J12.2, przyklejony do ogniwa | pakiet bez NTC, gdy ma być mierzone samo ogniwo |

- **RT3 nie mierzy ogniwa.** Pilnuje okna dla temperatury otoczenia, czyli przypadku ładowania zmarzniętego albo nagrzanego pilota. Samonagrzewania ogniwa nie widzi; przy 0,5C to według [charging.md](charging.md) około 1,5 °C.
- **RT3 stoi przy J2**, około 17 mm od U3 i 20 mm od U4, z dala od L4.
- **Okno ładowania.** RT1 i RT2 się nie zmieniają. Dla Muraty NCP15XH103 wychodzi mi około 0–45 °C, z górnym progiem przy około 45,2 °C. To obliczenie własne z wartości B, nie z tabeli producenta; trzeba je powtórzyć z tabelą R–T z karty. Dla termistora B3435 [charging.md](charging.md) D4a podaje 1,35–44,86 °C.
- **Pozycja 2–3 bez żadnego termistora** wstrzymuje ładowanie jako błąd TS (dioda miga 1 Hz). To strona bezpieczna.
- **Nie zalewać wszystkich trzech padów JP5.** Dwa termistory równolegle przesuwają próg zimna do około −13 °C.
- **Certyfikacja.** RT3 jest słabszym dowodem pod IEC 62368-1 Annex M niż termistor przy ogniwie. Do ścieżki RED zostaje pakiet z NTC albo termistor zewnętrzny; RT3 jest opcją dla samodzielnego montażu.

## Koszyczek 3×AAA: J13, Q1, U7, U8, JP6

```
J13.1 ── /AAA_RAW ── Q1.3 D
                     Q1.2 S ── /AAA_IN ──┬── U7 IN, C37 1 µF
                     Q1.1 G ── R52 100 kΩ ── GND
J13.2 ── GND                             ├── U8 VIN
                                         └── JP7.3
U8 VOUT ── /AAA_EN ── U7 EN
U7 OUT ── /AAA_LIM ──┬── C38 1 µF
                     ├── R53 442 kΩ ── R55 160 kΩ ── /AAA_FB ── R54 100 kΩ ── GND      /AAA_FB = U7 FB
                     └── JP6.3                                           napis „AAA”

J3.1 ── /SW_IN ── JP6.2 (środkowy)
                  JP6.1 ── /SYS (U3.15/16, L4.2, C22.2)                  mostek fabryczny 1–2, napis „LiPo”
```

- **`/SYS` traci bezpośrednie połączenie z J3.1.** Ścieżka 0,6 mm zostaje przecięta przy J3 i przechodzi przez JP6. Przez JP6 płynie cały prąd systemu, do 350 mA.
- **JP6 to zworka lutownicza 3-padowa** z fabrycznym mostkiem z miedzi na 1–2, ten sam footprint co JP5 i JP7. Przejście na AAA: przeciąć nożykiem mostek 1–2, sprawdzić miernikiem przerwę między padami 1 i 2, dopiero potem zalać cyną 2–3. Powrót na Li-Po: zebrać cynę z 2–3 (plecionką albo lutownicą), sprawdzić przerwę między 2 i 3, zalać 1–2. Obciążalność fabrycznego mostka przy 350 mA jest do potwierdzenia z geometrii footprintu.
- **Q1** chroni przed odwrotnie włożonymi paluszkami. Dren patrzy na J13, źródło na U7. Orientacja jak w symbolu `Transistor_FET:AO3401A`: 1 = bramka, 2 = źródło, 3 = dren. Q1 nie chroni J2: pakiet Li-Po nadal nie ma na płytce ochrony przed odwrotną polaryzacją.
- **Q1 nie blokuje prądu wstecznego.** Po włączeniu przewodzi w obie strony. Prąd do paluszków może popłynąć tylko wtedy, gdy wszystkie trzy pady JP6 są połączone (sekcja „Skutki pomyłek”).
- **U7** ustawiony dzielnikiem na `0,55 V × (1 + 602/100) = 3,86 V`. Górne ramię to R53 442 kΩ i R55 160 kΩ szeregowo: obie wartości są już na płytce, więc dzielnik nie dokłada podajnika. Przy paluszkach poniżej około 3,95 V przechodzi w dropout i przepuszcza napięcie pomniejszone o spadek (95 mV typowo, 130 mV maksymalnie przy 500 mA).
- **U8** jest zasilany z `/AAA_IN` i mierzy to samo napięcie. Poniżej 3,0 V ściąga EN U7 do masy. Histereza według opisu rodziny to typowo 5 %, czyli powrót przy około 3,15 V.
- **Kondensatory** C37 i C38 w 0603 (C5673, już na płytce). Karta U7 wymaga co najmniej 1 µF nominalnie i 0,47 µF po uwzględnieniu spadku pojemności od napięcia.

### Co wolno włożyć

| Zestaw | Napięcie | Werdykt |
|---|---|---|
| 3× NiMH | około 4,2 V po naładowaniu, 3,6 V nominalnie | tak |
| 3× alkaliczne | około 4,8 V świeże | tak; nadwyżkę ponad 3,86 V zbiera U7 |
| 3× litowe 1,5 V | około 5,4 V | nie: 0,1 V pod limitem pracy U7 (5,5 V) i około 135 °C na złączu U7 w szczycie nadawania, ponad limit 125 °C |
| 2× albo 4× AAA | 3,0 V albo ponad 6 V | nie |

### Bilans napięć i ciepła

| Wielkość | Wartość | Skąd |
|---|---|---|
| Najwyższe napięcie na `/VIN_LDO` i pinie VBAT J10 z paluszków | około 3,86 V (3,77–3,96 V z tolerancjami) | U7; mniej niż 4,11 V z pełnego Li-Po |
| U7 przy świeżych alkalicznych, 150 mA średnio | 0,14 W | (4,8 − 3,86) V × 0,15 A |
| U7 przy świeżych alkalicznych, 350 mA w szczycie | 0,33 W, około 98 °C na złączu przy 40 °C otoczenia | θJA 177 °C/W z karty; limit 125 °C |
| Najniższe napięcie paluszków dla pełnych 3,3 V przy nadawaniu | około 3,55 V, czyli 1,18 V na ogniwo | 3,43 V na U4 + spadek U7 + spadek Q1; szacunek |
| Pobór z paluszków przy wyłączonej kołysce | około 35–40 µA | U7 25 µA, dzielnik FB 5,5 µA, dzielnik R7/R8 około 7 µA, U8 1 µA |
| Pobór po zadziałaniu U8 | około 8 µA | U7 w wyłączeniu 0,1 µA, reszta bez zmian |

- **NiMH wykorzystają tylko część pojemności**, bo ich napięcie nominalne (3,6 V) leży tuż nad progiem 3,55 V. Ile, trzeba zmierzyć na egzemplarzu.
- **Kołyska nie odcina paluszków całkowicie.** U7, U8 i dzielnik stoją przed nią. 40 µA to dla ogniw około 1000 mAh ponad dwa lata, mniej niż samorozładowanie NiMH.
- **Bez firmware pilot może pod koniec rozładowania powoli się włączać i wyłączać.** Napięcie paluszków po zdjęciu obciążenia odbija więcej niż histereza U8. Firmware tłumi to, usypiając wcześniej na podstawie odczytu z JP7.

## Pomiar: JP7

```
R7.2 ── /VBAT_SENSE ── JP7.2 (środkowy)
                       JP7.1 ── /BAT_CELL        mostek fabryczny 1–2, napis „LiPo”
                       JP7.3 ── /AAA_IN          napis „AAA”
```

R7, R8 i C13 zostają na miejscu. Pomiar idzie z `/AAA_IN`, czyli przed U7, więc firmware widzi prawdziwe napięcie paluszków, a nie obcięte 3,86 V.

## Pozycje zworek

| Konfiguracja | JP5 | JP6 | JP7 |
|---|---|---|---|
| Li-Po bez NTC, stan z fabryki | 1–2 (INT) | 1–2 (LiPo) | 1–2 (LiPo) |
| Li-Po z NTC w pakiecie albo z termistorem na J12 | 2–3 (EXT) | 1–2 | 1–2 |
| 3×AAA | bez znaczenia | 2–3 (AAA) | 2–3 (AAA) |

Przestawienie każdej zworki to przecięcie nożykiem mostka 1–2 i kropla cyny na 2–3. Przy JP6 kolejność jest obowiązkowa: najpierw przecięcie, potem pomiar przerwy między padami 1 i 2, na końcu cyna.

### Skutki pomyłek

| Pomyłka | Skutek |
|---|---|
| JP6 na AAA, JP7 na LiPo | pilot działa z paluszków, ADC czyta 0 V i firmware od razu usypia |
| JP6 na LiPo, JP7 na AAA | pilot działa z Li-Po, wskaźnik pokazuje paluszki albo 0 V |
| JP6 na AAA bez paluszków | pilot nie wstaje, także przy wpiętym USB |
| JP5 na EXT bez termistora | ładowanie wstrzymane, dioda miga 1 Hz |
| **Wszystkie trzy pady JP6 połączone: cyna na 2–3 bez przecięcia mostka 1–2 albo kropla zalana na trzy pady** | **niedozwolone.** `/SYS` jest zwarte z wyjściem U7. **Z USB albo Li-Po i paluszkami o niższym napięciu niż `/SYS`:** U7 jest w pełni otwarty, przewodzi wstecz jak rezystor około 0,2 Ω i prąd rzędu kilkuset mA ładuje paluszki bez kontroli. Alkaliczne mogą wyciec; NiMH dostają do około 1,4 V na ogniwo bez zakończenia ładowania. Detektor U8 tego nie zatrzymuje, a pilot działa normalnie, więc nic nie widać. Karta U7 zabrania wyjścia wyższego od wejścia o więcej niż 0,3 V. **Z Li-Po i paluszkami o wyższym napięciu:** paluszki pchają prąd przez U7 do ogniwa (do około 3,86 V i około 0,7 A, bez kontroli temperatury). Analiza z kart katalogowych, nie pomiar |
| JP5 zalane na wszystkich trzech padach z pakietem z NTC | okno ładowania rozszerza się w dół do około −13 °C |

Żadna z dwóch poprawnych pozycji JP6 nie łączy paluszków z ładowarką. Połączenie obu źródeł to jednak zwykła pomyłka przy lutowaniu, nie celowe działanie: wystarczy zalać 2–3 bez przecięcia mostka 1–2. Groźne staje się to przy paluszkach razem z Li-Po albo z USB. Li-Po i koszyczek nie mieszczą się razem w obudowie pilota, więc przypadek z ogniwem dotyczy tylko gołej płytki na stole. USB z paluszkami mieści się w obudowie i przy zmostkowanych padach jest przypadkiem groźnym. Na płytce nie ma elementu, który łagodziłby skutki zmostkowania: zabezpieczeniem jest ostrzeżenie na sitodruku przy JP6, ostrzeżenie w instrukcji i pomiar miernikiem po przestawieniu (sekcja niżej).

### Do zrobienia w instrukcji

- [ ] W [bateria.md](../docs/src/user-guide/bateria.md) dopisać ostrzeżenie: JP6 ma mieć połączoną tylko jedną parę padów. Nie wolno łączyć wszystkich trzech, bo wtedy USB ładuje paluszki bez kontroli (ryzyko wycieku). Nigdy nie podłączać jednocześnie pakietu Li-Po i koszyczka z paluszkami.
- [ ] Tamże opisać przestawienie JP6 krok po kroku: przeciąć mostek 1–2, zmierzyć miernikiem przerwę między padami 1 i 2, zalać 2–3, zmierzyć jeszcze raz przerwę między 1 i 2, dopiero potem włożyć paluszki. Powrót na Li-Po: zebrać cynę z 2–3, zmierzyć przerwę między 2 i 3, zalać 1–2.

### Zachowanie przy USB w konfiguracji AAA

- USB nie zasila pilota i nie ładuje paluszków: `/SYS` kończy się na otwartym padzie JP6.
- Programowanie przez USB wymaga włożonych paluszków i włączonej kołyski.
- U3 dostaje VBUS bez ogniwa na J2. Stan diody STAT w tej sytuacji jest do sprawdzenia na egzemplarzu.

## Elementy

| Oznaczenie | Symbol | Footprint | Część | Połączenie |
|---|---|---|---|---|
| JP5 | `Jumper:SolderJumper_3_Bridged12` | `Jumper:SolderJumper-3_P1.3mm_Bridged12_RoundedPad1.0x1.5mm_NumberLabels` | miedź, poza BOM i poza plikiem pozycji, jak JP1–JP3 | 1 = `/NTC_INT`, 2 = `/TS`, 3 = `/BAT_NTC` |
| JP6 | jak JP5 | jak JP5 | jak JP5 | 1 = `/SYS`, 2 = `/SW_IN`, 3 = `/AAA_LIM` |
| JP7 | jak JP5 | jak JP5 | jak JP5 | 1 = `/BAT_CELL`, 2 = `/VBAT_SENSE`, 3 = `/AAA_IN` |
| RT3 | `Device:Thermistor_NTC` | `Resistor_SMD:R_0402_1005Metric` | Murata NCP15XH103F03RC, 10 kΩ 1 %, LCSC C77131, Extended | `/NTC_INT`, GND |
| J13 | `Connector_Generic:Conn_01x02` | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | same otwory, DNP, poza BOM, jak J12 | 1 = `/AAA_RAW` (plus), 2 = GND |
| Q1 | `Transistor_FET:AO3401A` | `Package_TO_SOT_SMD:SOT-23` | AO3401A, LCSC C15127, Basic | 1 G = R52.1, 2 S = `/AAA_IN`, 3 D = `/AAA_RAW` |
| R52 | `Device:R` | `Resistor_SMD:R_0402_1005Metric` | 100 kΩ 1 %, C25741, już na płytce (R36, R50) | Q1.1, GND |
| U7 | `Regulator_Linear:TLV75801PDBV` | `Package_TO_SOT_SMD:SOT-23-5` | TI TLV75801PDBVR, LCSC C2877852, Extended | IN = `/AAA_IN`, EN = `/AAA_EN`, FB = `/AAA_FB`, OUT = `/AAA_LIM`, GND |
| R53 | `Device:R` | `Resistor_SMD:R_0402_1005Metric` | 442 kΩ 1 %, C5101, już na płytce (R7, R43, R51, RT2) | `/AAA_LIM`, R55.1 |
| R55 | `Device:R` | `Resistor_SMD:R_0402_1005Metric` | 160 kΩ 1 %, C25757, już na płytce (R8) | R53.2, `/AAA_FB` |
| R54 | `Device:R` | `Resistor_SMD:R_0402_1005Metric` | 100 kΩ 1 %, C25741 | `/AAA_FB`, GND |
| C37, C38 | `Device:C` | `Capacitor_SMD:C_0603_1608Metric` | 1 µF X5R 25 V, C5673, już na płytce | C37: `/AAA_IN`, GND. C38: `/AAA_LIM`, GND |
| U8 | nowy symbol w bibliotece `longfred` | `Package_TO_SOT_SMD:SOT-23` | Torex XC61CC3002MR-G, 3,0 V, wyjście push-pull, LCSC C2456347, Extended | VIN = `/AAA_IN`, VOUT = `/AAA_EN`, VSS = GND |

Numery `JP5`–`JP7`, `RT3`, `J13`, `Q1`, `U7`, `U8`, `R52`–`R55`, `C37` i `C38` są wolne na schemacie z 2026-11-14. [v1b-001-vibration-motor.md](v1b-001-vibration-motor.md) też chce `Q1`; tam tranzystor dostaje następny wolny numer.

Numery pinów U7 i U8 brać z kart katalogowych i z symboli, nie z tego dokumentu. Biblioteka KiCad nie ma symbolu XC61C.

## Koszt

Stan magazynu i ceny z bazy JLCPCB z 2026-11-14. Stawka za nowy numer LCSC w montażu Standard ($1,53, także dla Basic) pochodzi z [charging-led.md](charging-led.md) §4 i nie była teraz sprawdzana.

| Numer | Co | Klasa | Stan | Cena |
|---|---|---|---|---|
| C77131 | RT3 | Extended | 297 944 | $0,0164 |
| C15127 | Q1 | Basic | 1 531 517 | $0,0814 |
| C2877852 | U7 | Extended | 1 088 | $0,0925 |
| C2456347 | U8 | Extended | 5 252 | $0,2335 |
| C5101 | R53 | Basic, już na płytce | — | — |
| C25757 | R55 | Basic, już na płytce | — | — |
| C25741 | R52, R54 | Basic, już na płytce | — | $0,0025 |
| C5673 | C37, C38 | już na płytce | — | $0,0278 |

Cztery nowe numery to 4 × $1,53 = **$6,12** na zamówienie. Części na jedną płytkę: około **$0,49**. Zworki JP5–JP7 oraz J13 nic nie kosztują.

## Miejsce na płytce

Nowe obrysy (courtyard) to około 108 mm²: zworki JP5–JP7 po 4,6 × 2,5 mm, U7 4,1 × 3,4 mm, U8 i Q1 po 3,9 × 3,4 mm, J13, RT3 i sześć elementów 0402/0603.

Wolne prostokąty na F.Cu między x = 30 a 56 mm, policzone z pliku płytki z odstępem 0,2 mm od ścieżek i przelotek:

| Prostokąt | Rozmiar | Kandydat |
|---|---|---|
| x 35,9–45,7, y 32,5–36,2 | 9,8 × 3,7 mm | U7 z C37, C38, R53, R54, R55 |
| x 34,7–42,7, y 49,2–51,6 | 8,0 × 2,4 mm | JP5 (tuż pod RT1 i RT2) |
| x 30,9–42,7, y 54,8–56,4 | 11,8 × 1,6 mm | RT3, R52 |
| x 51,7–54,5, y 35,8–41,6 | 2,8 × 5,8 mm | JP6 pionowo (blisko `/SYS`; sprawdzić odstęp od toru RF) |
| x 43,9–49,7, y 30,0–32,5 | 5,8 × 2,5 mm | JP7 |
| x 40,4–44,1, y 51,6–54,8 | 3,7 × 3,2 mm | Q1 albo U8 po obrocie |

Razem około 137 mm², ale w kawałkach. **Zmieszczenie nie jest potwierdzone trasowaniem**, a przypisania w tabeli są propozycją. Otwory J13 przechodzą przez obie strony, więc trzeba je sprawdzić także z przyciskami na B.Cu.

Kolejność ustępstw, gdyby zabrakło miejsca:

1. Q1, U8 i drobnica na B.Cu (montaż i tak jest dwustronny).
2. Rezygnacja z JP7: paluszki chroni wtedy tylko U8, bez wskaźnika stanu.

JP5 i RT3 mają miejsce niezależnie od reszty i mogą wejść jako pierwsze.

## Wdrożenie

Wszystkie zmiany w plikach KiCad idą przez narzędzia Konnect, nie przez edycję tekstu.

1. Próbne rozmieszczenie nowych footprintów na kopii płytki w `/tmp`. Jeśli się nie mieści, wybrać ustępstwo z listy wyżej przed ruszeniem schematu.
2. Symbol U8 w bibliotece `longfred`, z pinoutem z karty Torex.
3. Schemat, część termistora: sieć `/TS`, JP5, RT3.
4. Schemat, część AAA: J13, Q1, R52, U7, R53, R54, R55, C37, C38, U8, JP6, sieć `/SW_IN`.
5. Schemat, pomiar: JP7, sieć `/VBAT_SENSE`.
6. Pola LCSC na nowych częściach; JP5–JP7 i J13 poza BOM i poza plikiem pozycji.
7. ERC, potem przeniesienie na płytkę, rozmieszczenie i trasowanie. `/AAA_RAW`, `/AAA_IN`, `/AAA_LIM` i `/SW_IN` w klasie `Power`.
8. Sitodruk: „INT / EXT” przy JP5, „LiPo / AAA” przy JP6 i JP7, „3×AAA + −” przy J13. Przy JP6 dodatkowo ostrzeżenie, że połączona ma być tylko jedna para padów (treść do ustalenia według miejsca).
9. DRC, parytet schemat–płytka, nowe Gerbery, BOM i CPL.

## Kontrola po montażu

Bez baterii i bez USB, zworki w stanie fabrycznym:

| Pomiar | Ma być |
|---|---|
| U3.11 ↔ JP5.2 | zwarcie |
| JP5.2 ↔ masa | około 10 kΩ w temperaturze pokojowej (RT3 równolegle z RT2) |
| J2.3 ↔ U3.11 | przerwa |
| J2.3 ↔ J12.3 | zwarcie |
| U3.15 ↔ J3.1 | zwarcie (przez mostek JP6) |
| JP6.3 ↔ JP6.2 | przerwa |
| Q1.1 ↔ masa | 100 kΩ |
| J13.1 ↔ J3.1 | przerwa |
| R7.2 ↔ J2.1 | zwarcie (przez mostek JP7) |
Z zasilaczem laboratoryjnym na J13 i JP6 w pozycji AAA:

| Wejście | Ma być na `/SW_IN` |
|---|---|
| 4,8 V | około 3,86 V |
| 3,6 V | około 3,5 V |
| schodząc poniżej 3,0 V | 0 V |
| wracając powyżej około 3,15 V | napięcie wraca |
| −4,8 V (odwrotnie) | 0 V, pobór bliski zera |

## Firmware

Do bezpieczeństwa ładowania nic nie trzeba zmieniać: ładowarka nie widzi paluszków w żadnej dozwolonej pozycji zworek.

- **Typ źródła jako ustawienie.** Zakresy Li-Po (3,35–4,11 V) i 3×AAA (3,0–4,8 V) się pokrywają, więc firmware nie rozpozna źródła z samego napięcia.
- **Osobna krzywa procentów dla AAA** i próg uśpienia powyżej 3,15 V, żeby firmware uśpił pilota, zanim zadziała U8. Wartości do ustalenia przy uruchomieniu; krzywe NiMH i alkalicznych różnią się od siebie.
- **W trybie AAA nie pokazywać stanu ładowania** z rejestrów U3.

## Odrzucone warianty

| Wariant | Dlaczego nie |
|---|---|
| 3× NiMH w J2 z blokadą ładowania zworką na `nCE` (poprzedni plan roboczy) | paluszki siedzą na pinie BAT ładowarki, a bezpieczeństwo zależy od jednej zworki. Świeże alkaliczne dają 4,8 V na `/VIN_LDO`: ponad zakres pracy J10 (4,2 V) i około 150 °C na złączu U4 w szczycie |
| 2×AAA z przetwornicą TPS61023 na 3,6 V | mniejszy koszyczek, ale więcej części i miejsca (dławik, kondensatory 0805) oraz druga przetwornica obok radia. Wybrane zostały 3×AAA |
| 2×AAA z przetwornicą buck-boost zamiast U4 | przebudowa okolic U4 i przetwornica bezpośrednio na szynie radia |
| Idealna dioda LM66100 zamiast Q1 | blokadę prądu wstecznego włącza dopiero przy około 0,5 A (1 A maksymalnie), więc przy zmostkowanym JP6 nie chroni paluszków przed ładowaniem z USB; ochronę przed odwrotną polaryzacją daje taką samą jak Q1 |
| Przełącznik suwakowy w miejscu JP6 | fizycznie wyklucza połączenie obu źródeł, ale nie był dobierany; popularne miniaturowe modele mają około 0,3 A przy 350 mA w szczycie. Do rozważenia, gdyby ostrzeżenie w instrukcji nie wystarczało |
| Szeregowa dioda Schottky'ego na wejściu koszyczka | spadek około 0,3 V zjada prawie cały zapas napięcia NiMH |
| R53 jako jeden rezystor 619 kΩ (3,95 V) | nowy numer LCSC i jeden podajnik więcej; 442 kΩ + 160 kΩ z płytki dają 3,86 V |
| JP6 jako rezystor 0 Ω 0603 przekładany między dwiema pozycjami | fizycznie utrudnia połączenie obu źródeł, ale przelutowanie rezystora jest zbyt trudne dla użytkownika; dokłada też numer LCSC (C21189) i własny footprint |
| Dzielnik R7 na stałe na `/VIN_LDO` | przy wpiętym USB ADC widziałby `/SYS`, nie ogniwo |
| Detektor napięcia na EN U4 | odcinałby też Li-Po przy około 3,2 V |
| Stały dzielnik 10 kΩ / 10 kΩ na TS | ładowanie w każdej temperaturze; tylko do debugowania |
| Dwa termistory równolegle bez zworki | próg zimna spada do około −13 °C |

## Do sprawdzenia przy wdrożeniu

- Okno temperatur dla RT3 z tabeli R–T Muraty. Jeśli górny próg wypada powyżej 45 °C, wziąć Sunlord SDNT1005X103F3435FTF (C279801, B3435).
- Pinout, histereza i zachowanie wyjścia XC61CC3002MR-G poniżej 0,7 V z karty Torex.
- Pinout TLV75801PDBV z karty TI względem symbolu KiCad.
- Szerokość fabrycznego mostka w footprincie JP6 względem prądu systemu 350 mA.
- Stan diody STAT i zachowanie U3 przy USB bez ogniwa.
- Czas pracy na NiMH i na alkalicznych, z nadawaniem Wi-Fi.
- Wysokość koszyczka 3×AAA (około 12 mm) względem około 16 mm pod płytką; to osobna robota mechaniczna.

## Dokumenty do aktualizacji po wdrożeniu

[001-requirements.md](001-requirements.md) (wymóg pakietu z NTC), [charging.md](charging.md) (D4, schemat ścieżki mocy), [schematics.md](schematics.md) (§2, §3), [components.md](components.md), [002-sbom.md](002-sbom.md), [jlcpcb-order.md](jlcpcb-order.md), [bateria.md](../docs/src/user-guide/bateria.md).
