# Droga Mleczna 3D

Interaktywna, trójwymiarowa Droga Mleczna (WebGL2) jako w pełni proceduralny shader wolumetryczny: bez gotowych obrazków, gęstość gwiazd, gazu i pyłu jest liczona w każdym punkcie przestrzeni (szum 3D), a promień całkuje emisję i pochłanianie.

Sterowanie: przeciąganie myszą — obrót, kółko — bliżej/dalej, prawy przycisk (lub Shift + przeciąganie) — przesuwanie, WSAD — lot, Q/E — dół/góra, Shift — szybciej, 1 — widok ogólny, 2 — okolice Słońca, R — reset. Na dotyku: jeden palec obraca, dwa palce przybliżają i przesuwają.

## Model struktury

Przebieg ramion spiralnych opisany parametrycznie (węzły co 30° po kącie) według mapy Budassiego i liczony na GPU przy starcie; cała reszta jest bryłą 3D:

- dysk cienki: wysokość skali ~0,3 kpc, rośnie na zewnątrz (flara); dysk gruby ~0,9 kpc, ~12% gęstości powierzchniowej (Bland-Hawthorn & Gerhard 2016),
- młode gwiazdy w ramionach (grudkowate, szum 3D) i obszary HII: ~75–90 pc; pył: ~90 pc, z flarą, porwany na włókna — z boku tworzy ciemny pas w płaszczyźnie,
- zgrubienie centralne typu boxy/peanut („orzeszek”, kształt X) wzdłuż poprzeczki: płaty do ~0,65 kpc nad płaszczyzną (Ciambur i in. 2017), długa poprzeczka cienka ~0,2 kpc (Wegg i in. 2015),
- zewnętrzny warp dysku od ~10,7 kpc, silniejszy dla gazu i pyłu (Gaia EDR3), ~150 gromad kulistych w halo (gęstość ~ r^-3,5).

Detal: gładki szum 3D z płynnym poziomem szczegółu (oktawy dochodzą przy zbliżaniu), lekko ścięty wzdłuż spirali; mgławice HII i gromady jako prawdziwe obiekty w przestrzeni; lokalne pole gwiazd generowane na GPU wokół kamery. Obraz jest renderowany progresywnie z celem 60 kl./s: w ruchu z mniejszą liczbą kroków i w rozdzielczości dobieranej do czasu klatki; po zatrzymaniu w pełnej rozdzielczości i jakości, ale każda klatka jest liczona w kilku–kilkudziesięciu przebiegach z przeplotem (każdy ok. 10 ms), więc sterowanie nie traci płynności. Po uśrednieniu 64 klatek renderowanie się zatrzymuje.

Uwaga: na mapie Budassiego poprzeczka leży ok. 41° od linii Słońce–centrum (nowsze pomiary: 27–33°); układu nie obracano.

Wersja 2D: https://nosferathoo.github.io/droga-mleczna/

Układ ramion wzorowany na mapie „Milky Way and close satellites” autorstwa Pablo Carlosa Budassiego (CC BY 4.0):
https://commons.wikimedia.org/wiki/File:Milky_Way_and_close_satellites_top_view_ENG.png
