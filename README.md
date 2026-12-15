# Droga Mleczna 3D

Interaktywna, trójwymiarowa wersja shadera Drogi Mlecznej (WebGL2): wolumetryczny dysk z pyłem, zgrubienie centralne, gwiazdy jako punkty i proceduralny detal przy zbliżeniu.

Sterowanie: przeciąganie myszą — obrót, kółko — bliżej/dalej, prawy przycisk (lub Shift + przeciąganie) — przesuwanie, WSAD — lot, Q/E — dół/góra, Shift — szybciej, 1 — widok ogólny, 2 — okolice Słońca, R — reset. Na dotyku: jeden palec obraca, dwa palce przybliżają i przesuwają.

## Model struktury

Mapa 2D daje jasność i kolor „z góry”; trzeci wymiar dobrany według pomiarów:

- dysk cienki: wysokość skali ~0,3 kpc, rośnie na zewnątrz (flara); dysk gruby ~0,9 kpc, ~12% gęstości powierzchniowej (Bland-Hawthorn & Gerhard 2016),
- młode gwiazdy i obszary HII: ~75–90 pc; pył: ~90 pc, z flarą — z boku tworzy ciemny pas w płaszczyźnie,
- zgrubienie centralne typu boxy/peanut („orzeszek”, kształt X) wzdłuż poprzeczki: płaty do ~0,65 kpc nad płaszczyzną (Ciambur i in. 2017), długa poprzeczka cienka ~0,2 kpc (Wegg i in. 2015),
- zewnętrzny warp dysku od ~10,7 kpc, silniejszy dla gazu i pyłu (Gaia EDR3), ~150 gromad kulistych w halo (gęstość ~ r^-3,5).

Uwaga: na mapie Budassiego poprzeczka leży ok. 41° od linii Słońce–centrum (nowsze pomiary: 27–33°); mapy nie obracano.

Wersja 2D: https://nosferathoo.github.io/droga-mleczna/

Na podstawie mapy „Milky Way and close satellites” autorstwa Pablo Carlosa Budassiego (CC BY 4.0):
https://commons.wikimedia.org/wiki/File:Milky_Way_and_close_satellites_top_view_ENG.png
