# Lista Drukarek
W siedzibie spejsu można znaleźć oba kategorie drukarek w zależnoźć na stan techniczny używalności. Wyróżnia się dwa rodzaje: 

**Drukarki aktywne** to drukarki stojące w Mainroomie, które zwykle nadają się do użycia bez ingerencji bądź wymagają minimalnej ingerencji (np. związanej z manualną kalibracją). Wszystkie drukarki aktywne są podłączone do serwera Opti3d w Mainroomie, który hostuje instancje octoprinta dla każdej drukarki 3D stojącej w Mainroomie. 

**Drukarki pozostałe** to drukarki obecnie nieużywane, znajdujące się w różnym stanie technicznym. Do tej kategorii najczęściej zalicza się drukarki przechodzące modernizację, wszelkiego rodzaju naprawy i konserwacje. Z perspektywy zwykłego użytkownika na te drukarki należy patrzeć jako obiekt nienadający się do drukowania. 

## Drukarki aktywne
- [XYZPrinting DaVinci 1.0a](https://github.com/hakierspejs/wiki/wiki/Miejsce%3A%3AWyposa%C5%BCenie%3A%3ADrukarka-3D-XYZprinting-da-Vinci-1.0A)
- **Creality Ender 3 (C)** (dostarczony przez weedogo)

## Drukarki pozostałe
(urządzenie najwyżej = urządzenie mające najszybszą szansę znaleźć się na liście "Drukarki aktywne")
- **Creality Ender 3 (A)** - Zainstalowana płytka SKR Mini E3 V3, drukuje przy Klipperze. Pozostała część dodania drugiego stepper motora z osią Z. 
- **Creality Ender 3 (D)** (Dostarczony przez sp7q) - Przypadkowo dokonano overwrite firmware (:( najmocniej przepraszam).
- **Creality Ender 3 (B)** - Czeka na treatment klipperowy. 
- **LulzBot Ender (AO101)** - Działa. Wymagane zaprojektowanie permanentnego mocowania dla BLTouch.
- [Accura Genius3D](https://github.com/hakierspejs/wiki/wiki/Miejsce%3A%3AWyposa%C5%BCenie%3A%3ADrukarka-3D-Accura) - Część związana z rewersją wsteczną _może_ zostać porzucona na rzecz podmiany poprzez 8-bitową płytkę Creality (Czyli całkowity overhaul drukarki). 

## Operatorzy drukarek 3D
- kasesag
- weedogo

# Instrukcja drukowania z OctoPrinta

Aby wydrukować daną rzecz przy użyciu Octoprinta z drukarki 3D warto upewnić się, czy drukarka jest sprawna oraz włączona. Drukarka która została pozostawiona włączona oznacza, że jest gotowa do użycia i powinna działać. 

1. Dowiedz się, czy drukarka jest sprawna, działa oraz czy **jej podłoże zostało poprawnie skalibrowane** oraz czyste aby móc drukować na niej. Do tego upewnij się, że w danym momencie nic nie jest drukowane. Informacje o takich rzeczach możesz sprawdzić na stronie serwera [Opti3D w Mainroomie](http://opti3d.siedziba.hs-ldz.pl/) (URL działa jedynie w siedzibie HS-LDZ).
2. Upewnij się, że do drukarki 3D załadowany został filament prawidłowego rodzaju, który wybrany został w programie slicującym (Cura, PrusaSlicer, Orca).
3. Wejdź na [octoprint.spejs](http://octoprint.spejs) lub [10.14.22.164](http://10.14.22.164) (Link działa jedynie w siedzibie hackerspace) i wybierz używaną przez siebie drukarke w swoim projekcie. Zapoznaj się z krótkimi informacjami umieszczonymi przy hiperłączach do drukarek 3D.
4. Zaloguj się do octoprinta używając danych do logowania, które wspomniane są przy wyborze drukarki. 
5. Po zalogowaniu upewnij się, że drukarka prawidłowo komunikuje się z OctoPrintem przez łącze Serial. Jeśli występują dane problemy, spróbuj dokonać restartu drukarki lub sprawdź czy kabel USB jest podłączony z serwerem w miejscu z drukarkami. 
6. Wgraj plik gcode, który został wygenerowany przez wcześniej użyty slicer twojego wyboru (Cura, PrusaSlicer, Orca) przy pomocy 'Upload'. Pamiętaj o wyborze poprawnego katalogu w celu uploadu pliku. 
7. Wyszukaj i wybierz plik gcode, który został przez ciebie wysłany na serwer. W tym momencie możesz kliknąć 'Print'. 