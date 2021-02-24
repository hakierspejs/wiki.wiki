```python3
#!/usr/bin/env python3

import csv
import collections

d = collections.defaultdict(list)

with open("/tmp/Wykaz_S.csv") as f:
    r = csv.reader(f)
    h = next(r)
    for row in r:
        k = tuple(
            [
                row[h.index(x)]
                for x in "Miejscowość,Ulica,Nr posesji,Nr lokalu".split(",")
            ]
        )
        d[k].append(row)

candidates = [(len(d[k]), k) for k in d if len(d[k]) > 1]
candidates.sort(reverse=True)

for _, k in candidates:
    if len(d[k]) > 1:
        print("## " + " ".join(k))
        for x in d[k]:
            print(' * ' + x[h.index("Nazwa")] + " [" + x[h.index("KRS")] + "]")
        print("")
```


## Łódź Traugutta 18 
 * Łódzkie Stowarzyszenie Hodowców Kanarków i Ptaków Ozdobnych [157078]
 * Stowarzyszenie Plastyków Amatorów w Łodzi [57174]
 * Intercultural Youth Association (Stowarzyszenie Młodzieży Różnych Kultur) [208136]
 * Stowarzyszenie Akademia Mądrego Życia [242225]
 * Stowarzyszenie Magiczna Łódź [324378]

## Łódź Wyszyńskiego 86 
 * Stowarzyszenie Pomocy Psychologicznej "Nadzieja" [4011]
 * Stowarzyszenie Przyjaciół Harcerskiego Zespołu Artystycznego "Krajki" [6158]
 * Stowarzyszenie "Młodzieżowa Akademia Aktywności" [331003]
 * Stowarzyszenie Edukacyjno-Kulturalne "Venae Artis" [159204]

## Łódź Sienkiewicza 60 
 * Stowarzyszenie Ewangelizacyjno-Charytatywne "Mocni w Duchu" [128582]
 * Stowarzyszenie Akademickie im.O. Tomasza Rostworowskiego SJ [289954]
 * "Stowarzyszenie imienia Ojca Stefana Miecznikowskiego" [434156]
 * Stowarzyszenie - "Słowo i Muzyka u Jezuitów" [475688]

## Łódź Żeromskiego 113 
 * Stowarzyszenie Pro Vertebra Wspierających Ofiary Wypadków Komunikacyjnych... [186041]
 * Stowarzyszenie Osób z NTM "UroConti" Oddział w Łodzi z siedzibą w Uniwersyteckim Szpitalu  Klinicznym nr 2 im. Wojskowej Akademii Medycznej Centralnego Szpitala Weteranów Klinika Urologii w Łodzi przy ul. Żeromskiego 113 [290966]
 * Stowarzyszenie Rozwoju Otorynolaryngologów - Chirurgów Głowy i Szyi im. WAM [502382]

## Łódź Zawiszy Czarnego 39 
 * Stowarzyszenie Wspierające Twórczość Artystyczną Osób Niepełnosprawnych "Marzenia" [198130]
 * Międzynarodowe Stowarzyszenie Kynologiczne i Felinologiczne [428531]
 * Stowarzyszenie Rada Rodziców przy Centrum Zajęć Pozaszkolnych nr 1 w Łodzi [609469]

## Łódź Rewolucji 1905r. 78 80
 * Stowarzyszenie "Dla Człowieka" [78384]
 * Stowarzyszenie Jazzowe "Melomani" w Łodzi [143011]
 * Stowarzyszenie INTV [273245]

## Łódź Plac Zwycięstwa 1 
 * Stowarzyszenie Filmowe "SEMAFOR" [143921]
 * Stowarzyszenie "PROCINEMA" [232191]
 * Stowarzyszenie Miłośników Off Kultury "Smok" [224888]

## Łódź Kopcińskiego 22 
 * Stowarzyszenie Osób po Zabiegach Chirurgicznych Krtani [226018]
 * "Stowarzyszenie Incus - Dla Wspierania Rozwoju Otolaryngologii Łódzkiej" [244665]
 * Polskie Stowarzyszenie Specjalistów Fizjoterapii [521497]

## Łódź Gdańska 32 
 * Stowarzyszenie Inicjatyw Edukacyjno-Artystycznych [335365]
 * Stowarzyszenie Promocji i Inicjtyw Artystycznych "OPERATIVA" [326852]
 * Akademickie Stowarzyszenie "Ventus Optimus" [624655]

## Łódź Żubardzka 3 
 * Stowarzyszenie Inwalidów "Arka" przy Spółdzielni Mieszkaniowej im. M. Reja [310879]
 * Stowarzyszenie Odbiorców Kablowej Telewizji Satelitarnej Rej-Sat [334322]

## Łódź Żeromskiego 115 
 * Stowarzyszenie Absolwentów Zespołu Szkół przy Ulicy Żeromskiego 115 [203564]
 * Stowarzyszenie Śpiewacze "Echo" [69849]

## Łódź Łąkowa 11 
 * Stowarzyszenie Sztuka Projektowania [147553]
 * Stowarzyszenie "Rotary Klub Łódź-4 Kultury" [181800]

## Łódź Wólczańska 164 11
 * Stowarzyszenie "Bratnia Pomoc" [616824]
 * Stowarzyszenie Ogrodowe "Cichy Zakątek" [628066]

## Łódź Wigury 12A 
 * Ogólnopolskie Stowarzyszenie dla Reprywatyzacji [131881]
 * Stowarzyszenie Pilotów Wycieczek w Łodzi [238470]

## Łódź Waryńskiego 13 36
 * Stowarzyszenie Inicjatyw Socjologicznych "Interakcja" [237720]
 * Stowarzyszenie "M.Łodzi" [295978]

## Łódź Tymienieckiego 3 
 * Stowarzyszenie Teatralne "Chorea" [194146]
 * Polskie Stowarzyszenie Strategii Twórczych [508438]

## Łódź Tuwima 34 
 * Stowarzyszenie Robotników Chrześcijańskich w Łodzi [147266]
 * Stowarzyszenie Literackie "AKANT" [176319]

## Łódź Szczecińska 74 
 * Stowarzyszenie Rozwoju Kadr [265495]
 * Stowarzyszenie na Rzecz Rozwoju Bezpieczeństwa Pracy [840454]

## Łódź Sowińskiego 50/56 
 * Stowarzyszenie Przyjaciół Piętnastki [299451]
 * Stowarzyszenie na rzecz rozwoju przyszkolnej bazy sportowej "Zamiast Trzepaka" [468593]

## Łódź Sienkiewicza 55 
 * Stowarzyszenie "Instytut Nowych Technologii" [216649]
 * Stowarzyszenie Polskich Klubów Rotary "Dystryktu 2231 Rotary International" [481209]

## Łódź Różyckiego 5 
 * Stowarzyszenie Absolwent [61615]
 * Stowarzyszenie Absolwentów i Przyjaciół ZSPŁ [599074]

## Łódź Rzgowska 17A 
 * Stowarzyszenie Nowa Europa [206403]
 * Stowarzyszenie "Instytut Kobiet" [220309]

## Łódź Próchnika 5 
 * Stowarzyszenie Samopomocowe "Abakus" [207222]
 * Stowarzyszenie "Euroconnect- Razem Łatwiej" [209975]

## Łódź Piłsudskiego 141 
 * Stowarzyszenie Użytkowników Terenu Anilana [329666]
 * Stowarzyszenie Strzelecko-Kolekcjonerskie C4 GUNS [718012]

## Łódź Piotrkowska 92 
 * Stowarzyszenie Penitencjarne Patronat - Oddział w Łodzi []
 * Stowarzyszenie Niezależna Edukacja Otwarta [229050]

## Łódź Piotrkowska 77 
 * Stowarzyszenie Promocji Studenckiej [159420]
 * Łódzkie Stowarzyszenie Pomocy Dzieciom "Skrawek Nieba" [307848]

## Łódź Piotrkowska 29 
 * Stowarzyszenie Promocji i Wspierania Rozwoju Miasta "Łódź Obiecana" [145009]
 * Stowarzyszenie Promocji i Wspierania Rozwoju Miasta Łodzi "Łódź Obiecana" [145009]

## Łódź Piotrkowska 203/205 
 * Stowarzyszenie Młodej Lewicy Demokratycznej Regionu Łódzkiego [104086]
 * Stowarzyszenie "Łódź Filmowa" [305805]

## Łódź Piotrkowska 17 
 * Stowarzyszenie Rodziców i Przyjaciół Dzieci Niewidomych i Słabowidzących "Promyk" [151720]
 * Stowarzyszenie Abstynentów "U Siebie" [393608]

## Łódź Olimpijska 9 
 * Stowarzyszenie Pomocy Dzieciom i Osobom Starszym "Puls" [31991]
 * Stowarzyszenie Gradiam [285858]

## Łódź Milionowa 14 
 * Stowarzyszenie Przyjaciół Szpitala Im. Dr Karola Jonschera w Łodzi [223418]
 * Stowarzyszenie Przyjaciół Miejskiego Centrum Medycznego im. dr Karola Jonschera w Łodzi [703186]

## Łódź Kusocińskiego 53 
 * "Stowarzyszenie Użytkowników Parkingu w Łodzi przy ul. Kusocińskiego 53" [246240]
 * Stowarzyszenie Społeczny Komitet Parkingu Osiedlowego [329876]

## Łódź Kusocińskiego 104A 
 * Stowarzyszenie Użytkowników Parkingu "Auto-Parking" [100366]
 * Stowarzyszenie "Parking 104B" [456019]

## Łódź Krzemieniecka 2A 
 * Stowarzyszenie "Terapia i Teatr" [113656]
 * Stowarzyszenie "Obszary Kultury" [300908]

## Łódź Kościuszki 80/82 301
 * Stowarzyszenie Ochrony Praw Zwierząt "Jazgot" [667953]
 * Polskie Stowarzyszenie Core Energetics [669676]

## Łódź Kościuszki 48 
 * Stowarzyszenie Hodowców Kotów Rasowych w Polsce III Oddział Łódź [10966]
 * Stowarzyszenie Charytatywne "Słuchaj Swego Serca" [250227]

## Łódź Kościuszki 33 35
 * Stowarzyszenie Architektów Polskich Oddział w Łodzi [178455]
 * Stowarzyszenie "Towarzystwo Kulturalno-Handlowe Polska-Izrael" [441990]

## Łódź Kopcińskiego 8/12 
 * Stowarzyszenie Absolwentów i Przyjaciół Wydziału Prawa  Administracji Uniwersytetu Łódzkiego [673980]
 * Europejskie Stowarzyszenie Studentów Prawa Elsa Łódź [851145]

## Łódź Kopcińskiego 29 
 * Łódzkie Stowarzyszenie Nauczycieli i Dyrektorów Szkół "Innowator" [60746]
 * Stowarzyszenie Dyrektorów i Nauczycieli Centrów Edukacji Zawodowej [163546]

## Łódź Kopcińskiego 1/3 
 * Stowarzyszenie "Węzeł" [151685]
 * Stowarzyszenie Lokalne Salezjańskiej Organizacji Sportowej przy Parafii św. Teresy [12253]

## Łódź Kopcińskiego 1 3
 * Stowarzyszenie Małych Dzieci [149111]
 * Katolickie Stowarzyszenie Dziennikarzy-Oddział w Łodzi [154761]

## Łódź Komuny Paryskiej 5A 
 * Stowarzyszenie Naukowo-Techniczne Inżynierów i Techników Rolnictwa - Oddział w Łodzi [166621]
 * Stowarzyszenie "Filmowo-Muzyczna Odyseja" [401996]

## Łódź Kolińskiego 26 
 * Stowarzyszenie Dobroczynności im. Św. Jana Pawła II [149579]
 * Katolickie Stowarzyszenie Niepełnosprawnych Archidiecezji Łódzkiej [143115]

## Łódź Hipoteczna 27 6
 * "Ludzie Wolności" - Stowarzyszenie Ochrony Dziedzictwa Narodowego [242272]
 * "Feniks - Stowarzyszenie Pomocy Ofiarom Przestępstw i Wypadków Drogowych" [253481]

## Łódź Gorce 10B 
 * Stowarzyszenie Klub Yakumo-Goto [289201]
 * Stowarzyszenie Ścieżka Kobiety [722744]

## Łódź Gdańska 112 
 * Stowarzyszenie Miłośników Kotów - Cat Club Łódź [238826]
 * Stowarzyszenie Hodowców Kotów Supreme Cat Club [478700]

## Łódź Elektronowa 8 
 * Stowarzyszenie Kupców Polskich "Sklep dla Ciebie" [116908]
 * Łódzkie Stowarzyszenie Przewoźników [800280]

## Łódź Czernika 1 3
 * Stowarzyszenie Eksploracyjno-Historyczne "Grupa Łódź" [280671]
 * Ogólnopolskie Stowarzyszenie Kibiców "Tylko Widzew" [283841]

## Łódź Broniewskiego 1A 
 * Stowarzyszenie Rodzin Katolickich Archidiecezji Łódzkiej [134190]
 * Stowarzyszenie Katolickich Ośrodków Adopcyjnych [682841]

***
Przemigrowano z pada https://pad.hs-ldz.pl/eGNGJ16sQMOij4Kgs07jqA. Znajdziesz tam historię edycji sprzed migracji.
***