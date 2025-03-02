# Lista Drukarek
W siedzibie spejsu można znaleźć oba kategorie drukarek w zależnoźć na stan techniczny używalności. Wyróżnia się dwa rodzaje: 

**Drukarki aktywne** to drukarki stojące w Mainroomie, które zwykle nadają się do użycia bez ingerencji bądź wymagają minimalnej ingerencji (np. związanej z manualną kalibracją). Wszystkie drukarki aktywne są podłączone bądź wylistowane na serwerze Opti3d w Mainroomie, który hostuje instancje octoprinta bądź klippera dla każdej drukarki 3D stojącej w Mainroomie. 

**Drukarki pozostałe** to drukarki obecnie nieużywane, znajdujące się w różnym stanie technicznym. Do tej kategorii najczęściej zalicza się drukarki przechodzące modernizację, wszelkiego rodzaju naprawy i konserwacje. Z perspektywy zwykłego użytkownika na te drukarki należy patrzeć jako obiekt nienadający się do drukowania. Na liście drukarek pozostałych urządzenie najwyżej oznacza urządzenie mające najszybszą szansę znaleźć się na liście "Drukarki aktywne". 

## Drukarki aktywne
- [XYZPrinting DaVinci 1.0a](https://github.com/hakierspejs/wiki/wiki/Miejsce%3A%3AWyposa%C5%BCenie%3A%3ADrukarka-3D-XYZprinting-da-Vinci-1.0A)
- **Creality Ender 3 (A)** - (bazuje na Klipperze i płytce SKR Mini E3 V3, **własność HSŁ**). 
    - Hostowany wciąż na Raspberry PI 3, czeka na małą migracje do głównego serwera.
    - Funkcjonuje, chociaż brakuje dwóch T-Stabilizerów dla osi Z do osiągnięcia ideału. 
- **Creality Ender 3 (C)** (dostarczony przez weedogo, **nie jest własnością HSŁ**).
- **Creality Ender 3 (D)** (Dostarczony przez sp7q, **nie jest własnością HSŁ**).

## Drukarki pozostałe

- **LulzBot Ender (AO101)** - Działa. Wymagane zaprojektowanie permanentnego mocowania dla BLTouch.
- [Accura Genius3D](https://github.com/hakierspejs/wiki/wiki/Miejsce%3A%3AWyposa%C5%BCenie%3A%3ADrukarka-3D-Accura) - Część związana z rewersją wsteczną _może_ zostać porzucona na rzecz podmiany poprzez 8-bitową płytkę Creality (Czyli całkowity overhaul drukarki). 
- **Creality Ender 3 (B)** - Czeka na treatment klipperowy. Obecnie brakuje śrub do montażu dla osi Z, zostały one przeniesione do drugiego stepper motora do Endera (A). 

# Instrukcja drukowania z OctoPrinta

Aby wydrukować daną rzecz przy użyciu Octoprinta z drukarki 3D warto upewnić się, czy drukarka jest sprawna oraz włączona. 

1. Dowiedz się, czy drukarka jest sprawna, działa oraz czy **jej podłoże zostało poprawnie skalibrowane** oraz czyste aby móc drukować na niej. Do tego upewnij się, że w danym momencie nic nie jest drukowane. Informacje o takich rzeczach możesz sprawdzić na stronie serwera [Opti3D w Mainroomie](http://opti3d.siedziba.hs-ldz.pl/) (URL działa jedynie w siedzibie HS-LDZ).
2. Upewnij się, że do drukarki 3D załadowany został filament prawidłowego rodzaju, który wybrany został w programie slicującym (Cura, PrusaSlicer, Orca).
3. Wejdź na [opti3d.siedziba.hs-ldz.pl](http://opti3d.siedziba.hs-ldz.pl) lub [10.14.22.164](http://10.14.22.164) (Link działa jedynie w siedzibie hackerspace) i wybierz używaną przez siebie drukarke w swoim projekcie. Zapoznaj się z krótkimi informacjami umieszczonymi przy hiperłączach do drukarek 3D.
4. Sprawdź, czy drukarka prawidłowo komunikuje się z OctoPrintem przez łącze Serial. W przypadku drukarek zasilanych przez moduł Tasmota należy je włączyć charakterystycznym przyciskiem znajdującym się w nagłówku. Jeśli występują dane problemy, spróbuj dokonać restartu drukarki lub sprawdź czy kabel USB jest podłączony z serwerem w miejscu z drukarkami. 
5. Wgraj plik gcode, który został wygenerowany przez wcześniej użyty slicer twojego wyboru (Cura, PrusaSlicer, Orca) przy pomocy 'Upload'. Pamiętaj o wyborze poprawnego katalogu w celu uploadu pliku. 
6. Wyszukaj i wybierz plik gcode, który został przez ciebie wysłany na serwer. W tym momencie możesz kliknąć 'Print'. 

# Instrukcja korzystania ze slicera Opti3D

1. Wejdź na [opti3d.siedziba.hs-ldz.pl](http://opti3d.siedziba.hs-ldz.pl) lub [10.14.22.164](http://10.14.22.164) (Link działa jedynie w siedzibie hackerspace) i kieruj się do hiperłącza ‘Slicer’ w nagłówku witryny.
2. W celu dokonania slicingu przez interesującego ciebie pliku STL/3MF wrzuć go kierując się do podstrony ‘Wyślij plik STL/3MF do slicera’. Pamiętaj przy tym, że wszystkie pliki STL/3MF wysłane na serwer są automatycznie usuwane z serwera każdego pierwszego dnia miesiąca.
3. Po wrzuceniu pliku na serwer kieruj się do Slicera bezpośrednio przez hiperłącza znajdujące się w komunikacie o pomyślnej operacji. Istnieje możliwość połączenia się do slicera bezpośrednio przez VNC, jak i również przez przeglądarkę.
    - Jeżeli po połączeniu wyświetla się czarny ekran, kliknij prawym przyciskiem myszy aby uruchomić program do slicowania. 
4. Dokonaj slicingu wobec swoich potrzeb. Wygenerowany plik Gcode może zostać wysłany bezpośrednio do drukarki lub zapisany w katalogu ‘GCodes’ do późniejszego pobrania z sekcji ‘Przeglądaj pliki GCODE na serwerze’. 
