# Selbst deklarierte Funktionen

Am besten im Kopf des Triggers. Grundgeruest:

    function myFunction(a, b)
      return x;
      ...
      return y;
    end;

Rekursion ist moeglich. 

Programm stoppen aus einer Funktion heraus, fuehrt zum sofortigen Ende des MiCLAS.exe Prozesses:

    abort [wert]; // wert kann angegeben werden