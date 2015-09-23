## Trigger Abbruchbedingung

    return false;

## if

    if (wahl > 2) then
      x := 1;
    else
      MsgBox("OK");
    endif;

## UND

    if (wahl > 2) & (wahl < 4) then

## ODER

    if (wahl > 2) | (wahl < 4) then

## repeat

    repeat
      ...
      wahl := ...;
    until (wahl <> "");


## for next

    for i := x1 to x2 
      Anweisungen ...
    next i

Alternativ zum Herunterzählen:

    for i := x1 downto x2 

Aktuellen Durchlauf abbrechen, weiter mit dem nächsten Durchlauf:

    continue i

Schleife abbrechen, weiter mit der danach folgenden Anweisung:
    
    break

