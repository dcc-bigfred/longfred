# 007 — Oszczędności w certyfikacji RED/EMC dla LongFred v1a (Wi‑Fi 6, ESP32‑C6)

Data: 2026‑11‑17. Uzupełnia `006-red-config-sheet.md`.

## 0. Jak czytać ten raport

- Cytaty z dyrektyw RED (2014/53/UE) i EMC (2014/30/UE) pochodzą z oryginalnych tekstów OJ, pobranych z repozytorium Urzędu Publikacji UE (to samo źródło co EUR‑Lex; EUR‑Lex blokuje automatyczne pobieranie).
- Poziom pewności przy każdej pozycji: **[PRAWO]** = tekst aktu prawnego, **[NORMA]** = tekst normy ETSI, **[WYTYCZNE]** = dokument nieprawnie wiążący (REDCA, ministerstwo), **[WNIOSEK]** = moja interpretacja, do potwierdzenia z laboratorium.
- **Korekta do mojej wcześniejszej odpowiedzi:** twierdziłem, że RED nie ma wyłączenia dla zestawów ewaluacyjnych. To błąd. Jest w załączniku I pkt 4 RED (patrz 1.1). Nie dotyczy to jednak LongFred.

Linki do aktów:
- RED: <http://data.europa.eu/eli/dir/2014/53/oj>
- EMC: <http://data.europa.eu/eli/dir/2014/30/oj>
- Lista norm harmonizowanych RED: <https://eur-lex.europa.eu/eli/dec_impl/2022/2191/oj>, zmiana 2025/893: <https://eur-lex.europa.eu/eli/dec_impl/2025/893/oj>
- Rozporządzenie delegowane 2022/30 (cyber): <https://eur-lex.europa.eu/eli/reg_del/2022/30/oj>, uchylenie 2026/339: <https://eur-lex.europa.eu/eli/reg_del/2026/339/oj/eng>
- EN 300 328 V2.2.2: <https://www.etsi.org/deliver/etsi_en/300300_300399/300328/02.02.02_60/en_300328v020202p.pdf>

## 1. Streszczenie

| # | Dźwignia | Szacowany efekt | Pewność |
|---|---|---|---|
| A | Zadeklarować EIRP **poniżej** 10 dBm (nie 13) | odpadają 3 grupy testów EN 300 328 i łagodniejsza kategoria odbiornika | PRAWO/NORMA |
| B | Wariant B (moduł ESP32‑C6‑MINI‑1U) zamiast chip‑down | możliwe pominięcie powtarzania testów przewodzonych; wymaga anteny ≤ 2,33 dBi lub uzasadnienia | WYTYCZNE |
| C | Moduł A bez jednostki notyfikowanej | już w planie; warunek: EN 300 328 stosowana w całości | PRAWO |
| D | Jedna deklaracja zgodności, brak osobnych procedur EMC/LVD | oszczędność dokumentacji | PRAWO |
| E | Prototypy na pokazach bez CE (art. 9(2)) | demo przed certyfikacją | PRAWO |
| F | Art. 3(3)(a) (wspólna ładowarka) nie dotyczy pilota DCC | brak dodatkowych wymagań | PRAWO |
| G | Ograniczenie kanałów do 1–11 | łatwiejszy test krawędzi pasma | WNIOSEK |

Czego **nie** da się zaoszczędzić: wyłączenia ze stosowania (radioamatorskie, zestawy ewaluacyjne) nie obejmują LongFred, a testy EMC finalnego produktu trzeba wykonać mimo modułu (3.2).

## 2. Zakres: żadne wyłączenie nie pasuje

RED, załącznik I (EQUIPMENT NOT COVERED BY THIS DIRECTIVE):

> 1. Radio equipment used by radio amateurs within the meaning of Article 1, definition 56, of the International Telecommunications Union (ITU) Radio Regulations, unless the equipment is made available on the market. [...]
> 4. Custom-built evaluation kits destined for professionals to be used solely at research and development facilities for such purposes.

Dyrektywa EMC, art. 2 ust. 2 lit. e ma identyczne brzmienie dla zestawów ewaluacyjnych.

LongFred to gotowy produkt konsumencki (pilot do kolejki), sprzedawany hobbystom. Nie jest ani sprzętem radioamatorskim, ani „custom‑built evaluation kit for professionals”. **Wniosek [PRAWO]: wyłączenia nie obowiązują.**

Definicja z art. 2 ust. 1 pkt 1 RED potwierdza zakres: „‘radio equipment’ means an electrical or electronic product, which intentionally emits and/or receives radio waves for the purpose of radio communication [...]”.

## 3. Szczegółowo

### A. EIRP < 10 dBm (największa oszczędność)

W `006` pole mocy to „EIRP ≤ 13 dBm (TBD)”, a adaptacyjność opisana jako „nie dotyczy przy EIRP ≤ 10 dBm”. Norma mówi **„less than 10 dBm”**, nie „≤ 10”.

EN 300 328 V2.2.2:

- pkt 4.3.2.4.1 (Duty Cycle, Tx‑sequence, Tx‑gap): „These requirements do not apply for equipment with a declared RF Output power level of less than 10 dBm e.i.r.p. [...]”
- pkt 4.3.2.5.1 (Medium Utilization): „[...] this requirement does not apply for non-FHSS equipment with a maximum declared RF Output power level of less than 10 dBm e.i.r.p. [...]”
- pkt 4.3.2.6.1 (Adaptivity): „In addition, this requirement does not apply for non-FHSS equipment with a maximum declared RF Output power level of less than 10 dBm e.i.r.p. [...]”
- pkt 4.2.3.2.1: kategoria 1 odbiornika to „Adaptive equipment with a maximum RF output power greater than 10 dBm e.i.r.p.”. Przy 13 dBm odbiornik wpada w najostrzejszą kategorię (tabela 14 blokowania).
- pkt 4.2.3.2.2: kategoria 2 to m.in. „equipment (adaptive or non-adaptive) with a maximum RF output power greater than 0 dBm e.i.r.p. and less than or equal to 10 dBm e.i.r.p.”

Pułapka z pkt 4.3.2.2.3: limit mocy „shall apply for any combination of power level and intended antenna assembly”, więc EIRP liczy się z zyskiem anteny i tłumieniem kabla (w planie: antena N2420 3,3 dBi). Deklarację ustawić z marginesem, np. 9 dBm EIRP.

Koszt: ok. 3–4 dB zasięgu względem 13 dBm. Dla pilota w obrębie makiety to prawdopodobnie bez znaczenia, ale warto zmierzyć w obudowie. Pozostaje test blokowania odbiornika (pkt 4.3.2.11 „applies to all types of non-FHSS equipment”), tylko z łagodniejszymi limitami.

**Rekomendacja:** zmienić w `006` pole mocy na „EIRP deklarowane < 10 dBm (np. 9 dBm)”, usunąć pytanie o adaptacyjność z listy dla laboratorium, a zapytać o wycenę dla tej konfiguracji.

### B. Moduł zamiast chip‑down

Certyfikat Espressif dla ESP32‑C6‑MINI‑1U: <https://documentation.espressif.com/ESP32-C6-MINI-1U%20CE%20Certification.pdf> (EU‑type examination, Sporton, certyfikat SN24C0053). Zawiera raporty:

- EN 300 328 V2.2.2: raport ER330804, PASS
- EN 301 489‑1 V2.2.3 i „Draft EN 301 489‑17 V3.2.6”: raport EW330804, PASS
- EN IEC 62368‑1 i EN 50665/EN IEC 62311

Uwagi certyfikatu: „When installing this radio module into a host product [...] the manufacturer responsible for placing the final radio product on the market in the EU must assess if the combination of this radio module and the host product complies with the essential requirements of the RE Directive 2014/53/EU.” Moduł oceniono na 3,0–3,6 V i anteny z odległości ≥ 20 cm od ciała.

Datasheet modułu (<https://documentation.espressif.com/esp32-c6-mini-1_mini-1u_datasheet_en.pdf>, rozdz. 10.2): zalecana antena „maximum gain does not exceed 2.33 dBi”; „If you use an external antenna of a different type or gain, additional testing, such as EMC, may be required”.

Wytyczne REDCA TGN 01 (<https://www.redca.eu/Unrestricted%20Documents/TGN/REDCA%20TGN%2001%20RED%20Radio%20equipment%20modules%20V1.2a%20March%202020.pdf>):

> „some radio tests performed on the radio module may provide confidence of radio compliance of the final radio product.”
> „radio transmitter or receiver measurements made as conducted measurements at the radio module antenna port may be considered applicable to the radio performance of the final radio product, at the decision of the manufacturer of the final radio product, if the installation is considered to not affect those measurements.”
> „Radiated test cases however, such as radio spurious emissions, e.i.r.p., critical receiver performance, etc., may not be comparable”
> „EMC tests performed on the radio module do not provide confidence of EMC compliance of the final radio product.”

RED Guide Komisji (październik 2026), sekcja o ocenie zgodności, potwierdza zasadę, na której opiera się REDCA:

> „In carrying out this assessment, he may use assessments performed previously for components or parts of that radio equipment, while remaining responsible for the conformity of the whole product. The reused assessment of the components or parts may not be sufficient to demonstrate conformity of the whole radio equipment.”
> „If assessments performed previously for components or parts are used, these assessments shall be included in its technical documentation.”

Sekcja 1.7.4.11 Guide: moduły RF są same w sobie „radio equipment”, a ich producent ma dostarczyć „instructions which, if followed, will ensure that they remain compliant”. Czyli warunki z certyfikatu Espressif (antena ≤ 2,33 dBi, 3,0–3,6 V, 20 cm) to właśnie te instrukcje; wyjście poza nie oznacza własną ocenę, nie automatyczną utratę zgodności.

Uwaga: sekcja 1.7.4.1 Guide (moduł w produkcie nieradiowym) nie jest tu istotna, bo LongFred sam jest urządzeniem radiowym.

Wnioski [WYTYCZNE/WNIOSEK]:
- Wariant B pozwala zlecić laboratorium tylko testy promieniowane (EIRP, emisje pasożytnicze, blokowanie) i oprzeć testy przewodzone na raporcie modułu. Decyzja o akceptacji raportu należy do producenta (to część jego oceny ryzyka, art. 17(1)), laboratorium może się nie zgodzić.
- Antena N2420 (3,3 dBi) przekracza 2,33 dBi z certyfikatu. Przy deklaracji EIRP < 10 dBm (pkt A) moc jest daleko pod 18,19 dBm EIRP, dla której moduł był badany, więc argument o zachowaniu marginesu jest mocny, ale trzeba go **udokumentować**. Najtańsza opcja to antena ≤ 2,33 dBi tego samego typu (jak w `006`, wariant B).
- Raporty ER330804 i EW330804 trzeba uzyskać od Espressif/Sporton. Bez raportu (sam certyfikat to za mało) laboratorium nie ma czego uznać. Zapytać też, czy badano tryb HE (802.11ax); certyfikat podaje tylko „WIFI 2.4GHz”.
- Chip‑down (wariant A) nie ma żadnej certyfikacji do wykorzystania, więc pełen zestaw testów trzeba zrobić samemu.

### C. Moduł A (samodzielna deklaracja), art. 17

Art. 17 ust. 2: producent może użyć „internal production control set out in Annex II” dla wymagań z art. 3(1) (bezpieczeństwo, EMC), niezależnie od norm.

Art. 17 ust. 3 i 4: dla art. 3(2) i 3(3) moduł A wolno stosować, jeśli zastosowano normy zharmonizowane w całości. Jeśli normy zastosowano „only in part” lub nie ma ich, trzeba badania typu UE u jednostki notyfikowanej (art. 17(4)).

EN 300 328 V2.2.2 jest na liście (<https://eur-lex.europa.eu/eli/dec_impl/2022/2191/oj>, poz. 124) i nie ma ograniczeń. Warunek oszczędności: zbadać wszystkie wymagane parametry w całości, bez odstępstw. Jednostka notyfikowana (art. 22, załącznik IV) to znaczny koszt, którego plan słusznie unika.

### D. Jedna deklaracja, brak osobnych procedur

- RED art. 1 ust. 4: „Radio equipment falling within the scope of this Directive shall not be subject to Directive 2014/35/EU, except as set out in point (a) of Article 3(1)”. Brak osobnej deklaracji LVD.
- EMC art. 2 ust. 2 lit. a: nie stosuje się do „equipment covered by Directive 1999/5/EC”. RED art. 51: odesłania do uchylonej dyrektywy należy rozumieć jako odesłania do RED. Brak osobnej deklaracji EMC.
- RED art. 18 ust. 3: „Where radio equipment is subject to more than one Union act requiring an EU declaration of conformity, a single EU declaration of conformity shall be drawn up in respect of all such Union acts.” (RoHS dołącza do tej samej deklaracji.)
- Art. 10(9) i 18(2): wystarczy uproszczona deklaracja z adresem internetowym do pełnej.
- Art. 19 ust. 2: znak CE może być mniejszy niż 5 mm, jeśli jest czytelny (ważne dla małej etykiety w obudowie ręcznej). Uwaga z certyfikatu Espressif: to nie działa, jeśli inny akt (np. RoHS) wymaga 5 mm.
- Art. 10(7): nazwa i adres producenta mogą być w dokumencie dołączonym, jeśli rozmiar nie pozwala na nadruk.

### E. Prototypy na pokazach

RED art. 9 ust. 2: państwa członkowskie „shall not create any obstacles to the display of radio equipment which does not comply with this Directive, provided that a visible sign clearly indicates that such radio equipment may not be made available on the market or put into service until it has been brought into conformity”. Oszczędza to certyfikację samych prototypów przed targami czy zlotem modelarzy. Nie wolno ich sprzedawać.

### F. Wspólna ładowarka (art. 3(3)(a))

Dyrektywa delegowana 2022/2380 (<https://eur-lex.europa.eu/eli/dir/2022/2380/oj>), załącznik Ia część I pkt 1, obejmuje: telefony, tablety, aparaty cyfrowe, słuchawki, zestawy słuchawkowe, konsole przenośne, głośniki przenośne, czytniki e‑book, klawiatury, myszy, nawigacje przenośne, earbudy, laptopy. Pilot DCC nie jest na liście. Nie ma więc wymogu USB‑C PD wynikającego z tego załącznika (choć gniazdo USB‑C w projekcie jest i tak). [PRAWO; lista może być rozszerzona aktami delegowanymi, sprawdzić przed zamówieniem]

### G. Kanały 1–11 (opcjonalne)

Zakres EN 300 328 to 2400–2483,5 MHz, więc kanały 12–13 są dozwolone w UE. Ograniczenie do 1–11 odsuwa najwyższy kanał od górnej krawędzi pasma i zwykle ułatwia pomiar emisji poza pasmem. Nie jest to wymóg prawny ani zapisany w normie; efekt trzeba potwierdzić z laboratorium [WNIOSEK]. Art. 10(2) wymaga tylko, by sprzęt mógł działać legalnie w co najmniej jednym państwie.

## 4. Cyberbezpieczeństwo (art. 3(3)(d)/(e)): co jest w planie, a czego brakuje

Rozporządzenie delegowane 2022/30, art. 1:

> „The essential requirement set out in Article 3(3), point (d), [...] shall apply to any radio equipment that can communicate itself over the internet, whether it communicates directly or via any other equipment (‘internet-connected radio equipment’).”
> Art. 3(3)(e) dotyczy takiego sprzętu „if that radio equipment is capable of processing [...] personal data”.

Stosuje się od 1 sierpnia 2025. Rozporządzenie 2026/339 uchyla 2022/30 od **11 grudnia 2027**, gdy zaczyna obowiązywać Cyber Resilience Act (2024/2847); motyw 5: sprzęt wprowadzony do obrotu między 1.08.2025 a 10.12.2027 nadal podlega nadzorowi rynku wg RED. Zatem partia sprzedana w 2026–2027 musi spełniać 3.3(d) mimo późniejszego uchylenia. Wymagania CRA po 11.12.2027 to osobny temat, którego tu nie weryfikowałem.

Normy EN 18031‑1/‑2 są cytowane z ograniczeniami (Decyzja 2025/138, <https://eur-lex.europa.eu/eli/dec_impl/2025/138/oj/eng>):

> „This harmonised standard does not confer a presumption of conformity [...] if, when applying its clauses 6.2.5.1 and 6.2.5.2, the user is allowed not to set and use any password.”

Wnioski:
1. **Tryb Soft‑AP do programowania** (z `006` §3) musi wymuszać hasło, inaczej tracisz domniemanie zgodności z EN 18031‑1 i musisz udowadniać zgodność inaczej.
2. **Argument „nie jest internet‑connected” jest ryzykowny.** Stanowisko hiszpańskiego ministerstwa (<https://digital.gob.es/content/dam/portal-mtdfp/avance-digital/telecomunicacion-e-infraestructuras-digitales/areas_interes/equipos-telecomunicacion/documents/Guia-interpretacion-Equipo-conectado-Internet.pdf>) mówi, że sprzęt jest „internet-connected”, jeśli „operates a protocol (open or proprietary) that allows communication over the internet”. LongFred ma stos TCP/IP. Stanowisko branżowe Orgalim (<https://orgalim.eu/wp-content/uploads/Common-understanding-of-the-term-Internet-connected-radio-equipment_130922-1.pdf>) jest łagodniejsze, ale to nie wytyczne Komisji. Nie planowałbym oszczędności na tym argumencie.
3. **Luka w `006`:** plan wymienia tylko 3.3(d) (EN 18031‑1). Należy w dokumentacji dodać ocenę 3.3(e): czy urządzenie „jest w stanie przetwarzać” dane osobowe (hasło Wi‑Fi, nazwa urządzenia, ewentualnie identyfikatory sieci). Jeśli tak, potrzebna jest EN 18031‑2. Koszt to praca własna, nie laboratorium (moduł A).

## 5. Poprawki do aktualnego `006`

| Pole w `006` | Uwaga |
|---|---|
| EN 301 489‑17 (bez wersji) | Aktualnie cytowana jest **V3.3.1** (Decyzja 2025/893, poz. 169), z uwagami: brak domniemania poniżej 9 kHz oraz „if its clause 6 is applied”. Uzgodnić z laboratorium obiektywne kryteria zaliczenia dla łącza radiowego (PER/przepustowość). Moduł A dla art. 3(1)(b) i tak jest dozwolony (art. 17(2)), więc to koszt dokumentacji, nie badań. |
| EN 301 489‑1 V2.2.3 | Pozostaje normatywnym odniesieniem z części ‑17; sama część ‑1 nie jest osobno cytowana w liście RED (źródło wtórne: <https://www.spilma.com/en/red/standards>, nie sprawdziłem w OJ). |
| „EIRP ≤ 13 dBm” i „adaptacyjność nie dotyczy przy ≤ 10 dBm” | Zmienić na „< 10 dBm” (pkt A). |
| EN 62479 dla art. 3(1)(a) | Nie jest na liście norm cytowanych w RED (wtórnie spilma, nie weryfikowałem w OJ). Przy samodzielnej ocenie ekspozycji udokumentować to jako rozwiązanie alternatywne (Annex V(d) RED: „descriptions of the solutions adopted”). |
| Zasilanie modułu | Certyfikat modułu zakłada 3,0–3,6 V; sprawdzić, że LDO w LongFred mieści się w tym zakresie. |

## 6. Czego nie sprawdziłem

- Rzeczywistych wycen laboratoriów (sekcja kosztów w wynikach wyszukiwania, np. „EN 300 328 od 639 EUR za test”, to dane handlowe jednego dostawcy, nie wycena dla LongFred).
- Pełnych raportów testowych Espressif (nie są publiczne).
- Obowiązków poza RED: baterie (rozporządzenie 2023/1542), WEEE/BDO, RoHS; są poza zakresem tego raportu.
- (Zweryfikowane 2026‑11‑17) RED Guide Komisji, wersja z października 2026: <https://webgate.ec.europa.eu/circabc-ewpp/d/d/workspace/SpacesStore/d2d68489-33b8-46c2-a167-8c042daebbb3/download>. Cytaty w sekcji 3.B.

## 7. Do zrobienia

Decyzja o mocy nadawania (sekcja 3.A):

- [ ] Poprosić laboratorium o dwie wyceny EN 300 328: dla EIRP deklarowanego < 10 dBm (np. 9 dBm) i dla 13 dBm.
- [ ] Zmierzyć realny zasięg na prototypie przy mocy ustawionej programowo na ok. 6–7 dBm na złączu (≈ 9 dBm EIRP) i na 10 dBm. Pomiar w obudowie, z docelową anteną i kablem, z routerem o ograniczonej mocy (oba kierunki łącza).
- [ ] Porównać różnicę w cenie z różnicą w zasięgu i zdecydować, jaką moc zadeklarować; wpisać decyzję w `006` (pole „Moc maksymalna zadeklarowana”).
