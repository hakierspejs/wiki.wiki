# Drukarka 3D XYZprinting da Vinci 1.0A

## Informacje
Jeśli drukarka jest pozostawiona włączona, to oznacza że jest skalibrowana oraz gotowa do użycia. 

## Informacje techniczne
* Oparta o to samo SoC co Arduino Due (AT91SAM3X8E). 
* Wspiera drukowanie PLA oraz ABS. Inne rodzaje filamentu (np. PETG) nie były testowane.
* Drukarka posiada zainstalowany firmware <a href="https://github.com/luc-github/Repetier-Firmware-4-Davinci">Repetier-Firmware-4-Davinci</a> i obecnie istnieje możliwość użycia przez <a href="https://www.repetier.com/download-software/">Repetier-Host</a>. Niedługo postawiony zostanie OctoPrint. 
	* Oficjalne oprogramowanie XYZWare nie jest już wspierane. Do slicowania wymagane jest użycie zewnętrznego slicera (np. Ultimaker Cura) z ustawieniami, które zostaną niedługo udostępnione.
	* Kartridże z filamentem posiadają chip, który nie jest już przez drukarkę 3D weryfikowany. 
* Manualne poziomowanie stołu jest wspierane. Użycie automatycznego poziomowania stołu **nie jest zalecane** w tej drukarce ze względu na niedokładności.

## Instrukcja korzystania
Drukowanie na tej drukarce polega na używaniu OctoPrinta ([Link](https://github.com/hakierspejs/wiki/wiki/Miejsce::Wyposa%C5%BCenie::Drukarki-3D)).

## Ustawienia drukarki w Cura
Printer settings:
- X (Width): 200.0 [mm]
- Y (Depth): 200.0 [mm]
- Z (Height): 200.0 [mm]
- Build plate shape: Rectangular
- Heated bed
- G-code flavor: Repetier

Printhead settings:
- X min: -20 [mm]
- Y min: -10 [mm]
- X max: 10 [mm]
- Y max: 10 [mm]
- Gantry Height: 200.0 [mm]
- One Extruder
- Apply Extruder offsets to Gcode

Start G-code:
```
G21
G28 ;Home
G92 E0
M82
G92 Z0
G1 Z15.0 F6000 ;Move the platform down 15mm
;Prime the extruder
G1 F200 E3
G92 E0
```

End G-code:
```
M104 S0
M140 S0
;Retract the filament
;G92 E1
G1 Z185
;G1 E-1 F300
;G28 X0 Y0
G92 E0		;reset extruder count
M107		;fan off
M84
```

Nozzle Settings:
- Nozzle size: 0.4 [mm]
- Compatible material diameter: 1.75 [mm]
- Nozzle offset X: 0.0 [mm]
- Nozzle offset Y: 0.0 [mm]
- Cooling Fan number: 1

## Konserwacja drukarkii
Jeśli wystąpi jakikolwiek problem z kalibracją należy dokonać jej ponownie. O ile istnieje możliwość użycia trybu 'Auto calibration' to nie jest to rozwiązanie najbardziej efektywne, stąd lepiej jest poświęcić trochę czasu na manualną kalibrację po to, aby osiągnąć miarodajny efekt. 

### Kalibarcja drukarki
Aby skalibrować drukarkę należy w panelu drukarki aktywować opcję 'Manual leveling'. Wtedy trzeba poczekać na rozgrzanie się podłoża oraz nozzla. Po tym **należy uwaźnie przeczytać to, co widnieje na ekranie drukarki** i potwierdzać kliknięciem OK.

Po zatwierdzeniu podłoże skieruje się bliżej nozzle a narzędzie do kalibracji w dalszym ciągu pokieruje użytkownika o to, co należy zrobić w dalszym kroku. 

Manualną kalibrację warto dla pewności powtórzyć z 2-3 razy. Po dokonaniu jej dobrze jest dokonać 'Z-Min evaluation' w ustawieniach drukarki. 

Poniższe filmiki dobrze tłumaczą proces kalibracji przy oprogramowaniu Repetier-Firmware:
- https://www.youtube.com/watch?v=NiOsZmXDmNs
- https://www.youtube.com/watch?v=xpe0wOxHHnY