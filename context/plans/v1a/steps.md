1. Dokończ rozstawienie. To jest teraz. Najpierw sieć antenowa C14, L1, C15, C16 i L3 przy pinie 1 ESP32, a u.FL zostaw na końcu płytki. Potem kwarc z C7, C8 i L2. Potem drobnica ładowarki przy U3 i L4. Na końcu kondensatory 100 nF przy pinach zasilania U1, U2, U5 i U6. Reszta rezystorów wchodzi obok swoich układów, nie w osobnej grupie poza obrysem.

2. Otwory i fiducjały. H1, H4 i tuleja H5 pod MTS-103. Po trzy fiducjały na F.Cu i na B.Cu. Keepout przy u.FL jest tylko mechaniczny: bez obcych footprintów, ścieżek i przelotek. Masa pod linią 50 Ω zostaje.

3. Wylewki. Dopiero gdy wszystko już leży na płytce. In1 to strefa GND, In2 to strefa +3V3. Po wylaniu wypełnij strefy. Ścieżek na tych warstwach nie prowadzisz.

4. Ścieżki. Najpierw linia 50 Ω od sieci antenowej do u.FL i para USB 90 Ω. Potem zasilanie, na końcu reszta. Szerokości 50 Ω i 90 Ω zależą od dielektryków stackupu JLCPCB. Bez tych grubości ich nie zgaduj. Po ścieżkach jeszcze raz wypełnij strefy.

5. DRC. Doprowadź go do zera. To jest kontrola przed produkcją, nie osobny rysunek.

Soldermaski nie rysujesz. Otwory w masce biorą się z padów footprintów. Gerber maski (F.Mask i B.Mask) powstaje przy eksporcie, razem z miedzią, wierceniem i pastą do szablonu. To jest etap plików dla JLCPCB, po DRC.
