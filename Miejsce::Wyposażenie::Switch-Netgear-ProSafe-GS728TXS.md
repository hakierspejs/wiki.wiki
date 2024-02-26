Porty od 17 do 24 (zaklejone naklejką) są martwe. Obsługujący je ASIC jest wylutowany z płyty.

Porty SFP (od 25 do 28) nie były testowane.

Port konsolowy jest na płycie – czarne gniazdo 10-pin. 

Pinout (patrząc na front switcha / stronę z portami Ethernet – rząd oznaczony nieparzystymi numerkami od strony krawędzi płyty):
```
1 3 5 7 9
2 4 6 8 10
```
* 1 – Rx
* 4 – Tx
* 6 – GND

Do trybu recovery wchodzi się wybierając 2 po pojawieniu się prompta na boocie. Opcją "9  - Activate Backup Image" wybiera się, z jakiego obrazu ma się zabootować – za każdym wybraniem tej opcji rotuje się między /dev/mtd2 (w GUI image1) a /dev/mtd3 (w GUI image2).

/dev/mtd3 miał wersję 6.1.0.12, /dev/mtd2 6.1.0.27 – aktualizuję tę ostatnią do 6.1.0.39...

Udało się!

Management domyślnie jest na http://192.168.0.239. Defaultowe hasło to password.

Wersja 6.1.0.39 wymusza zmianę hasła przy pierwszym logowaniu -- zmieniłem na nasze domyślne hasło infrastrukturalne.
