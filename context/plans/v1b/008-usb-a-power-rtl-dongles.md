# 008 — Zasilanie portu rozszerzeń (USB-A) a dongle Realtek RTL8811AU i RTL8852BU

Data: 2026-12-03. Wejście:
- [002-changes.md](002-changes.md) §4.0, §4.1, §5.5, §7;
- [004-pre-review-1.md](004-pre-review-1.md) §2.1, §5.2, §5.3;
- [005-nets.md](005-nets.md), [007-six-layers.md](007-six-layers.md) §6;
- netlista z `kicad-cli` (schemat z 2026-12-03);
- kopia robocza `boards/longfred-v1b/longfred-v1b.kicad_pcb` (2026-12-03 08:45, niezatwierdzona);
- karty w repo: `context/datasheets/C919459-TPS61023DRLR/`, `C55266-TPS2553DBVR/`, `C97029-WPN252010H1R0MT/`, `C2761501-UB1112C-4K1-4F/`, `C699848-SGM41511YTQF24G-TR/`, `C604053-NCV8177BMX330TCG/`;
- firmware (`dcc-bigfred/longfred`): `docs/plans/v1b/software.md` §6.6, §9.1, §15–§17, `etapy.md` (WR7, WX2–WX8), `rtl8821a.md`, `rtl8852b.md`, `crates/app/src/power/wifi_gate.rs`, `crates/app/src/usb_port.rs`, `crates/firmware-lpc55/src/board/{dongle,usb1_host,rtl_dongle,wifi}.rs`.

Ten plik zamyka pytanie z software.md §17 p. 7 oraz O9 i O11: czy tor 5 V portu rozszerzeń, zaprojektowany pod AIC8800 (TX1U Nano), zasili też RTL8811AU (obraz `longfred-v1b-rtl`) i RTL8852BU (obraz `longfred-v1b-ax`). Plik niczego nie zmienia w KiCad ani w innych planach. Decyzje z §6 trzeba dopiero przenieść do 002/005.

**Stan 2026-12-03 (wieczór):** rekomendacje §6.1 #1–#3 i #5 są w schemacie (`usb-a.kicad_sch`, przez Konnect MCP; tabela w 002 §6.3). #4 (pas 5 V) i footprinty L6 / C70 / C78 czekają na PCB. Decyzje przeniesione do 000 §3 i §5, 002 (wstęp, §4.1, §5.5, §6, §6.1–§6.3, §7), 005 i 007 §6. Docelowe dongle portu: AIC8800, RTL8811AU i RTL8852BU. Liczby w §0–§5 opisują stan przed zmianą (R65 43,2 kΩ, WPN252010, 100 µF).

Znaczniki jak w 004: **[SPRAWDZONE]** — z karty albo pliku w repo; **[ANALIZA]** — mój rachunek; **[DO WERYFIKACJI]** — do potwierdzenia pomiarem albo źródłem.

Liczby poboru dongli mają własne znaczniki:
- **[KARTA]** — karta modułu albo czipu;
- **[POMIAR]** — opublikowany pomiar;
- **[SZACUNEK]** — przeliczenie albo ocena.

## 0. Podsumowanie — werdykt

| Dongle (obraz) | Szczyt z 5 V [SZACUNEK] | Werdykt przy dzisiejszym sprzęcie | Margines wobec minimum progu klucza 550 mA | Po zmianach z §6 |
|---|---|---|---|---|
| **AIC8800DW — TX1U Nano** (`longfred-v1b`) | TX ~300 mA, szczyty ~470–500 mA | **OK** | TX 1,8×, szczyt 1,1–1,2× | OK, zapas 1,4–1,5× |
| **RTL8811AU — T2U Nano** (`longfred-v1b-rtl`) | TX 270–300 mA, szczyty ~400 mA | **OK** — z zastrzeżeniem spadku na pasie 5 V w kopii roboczej (§2.4) | TX 1,8–2,0×, szczyt ~1,4× | OK, zapas ~1,8× |
| **RTL8852BU / RTL8832BU — TX20U Nano** (`longfred-v1b-ax`) | przepływność 400–500 mA, paczki 2SS 600–700 mA, krótkie szczyty 0,9–1,2 A | **NIE OK** — paczki 2SS przekraczają nawet **maksimum** progu (667 mA) | przepływność 1,1–1,4×, paczki 2SS **0,8–0,9×**, szczyty 0,5–0,6× | **graniczny / OK tylko z 1SS w firmware** (§4.3) |

Wnioski:

1. **Boost TPS61023 nie jest wąskim gardłem.** Przy 3,0 V na wejściu daje ≥ 1,33 A wyjścia [ANALIZA, §2.1]. Ogranicza klucz TPS2553 z R65 = 43,2 kΩ (550 / 605 / 667 mA) i — po jego podniesieniu — dławik L6 (Isat 3,1 A).
2. **RTL8852BU nadaje paczki 2SS po 600–700 mA, a te trwają do ~5,5 ms.** Klucz w trybie stałoprądowym tnie je do 550–667 mA. 120 µF na porcie nie utrzyma napięcia dłużej niż ~0,1–0,2 ms (§2.5). Skutek: zapad VBUS dongla, a przy dłuższych seriach FAULT po 3–11 ms i odcięcie portu przez politykę.
3. **Przy progu Wi-Fi 3,35 V szczyty RTL8852BU grożą brown-outem +3V3** (§2.7). Szczyt z ogniwa ~1,3–1,75 A daje `/SYS` ~2,9–3,0 V, a USB1_3V3 wymaga ≥ 3,0 V.
4. **Firmware nie sprawdza `USB1_OVERCURRENTN` w trakcie sesji dongla** — tylko między sesjami (§2.8). To trzeba poprawić niezależnie od dongla.
5. **Mechanika: TX20U Nano ma 26,8 mm**, czyli ~9 mm więcej niż TX1U. W kopii roboczej PCB gniazdo J11 jest obrócone na dolny długi bok (§5) — inaczej niż w 002 §4.0. Otwór 14 × 7,5 mm z 002 jest za mały na korpus każdego z trzech dongli, jeśli czoło gniazda jest cofnięte za zewnętrzną ścianę obudowy.

Najważniejsze rekomendacje (pełna lista w §6):

1. **R65 (R_ILIM) 43,2 kΩ → 33 kΩ** (C25779, Basic): próg 723 / 786 / 859 mA. — **w schemacie 2026-12-03**
2. **L6 → dławik 4 × 4 mm z Isat ≥ 4,5 A**, np. XR XRNR4020-1uH/M (C53133270) albo Sunlord SWPA4030S1R0NT (C42193). Warunek pkt 1. — **w schemacie 2026-12-03: SWPA4030S1R0NT (C42193), `L_Sunlord_SWPA4030S`; footprint w PCB do podmiany**
3. **C70 100 µF → 220 µF polimer.** Nie dokładać drugiego dużego C: na wyjściu klucza > ~300 µF start zaczyna gonić deglitch FAULT (§2.5). — **w schemacie 2026-12-03: C2939793, `CP_Elec_6.3x5.9`; footprint w PCB do podmiany**
4. **Pas 5 V na In2 do 4 mm i ≥ 3 przelotki na końcach**, jak w 005/007 — w kopii roboczej jest nadal 0,8 mm i 2 przelotki. — **2026-12-03: czeka na PCB** (klasa `5V_BUS` 4,0 mm już jest)

   Do tego C_FF z §6.1 #5: **C78 220 pF (C39122) równolegle do R62, w schemacie 2026-12-03, DNP**.
5. Firmware:
   - RTL8852BU tylko 1SS i jeden tor TX (bez STBC), 2,4 GHz / 20 MHz;
   - próg Wi-Fi zależny od czipu (AX 3,50 / 3,65 V);
   - kontrola OC i VBUS_valid w czasie sesji.

## 1. Tor zasilania — elementy

Tor (netlista 2026-12-03, [SPRAWDZONE]):

```
ogniwo ─ J2 (JST PH, 2 A) ─ Q6 FS8205A ─ U3 SGM41511 BATFET ─ /SYS ─ R64 0 Ω ─ /usb-a/BOOST_IN (C57)
  ─ L6 ─ U9 TPS61023 ─ /usb-a/BOOST_OUT (C58, C59, R62/R63) ─ FB2 ─ /usb-a/USB_5V_SW (C61, C60, pas In2)
  ─ U10 TPS2553 (R65 na ILIM) ─ /USB_A_5V (C70, C62, C63, C64, D4.5, U1.36) ─ J11 VBUS
USB_A_EN (U1.80 PIO1_29) → U9.2 EN, U10.3 EN, R67 100 kΩ do GND
USB_A_OC (U1.65 PIO1_30, USB1_OVERCURRENTN) ← U10.4 FAULT, R66 47 kΩ do +3V3
```

| Ref | Część (LCSC) | Wartość / parametr kluczowy | Źródło | Uwaga |
|---|---|---|---|---|
| J2 | JST S3B-PH-SM4-TB (C265101) | 2 A | 002 §1.2 | prąd ogniwa ciągły |
| Q6 | FS8205A (C908265) | para ~40–64 mΩ | 002 §1.3 | ~55–83 mV przy 1,3 A |
| U3 | SGM41511 (C699848) | BATFET ≤ 6 A ciągle, VSYS_MIN 3,5 V (tylko przy pracy ładowarki) | karta w repo | R_on BATFET [DO WERYFIKACJI, rzędu 20 mΩ] |
| C22, C25 | 2× 22 µF 0805 (C29277) | `/SYS` | netlista | |
| R64 | 0 Ω 0805 (C17477) | punkt pomiaru prądu boosta | netlista | |
| C57 | 10 µF 0805 (C17024) | wejście boosta | netlista | karta: ≥ 1 µF efektywnie |
| **U9** | **TPS61023DRLR (C919459)** | dolina prądu klucza **min 2,7 / typ 3,7 A**; 1 MHz; R_on 47 / 68 mΩ; start 700 µs; „true disconnect” | SLVSF14B tab. 6.5 | §2.1 |
| **L6** | **Sunlord WPN252010H1R0MT (C97029)** | 1 µH ±20 %, **Isat 3,1 A gwarant.**, Irms 2,5 A, **DCR 63 typ / 76 maks. mΩ**, 2,5 × 2,0 × 1,0 mm | karta w repo | §2.2; stan C97029 ~907 szt. |
| R62 / R63 | 750 kΩ / 100 kΩ | V_OUT 5,06 V nom. (4,93–5,19 V z VREF ±2,5 %) | 002 §4.1 | brak C_FF (§2.5) |
| C58, C59 | 2× 22 µF / 10 V 0805 (C29277) | wyjście boosta, ~2 × 9–11 µF przy 5 V [SZACUNEK] | netlista | |
| FB2 | Sunlord PZ2012U221-2R0TF (C44361) | 220 Ω @ 100 MHz, 2 A, DCR ≤ 70 mΩ | 002 §4.1 | |
| C61, C60 | 10 µF + 100 nF | wejście klucza | netlista | |
| Pas 5 V `/usb-a/USB_5V_SW` | In2, 15,2 µm | **kopia robocza: 0,8 mm × 110 mm ≈ 156 mΩ, 2 przelotki 0,9/0,5**; plan 4 mm × 90 mm ≈ 25 mΩ, ≥ 3 przelotki na koniec | `.kicad_pcb`, 005, 007 §6 | §2.4 |
| **U10** | **TPS2553DBVR (C55266)** | R_on 85 typ / 135 mΩ maks. (gorący); **ograniczenie stałoprądowe, auto-retry** (nie `-1`); czas reakcji 2 µs; FAULT deglitch **3 / 7,5 / 11 ms**; narastanie wyjścia 0,7–1,1 ms; IEC 61000-4-2 ±8 kV na OUT | SLVS841G | §2.3 |
| **R65** | **43,2 kΩ 1 % (C25894)** | **I_OS 550 / 605 / 667 mA** (równ. 1–3) | netlista + karta | §2.3, §6 |
| R66 | 47 kΩ (C25792) | pull-up FAULT do +3V3 | netlista | |
| R67 | 100 kΩ (C25741) | pull-down `USB_A_EN` | netlista | |
| **C70** | **AISHI SA11AM101A19R15XXX (C135491)** | **100 µF / 10 V polimer 7343, ESR 15 mΩ** | 002 §4.1 | §2.5 |
| C62, C63, C64 | 2× 22 µF 0805 + 100 nF | `/USB_A_5V` | netlista | efektywnie ~120 µF razem z C70 [SZACUNEK] |
| D4 | USBLC6-2SC6 (C7519) | VBUS na pinie 5 | netlista | |
| **J11** | **Foxconn UB1112C-4K1-4F (C2761501)** | **1,5 A**, styk ≤ 30 mΩ | karta w repo | §5 |
| `/USB_A_5V` → U1.36 | USB1_VBUS | VBUS_valid > 4,192 V | 002 §3.3 | firmware go nie czyta (§2.8) |

Ścieżki w kopii roboczej PCB [SPRAWDZONE skryptem po segmentach]:

| Sieć | Szerokości |
|---|---|
| `/SYS` | 0,5–0,8 mm F.Cu, ~19 mm |
| `BOOST_IN` | 0,2–0,8 mm, ~8 mm |
| `BOOST_SW` | 0,35–0,4 mm, ~4 mm |
| `BOOST_OUT` | 0,35–0,8 mm, ~7 mm |
| `USB_5V_SW` | **In2 0,8 mm × 110 mm** + F.Cu 0,4–0,8 mm |
| `/USB_A_5V` | 0,35–0,7 mm F.Cu, ~25 mm |
| `/USB_A_EN`, `/USB_A_OC` | tylko krótkie odcinki (3,7 i 2,7 mm) — długie trasy W6 na In3 **jeszcze nie poprowadzone** |

Węższe odcinki 0,35–0,4 mm przy padach SOT-563 i SOT-23-6 są krótkie i dopuszczalne. Pas In2 nie jest dopuszczalny (§2.4).

## 2. Obliczenia

Założenia:
- V_OUT boosta 5,06 V nom., 5,19 V maks., 4,89 V min. (VREF −2,5 % i dzielnik 1 %);
- f_SW 1 MHz, L z tolerancją −30 % (zalecenie karty §8.2.2.2);
- η = 0,85 przy szczycie (konserwatywnie);
- ogniwo Akyga LP503759: R_wew < 200 mΩ (v1a `components.md`), na zimno przyjęte 350 mΩ;
- droga ogniwo → `/SYS` ~0,1 Ω: J2, Q6, BATFET, ścieżki.

### 2.1 Boost: prąd maksymalny przy minimalnym napięciu

Równ. 1–2 karty, z doliną ILIM = 2,7 A (min.). Ripple pominięty — to strona bezpieczna, bo przy limicie doliny średni prąd dławika jest wyższy o ΔI/2.

| V_IN (`BOOST_IN`) | D | I_OUT przy limicie klucza boosta |
|---|---|---|
| 3,0 V (szpilka przy progu) | 0,51 | **≥ 1,33 A** |
| 3,2 V | 0,48 | ≥ 1,42 A |
| 3,35 V (próg Wi-Fi) | 0,45 | ≥ 1,48 A |
| 3,7 V | 0,39 | ≥ 1,64 A |

[ANALIZA] Kolejność ograniczeń boost > klucz jest zachowana także po podniesieniu progu klucza do ~0,86 A (§6.1): zapas ≥ 1,5×.

**Sprawność przy 3,35 V i 0,3–0,7 A** [SZACUNEK]. Karta podaje 94 % przy 3,6 V / 5 V / 1,5 A, ale na dławiku 4 × 4 mm z DCR ~10 mΩ (tab. 8-2).

| Strata przy 0,5 A wyjścia | Moc | Udział |
|---|---|---|
| L6 (I_rms² ≈ 1,07 A² × 76 mΩ) | ~80 mW | ~3,2 % |
| tranzystory | ~60 mW | ~2,5 % |
| przełączanie | — | ~2 % |

- **Dziś: η ≈ 86–89 %.**
- Z dławikiem 18–35 mΩ (§6.1): η ≈ 89–91 %.

### 2.2 Dławik L6

Szczyt prądu dławika (równ. 5–7), V_OUT 5,19 V, L 0,7 µH (−30 %), η 0,85:

| I_OUT | V_IN 3,0 V | V_IN 3,3 V | Wobec Isat 3,1 A (WPN252010) |
|---|---|---|---|
| 0,50 A | 2,11 A | 2,01 A | 1,47× |
| **0,667 A** (maks. dzisiejszego progu) | **2,45 A** | 2,32 A | **1,27×** |
| 0,86 A (maks. progu przy 33 kΩ) | 2,84 A | 2,63 A | **1,09× — za mało** |
| 0,94 A | 3,00 A | 2,82 A | ~1,0× |

[ANALIZA] Na dzisiejszy próg dławik wystarcza. Podniesienie progu klucza wymaga dławika z Isat ≥ 4,5 A.

Tętnienie ΔI ≈ 1,9–2,2 A p-p wynika z 1 µH przy 1 MHz. Tak samo jest w projekcie referencyjnym TI, więc to nie jest błąd.

### 2.3 Klucz TPS2553 i próg

| R_ILIM | I_OS min | typ | maks | LCSC |
|---|---|---|---|---|
| **43,2 kΩ (dziś)** | **550 mA** | 605 mA | 667 mA | C25894 |
| 36,5 kΩ | 653 mA | 713 mA | 781 mA | C25887 |
| 34,0 kΩ | 701 mA | 764 mA | 835 mA | C48939 |
| **33,0 kΩ (propozycja)** | **723 mA** | **786 mA** | **859 mA** | **C25779 (Basic)** |
| 30,1 kΩ | 794 mA | 860 mA | 936 mA | C29402 |

- TPS2553 (bez `-1`) przy przeciążeniu **trzyma I_OS i obniża napięcie**. Nie rozłącza się. Reakcja zajmuje ~2 µs.
- FAULT opada dopiero po 3–11 ms ciągłego ograniczania.
- Paczka TX powyżej progu nie wyłącza więc portu. **Obcina prąd dongla**, a różnicę oddaje pojemność na `/USB_A_5V` (§2.5).
- Straty klucza przy 0,86 A: 135 mΩ × 0,74 A² ≈ 0,1 W, ok. +18 °C (θJA 182,6 °C/W). Bez znaczenia.

### 2.4 Napięcie na gnieździe

Opór toru: FB2 70 mΩ + pas In2 + TPS2553 135 mΩ (gorący) + ~10 mΩ F.Cu. Styki J11 i wtyku dongla (2 × ≤ 30 mΩ) dochodzą osobno. V_boost min 4,89 V. [ANALIZA]

| Prąd | Pas 0,8 mm (kopia robocza, 156 mΩ) | Pas 4 mm (plan, 25 mΩ) |
|---|---|---|
| 0,3 A | 4,78 V | 4,82 V |
| 0,5 A | **4,70 V** | 4,77 V |
| 0,67 A | **4,64 V** | 4,73 V |
| 0,86 A | 4,57 V | 4,68 V |

- Norma hosta USB 2.0 to 4,75 V na porcie.
- Urządzenie musi działać od 4,40 V.
- Dongle mają własny LDO lub przetwornicę do 3,3 V, więc 4,6 V im nie przeszkadza. Granica normy jest jednak przekroczona już przy 0,5 A na dzisiejszym pasie.

**Pas 4 mm z 005/007 trzeba wykonać.** Podniesienie V_OUT dzielnikiem (R62 768 kΩ → 5,17 V nom.) jest możliwe, ale bez obciążenia daje do 5,29 V, ponad 5,25 V normy. Nie zalecam.

### 2.5 Pojemność, paczki TX i start

**Podtrzymanie paczki ponad progiem** (ΔV = I_nadmiar · t / C):

| Nadmiar ponad I_OS | Czas | C 120 µF (dziś) | C 340 µF |
|---|---|---|---|
| 0,2 A | 0,2 ms | 0,33 V | 0,12 V |
| 0,2 A | 1 ms | **1,67 V** | 0,59 V |
| 0,3 A | 0,5 ms | **1,25 V** | 0,44 V |
| 0,2 A | 5 ms | > 5 V (zapad) | 2,9 V |

[ANALIZA] Pojemność ratuje tylko szpilki do ~0,1–0,2 ms. Paczka PPDU trwa do ~5,5 ms (dotyczy RTL8852BU). Na paczki milisekundowe jedynym lekarstwem jest próg klucza powyżej prądu paczki. Większe C tego nie zastąpi.

**Start i wpięcie dongla.** TPS2553 narasta 0,7–1,1 ms. Pojemność za kluczem ładuje się więc prądem ograniczonym do I_OS:

| C za kluczem | t ładowania do 5 V przy I_OS min 550 mA | przy 723 mA (33 kΩ) | wobec deglitch FAULT min 3 ms |
|---|---|---|---|
| ~120 µF (dziś) | 1,1 ms | 0,8 ms | OK |
| ~240 µF (C70 → 220 µF) | 2,2 ms | 1,7 ms | OK |
| ~340 µF (C70 + drugie 220 µF) | **3,1 ms** | 2,4 ms | **na granicy** — fałszywy FAULT przy starcie |

Do tego dochodzi pojemność wejściowa dongla, typowo ≤ 10–22 µF [SZACUNEK]. Przy wpięciu dongla do zasilonego portu rozdział ładunku daje zapad 5 V × 10 µF / (C + 10 µF):

| C na porcie | Zapad |
|---|---|
| 120 µF | ~0,38 V |
| 240 µF | ~0,2 V |

USB 2.0 dopuszcza 330 mV. **Wniosek:** C70 wymienić na 220 µF. Nie dokładać trzeciego dużego C.

**Pętla boosta.** Boost widzi przez FB2 i klucz ~140–260 µF pojemności efektywnej. Karta (§8.2.2.4) przy > 40 µF zaleca kondensator C_FF równolegle do R62, z zerem przy 1 kHz: C = 1 / (2π × 1 kHz × 750 kΩ) ≈ 212 pF → **220 pF C0G 0402, footprint z opcją DNP**. Rezystancja szeregowa FB2 + pas + klucz (~0,25 Ω) tłumi C70, więc to raczej zapas niż konieczność [DO WERYFIKACJI: skok obciążenia 0,1 → 0,6 A na płytce].

### 2.6 Strona ogniwa: J2, Q6, BATFET, pakiet

Prąd z ogniwa = 5,06 V × I_OUT / (V_IN × η), plus system ~0,1 A. [ANALIZA]

| I_OUT boosta | 3,7 V, η 0,90 | 3,35 V, η 0,87 | 3,1 V, η 0,85 |
|---|---|---|---|
| 0,30 A | 0,46 A | 0,52 A | 0,58 A |
| 0,50 A | 0,76 A | 0,87 A | 0,96 A |
| 0,667 A (dziś maks.) | 1,01 A | 1,16 A | 1,28 A |
| 0,86 A (33 kΩ, maks.) | 1,31 A | 1,50 A | **1,65 A** |

- **J2 (2 A):** przy 33 kΩ najgorszy przypadek ciągły to 1,65 + 0,1 = 1,75 A (88 %). Trwa tylko wtedy, gdy dongle z listy dozwolonych siedzi tuż pod progiem — inne odbiorniki odcina polityka portu (brak enumeracji w 2 s, lista VID/PID). 002 §4.1 mówi „nie projektować portu na 1 A”. Próg 0,86 A maks. tej zasady nie łamie: to ogranicznik szczytów paczek, nie budżet ciągły.
- **Q6:** ~0,11–0,2 W przy 1,3–1,75 A. Pole miedzi przy J2 według 002 §6.1 wystarcza.
- **SGM41511 BATFET:** 6 A ciągle, bez uwag.
  - Przy wpiętej ładowarce szczyty dongla idą z buck-a U3 do limitu IINDPM, resztę dokłada ogniwo (supplement).
  - Przy słabym porcie 500 mA ładowanie spada do zera na czas paczek. To normalne zachowanie NVDC.
- **Pakiet LP503759:** prąd rozładowania i próg PCM nieznane [DO WERYFIKACJI w karcie Akyga]. Szczyty 1,3–1,75 A to ~1,1–1,5C. Dla PCM typowo z progiem 2–3 A to szczyt, nie stan ciągły.

### 2.7 +3V3 i brown-out przy progu Wi-Fi

Firmware tnie port przy medianie 3 próbek < 3350 mV, mierzonej na `/BAT_CELL` pod obciążeniem średnim (`wifi_gate.rs`). Szpilka dongla dokłada spadek na R_wew ogniwa i na drodze do `/SYS`. +3V3 ≈ `/SYS` − ~30 mV (`/VIN_LDO`: In2 0,5 mm × 151 mm ≈ 0,34 Ω przy ~0,1 A) − ~40 mV (dropout U4).

| Ogniwo (pomiar) | Średnio z ogniwa | Szczyt z ogniwa | R_wew | `/SYS` w szczycie | +3V3 |
|---|---|---|---|---|---|
| 3,35 V | 0,35 A | 0,9 A (AIC, RTL8811AU) | 0,2 Ω | 3,15 V | ~3,08 V |
| 3,35 V | 0,40 A | 1,36 A (dziś maks. progu) | 0,2 Ω | 3,02 V | **~2,95 V** |
| 3,35 V | 0,40 A | 1,36 A | 0,35 Ω (zimno) | 2,88 V | **~2,81 V** |
| 3,35 V | 0,40 A | 1,75 A (33 kΩ) | 0,2 Ω | 2,90 V | **~2,83 V** |
| **3,50 V** | 0,45 A | 1,39 A (TX20U 0,7 A z 5 V) | 0,2 Ω | 3,17 V | ~3,10 V |

[ANALIZA] Dla AIC8800 i RTL8811AU próg 3,35 V wystarcza. Dla RTL8852BU szczyty przy 3,35 V sprowadzają USB1_3V3 poniżej 3,0 V (LPC55S69 tab. 14). Przy < 2,8 V grozi zawieszenie PHY (przypis 10 do tab. 3). **Próg dla obrazu AX: 3,50 V cięcie / 3,65 V powrót.** Koszt: ~10–15 % pojemności, w której Wi-Fi z AX nie działa; LocoNet działa dalej.

### 2.8 Sygnały `USB_A_EN`, `USB_A_OC`, `/USB_A_5V` i firmware

- **Schemat** [SPRAWDZONE]:
  - EN wspólne dla U9 i U10, z R67 100 kΩ do GND;
  - FAULT → R66 47 kΩ → PIO1_30 jako USB1_OVERCURRENTN (main.rs ustawia funkcję 4);
  - `/USB_A_5V` bezpośrednio na U1.36.
- **Firmware, luka 1:** `dongle.rs` czyta `host.over_current()` (PORTSC.OCA) **tylko na początku pętli**, przed sesją. Pętle `watch` w `rtl_dongle.rs` i `ax_dongle.rs` sprawdzają jedynie `host.connected()` i `wanted()`. Jeśli dongle przeżyje zapad przy prądzie progu, port zostaje w trybie stałoprądowym bez reakcji. Właśnie tego dotyczy 004 §2.1.
- **Firmware, luka 2:** VBUS_valid nie jest czytany („assume the boost is up after 20 ms”), więc stan `BoostFailed` jest martwy.
- **Firmware, ok:**
  - `RESTART_OFF_MS` 200 ms ≥ 200 ms z 002 §7;
  - `FAULT_OFF_MS` 5 s;
  - 3 próby, potem `Disabled`.

## 3. Pobór dongli

Wszystkie trzy deklarują `bMaxPower` 500 mA. TX1U w trybie MSC (`a69c:5721`) deklaruje 100 mA, potem przelicza się na kartę. Liczby „3,3 V” są z kart modułów. Dongle z LDO 5 → 3,3 V bierze z 5 V praktycznie ten sam prąd. Dongle z przetwornicą bierze ~0,75–0,8× [SZACUNEK]. Typu zasilacza w TX1U, T2U i TX20U nie znalazłem [DO WERYFIKACJI], więc przeliczenie zakłada LDO (wariant gorszy).

**Pomiarów prądu udarowego przy wpięciu (5 V) nie znaleziono dla żadnego z trzech dongli.**

| Klasa | Stan | Wartość | Napięcie | Typ | Źródło |
|---|---|---|---|---|---|
| AIC8800 | bez asocjacji | 88 typ / 116 maks. mA | 3,3 V | [KARTA] modułu-zastępnika LB-LINK BL-M8800DU5-L (AIC8800DL) | https://www.lb-link.com/phoenix/admin/download?fileId=sLpAfbIoRVmt&dp=GvUApKfKKUAU |
| AIC8800 | TX TCP | 296 typ / 468 maks. mA | 3,3 V | [KARTA] j.w. | j.w. |
| AIC8800 | RX | 147 typ / 476 maks. mA | 3,3 V | [KARTA] j.w. | j.w. |
| AIC8800 | zasilanie modułu | 3,3 V @ 500 mA maks. | — | [KARTA] j.w. | j.w. |
| AIC8800 (TX1U) | 5 V: asocjacja / TX / szczyt | ~90–120 / ~300 / ~470–500 mA | 5 V | [SZACUNEK] z kart wyżej | — |
| RTL8811AU | TX ciężki | **270 mA** (miernik w linii, ±10 mA) | 5 V | [POMIAR] Alfa AWUS036ACS (RTL8811AU) | https://github.com/morrownr/USB-WiFi/blob/main/home/Performance_Comparison.md |
| RTL8811AU | IDD33 | 600 mA maks. (wartość znamionowa) | 3,3 V | [KARTA] RTL8811AU | karta Realtek RTL8811AU Rev 1.1 (kopia u dystrybutora): https://kaimte.com/upload/attach/20240109/bdbf538f827daf9184f9666a1801f632.pdf |
| RTL8811AU (T2U Nano) | 5 V: asocjacja / TX / szczyt | ~200 / 270–300 / ~400 mA | 5 V | [SZACUNEK] | — |
| RTL8852B | ładowanie sterownika | 151 typ / 740 maks. mA | 3,3 V | [KARTA] LB-LINK BL-M8852BS1 (RTL8852BS — ten sam rdzeń RF, interfejs SDIO) | https://offer-product.oss-cn-beijing.aliyuncs.com/product/offer/attachment/2215155105561/file/subPdf_461209_231162_20230214-092409908.pdf |
| RTL8852B | asocjacja | 153–171 typ / 740–860 maks. mA | 3,3 V | [KARTA] j.w. | j.w. |
| RTL8852B | 5 GHz przepływność | 396 typ / 930 maks. mA | 3,3 V | [KARTA] j.w. | j.w. |
| RTL8852B | **2,4 GHz 2SS MCS8** | **558 typ / 812 maks. mA** | 3,3 V | [KARTA] j.w. | j.w. |
| RTL8852B | **2,4 GHz 1 Mb/s TX 18 dBm** | **449 typ / 508 maks. mA** | 3,3 V | [KARTA] j.w. | j.w. |
| RTL8852B | RX | 175–200 mA | 3,3 V | [KARTA] j.w. | j.w. |
| RTL8852BU | moduł USB, zasilanie | 3,3 V @ 1200 mA maks.; 2SS HE80 MCS0 szczyt 1160 mA | 3,3 V | [KARTA] LB-LINK BL-M8852BU1 | 1200 mA: https://www.lb-link.com/M8852BU1-2T2R-802-11a-b-g-n-ac-ax-WiFi6-B5-2-Module-pd557226668.html; szczyt 1160 mA: fragment instrukcji (manuals.plus, strony nie udało się otworzyć) [DO WERYFIKACJI] |
| RTL8832BU | adapter z dużą anteną | 5 V / 800 mA, ~4 W | 5 V | [KARTA, deklaracja producenta] Alfa AWUS036AXER | https://www.wlan-shop24.de/alfa-network-awus036axer-wifi-usb-adapter-wifi-6-1800-mbps |
| RTL8852BU (TX20U Nano) | 5 V: asocjacja / przepływność / paczki 2SS / krótkie szczyty | 170–200 / 400–500 / **600–700** / **900–1200** mA | 5 V | [SZACUNEK] z kart wyżej | — |

Uwagi do tabeli:

- Kolumny „maks.” w kartach LB-LINK to najpewniej wartości szczytowe próbkowania, nie średnie. Traktuję je jako szczyty rzędu dziesiątek–setek µs, a „typ” w trybie nadawania jako poziom paczek milisekundowych [SZACUNEK].
- TX20U Nano to USB 2.0. Firmware i tak nie przełącza RTL8852BU na USB 3 (`etapy.md` WX1). Prąd PHY USB 3 nie wchodzi w rachunek.

**Profil pilota (firmware)** [SPRAWDZONE w kodzie i planach]:

| Dongle | Ruch | Pasmo | Oszczędzanie energii |
|---|---|---|---|
| AIC8800 | małe ramki co ~20 ms, PS wyłączone w jeździe (`MM_SET_PS_MODE` off) | 2,4 GHz | — |
| RTL8811AU | j.w. | STA 2,4 i 5 GHz (5 GHz do VHT80, D30) | LPS tylko przy wygaszonym ekranie (WR7) |
| RTL8852BU | j.w. | **tylko 2,4 GHz, 20 MHz** (WX2, WX8: „5 GHz poza planem AX”) | j.w. |

RTL8852BU ma dodatkowo:
- HT do MCS15 (2SS) i TX STBC (WX7), czyli **oba tory PA nadają**;
- przy starcie kalibracje TSSI (100 ramek testowych × 2 poziomy) i DPK, czyli ciągłe nadawanie na pełnej mocy przez dziesiątki ms.

Średni prąd w jeździe jest więc bliski „asocjacji”. Szczyty zależą od paczek: ramki zarządzania przy 1 Mb/s trwają ~1 ms, plus kalibracje. To właśnie paczki decydują o werdykcie, a nie średnia.

## 4. Werdykty

Kryterium:
- **OK**, gdy szacowana paczka milisekundowa ≤ ~0,8 × I_OS min, szpilki < 0,2 ms mieszczą się w C, a +3V3 przy progu baterii zostaje ≥ 3,0 V;
- **graniczny** — paczka 0,8–1,0 × I_OS min;
- **NIE OK** — paczka > I_OS min.

### 4.1 AIC8800DW (TX1U Nano) — **OK**

- TX ~300 mA wobec 550 mA: 1,8×.
- Szczyty z karty ~470–500 mA to 0,85–0,9 × I_OS min. Są krótkie (kolumna maks.), więc mieszczą się w C.
- +3V3 przy 3,35 V: ~3,08 V.
- Budżet 8 h (001 §5) to osobne pytanie, poza tym plikiem.

### 4.2 RTL8811AU (T2U Nano) — **OK**

- Pomiar 270 mA przy ciężkim TX [POMIAR], szczyt ~400 mA [SZACUNEK]: zapas ~1,4×.
- Najgorszy jest TX 5 GHz VHT80 — tego profilu pilot prawie nie używa (małe ramki).
- IDD33 600 mA z karty to wartość znamionowa czipu, nie obserwowany pobór.
- Zastrzeżenie: na pasie 0,8 mm z kopii roboczej gniazdo ma ~4,72 V przy 0,4 A (poniżej 4,75 V normy). Dongle zadziała, ale pas 4 mm jest warunkiem zgodności z normą.
- O9 zamknąć pomiarem z §6.3.

### 4.3 RTL8852BU / RTL8832BU (TX20U Nano) — **NIE OK przy dzisiejszym sprzęcie**

- Paczki 2SS na 2,4 GHz: 558 mA typ już na 3,3 V, czyli 600–700 mA z 5 V. Leżą **powyżej** I_OS min 550 mA i często powyżej maks. 667 mA. Klucz tnie prąd, napięcie siada (§2.5), a dongle może zgubić enumerację albo przerwać nadawanie w połowie ramki.
- Kalibracja TSSI/DPK przy starcie trwa dłużej niż 3 ms, więc może dać FAULT. Polityka portu robi wtedy 3 próby i zgłasza „Przeciążenie portu USB”.
- Przy progu baterii 3,35 V szczyty dają +3V3 < 3,0 V (§2.7).

**Tylko firmware (1SS, jeden tor TX, bez STBC, 2,4 GHz / 20 MHz):** paczka ≈ jeden PA. Karta: 449 typ / 508 maks. mA przy 18 dBm (1 Mb/s, jeden tor) → ~450–510 mA z 5 V. To 0,82–0,93 × I_OS min — **graniczny**. Z ograniczeniem mocy TX o 2–3 dB (§6.2) do ~0,75× — wtedy OK, ale kosztem zasięgu, czyli priorytetu 2 z 000.

**Sprzęt z §6.1 (33 kΩ, dławik 4 × 4, 220 µF) i 1SS w firmware:**
- paczki ~0,45–0,51 A wobec 723 mA min.: **0,62–0,71× → OK**;
- z 2SS paczki 600–700 mA to 0,83–0,97× → **graniczny**;
- szczyty 0,9–1,2 A < 0,2 ms przejmuje 220 µF (~0,1–0,4 V zapadu);
- próg baterii 3,50 / 3,65 V dla obrazu AX — warunek.

**Wniosek: 2SS na RTL8852BU nie mieści się w porcie bateryjnym 1S** bez progu ≥ 1 A. Taki próg znaczy ~2 A z ogniwa: J2 na granicy, pakiet 1,8C, dławik i Q6 bez zapasu. Nie zalecam. 2T2R w TX20U zostaje dla odbioru (2R, MRC); nadawanie 1SS.

## 5. Mechanika

Wymiary dongli (strony producentów, wg researchu [DO WERYFIKACJI pomiarem suwmiarką]):

| Dongle | Długość × szerokość × wysokość | Wystaje poza czoło gniazda* |
|---|---|---|
| TX1U Nano | 17,5 × 15,8 × 7,1 mm | ~5–6 mm |
| T2U Nano V2 | ~18,6–19,2 × 15,7 × 7,4 mm | ~6–7 mm |
| **TX20U Nano** | **26,8 × 15,7 × 7,5 mm** | **~14–15 mm** |

\* [SZACUNEK] Długość minus ~12 mm metalowej części wtyku. Zmierzyć odległość od czoła wtyku do kołnierza korpusu.

**Położenie J11 — rozbieżność.** W zatwierdzonym `longfred-v1b.kicad_pcb` (HEAD) J11 stoi w (156,4; 41,8) z obrotem 90°: czoło w +X, prawa krótka krawędź, jak w 002 §4.0. W **kopii roboczej z 2026-12-03** J11 jest w (157,825; 49,795) z obrotem 0°. Rząd pinów leży na y ≈ 48,1, czoło na y ≈ 61,1, czyli **na dolnym długim boku**, ~1,8 mm poza krawędzią płytki (y 59,3) i ~0,7 mm przed zewnętrzną powierzchnią obudowy v1a (y 61,8). J1 też przesunięto na dolny bok. [DO WERYFIKACJI: czy to zamierzona zmiana. 002 §4.0 odrzucał długi bok: „dongle wystaje w bok, pod palce”.]

Skutki dla obu wariantów:

- **Czoło cofnięte za zewnętrzną ścianę** (kopia robocza: ~0,7 mm) — korpus dongla (15,7–15,8 × 7,1–7,5 mm) wchodzi w otwór, zanim wtyk dojdzie do końca. Otwór 14 × 7,5 mm z 002 §4.0 jest **za mały na każdy z trzech dongli**. Albo otwór ≥ 16,6 × 8,3 mm (korpus + 0,4 mm luzu), albo czoło gniazda równo ze ścianą albo ≥ 0,3 mm na zewnątrz.
- **TX20U Nano wystaje ~15 mm.** Na prawym końcu (wariant 002) to dźwignia przy upadku: zaczepy THT J11 z przelotkami GND (002 §4.0) i oparcie korpusu gniazda o ścianę obudowy. Na długim boku dongle jest pod palcami i w dłoni, co szkodzi antenie (priorytet 2) i ergonomii.
- Strefa bez miedzi przy donglu (002 §4.0, §5.5) przy TX20U wydłuża się o ~9 mm poza obudowę. Na płytkę to nie wpływa, bo dongle i tak wystaje poza obrys.
- `build_case.py` (`mechanical/longfred-v1a/`) nie ma jeszcze wycięcia USB-A. Do wymiaru otworu podać korpus dongla, nie gniazda.

Do zmierzenia (dongle w ręku):
1. Długość od czoła metalowego wtyku do kołnierza korpusu i całkowita długość każdego dongla.
2. Wymiar korpusu tuż za wtykiem (szerokość, wysokość, położenie względem osi wtyku — czy korpus jest symetryczny wobec wtyku w pionie).
3. Na modelu 3D: pozycja czoła J11 wobec zewnętrznej ściany po decyzji o krawędzi.

## 6. Rekomendacje (kolejność = priorytet)

### 6.1 Sprzęt — przed zamówieniem płytki

| # | Zmiana | Część (LCSC, stan 2026-12-03) | Uzasadnienie | Stan 2026-12-03 |
|---|---|---|---|---|
| 1 | **R65 43,2 kΩ → 33,0 kΩ** (I_OS 723 / 786 / 859 mA) | UNI-ROYAL 0402WGF3302TCE, **C25779 (Basic)**, 1,84 mln szt. Ostrożniej: 36,5 kΩ C25887 (653 / 713 / 781 mA) | Paczki RTL8852BU 1SS i szczyty AIC/RTL8811AU z zapasem ≥ 1,4×. Tylko wartość — footprint bez zmian. AIC-only zyskuje zapas, nic nie traci | **w schemacie** (R65 33k, C25779) |
| 2 | **L6 → 1 µH, 4 × 4 mm, Isat ≥ 4,5 A** (warunek #1) | **XR XRNR4020-1uH/M, C53133270** (Isat 5,8 A, DCR 35 mΩ, 5881 szt.); **Sunlord SWPA4030S1R0NT, C42193** (Isat 5,7 A, 18 mΩ, 4 × 4 × 3 mm, 677 szt.); DMBJ PNLS4018-1R0M, C2997600 (4,5 A, 25 mΩ, 4 × 4 × 1,8 mm, 3036 szt.) | Szczyt dławika przy 0,86 A i 3,0 V: 2,84 A wobec 3,1 A WPN252010 (§2.2). Przy okazji +2–3 % sprawności, a C97029 ma tylko ~907 szt. na dwie pozycje. **Footprint 4 × 4 mm** — miejsce przy U9 (x 58–70) do sprawdzenia w pcbnew | **w schemacie**: SWPA4030S1R0NT C42193 (Isat 5,7 A, Irms 4,15 A, 18 mΩ), `Inductor_SMD:L_Sunlord_SWPA4030S`; **PCB: nowy footprint** |
| 3 | **C70 100 µF → 220 µF / 10 V polimer** | AISHI SVZ1AM221E06E00RAXXX, **C2939793** (D6,3 × 6 mm, 30 mΩ, 8423 szt.); jieerrui MA10V220M6X8, C46550458 (D6,3 × 7,7 mm, 28 mΩ, 66 755 szt.). Footprint 7343 zostaje tylko przy C2997491 (Ymin 220 µF 7343, 500 szt., 1,77 USD) | Zapad przy wpięciu dongla ~0,2 V zamiast ~0,38 V, szpilki TX do ~0,2 ms. Start 1,7–2,2 ms < 3 ms deglitch (§2.5). **Bez dokładania kolejnego dużego C** | **w schemacie**: C2939793 (10 V, ESR 30 mΩ), `Capacitor_SMD:CP_Elec_6.3x5.9`; **PCB: nowy footprint** |
| 4 | **Pas 5 V na In2: 4 mm, ≥ 3 przelotki na każdym końcu** — już w 005/007, ale w kopii roboczej jest 0,8 mm i 2 przelotki | — | Gniazdo ≥ 4,73 V przy 0,67 A zamiast 4,64 V (§2.4) | **czeka na PCB**; klasa `5V_BUS` 4,0 mm na `/usb-a/USB_5V_SW` już w `.kicad_pro` |
| 5 | **C_FF 220 pF C0G 0402 równolegle do R62**, footprint, montaż po próbie skoku obciążenia | 220 pF 0402 C0G: FH 0402CG221J500NT, **C39122** (Extended; w 0402 C0G nie ma Basic — Basic C1530 to X7R) | Karta TPS61023 §8.2.2.4 przy C_out > 40 µF | **w schemacie jako C78**, `C_0402_1005Metric`; flagi DNP ustawić w eeschema (002 §6.3); montaż po próbie §6.3 pkt 5 |
| 6 | Opcjonalnie: R64 0 Ω → bocznik 20–50 mΩ + wzmacniacz na wolne ADC (004 §2.1 pkt 3) | — | Twarda liczba prądu do polityki portu i do budżetu. Nie blokuje zamówienia | otwarte |
| 7 | Mechanika: decyzja o krawędzi J11 (§5), otwór pod korpus dongla, nie pod gniazdo | — | TX20U 26,8 mm | otwarte |

Po #1–#3 w 002 §4.1 poprawić:
- tabelę „Budżet prądowy — złącze ogniwa” (ostatni wiersz: 0,86 A → ~1,65–1,75 A z ogniwa, J2 ≤ 88 %);
- wiersz dławika (Isat ≥ 4,5 A);
- C70;
- zdanie o porcie „na 0,6 A”.

W 000 §5 poprawić opis „próg ~0,6 A”.

Nie zalecam:
- **progu ≥ 1 A** pod 2SS — ~2 A z ogniwa: J2, pakiet i Q6 bez zapasu;
- **drugiego boosta albo układu o wyższym limicie** — TPS61023 ma zapas (§2.1);
- **dużej pojemności na `/SYS`** — R_wew ogniwa × 220 µF ≈ 44 µs, wobec paczek milisekundowych nic nie daje.

### 6.2 Firmware

Firmware **nie zastąpi** podniesienia progu klucza dla RTL8852BU. Bez #1 i #2 z 6.1 może najwyżej zrobić z wariantu AX dongle „graniczny”.

| # | Zmiana | Gdzie | Efekt |
|---|---|---|---|
| F1 | **Kontrola OC w trakcie sesji**: w pętlach `watch` (`rtl_dongle.rs`, `ax_dongle.rs`, sesja AIC) warunek `!host.over_current()`. Po OCA koniec sesji → `fsm.on_over_current` | `firmware-lpc55/src/board/*_dongle.rs`, `dongle.rs` | Zamyka lukę z §2.8 (004 §2.1) |
| F2 | **Czytanie VBUS_valid** (PORTSC / PHY) zamiast stałego 20 ms; w sesji spadek VBUS_valid = przeciążenie albo zapad → restart | `dongle.rs`, `usb1_host.rs` | `BoostFailed` żyje; wykrycie zapadu przy paczkach |
| F3 | **RTL8852BU: 1SS TX** — maska RA tylko MCS0–7, bez TX STBC, jeden tor TX (`antenna_tx` = B, jak dla modułów 1T — dziś „nieobsłużone”, `etapy.md` WX2); RX 2R zostaje | `crates/rtl8852b` (`role::ra_of`, `ht_caps`, `cfg_txrx_path`) | Paczka ≈ 1 PA: ~450–510 mA zamiast 600–700 mA |
| F4 | **Próg baterii zależny od czipu**: `CUT_MV` / `RESUME_MV` w `WifiBatteryGate` z deskryptora dongla. AX: **3500 / 3650 mV**; RTL8811AU: 3400 / 3550 mV; AIC: 3350 / 3500 mV (bez zmian) | `crates/app/src/power/wifi_gate.rs` | Brak brown-outu +3V3 przy szczytach (§2.7) |
| F5 | **Pasmo i szerokość RTL8852BU**: zostaje 2,4 GHz / 20 MHz (stan WX8). Przy dodawaniu 5 GHz ponowić ten rachunek (karta: 396 typ / 930 maks. mA przy 5 GHz) | plan WX | — |
| F6 | **Opcjonalny sufit mocy TX** (np. −2…−3 dB wobec limitu ETSI) tylko dla AX i tylko, jeśli pomiar z §6.3 pokaże FAULT przy 1SS | `rtl8852b::txpwr` (`set_txpwr_ref`) | Ostatnia deska. Kłóci się z priorytetem 2 (000 §2), więc nie domyślnie |
| F7 | **Kolejność startu**: najpierw ładowanie firmware i tablic (mały prąd), RFK (TSSI/DPK — nadawanie ciągłe) na końcu, po ustaleniu napięcia; między krokami RFK sprawdzać OCA | `rtl8852b::chip`, `ax_dongle.rs` | Kalibracja nie zbiega się ze startem portu ani z innym obciążeniem |
| F8 | **LPS** zostaje jak dziś (tylko przy wygaszonym ekranie). Obniża średnią, nie szczyt — nie jest środkiem na próg klucza | — | — |
| F9 | Komunikat przy `OverCurrent` dla AX: „Moduł Wi-Fi pobiera za dużo prądu — użyj TX1U albo T2U” | i18n | Użytkownik wie, co zrobić |

### 6.3 Pomiary na pierwszej płytce

Narzędzia:
- amperomierz albo oscyloskop z sondą prądową w miejscu R64 (wylutowane 0 Ω);
- drugi kanał: VBUS na J11 i `/SYS`;
- trzeci: +3V3 / USB1_3V3;
- zasilacz laboratoryjny zamiast ogniwa z rezystorem 0,2–0,35 Ω w szeregu (model R_wew).

1. **Każdy dongle (TX1U, T2U, TX20U), 5 V na gnieździe przez bocznik 0,1 Ω** — prąd od wpięcia przez enumerację, ładowanie firmware i kalibrację do asocjacji:
   - inrush przy wpięciu do zasilonego portu (zapad VBUS, czy FAULT);
   - szczyty i czas trwania paczek;
   - średnia w jeździe (ping co 20 ms);
   - to samo na PC z miernikiem USB (O9, O11).
2. **TX ciągły na maks. mocy ETSI**: AIC 2,4 GHz; RTL8811AU 2,4 i 5 GHz VHT80; RTL8852BU 1SS i 2SS. Czy U10 wchodzi w ograniczenie (zapad VBUS, FAULT, czas do FAULT)?
3. **Próg klucza na płytce**: obciążenie elektroniczne na J11, rampa 0,4 → 1,0 A; I_OS i czas FAULT.
4. **Szpilka dławika** (sonda prądowa na L6) przy maks. I_OUT i V_IN 3,0 V — kontrola nasycenia. Szczególnie po zmianie progu.
5. **Skok obciążenia 0,1 → 0,6 A** na J11: odpowiedź boosta (dzwonienie, czas), z C_FF i bez.
6. **Brown-out**: zasilacz 3,35 / 3,50 V + R 0,2–0,35 Ω, dongle AX w paczkach. Minimum USB1_3V3 i `/SYS`, zawieszenie PHY, BOD.
7. **Napięcie na J11** przy 0,3 / 0,5 / 0,7 A — spadek na pasie In2 (§2.4).
8. **Temperatura** U9, L6, U10, Q6 przy 30 min TX ciągłego (kamera termowizyjna); RT3 nie może widzieć boosta (003 §2.3).
9. `lsusb -v` każdego dongla: `bMaxPower`, tryb MSC, endpointy (rtl8821a.md §6, rtl8852b.md §7).

## 7. Otwarte / [DO WERYFIKACJI]

- [ ] **Krawędź J11**: kopia robocza (dolny długi bok) czy 002 §4.0 (prawy koniec)? Od tego zależą otwór, ergonomia i antena (§5).
- [ ] Dane kart LB-LINK (BL-M8800DU5-L, BL-M8852BS1, BL-M8852BU1), Alfa AWUS036AXER i stron TP-Link — **uzupełnić URL** i zapisać karty do `context/datasheets/` (research podał liczby bez linków, poza pomiarem morrownr).
- [ ] Czy TX1U, T2U i TX20U mają w środku LDO czy przetwornicę 5 → 3,3 V (zmienia przeliczenie z §3 o ~20–25 %).
- [ ] Prąd udarowy przy wpięciu — brak danych publicznych (§6.3 pkt 1).
- [ ] Rozładowanie ciągłe i próg PCM pakietu Akyga LP503759 (§2.6).
- [ ] R_on BATFET SGM41511 z pełnej karty (do rachunku §2.7).
- [ ] Miejsce na dławik 4 × 4 mm i kondensator D6,3 przy U9 / J11 w pcbnew; wysokość ≤ ~14 mm pod F.Cu.
- [x] Numer LCSC 220 pF C0G 0402 (C_FF): C39122 (2026-12-03).
- [x] Decyzje §6.1 przenieść do 002 §4.1 i §6.2, 005 (dławik, klasa 5V_BUS bez zmian), 000 §5 (próg klucza) — 2026-12-03.
- [ ] C78: flagi DNP / wykluczenie z BOM i plików pozycji w eeschema (002 §6.3).
- [ ] PCB: footprinty L6 (4 × 4 mm), C70 (D6,3), nowy C78; pas 5 V 4 mm z ≥ 3 przelotkami (#4).
- [ ] Decyzje §6.2 (F1–F4) przenieść do `software.md` §6.6, §9.1, §9.7 i zamknąć O9, O11 po pomiarach §6.3.
