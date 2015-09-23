# Selbst deklarierte Funktionen

Am besten im Kopf des Triggers. Grundgeruest:

  function myFunction(a, b)
    return x;
    ...
    return y;
  end;

Rekursion ist moeglich. 

Kompeltten Trigger beenden aus einer Funktion heraus:

  abort [wert]; // wert kann angegeben werden