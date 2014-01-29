## if

    if (wahl > 2) then
      x := 1;
    else
      MsgBox("OK");
    endif;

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

