# Nieoficjalne spotkanie HSŁ 26 grudnia 2020 + nocka 26/27 grudnia -- notatki

## Obecni:

1. kpc
1. stateless
1. BluRaf
2. keijo
3. mizu
4. Aleksy Cyt

## Co słychać?
- BluRaf naprawia/konserwuje/ulepsza Amigę znajomego (tutaj ogrniczyło się to do wymiany kondensatorów) i swojego Famicoma
	- Amiga ok, Famicom nie przeżył :( -- łączymy się w bólu
- Stateless poznaje HS
- Keijo, mizu, kpc -- LDAP
	- na początku były próby z OpenLDAP-em, ale ostatecznie Keijo się poddał
	- stawianie hypervisora libvirt na Blade 1
		- VM-ka z CentOS-em pod FreeIPA -- sam OS stawiali Keijo z mizu po 3 w nocy
- kpc -- z braku możliwości kupna w sklepie ze względu na sezon świąteczny, udało się zlutować kabel/przelotkę null modem do RS232
	- została użyta do dostania się po porcie konsolowym do switcha 3com
	- udało się zresetować hasło do switcha
	- na switchu zostało ustawione IP i można zarządzać nim przez sieć; dostęp jest przez HTTP lub Telnet, z SSH jest problem, bo to jest switch z 2003 roku i jest problem z dostępnością wspieranych przezeń algorytmów szyfrowania, wymiany kluczy itp. na współczesnych systemach operacyjnych
	- na ten moment wszystkie porty zostały przypisane do jednego VLAN-u (VLAN ID 1), bo wcześniej tak nie było
- Aleksy naprawił (czy w zasadzie skonfigurował nową) Tasmotę, ale nie została podłączona
- Aleksy zmodernizował układ sterowania zamkiem, breadboard został zastąpiony płytką uniwersalną
- sprawdziliśmy, czy w kablu od Toyi dostępny jest sygnał telewizyjny
	- analogowo dostępne są: TVP1, TVP2, TVP3 Łódź, Polsat, TVN, TV Puls i TV Toya
	- cyfrowo -- nie sprawdzałem, może następnym razem wezmę tuner DVB-T, bo DVB-C nie mam (a kablówki często udostępniają główne, bezpłatne kanały w formie DVB-T, a nie DVB-C); ewentualnie można popróbować z RTL-SDR
	- radio (w sensie sygnał komercyjnych stacji radiowych) -- nie sprawdzałem
- odkurzono podłogę w HS-ie i wyniesiono śmieci
- Fujitsu poległo, padło i nie wstaje, BIOS generuje tylko jakiś akustyczny sygnał błędu poprzez PC speaker
	- trzeba odczytać, co to za błąd, ewentualnie ogarnąć skądś inny RAM i sprawdzić, czy podmiana nie pomoże
- pfSense został ustawiony tak, by nazwy, pod którymi rejestruja sie hosty w DHCP, resolve'ował w DNS-ie

__Ta strona została wygenerowana automatycznie w oparciu o adres URL: https://pad.hs-ldz.pl/_Dn2piHkRsejKPrkBbRAbQ ; data odczytu (R/M/D): 2021-03-03__