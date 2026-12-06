# STM32U5A5VJT6

MCU longfred-v1b, **U1**. Cortex-M33 160 MHz, 4 MB flash, 2,5 MB SRAM, USB OTG_HS z PHY w czipie. LQFP-100 14 × 14 mm, wersja bez SMPS (bez sufiksu `Q`). LCSC: [C22455480](https://www.lcsc.com/product-detail/C22455480.html).

- Karta: **DS13543 Rev 2** (lipiec 2023), 390 stron, plik `DS13543-Rev2-STM32U5Axxx.pdf`.
- Źródło pliku: kopia u dystrybutora (akizukidenshi.com/goodsaffix/stm32u5a5zj.pdf), pobrana 2026-11-21, bo st.com odrzucał połączenia automatyczne. Nagłówek i stopki to oryginał ST. Nie wiadomo, czy Rev 2 jest najnowsza — przy dostępie do st.com sprawdzić.
- SHA-256: `b5d3dd20eac5c86865dba96f00d2f3c10179cf091b3680613eb14edce6da9eed`.

Ta nota jest z 21 listopada 2026.

## Co z tego wynika dla pilota

Ustalenia użyte w [002-changes.md](../../plans/v1b/002-changes.md), ze stronami karty.

| Temat | Karta | Wniosek |
|---|---|---|
| BOOT0 | tabela pinów (s. 151): LQFP100 pin 94 = **PH3-BOOT0**; §3.7, tabela 6 (s. 32) | BOOT0 jest wyprowadzony. Gdy `nSWBOOT0 = 1`, start wybiera stan pinu PH3 → 10 kΩ do GND |
| Bootloader | §3.7 (s. 32) | USART, I²C, SPI, FDCAN albo **USB OTG_HS w trybie urządzenia (DFU)**. Piny w AN2606 — tej noty nie udało się pobrać |
| VDD11USB | tabela pinów, wiersz VDD11USB: tylko dwie obudowy BGA/WLCSP z SMPS; w kolumnie LQFP100 „–” | Na LQFP-100 pinu nie ma, nic nie podłączać |
| Zakres napięcia rdzenia | przypis 11 do tabeli trybów (s. 48): „OTG_HS is functional in voltage scaling range 1 and 2” | Firmware: przy włączonym USB zakres 1 albo 2 |
| VDDUSB, zakres ogólny | §3.9 (s. 35): 3,0–3,6 V | — |
| **VDDUSB dla OTG_HS** | tabela 153 (s. 349): **min 3,12 V**, max 3,6 V | Ostrzejsze niż 3,0 V. Szyna +3V3 przy HS nie może zejść poniżej 3,12 V |
| Prąd OTG_HS z VDDUSB | tabela 156 (s. 350): HS idle 5,8 mA, HS nadawanie 13,5 mA typ / 16 mA maks. | Mały prąd. Ferryt na VDDUSB nie jest potrzebny ze względu na pobór; decyzja 0 Ω w 002 §5.3 |
| VCAP | s. 182: **4,7 µF ±20 %** (albo 2 × 2,2 µF), ESR < 20 mΩ przy 3 MHz, **napięcie znamionowe ≥ 10 V** | Kondensator 4,7 µF / 10 V X5R/X7R, nie 6,3 V |
| OTG_HS fHCLK | tabela 153: min. 30 MHz | Bez znaczenia przy 160 MHz |

Pozostałe dokumenty ST (AN2606, AN5373, AN4879, RM0456) nie zostały pobrane — st.com i st.com.cn resetowały połączenia, strony HTML z dokumentacją nie odpowiadały (2026-11-21).
