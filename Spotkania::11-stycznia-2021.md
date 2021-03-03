Nieoficjalne spotkanie HSŁ 11 stycznia 2021 – notatki
=

Obecni
-
1. BluRaf
2. TadeusTad
3. Aleksy Cyt
4. kpc

Co zrobiono
-
* Aleksy naprawił zamek
* Podjęto próbę zmontowania kabla serial do rzutnika (BluRaf)
	* okazało się, że z pinów w gnieździe rzutnika opisanych jako GND, rzutnik akceptuje masę tylko na środkowym pinie
	* ale zorientowaliśmy się za późno, kiedy już kupiony wcześniej wtyk DIN do rzutnika był przylutowany do kabla
	* próba rozlutowania i przelutowania masy na ten środkowy pin poskutkowała zniszczeniem wtyku
* zainstalowano LibreELEC na RPi mającej robić za media serwer (kpc)
	* użyto innej karty SD, niż pierwotnie umieszczona w RPi, żeby nie kasować tego, co tam było wcześniej
	* stara karta jest zamocowana do RPi, nie umieszczona w slocie
* podjęto próbę zastanowienia się nad optymalnym miejscem dla rzutnika (kpc, BluRaf)
	* PROBLEM: rzutnik MUSI stać lub wisieć blisko ściany – ze względu na swoją specyfikę i przystosowanie do takiej pracy (wyświetlanie obrazu nie na wprost od obiektywu, lecz lekko w górę), inaczej obraz jest wyświetlany na suficie i nie bardzo jest jak cokolwiek z tym zrobić
	* próbowaliśmy bawić się korekcją trapezową (keystone), ale to na dłuższą metę nie pomaga
	* przetestowano skrypt Jacka do obsługi rzutnika – robi robotę

__Ta strona została wygenerowana automatycznie w oparciu o adres URL: https://pad.hs-ldz.pl/cHnpTqcKREyNJrLi4TxUdQ ; data odczytu (R/M/D): 2021-03-03__