# U.FL-R-SMT-1(10)

Gniazdo współosiowe Hirose U.FL, SMT, 50 Ω, do 6 GHz. Na longfred-v1a to **J4**. Wtyk anteny Airgain N2420 wchodzi od góry. Sygnał przychodzi z L3, koniec sieci CLCCL. Obudowa gniazda jest na masie.

Producent: Hirose (HRS). Numer fabryczny: **U.FL-R-SMT-1(10)**. Numer CL z katalogu: 331-0472-2-10. Masa gniazda: 15,7 mg. LCSC: [C88373](https://www.lcsc.com/product-detail/C88373.html).

- Katalog serii U.FL, z PDF przy C88373. Rysunek gniazda i tabelka zamówienia.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Impedancja 50 Ω jest tą samą liczbą co antena i co linia od sieci CLCCL. Pasmo DC–6 GHz pokrywa 2,4 GHz z zapasem na harmoniczne, które strojenie CLCCL ma tłumić.

Wysokość po złożeniu zależy od wtyku, nie od samego gniazda. Katalog porównuje 1,9 mm (maks. 2,0 mm) i 2,4 mm (maks. 2,5 mm). Kabel anteny jest mikro-coax. Wariant średnicy kabla wybiera wtyk po stronie anteny. Gniazdo na płytce przyjmuje wtyki U.FL z tej serii.

Trwałość z tabeli: **30 cykli** łączenia, po których rezystancja środka ma zostać ≤ 25 mΩ. Antena w obudowie jest wpinana raz. Wielokrotne przepinanie na biurku zużywa ten zapas.

Rysunek landu ma strefę bez ścieżek przy sygnale. Keep-out RF wokół J4 zostaje. Pod gniazdem nie prowadzi się USB ani zegara.

Praca bez wtyku zostawia pin LNA bez obciążenia. Espressif ostrzega, że nadawanie w ten sposób może uszkodzić tor. Na czas testu bez anteny radio ma być wyłączone.

## Wymiary gniazda

Z rysunku katalogowego, milimetry. Obrys w rzucie to rząd 2,6 mm i 3 mm, wysokość samego gniazda 1,2 mm maks. na jednym z widoków. Pole montażu z tekstu cech: 7,7 mm².

Zalecany land: pady masy i sygnału oraz strefa bez miedzi opisana na rysunku „No conductive traces in this area”. Wymiary landu z rysunku obejmują między innymi 4 ± 0,05 mm, 1,9 ± 0,05 mm i 2,2 ± 0,05 mm. Footprint na płytce jest biblioteczny Hirose pod ten numer.

## Elektryka

| Wielkość | Wartość |
| --- | --- |
| Impedancja | 50 Ω |
| Częstotliwość | DC do 6 GHz |
| Rezystancja styku, środek | 20 mΩ maks., pomiar do 10 mA |
| Rezystancja styku, ekran | 10 mΩ maks. |
| Izolacja | 500 MΩ min, 100 V DC |
| Wytrzymałość | 200 V AC, 1 minuta |
| VSWR, wtyk U.FL-LP-066, kabel Ø 1,13 mm | 1,3 do 3 GHz, 1,4 od 3 GHz do 6 GHz |
| VSWR, wtyk U.FL-LP-040, kabel Ø 0,81 mm | 1,3 do 3 GHz, 1,35 od 3 GHz do 6 GHz |
| Trwałość | 30 cykli |
| Praca | −40 °C do +90 °C, wilgotność do 90 % RH |
| Składowanie | −30 °C do +70 °C, wilgotność do 90 % RH |

VSWR w tabeli jest zmierzony na zestawie gniazdo plus wtyk plus kabel z kolumny, układem pomiarowym z katalogu. Antena N2420 ma własny VSWR 2:1. To są dwie różne liczby.

(10) w numerze to kod opakowania z tabeli zamówienia katalogu, przy której stoi też „reel, 2500 sztuk” w tej samej linijce wydruku. Przy zamówieniu liczy się pełny numer U.FL-R-SMT-1(10), nie gołe U.FL-R-SMT-1, jeśli rolka ma być tą z LCSC.
