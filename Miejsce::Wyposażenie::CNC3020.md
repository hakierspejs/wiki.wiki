# ~~"Frezarka"~~ Gruzarka CNC 3020

![alt](https://cdn.bforge.co/cnc-3020-1.jpg)
![alt](https://cdn.bforge.co/cnc-3020-2.jpg)
![alt](https://cdn.bforge.co/cnc-3020-3.jpg)

## Historia
* Wylicytowana kiedyś na niemieckim ebayu
* Leżała w piwnicy około 3-4 lata
* Byla uruchamiana po zakupie /rux1
* W spejsie od 26-11-2025

## Skan do instrukcji (DE)
[link do PDF](https://cdn.bforge.co/cnc-manual-de.pdf)

## Backup działającej [kiedyś] konfiguracji na LinuxCNC
https://cdn.bforge.co/3020-linuxcnc-config-backup.tar.gz

#### Pinout do wtyczki LPT z ww.
```
net xstep           => parport.0.pin-02-out
net xdir            => parport.0.pin-03-out
net ystep           => parport.0.pin-04-out
net ydir            => parport.0.pin-05-out
net zstep           => parport.0.pin-06-out
setp parport.0.pin-07-out-invert 1
net zdir            => parport.0.pin-07-out
net estop-ext       <= parport.0.pin-10-in
net home-x          <= parport.0.pin-11-in
net home-y          <= parport.0.pin-12-in
net home-z          <= parport.0.pin-13-in
net spindle-index   <= parport.0.pin-15-in
```

## Jak szukać w sieci
* Reklamowana jako "3020 mini engraving machine"

## Wyposażenie
* frezarka (wow)
* podstawowe frezy i uchwyty do stołu
* komplet śrubek
* moduł zasilania/sterowania
* wrzeciono (nie pamiętam mocy)
* Kabel LPT do sterowania z oryginalym modułem
* [jeszcze szukam] Mały terminal HP z portem LPT, na którym działała z LinuxCNC

## Wyzwania
* po zakupie brakowalo stop switchów
* sterownik możnaby zmodernizować dla wygody użytkowania

## Przestrzeń
* Potrzebuje około 80 cm x 50 cm na stole żeby swobodnie korzystać