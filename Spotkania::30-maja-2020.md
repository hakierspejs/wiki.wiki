# Spotkanie 30 maja 2020

Lista obecności:
1. Beniamin
2. Kacper Sz. (twoja_stara_zapierdala)
3. kpc
4. Marti
5. Jacek (d33tah)
6. Aleksy
7. BluRaf
8. TadeusTaD
9. kujaw
10. Keijo

## hackyeah - dyskusja

## Hakierspejs w Lubaczówce :D

## Hack-piknik?

[Park na zdrowiu](https://pl.wikipedia.org/wiki/Park_na_Zdrowiu)

Trzeba sprawdzić pogodę

Sobota czy wtorek?

Altanki

Sobota
szósty czerwca? Boże Ciało?

## Opis eventu na meetupie

Po kilkumiesięcznej przerwie, nieśmiale wychylamy się z piwnic żeby sprawdzić czy pył radioaktywny już w całości opadł. Spotkamy się przy altance w parku Zdrowie. Można ją znaleźć tutaj:

https://goo.gl/maps/DbcVDykxyF24SfBw9

https://www.openstreetmap.org/#map=20/51.76778/19.41256

**Uwaga**: bezpieczeństwo przede wszystkim! Weźcie maseczki i płyn do dezynfekcji. Starajmy się trzymać rozsądny dystans i unikać tłumów w drodze do parku. Pamiętajmy, że pandemia ciągle trwa i czasem można przejść ją bezobjawowo i zarażać innych - a czasem bardzo poważnie zachorować.

Proponuję wziąć też ciepłe ciuchy, parasol, kocyk, jedzenie i picie.

Tak jak na poprzednich spotkaniach, użyjemy wypróbowanej formuły: nie mamy ściśle ustalonej agendy i każdy może na szybko zaproponować temat albo projekt.

[Może tu się zbierzemy?](https://www.google.com/maps/@51.7686663,19.4151501,3a,75y,332.48h,84.48t/data=!3m8!1e1!3m6!1sAF1QipO34Ep83KqVhigZF6M-Hoz12l_JYqZURPS-4r4G!2e10!3e11!6shttps:%2F%2Flh5.googleusercontent.com%2Fp%2FAF1QipO34Ep83KqVhigZF6M-Hoz12l_JYqZURPS-4r4G%3Dw203-h100-k-no-pi-0-ya101.67586-ro-0-fo100!7i8704!8i4352)

## Kubernetes

- K3s (dobrze to piszę?)
- MiniKube

## Dyskusja o GSoC

## [Piękna altana](https://goo.gl/maps/DbcVDykxyF24SfBw9)

## Zmywarka do psa
https://www.youtube.com/watch?v=WcdSovsMxR4
https://www.youtube.com/watch?v=Y-rmzh0PI3c
https://www.whitemad.pl/pralka-dla-psa-lub-kota-wykapie-go-i-wysuszy-za-ciebie/

![](https://www.whitemad.pl/wp-content/uploads/2019/04/pralka_dla_psa_whitemad10-768x509.jpg)
![](https://i.redd.it/q3m61rys1a321.jpg)
## Ogórek dziadziunia
Dobre ogórki
https://www.ogrodekdziadunia.pl/sklep/przetwory-z-warzyw/ogorki-kiszone-900ml/

![](https://www.ogrodekdziadunia.pl/wp-content/uploads/2017/07/Og%C3%B3rki-kiszone.jpg)

Z Lidla są denne
Chyba, że bezglutenowe xD
:: zależy, jak dla kogo


## Bot do Mumble (dźwiękowy)

https://github.com/matthieugrieger/mumbledj
https://github.com/matthieugrieger/mumbledj/tree/master/vendor/github.com/layeh/gumble/_examples/mumble-audio-player

## Python

## Anom, Pleroma, Mastodon
Fediwersum

## Jacek pisze serwer HTTP

```python
import asyncio
from html import escape

routing = {}
def dopisz_route(url):
    def inner(f):
        routing[url.encode()] = f
        return f
    return inner

@dopisz_route('/papiez2')
def papiez():
    return '<video controls src="https://thumbs.gfycat.com/DeterminedSpeedyImperatorangel-mobile.mp4">'

@dopisz_route('/self')
def daj_kod():
    with open('asyncserwer.py') as f:
        return '<pre>' + escape(f.read())

async def obsluz_ziomka(reader, writer):
    request = await reader.read(100)
    url = request.split(b'\n')[0].split()[-2]
    odpowiedz = b'HTTP/1.1 200 OK\nContent-Type: text/html; charset=UTF-8\n\n'
    if url in routing:
        odpowiedz += routing[url]().encode()
    else:
        odpowiedz += b'<pre>'
        odpowiedz += b'\xf0\x9f\x98\x88\n' + b'\ndales mi requesta:\n' + request
        odpowiedz += b'\n\nwydaje mi sie ze URL to: %r' % url
        odpowiedz += b'</pre><br />Znam takie sciezki:<br/>'
        for klucz in routing:
            odpowiedz += b'<a href="' + klucz + b'">' + klucz + b'</a>' +  b'<br />'
    writer.write(odpowiedz)
    await writer.drain()
    print("Close the connection")
    writer.write_eof()
    await writer.wait_closed()

async def main():
    server = await asyncio.start_server(
            obsluz_ziomka, '0.0.0.0', 2137)
    async with server:
        await server.serve_forever()

asyncio.run(main())
```

## Śpiewanie barki

__Ta strona została wygenerowana automatycznie w oparciu o adres URL: https://pad.hs-ldz.pl/5MhNsEmsQTqIIP3307563g ; data odczytu (R/M/D): 2021-03-03__