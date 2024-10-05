# Instrukcja drukowania z OctoPrinta

Aby wydrukować daną rzecz przy użyciu Octoprinta z drukarki 3D warto upewnić się, czy drukarka jest sprawna oraz włączona. 
0. Sprawdź, czy drukarka jest sprawna, działa oraz czy **jej podłoże jest poprawnie skalibrowane** oraz czyste aby móc drukować na niej. Do tego upewnij się, że w danym momencie nic nie jest drukowane. 
1. Upewnij się, że do drukarki 3D załadowany został filament prawidłowego rodzaju, który wybrany został w programie slicującym (Cura, PrusaSlicer, Orca).
2. Wejdź na [octoprint.spejs](http://octoprint.spejs) (Link działa jedynie w siedzibie hackerspace) i wybierz używaną przez siebię drukarkę w swoim projekcie. 
3. Zaloguj się do octoprinta używając danych do logowania, które wspomniane są przy wyborze drukarki. 
4. Po zalogowaniu upewnij się, że drukarka prawidłowo komunikuje się z OctoPrintem przez łącze Serial. Jeśli występują dane problemy, spróbuj dokonać restartu drukarki lub sprawdź czy kabel USB jest podłączony z serwerem w miejscu z drukarkami. 
5. Wgraj plik gcode, który został wygenerowany przez wcześniej użyty slicer twojego wyboru (Cura, PrusaSlicer, Orca) przy pomocy 'Upload to Octoprint'. Pamiętaj o wyborze poprawnego katalogu w celu uploadu pliku. 
6. Wyszukaj i wybierz plik gcode, który został przez ciebie wysłany na serwer. W tym momencie możesz kliknąć 'Print'. 