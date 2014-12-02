W aktualej, mongowej implementacji bazy danych przechowujemy dwie kolekcje - `resources` i meta.

##kolekcja Meta:
zawiera w sobie dokumenty o strukturze:
```
{
    key: "string",
    value: //whatever
}

```
Opisujemy w niej dane o danych w bazie, np. pierwszy wolny ID