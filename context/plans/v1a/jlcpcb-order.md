# Zamówienie JLCPCB — co zaznaczyć

Lista pod zamówienie z 2026-10-19. Dwa osobne zamówienia: płytka główna z montażem i płytka złącza bez montażu.

Kontrola impedancji i stos JLC04161H-3313 są w [review-5.md](review-5.md) punkcie 11 jako wariant pod badanie RED. Przy tym zamówieniu ich nie zaznaczać: dopłata jest porównywalna z ceną płytek, a ścieżka antenowa 0,16 mm na zwykłym prepregu ma około 67 Ω zamiast 50 Ω (strata niedopasowania około 0,1 dB).

## 1. Płytka główna — PCB

Gerber z `longfred-v1a`. Obrys z pliku to 144,1 × 35,0 mm. Jeśli formularz wpisze inny wymiar, popraw go na ten z podglądu Gerbera.

| Pole | Zaznacz |
|------|---------|
| Base Material | FR-4 |
| Layers | 4 |
| Thickness | 1.6 mm |
| Dimensions | z Gerbera, 144,1 × 35,0 mm |
| PCB Color | dowolny |
| Silkscreen | biały, jeśli maska nie jest biała |
| Surface Finish | ENIG |
| Outer Copper Weight | 1 oz |
| Inner Copper Weight | 0.5 oz |
| Impedance Control | No |
| Layer Stackup | nie wybierać. Bez kontroli impedancji formularz i tak nie da JLC04161H-3313 |
| Via Covering | Tented |
| Gold Fingers | No |
| Castellated Holes | No |
| Edge Plating | No |
| Different Design | 1 |
| Delivery Format | Single PCB |

Via Covering **Tented** zgadza się z maską w pliku: przelotki zakryte z obu stron. **Epoxy Filled & Capped** zostaw wyłączone. To dopłata, a otwarte przelotki 0,2 mm w padach termicznych U1 i U3 JLCPCB zwykle przyjmuje.

## 2. Płytka główna — montaż

| Pole | Zaznacz |
|------|---------|
| PCB Assembly | Yes |
| PCBA Type | Standard |
| Assembly Side | Both sides |
| Edge Rails | Added by JLCPCB |
| Rail edges | tylko górna i dolna (dłuższe krawędzie) |
| Tooling holes / Fiducials | Added by JLCPCB |
| Confirm Parts Placement | Yes, po sprawdzeniu podglądu |
| BOM | kolumny Designator, Comment, Footprint, LCSC Part # |

**PCBA Type = Economic** nie przejdzie: QFN 0,4 mm, elementy 0201 i montaż z obu stron idą jako Standard.

W uwagach, po angielsku:

```
J1 overhangs the left board edge by 0.5 mm intentionally. Please add rails only on the top and bottom edges, not on the left edge.
```

Przy podglądzie DFM sprawdź, że ramka nie wchodzi na J1.

Części, których w podglądzie montażu ma nie być (są wyłączone z BOM i z pliku pozycji):

| Ref | Co z tym |
|-----|----------|
| D3 | dioda 3 mm, lutowanie ręczne |
| SW15 | enkoder Alps EC11, lutowanie ręczne |
| J5, J7, J8 | goldpiny, lutowanie ręczne |
| J9 | otwory pod moduł Waveshare, bez części |
| C16 | DNP |
| TP1–TP6 | pady testowe, bez części |
| JP1–JP4 | zworki z miedzi na płytce, bez części |

J1 w BOM to C5184243 (USB4105-GF-A-120).

## 3. Płytka złącza — tylko PCB

Osobny projekt `connector`. 17,3 × 16,3 mm, bez montażu.

| Pole | Zaznacz |
|------|---------|
| Base Material | FR-4 |
| Layers | 2 |
| Thickness | 1.6 mm |
| Dimensions | z Gerbera, 17,3 × 16,3 mm |
| PCB Color | dowolny |
| Surface Finish | LeadFree HASL |
| Copper Weight | 1 oz |
| Impedance Control | No |
| Via Covering | Tented |
| PCB Assembly | No |
| Gold Fingers, castellated, edge plating | No |

Na tej płytce nie ma drobnego rastra. ENIG nie jest potrzebne. RoHS spełnia HASL bezołowiowy.
