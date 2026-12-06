# 008 — Sprzedaż samej nakładki („HAT”) na TinyC6: analiza prawna

Data: 2026‑11‑17. Pytanie: co jeśli sprzedaję tylko płytkę z przyciskami, wyświetlaczem i ekspanderem (HAT na TinyC6), a klient sam kupuje TinyC6 (osobny produkt, uniwersalny, ewentualnie też w moim sklepie).

Oznaczenia pewności: **[PRAWO]** tekst aktu, **[WYTYCZNE]** dokument Komisji lub branżowy, **[WNIOSEK]** moja interpretacja, **[NIE ZNALAZŁEM]** brak dowodu w wyszukiwaniu (nie jest to dowód braku).

Akty i wytyczne:
- Dyrektywa EMC 2014/30/UE: <http://data.europa.eu/eli/dir/2014/30/oj>
- Dyrektywa RED 2014/53/UE: <http://data.europa.eu/eli/dir/2014/53/oj>
- Dyrektywa LVD 2014/35/UE: <http://data.europa.eu/eli/dir/2014/35/oj>
- Dyrektywa RoHS 2011/65/UE: <http://data.europa.eu/eli/dir/2011/65/oj>
- Rozporządzenie GPSR 2023/988: <https://eur-lex.europa.eu/eli/reg/2023/988/2026-05-29/eng>
- Guide for the EMCD (marzec 2018): <https://www.bundesnetzagentur.de/SharedDocs/Downloads/DE/Sachgebiete/Telekommunikation/Unternehmen_Institutionen/Technik/InverkehrbringenvonProdukten/EMVLeitfaden.pdf?__blob=publicationFile>
- RED Guide (październik 2026): <https://webgate.ec.europa.eu/circabc-ewpp/d/d/workspace/SpacesStore/d2d68489-33b8-46c2-a167-8c042daebbb3/download>
- Supplementary guidance on LVD/EMCD/RED (combined equipment): <https://webgate.ec.europa.eu/circabc-ewpp/rest/download/e1a3394c-6fee-4d88-b34c-008e44ea69ca>
- Blue Guide 2022: <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=oj%3AJOC_2022_247_R_0001>

## 1. Wniosek w skrócie

1. **HAT nie jest „zwykłą płytką bez CE”.** Gotowa, obsadzona nakładka dla użytkownika końcowego to „komponent/podzespół” w rozumieniu dyrektywy EMC i **wymaga CE wg EMC**, bo ma elementy aktywne. Zwolniona jest dopiero goła płytka bez elementów aktywnych.
2. **HAT nie podlega RED** (nie jest urządzeniem radiowym), pod warunkiem że TinyC6 i HAT są **osobnymi produktami** w chwili wprowadzenia do obrotu.
3. **Największe ryzyko to nie HAT, tylko TinyC6 w twoim sklepie.** Jako sprzedawca (dystrybutor lub importer) odpowiadasz za to, że ma znak CE i deklarację zgodności RED. Nie znalazłem dla TinyC6 deklaracji zgodności UE.
4. **Granica „osobne produkty” a „zestaw” jest rozmyta** i zależy od sposobu sprzedaży i opisu. Sprzedaż w jednej paczce lub jako „LongFred = HAT + TinyC6” przeniosłaby cały ciężar RED na ciebie.

## 2. HAT jako komponent w świetle dyrektywy EMC [PRAWO + WYTYCZNE]

Dyrektywa EMC, art. 3 ust. 2 pkt 1: za „apparatus” uważa się:

> „‘components’ or ‘sub-assemblies’ intended for incorporation into an apparatus by the end-user, which are liable to generate electromagnetic disturbance, or the performance of which is liable to be affected by such disturbance”.

Motyw 9: „Certain components or sub-assemblies should, under certain conditions, be considered to be apparatus if they are made available to the end-user.”

EMC Guide, sekcja 1.5.3, powtarza dwa kryteria (przeznaczenie do włączenia przez użytkownika końcowego oraz zdolność do wytwarzania lub podatność na zaburzenia) i podaje przykłady objęte dyrektywą: „Plug-in cards for computers”, „USB memory sticks, SD cards”, „Electronic temperature controls”. Dodaje: „The instructions for use accompanying the component or sub-assembly should include all relevant information and should assume that adjustments or connections can be performed by an end-user not aware of the EMC implications.”

Dlaczego HAT się łapie [WNIOSEK]:
- Jest przeznaczony do włożenia przez klienta w TinyC6 (kryterium a).
- Ma układy aktywne (ekspander TCA9555, wyświetlacz OLED), więc może generować zaburzenia i być podatny na ESD (kryterium b).
- „Inherently benign” (sekcja 1.4.4 Guide) dotyczy wyrobów, które „include no active electronic part(s)” (np. kable, bierne anteny, czyste rezystory, baterie bez elektroniki). HAT z aktywną elektroniką się tu nie mieści. Argumentacja „jest benign” wymagałaby oceny emisji i odporności; przy układzie cyfrowym z wyświetlaczem uważam ją za słabą.

Wyłączenie dla „custom built evaluation kits” (art. 2 ust. 2 lit. e EMC, załącznik I pkt 4 RED) nie zadziała. Guide EMC (sekcja 1.4.5) wymaga, żeby kit był zbudowany na zamówienie konkretnego klienta w projekcie B+R, dla specjalistów w placówkach badawczych. Nie spełnia tego produkt sprzedawany regularnie hobbystom („Evaluation equipment for users in general [...] is always the same and is not ‘custom built’”).

Co z tego wynika dla HAT:
- Moduł A wg EMC (wewnętrzna kontrola produkcji), dokumentacja techniczna z oceną ryzyka i raportami z badań (załącznik II dyrektywy EMC), deklaracja zgodności, znak CE.
- Badania EMC są prawdopodobnie prostsze i tańsze niż pakiet RED z radiem, bo odpada EN 300 328 i EN 301 489‑17 dla radia. Którą normę zastosować i czy test robi się z TinyC6 w stanie nadawania, trzeba uzgodnić z laboratorium [WNIOSEK]. Typowe normy ogólne dla wyrobów bez normy produktowej to EN 61000‑6‑1 i EN 61000‑6‑3 (źródło wtórne: [testxchange](https://www.testxchange.com/testing/emc/), nie sprawdzone w OJ).
- Nie mam danych o cenach takiego badania w Polsce poza cennikiem ZUT dla pomiarów inżynierskich (patrz `007` i wcześniejsza rozmowa).

## 3. LVD, RoHS, WEEE, GPSR dla HAT

- **LVD [PRAWO]:** zakres art. 1: „voltage rating of between 50 and 1 000 V for alternating current and between 75 and 1 500 V for direct current”. HAT zasilany z 3,3 V/5 V jest poza LVD.
- **RoHS [PRAWO]:** EEE to sprzęt „dependent on electric currents or electromagnetic fields in order to work properly [...] designed for use with a voltage rating not exceeding 1 000 volts for alternating current and 1 500 volts for direct current”. HAT jest EEE, więc potrzebne są deklaracje RoHS komponentów, deklaracja zgodności UE i znak CE (motyw 62 i art. 7 dyrektywy RoHS).
- **WEEE/BDO [NIE SPRAWDZIŁEM]:** obowiązki rejestracyjne w Polsce dla producenta EEE. Plan `006` już oznacza to jako TBD.
- **GPSR [PRAWO]:** art. 2 ust. 1: ma zastosowanie „insofar as there are no specific provisions with the same objective under Union law”. HAT objęty EMC jest więc pod GPSR tylko w zakresie ryzyk niepokrytych dyrektywami. Pozostają m.in. obowiązki dot. sprzedaży na odległość i informacji dla konsumentów (wytyczne GPSR: <https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ%3AC_202506233>, sekcja 2.2).
- **Baterie [NIE DOTYCZY, dopóki HAT nie zawiera ogniwa ani ładowarki]:** jeśli HAT ma mieć własny układ ładowania lub sprzedajesz ogniwo, wraca temat rozporządzenia o bateriach (2023/1542), nie analizowany tu.

## 4. Czy HAT + TinyC6 to jeden produkt, czy dwa? [WYTYCZNE]

Supplementary guidance (sekcja 2, powtórzona w RED Guide 1.7.4.1):

> „The RED is applicable to the combination of the radio equipment and the non-radio product as a whole only if the radio equipment is: incorporated into the non-radio product; and permanently affixed to the non-radio product.”
> „In the other cases the radio equipment and the non-radio product are considered as separate finished products and only the radio equipment is subject to the RED.”

TinyC6 wtykany w goldpiny HAT przez klienta nie jest „permanently affixed”, więc to są dwa produkty. HAT (nieradiowy) spełnia własne przepisy (EMC, RoHS), nie RED.

Wytyczne branżowe oparte na tym samym dokumencie ([FEM RED Guide](https://www.fem-eur.com/wp-content/uploads/2017/05/FEM-RED-Guide_170614.pdf), nieoficjalne) mówią, że producent produktu nieradiowego powinien w instrukcji wskazać, jakie urządzenia radiowe się nadają, i pokazać w dokumentacji technicznej, że oba produkty działają razem. Zastosowanie dla HAT: instrukcja z listą zgodnych płytek (TinyC6) i sekcja w dokumentacji EMC.

**Kiedy zacznie się „jeden produkt” [PRAWO/WYTYCZNE]:**
- EMC Guide 1.5.2: kombinacja jest jednym urządzeniem, jeśli jest „made available by an economic operator as a single functional unit”, przeznaczona dla użytkownika do działania razem „to perform a specific task” i podatna na zaburzenia. „Such a combination [...] is a single apparatus and all provisions of the EMCD apply to the combination as a whole.”
- Blue Guide: „in some cases, a combination of different products and parts designed or put together by the same person is considered as one finished product”. Jeśli sprzedajesz dwa produkty w jednej paczce, które „are intended to function together”, to producent kombinacji „must address the risks of the products included in the package when used in operation with each other”.
- RED Guide 1.7.4.10 (zestawy konstrukcyjne): „Construction kits that when assembled fall within the scope of the Directive and are intended to be made available on the EU market are covered by the RED. The kit manufacturer is responsible for compliance when the kit is assembled in accordance with the instructions.”

Wnioski praktyczne [WNIOSEK, nie ma jednoznacznej granicy w tekstach]:
- **Bezpieczniej:** osobne SKU, osobne strony, brak wspólnej paczki, brak oferty „zestaw” ani rabatu na parę, opis HAT jako akcesorium „do płytek zgodnych z układem TinyPICO/TinyC6” (TinyC6 deklaruje zgodność z pinoutem TinyPICO/TinyS2/TinyS3 w opisie producenta).
- **Ryzykowne:** marketing „LongFred to HAT + TinyC6”, wspólna instrukcja montażu, wspólna paczka. Wtedy organ może uznać zestaw za wyrób radiowy, a ciebie za jego producenta.
- Dokumentacja i marketing powinny być spójne z tym, jak to faktycznie sprzedajesz. Decydują fakty, nie etykieta.

## 5. TinyC6 w twoim sklepie: największy punkt ryzyka

Fakty o produkcie [NIE ZNALAZŁEM DOWODU ZGODNOŚCI]:
- Opis producenta (<https://unexpectedmaker.com/product_content/tinyc6d_product_content.html>): płytka ESP32‑C6 z Wi‑Fi 6, BT 5.3, Zigbee/Thread, z anteną na płytce lub złączem u.FL. Producent z Australii (Unexpected Maker, Moorabbin).
- Sklepy w UE (BerryBase, TinyTronics) wymieniają „Verantwortliche Person für die EU” (Sertronics GmbH, wymóg GPSR). Nie znalazłem tam deklaracji zgodności UE ani certyfikatu RED. Dystrybutorzy opisują ją jako „Development Board” („Tool Is For Evaluation Of ESP32‑C6”, RoHS „by exemption”).
- To nie jest dowód, że deklaracji nie ma. Trzeba zapytać producenta lub dostawcę wprost.

RED, art. 13 (dystrybutor):
> „Before making radio equipment available on the market distributors shall verify that the radio equipment bears the CE marking, that it is accompanied by the documents required by this Directive [...]. Where a distributor considers or has reason to believe that radio equipment is not in conformity [...] he shall not make the radio equipment available on the market until it has been brought into conformity.”

RED, art. 12 (importer, jeśli sprowadzasz spoza UE): musi zapewnić, że producent przeprowadził ocenę zgodności i że urządzenie ma CE i dokumentację. Art. 14: dystrybutor lub importer jest uznany za producenta, gdy sprzedaje „under his name or trade mark” albo „modifies radio equipment already placed on the market in such a way that compliance with this Directive may be affected”.

Wyłączenie „zestawy ewaluacyjne” (RED, załącznik I pkt 4) nie pomoże, jeśli TinyC6 sprzedajesz hobbystom. RED Guide (1.7.3.6) wymaga produktu „custom-built”, przeznaczonego dla specjalistów w placówkach B+R, i wprost mówi, że sprzęt ewaluacyjny dla ogółu użytkowników nie jest „custom built”. Płytkę dla hobbystów w sklepie internetowym trudno pod to podciągnąć [WNIOSEK].

Konsekwencje:
- Sprzedaż TinyC6 bez CE/DoC RED to ryzyko prawne dla ciebie, nie dla klienta.
- Bezpieczniejsze: nie sprzedawać TinyC6 u siebie (klient kupuje od dużego dystrybutora, który odpowiada za zgodność) albo sprzedawać tylko egzemplarze z deklaracją zgodności UE.
- Przy sprzedaży przez własny sklep sprawdź: nazwę producenta na produkcie, EU DoC do pobrania, ostrzeżenia typu „for development/evaluation only”.

## 6. Oprogramowanie (firmware) [WYTYCZNE, szara strefa]

HAT działa tylko z firmware na TinyC6, a ten firmware ustawia Wi‑Fi (moc, kanały, tryb). RED Guide, sekcja o zmianach oprogramowania:

> „a product should be considered as substantially modified by a software change where: (a) the software update modifies the original intended functions, radio interface, type or performance of the product and this was not foreseen in the initial risk assessment; (b) the nature of the hazard has changed, or the level of risk has increased because of the software update; and (c) the product is made available.”

Art. 14 RED ustala, że kto zmienia już wprowadzony do obrotu sprzęt radiowy tak, że może to wpłynąć na zgodność, staje się jego producentem.

Wniosek [WNIOSEK]: jeśli twój firmware zmienia parametry radiowe względem ustawień producenta TinyC6 (moc, kanały, regulacje) i jest to „udostępnione” razem ze sprzętem, ryzykujesz uznanie za producenta urządzenia radiowego. Mniej ryzykowne: firmware tylko jako otwarty kod do samodzielnego zbudowania, bez zmiany ustawień radiowych (wartości domyślne ESP‑IDF), bez sprzedaży wstępnie sflashowanych płytek. Wymaga to konsultacji prawnej, bo wytyczne nie rozstrzygają tego wprost.

## 7. Trzy scenariusze

| Scenariusz | Status HAT | Status TinyC6 | Co musisz zrobić |
|---|---|---|---|
| **A.** Sprzedajesz tylko HAT. TinyC6 kupuje klient u innej firmy. | Komponent wg EMC | Cudzy produkt, cudza odpowiedzialność | CE wg EMC (moduł A), RoHS, WEEE/BDO, instrukcja z listą zgodnych płytek, GPSR w uzupełnieniu |
| **B.** HAT i TinyC6 w twoim sklepie jako osobne SKU. | jak w A | Ty jako dystrybutor/importer | Wszystko z A, plus weryfikacja CE i DoC RED dla TinyC6 (art. 12–13 RED); bez nich nie wolno go sprzedawać. Unikać wspólnej oferty i paczki. |
| **C.** Wspólny zestaw (jedna paczka lub oferta „LongFred”). | część jednego produktu | część jednego produktu | RED dla całości jako kit (Guide 1.7.4.10): pełna certyfikacja jak w `006`/`007`, bez możliwości oparcia się na certyfikacie modułu ESP32‑C6 (TinyC6 go nie ma) |

## 8. Co dalej

- [ ] Zapytać Unexpected Maker lub EU‑dystrybutora (BerryBase, TinyTronics), czy TinyC6 ma EU DoC wg RED i jakie normy zastosowano.
- [ ] Zdecydować, czy sprzedajesz TinyC6 u siebie, czy tylko HAT.
- [ ] Jeśli sprzedaż samego HAT: poprosić laboratorium o wycenę EMC dla nieradiowego komponentu (HAT + TinyC6 jako stanowisko testowe), osobno od wyceny RED.
- [ ] Skonsultować z prawnikiem lub doradcą CE granicę „osobne produkty” a „zestaw” oraz kwestię firmware, zanim opublikujesz ofertę.
- [ ] Sprawdzić obowiązki WEEE/BDO i, jeśli HAT ma ładowarkę lub ogniwo, rozporządzenie o bateriach.

## 9. Czego nie sprawdziłem

- Pełnej treści EU DoC TinyC6 (nie znalazłem), ani czy producent robił testy RED.
- Norm EMC właściwych dla HAT w aktualnym wykazie OJ dyrektywy EMC.
- Wytycznych krajowych (UKE, UOKiK) o granicy zestaw/osobne produkty.
- Kwestii podatkowych i prawa konsumenckiego (rękojmia itd.).
