## MessageBox

MessageBox("Popup Nachricht");


## listbox(msg, eintrag0, eintrag1, ...)

Zeigt ein popup mit einer Auswahlliste und gibt das gewählte Element zurück. Außerdem gibt es einen Abbrechen Button in der Liste.

Parameter sort = false übergeben, sonst wird die Liste im Popup sortiert!

## listboxindex

Wie listbox, gibt aber den 0-basierten Index des Eintrags zurück (0,1,2..). Der Index entspricht der Reihenfolge im Funktionsaufruf, nicht der ggfs umsortierten Reihenfolge im Popup.

## multilistbox und multilistboxindex

Wie listbox / listboxindex, es können aber mehrere Elemente usgewählt werden. Rückgabe-Wert ist Set, siehe Datentypen