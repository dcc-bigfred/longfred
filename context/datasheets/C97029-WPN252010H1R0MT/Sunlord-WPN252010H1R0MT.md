# WPN252010H1R0MT

Dławik mocy 1,0 µH, ekranowany, 2,5 × 2,0 × 1,0 mm. Na longfred-v1a to **L4**, między SW (piny 19/20 U3) a SYS (piny 15/16).

Producent: Sunlord. Numer fabryczny: **WPN252010H1R0MT**. Seria WPN, wykonanie H, tolerancja M = ±20 %, taśma. LCSC: [C97029](https://www.lcsc.com/product-detail/C97029.html).

- Katalog Wire Wound SMD Power Inductors, seria WPN. Stopka: rewizja 21 lipca 2016. Praca −40 °C do +125 °C razem z nagrzewaniem własnym.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Buck U3 przełącza z 1,5 MHz. Karta SGM41511 chce dławika przy pinach SW, z krótką pętlą do kondensatorów SYS. Ten wyrób jest zamknięty magnetycznie: katalog pisze, że obwód zamknięty zmniejsza strumień rozproszenia. Nieekranowany dławik w tym miejscu siedziałby kilkanaście milimetrów od sieci 2,4 GHz.

Prąd nasycenia, który wolno wpisać do rachunku, to **3,1 A** (kolumna niższa, gwarantowana). Typowo 3,5 A. Sufit IINDPM 1,5 A i szczyt cewki powyżej prądu DC mieszczą się pod 3,1 A. Liczba 3,5 A z BOM-u jest typem, nie gwarancją.

Irms gwarantowane 2,5 A, typowo 2,9 A. DCR maksymalny 76 mΩ, typowo 63 mΩ. Przy 500 mA straty w miedzi to około 20 mW. SRF minimum 46 MHz, czyli przy 1,5 MHz dławik jest jeszcze dławikiem.

## Wymiary WPN252010

Z rysunku Fig. 1 katalogu, milimetry.

| Wielkość | Wartość |
| --- | --- |
| L | 2,5 ± 0,2 |
| W | 2,0 ± 0,2 |
| H | 1,0 maks. |
| Pad | 1,65 ± 0,2 i 0,8 ± 0,2, według wiersza 252010 |

## Wiersz WPN252010H1R0MT

Indukcyjność przy 1 MHz.

| Wielkość | Maks. / gwarantowane | Typ |
| --- | --- | --- |
| L | 1,0 µH ± 20 % | — |
| DCR | 0,076 Ω | 0,063 Ω |
| SRF | minimum 46 MHz | — |
| Isat | 3,10 A | 3,50 A |
| Irms | 2,50 A | 2,90 A |

Kolumny Isat i Irms w katalogu są opisane „Max / Typ”, a liczba w „Max” jest niższa. To jest prąd gwarantowany, nie górny rozrzut. Isat to prąd, przy którym indukcyjność spada o umówiony procent z definicji w nagłówku serii.
