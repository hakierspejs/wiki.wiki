## mautrix-telegram (aktualnie używany)
0. Wyłącz wcześniejsze bridge (o ile są)
1. Dodaj **@hslbridgebot** na telegramie
2. Daj mu admina, jeśli chcesz aby forwardowały się reakcje
3. Dodaj **@telegrambot:hs-ldz.pl** na Matrixie
4. Daj mu uprawnienia moderatora, aby mógł usuwać wiadomości puppetów z Telegrama, synchronizować zdjęcie pokoju i nazwę grupy z Telegramem
5. Na matrixie wpisz `!tg bridge <id>` (poleceniem `/id` na Telegramie sprawdzisz to, co masz wpisać w `<id>`)
6. A potem `!tg continue`
7. voila

## Matterbridge (legacy)
1. utworzyć kanał na Telegramie
1. zaprosić rawdatabot: https://www.alphr.com/find-chat-id-telegram/
1. ustalić chat ID
1. utworzyć kanał na Matriksie
1. wejść na serwer HSŁ
1. `vi /etc/matterbridge/matterbridge.toml`
1. `service matterbridge restart`
1. ...
1. profit
