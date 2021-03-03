# Spotkanie 9 czerwca 2020

## Obecni

1. Nikola
2. kpc
3. d33tah
4. Keijo
5. Mizu
6. Beniamin
7. kujaw
8. Marta od QubesOS-a
9. Aleksy


## Jacek chce zrobić IDE z vima

Beniamin chętnie pomoże ;]

## Battle For Wesnoth

https://wesnoth.org/

Strategia turowa, "taka lepsza planszówka"
jest na steamie
multiplayer
open source
spolszczone

![](https://i.imgur.com/93KicUd.jpg)

also 0ad:

https://play0ad.com/

## Dyskusja o HR-ach i rekrutacjach

Mizu szuka pierwszej pracy, chce być devopsem

### Czego się uczyć na devopsa

Docker, AWS, Jenkins

Docker Swarm umiera

### Na czym się uczyć AWS-a

Free-tier to oszustwo

Maszyny na AWS lubią żreć kasę

Nie podpinać normalnej karty płatniczej, tylko jakiś pre-paid, Revoluta czy coś w tym stylu.

### Ogłoszenia z bardziej niszowymi językami programowania

Kończą się tym, że piszesz w czymś zwalonym (Scala -> Java, Rust -> C++)

## CV z theme'em z Latexa

Nikola takie ma

## Skarbówka

Podobno jak masz biznes i terminal na karty płatnicze, powinieneś zamykając ten biznes oddać ten terminal do skarbówki, żeby sprawdzili, czy nie robiłeś jakichś wałków.

Oczywiście ludzie tego nie robią, bo nikt tego nie kontroluje, a oddanie terminala skarbówce to zawsze ryzyko, że fiskus się przypierdoli.

Przepis jest tylko po to, by mieli w razie czego na ciebie haka.

## IoT, urządzenia medyczne

Chińska roomba (chyba Xiaomi) wysyła plan mieszkania na serwery w Chinach.

## QubesOS

OS, który konteneryzuje uruchamiane aplikacje (dobrze rozumiem?)

Wychodzi, że nawet wirtualizuje:

> Qubes implements a Security by Isolation approach. To do this, Qubes utilizes virtualization technology in order to isolate various programs from each other and even to sandbox many system-level components, such as networking and storage subsystems, so that the compromise of any of these programs or components does not affect the integrity of the rest of the system.

Deetahowi nie wstaje pod KVM-em. Prawdopodobnie ze względu na brak wsparcia zagnieżdżania wirtualek ze strony CPU.



https://www.qubes-os.org/hcl/ -> hardware compatiblity list

Wpadła Marta z Qubesa i obiecała kubki, jak go zainstalujemy :D

Wtorkowy wieczór i banda nerdów streamuje sobie instalację Qubesa na Twitchu.

### Odpalanie QubesOS pod kvm

Upewnić się, że wszystkie opcje wirtualizacji są włączone w BIOS-ie.

```
sudo dd if=/dev/zero bs=1M seek=$(( 1024 * 100 )) count=1 of=/data/d33tah/qubes-hdd.img

sudo bash -c 'echo "options kvm-intel nested=Y" > /etc/modprobe.d/qubes.conf'

sudo bash -c 'GRUB_CMDLINE_LINUX="intel_iommu=on" >> /etc/default/grub'

qemu-system-x86_64 -M q35,accel=kvm,kernel-irqchip=split -m 2G -smp 4 -device intel-iommu,intremap=on,caching-mode=on -cdrom Qubes-R4.0.3-x86_64.iso -cpu host  -drive format=raw,file=/data/d33tah/qubes-hdd.img -m 16G -boot d
```

Crashnęło :<

![](https://i.imgur.com/vQcqRGW.png)

Przed 23:00, już po spotkaniu, wystartował!
[co prawda ma jeszcze problem z urządzeniami PCI]


## ux progress barów

![](https://i.imgur.com/JXMm8WJ.png)


Dla Nikoli: https://ux.stackexchange.com/questions/tagged/progress-bar

## Barka

![](https://i.imgur.com/FaQkFUb.png)


## Po co jest sztuka

https://pl.wikipedia.org/wiki/Syndrom_Stendhala

Balet z infrastruktury: https://www.youtube.com/watch?v=bjERnGQiJfg

## Gry










__Ta strona została wygenerowana automatycznie w oparciu o adres URL: https://pad.hs-ldz.pl/L7naXTGsS0qLNB3PFFpOcw ; data odczytu (R/M/D): 2021-03-03__