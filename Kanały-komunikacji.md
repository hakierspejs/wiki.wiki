

## Komunikacja natychmiastowa (synchroniczna)

### [[Czaty HSŁ]]
Nasz podstawowy kanał komunikacji. Dzięki magii mostków, ten sam czat dostępny jest poprzez trzy różne komunikatory:

* [[Telegram|Infrastruktura::Telegram]]
* [[IRC|Infrastruktura::IRC]]
* [[Matrix|Infrastruktura::Matrix]]

Lista poszczególnych czatów wraz z linkami dla Telegrama, IRC-a i Matrixa znajduje się na stronie [[Czaty HSŁ]].

### Mumble
Używany do rozmów głosowych. Tutaj odbywa się większość zdalnych spotkań, czasem robimy też spontaniczne zdzwonki.

**Opis/zastosowanie:** Serwer do rozmów głosowych dostępny pod domeną `junkcc.net`

**Koszty:** 0 zł / miesiąc, jako iż obecny serwer jest wykorzystywany przez właściciela również do innych celów

**Migracja:** Kwestia przeniesienia konfiguracji (o ile jest co przenosić)

**Kto kontroluje:** @BluRaf

### Inne komunikatory głosowe
Mumble nie ma funkcji udostępniania pulpitu. Gdy jest nam potrzebna, zazwyczaj korzystamy z [Jitsi](https://meet.jit.si).


## Komunikacja asynchroniczna
Kanały komunikacji, w których wiadomość może łatwo zostać odczytana w późniejszym czasie.

### [Lista mailingowa](https://archiwum.hs-ldz.pl)
Służy nam przede wszystkim do przekazywania ważnych informacji i komunikatów.

**Opis/zastosowanie:** dzielenie się informacjami o bieżących planach/wydarzeniach/co się dzieje

**Koszty:** 0

**Migracja:** stoi na Mailman+Hyperkitty hostowane przez Hackerspace Warszawa. W razie czego można zrobić dumpy .txt całych archiwów, ale adres listy musiałby się zmienić. Możliwy eksport listy osób zasubskrybowanych.

**Kto kontroluje:** @d33tah, @q3k

### [Forum](https://forum.hs-ldz.pl)
Miejsce do prowadzenia luźniejszych dyskusji.

**Opis:** oparte na oprogramowaniu Discourse; służy do dłuższych dyskusji, w odróżnieniu od listy mailingowej gdzie zwykle raczej idą powiadomienia

**Koszty:** 0 (musi być gdzieś hostowane; aktualnie jest to nasza VMka od HSWAW)

**Migracja:** self-hosted w Dockerze, więc raczej da radę to przenieść. Aleksy [udokumentował](https://github.com/hakierspejs/forumhsldz) proces żenienia tego z Traefikiem.

**Kto kontroluje:** @d33tah, @thinkofher, @cytP450, @pmysl

### [[Czat HSŁ24|Czaty HSŁ]]
Mimo, że od strony technicznej jest to czat, z uwagi na to, że jest używany do przekazywania różnego rodzaju ważnych komunikatów i update'ów co do tego, co się dzieje w spejsie, a także z uwagi na to, że nie jest tam dozwolona dyskusja (w przypadku Telegrama – została technicznie uniemożliwiona poprzez włączenie trybu _slow mode_), można go uznać za kanał komunikacji asynchronicznej.


## Macierz

![Formy komunikacji - macierz](https://raw.githubusercontent.com/hakierspejs/wiki/master/media-w-wiki/formy-komunikacji-macierz.svg)

TODO: udokumentować co autor mógł mieć na myśli + dodać linki do wszystkich kanałów powiązanych z danym medium.

Macierz wymaga aktualizacji – aktualnie mamy więcej, niż 2 kanały, a poza Telegramem i IRC-em jest jeszcze Matrix.

Hipotetycznym asynchronicznym kanałem audio mogłaby być jakaś forma poczty głosowej.