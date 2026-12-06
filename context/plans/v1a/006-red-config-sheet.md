# 006 — Arkusz konfiguracji do wyceny badań RED (longfred-v1a)

Cel: jeden dokument do wysłania 2–3 laboratoriom (np. PWr LTA, Łukasiewicz PIT, inne akredytowane wg ISO/IEC 17025), żeby dostać porównywalne wyceny. Pola oznaczone **TBD** są decyzjami do zamknięcia przed wysyłką.

Trasa: samodzielna deklaracja (Module A), badania w laboratorium, bez jednostki notyfikowanej.

## 1. Wnioskowany zakres

| Artykuł RED | Norma | Kto robi |
|---|---|---|
| 3.2 widmo | EN 300 328 V2.2.2 | laboratorium (wycena) |
| 3.1(b) EMC | EN 301 489-1 V2.2.3, EN 301 489-17 | laboratorium (wycena) |
| 3.1(a) bezpieczeństwo | EN IEC 62368-1 | samodzielnie; zapytać, ile kosztuje przegląd w laboratorium (opcja) |
| 3.1(a) ekspozycja | EN 62479 (ocena obliczeniowa) | samodzielnie, pod warunkiem EIRP ≤ 20 mW |
| 3.3(d) cyber | EN 18031-1 | samodzielnie (Module A); poza zakresem wyceny |

Prośba do laboratorium: wycena osobno dla (a) EN 300 328, (b) EN 301 489-1/-17, (c) pre-compliance EMC (pół dnia), (d) powtórka testu po poprawkach. Czas komory, liczba próbek, termin.

## 2. Produkt

| Pole | Wartość |
|---|---|
| Nazwa / model | LongFred, rewizja v1a |
| Opis | Ręczny manipulator DCC (pilot) Wi‑Fi do centralek modelarskich (WiThrottle, Z21, BigFred), obudowa trzymana w dłoni |
| Producent | railcraft.tech (**TBD:** pełna nazwa i adres do deklaracji i etykiety) |
| Zasilanie | Ogniwo Li‑Po 3,7 V 1200 mAh z PCM + NTC (Akyga LP503759), ładowanie z USB‑C 5 V (SGM41511, przetwornica 1,5 MHz, ładowanie do 0,9C, napięcie końcowe 4,112 V) |
| Brak | wejścia sieciowego 230 V, portów przewodowych poza USB‑C (tylko ładowanie), gniazd użytkownika poza J7/J8 wewnątrz obudowy |
| Wymiary PCB | ok. 144,15 × 35,35 mm, 4 warstwy, ENIG |
| Użytkowanie | w dłoni, odległość od ciała < 20 cm |
| Środowisko | wnętrza, 0–45 °C (okno ładowania) |

## 3. Radio

| Pole | Wartość |
|---|---|
| Układ | Espressif ESP32‑C6 (QFN‑40), **chip‑down** (wariant A) albo ESP32‑C6‑MINI‑1U (wariant B, **TBD**) |
| Kwarc | 40 MHz ±10 ppm (wariant A) |
| Technologia w produkcji | tylko Wi‑Fi 2,4 GHz, IEEE 802.11b/g/n/ax (Wi‑Fi 6, HE20), kanał 20 MHz; stacja (STA), plus Soft‑AP w trybie programowania |
| Wyłączone na stałe w firmware | Bluetooth LE, IEEE 802.15.4 (**TBD:** potwierdzić w ESP‑IDF i w kodzie). 802.11ax zostaje (decyzja projektowa) |
| Pasmo | 2400–2483,5 MHz, kanały 1–13 (**TBD:** czy ograniczyć do 1–11) |
| Moc maksymalna zadeklarowana | EIRP ≤ 13 dBm (20 mW) w firmware (**TBD:** potwierdzić z właścicielem) |
| Antena | Airgain N2420, 3,3 dBi (karta 063‑02‑00‑001‑1 rev. N), kabel mikro‑coax Ø 1,13 mm, złącze U.FL (J4). Wariant B: antena ≤ 2,33 dBi typu sleeve monopole zgodna z certyfikatem modułu |
| Długość kabla antenowego | **TBD** |
| Tłumienie kabla (dB) | **TBD** (z karty lub pomiar) |
| Zysk w obudowie | **TBD** (pomiar w obudowie; karta mierzona na ABS 90 × 90 mm) |
| Adaptacyjność | nie dotyczy przy EIRP ≤ 10 dBm; przy 10–13 dBm zapytać laboratorium, czy wymagany jest tryb adaptacyjny lub MU ≤ 10 % |
| Złącze pomiarowe | U.FL J4 (pomiar przewodzony) |

## 4. Konfiguracja do zamrożenia

| Element | Decyzja |
|---|---|
| Wyświetlacz | J10 (ER‑OLED0.96‑1.3W przez ZIF), J5 i J9 nie obsadzane (**TBD:** potwierdzić) |
| Kable w konfiguracji testowej | ogniwo (J2), kołyska (J3), dźwignia (J8), enkoder (J7) — długości **TBD** |
| Obudowa | **TBD:** materiał, wymiary, pozycja anteny (karta N2420: ≥ 5 mm nad PCB, ≥ 5 mm od krawędzi, ≥ 1,6 mm od ścianek) |
| Ładowarka do testów EMC | typowa, CE, 5 V (**TBD:** model) |
| Wersja sprzętu | PCB longfred-v1a, BOM z `002-sbom.md` |
| Wersja firmware | **TBD** (numer builda; zmiana po badaniach wymaga oceny wpływu) |

## 5. Wymagania wobec próbek

- 1 próbka z gniazdem U.FL do pomiarów przewodzonych, 1 próbka z anteną do promieniowanych (potwierdzić z laboratorium).
- Firmware testowy: stały kanał, tryb modulacji/prędkość, stała moc, ciągłe nadawanie i odbiór; sterowanie przez USB lub UART (**TBD:** do napisania).
- Tryb EMC: normalna praca (Wi‑Fi połączone, ładowanie USB, wyświetlacz aktywny) i tryb ładowania.

## 6. Kryteria funkcjonalne dla odporności (EN 301 489‑1)

Propozycja kryteriów do uzgodnienia z laboratorium:

- Łącze Wi‑Fi nie może się zerwać na trwałe; krótka utrata pakietów dopuszczalna, jeśli pilot sam wróci do działania.
- Pilot nie może wysłać nieprawdziwej komendy prędkości, kierunku ani funkcji.
- Przycisk EStop działa po zakończeniu ekspozycji.
- Po ESD dopuszczalny restart z automatycznym powrotem do poprzedniego stanu (**TBD:** do potwierdzenia, że firmware to robi i nie wysyła ruchu po restarcie).

## 7. Pytania do laboratorium

1. Czy dla EIRP ≤ 13 dBm i kanału 20 MHz wystarczy ograniczony zestaw testów EN 300 328 (moc, PSD, emisje poza pasmem, odbiornik)? Ile godzin w komorze? Ile dokłada tryb 802.11ax (HE20) względem b/g/n i czy wystarczy najgorszy przypadek per modulacja?
2. Czy przyjmują pomiar przewodzony plus zadeklarowany zysk anteny, czy wymagają pomiaru promieniowanego?
3. Czy uznają raport EN 300 328 modułu ESP32‑C6‑MINI‑1U przy zmianie anteny (≤ 2,33 dBi, ten sam typ)? Co z antenami o większym zysku?
4. Czy EN 301 489‑1/‑17 wymaga dla pilota na baterii z ładowaniem USB badania na porcie DC? (kabel < 3 m)
5. Czy robią przegląd EN 62368‑1 dla urządzenia na baterii i ile kosztuje?
6. Cena pre‑compliance EMC i powtórki.
7. Czas oczekiwania i formularz deklaracji producenta.

## 8. Koszty poza laboratorium (do uwzględnienia)

Dokumentacja techniczna (10 lat), deklaracja zgodności UE, etykieta CE i dane producenta, instrukcja z pasmem i mocą maksymalną (art. 10(8)), oświadczenia RoHS dostawców, rejestracja WEEE/BDO i obowiązki wobec baterii (**TBD:** doprecyzować w Polsce).
