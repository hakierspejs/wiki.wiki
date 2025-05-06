## Pad

**Opis:** spejsowy notatnik https://pad.hs-ldz.pl; zastosowanie np. notatki ze spotkań

**Koszty:** 0 (musi być gdzieś hostowany; aktualnie jest to nasza VMka od HSWAW)

**Migracja:** self-hosted, więc gdzieś przenieść nie problem, przeniesienie samych treści może być bardziej problematyczne, ale notatki opierają się na kodzie źródłowym a'la Markdown, więc jest to rabialne
Część treści była/jest migrowana z Padów na Wiki.

**Kto kontroluje:** @d33tah

## Grafana

**Opis:** [https://grafana.hs-ldz.pl/](https://grafana.hs-ldz.pl/)

**Koszty:** 0 (musi być hostowany)

**Migracja:** self-hosted, na naszej VMce

**Kto kontroluje:** @d33tah, @pmysl

## Wiki
**Opis:** Właśnie się na nim znajdujesz. Służy do spisywania ważnych informacji dotyczących działalności Spejsu. Korzystamy z Wiki na GitHubie.

**Koszty:** 0

**Migracja:** Trzeba ręcznie przenieść strony (lub napisać skrypt, który to zautomatyzuje – chyba, że znajdzie się coś gotowego); zginą historie edycji.

**Kto kontroluje:** każdy, kto ma uprawnienia do spejsowego GitHuba

## [At](https://at.hs-ldz.pl)
**Opis:** Pokazuje, kto aktualnie jest w Spejsie. Opiera się o skanowanie sieci wifi i matchowanie urządzeń po adresach MAC. Jeśli nie ma cię w Acie, zarejestruj się na [at.hs-ldz.pl](https://at.hs-ldz.pl) i dodaj adres MAC swojego urządzenia. W przypadku nowszych urządzeń mobilnych, zwróć uwagę na to, by wyłączyć funkcję rotowania ("anonimizacji") adresu MAC w ustawieniach połączenia sieciowego.

**Koszty:** 0, pomijając koszty działania sieci wifi w spejsie (która i tak jest potrzebna) oraz prąd do RPi, na których chodzi "spejsowy" moduł od ata

**Migracja:** Napisany lokalnie soft, nie mam pewności (~kpc), ale chyba skonteneryzowany.

**Kto kontroluje:** @thinkofher, @pmysl

## Współdzielony kalendarz i lista kontaktów
Więcej: [[Współdzielony kalendarz i lista kontaktów]]

## Trello
**Opis:** Spejsowy Kanban board. Odnotowujemy tam rzeczy do zrobienia w Spejsie i odhaczamy, co już zostało zrobione.

**Zastąpione przez [Wekana](https://board.hs-ldz.pl).**

**Koszty:** 0

**Migracja:** jest w planach, prawdopodobnie na Phabricatora (choć pytanie, co z tym, że projekt został porzucony), ale będzie musiała być zrobiona ręcznie

**Kto kontroluje:** @d33tah – admin, ale pozostałe osoby też mogą zapraszać nowych członków