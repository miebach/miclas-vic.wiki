## ExecuteSQL()

### Beispiel: `Ändern des Adresstyps` im aktuellen Datenatz:

    typ_neu := "KD";
    interne_adressnummer = format("%i",m_InterneAdressnummer);
    sql := "UPDATE Adresse SET KZAdresstyp = '" + typ_neu + "' ";
    sql := sql + "WHERE InterneAdressnummer = " + interne_adressnummer;
    ExecuteSQL(v_SQL);


## Tabellen und Feldnamen 

### Benutzer

Nutzer.NRBenutzer 

Entspricht im Trigger der auslesbaren Variable `m_Benutzernummer`
