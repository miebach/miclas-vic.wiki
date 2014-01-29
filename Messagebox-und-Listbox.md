## MessageBox

    MessageBox("Popup Nachricht");


## listbox(msg, eintrag0, eintrag1, ...)

Zeigt ein Popup mit einer Auswahlliste und gibt das gewählte Element zurück. Außerdem gibt es eine `Abbrechen` Schaltfläche in der Liste.

Immder den Parameter `sort = false` übergeben, sonst wird die Liste im Popup sortiert!

Alternativ können die Einträge als Array übergeben werden:

    eintraege := Array(eintrag0, eintrag1,...);
    ergebnis := listbox(msg, eintraege);



## listboxindex

Wie `listbox`, gibt aber den 0-basierten Index des Eintrags zurück (0,1,2..). Der Index entspricht der Reihenfolge im Funktionsaufruf, nicht der ggfs umsortierten Reihenfolge im Popup.

## multilistbox und multilistboxindex

Wie ´listbox´ und ´listboxindex´, es können aber mehrere Elemente ausgewählt werden. Der Rückgabe-Wert ist ein ´set´, siehe https://github.com/miebach/miclas-vic/wiki/Datentypen