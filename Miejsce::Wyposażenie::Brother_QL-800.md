Drukarka użyczona przez **krcz**.

## Drukowanie png

Labelki najlepiej drukować przy użyciu skryptu [brother\_ql](https://github.com/pklaus/brother_ql). Skryptowi należy dostarczyć obrazek w formacie png:

```bash
brother_ql -m QL-800 -p /dev/usb/lp0 print -l 50 label.png
```

`50` to szerokość taśmy. Obraz powinien mieć dokładnie 628 pikseli szerokości i dowolną wysokość.

## Papier

Przykładowy papier:

https://www.x-kom.pl/p/393684-tasmy-do-drukarki-brother-tasma-ciagla-szeroka-62mm-dk22205.html

Etykieta wychodzi wtedy ~10gr/5cm.