# Variablen

Allgemein auslesbare Variablen:

* m_Benutzernummer `integer` (Gruppe läßt sich scheinbar nicht auslesen?)
* m_strBenutzername `string`
* m_bSuperuserJN `boolean` (0 oder 1)
* m_lFunction `integer`
<pre>
Nur in den Triggertypen "Vor SQL-Update" und "Nach SQL-Updates"
Hier kann der aktuelle Modus ausgelesen werden.
2 -> Ändern
3 -> Kopieren
9 -> Neu
</pre>

# Funktionen

### format()

Formatierung, entsprechend wie in `C`. Beispiel:

    format("%i",m_Benutzernummer)



