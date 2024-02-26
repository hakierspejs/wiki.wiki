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

Do trybu recovery wchodzi się wybierając 2 po pojawieniu się prompta na boocie. Opcją "9  - Activate Backup Image" wybiera się, z jakiego obrazu ma się zabootować – za każdym wybraniem tej opcji rotuje się między /dev/mtd2 a /dev/mtd3.

/dev/mtd3 miał wersję 6.1.0.12, B6.1.0.1 – aktualizuje do 6.1.0.39...

Management domyślnie jest na http://192.168.0.239. Defaultowe hasło to password.

