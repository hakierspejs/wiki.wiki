# Lista Drukarek
W siedzibie spejsu drukarki występują w dwóch stanach:

**Aktywne** - stoją w Mainroomie i zwykle nadają się do użycia bez ingerencji bądź wymagają minimalnej ingerencji (np. związanej z manualną kalibracją). Wszystkie drukarki aktywne są podłączone do serwera Opti3d, który stoi tuż obok nich w Mainroomie. Na serwerze tym działa program [OctoPrint](https://octoprint.org/), który umożliwia częściowo zdalny druk i podgląd jego postępów. 

**Pozostałe** - to drukarki obecnie nieużywane, znajdujące się w różnym stanie technicznym. Do tej kategorii najczęściej zalicza się drukarki przechodzące modernizację, wszelkiego rodzaju naprawy i konserwacje. Z perspektywy zwykłego użytkownika na te drukarki należy patrzeć jako obiekt nienadający się do drukowania. Na liście drukarek pozostałych urządzenie najwyżej oznacza urządzenie mające najszybszą szansę znaleźć się na liście "Drukarki aktywne". 

## Drukarki aktywne
- [XYZPrinting DaVinci 1.0a](https://github.com/hakierspejs/wiki/wiki/Miejsce%3A%3AWyposa%C5%BCenie%3A%3ADrukarka-3D-XYZprinting-da-Vinci-1.0A)
- **Creality Ender 3 (A)** - (bazuje na Klipperze i płytce SKR Mini E3 V3, **własność HSŁ**)  
    - Hostowany wciąż na Raspberry PI 3, czeka na małą migracje do głównego serwera.
    - Funkcjonuje, chociaż brakuje dwóch T-Stabilizerów dla osi Z do osiągnięcia ideału. 
- **Creality Ender 3 (C)** (dostarczony przez weedogo, **nie jest własnością HSŁ**).
- **Creality Ender 3 (D)** (Dostarczony przez sp7q, **nie jest własnością HSŁ**).

## Drukarki pozostałe

- **LulzBot Ender (AO101)** - Działa. Wymagane zaprojektowanie permanentnego mocowania dla BLTouch.
- [Accura Genius3D](https://github.com/hakierspejs/wiki/wiki/Miejsce%3A%3AWyposa%C5%BCenie%3A%3ADrukarka-3D-Accura) - Część związana z rewersją wsteczną _może_ zostać porzucona na rzecz podmiany poprzez 8-bitową płytkę Creality (Czyli całkowity overhaul drukarki). 
- **Creality Ender 3 (B)** - Czeka na treatment klipperowy. Obecnie brakuje śrub do montażu dla osi Z, zostały one przeniesione do drugiego stepper motora do Endera (A). 

# Instrukcja drukowania z OctoPrinta

Aby coś wydrukować za pośrednictwem OctoPrinta na wybranej drukarce 3D niezbędna jest obecność w Spejsie, ponieważ część czynności wymaga kontaktu fizycznego z drukarką, a także linki podane w tym poradniku działają tylko lokalnie w Spejsie. 

1. Przed drukiem projekt swojej rzeczy zapisany w pliku stl przygotuj do druku za pomocą jednego z programów, zwanych slicerami. Polecamy: [Curę](https://ultimaker.com/software/ultimaker-cura/), [PrusaSlicer](https://www.prusa3d.com/page/prusaslicer_424/) i [Orcę](https://orca-slicer.com/). Na tym etapie trzeba wybrać w tych programach odpowiedni typ drukarki i stosowany filament. Drukarki mają dysze 0,4 mm. Zapisz wygenerowany plik dla drukarki (z roszerzeniem gcode)  na swoim komputerze.
2. Wzrokowo upewnij się czy aktualnie na wybranej drukarce nic nie jest drukowane i czy podłoże jest czyste i czy został do niej załadowany taki filament jaki wybrałeś w programie  do druku 3D. Typ filamentu jest zwykle podany na szpuli, z której jest on podawany na drukarkę.
3. Wejdź na stronę serwera Opti3D ([opti3d.siedziba.hs-ldz.pl](http://opti3d.siedziba.hs-ldz.pl) lub [10.14.22.164](http://10.14.22.164)), sprawdź  czy wybrana drukarka jest oznaczona jako "OK" i kliknij w jej link. To przeniesie cię do OctoPrinta. Ender D wymaga zalogowania:  login jest: octo i hasło: octo.
4. W przypadku drukarek zasilanych centralnie należy je włączyć z poziomu Octoprinta (menu pod ikoną zasilania -> tasmota_plug) i sprawdzić w panelu statusu (z lewej strony) czy jest „ready” .
5. Wyślij swój wcześniej wygenerowany w slicerze plik .gcode, na serwer do swojego folderu klawiszem „upload”. Jeśli nie masz swojego folderu utwórz go klawiszem „create folder”.  
6. Po załadowaniu pliku, zaznacz go w Octoprincie, kliknij na 'Print' i obserwuj czy druk ruszył. W razie problemów zatrzymaj go klawiszem „Pause” lub „Cancel”.
7. W razie problemów: 
* sprawdź czy drukarka jest podłączona do prądu i kablem USB z serwerem Opti3D
* zresetuj drukarkę odłączając ją na chwilę od prądu i zacznij wszystko do początku
* jeśli wydaje Ci się, że drukarka źle działa (jest źle skalibrowana, blokuje się lub nie wypływa filament) i nie wiesz jak to naprawić poproś o pomoc kogoś z doświadczeniem.

# Instrukcja korzystania ze slicera Opti3D

1. Wejdź na [opti3d.siedziba.hs-ldz.pl](http://opti3d.siedziba.hs-ldz.pl) lub [10.14.22.164](http://10.14.22.164) (Link działa jedynie w siedzibie hackerspace) i kieruj się do hiperłącza ‘Slicer’ w nagłówku witryny.
2. W celu dokonania slicingu przez interesującego ciebie pliku STL/3MF wrzuć go kierując się do podstrony ‘Wyślij plik STL/3MF do slicera’. Pamiętaj przy tym, że wszystkie pliki STL/3MF wysłane na serwer są automatycznie usuwane z serwera każdego pierwszego dnia miesiąca.
3. Po wrzuceniu pliku na serwer kieruj się do Slicera bezpośrednio przez hiperłącza znajdujące się w komunikacie o pomyślnej operacji. Istnieje możliwość połączenia się do slicera bezpośrednio przez VNC, jak i również przez przeglądarkę.
    - Jeżeli po połączeniu wyświetla się czarny ekran, kliknij prawym przyciskiem myszy aby uruchomić program do slicowania. 
4. Dokonaj slicingu wobec swoich potrzeb. Wygenerowany plik Gcode może zostać wysłany bezpośrednio do drukarki lub zapisany w katalogu ‘GCodes’ do późniejszego pobrania z sekcji ‘Przeglądaj pliki GCODE na serwerze’. 

