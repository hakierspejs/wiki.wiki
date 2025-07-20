# Drukarka 3D XYZprinting da Vinci 1.0A

## Informacje
Jeśli drukarka jest pozostawiona włączona, to oznacza że jest skalibrowana oraz gotowa do użycia. 

## Informacje techniczne
* Oparta o to samo SoC co Arduino Due (AT91SAM3X8E). 
* Wspiera drukowanie PLA, PETG oraz ABS.
* Drukarka posiada zainstalowany firmware <a href="https://github.com/luc-github/Repetier-Firmware-4-Davinci">Repetier-Firmware-4-Davinci</a> i obecnie istnieje możliwość użycia przez <a href="https://www.repetier.com/download-software/">Repetier-Host</a>.
	* Oficjalne oprogramowanie XYZWare nie jest już wspierane. Do slicowania wymagane jest użycie zewnętrznego slicera (np. Ultimaker Cura) z ustawieniami. 
	* Kartridże z filamentem posiadają chip, który nie jest już przez drukarkę 3D weryfikowany. 
* Manualne poziomowanie stołu jest wspierane. Użycie automatycznego poziomowania stołu **nie jest zalecane** w tej drukarce ze względu na niedokładności.
* Zasilanie kontrolowane jest przez moduł Tasmota. 

## Instrukcja korzystania
Drukowanie na tej drukarce polega na używaniu OctoPrinta ([Link](https://github.com/hakierspejs/wiki/wiki/Miejsce::Wyposa%C5%BCenie::Drukarki-3D)). 

## Konfiguracja drukarki w slicerach
Konfiguracja drukarki jest dostępna dla PrusaSlicer oraz Ultimaker Cura. Udostępniona została w dedykowanym do tego repozytorium: [link](https://github.com/hakierspejs/3dprinting/tree/master/Slicer%20Configuration/XYZPrinting%20daVinci%201.0a).

## Konserwacja drukarki
Jeśli wystąpi jakikolwiek problem z kalibracją należy dokonać jej ponownie. O ile istnieje możliwość użycia trybu 'Auto calibration' to nie jest to rozwiązanie najbardziej efektywne, stąd lepiej jest poświęcić trochę czasu na manualną kalibrację po to, aby osiągnąć miarodajny efekt. 

### Kalibarcja drukarki
Aby skalibrować drukarkę należy w panelu drukarki aktywować opcję 'Manual leveling'. Wtedy trzeba poczekać na rozgrzanie się podłoża oraz nozzla. Po tym **należy uwaźnie przeczytać to, co widnieje na ekranie drukarki** i potwierdzać kliknięciem OK.

Po zatwierdzeniu podłoże skieruje się bliżej nozzle a narzędzie do kalibracji w dalszym ciągu pokieruje użytkownika o to, co należy zrobić w dalszym kroku. 

Manualną kalibrację warto dla pewności powtórzyć z 2-3 razy. ~~Po dokonaniu jej dobrze jest dokonać 'Z-Min evaluation' w ustawieniach drukarki. ~~ Nie robić Z-Min evaluation, bo wynik będzie niepoprawny i dysza będzie uderzać w stół.

Poniższe filmiki dobrze tłumaczą proces kalibracji przy oprogramowaniu Repetier-Firmware:
- https://www.youtube.com/watch?v=NiOsZmXDmNs
- https://www.youtube.com/watch?v=xpe0wOxHHnY

## Interesujące źródła
- https://kasesag.me/2024/12/making-old-xyz-davinci-3d-printer-usable-again/
- https://kasesag.me/pages/xyz-davinci-resources/
- https://www.soliforum.com/forum/32/xyz-printing-hacks-mods/