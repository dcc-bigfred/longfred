# Układ ładowania — decyzja architektoniczna

**Status: decyzja, nie propozycja.** Zastępuje wcześniejszą wersję tego dokumentu, która
rozważała warianty wokół TP4065. Wdrożenie: od razu w `longfred-v1a`.

Powiązane: [review.md](review.md) §4, §7, §9, §16, §18 · [001-requirements.md](001-requirements.md)
· [002-sbom.md](002-sbom.md) · [005-pcb-to-production.md](005-pcb-to-production.md)

## Decyzje

| # | Decyzja | Uzasadnienie w skrócie |
|---|---------|------------------------|
| D1 | **U3 = SGM41511** (buck 3 A, I²C, NVDC power path, pin TS/JEITA) zamiast TP4065 | jedyny sposób na „szybciej **i** chłodniej"; topologia liniowa tego nie umie z definicji |
| D2 | **Napięcie końcowe 4,112 V** zamiast 4,208 V | ~2× dłuższe życie cykliczne kosztem ~8 % pojemności; mniej ciepła na końcu cyklu |
| D3 | **Prąd ładowania sterowany programowo: 0,5C / 0,9C** | jedna płytka obsługuje wszystkie warianty pojemnościowe pakietu; wybór trybu dla użytkownika |
| D4 | **NTC ogniwa podłączony do TS**, okno ładowania 0–45 °C | trzeci przewód pakietu to termistor; wymóg IEC 62368-1 Annex M |
| D5 | **Usunięte: D3, Q1, R30, R31** (load-share na PMOS) | zastąpione wewnętrznym BATFET-em / NVDC; znika ustalenie §16 |
| D6 | **PSEL podciągnięty do REGN** (domyślnie 500 mA) | sprzętowy bezpiecznik: nawet przy martwym firmwarze i otwartej kołysce pobór z USB jest zgodny z USB 2.0. **Nie do +3V3 i nie do GND** — [review.md](review.md) §21 |
| D7 | **ICHG ≤ 960 mA, IINDPM ≤ 1,5 A** | PicoBlade 1 A / styk; L4 i FB1 wymiarowane pod 1,5 A. 0,9C w menu jest obcięte złączem. [review.md](review.md) §22 |
| D8 | **LED STAT z anodą na REGN** | jedyny rail dostępny przy otwartej kołysce. [review.md](review.md) §19 |

## Dlaczego nie da się tego zrobić na ładowarce liniowej

W ładowarce liniowej całe ciepło to `P = (V_IN − V_BAT) × I_CHG` — **grzanie jest wprost
proporcjonalne do prądu ładowania**. „Szybciej" i „chłodniej" są w bezpośredniej sprzeczności
i żaden layout tego nie obejdzie. AoE opisuje dokładnie ten mechanizm przy 78L05: układ
liniowy pilnuje `I×(V_in − V_out)` i sam się dławi, „co może nastąpić nawet gdy prąd
pozostaje poniżej wartości granicznej" (`07-voltage-regulators.md:277-281`).

Dla TP4065 (V_IN ≈ 4,85 V po FB1, θJA SOT-23-5 z dobrą miedzią ≈ 90 °C/W, Ta = 40 °C):

| I_CHG | V_BAT | P_diss | Tj | wynik |
|---|---|---|---|---|
| 500 mA | 3,0 V | 0,93 W | ~123 °C | termoregulacja (~115 °C) dławi prąd do 200–300 mA |
| 500 mA | 3,7 V | 0,58 W | ~92 °C | ledwo przechodzi |
| 1080 mA (0,9C) | 3,0 V | 2,00 W | ~220 °C | fizycznie nieosiągalne |

Deklarowane 500 mA nigdy nie było realnymi 500 mA.

> **Korekta poprzedniej wersji tego dokumentu.** Sekcja §C.9 opisywała BQ24040 jako „1,5 A buck".
> To nieprawda — cała rodzina bq2404x to ładowarki **liniowe**. Miałyby NTC i JEITA, ale przy
> 1,5 A grzałyby się mocniej niż TP4065, więc nie rozwiązywały problemu, dla którego były
> proponowane.

## Nowa architektura ścieżki mocy

```
J1 USB-C VBUS ─ FB1 ─ /VBUS_FILT ─┬─ U3.24 VBUS ─ U3.1 VAC   (VAC musi być zwarte z VBUS)
                                  └─ C_VBUS 1µF
                                     U3.23 PMID ─ C_PMID 22µF
                                     U3.19/20 SW ─ L4 1µH ─┬─ U3.15/16 SYS ─ C_SYS 22µF
                                     U3.21 BTST ─ 47nF ─ SW │
                                     U3.22 REGN ─ C_REGN 4,7µF/10V
                                                             │
J2.1 LiPo+ ── /BAT_CELL ── U3.13/14 BAT ── C_BAT 10µF        │
J2.3 LiPo T ── /BAT_NTC ── U3.11 TS (RT1 do REGN, RT2 do GND)│
J2.2 LiPo− ── GND                                            │
                                                             │
                              /SYS ──────────────────────────┘
                                 └─ J3 kołyska ─ /VIN_LDO ─ U4.4 IN (NCV8177) ─ +3V3

Dzielnik VBAT (R7/R8) siedzi na `/BAT_CELL`, nie na `/SYS`. LED STAT: anoda na REGN.
PSEL: 100 kΩ do REGN.
J12 (goldpin 1×3, DNP) wisi równolegle na `/BAT_CELL`, GND i `/BAT_NTC`. To nie jest drugie ogniwo.
```

**Kluczowa zmiana topologiczna:** ogniwo i USB nie są już OR-owane dyskretnie. Wewnętrzny
BATFET (Q4) łączy BAT z SYS, a konwerter buck zasila SYS z VBUS. To jest architektura **NVDC**
(Narrow Voltage DC): SYS trzyma się na `max(V_BAT, VSYS_MIN)`, ogniwo ładuje się „obok",
a przy przeciążeniu portu ogniwo **dopycha** brakującą moc do SYS (supplement mode).

**Kołyska J3 przenosi się na gałąź `/SYS → /VIN_LDO`.** Niesie tylko prąd systemu (≤ 350 mA),
a ładowanie siedzi bezpośrednio na BAT — czyli poprawka z [review.md](review.md) §1
(ładowanie działa przy wyłączonym pilocie) wychodzi tu sama z siebie, bez żadnego zabiegu.

Pobór spoczynkowy z ogniwa przy otwartej kołysce: **20 µA typ / 40 µA max** (`IBQ_HIZ_BON`,
brak VBUS, BATFET on). Na pakiecie 1200 mAh to ~14 mAh/miesiąc, czyli ~1,2 %/miesiąc.
Akceptowalne. Ship mode (BATFET_DIS, 10 µA typ) wymagałby impulsu na nQON do wybudzenia,
co przy kołysce monostabilnej nie jest trywialne — zostawione jako opcja na v2.

## U3 — SGM41511, parametry istotne dla projektu

MPN `SGM41511YTQF24G/TR`, **TQFN-4×4-24L**, LCSC [C699848](https://www.lcsc.com/product-detail/C699848.html).

| Parametr | Wartość | Znaczenie dla nas |
|---|---|---|
| Adres I²C | **0x6B** | wolny — MCP23017 zajmuje 0x20/0x21, OLED 0x3C/0x3D |
| f_SW | 1,5 MHz | mały dławik, ale węzeł SW to źródło EMI obok radia — patrz sekcja EMC |
| θJA (TQFN-4×4-24L) | **37 °C/W** | 2,4× lepiej niż SOT-23-5, 6× lepiej niż NCV8177 (223 °C/W) |
| Tj(max) | 150 °C | |
| V_BUS zakres pracy | 3,9–13,5 V | |
| V_BUS abs. max | 20 V (28 V przez 10 s) | bardzo dobra odporność na przepięcia na USB-C |
| ESD | HBM 4 kV, CDM 1 kV | |
| Termoregulacja | 80 °C lub 120 °C (wybieralna) | ustawiamy **80 °C** — patrz „temperatura dotykowa" |
| I_CHG | 60·n mA, n ≤ 50 → 0–3000 mA | krok 60 mA, wystarczający dla wszystkich wariantów pakietu |
| V_REG | 3856 + 32n mV, 3,856–4,624 V | **4,112 V = kod 01000** |
| IINDPM | 100 mA–3,2 A, krok 100 mA | z detekcji CC, **sufit 1,5 A** (D7) |
| VINDPM | 3,9–5,4 V, domyślnie 4,5 V | + opcjonalny tracking V_BAT + 200/250/300 mV |
| VSYS_MIN | 2,6–3,7 V, domyślnie 3,5 V | ustawiamy **3,6 V (110)** — headroom dla LDO |

Elementy zewnętrzne wg datasheetu (Figure 1 / Detailed Design Procedure): L = **1 µH**,
C_PMID = **10 µF** (bierzemy **22 µF** jako zapas na DC bias), C_SYS = 22 µF (pętla
kompensacji jest zoptymalizowana pod > 22 µF ceramiki),
C_BAT = 10 µF, C_REGN = 4,7 µF/10 V, C_BTST = 47 nF, C_VBUS = 1 µF **w 0603** (1 µF/25 V
X7R w 0402 praktycznie nie istnieje). Wszystko X7R/X5R. L4: **ekranowany, I_sat ≥ 3 A**.

> **Uwaga o pojemności efektywnej.** To są wartości **efektywne pod napięciem pracy**, nie
> nominalne z katalogu. Przy 22 µF/0805/X5R/6,3 V spadek od DC bias przy 4 V to typowo 30–50 %,
> więc dobrać z zapasem albo wziąć 10 V. To ta sama pułapka co w [review.md](review.md) §15.

## Konfiguracja rejestrów — kontrakt firmware'u

To jest normatywna część tego dokumentu. Firmware **musi** ustawić poniższe po każdym
wykryciu źródła (przerwanie nINT → `PG_STAT`), **zaczynając od `WD_RST = 1`**
(wejście w host mode — [review.md](review.md) §20).

| Rejestr | Pole | Wartość | Dlaczego |
|---|---|---|---|
| REG01 | WD_RST | **1** (pierwszy zapis) | default → host mode; bez tego reszta może nie wejść |
| REG00 | IINDPM[4:0] | z detekcji CC, **sufit 1500 mA** (500 / 1500; nigdy 3000) | zgodność z USB-C i z L4/FB1 ([review.md](review.md) §21–§22) |
| REG01 | SYS_MIN[2:0] | **110 = 3,6 V** | gwarantuje headroom dropoutu NCV8177 przy USB |
| REG01 | OTG_CONFIG | **0** | tryb boost nieużywany, nie wolno go włączyć |
| REG01 | CHG_CONFIG | 1 | ładowanie włączone |
| REG02 | ICHG[5:0] | `min(round(C_mAh × k / 60), 16)` — k = 0,5 lub 0,9 | n = 16 → **960 mA**, limit PicoBlade ([review.md](review.md) §22) |
| REG03 | IPRECHG[3:0] | ≈ C/10 | dla 1200 mAh: 120 mA = kod 0001 |
| REG03 | ITERM[3:0] | ≈ C/10 | dla 1200 mAh: 120 mA = kod 0001 |
| REG04 | VREG[4:0] | **01000 = 4,112 V** | decyzja D2 |
| REG04 | VRECHG | **1 = 200 mV poniżej VREG** | mniej cykli doładowania, gdy pilot leży na ładowarce |
| REG05 | WATCHDOG[1:0] | **00 = wyłączony** | patrz ostrzeżenie poniżej |
| REG05 | TREG | **0 = 80 °C** | default jest 120 °C; 80 °C ze względu na obudowę w dłoni |
| REG06 | VINDPM[3:0] | 4,5 V (domyślne) | + tracking V_BAT jeśli potrzebny |
| REG07 | JEITA_VSET | 0 (4,1 V w strefie ciepłej) | bez znaczenia, bo VREG i tak = 4,112 V |
| REG07 | JEITA_ISET | 0 (50 % I_CHG w strefie zimnej) | zgodne z JEITA |
| REG07 | BATFET_DIS | **0** (nie ustawiać 1) | OCP i tak potrafi wejść w ship mode; host nie może tego robić sam ([review.md](review.md) §31) |

> ### ⚠ Watchdog I²C jest kwestią bezpieczeństwa, nie wygody
>
> Pola **VREG, ICHG, ITERM, IPRECHG, VRECHG mają w datasheecie „RESET BY: REG_RST or Watchdog"**.
> Jeśli watchdog wygaśnie, układ wraca do trybu domyślnego i przyjmuje **ICHG = 2040 mA
> i VREG = 4,208 V**. Dla pakietu 1200 mAh 2040 mA to **1,7C — powyżej dopuszczalnego 1C**.
>
> Dwa zabezpieczenia, oba obowiązkowe:
> 1. **Najpierw `WD_RST = 1`** (wejście w host mode), potem konfiguracja, potem
>    **`WATCHDOG[1:0] = 00`**. Sama zmiana watchdoga bez `WD_RST` może nie wystarczyć
>    ([review.md](review.md) §20). Zawieszenie hosta zostawia wtedy ostatnie *bezpieczne*
>    ustawienia, zamiast wracać do 2040 mA / 4,208 V.
> 2. **PSEL do REGN** (decyzja D6). W trybie domyślnym PSEL steruje IINDPM
>    bezpośrednio i w czasie rzeczywistym, więc pobór z USB jest twardo ograniczony do 500 mA →
>    realny prąd ładowania ~470 mA ≈ 0,39C. **Sprzętowy limit niezależny od martwego firmware'u
>    — nie od błędnego.** Po `WD_RST` host sam ustawia IINDPM (sufit 1,5 A, D7).
>
> Tego nie da się wykryć ani w ERC, ani w DRC — to kontrakt czysto programowy, dokładnie jak
> kontrakt rejestrów MCP23017 z [review.md](review.md) §12.
>
> **Ograniczenie architektury.** Przy otwartej kołysce MCU nie ma zasilania, więc U3 zostaje
> w trybie domyślnym (VREG 4,208 V, TREG 120 °C) aż do pierwszego zapisu I²C. Rejestry
> przeżywają późniejsze otwarcie kołyski, póki ogniwo jest podpięte. **Pierwsze ładowanie
> po montażu albo wymianie pakietu — przy włączonej kołysce.** POR wraca do defaults po
> odłączeniu ogniwa, PCM albo wygaśnięciu watchdoga.

## D3 — programowy wybór 0,5C / 0,9C

`I_CHG = 60 · n [mA]`, więc dla pojemności `C_mAh`:

```
n = clamp(round(C_mAh × k / 60), 1, 16)      k ∈ {0.5, 0.9}
```

Sufit **n = 16 (960 mA)** to rating styku Molex PicoBlade (1,0 A), nie chemia ogniwa
(decyzja D7, [review.md](review.md) §22).

| Pakiet | 0,5C → kod | 0,9C → kod | uwaga |
|---|---|---|---|
| 600 mAh | 300 mA (n=5) | 540 mA (n=9) | |
| 1000 mAh | 480 mA (n=8) | 900 mA (n=15) | |
| **1200 mAh** | **600 mA (n=10)** | **960 mA (n=16)** | 0,9C chemicznie 1080 mA, obcięte złączem |
| 2000 mAh | 960 mA (n=16) | 960 mA (n=16) | oba tryby w suficie złącza |
| 3000 mAh | 960 mA (n=16) | 960 mA (n=16) | j.w. |

**Ustawienie 0,9C jest prośbą, nie gwarancją** — i to jest zaleta, nie wada. Rzeczywisty prąd
to zawsze `min(ICHG, na co pozwala DPM)`. Na porcie 500 mA żądanie 0,9C zostanie po cichu
zdławione przez IINDPM do ~470 mA, bez żadnego błędu i bez przeciążania portu. Firmware może
pokazać stan rzeczywisty, czytając bity `IINDPM_STAT` / `VINDPM_STAT` z REG08.

**Ekspozycja w firmwarze.** Pojemność pakietu jako konfiguracja (`LONGFRED_PACK_MAH`,
analogicznie do istniejącego `LONGFRED_BATTERY_FACTOR` w `build.rs`), a wybór 0,5C / 0,9C
jako pozycja w menu zapisywana w NVS, domyślnie **0,5C**. Zmiana ICHG w locie jest dozwolona —
nie trzeba przerywać cyklu.

> **`LONGFRED_PACK_MAH` jest parametrem bezpieczeństwa.** Zawyżenie go powoduje ładowanie
> powyżej 1C. Musi trafić do checklisty bring-upu razem z kalibracją `LONGFRED_BATTERY_FACTOR`.

## D2 — dlaczego 4,112 V i co z tego wynika

Siatka rejestru to 3,856 V + 32 mV·n, więc 4,10 V nie jest osiągalne dokładnie. Sąsiedzi to
4,080 V (n=7) i **4,112 V (n=8)**. Wybieramy 4,112 V — 12 mV od celu, po bezpieczniejszej
stronie względem utraty pojemności.

Co to daje i co kosztuje:

- **Życie cykliczne rośnie z grubsza dwukrotnie.** W okolicy 4,0–4,2 V obniżenie napięcia
  końcowego o ~100 mV mniej więcej podwaja liczbę cykli do 80 % SoH.
- **Pojemność użyteczna spada o ~8 %** → z 1200 mAh zostaje ~1100 mAh.
- **Krótszy ogon CV**, czyli paradoksalnie **krótszy całkowity czas ładowania** do „pełna"
  niż przy 4,208 V, przy mniejszym wydzielaniu ciepła na końcu cyklu.
- **Efekt uboczny na JEITA:** w strefie ciepłej (T3–T4) układ obniża napięcie do 4,1 V.
  Skoro VREG i tak wynosi 4,112 V, ta redukcja staje się praktycznie bezczynna i nie trzeba
  się przejmować dokładnym położeniem progu T3. Upraszcza to dobór dzielnika TS.

### Konsekwencja dla firmware'u: mapa napięcie → procent

Obecna mapa `(V − 3,2) / 1,0` zakłada 4,2 V = 100 %. Po zmianie **pełne ogniwo raportowałoby
91 % i użytkownik nigdy nie zobaczyłby 100 %.** Mapa musi się zmienić razem z VREG.

Łącząc to z [review.md](review.md) §7 (dolny próg podyktowany dropoutem LDO, nie chemią ogniwa):

```
percent = (V − 3,35) / (4,11 − 3,35) = (V − 3,35) / 0,76
```

Przy tej mapie 0 % **jest** progiem bezpiecznym dla LDO, więc `USE_BATTERY_SLEEP_AT_PERCENT`
wraca do małej wartości (3–5 %, czyli 3,37–3,39 V) zamiast 15 % z §7. Napięcie graniczne się
nie zmienia — zmienia się tylko jego wyrażenie w procentach.

Mapa liniowa pozostaje przybliżeniem krzywej rozładowania LiPo; istotne są końce zakresu.
Napięcie cut-off ogniwa (2,75 V) leży daleko poniżej i pozostaje domeną PCM pakietu.

## D4 — NTC i okno 0–45 °C

Specyfikacja ogniwa podaje **temperaturę ładowania 0–45 °C**. TS trzeba zaprojektować pod to
okno, a nie pod domyślne 0–60 °C z datasheetu.

Topologia (Figure 5 datasheetu): `RT1` z REGN do TS, `RT2` z TS do GND równolegle z termistorem.
Progi: `V_T1 = 73,2 % V_REGN` (zimno, T1), `V_T4 = 34,1 % V_REGN` (gorąco, T4).

Datasheet liczy przykład dla 0/60 °C → RT1 = 5,23 kΩ, RT2 = 30,1 kΩ. Dla **0/45 °C**
z termistorem 103AT-2 (10 kΩ @ 25 °C; R(0 °C) = 27,28 kΩ, R(45 °C) ≈ 4,91 kΩ):

| | wartość obliczona | E96 |
|---|---|---|
| RT1 | 9,38 kΩ | **9,31 kΩ** |
| RT2 | 420 kΩ | **422 kΩ** |

Weryfikacja z wartościami E96: przy 0 °C `V_TS/V_REGN = 73,35 %` (próg 73,2 %), przy 45 °C
`34,27 %` (próg 34,1 %), przy 25 °C `51,2 %` — ładnie w środku okna. Ładowanie zawiesza się
tuż poniżej 0 °C i tuż powyżej 45 °C, czyli dokładnie na granicach ze specyfikacji ogniwa.

Progi pośrednie wychodzą przy tym na **T2 ≈ 7 °C** (poniżej: prąd redukowany do 50 % przez
`JEITA_ISET`) i **T3 ≈ 32 °C** (powyżej: napięcie do 4,1 V — bezczynne, patrz D2). Oba są
konsekwencją ściśnięcia okna, nie osobnym wyborem, i oba działają na korzyść bezpieczeństwa.

Pobór dzielnika ≈ 340 µA, tylko gdy REGN jest aktywny (czyli gdy USB jest wpięte). Bez znaczenia.

### D4a — B termistora: ustalone i rozwiązane bez pomiaru

Pakiet z podanej specyfikacji to **Akyga LP503759** (5,0 × 37 × 59 mm, 1200 mAh, PCM + NTC,
3 piny, ładowanie 0–45 °C, cut-off 2,75 V) — dane zgadzają się co do pozycji.
Dostępny w Ropla pod indeksami **AKY1190** (przewody 20 mm) i **AKY2286** (100 mm).

**Zła wiadomość: B nie jest jednoznaczne dla tego samego oznaczenia handlowego.**

| Źródło | R25 | B |
|---|---|---|
| Ropla AKY2286 (Akyga LP503759) | 10 kΩ | **B3900** |
| Ropla AKY1190 (Akyga LP503759) | 10 kΩ | nie podano |
| LiPol Battery LP503759 (inny producent) | 10 kΩ 1 % | **B3435** |

R25 = 10 kΩ jest zgodne wszędzie, ale B rozjeżdża się między 3435 a 3900. Wartości dzielnika
dla obu (progi układu 73,2 % / 34,1 % V_REGN, okno docelowe 0–45 °C):

| | RT1 | RT2 | E96 |
|---|---|---|---|
| B3435 | 9,38 kΩ | 420 kΩ | **9,31 kΩ / 422 kΩ** |
| B3900 | 7,94 kΩ | 62,8 kΩ | **7,87 kΩ / 61,9 kΩ** |

**Nie trzeba jednak niczego mierzyć, bo błąd ma kierunek.** Policzone okna przy niedopasowaniu:

| Wlutowany dzielnik | Faktyczny termistor | Realne okno ładowania | Ocena |
|---|---|---|---|
| 9,31 k / 422 k (B3435) | B3435 | 0…45 °C | nominalne |
| **9,31 k / 422 k (B3435)** | **B3900** | **+4…42 °C** | **węższe → fail-safe** |
| 7,87 k / 61,9 k (B3900) | B3900 | 0…45 °C | nominalne |
| 7,87 k / 61,9 k (B3900) | B3435 | −3…48 °C | **szersze → niebezpieczne** |

Stąd reguła projektowa: **dzielnik dobierać pod najniższe B, jakie może się trafić.** Termistor
o wyższym B ma stromszą charakterystykę, więc te same progi rezystancji wypadają bliżej 25 °C,
czyli okno się **zawęża**. Odwrotny wybór rozszerza okno poza specyfikację ogniwa.

**Decyzja: RT1 = 9,31 kΩ, RT2 = 442 kΩ (C5101).** Najbliższe E96 do wyliczonych 420 kΩ to 422 kΩ. Na płytce jest 442 kΩ, bo ten numer jest już na R7. Okno B3435 to wtedy 1,35–44,86 °C, a B3900 3,97–42,35 °C. Oba mieszczą się w 0–45 °C, bez pomiaru termistora. Koszt: przy pakiecie
B3900 urządzenie odmówi ładowania poniżej ~4 °C zamiast poniżej 0 °C. Dla pilota modelarskiego
to bez znaczenia, a gdyby przeszkadzało — przelutowanie dwóch rezystorów 0402 na 7,87 k / 61,9 k.

**Funkcjonalna weryfikacja przy bring-upie, bez przyrządów:** w temperaturze pokojowej
ładowanie ma ruszyć normalnie (LED STAT świeci ciągle). Jeśli LED **miga 1 Hz**, TS jest poza
oknem — czyli termistor jest inny, niż zakładamy, albo przewody są w złej kolejności.
Dodatkowo `NTC_FAULT[2:0]` w REG09 raportuje stan TS w czasie rzeczywistym.

**Ucieczka awaryjna:** datasheet dopuszcza wyłączenie funkcji TS przez dzielnik **10 k / 10 k**.
Gdyby coś poszło zupełnie nie tak, płytka da się uruchomić bez NTC — ale traci wtedy dowód
zgodności z Annex M, więc to rozwiązanie wyłącznie do debugowania, nie do wysyłki.

## Zgodność z USB-C — jak legalnie przekroczyć 500 mA

Dziś CC1/CC2 to 5,1 kΩ do GND i nigdzie nie odczytujemy, co port reklamuje, więc formalnie
wolno nam 500 mA. Detekcja Rp kosztuje dwa rezystory, bo **GPIO3 i GPIO5 są wolne i oba są
kanałami ADC1** (w ESP32-C6 przetwornik obsługuje wyłącznie GPIO0–GPIO6).

| Reklamowane | Rp źródła | V na CC przy Rd 5,1 kΩ | okno decyzji |
|---|---|---|---|
| default (500/900 mA) | 56 kΩ | 0,42 V | 0,25–0,61 V |
| 1,5 A | 22 kΩ | 0,94 V | 0,70–1,16 V |
| 3,0 A | 10 kΩ | 1,69 V | 1,31–2,04 V |

Wszystko mieści się w zakresie ADC przy atenuacji 11 dB, więc **dzielnik nie jest potrzebny** —
wystarczy 10 kΩ szeregowo na każdą linię (ochrona pinu; prąd upływu ADC jest pomijalny wobec
5,1 kΩ, więc reklamowanie Rd nie jest zaburzone). Przy danej orientacji wtyku jedna z linii
jest niepodłączona, więc firmware czyta obie i bierze wyższą.

Trzy warstwy, każda działa niezależnie od pozostałych:

1. **PSEL do REGN** → 500 mA zanim host cokolwiek powie. Działa nawet bez firmware'u
   i przy otwartej kołysce. **Nie podciągać do +3V3** — przy wyłączonym pilocie PSEL
   poszedłby w niski i limit skoczyłby do 2,4 A ([review.md](review.md) §21).
2. **Odczyt CC → IINDPM** → podniesienie limitu tylko gdy port faktycznie to reklamuje,
   **nigdy powyżej 1,5 A** (nawet przy Rp = 3,0 A).
3. **VINDPM 4,5 V** → jeśli port siada pod obciążeniem mimo deklaracji, DPM sam cofa prąd
   ładowania, a przy dalszym przeciążeniu układ wchodzi w supplement mode.

`/VBUS_ADC` (GPIO10, R9/R10) **wypada** — status VBUS czytamy z `VBUS_STAT[2:0]` w REG08.
GPIO10 przejmuje **`/CHG_INT`** (nINT z U3). Bilans GPIO: bez zmian, dwa rezystory mniej.

## Budżet cieplny

Ta = 40 °C. Obciążenie systemu przyjęte jako 0,5 W (przez przetwornicę), sprawność ~90 %.

| Scenariusz | P_strat U3 | ΔT | Tj |
|---|---|---|---|
| 0,5C = 600 mA, V_BAT 3,7 V | 0,30 W | 11 °C | **51 °C** |
| 0,9C = 960 mA (sufit złącza), V_BAT 3,7 V | ~0,45 W | 17 °C | **~57 °C** |
| dla porównania: TP4065 500 mA, V_BAT 3,0 V | 0,93 W | 83 °C | **123 °C** |

Czyli **2,2× większy prąd przy Tj 59 °C zamiast 123 °C.**

Drugi zysk jest po stronie LDO. Dawniej `V_IN_LDO = VBUS − Vf(D3)` ≈ 4,4–4,95 V. Po zmianie
LDO siedzi na SYS, czyli `max(V_BAT, 3,6 V)` ≈ 3,6–4,2 V:

| | spadek na U4 | P_diss @ 350 mA | Tj przy Ta 40 °C |
|---|---|---|---|
| dawniej (USB przez D3, NCP167, θJA 198 °C/W) | 1,1–1,65 V | 0,39–0,58 W | **116–154 °C** |
| teraz (z SYS, NCV8177, θJA 223 °C/W) | 0,3–0,9 V | 0,10–0,32 W | **63–110 °C** |

**To zamyka [review.md](review.md) §4.** Dodatkowo VSYS_MIN = 3,6 V oznacza, że przy wpiętym
USB LDO nigdy nie widzi mniej niż 3,6 V, **nawet przy rozładowanym ogniwie** — czego dyskretny
load-share nie gwarantował. Na samej baterii (bez USB) SYS = V_BAT przez BATFET, więc analiza
progu odcięcia z §7 obowiązuje bez zmian.

Termoregulację układu ustawiamy na **80 °C**, nie 120 °C — nie dlatego, że krzem tego wymaga
(Tj max 150 °C), tylko ze względu na temperaturę obudowy trzymanej w dłoni.

## Czasy ładowania, pakiet 1200 mAh (do 4,112 V ≈ 1100 mAh)

| Tryb | prąd realny | czas |
|---|---|---|
| dziś: TP4065 dławiony termicznie | ~250 mA | ~4,8 h |
| 0,5C na porcie 1,5 A | 600 mA | ~1,8 h |
| 0,9C na porcie 1,5 A | 960 mA (sufit złącza) | ~1,3 h |
| dowolne żądanie na porcie 500 mA (DPM) | ~470 mA | ~2,3 h |

Warto zauważyć ostatni wiersz: **nawet bez negocjowania czegokolwiek z portem** switcher jest
dwukrotnie szybszy od obecnego układu, bo nie marnuje mocy na ciepło i nie wchodzi w dławienie.

## RED — co z tego wynika dla certyfikacji

- **Art. 3.1(a), bezpieczeństwo → EN IEC 62368-1.**
  - **Annex M** wymaga ładowania w granicach podanych przez producenta ogniwa. Okno 0–45 °C
    egzekwowane sprzętowo przez TS/JEITA jest tego bezpośrednim dowodem. Bez NTC nie było czym
    tego wykazać.
  - **Temperatura dotykowa** (Tabela 38): dla części trzymanych w dłoni w normalnym użyciu
    ok. 48 °C dla metalu i 60 °C dla plastiku — **do potwierdzenia w aktualnym wydaniu normy**.
    Najgorszy przypadek to ładowanie podczas trzymania pilota. Ciepło wewnątrz obudowy spada
    z ~1,5–2,0 W (TP4065 + LDO z 5 V) do ~0,6–0,8 W.
- **Art. 3.1(b), EMC → EN 301 489-1/-17.** Tu zmiana **szkodzi** i trzeba to powiedzieć wprost.
  AoE ostrzega dokładnie o tym: tętnienie switchera ma znacznie wyższą częstotliwość niż
  liniowego i „część tych wysokoczęstotliwościowych śmieci przetrwa nawet najstaranniejsze
  filtrowanie — więc możesz wybrać zasilacz liniowy, gdy karmisz układ, który nie lubi szumu"
  (`07-voltage-regulators.md:221-227`).
  **Odpowiedź architektoniczna:** switcher nie zasila radia. Zasila SYS, a 3,3 V nadal robi
  NCV8177 — klasyczna kaskada buck + LDO, w której radio widzi wyjście LDO, nie węzeł SW.
  Wymagania layoutu w [005-pcb-to-production.md](005-pcb-to-production.md).
- **Art. 3.2, widmo → EN 300 328.** Pośrednio to samo zagadnienie.
- **Ogniwo → IEC 62133-2** + pakiet z PCM. Bez zmian względem `001-requirements.md`.
- **Dyrektywa „wspólnej ładowarki" (UE) 2022/2380 nie obejmuje tej kategorii produktu** — lista
  jest zamknięta i pilot modelarski się w niej nie mieści. **USB-C PD nie jest obowiązkowe**
  i nie ma powodu dokładać kontrolera PD.

## Bilans BOM

**Wypada:** U3 TP4065, R5 (R_PROG), R6, D3 (Schottky), Q1 (AO3401A), R30 (1M), R31 (10k),
R9/R10 (dzielnik VBUS), C2, C3 w dotychczasowej roli.

**Dochodzi:** U3 SGM41511 (TQFN-4×4-24L), L4 1 µH ekranowany, C_PMID 22 µF, C_SYS 22 µF,
C_BAT 10 µF, C_REGN 4,7 µF/10 V, C_BTST 47 nF, C_VBUS 1 µF, RT1 9,31 kΩ, RT2 442 kΩ,
pull-up 10 kΩ na nINT (STAT obsługuje LED na REGN; nPG nieużywany — bez pull-upu),
pull-up PSEL **do REGN**, 2× 10 kΩ szeregowo na CC1/CC2, LED STAT z anodą na REGN,
J2 z 2 na **3 piny, Molex PicoBlade 1,25 mm** (patrz niżej — **nie** JST GH i **nie** JST-PH).
FB1 w **0805, I_R ≥ 2 A**. L4 **I_sat ≥ 3 A**. C_VBUS 1 µF/25 V w **0603**.

Netto kilka elementów więcej i większa powierzchnia niż SOT-23-5, ale zmiana MCP23017 na
SSOP-28 ([review.md](review.md) §17) zwolniła 160 mm², więc miejsce jest.

**Nowe ryzyko montażowe:** TQFN 4×4 z rastrem 0,5 mm i exposed padem wymaga reflow — nie da się
tego polutować ręcznie tak jak SOT-23-5. To wiąże projekt z montażem u producenta.

## Ogniwo — konkretny pakiet i co z niego wynika

Referencyjny pakiet to **Akyga LP503759**, u dystrybutora Ropla: **AKY1190** (przewody 20 mm)
lub **AKY2286** (100 mm). Oba deklarowane jako **PCM + NTC**.

> **Nie kupować indeksu AKY2145.** Ma ten sam model LP503759 i tytuł „PCM+NTC", ale w tabeli
> parametrów ma **`Zabezpieczenie: brak`**. Wymóg pakietu z PCM jest w `001-requirements.md`
> nienegocjowalny, bo na płytce nie ma ani bezpiecznika, ani ochrony odwrotnej polaryzacji.
> **Zamawiać po indeksie dystrybutora, nie po oznaczeniu `LP503759`.**

### Złącze — korekta

Pakiet Akyga kończy się złączem **Molex 51021-0300** (PicoBlade, raster 1,25 mm, 3 piny).
Odpowiednikiem na płytce jest **Molex PicoBlade 53261-0371** (SMT, kątowe) albo
**53398-0371** (SMT, pionowe). Footprinty są w standardowej bibliotece KiCad:
`Connector_Molex:Molex_PicoBlade_53261-0371_1x03-1MP_P1.25mm_Horizontal`.
**Rating styku 1,0 A** — stąd sufit ICHG 960 mA (D7). 0,9C chemiczne 1080 mA przekracza
złącze; firmware obcina, zamiast zmieniać konektor (pakiet ma 3 przewody, podwojenie
styku plusa nie wchodzi w grę).

**To nie jest to samo co JST GH ani JST-PH.** Dotychczasowe J2 używało
`JST_GH_SM02B-GHS-TB_1x02-1MP_P1.25mm` — GH ma wprawdzie też raster 1,25 mm, ale **nie jest
kompatybilny mechanicznie z PicoBlade**. Wcześniejszy zapis w BOM-ie mówiący „JST-PH 3P"
(raster 2,0 mm) był podwójnie błędny.

### Maksymalny prąd ładowania zależy od dostawcy

| Źródło | prąd nominalny | prąd maksymalny |
|---|---|---|
| Akyga / Ropla LP503759 | 0,2C (240 mA) | **1C (1200 mA)** |
| LiPol Battery LP503759 | — | **600 mA (0,5C)** |

Pakiet Akyga dopuszcza 1C chemicznie, więc tryb 0,9C jest dla niego **legalny chemicznie**.
Złącze PicoBlade obcina to do **960 mA** (D7). „Ten sam" model od innego producenta
dopuszcza tylko 0,5C. Stąd wniosek dla firmware'u: **domyślne 0,5C jest bezpieczne dla
każdego wariantu, a tryb 0,9C wolno udostępnić tylko dla pakietu z deklarowanym
maksimum ≥ 1C** — i i tak wyjdzie 960 mA, nie 1080 mA.

Zwróć też uwagę, że prąd **nominalny** to 0,2C — 1C jest granicą, nie zaleceniem.

### Samo ogniwo grzeje się bardziej, niż zakładałem

Karta LiPol podaje **rezystancję wewnętrzną < 200 mΩ** (łącznie z PCM i przewodami), nie
kilkadziesiąt mΩ:

| Tryb | I²R w ogniwie | szacunkowy przyrost |
|---|---|---|
| 0,5C = 600 mA | 0,072 W | ~1,5 °C |
| 0,9C = 1080 mA (chemia) / **960 mA (złącze)** | **0,184 W @ 960 mA** | ~3–4 °C |

To wciąż niewiele wobec 0,93 W, jakie wytracał TP4065 **obok** ogniwa, ale nie jest to zero
i dokłada się do temperatury wnętrza obudowy. Kolejny argument za 0,5C jako domyślnym trybem
i za tym, że NTC nie jest tu ozdobnikiem certyfikacyjnym.

Deklarowana żywotność to **500 cykli do 80 %** przy ładowaniu do 4,2 V — przy naszych 4,112 V
należy oczekiwać z grubsza dwukrotnie więcej (decyzja D2).

## Otwarte pytania i pozycje do bring-upu

1. ~~Zweryfikować termistor~~ — **zamknięte.** RT1/RT2 dobrane tak, by zarówno B3435, jak
   i B3900 dały okno w granicach 0–45 °C. Patrz sekcja D4a.
2. **Potwierdzić kolejność pinów w złączu 51021-0300** z kartą katalogową konkretnego indeksu
   Ropla przed pierwszym podłączeniem (pin 1 = +, pin 2 = −, pin 3 = T do potwierdzenia).
3. **Mechanika:** pakiet ma 37 mm szerokości, płytka **35 mm**. Ogniwo wystaje ~1 mm z każdej
   strony przy grubości 5 mm i długości 59 mm. Do uwzględnienia w obudowie — i upewnić się, że
   pouch cell nie opiera się o nic ostrego.
4. ~~Potwierdzić dostępność `SGM41511YTQF24G/TR` w JLCPCB~~ — **zamknięte.** Jest w magazynie
   JLCPCB (**C699848**, 2317 szt.), klasa **Extended** (opłata za feeder 3 USD), MSL 3,
   PCBA Economic i Standard. Cena: 1,24 USD za 1 szt., 0,70 USD od 100 szt.
5. **Zmierzyć temperaturę obudowy** przy 0,9C + aktywnym Wi-Fi, 30 min, pilot w dłoni —
   wobec limitu z EN 62368-1.
6. ~~Zweryfikować biasowanie PSEL~~ — **zamknięte.** Tylko **REGN**. `+3V3` przy otwartej
   kołysce jest zerem i odwraca D6 w limit 2,4 A. [review.md](review.md) §21.
7. **Sprawdzić `LONGFRED_PACK_MAH`** razem z kalibracją `LONGFRED_BATTERY_FACTOR`.
8. **Zweryfikować nową mapę procentów** na realnym rozładowaniu — mapa liniowa jest
   przybliżeniem. Przy `VBUS_STAT ≠ 0` procentów nie pokazywać ([review.md](review.md) §25).
9. **J1 = GCT USB4105-GF-A-120 (C5184243) top-mount na F.Cu**, zaczep 1,20 mm, czoło na lewej krawędzi. Footprint i model 3D to `USB4105-xx-A`. Nie C2906290 i nie lico B.Cu ([review.md](review.md) §23).
