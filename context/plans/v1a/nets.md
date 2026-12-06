# Szerokości sieci szerszych niż 0,2 mm

Standard sygnałowy to **0,2 mm**. Poniżej są tylko sieci, które mają być szersze. Miedź zewnętrzna 35 µm, zapas na wzrost temperatury rzędu 10 °C. Przy padzie węższym niż ta szerokość ostatni odcinek to szyjka podana w uwagach.

| Sieć w KiCad | W planie | Szerokość | Prąd | Prowadzenie |
|---|---|---|---|---|
| `Net-(D1-VBUS)` | `/VBUS` | 0,8 mm | do 1,5 A | J1 (A4/B9 i A9/B4) → FB1.1. Na landzie VBUS szyjka 0,6 mm, bo pad ma 0,6 mm i 0,2 mm odstępu od GND |
| `/VBUS_FILT` | `/VBUS_FILT` | 0,8 mm | do 1,5 A | FB1.2 → U3.1, U3.24, C1, C_VBUS. Przy TQFN szyjka 0,35 mm |
| `/PMID` | `/PMID` | 0,8 mm | do 1,5 A | Tylko U3.23 → C_PMID, bez przelotek. Szyjka 0,35 mm |
| `/SW` | `/SW` | 0,8 mm | do ok. 2 A | Krótko U3.19/20 → L4. Mała powierzchnia miedzi. Szyjka 0,35 mm. Odczep do C_BTST zostaje 0,2 mm |
| `/SYS` | `/SYS` | 0,8 mm | do ok. 2 A | L4.2 → U3.15/16 i C_SYS. Szyjka 0,35 mm przy TQFN |
| `/SYS` | `/SYS` | 0,4 mm | ≤ 350 mA | Od U3 do J3. Ta gałąź niesie tylko prąd systemu |
| `/BAT_CELL` | `/BAT_CELL` | 0,4 mm | do 960 mA | J2.1 → U3.13/14 i C_BAT. Szyjka 0,35 mm. Odczep do R7 zostaje 0,2 mm. J12.1 tylko krótkim mostkiem przy J2, tą samą klasą; nie ciągnąć drugiej pętli ładowania |
| `Net-(J3-Pin_2)` | `/VIN_LDO` | 0,4 mm | ≤ 350 mA | J3.2 → U4.4, U4.3 i C4. Przy XDFN szyjka 0,25 mm |
| `+3V3` | `+3V3` | 0,4 mm | szczyt ~350 mA | U4.1 → C5 i piny zasilania. Przy padach QFN U1 szyjka 0,25 mm. Długi odcinek to strefa na In2, nie ścieżka przez płytkę |

GND to strefa na In1, nie ścieżka. `/REGN`, `/BTST`, `/BAT_NTC`, kwarc i reszta sygnałów zostają przy 0,2 mm. Szerokości 50 Ω i 90 Ω nie są w tej tabeli — zależą od stackupu JLCPCB.
