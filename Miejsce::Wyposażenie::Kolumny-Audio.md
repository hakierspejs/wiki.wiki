Możliwość strumieniowania audio do kolumn w Mainroomie z własnych komputerów dostępna jest dla osób posiadających system operacyjny obsługujący serwer Pulseaudio bądź standard Pipewire (np. Linux, FreeBSD, NetBSD). W momencie, gdy nie posiadasz komputera z systemem obsługującym Pulseaudio lub standard Pipewire, istnieje możliwość użycia jednego z dostępnych komputerów w siedzibie HSŁ, które podłączone są do sieci przewodowo.

## Korzystanie z kolumn audio przez wewnętrzną sieć w HSŁ

Aby móc skorzystać z tej możliwości wystarczy upewnić się, że jesteś połączony w lokalnej sieci siedziby HSŁ i wykonać poniższe polecenie:

``pactl load-module module-tunnel-sink server=tcp:<adres-ip-receivera>``

Gdzie *adres-ip-receivera* możesz odczytać z naklejki, która jest umieszczona na wzmacniaczu. 

Po zakończonym użyciu kolumn można usunać wirtualne urządzenie:

``pactl unload-module module-tunnel-sink``

## Szczegóły techniczne

Receiver audio oparty jest o Raspberry PI 1 Model B, który posiada zainstalowanego Alpine Linux z uruchomionym serwerem Pulseaudio. SBC podpięte jest przewodowo do switcha 100 Mbps. 

Testy wykazały, że łącząc się po sieci WLAN można czasem spodziewać się cięcia dźwięku, stąd zaleca się być połączonym przez Ethernet. 