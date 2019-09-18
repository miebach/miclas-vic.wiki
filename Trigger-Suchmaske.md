# Trigger Typ "Suchmaske"

**Achtung, nach jeder Änderung des Triggers muss vor der Anwendung die entsprechende Maske neu geöffnet werden (zB Adresse, Auftrag)**

* Es ist möglich, die Suchmaske um weitere Auswahlfelder zu erweitern.
* Wildcard-Suche mit * oder ? ist mögllich.
* Zusätzliche Sortierkriterien in der Suchmaske - auch absteigend.
* Durch SQL Unterabfragen lassen sich auch verknüpfte Tabellen durchsuchen, siehe Beispiel 29 in der Hilfe

_Siehe in der Hilfe: Tipps > Trigger > VIC-Funktionen, dort:_

* SetSuchmaskeInhalt 
* SetSuchmaskeSortierung
* SetSuchmaskeVorbelegung

_Siehe in der Hilfe: Tipps > Trigger > Beispiele > Suchmaskenerweiterungen_

## SetSuchmaskeSortierung

Der 3. Parameter ist der 1-basierte Index in der Liste. Er wird ermittelt, indem man die bereits bestehenden Einträge in der Liste "Sortierung" (unten in der Suchmaske) zählt und dann 1 addiert. D.h. bei 2 bestehenden Einträgen "default" und "Matchcode" bekommt der nächste Eintrag die Nummer 3.


