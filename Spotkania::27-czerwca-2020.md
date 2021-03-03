# Spotkanie HSŁ - 27 czerwca 2020

Obecni:

1. cytP450
2. TadeusTad
3. BluRaf
4. d33tah
5. Nikola
6. SpikeSiegel

## kompresja w postgresie

https://github.com/adjust/pg_cryogen/

alternatywa: btrfs 

## backup VMki

```
#!/bin/bash
set -euo pipefail
cd /home/d33tah/workspace/hakierspejs/vm-backup/
rsync -a root@ssh.hs-ldz.pl:/root/backup .
date > last_backup.txt 
```

## pinephone

https://www.pine64.org/pinephone/

czekamy

https://anbox.io/
Androidowy kontener na Linuxa :)

* You say Anbox is convergent. Does it run on phones today?
* The initial proof-of-concept was done on an Ubuntu Touch based device. Since then Anbox has evolved quite a bit, making desktop devices its main development focus. However, recent experiments show that Anbox still runs fine (with a few tweaks and lifted confinement because of older kernel versions) on mobile devices based on Ubuntu Touch.

https://docs.anbox.io/userguide/install_apps.html

## Liquorix kernel
https://liquorix.net/

## Luźna rozmowa o wynajmowaniu lokalu

## hostowanie katalogów ~username na serwerze HSŁ

## lateral join

https://stackoverflow.com/questions/28550679/what-is-the-difference-between-lateral-and-a-subquery-in-postgresql



__Ta strona została wygenerowana automatycznie w oparciu o adres URL: https://pad.hs-ldz.pl/DITkB92VSpa16GA4my0r7w ; data odczytu (R/M/D): 2021-03-03__