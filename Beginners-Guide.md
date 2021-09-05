**(EN)** This is a short guide for people with no coding experience to learn the fundamentals of pilang. (If you do have coding experience, the [[normal Guide|Guide]] will be the better choice for you.) THIS PAGE IS WORK IN PROGRESS

**(DE)** Hier finden Sie eine kurze Übersicht über die wichtigsten Funktionalitäten von pilang. Sollten Sie bereits Programmiererfahrung haben, ist der normale [[Guide]] besser für Sie geeignet.

# DIESE SEITE IST NOCH NICHT FERTIG

pilang ist eine imperative Programmiersprache, das heißt, dass ein Programm aus einer Liste von Befehlen besteht, die in einer vorgegebenen Reihenfolge ausgeführt werden (weitere Beispiele von imperativen Programmiersprachen sind Java, Python, oder auch Scratch). Jeder Befehl wird von einem Semikolon abgeschlossen.

# 1. Variablen

## 1.1 Grundlagen von Variablen

Variablen sind kleine Speichereinheiten, die aus einem Namen, einem Datentyp und einem Wert bestehen. Eine Variable könnte zum Beispiel `age` heißen, vom Typ `int` (Ganzzahl) sein und den Wert `13` haben. Der Befehl, um eine neue Variable zu erstellen, ist nach dem folgenden Muster aufgebaut: `<Typ> <Name> = <Wert>;`, wobei `<Typ>` durch den Datentyp (hier `int`), `<Name>` durch den Namen (hier `age`) und `Wert` durch den Wert (hier `13`) ersetzt wird. Für dieses Beispiel lautet der Befehl also:
```pilang
int age = 13;
```

Variablen heißen Variablen, weil ihr Wert *variabel* ist, also nachträglich änderbar. Um den Wert einer bereits bestehenden Variable neu zu setzen, verwendet man einen Befehl nach dem Muster `<Name> = <Wert>;`, wobei `<Name>` wieder durch den Namen (`age`) und `<Wert>` durch den neuen Wert zu ersetzen ist. Im folgenden Beispiel wird `age` vom bisherigen `13` auf `14` gesetzt:
```pilang
age = 14;
```

Es wäre witzlos, einen Wert zu speichern, könnte man ihn nicht wieder aufrufen. Um den Wert einer Variable zu verwenden, schreibt man einfach `<Name>` den Namen der Variable. Im folgenden Beispiel wird eine neue Variable `personAge` erstellt, der direkt der Wert der Variable `age` zugewiesen wird:
```pilang
int personAge = age;
```
Es sollte darauf hingewiesen werden, dass der Wert von `personAge` unverändert bleibt, wenn man den Wert von `age` ändert. Mit dem obigen Befehl wird *nur der Wert* der Variable `age` abgerufen und `personAge` zugewiesen.

Aber Variablen können natürlich nicht nur wie bisher von Datentyp `int` sein. Es gibt in pilang folgende Datentypen: 

- `int` ist der Datentyp für gebräuchliche Zahlen. Alle positiven und negativen Ganzzahlen (einschließlich `0`) können in einer `int` Variable gespeichert werden (strenggenommen gibt es eine Ober-/Untergrenze bei etwa 2 Milliarden, aber das ist für die meisten Anwendungsfälle egal). Bsp: `0`, `1`, `42`, `-3`, `2021`
  - `float` ist sehr ähnlich zu `int`, speichert also auch Zahlen, aber es sind auch Kommazahlen möglich. "Float" steht für Gleitkommazahl, was ein recht kompliziertes Verfahren der Speicherung von Zahlen ist, aber im Allgemeinen sind `float` einfach Kommazahlen. Bsp: `1.0`, `0.3`, `3.14`, `0.009`, `33.33333`
  - `bool` steht für "Boolsche Werte" und ist ein Datentyp zur Speicherung von nur zwei Werten: `true` und `false`, "ja" und "nein", "wahr" und "falsch". Bsp: `true`, `false`
  - `char` ist der letzte Datentyp. `char` steht für "character", also "Buchstabe", und kann alle Buchstaben und (Sonder-)Zeichen als Wert annehmen. Bsp: `'a'`, `'A'`, `'?'`, `','`

### Übung 1.1.1: Mit Variablen arbeiten

Für die folgende Übung ist es wichtig, dass pilang auf Ihrem Computer installiert ist. Eine kurze Anleitung (englischsprachig) finden Sie dazu bei [[Setup]], alternativ ist eine nicht ganz so umfassende, aber leichtere, Anleitung bei den [[Lösungen|Beginners Guide Solutions]] beigelegt. 

**Aufgabe** Erstellen Sie eine `float` Variable `height` und weisen Sie ihr den Wert `2.5` zu. Ändern Sie den Wert zu `2.7`. Anschließend soll einer neuen Variable `maxHeight` (vom selben Typ), der Wert von `height` zugewiesen werden.

**Lösungshinweis** Da das Skript selbst keine Ausgabe erzeugt, kann es hilfreich sein, sich die erstellten Variablen und ihre Werte ausgeben zu lassen. Lesen Sie dazu oben das Kapitel "Variablen anzeigen lassen" unter dem Installationsleitfaden bei den [[Lösungen|Beginners Guide Solutions]]. 

**Lösungen** [[Beginners Guide Solutions]]

### Übung 1.1.2: Verschiedene Datentypen

**Aufgabe** Erstellen Sie die folgenden Variablen: 

1. `age` trägt Ihr Alter
   1. `initial` trägt den Anfangsbuchstaben Ihres Namens
   2. `pi` trägt die Kreiszahl Pi auf zwei Stellen genau
   3. `sanity` trägt die Tatsache, ob Sie pilang mögen

**Lösungshinweis** Das genaue Skript und vor allem die Datentypen müssen Sie sich selbst ausdenken.

**Lösungen** auch natürlich wieder bei [[Beginners Guide Solutions]]

## 1.2 coming soon...