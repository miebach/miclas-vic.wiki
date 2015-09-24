
### Entwicklung und Test

* Fuer Test und Entwicklung von allgemeinen Trigger Funktionen eignet sich zB. der Trigger 'Vor Aendern - Auftrag', da hier lediglich die Taste F2 im Auftrag den Trigger ausloest.
* Wenn der Trigger zudem mit `return false;` beendet wird, ist ein mehrfacher Aufruf mit F2 leicht moeglich.
* Es kann in der Entwicklung ggfs. einfacher sein, fuer die Trigger-Bearbeitung und den testweisen Trigger Aufruf jeweils eine separate MiCLAS Instanz zu verwenden.

### nach Neu

Wird nach dem Bearbeiten und Speichern eines neu angelegten Datensatzes ausgelöst. Das heißt die SQL Schreib-Operation ist abgeschlossen, alle Felder sind geschrieben, der Tabellen-Index existiert und kann ausgelesen werden.


### Vor SQL-Update
Hier kann der aktuelle Modus mit `m_lFunction` ausgelesen werden. Siehe https://github.com/miebach/miclas-vic/wiki/Variablen,-Funktionen,-SetField

### Nach SQL-Update
Hier kann der aktuelle Modus mit `m_lFunction` ausgelesen werden. Siehe https://github.com/miebach/miclas-vic/wiki/Variablen,-Funktionen,-SetField