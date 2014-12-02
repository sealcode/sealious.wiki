#Issues
Na każdym spotkaniu rozwiązujemy jakiś issue z Githuba. Nie robimy żadnego przyrostu, który nie jest nastawiony na rozwiązanie issue. Jeżeli przychodzi nam nowy pomysł na przyrost lub widzimy jakiś błąd, raportujemy to jako issue.

_Rozwiązane issues zamykamy i dodajemy **komentarz** o zamknięciu!_

#Branche
Każdego issue tworzymy jako brancha tworzonego na branchu `dev`. Nazywamy nowy branch `issue#*`, gdzie `*` to numer issue'a. Po dokonaniu zmian:
* pullujemy `dev`
* mergujemy naszego brancha `issue#*` do spullowanego `dev`a
* rozwiązujemy potencjalne konflikty
* puszujemy `dev`a
* sprawdzamy jeszcze raz, czy wszystko działa poprawnie
* jeżeli tak, to mergujemy brancha `dev` do `master` z flagą --no-ff. Jeżeli ten merge zamyka https://help.github.com/articles/closing-issues-via-commit-messages/jakąś issue, to nadajemy commitowi odpowiedzialnemu za mergowanie tytuł "closes #34" (numer 34 przykładowy). Vide [składnia tytułów commitów](https://help.github.com/articles/closing-issues-via-commit-messages/)