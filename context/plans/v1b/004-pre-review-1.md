# 004 — Pre-review 1 planów v1b (000–003)

Data: 2026-11-22. Przedmiot: [000-intro.md](000-intro.md), [001-usb-version.md](001-usb-version.md), [002-changes.md](002-changes.md), [003-schematics.md](003-schematics.md). Stan płytki: schemat `boards/longfred-v1b/` to nadal ESP32-C6 (0 wystąpień LPC55 w `longfred-v1b.kicad_sch`), więc review dotyczy planu przed rysowaniem.

Źródła sprawdzeń:

- karty w repo: `context/datasheets/C5194741-LPC55S69JBD100K/` (karta Rev 2.5, AN13033 Rev 2.2, errata Rev 2.8), `C55266-TPS2553DBVR/`, `C919459-TPS61023DRLR/`, `C293630-53261-0371/`;
- geometria `boards/longfred-v1a/longfred-v1a.kicad_pcb` (pady J6, H3, J7, Edge.Cuts, stackup), reguły `longfred-v1b.kicad_pro`;
- `context/others/RED-Guide-2014-53-EU-2018-06-05.md`;
- źródła wiedzy w workspace, ścieżki względem `contexts/longfred/`: `knowledge-sources/emc-compliance-book/` (Montrose), `knowledge-sources/emc-compliance-guide/`, `knowledge-sources/80211r-80211k-80211v-80211w-fast-transition-roaming/`, `knowledge-sources/aos-roaming-final/`, `knowledge-sources/ieee-80211ax/`, `knowledge-sources/ehci-specification-for-usb/`.

Waga uwag:

| Znak | Znaczenie |
|---|---|
| **B** | blokuje następny etap (rysowanie schematu albo layout), bo plan jest wewnętrznie sprzeczny albo nie da się go wykonać |
| **W** | ważne: zmienia schemat, BOM, dokumentację albo plan testów; do zamknięcia przed zamówieniem |
| **D** | drobne: porządek, spójność, margines |

Pewność jak w 001, plus dwa znaczniki: **[SPRAWDZONE]** — w karcie albo pliku z repo; **[ANALIZA]** — mój rachunek z danych w repo; **[DO WERYFIKACJI]** — wiedza spoza repo, do potwierdzenia przed decyzją.

## 0. Podsumowanie

Plan jest dojrzały. Mapa pinów LPC55S69 zgadza się z kartą, priorytety z 000 przekładają się na konkretne elementy, a uzasadnienia EMC i ESD mają źródła. Najważniejsze uwagi:

| # | Waga | Temat | Gdzie | Skrót |
|---|---|---|---|---|
| 1 | **B** | Kwarc Y1 leży w korytarzu pary USB | 003 §2.8, §3 | Y1 (y 31,5–34,5) wchodzi w korytarz W1 (y 30,5–32). Wymóg „para ≥ 2,5 mm od kwarcu” jest tam niewykonalny. Para powinna iść nad otworami joysticka, y ≈ 26,5–28 (§4.1) |
| 2 | **W** | J2 może być ciągle przeciążony | 002 §4.1 | TPS2553 w przeciążeniu trzyma stały prąd i sam nie rozłącza. Odbiornik 0,5–0,65 A daje z ogniwa ~1,0–1,2 A ciągle, przy ratingu J2 1,0 A. Słowo „chwilowo” w tabeli jest błędne (§2.1) |
| 3 | **W** | Roaming 802.11r/k/v zależy od firmware dongla | 001 §4 | AIC8800 to najpewniej FullMAC. Wtedy FT robi firmware dongla, nie suplikant na MCU. Sprawdzić na PC, zanim zamówimy płytkę (§3.1) |
| 4 | **W** | Budżet 8 h opiera się na liczbach katalogowych | 001 §5, 002 §7.1 | Próg 8 h z OLED-em to ≤ ~60 mA średnio z 5 V po stronie dongla. Zmierzyć TX1U miernikiem USB już teraz (§5.3) |
| 5 | **W** | Host prawdopodobnie ładuje firmware do dongla | 001 §4 vs 002 §3.4 | 001 mówi „host nie wozi bloba”. Sterownik AIC8800 na Linuksie ładuje pliki `fw_*`/`fmacfw*`. Licencja bloba dotyczy kitu na sprzedaż (§3.2) |
| 6 | **W** | Aktualizacja firmware w kicie | 002 §3.1, §7 | Dziś aktualizacja to tylko UART po zdjęciu skorupy. CRA (raportowanie od 11.09.2026, pełne wymagania od 11.12.2027) potrzebuje drogi aktualizacji dla użytkownika. Rekomendacja: USB0 FS na porcie ładowania (§7.1) |
| 7 | **W** | Warstwa B.Cu odnosi się do dzielonej In2 | 002 §5.5, 003 §3 | W stackupie JLC04161H-3313 rdzeń In1–In2 ma 1,265 mm. Ścieżki B.Cu zamykają prąd powrotny przez In2, a In2 jest podzielona na +3V3, pas 5 V i GND (§4.4) |
| 8 | **D** | 001 nieaktualny | 001 całość | Nadal opisuje STM32U5 i boost za kołyską. Brak nagłówka „zastąpione przez 002” (§8) |

Reszta to poprawki spójności i marginesy (§4–§8). Lista działań w §9.

## 1. Sprawdzone, bez uwag

- **Mapa pinów 002 §3.5** — wszystkie 29 GPIO, piny zasilania (15, 16, 17, 25, 38, 39, 44–51, 63, 69, 75, 84, 95, 96, 100), USB1 (33–38), RESETN 32 i XTAL32M zgadzają się z tab. 3 karty Rev 2.5 (kolumna HLQFP100). Funkcje alternatywne też: PIO1_7 f4 = SCT0_GPI4, PIO0_17 f3 = SCT0_GPI7, PIO1_30 f4 = USB1_OVERCURRENTN, PIO1_1 f5 = HS_SPI_SSEL1, PIO0_26 f9 = HS_SPI_MOSI, PIO1_2/PIO1_3 f6 = HS_SPI_SCK/MISO, PIO0_10 f6 = SWO, PIO0_13/14 = prawdziwy open-drain. [SPRAWDZONE]
- **Orientacja U1 (003 §1.1)** — obrót o 180° bez odbicia daje dokładnie opisany układ: 1–25 prawy bok od dołu, 26–50 górny od prawej, 51–75 lewy od góry, 76–100 dolny od lewej. [ANALIZA]
- **Układ narastania Q5** — topologia zgodna z AN13033 rys. 17–18: C1 między G a S, R1 z G do GND, PMOS przed VBAT_DCDC. [SPRAWDZONE] Szczegół o D5 w §5.1.
- **Errata USB.7** — „Only one transaction (MULT = 01b) can be issued per micro-frame”, pole Mult jest w PTD (errata §3.24). Odczyt w 002 §3 jest poprawny: przy jednym pakiecie bulk 512 B na mikroramkę limit to ~4 MB/s, czyli dużo ponad potrzebę pilota. [SPRAWDZONE]
- **TPS61023** — 1,8 V minimum do startu, dolina prądu 2,7/3,7 A, auto-PFM, „true disconnection”, start 700 µs. Wszystko zgodne z kartą. Przy VIN 3,0 V daje ~1,4 A wyjścia, więc kolejność ograniczeń boost > klucz jest zachowana. [SPRAWDZONE]
- **TPS2553** — ESD na OUT ±8 kV kontakt / ±15 kV powietrze, ochrona przed prądem wstecznym, rDS(on) DBV 85 mΩ typ. / 135 mΩ maks. [SPRAWDZONE]
- **Rezonans FB2 z pojemnością portu** — ~1 µH ferrytu przy niskiej częstotliwości wobec ~25 µF efektywnie za nim daje rezonans ~30 kHz. Tłumią go DCR FB2 (70 mΩ), ścieżka In2 i rDS(on) klucza, Q ≈ 2. Bez dzwonienia wartego uwagi. [ANALIZA]
- **Impedancja pary USB** — klasa `USB` w `longfred-v1b.kicad_pro`: szerokość 0,15 mm, szczelina 0,17 mm. Na stackupie z płytki (prepreg 0,0994 mm, Cu 35 µm, εr ≈ 4,1) przybliżenie mikropaska daje Z_diff ≈ 92–96 Ω, z soldermaską ~90 Ω. Mieści się w 90 Ω ±10 %. Potwierdzić kalkulatorem JLCPCB dla JLC04161H-3313 i zamówić z kontrolą impedancji. [ANALIZA]
- **Ochrony ESD (002 §5)** — rezystory przy układzie, klampy przy złączu, metal pod palcem do GND, szew masy. To zgadza się z Montrose (`knowledge-sources/emc-compliance-book/06-esd-protection.md`) i z zasadą, że prąd wyładowania ma płynąć masą. Bez uwag do zasady.

## 2. Bezpieczeństwo ogniwa (priorytet 1)

### 2.1 [W] Klucz TPS2553 trzyma stały prąd i sam nie rozłącza — J2 może być ciągle przeciążony

Karta SLVS841G: „The TPS255x family enters constant-current mode while…”, rys. A: „TPS255x parts enter constant current mode during current limit condition; TPS255x-1 parts latch off”. [SPRAWDZONE] Wersja bez `-1` nie rozłącza się przy przeciążeniu. Utrzymuje prąd progu (550–667 mA) aż do wyłączenia termicznego i wtedy pracuje cyklicznie. FAULT opada po 3–11 ms.

Wiersz „próg klucza, maksimum … chwilowo, do zadziałania klucza” w 002 §4.1 jest więc błędny. „Zadziałanie” klucza to ograniczenie prądu, nie odcięcie. Prąd zostaje.

Groźniejszy jest przypadek poniżej progu. Odbiornik ciągły 0,5–0,65 A nie wywoła FAULT na egzemplarzu z progiem bliżej 667 mA. Przykłady: wentylatorek USB, lampka, telefon wpięty do „portu rozszerzeń” albo dongle w pętli nadawania. [ANALIZA]

| Wyjście 5,1 V ciągle | Z ogniwa przy 3,35 V, η = 85 % | + system 0,1 A | J2 (1,0 A) |
|---|---|---|---|
| 0,50 A | 0,90 A | 1,00 A | 100 % |
| 0,60 A | 1,07 A | 1,17 A | 117 % |
| 0,65 A | 1,16 A | 1,26 A | 126 % |

Rating styku jest cieplny (002 §4.1 sam to mówi), a ten stan może trwać godzinę. Nota `C293630-53261-0371/Molex-53261-0371.md` dalej uzasadnia 1 A gniazda prądem systemu ~350 mA. Dla v1b ten wniosek jest nieaktualny.

Propozycja, od najtańszej:

1. **Firmware: polityka portu, wpisana do 002 §7.** (a) FAULT/USB1_OVERCURRENTN → `USB_A_EN` nisko od razu, ponowna próba najwyżej co kilka sekund, po N próbach port wyłączony do restartu. (b) Brak enumeracji w ciągu ~2 s od podania zasilania → `USB_A_EN` nisko. To łapie odbiorniki, które nic nie wyliczają, czyli wentylatory i lampki. (c) Port zostaje zasilony tylko dla urządzenia z listy VID/PID (rodzina AIC8800 i ewentualnie hub). To zamyka przypadek „telefon w porcie rozszerzeń”.
2. **Instrukcja i sitodruk**: port rozszerzeń jest do dongla, nie do ładowania innych urządzeń.
3. Opcjonalnie sprzętowo: pomiar prądu boosta zamiast samego R64 0 Ω. Na przykład 20–50 mΩ i wzmacniacz prądu na wolne ADC. Daje firmware twardą liczbę do odcięcia i przy okazji mierzy budżet z §5.3. Druga droga to złącze ogniwa ≥ 2 A, ale to zmiana pakietu (Akyga ma wtyk 51021).

Pkt 1 wystarczy, jeśli zostanie wpisany jako wymaganie firmware, a nie „dobra praktyka”.

### 2.2 [W, warunkowo] Odwrotna polaryzacja ogniwa w kicie

Nota J2: „Zamiana 1 z 2 przykłada ogniwo odwrotnie do pinu BAT ładowarki”. 000 §6 wymaga, żeby pomyłka przy montażu nie prowadziła do niebezpiecznego stanu ładowania. Jeśli ogniwo nie jest w kicie i użytkownik kupuje pakiet sam, kolejność przewodów we wtyku 51021 bywa u różnych dostawców różna. Odwrotnie wpięte ogniwo niszczy U3 i grzeje pakiet.

- Jeśli pakiet jest w kicie: wystarczy zapis w 000/instrukcji, że wolno używać tylko pakietu z kitu.
- Jeśli nie: potrzebna jest ochrona na płytce. To osobne opracowanie, nie jeden element. [ANALIZA]
  - Typowy PMOS z bramką do GND (dren do ogniwa, źródło do U3.BAT) chroni tylko bez ładowarki. Po wpięciu portu ładowania U3 podaje napięcie na źródło, V_GS ≈ −4 V i tranzystor otwiera się niezależnie od polaryzacji ogniwa. Ładowarka ładuje wtedy odwrotnie wpięte ogniwo. NMOS w minusie z bramką na plusie ogniwa ma ten sam problem przez diodę podłożową. **Ten wariant odpada.**
  - Kierunki do sprawdzenia: (a) dioda Schottky w kierunku zaporowym na zaciskach J2 jako crowbar. Przy odwróceniu zwiera ogniwo i wyzwala zabezpieczenie zwarciowe PCM pakietu. Do sprawdzenia: napięcie ujemne na U3.BAT w czasie zadziałania PCM wobec maksimum z karty SGM41511 i pakiety bez PCM. (b) tranzystor w torze ogniwa z bramką sterowaną napięciem mierzonym na samych zaciskach ogniwa, z blokadą ładowania przy odwróconej polaryzacji.
  - Koszt jest dopuszczalny według 000 §6, bo poprawia bezpieczeństwo ogniwa. Najprostsze i najpewniejsze nadal jest ogniwo z wtykiem w kicie.

### 2.3 [D] Nota J2 do aktualizacji

`Molex-53261-0371.md`, „Co z tego wynika”: dopisać, że w v1b przez J2 płynie prąd dongla (do ~1 A, tabela 002 §4.1), i odesłać do §2.1 tego review.

## 3. Łączność i stos USB (priorytety 2–3)

### 3.1 [W] Roaming 802.11r/k/v jest funkcją firmware dongla, nie suplikanta na MCU

001 §4 zakłada: „k, v i r są suplikantem na STM32 … Dongle wysyła ramkę, którą host zbuduje”. To prawda dla kart SoftMAC (mac80211). AIC8800 ma na Linuksie sterownik `aic8800_fdrv` i firmware `fmacfw*.bin`, czyli **FullMAC** na bazie RivieraWaves. [DO WERYFIKACJI] W FullMAC uwierzytelnienie, asocjację i reasocjację robi firmware dongla na polecenie „połącz”. Host dostaje tylko wynik.

Skutki:

- **802.11r (FT):** ramki FT Authentication i FT Reassociation (kroki 5–8 w `knowledge-sources/aos-roaming-final/01-content-pages-001-030.md`) musi wysłać firmware dongla, z kluczami podanymi przez host albo wyliczonymi u siebie. Bez wsparcia FT w `fmacfw` roaming 11r nie zadziała, cokolwiek napiszemy na LPC55.
- **802.11k/v:** host musi dostawać ramki akcji (Neighbor Report, BSS Transition Management Request) i móc wysyłać zapytania. W FullMAC zależy to od tego, czy firmware je przepuszcza.
- **Jedyna realna droga na MCU to i tak FullMAC.** Karty SoftMAC (MT7921AU, RTL8832BU) potrzebują całego mac80211 na hoście. Wybór rodziny AIC jest dobry, ale wymaganie z 000 §2 pkt 2 przechodzi przez to na firmware dongla.

**Test przed zamówieniem płytki**, na PC z Linuksem, sterownikiem AIC i dwoma punktami dostępowymi z FT-PSK:

1. `iw list` — czy karta zgłasza FT i jakie AKM ma w „Supported Ciphers/AKMs”.
2. `wpa_supplicant` z `key_mgmt=FT-PSK`, roaming wymuszony `wpa_cli roam <BSSID>`. Czas przerwy zmierzyć pingiem co 10 ms albo w Wiresharku.
3. Z punktu dostępowego wysłać BTM Request (802.11v) i sprawdzić, czy dociera do suplikanta.

Jeśli FT nie działa, cel z 000 §2 trzeba przeformułować: szybka pełna reasocjacja WPA2 plus k/v, jeśli działają, plus utrzymanie sesji w aplikacji. Ścieżkę keepalive opisuje 001 §4.

### 3.2 [W] Firmware dongla jest prawdopodobnie ładowany przez host

001 §4: „Host nie wozi bloba”. 002 §3.4: U2 trzyma „sterownik/firmware dongla”. Dokumenty sobie przeczą.

Sterownik AIC8800 na Linuksie przy każdym starcie wysyła do karty pliki z katalogu firmware: dla D80 `fw_patch_table_*`, `fw_adid_*`, `fw_patch_*`, `fmacfw_*`, a dla DC/DW pliki `fmacfw_patch_*` i `lmacfw_rf_*`. [DO WERYFIKACJI] Jeśli tak jest:

- U2 (8 MB) wystarcza. Czas ładowania przy USB.7 (~4 MB/s) i HS SPI 50 Mbit/s to ułamek sekundy. Plan sprzętowy się nie zmienia.
- Sekwencja startu dongla w firmware: tryb pamięci masowej, potem eject, potem enumeracja WLAN, potem ładowanie patchy i fmacfw, potem konfiguracja. Każdy krok potrzebuje timeoutu (002 §5.6).
- **Licencja bloba**: kit na sprzedaż rozpowszechnia binarkę AIC w obrazie firmware albo w U2. Sprawdzić warunki, zanim kit pójdzie do sprzedaży.

Poprawić 001 §4 zgodnie z wynikiem.

### 3.3 [W] Pasmo dongla

001 §4 opisuje TX1U jako adapter tylko 2,4 GHz. Na wystawach i w klubach 2,4 GHz bywa najbardziej zatłoczonym pasmem: telefony, inne piloty, Bluetooth. Gniazdo obsługuje całą rodzinę, w tym dwupasmowy AIC8800D80. [DO WERYFIKACJI: który czip ma TX1U i czy D80 ma ten sam protokół hosta] Proponuję mieć w testach z §3.1 i w bring-upie drugi dongle 2,4/5 GHz i wybrać docelowy po pomiarze opóźnienia w zatłoczonym otoczeniu.

### 3.4 [D] WPA3, PMF i FT-SAE

Routery Wi-Fi 6 coraz częściej pracują w trybie WPA2/WPA3 albo samym WPA3. WPA3 wymaga 802.11w (PMF, `knowledge-sources/80211r-…/04-802-11w-protected-management-frames.md`: tryb „Required” odcina klientów bez 11w). Wtedy suplikant pilota potrzebuje SAE, a roaming potrzebuje FT-SAE. Przewodnik Cisco 8.1 w źródłach mówi „802.11r FT feature supports only on open and WPA2 configured WLANs” (`00-802-11r-fast-transition-roaming.md`, „Restrictions”). Ten dokument jest stary, ale pokazuje, że kombinacja FT z nowymi AKM bywa nieobsługiwana po obu stronach. Do 001 §7 dopisać:

- minimalny zestaw: WPA2-PSK + FT-PSK + PMF optional; WPA3-SAE (+ FT-SAE) jako drugi etap, z CASPER do krzywych;
- w instrukcji: wymagana konfiguracja sieci (11r włączone, tryb mieszany WPA2/WPA3, PMF optional);
- budżet pamięci: 320 KB SRAM na stos IP, suplikant z SAE, sterownik AIC i bufory USB. Sprawdzić, zanim kod urośnie (szacunek, nie blokada).

### 3.5 [D] Co z EHCI przenosi się na LPC55 USB1

Specyfikacja EHCI w źródłach przydaje się tylko częściowo, bo karta mówi „rejestry zgodne z EHCI”, a errata USB.7 pokazuje PTD zamiast qH/qTD.

| Część EHCI | Na LPC55 USB1 | Uwagi |
|---|---|---|
| §2 rejestry: USBCMD, USBSTS, PORTSC (PP, PR, PE, OCA/OCC, LineStatus) | **tak**, wg karty | Model portu, reset i nadprąd z §4 EHCI można stosować wprost. Stan OCA jest zasilany przez USB1_OVERCURRENTN (PIO1_30) |
| §3 struktury: periodic frame list, qH, qTD, iTD, siTD | **nie** | PTD (Proprietary Transfer Descriptor). Wzorzec w SDK MCUXpresso: sterownik `usb_host_ip3516hs` (C) [DO WERYFIKACJI: nazwa pliku w SDK 2.14+] |
| §4 Port Owner, companion HC | **nie ma companiona** | Stąd errata USB.1: Low-Speed nie działa bez huba. Dla dongla HS bez znaczenia |
| §4 Port Power Control (PPC/PP) | sygnał istnieje | PIO1_29 ma funkcję f4 USB1_PORTPWRN, ale **aktywną niskim**, a EN boosta i klucza są aktywne wysokim. Zostawić GPIO jak w 002. Bit PP ustawiać zgodnie z `USB_A_EN`, żeby stos widział spójny stan |

Dopisać do 002 §7 jedno zdanie: sterownik hosta = model portu z EHCI §2/§4 + listy PTD wg UM11126/SDK.

### 3.6 [D] Plan B: Full-Speed

001 §2 odrzuca FS z argumentem, że „AIC8800 zgłasza się jako urządzenie High-Speed”. USB 2.0 wymaga jednak, żeby urządzenie HS dało się wyliczyć także przez hub FS. Czy AIC8800 przy 12 Mb/s działa dalej jako karta, nie wiadomo. [DO WERYFIKACJI] Ruch pilota to setki bajtów na sekundę, więc FS by wystarczył. Tani test na PC: dongle przez hub USB 1.1. Jeśli działa, USB0 FS (na LPC55 zgodny z OHCI, prostszy sterownik) jest planem B na wypadek kłopotów z PTD. Wymagałby osobnej rewizji płytki, bo podłączenie USB0 i USB1 do jednego gniazda robi odgałęzienia.

### 3.7 [D] Oszczędzanie energii radia

001 §4 wyłącza PS całkowicie. Opóźnienie w górę (pilot → centrala) od PS nie zależy, bo stacja może nadać w każdej chwili. PS opóźnia ruch w dół, buforowany do beaconu albo DTIM. Pośrednie warianty to „dynamic PS” (czuwanie przez ~100–200 ms po ruchu) i TWT z 802.11ax (`knowledge-sources/ieee-80211ax/`, Target Wake Time). Pozwalają odzyskać część budżetu z §5.3 bez kary przy jeździe. Do sprawdzenia na pomiarze, czy firmware AIC je udostępnia. Priorytet 3 > 4, więc to opcja, nie zmiana.

## 4. Rozmieszczenie i trasy (003)

### 4.1 [B] Kwarc Y1 w korytarzu pary USB

Geometria z 003 i v1a [ANALIZA, współrzędne KiCad]:

- U1 w (92; 42), górny bok: pin n na x = 98,0 − (n − 26) × 0,5. USB1_DP/DM (34/35) na x 94,0/93,5. XTAL (28/29) na x 97,0/96,5. RESETN (32) na x 95,0. Pady sięgają y ≈ 33,5.
- Y1 (003 §2.8): x 99–102,5, **y 31,5–34,5**.
- Korytarz W1 (003 §3): **y 30,5–32**, od pinów 34/35 w prawo.
- Otwory NPTH joysticka J6: (101,9; 29,4) i (106,3; 29,4), Ø0,75 mm, krawędź na y = 29,775.

Para idzie w prawo od x ≈ 94 i między x 99 a 102,5 przechodzi **przez obrys Y1** (y 31,5–32). Wymóg „para USB ≥ 2,5 mm z masą między” (003 §2.8, 002 §5.4) dawałby parę na y ≤ 29,0, czyli na linii otworów joysticka. W tym samym narożniku mają stać jeszcze C11, R19 i przelotka RESETN (≤ 3 mm od pinu 32) oraz ścieżki kwarcu 28/29. Planu w tej postaci nie da się wykonać.

**Wariant A (zalecany): para nad otworami joysticka.** Z pinów 34/35 prosto w górę do **y ≈ 26,5–28**, potem w prawo do x ≈ 150 i w dół do D4/J11.

- Górny pas F.Cu y 24,3–29 między x 94 a 150 jest wolny, gdy J5, JP2 i JP3 zejdą z niego zgodnie z 003. J6 leży na B.Cu, jego pady SMD nie zajmują F.Cu ani In1. **Warunek: żadnych przelotek joysticka w pasie y 26–29.**
- Od otworu NPTH ≥ 1 mm, od krawędzi płytki ~2,7 mm. Przy h = 0,0994 mm to ~27 h, więc pole pary zamyka się nad In1, zanim dojdzie do brzegu (Montrose, `08-additional-techniques.md` §8.2 o ścieżkach przy krawędzi płaszczyzny). Szew masy na krawędzi zostaje.
- Para omija też szczelinę taśmy (y ≥ 32,5) z dużym zapasem, więc odpada sprzeczność z §4.2.
- Pas y 29,8–33,5 zostaje dla Y1, ścieżek 28/29, C11/R19/przelotki RESETN i FB4/C52/C53. Para przechodzi nad nimi w odległości ≥ 3,5 mm, z masą F.Cu i przelotkami między.

**Wariant B: Y1 niżej**, na prawym boku pod narożnikiem (y ≥ 34). Koliduje z R7/R8/C13 i R40/R41/C68/C69 przy pinach 22–24 (y 36,5–37,5) oraz z J14. Wymaga przesunięcia całego bloku ADC i TC2030 w dół. Gorszy.

Do 003 §2.8 i §3 wpisać wariant A. Wymóg 2,5 mm zostaje.

### 4.2 [D] Korytarz W1 sprzeczny sam ze sobą

003 §3: „korytarz y ≈ 30,5–32 … nad szczeliną taśmy ≥ 1 mm od jej krawędzi y = 32,5”. Drugie zdanie wymaga y ≤ 31,5. Przy wariancie A z §4.1 sprzeczność znika.

### 4.3 [D] U2 bliżej L5, niż mówi własna reguła

003 §2.5: U2 „≥ 5 mm od L5”, położenie x 76–84, y 36–46. L5 (§2.7): x ~80–86, y ~27–33. Odstęp wynosi ~3 mm przy nakładających się x. Przesunąć U2 o ~2 mm w dół (y 38–48, wiązka W2 dalej ≤ 15 mm) albo złagodzić regułę do ≥ 3 mm z masą między. HS SPI to tylko 50 Mbit/s, a L5 jest ekranowany.

### 4.4 [W] Stackup: B.Cu odnosi się do In2, a In2 jest dzielona

> **Aktualizacja 2026-12-03:** zastąpione przejściem na 6 warstw ([007](007-six-layers.md)). B.Cu odnosi się do In4 (GND), długie linie idą na In3. Treść niżej zostaje jako zapis review.

W `longfred-v1a.kicad_pcb` (i v1b, bajt w bajt) stackup to: F.Cu – 0,0994 – **In1** – **1,265 rdzeń** – **In2** – 0,0994 – B.Cu, miedź wewnętrzna 15,2 µm. [SPRAWDZONE] Skutki:

- In1 (GND) i In2 (zasilanie) są od siebie 1,27 mm. Para płaszczyzn ma pomijalną pojemność międzywarstwową, więc reguła 20‑H Montrose'a (`08-additional-techniques.md` §8.2) nie ma tu zastosowania wprost.
- **Sygnały na B.Cu zamykają prąd powrotny przez In2**, nie przez In1. W planie In2 to +3V3, pas 5 V wzdłuż dolnej krawędzi, `VIN_LDO` i wypełnienie GND. Każde przejście ścieżki B.Cu nad granicą tych obszarów to przerwa w drodze powrotnej, czyli źródło prądu wspólnego (Montrose, `02-pcb-basics.md`: „Common-mode currents develop when return currents lose their pairing with their original signal path (e.g., splits or breaks in planes)”).

Dotyczy to wiązek W4 (SPI ekranu „przy U6/J8 przejście na B.Cu”), W9 (ADC), RESETN i linii J6.

Do 002 §5.5 dopisać:

- ścieżki B.Cu prowadzić nad jednym obszarem In2, najlepiej nad wypełnieniem GND. Pas 5 V i granice +3V3/GND przecinać tylko pod kątem prostym i w miejscu, gdzie stoi kondensator 100 nF między oboma obszarami (zszycie AC);
- **W4 (SCK/MOSI ekranu)** prowadzić w całości na F.Cu nad In1, jeśli miejsce pozwala. Jeśli nie, pod odcinkiem B.Cu ma być In2 = GND;
- przy każdej zmianie warstwy sygnału szybkiego przelotka GND obok (to jest już w 003) i przelotka łącząca In1 z GND-wypełnieniem In2.

### 4.5 [D] Rezystancja pasa 5 V na In2

> **Aktualizacja 2026-12-03:** pas 5 V ≥ 4 mm (~25 mΩ, na gnieździe ≥ ~4,82 V) — [007](007-six-layers.md) §6.

002/003 liczą „2 mm × 90 mm ≈ 25 mΩ”. To wynik dla miedzi 35 µm. Wewnętrzna warstwa ma 15,2 µm, więc wychodzi **~51 mΩ**, ~25 mV przy 0,5 A. [ANALIZA] Napięcie na gnieździe w najgorszym razie: 4,93 V (VREF −2,5 %) − 0,5 A × (FB2 70 mΩ + In2 51 mΩ + TPS2553 135 mΩ) ≈ **4,80 V**, przy normie 4,75 V. Mieści się, ale na granicy. Poprawić liczbę w 002 §4.1 i 003 §3, a pas poszerzyć do ≥ 2,5 mm albo poprowadzić równolegle na dwóch warstwach.

### 4.6 [D] L5 przy górnej krawędzi

L5 na y ~27–33 jest 2,7 mm od krawędzi. Węzeł LX z harmonicznymi przy brzegu płytki to klasyczny promiennik. Dławik jest ekranowany i strefa jest zszyta, więc to akceptowalne. Przy rozmieszczaniu przesunąć L5 tak daleko od krawędzi, jak pozwala reguła „≤ 2 mm od LX”, i dać szew przelotek między L5 a brzegiem.

### 4.7 [D] Mechanika gniazda USB-A

Dongle wystaje ~7 mm poza obudowę na szczycie pilota. Upadek na ten koniec obciąża lutowane zaczepy THT J11. W `build_case.py` dodać żebra dolnej skorupy obejmujące korpus gniazda (luz 0,1–0,2 mm), żeby siła szła w obudowę, nie w lut.

## 5. Zasilanie

### 5.1 [D] Q5: opóźnienie i szybkie ponowne włączenie

[ANALIZA] Przy R61 = 47 kΩ i C12 = 1 µF (τ = 47 ms) i progu AO3401A ~0,9 V PMOS zaczyna przewodzić **~15 ms** po wstaniu `/3V3_LDO`, potem narasta przez kilka ms. Wynik zgadza się z celem 2–5 ms, ale zależy od rozrzutu Vth (0,5–1,3 V). Pomiar przy bring-upie jest w planie.

Przy wyłączeniu C12 popycha bramkę poniżej masy, a D5 ją klampuje. Na C12 zostaje jednak ~Vf 1N4148WS (0,5–0,7 V), które R61 rozładowuje z τ = 47 ms. Ponowne włączenie kołyski w ciągu ~10–20 ms trafia na PMOS już na progu, więc narastanie może być szybkie, poniżej 0,5 ms z erraty.

- D5 zmienić na **Schottky** (np. BAT54WS / BAT760, Vf ~0,3 V przy małym prądzie, poniżej minimalnego Vth). Polaryzacja nadal z rys. 18.
- Bring-up: oprócz pojedynczego włączenia zmierzyć szybkie wył./wł. kołyską i odbicie styków.
- TC2030 pad 1 jest na +3V3 za Q5. Sonda, która zasila cel (np. MCU-Link z włączonym VTREF out), omija układ narastania. W 002 §3.3 dopisać: sonda tylko mierzy VTref, nie zasila.

### 5.2 [D] Pojemność VBUS portu wobec USB 2.0

Schemat aplikacyjny TPS2553: „USB requirement that downstream facing ports are bypassed with at least 120 µF per hub”. [SPRAWDZONE] Plan ma 2× 22 µF 0805 przy 5 V, czyli ~20 µF efektywnie. Przy jednym porcie za kluczem z ograniczeniem prądu skutkiem jest tylko spadek napięcia na samym porcie przy wpinaniu (rozdział ładunku z ≤ 10 µF dongla). Pilot nie odczuje tego jako zakłócenia. Dwie drogi:

- świadome odstępstwo, zapisane w 002 §4.1 z tym uzasadnieniem, albo
- dołożyć jeden 100 µF (polimer, niskie ESR) przy J11. Poprawia też odporność na ESD wchodzące przez VBUS.

### 5.3 [W] Budżet 8 h opiera się na liczbach katalogowych — najpierw zmierzyć dongle

[ANALIZA] Dostępne 1100 mAh / 8 h = **137 mA średnio**. Po odjęciu OLED (~20 mA) i MCU z PHY (10–25 mA, patrz niżej) na dongle zostaje 92–107 mA z ogniwa. Przy 3,7 V i boost 85 % to **58–67 mA z 5 V**. Plan zakłada 45 mA (moduł FRX, odbiór, z karty).

| Dongle z 5 V (PS wył.) | Z ogniwa | Razem z MCU 20 mA i OLED 20 mA | Czas na 1100 mAh |
|---|---|---|---|
| 45 mA (plan) | 72 mA | 112 mA | 9,8 h |
| 60 mA | 95 mA | 135 mA | 8,1 h |
| 80 mA | 127 mA | 167 mA | 6,6 h |
| 100 mA | 159 mA | 199 mA | 5,5 h |

Dodatkowo:

- **PHY USB1:** IDD(USB1_3V3) = 1,2 mA typ. to „Active mode” bez opisu ruchu (tab. 22). [SPRAWDZONE] Nadajnik HS jest źródłem prądu ~17,8 mA do terminacji 45 Ω, a host bez przerwy odpytuje endpointy bulk IN tokenami. PLL 480 MHz i logika PHY mogą być na VBAT_DCDC lub rdzeniu, nie na USB1_3V3. Realnie 5–15 mA więcej niż w 002 §7.1. [ANALIZA]
- **Rdzeń:** 3,4–6,2 mA to CoreMark z SRAM. Z flash, DMA, SPI i kontrolerem USB realnie 8–15 mA.

Pomiar dongla jest tani i można go zrobić od razu: TX1U na PC z Linuksem, miernik USB w linii, PS wyłączony (`iw dev … set power_save off`), stan połączony bez ruchu i z pingiem co 20 ms. Wynik decyduje, czy 8 h z OLED-em jest realne z tym donglem, i jest kryterium wyboru dongla w §3.3. Do 001 §5 wpisać próg: **dongle ≤ ~60 mA średnio z 5 V w nasłuchu z PS wyłączonym**.

## 6. EMC, ESD i CE (priorytet 5)

### 6.1 [W] RED: właściwy dokument dla „produktu nieradiowego pracującego z radiem”

001 §6.1 opiera wniosek na art. 2 ust. 1 pkt 1 i RED Guide §1.6.1/§1.7. RED Guide §1.6.3.1 „Non-radio products which function with radio equipment” odsyła wprost do osobnego dokumentu Komisji: „See document with title 'Supplementary Guidance on the LVD/EMCD/RED'”. [SPRAWDZONE] To dokładnie przypadek pilota z donglem wpinanym przez użytkownika. Pobrać go do `context/others/` i oprzeć na nim wniosek z 001 §6.1. Dzisiaj wniosek jest prawdopodobnie dobry, ale bez cytatu z właściwego miejsca.

### 6.2 [W] CRA dotyczy pilota niezależnie od RED

001 §6.1 zostawia Cyber Resilience Act jako „osobny akt, ten plan go nie rozstrzyga”. [WNIOSEK] Pilot z donglem łączy się z siecią i z centralą, więc jest „produktem z elementami cyfrowymi” bez względu na to, czy radio jest w pudełku. Mały nakład nie zwalnia z obowiązków przy sprzedaży (komercyjnej). Daty [DO WERYFIKACJI]: obowiązek zgłaszania aktywnie wykorzystywanych podatności od **11 września 2026** (już obowiązuje), pełne wymagania od **11 grudnia 2027**.

Skutki dla sprzętu, które warto rozstrzygnąć teraz:

- **droga aktualizacji bezpieczeństwa dla użytkownika** (§7.1);
- secure boot / podpisany obraz: LPC55S69 ma ROM z obsługą podpisanych obrazów (AN12283 w repo). Decyzja jest firmware'owa, ale pinów i ISP nie zmienia;
- domyślne hasło Soft-AP: jeśli programowanie przez punkt dostępowy zostaje (001 §6.2, 007 §4), to samo ryzyko występuje w CRA.

Dopisać CRA do 000 §4 jako osobny punkt z datami.

### 6.3 [D] Plan testów EMC: zakres i kryteria

- **Zakres emisji promieniowanej:** EN 55032 (CISPR 32, tab. 1) uzależnia górną częstotliwość od najwyższej częstotliwości wewnętrznej. PLL PHY USB to 480 MHz, więc badanie zwykle sięga **2 GHz** (108–500 MHz → 2 GHz). [DO WERYFIKACJI z laboratorium] Zapisać w 001 §6.3 do wyceny.
- **Konfiguracja badania:** pilot z wpiętym donglem jako konfiguracja reprezentatywna, z ładowarką z instrukcji. Pilot bez dongla nie realizuje funkcji.
- **Kryteria działania dla EN 55035** (ESD: kryterium B, samoczynny powrót) zdefiniować dla pilota: dopuszczalna przerwa Wi-Fi ≤ X s z samoczynnym powrotem (002 §5.6); **bez fałszywego EStopu; bez samoistnej zmiany prędkości lub kierunku lokomotywy**. To ostatnie jest najważniejsze funkcjonalnie. Odrzucanie nieprawidłowych przejść Graya nie odrzuci jednego poprawnego kroku wstrzykniętego szpilką. Firmware: przy wykryciu zakłócenia (błąd I²C, reset ekspandera, utrata USB) zamrozić zmiany prędkości na ~100 ms.
- **Pre-compliance:** sondy bliskiego pola na L5, U9, U3 i parze USB na prototypie, jeden „złoty” egzemplarz z tym samym donglem do porównań między rewizjami (`knowledge-sources/emc-compliance-guide/06-1-1-close-field-probes.md`, `14-1-9-repeatability-and-golden-product-testing.md`).
- **Dyrektywa EMC a kit:** zgodność zależy od montażu przez użytkownika (złącza DNP, wyświetlacz, przewody kołyski i dźwigni). Instrukcja montażu jest częścią dokumentacji technicznej. Badany egzemplarz musi być zmontowany według niej, a przewody skręcone i o długości z instrukcji (002 §5.2).

### 6.4 [D] Dławik wspólny na D+/D− — poprawić uzasadnienie

002 §4: „wersja z mostkami 0 Ω daje odgałęzienia na linii 480 Mb/s”. Rezystor 0 Ω w szeregu, w jednym footprincie, nie robi odgałęzienia. Robi małą nieciągłość impedancji. Odgałęzienie powstaje dopiero przy dwóch nakładających się footprintach. Decyzja „bez CMC” jest zgodna z 000 §6 i niech zostanie. Poprawić tylko powód. Jeśli pre-compliance pokaże emisję wspólną z dongla w paśmie 30–1000 MHz, dławik 90 Ω dla USB HS jest pierwszą opcją do następnej rewizji. Nie tłumi sygnału różnicowego, więc nie dotyka priorytetu 2.

## 7. Kit DIY i serwis

### 7.1 [W, decyzja] Aktualizacja firmware przez port ładowania (USB0 FS)

Dziś jedyna droga programowania użytkownika to UART (TP1/TP2) z TP3 zwartym do masy przy resecie, po zdjęciu dolnej skorupy, z przejściówką USB-UART. Dla kitu to bariera. Do tego OTA przez dongle zadziała dopiero wtedy, gdy zadziała sterownik AIC. Jeśli sterownik się zepsuje, użytkownik nie ma drogi powrotu.

002 §7 ma to jako „opcję na przyszłość”. Proponuję rozstrzygnąć teraz, bo zmiana dotyka D1 i tras, a nie layoutu po fakcie:

- ROM LPC55 obsługuje ISP przez USB0 (AN13033 tab. 8–9, 002 §3.1). Piny 97/98 są wolne, a USB0 nie potrzebuje rezystorów szeregowych ani kwarcu do trybu urządzenia FS [DO WERYFIKACJI w UM11126].
- D+/D− z J1 do pinów 97/98 (dolny bok, x ~96,5) to ~70 mm przez strefę mocy, ale przy 12 Mb/s bez kontroli impedancji.
- Ochrona: D1 → **USBLC6-4SC6** (4 linie: D+, D−, CC1, CC2, ten sam SOT-23-6) albo osobne diody ESD na CC. Sprawdzić stan LCSC.
- Zysk: aktualizacja kablem, którym pilot się ładuje (ROM ISP albo DFU w aplikacji), droga ratunkowa niezależna od dongla, spełnienie §6.2.

Jeśli zostaje UART, dopisać do instrukcji kitu procedurę i przejściówkę, a TP1–TP3 wyprowadzić tak, żeby dało się je wpiąć klipsem bez lutowania.

### 7.2 [D] ISP przez USB1 kablem A–A

002 §3.1 wspomina ISP przez USB1 „kabel A–A”. Kabel A–A łączy dwa źródła VBUS. TPS2553 ma blokadę prądu wstecznego, ale port PC nie musi jej mieć. Nie podawać tej drogi w instrukcji. W 002 dopisać „tylko laboratoryjnie, z przerwanym VBUS”.

## 8. Spójność dokumentów

| # | Gdzie | Jest | Powinno być |
|---|---|---|---|
| 1 | 001 §1–§3, §5, §7 | STM32U5A5 jako MCU, PHY 14 mA, HSE 16/19,2/… MHz, „suplikant na STM32”, 655 CoreMark | Nagłówek na górze 001: „MCU, §3 (kwarc), §5 (bateria) zastąpione przez 002 §3 i §7.1 (LPC55S69, 2026-11-21)”. 000 nazywa 001 źródłem decyzji o Wi-Fi, więc stare liczby mylą |
| 2 | 001 §3 | „Boost stoi za kołyską”, schemat `VIN_LDO → boost` | 002 §4: boost z `/SYS` przed kołyską, odcięcie przez `USB_A_EN` + 100 kΩ. Poprawić schemat blokowy |
| 3 | 001 §4 vs 002 §3.4 | „Host nie wozi bloba” vs flash na firmware dongla | wg §3.2 |
| 4 | 001 §4 | k/v/r jako suplikant na hoście | wg §3.1 (FullMAC) |
| 5 | 002 §4.1 | „próg klucza … chwilowo, do zadziałania klucza” | TPS2553 trzyma stały prąd, wg §2.1 |
| 6 | 002 §4.1, 003 §3 | 5 V na In2: „≈ 25 mΩ” | ~51 mΩ (Cu 15,2 µm), wg §4.5 |
| 7 | 002 §4 | CMC: „mostki 0 Ω dają odgałęzienia” | wg §6.4 |
| 8 | 002 §3.3 vs 003 §2.8 | TC2030-CTX vs TC2030-NL | Jedna decyzja (003 uzasadnia -NL) |
| 9 | 003 §2.8 / §3 | Y1 w korytarzu W1, korytarz 30,5–32 vs ≥ 1 mm od 32,5 | wg §4.1–§4.2 |
| 10 | 003 §2.5 | U2 „≥ 5 mm od L5” przy odstępie ~3 mm | wg §4.3 |
| 11 | `Molex-53261-0371.md` | „1 A gniazda jest powyżej” prądu systemu ~350 mA | wg §2.3 |
| 12 | 000 §5, wiersz „8 h” | „~10,5 h z OLED” | „~10,5 h z wartości katalogowych; próg 8 h = dongle ≤ ~60 mA z 5 V” (§5.3) |

## 9. Lista działań

**Przed rysowaniem schematu**

- [ ] 001: nagłówek o zastąpieniu, poprawki §3 (boost przed kołyską) i §4 (FullMAC, blob) — §8 pkt 1–4.
- [ ] Decyzja USB0 FS na porcie ładowania (§7.1). Jeśli tak: D1 → USBLC6-4SC6, piny 97/98 do J1.
- [ ] Decyzja, czy ogniwo jest w kicie. Jeśli nie, opracować ochronę polaryzacji J2 działającą też przy podłączonej ładowarce (§2.2).
- [ ] D5 → Schottky (§5.1). Decyzja 120 µF / odstępstwo na `/USB_A_5V` (§5.2).
- [ ] Opcjonalnie: pomiar prądu boosta zamiast R64 0 Ω (§2.1 pkt 3).

**Przed layoutem**

- [ ] 003 §2.8, §3: para W1 nad otworami J6 (y ≈ 26,5–28), Y1/RESETN pod nią; żadnych przelotek J6 w pasie y 26–29 (§4.1).
- [ ] 003 §2.5: U2 niżej albo inna reguła odstępu od L5 (§4.3).
- [x] 002 §5.5: reguły dla B.Cu nad dzieloną In2, W4 na F.Cu (§4.4). Pas 5 V ≥ 2,5 mm (§4.5). — **zastąpione 2026-12-03:** 6 warstw, pas ≥ 4 mm ([007](007-six-layers.md)).
- [ ] Kalkulator impedancji JLCPCB dla ~~JLC04161H-3313~~ **stackupu 6-warstwowego** (007 §2), klasa `USB` 0,15/0,17, zamówienie z kontrolą impedancji (§1).
- [ ] `build_case.py`: żebra wokół J11 (§4.7).

**Przed zamówieniem płytki — testy na PC, bez nowego sprzętu**

- [ ] Prąd TX1U z 5 V w nasłuchu, PS wyłączony; próg ≤ ~60 mA (§5.3).
- [ ] FT-PSK, BTM i Neighbor Report z TX1U na dwóch punktach dostępowych (§3.1).
- [ ] Lista plików firmware, które sterownik ładuje do karty; licencja (§3.2).
- [ ] Dongle przez hub USB 1.1 — czy działa przy FS (§3.6).
- [ ] Drugi dongle dwupasmowy (D80) w tych samych testach (§3.3).

**Firmware (002 §7) — dopisać**

- [ ] Polityka portu rozszerzeń: FAULT → EN nisko; brak enumeracji w ~2 s → EN nisko; lista VID/PID (§2.1).
- [ ] Zamrożenie zmian prędkości po wykrytym zakłóceniu (§6.3).
- [ ] Sterownik USB1 = model portu EHCI §2/§4 + PTD (§3.5); zakres suplikanta WPA2/FT-PSK/PMF, SAE w drugim etapie (§3.4).

**Certyfikacja (001 §6, 000 §4)**

- [ ] „Supplementary Guidance on the LVD/EMCD/RED” do `context/others/`, wniosek RED oprzeć na nim (§6.1).
- [ ] CRA do 000 §4 z datami (§6.2).
- [ ] Do wyceny laboratorium: zakres do 2 GHz, konfiguracja z donglem, kryteria działania z §6.3.

**Bring-up**

- [ ] Narastanie +3V3: pojedyncze włączenie, szybkie wył./wł., odbicie kołyski (§5.1).
- [ ] Prąd całości na R64 przy 96 i 150 MHz z donglem; osobno USB1_3V3 (§5.3).
- [ ] Napięcie na J11 przy 0,5 A (≥ 4,75 V, §4.5).
- [ ] Bliskie pole na L5, U9, U3 i parze USB, złoty egzemplarz (§6.3).

## 10. Decyzje 2026-11-22 i stan wprowadzenia

Decyzje podjęte w rozmowie po review. Wprowadzone do 000–003 tego samego dnia; nota `Molex-53261-0371.md` dostała dopisek o v1b.

| Punkt review | Decyzja | Wprowadzone |
|---|---|---|
| §4.1 Y1 w korytarzu W1 | **Para nad otworami joysticka, y ≈ 26,5–28**; Y1, RESETN, C11, R19 pod nią; pas y 26–29 bez przelotek J6 | 003 §0.1, §2.8, §3; 002 §6.1 |
| §2.2 ogniwo w kicie | **Oba warianty**: pakiet w kicie i ochrona na płytce. NTC w pakiecie **niewymagany** (JP5: RT3 albo NTC zewnętrzny, jak v1a). **J12 goldpin zostaje** jako alternatywa gniazda | 000 §6; 002 §1.1–§1.2 |
| §2.2 ochrona polaryzacji | **Tranzystory + detektor, projekt od razu**: FS8205A (2× NMOS, wspólny dren) w minusie ogniwa, detektor 2N7002, R68 1 MΩ, R69 100 kΩ; klampa BAT54WS na `/TS`. Karta FS8205A sprawdzona (wspólny dren, pinout) | 002 §1.3, §6, §6.2; 003 §2.1 |
| §2.1 przeciążenie J2 | **J2 → JST PH 3-pin S3B-PH-SM4-TB (C265101, 2 A)** + **polityka portu w firmware** (FAULT → EN, timeout enumeracji, lista VID/PID). Pomiar prądu boosta i napis na sitodruku — nie | 002 §1.2, §4.1, §7 |
| §7.1 aktualizacja | **USB0 FS na porcie ładowania**: D1 USBLC6-2SC6 wraca na D+/D−, R3/R4 0 Ω, CC na **osobnych ESD D6/D7 D5V0L1B2S9-7 (C508181)**, VBUS przez R70/R71 na PIO0_22 (78) | 002 §2.1, §3.1, §3.5, §3.6, §5.1; 003 §2.1, §3 (W10) |
| §5.1 D5 | **Schottky BAT54WS-7-F (C124205)** | 002 §3.1; 003 §2.2 |
| §5.2 120 µF | **C70 100 µF polimer AISHI SA11AM101A19R15XXX (C135491)** przy J11 | 002 §4.1, §6.2; 003 §2.12 |
| §4.3 U2 vs L5 | **U2 o 2 mm niżej** (y 38–48), reguła 5 mm zostaje | 003 §2.5 |
| §4.4–§4.5 warstwy | **Reguły B.Cu nad In2** + **pas 5 V ≥ 2,5 mm** (~41 mΩ). W4 na F.Cu — nie (tylko reguły). Inny stackup — nie. **Zmienione 2026-12-03: 6 warstw** (B.Cu nad In4 GND, In3 sygnały wolne, pas 5 V ≥ 4 mm) — [007](007-six-layers.md) | 002 §5.5; 003 §0.2, §3 |
| §6.1 RED | Dongle **nie jest w pudełku**; pobrać „Supplementary Guidance on the LVD/EMCD/RED” | 000 §4; 001 §6.3 |
| §3.1–§3.6 testy na PC | **Równolegle, nie blokują zamówienia PCB** | 001 §6.3 |
| §3.3 pasmo | **Tylko TX1U Nano** (2,4 GHz) | 001 §6.3 |
| §6.2 CRA | **Tylko wzmianka** z datami, bez wymagań firmware | 000 §4 |
| §3.1, §3.2 FullMAC, blob | Opis poprawiony; weryfikacja w testach na PC | 001 §4, §7 |
| §6.3 kryteria EMC | Zamrożenie zmian prędkości po zakłóceniu, kryteria EN 55035, zakres do 2 GHz | 002 §5.6; 001 §6.3 |
| §6.4 CMC | Decyzja „bez dławika” zostaje, uzasadnienie poprawione | 002 §4 |
| §8 spójność | Pkt 1–12 poprawione (001 nagłówek i §3/§4, 002 §4.1, TC2030 → `-NL`/CTX-NL, nota J2, 000 §5) | 000–003 |

Nierozstrzygnięte w tej rozmowie (zostają jako zalecenia review): żebra obudowy wokół J11 (§4.7), L5 dalej od krawędzi (§4.6), drugi dongle dwupasmowy (§3.3 — odrzucone dla v1b).

Nowe pozycje do sprawdzenia, które wyszły przy wprowadzaniu:

- [x] Karta FS8205A (C908265) — sprawdzona 2026-11-22: wspólny dren, pinout 1 S1 · 2 D · 3 S2 · 4 G2 · 5 D · 6 G1, R_DS(on) ≤ 32 mΩ przy 2,5 V, V_GS(th) ≤ 1,2 V. PDF pobrany ręcznie z LCSC (`pcbcraft` zatrzymuje się na błędzie PyMuPDF `to_markdown`).
- [ ] Miejsce na JST PH (9,9 × 8,6 mm) przy J1, H4 i krawędzi w lewym dolnym rogu.
- [ ] UM11126: rezystory szeregowe i pull-up USB0, prąd wstrzykiwania PIO0_22 przy VDD = 0.
- [ ] Wysokość C70 (seria A19) pod obrysem gniazda J11 w modelu 3D.
- [ ] Prąd klampy BAT54WS na `/TS` przy wtyku J12 przesuniętym o pin.
- [ ] Dostawca pakietu z wtykiem PH dla kitu.
