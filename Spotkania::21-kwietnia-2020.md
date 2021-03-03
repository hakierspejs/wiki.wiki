Spotkanie HSŁ - 21 kwietnia 2020
================================

d33 robi tortillę

## Lista obecności 

1. d33tah
2. thinkofher
3. nikola
4. TadeusTaD
5. gazowany_smalec
6. Marti
7. kpc
8. Aleksy
10. Beniamin
11. BluRaf
12. Llamma
13. Teeeeeed

# Rozmowa o tym że github znów leży

# Organizacyjnie: hakierspejs entry level

1. bridge twitch do tmate
2. Przetestowanie formy streamu tak, żeby beniamin mógł to robić pomimo kijowego internetu ;P
3. Wypromowanie się na jakims spotkaniu "meet the hakierspejs" czy coś w Centrum kreatywności fabryka (mają fajne zasięgi, plus Nikola zna człowieka, który organizuje tam eventy)
4. Rozmawialiśmy o blogu i tutorialach, ale stanęło na tym, że na razie streamy lepsze
5. Zrobić pada z radami o streamach (Nikola ma to zrobic)
6. Beniamin przestestuje i opracuje wstęp do Go
7. Jacek zadeklarował że może 4 maja o 18:00 zacząć z "co w torrencie piszczy: jak czytać pliki bencode w pythonie" (18 start, 30-60min)
8. Beniamin zadeklarował, że może 4 maja po Jacku poprowadzić wstęp do Go

# Rozmowa o CUDA i OpenCL (i Tensforflow)
installacja opencl na ubuntu 18.04 + nvidia GeForce GT 650M jest bardzo łatwa 
images morphology operations on GPGPU examples https://github.com/githubharald/GPUImageProcessingArticle
LXD/LXC https://linuxcontainers.org/ with shared GPU https://blog.simos.info/running-x11-software-in-lxd-containers/  - działa nawet na pinebookpro (mesa-git)

# d33tah prezentuje o LFS
* https://tmate.io/t/d33tah/d33tah
* backup https://www.twitch.tv/d33tah
* http://linuxfromscratch.org/lfs/view/stable-systemd/part2.html


## Budowa pingwina z LFS

Linuks z kodu źródłowego.

1. Instalacja zależności


```
root@d33tah-pc:/# apt install m4 make gcc xz-utils texinfo python3 g++ patch
root@d33tah-pc:/# apt install bison gawk -y
root@d33tah-pc:/mnt/lfs# export LFS=/mnt/lfs

root@d33tah-pc:/mnt/lfs# mkdir -v $LFS/sources
mkdir: created directory '/mnt/lfs/sources'
root@d33tah-pc:/mnt/lfs# chmod -v a+wt $LFS/sources

root@d33tah-pc:/mnt/lfs# wget http://linuxfromscratch.org/lfs/view/stable-systemd/wget-list

root@d33tah-pc:/mnt/lfs# curl http://www.linuxfromscratch.org/patches/lfs/9.1/bash-5.0-upstream_fixes-1.patch

root@d33tah-pc:/mnt/lfs# mkdir -v $LFS/tools
mkdir: created directory '/mnt/lfs/tools'
root@d33tah-pc:/mnt/lfs# ln -sv $LFS/tools /
'/tools' -> '/mnt/lfs/tools'

root@d33tah-pc:/mnt/lfs# groupadd lfs
root@d33tah-pc:/mnt/lfs# useradd -s /bin/bash -g lfs -m -k /dev/null lfs
root@d33tah-pc:/mnt/lfs# passwd lfs
root@d33tah-pc:/mnt/lfs# chown -v lfs $LFS/tools
root@d33tah-pc:/mnt/lfs# chown -v lfs $LFS/sources
```

Tutorial zaleca utworzenie partycji, ale nie będziemy tego robić. Użyjemy chroota.



# Keij0 jedzie autem

Skręć w lewo. Następnie skręć w lewo.

Za 600 m na rondzie pierwszy zjazd.

Zjedź z ronda.


# Hello World na Xorga

# Kacper Sz klepie tasma na zaliczenie

# Discourse?






__Ta strona została wygenerowana automatycznie w oparciu o adres URL: https://pad.hs-ldz.pl/1yTcKE_LQEW_CyNWsWu3fA ; data odczytu (R/M/D): 2021-03-03__