# Review 12 — położenie elementów longfred-v1a przed zamówieniem

Lista do odhaczania na podglądzie montażu JLCPCB. Kratka jest pusta: zamień `[ ]` na `[x]`, gdy położenie się zgadza.

Źródło: płytka [longfred-v1a](../../longfred-v1a/longfred-v1a/) otwarta w KiCadzie 10.0.6, 2026-11-17. Kąt CPL jest z `jlc-cpl` i [longfred-v1a.yaml](../../tools/jlc-cpl/longfred-v1a.yaml) oraz bazy kicad-jlcpcb-tools. W montażu jest 120 elementów. Sześć fiducjali jest w pliku pozycji KiCada i odpada przy zapisie pięciu kolumn CPL.

X i Y są w milimetrach płytki, Y rośnie w dół, tak jak w pcbnew. Kąt KiCad to obrót footprintu. Kąt CPL to liczba, którą dostaje JLCPCB. Przesunięcia środka są w osiach pliku pozycji: X w prawo, Y w górę.

Podgląd wierzchu ma te same strony co płytka. Podgląd spodu jest odbity lewo–prawo: lewa strona rysunku to prawa strona płytki, góra zostaje górą.

Przy układach, diodzie, kwarcu, tranzystorach i joysticku ostatnia kolumna mówi, gdzie leży pin 1. Przy cewkach, rezystorach i kondensatorach polaryzacji nie ma. Przy przyciskach TS010 obrót o 180° trafia w te same pady.

## Wierzch

### Układy, tranzystory, diody i kwarc

|     | Oznaczenie | Wartość          | LCSC     | X     | Y     | Kąt KiCad | Kąt CPL | Pin 1 na podglądzie                                       |
| --- | ---------- | ---------------- | -------- | ----: | ----: | --------: | ------: | --------------------------------------------------------- |
| [x] | D1         | USBLC6-2SC6      | C7519    | 32,60 | 41,50 | 0°        | 270°    | góra lewej kolumny, USB D−. Baza SOT-23 −90°              |
| [x] | D2         | STAT             | C74339   | 39,90 | 42,20 | 0°        | 0°      | katoda po lewej, anoda po prawej                          |
| [x] | U1         | ESP32-C6         | C5364646 | 61,98 | 48,60 | 0°        | 0°      | lewy górny, antena. Korekta lokalna 0° gasi bazę QFN 270° |
| [x] | U2         | GD25Q64ESIGR     | C2831359 | 74,41 | 48,37 | 0°        | 270°    | lewy górny. Baza SOIC 270°                                |
| [x] | U3         | SGM41511         | C699848  | 46,50 | 43,00 | 0°        | 0°      | lewy górny, VBUS                                          |
| [x] | U4         | NCV8177BMX330TCG | C604053  | 52,47 | 47,50 | 180°      | 90°     | prawy dolny, wyjście +3V3. Korekta lokalna −90°           |
| [x] | U6         | TCA9555          | C465732  | 91,60 | 46,50 | 0°        | 270°    | lewy górny. Baza TSSOP 270°                               |
| [x] | Y1         | 40MHz            | C255942  | 61,60 | 39,50 | 0°        | 0°      | lewy dolny                                                |

### Złącza

|     | Oznaczenie | Wartość          | LCSC      | X      | Y     | Kąt KiCad | Kąt CPL | Pin 1 na podglądzie                                                           |
| --- | ---------- | ---------------- | --------- | -----: | ----: | --------: | ------: | ----------------------------------------------------------------------------- |
| [x] | J1         | USB4105-GF-A-120 | C5184243  | 25,75  | 41,00 | −90°      | −90°    | środek +1,24 mm w osi X. Korpus 0,5 mm za lewą krawędzią                      |
| [x] | J2         | BAT              | C293630   | 26,50  | 52,90 | 90°       | 90°     | środek −1,09 mm w osi X                                                       |
| [x] | J3         | ROCKER           | C18077718 | 51,50  | 54,00 | 90°       | 90°     | pin 1 po lewej, SW_IN. Środek −0,66 mm w osi X. Korekta 0° gasi bazę JST 180° |
| [x] | J4         | u.FL             | C88373    | 48,40  | 26,50 | 90°       | 90°     | środek −0,5 mm w osi Y pliku pozycji (Y w górę)                               |
| [x] | J10        | J_OLED           | C324727   | 148,40 | 42,10 | −90°      | −90°    | pad 1 na dole korpusu, y = 49,35. Środek −1,34 mm w osi X                     |

### Cewki

|     | Oznaczenie | Wartość | LCSC    | X     | Y     | Kąt KiCad | Kąt CPL | Pin 1 na podglądzie |
| --- | ---------- | ------- | ------- | ----: | ----: | --------: | ------: | ------------------- |
| [x] | FB1        | Ferrite | C44361  | 33,26 | 35,50 | 0°        | 0°      | brak polaryzacji    |
| [x] | L1         | 2.4nH   | C98042  | 57,40 | 44,80 | 90°       | 90°     | brak polaryzacji    |
| [x] | L2         | 24nH    | C74301  | 60,50 | 43,50 | −90°      | −90°    | brak polaryzacji    |
| [x] | L3         | 0R      | C106228 | 57,50 | 39,80 | 90°       | 90°     | brak polaryzacji    |
| [x] | L4         | 1uH     | C97029  | 50,30 | 40,10 | −90°      | −90°    | brak polaryzacji    |

### Rezystory i kondensatory

| | Oznaczenie | Wartość | LCSC | X | Y | Kąt KiCad | Kąt CPL | Pin 1 na podglądzie |
|---|---|---|---|---:|---:|---:|---:|---|
| [x] | C1 | 100nF | C1525 | 33,50 | 34,00 | 0° | 0° | brak polaryzacji |
| [x] | C2 | 1uF | C5673 | 42,40 | 41,50 | 0° | 0° | brak polaryzacji |
| [x] | C3 | 10uF | C17024 | 38,70 | 49,30 | 0° | 0° | brak polaryzacji |
| [x] | C4 | 4.7uF | C98195 | 51,20 | 49,50 | 180° | 180° | brak polaryzacji |
| [x] | C5 | 10uF | C17024 | 55,20 | 46,60 | 180° | 180° | brak polaryzacji |
| [x] | C6 | 100nF | C1525 | 55,70 | 48,60 | 180° | 180° | brak polaryzacji |
| [x] | C7 | 15pF | C1548 | 61,00 | 42,10 | 180° | 180° | brak polaryzacji |
| [x] | C8 | 15pF | C1548 | 59,50 | 43,20 | −90° | −90° | brak polaryzacji |
| [x] | C9 | 100nF | C1525 | 80,50 | 47,00 | 0° | 0° | brak polaryzacji |
| [x] | C10 | 100nF | C1525 | 65,70 | 46,70 | 90° | 90° | brak polaryzacji |
| [x] | C11 | 1uF | C52923 | 55,60 | 44,60 | 90° | 90° | brak polaryzacji |
| [x] | C12 | 1uF | C52923 | 68,00 | 50,20 | 0° | 0° | brak polaryzacji |
| [x] | C13 | 100nF | C1525 | 56,70 | 56,90 | −90° | −90° | brak polaryzacji |
| [x] | C14 | 1.5pF | C85897 | 58,10 | 46,10 | 180° | 180° | brak polaryzacji |
| [x] | C15 | 1.5pF | C85897 | 57,20 | 43,00 | 180° | 180° | brak polaryzacji |
| [x] | C17 | 100nF | C1525 | 58,40 | 44,20 | 90° | 90° | brak polaryzacji |
| [x] | C18 | 10nF | C15195 | 136,00 | 33,90 | 180° | 180° | brak polaryzacji |
| [x] | C19 | 10nF | C15195 | 137,00 | 47,80 | −90° | −90° | brak polaryzacji |
| [x] | C20 | 10nF | C15195 | 118,20 | 46,50 | 90° | 90° | brak polaryzacji |
| [x] | C21 | 22uF | C29277 | 44,40 | 39,50 | 0° | 0° | brak polaryzacji |
| [x] | C22 | 22uF | C29277 | 50,60 | 43,10 | 180° | 180° | brak polaryzacji |
| [x] | C23 | 4.7uF | C1705 | 47,00 | 36,90 | −90° | −90° | brak polaryzacji |
| [x] | C24 | 47nF | C77017 | 48,00 | 39,00 | 0° | 0° | brak polaryzacji |
| [x] | C25 | 22uF | C29277 | 51,20 | 45,20 | 180° | 180° | brak polaryzacji |
| [x] | C27 | 100nF | C1525 | 94,40 | 41,50 | 0° | 0° | brak polaryzacji |
| [x] | C29 | 1uF | C5673 | 151,40 | 49,70 | −90° | −90° | brak polaryzacji |
| [x] | C30 | 1uF | C5673 | 153,20 | 51,80 | −90° | −90° | brak polaryzacji |
| [x] | C31 | 1uF | C5673 | 150,80 | 35,20 | 180° | 180° | brak polaryzacji |
| [x] | C32 | 4.7uF | C1705 | 150,80 | 46,90 | 180° | 180° | brak polaryzacji |
| [x] | C33 | 1uF | C5673 | 150,80 | 44,40 | 180° | 180° | brak polaryzacji |
| [x] | C34 | 4.7uF | C98195 | 151,00 | 37,00 | 180° | 180° | brak polaryzacji |
| [x] | C35 | 100nF | C1525 | 150,30 | 45,70 | 180° | 180° | brak polaryzacji |
| [x] | C36 | 1uF | C5673 | 150,80 | 33,70 | 180° | 180° | brak polaryzacji |
| [x] | R1 | 5.1k | C25905 | 34,30 | 37,30 | 180° | 180° | brak polaryzacji |
| [x] | R2 | 5.1k | C25905 | 33,60 | 45,90 | 0° | 0° | brak polaryzacji |
| [x] | R3 | 22 | C25092 | 33,90 | 43,70 | 0° | 0° | brak polaryzacji |
| [x] | R4 | 22 | C25092 | 34,30 | 39,30 | 0° | 0° | brak polaryzacji |
| [x] | R6 | 2.2k | C25879 | 40,30 | 43,60 | 90° | 90° | brak polaryzacji |
| [x] | R7 | 442k | C5101 | 34,00 | 57,50 | 180° | 180° | brak polaryzacji |
| [x] | R8 | 160k | C25757 | 55,70 | 56,90 | −90° | −90° | brak polaryzacji |
| [x] | R17 | 2.2k | C25879 | 42,50 | 45,40 | 180° | 180° | brak polaryzacji |
| [x] | R18 | 2.2k | C25879 | 42,40 | 46,50 | 0° | 0° | brak polaryzacji |
| [x] | R19 | 10k | C25744 | 54,60 | 44,60 | 90° | 90° | brak polaryzacji |
| [x] | R20 | 10k | C25744 | 61,80 | 54,40 | −90° | −90° | brak polaryzacji |
| [x] | R22 | 10k | C25744 | 87,00 | 44,10 | −90° | −90° | brak polaryzacji |
| [x] | R23 | 0 | C17168 | 68,80 | 46,50 | 0° | 0° | brak polaryzacji |
| [x] | R24 | 0 | C17168 | 68,80 | 47,50 | 0° | 0° | brak polaryzacji |
| [x] | R25 | 0 | C17168 | 68,20 | 52,10 | 0° | 0° | brak polaryzacji |
| [x] | R26 | 0 | C17168 | 80,50 | 49,00 | 180° | 180° | brak polaryzacji |
| [x] | R27 | 0 | C17168 | 80,50 | 50,00 | 180° | 180° | brak polaryzacji |
| [x] | R28 | 0 | C17168 | 80,50 | 51,00 | 180° | 180° | brak polaryzacji |
| [x] | R29 | 10k | C25744 | 80,50 | 48,00 | 0° | 0° | brak polaryzacji |
| [x] | R32 | 10k | C25744 | 60,40 | 54,00 | 90° | 90° | brak polaryzacji |
| [x] | R33 | 100 | C25076 | 135,60 | 35,40 | 90° | 90° | brak polaryzacji |
| [x] | R34 | 100 | C25076 | 136,00 | 46,90 | −90° | −90° | brak polaryzacji |
| [x] | R35 | 100 | C25076 | 119,20 | 46,50 | −90° | −90° | brak polaryzacji |
| [x] | R36 | 100k | C25741 | 42,30 | 43,80 | 0° | 0° | brak polaryzacji |
| [x] | R38 | 10k | C25744 | 63,20 | 54,60 | 90° | 90° | brak polaryzacji |
| [x] | R40 | 10k | C25744 | 34,30 | 38,30 | 0° | 0° | brak polaryzacji |
| [x] | R41 | 10k | C25744 | 32,90 | 46,90 | 0° | 0° | brak polaryzacji |
| [x] | R43 | 442k | C5101 | 150,30 | 38,50 | 0° | 0° | brak polaryzacji |
| [x] | R44 | 10k | C25744 | 150,30 | 43,10 | 0° | 0° | brak polaryzacji |
| [x] | R45 | 10k | C25744 | 150,30 | 42,10 | 0° | 0° | brak polaryzacji |
| [x] | R53 | 442k | C5101 | 44,50 | 54,10 | −90° | −90° | brak polaryzacji |
| [x] | R54 | 100k | C25741 | 46,70 | 55,10 | 0° | 0° | brak polaryzacji |
| [x] | R55 | 160k | C25757 | 44,50 | 56,00 | −90° | −90° | brak polaryzacji |
| [x] | RT1 | 9.31k | C270572 | 43,10 | 49,20 | 180° | 180° | brak polaryzacji |
| [x] | RT2 | 442k | C5101 | 45,00 | 49,20 | 0° | 0° | brak polaryzacji |
| [x] | RT3 | 10k | C77131 | 37,40 | 58,10 | 0° | 0° | brak polaryzacji |

## Spód

### Układy, tranzystory, diody i kwarc

|     | Oznaczenie | Wartość        | LCSC     | X     | Y     | Kąt KiCad | Kąt CPL | Pin 1 na podglądzie                                                                                    |
| --- | ---------- | -------------- | -------- | ----: | ----: | --------: | ------: | ------------------------------------------------------------------------------------------------------ |
| [x] | Q1         | AO3401A        | C15127   | 43,90 | 57,10 | 180°      | 180°    | na płytce góra pary, bramka. Na podglądzie: lewa strona, góra. Korekta lokalna −180°                   |
| [x] | Q2         | BC857B         | C59205   | 30,00 | 52,80 | 180°      | 180°    | na płytce góra pary, baza. Na podglądzie: lewa strona, góra. Korekta lokalna −180°                     |
| [x] | Q3         | BC857B         | C59205   | 27,20 | 55,90 | −90°      | 90°     | na płytce lewy pad górnej pary, baza. Na podglądzie: prawy pad u góry. Korekta lokalna −180°           |
| [x] | Q4         | BC847B         | C57668   | 26,60 | 51,10 | −90°      | 90°     | na płytce lewy pad górnej pary, baza. Na podglądzie: prawy pad u góry. Korekta lokalna −180°           |
| [x] | U5         | TCA9555        | C465732  | 61,21 | 29,90 | 0°        | 90°     | na płytce lewy dół, MCP_INTA. Na podglądzie spodu: prawa strona, dół. Baza TSSOP 270°                  |
| [x] | U7         | TLV75801PDBVR  | C2877852 | 51,90 | 56,10 | 0°        | 0°      | na płytce dół strony z trzema nóżkami, AAA_IN. Na podglądzie: prawa strona, dół. Korekta lokalna −180° |
| [x] | U8         | XC61CC3002MR-G | C2456347 | 39,20 | 56,50 | 180°      | 270°    | na płytce góra pary, AAA_EN. Na podglądzie: lewa strona, góra. Baza SOT-23 −90°                        |

### Joystick

| | Oznaczenie | Wartość | LCSC | X | Y | Kąt KiCad | Kąt CPL | Pin 1 na podglądzie |
|---|---|---|---|---:|---:|---:|---:|---|
| [x] | J6 | JOY | C2858290 | 104,10 | 31,60 | 180° | 180° | pin 1 to JOY_U: na płytce dół prawej kolumny. Na podglądzie spodu lewa kolumna, dół. Korekta lokalna +180° |

**Uwaga 2026-12-05:** to sprawdzenie łapie obrót, nie lustro. Footprint J6 miał numerację padów odbitą względem części i na zmontowanych płytkach kolumny są zamienione. Szczegóły w [components.md](components.md) §J6.

### Przyciski

| | Oznaczenie | Wartość | LCSC | X | Y | Kąt KiCad | Kąt CPL | Pin 1 na podglądzie |
|---|---|---|---|---:|---:|---:|---:|---|
| [x] | SW1 | F0 | C22392222 | 90,00 | 52,70 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW2 | F1 | C22392222 | 90,00 | 41,60 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW3 | F2 | C22392222 | 90,10 | 30,80 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW4 | F3 | C22392222 | 80,50 | 52,70 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW5 | F4 | C22392222 | 80,50 | 41,60 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW6 | F5 | C22392222 | 80,50 | 30,70 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW7 | F6 | C22392222 | 71,00 | 52,70 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW8 | F7 | C22392222 | 71,00 | 41,60 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW9 | F8 | C22392222 | 71,00 | 30,70 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW10 | Shift1 | C22392222 | 46,80 | 50,70 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW11 | Shift2 | C22392222 | 46,80 | 34,10 | 0° | 180° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW12 | EStop | C22392222 | 122,40 | 53,80 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW13 | Menu | C22392222 | 36,00 | 29,30 | 180° | 0° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |
| [x] | SW14 | Back | C22392222 | 101,60 | 53,70 | −90° | −90° | wyprowadzenia wzdłuż dłuższych padów; 180° nic nie zmienia |

### Rezystory i kondensatory

| | Oznaczenie | Wartość | LCSC | X | Y | Kąt KiCad | Kąt CPL | Pin 1 na podglądzie |
|---|---|---|---|---:|---:|---:|---:|---|
| [x] | C26 | 100nF | C1525 | 66,10 | 33,20 | 180° | 0° | brak polaryzacji |
| [x] | C37 | 1uF | C5673 | 47,50 | 57,70 | 0° | 180° | brak polaryzacji |
| [x] | C38 | 1uF | C5673 | 55,50 | 56,90 | 0° | 180° | brak polaryzacji |
| [x] | R42 | 10k | C25744 | 114,00 | 55,79 | 90° | 90° | brak polaryzacji |
| [x] | R46 | 2.2k | C25879 | 31,40 | 50,60 | 0° | 180° | brak polaryzacji |
| [x] | R47 | 2.2k | C25879 | 32,10 | 56,20 | 0° | 180° | brak polaryzacji |
| [x] | R48 | 10k | C25744 | 27,20 | 47,40 | 180° | 0° | brak polaryzacji |
| [x] | R49 | 10k | C25744 | 32,00 | 55,20 | 0° | 180° | brak polaryzacji |
| [x] | R50 | 100k | C25741 | 24,50 | 56,40 | 90° | 90° | brak polaryzacji |
| [x] | R51 | 442k | C5101 | 26,20 | 48,40 | 0° | 180° | brak polaryzacji |
| [x] | R52 | 100k | C25741 | 46,80 | 56,00 | 0° | 180° | brak polaryzacji |

## Poza montażem JLCPCB

Tych pozycji nie ma w pliku dla JLCPCB. Kratka oznacza, że na podglądzie montażu ich nie ma.

|     | Oznaczenie | Co to jest                 | Strona  | X      | Y     | Dlaczego nie ma montażu                      |
| --- | ---------- | -------------------------- | ------- | -----: | ----: | -------------------------------------------- |
| [x] | C16        | kondensator DNP            | wierzch | 57,20  | 43,70 | DNP, wyłączony z BOM i z pliku pozycji       |
| [x] | D3         | dioda LED 3 mm             | spód    | 38,64  | 52,30 | lutowanie ręczne                             |
| [x] | SW15       | enkoder Alps EC11          | spód    | 135,65 | 39,25 | lutowanie ręczne                             |
| [x] | SW17       | przycisk Reset, TS010      | wierzch | 38,90  | 28,30 | DNP                                          |
| [x] | J5         | goldpiny wyświetlacza      | wierzch | 122,22 | 30,48 | lutowanie ręczne                             |
| [x] | J7         | goldpiny 1×5               | wierzch | 115,80 | 35,30 | lutowanie ręczne                             |
| [x] | J8         | goldpiny DIR               | wierzch | 101,50 | 42,10 | lutowanie ręczne                             |
| [x] | J9         | otwory modułu Waveshare    | spód    | 151,50 | 41,50 | bez części                                   |
| [x] | J12        | BAT_DNP                    | wierzch | 24,16  | 33,40 | DNP                                          |
| [x] | J13        | goldpiny AAA               | wierzch | 42,20  | 51,73 | lutowanie ręczne                             |
| [x] | JP1        | zworka BS1                 | wierzch | 145,60 | 53,60 | miedź na płytce, bez części                  |
| [x] | JP2        | zworka D0                  | wierzch | 151,70 | 29,60 | miedź na płytce, bez części                  |
| [x] | JP3        | zworka D1                  | wierzch | 145,90 | 29,80 | miedź na płytce, bez części                  |
| [x] | JP4        | zworka D2                  | wierzch | 155,20 | 40,30 | miedź na płytce, bez części                  |
| [x] | JP5        | zworka                     | wierzch | 45,80  | 47,10 | miedź na płytce, bez części                  |
| [x] | JP6        | zworka                     | wierzch | 46,30  | 52,30 | miedź na płytce, bez części                  |
| [x] | JP7        | zworka                     | wierzch | 33,80  | 55,70 | miedź na płytce, bez części                  |
| [x] | TP1        | punkt U0TXD                | wierzch | 71,20  | 42,00 | pad testowy                                  |
| [x] | TP2        | punkt U0RXD                | wierzch | 67,00  | 41,40 | pad testowy                                  |
| [x] | TP3        | punkt BOOT                 | wierzch | 76,00  | 54,30 | pad testowy                                  |
| [x] | TP4        | punkt nQON                 | spód    | 50,40  | 42,80 | pad testowy                                  |
| [x] | H1         | otwór M3                   | wierzch | 128,90 | 53,30 | otwór montażowy                              |
| [x] | H3         | otwór pod dźwignię MTS-102 | wierzch | 109,00 | 43,70 | otwór, bez części                            |
| [x] | H4         | otwór M3                   | wierzch | 28,10  | 28,10 | otwór montażowy                              |
| [x] | FP1        | fiducial                   | wierzch | 23,80  | 26,10 | zostaje w pliku pozycji KiCada, odpada z CPL |
| [x] | FP2        | fiducial                   | wierzch | 163,90 | 57,30 | zostaje w pliku pozycji KiCada, odpada z CPL |
| [x] | FP3        | fiducial                   | wierzch | 163,80 | 26,40 | zostaje w pliku pozycji KiCada, odpada z CPL |
| [x] | FP4        | fiducial                   | spód    | 23,80  | 26,10 | zostaje w pliku pozycji KiCada, odpada z CPL |
| [x] | FP5        | fiducial                   | spód    | 163,90 | 57,30 | zostaje w pliku pozycji KiCada, odpada z CPL |
| [x] | FP6        | fiducial                   | spód    | 163,80 | 26,40 | zostaje w pliku pozycji KiCada, odpada z CPL |
