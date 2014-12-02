Chip - to struktura danych pozwalających modułom komunikować się między sobą. Każdy moduł ma zadeklarowane jakie chipy definiuje (w pliku package.json w polu prometheus-defines) oraz jakich chipów wymaga (w pliku package.json w polu prometheus-requires). W szczególności moduł jest chipem, co oznacza, że moduł może wymagać innego modułu.

Każdy developer może zdefiniować własny chip, ponieważ każdy moduł może definiowac własne chipy. Każdy taki chip musi należeć do któregoś z 4 typów chipów

##Typy chipów
Typy chipów nie są dostępne do edycji dla dowolnego developera, w odróżnieniu od samych chipów. 
W tej chwili mamy następujące typy chipów:
 * channel
 * service
 * resource-type
 * module