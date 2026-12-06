# 000 — LongFred v1b: kontekst projektu

Data: 2026-11-22. Ten plik mówi, **po co** jest v1b i jakie są priorytety. Decyzje techniczne są w kolejnych plikach:

| Plik | Co zawiera |
|---|---|
| [001-usb-version.md](001-usb-version.md) | Decyzja o Wi-Fi jako donglu USB, wymagania radiowe, budżet baterii, certyfikacja |
| [002-changes.md](002-changes.md) | Zmiany schematu: MCU LPC55S69, port rozszerzeń, zasilanie, EMC/ESD, piny, BOM |
| [003-schematics.md](003-schematics.md) | Rozmieszczenie elementów na płytce i trasy wiązek |
| [004-pre-review-1.md](004-pre-review-1.md) | Review planów 000–003 i rejestr decyzji z 2026-11-22 (§10) |
| [005-nets.md](005-nets.md) | Kolejność elementów na sieciach, szerokości ścieżek, klasy sieci |
| [006-loconet-optional-port.md](006-loconet-optional-port.md) | Opcjonalny port LocoNet (arkusz `loconet`, bez zasilania z RailSync), BOM, bramka wydania po przymiarce w pcbnew |
| [007-six-layers.md](007-six-layers.md) | Przejście na 6 warstw (2026-12-03): stackup, role warstw, co idzie na In3, kolejność prac w KiCad |

Przy konflikcie między tym plikiem a 001–003 priorytety stąd wygrywają, a szczegół techniczny wygrywa z 001–003.

## 1. Co to jest

LongFred to **ręczny pilot do zdalnego sterowania lokomotywami w systemie DCC**. Rozmawia z centralą po sieci Wi-Fi protokołami **WiThrottle** i **Z21**. Pilot ma wyświetlacz, enkoder, joystick, przyciski funkcyjne, dźwignię kierunku i przycisk EStop. Zasila go ogniwo LiPo ładowane przez USB-C.

Projekt jest hobbystyczny. Docelowo idzie do sprzedaży w **bardzo małym nakładzie, jako kit DIY**.

## 2. Priorytety

Kolejność ma znaczenie: wyższy punkt wygrywa, gdy dwa się kłócą.

1. **Bezpieczeństwo ogniwa i ładowania.** Pilot jest w dłoni. Ładowarka, PCM ogniwa, NTC, okno temperatur ładowania i ograniczenia prądu nie są miejscem na oszczędności.
2. **Łączność z routerem bez kompromisów.** Wi-Fi 6 (802.11ax), sprawny roaming i niskie opóźnienie. Zakłóceń nie tłumimy kosztem zasięgu: żadnego tłumienia anteny, żadnego ograniczania mocy nadawania pod kątem testów.
3. **Niskie opóźnienie zamiast przepustowości.** Ruch to krótkie komendy prędkości i funkcji. Megabity nie mają znaczenia, liczy się czas od ruchu ręki do pakietu w centrali i ciągłość połączenia przy przejściu między punktami dostępowymi.
4. **Około 8 h pracy na LiPo**, z włączonym Wi-Fi i wyświetlaczem.
5. **Zgodność z CE w jak najszerszym zakresie**, także tam, gdzie prawo nie wymaga badań w laboratorium — ale bez pogorszenia punktów 1–4. Każda optymalizacja ESD i EMC, która nie zmienia łączności, jest mile widziana.

## 3. Wi-Fi

- **Standard: Wi-Fi 6 (802.11ax).** OFDMA i MU-MIMO robi firmware dongla. **Roaming: 802.11k, v i r** — po stronie suplikanta w firmware pilota (001 §4).
- **Radio nie jest na płytce.** W v1a był ESP32-C6 na płytce. W v1b Wi-Fi to **gotowy dongle USB z własną certyfikacją CE/RED**, wpinany opcjonalnie przez użytkownika do portu rozszerzeń (USB-A, host High-Speed). Cel: AIC8800DW (Archer TX1U Nano) i ta sama rodzina czipów, od 2026-12-03 także RTL8811AU (Archer T2U Nano) i RTL8852BU (Archer TX20U Nano, nadawanie 1SS) — 002, wstęp; [008](008-usb-a-power-rtl-dongles.md).
- **Dlaczego tak:** radio to najtrudniejsza i najdroższa część certyfikacji. Dongle ma własne badania widma na własnej antenie, z dobrymi parametrami anteny i bez potrzeby jej przytłumiania. Płytka pilota nie zmienia ani anteny, ani mocy dongla.
- **Położenie dongla: na szczycie pilota, nad wyświetlaczem.** Pilot jest trzymany za dolną część; dłoń i ogniwo nie mogą zasłaniać anteny. Dlatego port rozszerzeń jest na prawej krótkiej krawędzi płytki, po stronie wyświetlacza, a ogniwo w przeciwnej połowie (002 §4.0, 003 §2.12).
- Na płytce nie ma żadnego nadajnika. ESP32 z wyłączonym na stałe Wi-Fi nie byłby rozwiązaniem: sprzęt z radiem zostaje urządzeniem radiowym w rozumieniu RED niezależnie od firmware (RED Guide 2018, §1.6.1 i §1.7; `context/others/RED-Guide-2014-53-EU-2018-06-05.md`).

## 4. Certyfikacja — cel

Cel: **pilot sprzedawany bez radia w zestawie mieści się w samodzielnej ocenie zgodności CE**, bez kosztów laboratorium radiowego.

- **RED 2014/53/UE** — [WNIOSEK] nie obejmuje pilota bez dongla, bo płytka nie emituje i nie odbiera fal radiowych (art. 2 ust. 1 pkt 1; 001 §6.1). Dongle w pudełku zmienia sytuację (001 §6.2). **Decyzja 2026-11-22: dongle nie jest w pudełku** — użytkownik kupuje i wpina własny (TX1U Nano wg instrukcji). Wniosek do oparcia na „Supplementary Guidance on the LVD/EMCD/RED” (001 §6.3).
- **EMC 2014/30/UE** — dotyczy pilota. Dyrektywa dopuszcza ocenę wewnętrzną producenta (kontrola wewnętrzna produkcji, załącznik II), bez jednostki notyfikowanej. Badania w laboratorium nie są więc obowiązkiem formalnym, ale zgodność z EN 55032 / EN 55035 trzeba umieć wykazać — projekt płytki ma te normy przejść z zapasem, tak jakby badanie było (002 §5).
- **LVD** — [WNIOSEK] nie wstaje: ogniwo 1S i 5 V z USB są poniżej progu 75 V DC. Ocena bezpieczeństwa baterii zostaje (IEC 62368-1 załącznik M jako punkt odniesienia).
- **RoHS, GPSR, WEEE** — jak dla każdego wyrobu elektronicznego.
- **CRA (Cyber Resilience Act, rozporządzenie 2024/2847)** — [WNIOSEK] pilot łączy się z siecią i z centralą, więc jest produktem z elementami cyfrowymi niezależnie od RED; mały nakład nie zwalnia przy sprzedaży. Daty [DO WERYFIKACJI]: zgłaszanie aktywnie wykorzystywanych podatności od **11 września 2026**, pełne wymagania od **11 grudnia 2027**. Wymagania firmware (secure boot, polityka aktualizacji) — decyzja później. Sprzętowo v1b ma drogę aktualizacji dla użytkownika przez port ładowania (002 §3.6).

Oznaczenia [PRAWO] / [WNIOSEK] jak w 001: wniosek to interpretacja do potwierdzenia, nie opinia prawna.

## 5. Co z tego wynika dla płytki

| Priorytet | Skutek w v1b | Gdzie |
|---|---|---|
| Bezpieczeństwo ogniwa | Ładowarka SGM41511 z NTC i oknem temperatur zostaje z v1a; port rozszerzeń z kluczem prądowym TPS2553 (próg ~0,8 A: 723 / 786 / 859 mA przy R65 33 kΩ od 2026-12-03, wcześniej ~0,6 A; stały prąd) i rozłączaniem z GPIO według polityki portu w firmware; **złącze ogniwa JST PH 2 A** (z goldpinem J12 jako alternatywą), bo port na progu klucza daje ~1,6–1,75 A z ogniwa (008 §2.6); **ochrona przed odwrotnie wpiętym ogniwem**, działająca też przy podłączonej ładowarce | 002 §1, §1.2, §4.1, §7 |
| Łączność | Host USB High-Speed z PHY w MCU; port na szczycie, z dala od ogniwa i dłoni; przetwornice ~95 mm od anteny; piątka do dongla filtrowana ferrytem. Roaming 11r/k/v zależy od firmware dongla (FullMAC) — test na PC | 001 §4, §6.3; 002 §3.3, §4; 003 §1 |
| Niskie opóźnienie | Para USB bez odgałęzień i rezystorów; transfer sterowania w mikroramce 125 µs; MCU ≥ 90 MHz przy aktywnym USB | 002 §3, 003 §3 |
| 8 h na LiPo | LPC55S69, boost synchroniczny z PFM, LDO zamiast buck-boost; ~10,5 h z OLED to rachunek z wartości katalogowych. **Warunek: dongle ≤ ~60 mA średnio z 5 V** w nasłuchu — do zmierzenia na PC | 001 §5, 002 §7.1 |
| EMC i ESD | Metal pod palcem do masy, rezystory przy układach, klampy przy złączach, szew masy po obwodzie, przetwornice w jednej strefie, kwarc i PHY z dala od przetwornic. **6 warstw** (2026-12-03): B.Cu nad ciągłą GND, długie linie między płaszczyznami, para USB1 na F.Cu bez przelotek | 002 §5, 003 §1–§3, 007 |

## 6. Granice

- Optymalizacje EMC, które ograniczają łączność (tłumienie dongla, ekranowanie anteny, ograniczanie mocy, ferryty na liniach danych USB), są **odrzucane**.
- Optymalizacje, które zwiększają koszt kitu, są dopuszczalne, jeśli poprawiają bezpieczeństwo ogniwa albo odporność ESD.
- Kit DIY: elementy montowane przez użytkownika (złącza DNP, wyświetlacz, dongle) muszą dać się wstawić bez sprzętu laboratoryjnego, a pomyłka przy montażu nie może prowadzić do niebezpiecznego stanu ładowania (stąd usunięcie ścieżki AAA i zworek JP6/JP7, 002 §2.2, oraz ochrona polaryzacji ogniwa, 002 §1.2).
- Ogniwo: kit zawiera pakiet z wtykiem JST PH o sprawdzonej kolejności pinów, ale płytka przyjmuje też pakiet użytkownika — przez gniazdo J2 albo goldpin J12. **Nie wymagamy NTC w pakiecie**: termistor wybiera JP5 (RT3 na płytce albo NTC pakietu / zewnętrzny), jak w v1a.
- Aktualizacja firmware kablem, którym pilot się ładuje (USB-C, USB0 FS), bez otwierania obudowy (002 §3.6).
