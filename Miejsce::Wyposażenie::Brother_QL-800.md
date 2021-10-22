Drukarka użyczona przez **krcz**.

## Drukowanie png

Labelki najlepiej drukować przy użyciu skryptu [brother\_ql](https://github.com/pklaus/brother_ql). Skryptowi należy dostarczyć obrazek w formacie png:

```bash
brother_ql -m QL-800 -p /dev/usb/lp0 print -l 62 label.png
```

`62` to szerokość taśmy. Obraz powinien mieć dokładnie 628 pikseli szerokości i dowolną wysokość.