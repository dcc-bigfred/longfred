# 001 — Wersja USB (longfred-v1b)

Data decyzji: 2026-11-19. Zastępuje ścieżkę radia z [v1a/001-requirements.md](../v1a/001-requirements.md) (goły ESP32-C6 + u.FL). Nie rusza ładowarki, ogniwa, ekspanderów ani mechaniki obudowy, dopóki osobny etap schematu tego nie zmieni.

Pewność przy certyfikacji jak w [v1a/007-red-cost-savings.md](../v1a/007-red-cost-savings.md): **[PRAWO]** tekst aktu, **[WNIOSEK]** interpretacja do potwierdzenia z laboratorium.

> **Stan 2026-11-22 (po [004-pre-review-1](004-pre-review-1.md)).** MCU w tym pliku (§1–§3 i §5–§7: STM32U5A5, PHY 14 mA, HSE, „suplikant na STM32”, CoreMark) jest **zastąpiony przez LPC55S69JBD100K** — decyzja i liczby w [002](002-changes.md) §3 i §7.1. Obowiązujące części tego pliku: wybór dongla (§1, wiersz Wi-Fi), wymagania (§2), podział ról radia (§4, poprawiony), certyfikacja (§6). Tabela wariantów STM32 w §1 zostaje jako archiwum decyzji.

## 1. Decyzja

| Temat | Decyzja |
|---|---|
| MCU | **STM32U5A5VJT6** albo pinowo zgodny **STM32U595VJT6**. Cortex-M33 160 MHz, 4 MB flash, 2,5 MB RAM, jeden USB OTG High-Speed z PHY w czipie. Bez sufiksu `Q` (wersja `Q` ma inne piny zasilania, bo ma wewnętrzną przetwornicę). |
| Radio na płytce | **Brak.** Znika ESP32-C6, zewnętrzny flash, kwarc 40 MHz, dopasowanie RF, u.FL i antena. |
| Wi-Fi | Dongle USB-A, 802.11ax, czip **AIC8800DW** (Archer TX1U Nano) oraz ta sama rodzina AIC8800DC / DW / D80. RTL8851BU, RTL8832BU i MT7921AU odpadają: inny protokół hosta. |
| Stos firmware | Zostaje Embassy. `longfred-proto` i `longfred-ui` bez zmian. Nowy jest host USB, sterownik AIC i suplikant. |

Na LCSC 2026-11-19: `STM32U5A5VJT6` [C22455480](https://www.lcsc.com/product-detail/C22455480.html), 15 sztuk, LQFP-100 14×14 mm, montaż Economic. `STM32U595VJT6` był na karcie ze stanem 0. Piętnaście sztuk starcza na prototyp, nie na serię.

Wszystkie poniżej to LQFP-100 14×14 mm, ten sam rozkład 100 nóżek co `STM32U5A5VJT6` (litera `V` w numerze). Cyfra temperatury na końcu, `6` (−40…85 °C) albo `3` (−40…125 °C), pinów nie zmienia. Litera `I` to 2 MB flasha, `J` to 4 MB. Taktowanie wszędzie 160 MHz. RAM 2,5 MB to 2514 KB przy wyłączonym ECC SRAM3.

| Układ | Taktowanie | Pamięć | Obsługa USB | LCSC | Uwagi |
|---|---|---|---|---|---|
| STM32U5A5VJT6 | 160 MHz | 4 MB flash, 2,5 MB RAM | jeden OTG High-Speed, PHY w czipie, host i urządzenie | [C22455480](https://www.lcsc.com/product-detail/C22455480.html) | Wybrany. AES i PKA. 2026-11-19: 15 sztuk. |
| STM32U595VJT6 | 160 MHz | 4 MB flash, 2,5 MB RAM | ten sam OTG High-Speed | [C7938448](https://www.lcsc.com/product-detail/C7938448.html) | Te same piny. Bez AES i PKA. |
| STM32U595VIT6 | 160 MHz | 2 MB flash, 2,5 MB RAM | ten sam OTG High-Speed | [C28563723](https://www.lcsc.com/product-detail/C28563723.html) | Te same piny, połowa flasha. |
| STM32U599VJT6 | 160 MHz | 4 MB flash, 2,5 MB RAM | ten sam OTG High-Speed | [C18213037](https://www.lcsc.com/product-detail/C18213037.html) | Te same piny. Dochodzi grafika (LTDC, DSI tam, gdzie obudowa go wyprowadza). Bez kryptografii linii A. |
| STM32U5A9VJT6 | 160 MHz | 4 MB flash, 2,5 MB RAM | ten sam OTG High-Speed | brak pozycji bez `Q` | Grafika jak U599 plus AES i PKA. Na LCSC jest tylko `VJT6Q`, [C25507867](https://www.lcsc.com/product-detail/C25507867.html), a ta wersja ma inne piny zasilania. |
| STM32U5F7VJT6 | 160 MHz | 4 MB flash, 3 MB RAM | ten sam OTG High-Speed | [C28992056](https://www.lcsc.com/product-detail/C28992056.html) | Ten sam LQFP-100. Więcej RAM i NeoChrom. Bez AES. |
| STM32U5F7VIT6 | 160 MHz | 2 MB flash, 3 MB RAM | ten sam OTG High-Speed | brak w katalogu | Jak wyżej, 2 MB flasha. |
| STM32U5G7VJT6 | 160 MHz | 4 MB flash, 3 MB RAM | ten sam OTG High-Speed | brak w katalogu | Jak U5F7, z AES i PKA. |

Wersja z literą `Q` (`VJT6Q`) ma wewnętrzną przetwornicę i inne piny zasilania. Na ten footprint nie wchodzi. Inna obudowa (`AJH6`, `QJI6`, `RJT6`) też nie. STM32U535 i U545 bywają w tym samym LQFP-100, ale ich USB to Full Speed, nie High-Speed, więc dongla AIC8800 nie obsłużą.

## 2. Wymagania

| Wymaganie | Skutek w tej wersji |
|---|---|
| Czip bez radia, Wi-Fi jako dongle USB-A 802.11ax | Host USB 2.0 High-Speed. AIC8800 zgłasza się jako urządzenie High-Speed. USB 2.0 wymaga, żeby urządzenie HS dało się wyliczyć także przy Full Speed, a ruch pilota zmieściłby się w 12 Mb/s — czy AIC8800 działa jako karta przy FS, nie wiadomo (test przez hub USB 1.1, §6.3). Port rozszerzeń zostaje HS. |
| Niskie opóźnienie ważniejsze niż przepustowość | Pakiet prędkości jest mały. Budżet czasu to mikroklatka USB 125 µs plus radio, nie megabity ax. |
| Zasięg i bardzo niskie opóźnienie: 802.11k, 802.11v, 802.11r, MU-MIMO, OFDMA | Patrz §4. OFDMA i MU-MIMO są w firmware dongla. k, v i r są suplikantem na STM32. |
| OLED po SPI obok USB | 128×64, 1024 bajty na klatkę. Osobny kontroler SPI z DMA, obok kontrolera USB. |
| Czas pracy co najmniej 8 h | Liczone na 1100 mAh, które wchodzą do 4,112 V. Nasłuch około 11 h, z OLED około 9 h. Szczegóły w §5. |
| Rust, bez przepisywania protokołu | Embassy zostaje. Sterownika AIC i suplikanta 802.11r w tym stosie nie ma: to nowa praca firmware, nie układ scalony. |

Odrzucone po drodze, żeby nie wracać:

| Odrzucone | Powód |
|---|---|
| ESP32-P4 (bez radia, USB High-Speed, Embassy) | 2026-11-19 stan LCSC równy 0. `ESP32-P4NRW32` ma u Octopart status NRND. 3 kwietnia 2026 na LCSC było 2146 sztuk. |
| STM32H743VIH6, STM32H750IBK6, STM32H753XIH6 | Czas na baterii poniżej 7 h. Decyzja 2026-11-19. |
| STM32H7S3 / H7R3 | PHY High-Speed w czipie, ale po doliczeniu PHY czas schodzi koło 7 h. Stany LCSC po kilka–kilkanaście sztuk. |
| STM32F723 | PHY High-Speed w czipie i jest na stanie. Rdzeń około 90 mA, z donglem poniżej 7 h. |
| STM32H7A3 / H7B3 / H7B0 | High-Speed tylko przez zewnętrzny ULPI. W LQFP-100 tych pinów nie ma. |
| i.MX RT1062 | Bateria i USB High-Speed się zgadzają. Działający host USB w Rust jest poza Embassy (`imxrt-usbh`, RTIC). |

## 3. Sprzęt, który z decyzji wynika

Ścieżka zasilania v1a zostaje do kołyski: USB-C, SGM41511, `SYS` = `max(V_BAT, 3,6 V)`, kołyska na `SYS → VIN_LDO`, LDO 3,3 V. `SYS` nie jest piątką.

```
USB-C VBUS ──► SGM41511 ──► SYS ──┬─► kołyska ──► VIN_LDO ──► LDO 3,3 V ──► MCU, ekspandery, OLED
                                  └─► boost 5 V (EN z MCU, 100 kΩ do GND) ──► klucz USB ──► VBUS gniazda USB-A
```

- Boost stoi **przed** kołyską, na `/SYS` (poprawka 2026-11-22, zgodnie z [002](002-changes.md) §4.1 — prąd dongla nie idzie przez styk kołyski). Przy otwartej kołysce nie ma +3V3, więc EN boosta i klucza leży na 100 kΩ do GND: dongle jest odcięty, a z ogniwa zostaje około 20 µA ładowarki plus < 1 µA boosta w shutdown.
- Przetwornica podwyższająca jest obowiązkowa. Przy 3,7 V i sprawności 90 % prąd z ogniwa to około 1,5× prąd pobierany z gniazda 5 V, jeśli dongle ma na pokładzie LDO 5→3,3 V.
- Kołyska v1a jest liczona na ≤ 350 mA ciągłego prądu systemu. Nasłuch się mieści. Szczyt dongla i port liczony na 500 mA z piątki (około 0,75 A z ogniwa przy 3,7 V) idą osobnym kluczem, nie przez styk kołyski.
- Kwarc HSE jest obowiązkowy dla PHY High-Speed. Wejście pętli PHY to jeden z: 16, 19,2, 20, 24, 26, 32 MHz.
- Port USB jest jeden. USB-A jest hostem dongla. USB-C zostaje zasilaniem i ładowaniem. Programowanie idzie po SWD.
- OLED SPI i I²C ekspanderów zostają osobnymi magistralami. Dzisiejszy firmware rysuje SSD1306 po I²C; SPI jest w wymaganiu sprzętowym (Waveshare / J10) i ma iść przez DMA.

## 4. Radio: kto co robi

Dongle jest urządzeniem USB High-Speed. Po starcie przez chwilę zgłasza się jako pamięć masowa (host wysyła eject), potem przelicza się na kartę. Host mówi protokołem AIC. Tego sterownika w Rust nie ma.

**Firmware dongla (poprawka 2026-11-22, [004](004-pre-review-1.md) §3.2).** Sterownik AIC8800 na Linuksie przy każdym starcie ładuje do karty pliki firmware (dla D80 `fw_patch_table_*`, `fw_adid_*`, `fw_patch_*`, `fmacfw_*`; dla DC/DW `fmacfw_patch_*`, `lmacfw_rf_*`). [DO WERYFIKACJI] Zakładamy więc, że **host wozi blob**: trzyma go we flashu U2 i wysyła po enumeracji. Sekwencja startu: pamięć masowa → eject → enumeracja WLAN → patche i fmacfw → konfiguracja, każdy krok z timeoutem. **Licencja bloba** do sprawdzenia, zanim kit pójdzie do sprzedaży.

**FullMAC (poprawka 2026-11-22, [004](004-pre-review-1.md) §3.1).** AIC8800 ma na Linuksie sterownik `aic8800_fdrv` i firmware `fmacfw` — to FullMAC (RivieraWaves). [DO WERYFIKACJI] Uwierzytelnienie, asocjację i reasocjację robi firmware dongla na polecenie hosta. Na MCU realny jest tylko FullMAC (SoftMAC wymaga mac80211 na hoście), więc wybór rodziny jest dobry, ale **roaming 802.11r/k/v zależy od firmware dongla**, nie tylko od suplikanta na MCU.

| Funkcja | Kto | W tej wersji |
|---|---|---|
| 802.11ax, OFDMA | Firmware AIC8800DW razem z punktem dostępowym | Deklarowane przez kartę czipa. MCU wysyła pakiet IP. |
| MU-MIMO w dół | Ten sam firmware, klient 1×1 | TX1U ma jedną antenę. Da się go wciągnąć w transmisję MU-MIMO punktu dostępowego. Drugiego strumienia z tego nie ma. Ramka w górę idzie zwykłym EDCA albo OFDMA. |
| 802.11r (FT) | **Firmware dongla** wysyła FT Authentication i FT Reassociation; host dostarcza klucze (PMK-R0/R1) i IE, jeśli firmware to przyjmuje | Bez wsparcia FT w `fmacfw` 11r nie zadziała, niezależnie od kodu na MCU. Test na PC (§6.3) |
| 802.11k, 802.11v | Host (logika wyboru AP), jeśli firmware przepuszcza ramki akcji Neighbor Report i BTM Request | Dongle sam nie wybiera punktu dostępowego. W Embassy tego kodu nie ma. Na komputerze tę rolę gra `wpa_supplicant` |
| Szyfrowanie | Host: WPA2-PSK + FT-PSK + PMF (802.11w) optional w pierwszym etapie; WPA3-SAE (+ FT-SAE) w drugim, z CASPER do krzywych | Instrukcja: wymagana konfiguracja sieci — 11r włączone, tryb mieszany WPA2/WPA3, PMF optional |

Jeśli test na PC pokaże, że FT nie działa, wymaganie z 000 §2 pkt 2 schodzi do: szybka pełna reasocjacja WPA2 + k/v (jeśli działają) + utrzymanie sesji w aplikacji (keepalive, niżej).

Zasięg bierze się z mocy, czułości i anteny. TX1U to adapter 2,4 GHz z anteną w obudowie wtyczki. v1a ma zewnętrzną antenę Airgain N2420, 3,3 dBi. ax (MCS0, DCM) może poprawić odbiór na brzegu pasma; antena dongla jest słabszym elementem niż antena v1a.

Opóźnienie jazdy i opóźnienie przy zmianie punktu dostępowego to dwie różne rzeczy.

- Mały pakiet na wolnym kanale wychodzi EDCA w kilka milisekund. OFDMA pomaga przy zatłoczonym 2,4 GHz. Na pustej sieci punkt dostępowy może poczekać na swoją kolejkę, więc OFDMA nie jest gwarantowanym zejściem opóźnienia w dół.
- MU-MIMO czasu jednej ramki w górę nie skraca.
- Oszczędzanie energii w donglu ma być wyłączone. Włączone dokłada odstęp DTIM, zwykle 100 ms albo więcej — ale tylko dla ruchu **w dół**; stacja w PS może nadać w każdej chwili. Opcje pośrednie (dynamic PS z czuwaniem ~100–200 ms po ruchu, TWT z 802.11ax) do sprawdzenia pomiarem, jeśli budżet baterii (§5) okaże się za ciasny. Priorytet 3 wygrywa z 4.
- Bez 802.11r zmiana punktu dostępowego to pełne WPA od nowa, przerwa rzędu setek milisekund i zerwany TCP. Pilot łączy się z centralką jeszcze raz, istniejącą ścieżką (keepalive, timeout 15 s). Z 802.11r przerwa schodzi do dziesiątek milisekund. k i v tylko podpowiadają, którego punktu użyć. Punkty dostępowe muszą mieć 802.11r włączone.

## 5. Bateria

Liczby z kart, nie z pomiaru pilota. Odbiór AIC8800D (moduł FRX, nie pomiar TX1U): 45 mA na 3,3 V. Po LDO w donglu i booście 90 % z ogniwa 3,7 V zostaje około 68 mA. Rdzeń U595 na LDO przy 160 MHz to 14 mA, PHY High-Speed w bezczynności około 14 mA. Razem nasłuch około 100 mA, czyli około 11 h na 1100 mAh. OLED około 20 mA schodzi z tego do około 9 h. Oba wyniki są powyżej progu 8 h. Margines znika, jeśli prawdziwy TX1U w odbiorze weźmie wyraźnie więcej niż 45 mA.

Kołyska otwarta, boost wyłączony przez EN: około 20 µA, bez zmian wobec v1a.

**Próg dla dongla (2026-11-22, [004](004-pre-review-1.md) §5.3).** 1100 mAh / 8 h = 137 mA średnio. Po odjęciu OLED (~20 mA) i MCU z PHY (10–25 mA — wartości katalogowe LPC55 są z CoreMark i „Active mode” bez opisu ruchu) na dongle zostaje 92–107 mA z ogniwa, czyli przy boost 85 % **≤ ~60 mA średnio z 5 V** w nasłuchu z wyłączonym PS. Liczba 45 mA wyżej to karta modułu FRX, nie pomiar TX1U. Pomiar TX1U na PC miernikiem USB jest w §6.3.

| Dongle z 5 V (PS wył.) | Z ogniwa | Razem z MCU 20 mA i OLED 20 mA | Czas na 1100 mAh |
|---|---|---|---|
| 45 mA (karta) | 72 mA | 112 mA | 9,8 h |
| 60 mA | 95 mA | 135 mA | 8,1 h |
| 80 mA | 127 mA | 167 mA | 6,6 h |

## 6. Certyfikacja: co odpada wobec v1a

v1a jest chip-down ESP32-C6. [006](../v1a/006-red-config-sheet.md) wycenia pełne EN 300 328, EN 301 489-1/-17 i ekspozycję, bo nie ma raportu modułu do podłożenia. [007](../v1a/007-red-cost-savings.md) opisuje tańsze warianty (EIRP < 10 dBm, moduł MINI-1U, antena ≤ 2,33 dBi). Ta wersja zdejmuje radio z płytki, więc te dźwignie przestają być potrzebne. Zostaje wybór, czy dongle jest w pudełku.

### 6.1 Pilot sprzedawany bez dongla

Użytkownik wpina własny, gotowy adapter z oznaczeniem CE.

Definicja z art. 2 ust. 1 pkt 1 RED: urządzenie radiowe to produkt, który „intentionally emits and/or receives radio waves for the purpose of radio communication”. Płytka bez nadajnika i bez odbiornika fal radiowych sama nie emituje i nie odbiera. [WNIOSEK] RED jej nie obejmuje, dopóki w zestawie nie ma radia.

Odpada wtedy, wobec zakresu z `006`:

| Pozycja v1a | Dlaczego odpada |
|---|---|
| EN 300 328 (widmo, art. 3.2), w tym ax, adaptacyjność, EIRP, blokowanie odbiornika | Brak radia w wyrobie. To największa pozycja wyceny chip-down. |
| EN 301 489-17 (EMC urządzenia radiowego) | Ta część jest pod RED. Zostaje EMC wyrobu nieradiowego, patrz niżej. |
| Ekspozycja (EN 62479 / art. 3.1(a) dla pola od anteny w dłoni) | Brak anteny w wyrobie. |
| Warunki certyfikatu modułu Espressif: antena ≤ 2,33 dBi, 3,0–3,6 V, 20 cm, raporty ER330804 i EW330804 | Nie ma modułu. |
| Dwie próbki z `006` §5 (U.FL do pomiaru przewodzonego i antena do promieniowanego) | Nie ma złącza antenowego. |
| Art. 3(3)(d) RED dla sprzętu radiowego podłączonego do internetu | Hakiem jest „radio equipment”. [WNIOSEK] Bez radia w wyrobie ten punkt RED nie wstaje. Cyber Resilience Act od 11 grudnia 2027 to osobny akt; ten plan go nie rozstrzyga. |

Zostaje:

- Dyrektywa EMC 2014/30/UE dla samego pilota. Emisja i odporność przy USB High-Speed 480 Mb/s, przetwornicy 5 V i ładowarce. To nie jest za darmo: komora zostaje, zmienia się norma (typowo EN 55032 / EN 55035, do potwierdzenia z laboratorium), nie EN 301 489-17.
- Bezpieczeństwo ogniwa i ładowania, jak w v1a (PCM, NTC, okno 0–45 °C, IEC 62368-1 Annex M). LVD 2014/35/UE ma próg 75 V DC; piątka z USB i ogniwo 1S są poniżej. [WNIOSEK] Osobna deklaracja LVD nie wstaje, ocena bezpieczeństwa baterii zostaje.
- RoHS, GPSR, WEEE. Bez zmian.

### 6.2 Pilot sprzedawany z donglem w pudełku

Wtedy na rynek wchodzi zestaw z radiem. Producent zestawu odpowiada za całość. RED Guide: wcześniejszą ocenę części wolno wykorzystać i trzeba ją włożyć do dokumentacji technicznej, ale sama nie dowodzi zgodności całego wyrobu. [PRAWO / WNIOSEK]

Oszczędność wobec chip-down v1a:

- Widmo dongla jest zrobione przez jego producenta, na jego własnej antenie, bez naszej zmiany zysku. Nie powtarzamy EN 300 328 chip-down ani korekty anteny z certyfikatu MINI-1U (N2420 ma 3,3 dBi przy limicie modułu 2,33 dBi).
- Warunek: w pudełku jest gotowy adapter z własną deklaracją zgodności (Archer TX1U Nano albo równoważny z CE na ten sam czip). Goła płytka AIC8800 bez deklaracji przenosi widmo z powrotem na nas.
- EMC zestawu i tak robi laboratorium na pilocie z wpiętym donglem. Raport EMC samego adaptera nie pokrywa hosta. To samo zdanie, które [007](../v1a/007-red-cost-savings.md) cytuje z REDCA dla modułu.

Czego ten wariant nie zdejmuje: art. 3(3)(d), jeśli zestaw jest urządzeniem radiowym ze stosem IP. Ocena jak w [007](../v1a/007-red-cost-savings.md) §4, łącznie z hasłem Soft-AP, jeśli programowanie przez punkt dostępowy zostaje.

### 6.3 Otwarte, bo zmienia koszt

- [x] **Dongle nie jest w pudełku** (decyzja 2026-11-22). Użytkownik kupuje i wpina własny dongle z CE; instrukcja podaje sprawdzony model (TX1U Nano). Obowiązuje §6.1. §6.2 zostaje jako opis wariantu odrzuconego.
- [x] **Dongle docelowy: tylko TX1U Nano** (2,4 GHz). 5 GHz poza zakresem v1b (decyzja 2026-11-22).
- [ ] Zebrać deklarację zgodności konkretnego TX1U sprzedawanego w UE i sprawdzić, że obejmuje ten sprzęt, nie samą rodzinę czipa.
- [ ] Pobrać do `context/others/` dokument Komisji „Supplementary Guidance on the LVD/EMCD/RED” — RED Guide §1.6.3.1 („Non-radio products which function with radio equipment”) odsyła do niego wprost. Na nim oprzeć wniosek z §6.1.
- [ ] Jedna wycena laboratorium: EMC pilota w konfiguracji reprezentatywnej, czyli **z wpiętym donglem** i ładowarką z instrukcji. Bez EN 300 328. Zakres emisji promieniowanej zwykle do **2 GHz** (EN 55032 tab. 1: najwyższa częstotliwość wewnętrzna 480 MHz) [DO WERYFIKACJI z laboratorium]. Kryteria działania dla EN 55035 jak w 002 §5.6.
- CRA (Cyber Resilience Act) — patrz 000 §4. [WNIOSEK] Pilot łączący się z siecią podlega mu niezależnie od RED.

**Testy na PC z TX1U Nano** (decyzja 2026-11-22: **równolegle z rysowaniem i layoutem, nie blokują zamówienia PCB**; wynik może zmienić firmware i wymagania 000 §2, nie płytkę):

- [ ] Prąd z 5 V miernikiem USB: połączony bez ruchu i z pingiem co 20 ms, PS wyłączony (`iw dev … set power_save off`). Próg z §5.
- [ ] Roaming: dwa punkty dostępowe z FT-PSK, `wpa_supplicant` z `key_mgmt=FT-PSK`, `wpa_cli roam <BSSID>`, przerwa mierzona pingiem co 10 ms; `iw list` — czy karta zgłasza FT. BTM Request (802.11v) z punktu dostępowego — czy dociera.
- [ ] Lista plików firmware ładowanych przez sterownik (§4) i ich rozmiar; licencja.
- [ ] Dongle przez hub USB 1.1 — czy działa jako karta przy FS (§2).

## 7. Firmware, którego jeszcze nie ma

Zostaje: WiThrottle, Z21, BigFred, rysowanie ekranu, kolejki Embassy, logika domeny.

Dochodzi:

1. Host USB High-Speed (na LPC55: model portu z EHCI §2/§4 + listy PTD, [002](002-changes.md) §7) i protokół AIC8800 (eject pamięci masowej, ładowanie firmware z U2, jedna stacja, DHCP, jeden TCP, jeden UDP).
2. Suplikant: WPA2-PSK, FT-PSK, PMF optional, logika 802.11k/v; wyłączone oszczędzanie energii. SAE w drugim etapie (§4). Bez wsparcia FT w firmware dongla roaming 11r nie działa.
3. SPI OLED przez DMA, żeby transfer ekranu nie trzymał przerwań USB.
4. Aktualizacja firmware przez port ładowania (USB0 FS: ISP z ROM albo DFU w aplikacji, [002](002-changes.md) §3.6).

Budżet pamięci LPC55S69 (320 KB SRAM, 640 KB flash) na stos IP, suplikant z SAE, sterownik AIC i bufory USB — szacunek przed rozbudową kodu.

Na slocie 20 ms między poleceniami prędkości zostaje zapas: ramka OLED to 1024 bajty, a przy SPI 10 MHz transmisja trwa około 0,8 ms i idzie przez DMA. Ciasny jest czas pracy na baterii, nie rdzeń (655 CoreMark wobec 497 na ESP32-C6).
