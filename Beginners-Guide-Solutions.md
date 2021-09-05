**(EN)** These are the solutions for all exercises from the [[Beginners Guide]] and an easier setup guide (German only). 

**(DE)** Hier finden Sie alle Lösungen zu den Übungen des [[Beginners Guide]] und einen einfacheren Leitfaden zur Installation.

# GENAUSO WIE DER BEGINNERS GUIDE IST DIESE SEITE NOCH NICHT FERTIG

# Installation von pilang

Es gibt mehrere Möglichkeiten der Installation von pilang, die einfachste ist die Verwendung des eigenen Installationsprogramms. Weitere Möglichkeiten sind im [[Setup Guide|Setup]] beschrieben. 

1. Laden Sie das Installationsprogramm von der Release-Seite des pilang-GitHub-Repositories herunter ([hier](https://github.com/JupiterPi/pilang/releases)). Wählen Sie dazu die neueste Version von pilang aus, von der Sie anschließend die Anhänge (Assets) unter dem beigefügten Text aufklappen. Der erste Eintrag dieser Liste heißt `pilang-setup-v0.0.exe` (oder ähnlich), klicken Sie diesen an, um das Installationsprogramm herunterzuladen. 
2. Sobald der Download fertiggestellt ist, starten Sie die Applikation. 
3. Unter dem großen "Install" Button können Sie den Installationspfad beliebig anpassen. Klicken Sie dazu einfach auf "change". Wir empfehlen allerdings, den Installationspfad beim Voreingestellten zu belassen. 
4. Klicken Sie zum Installieren auf "Install". 
5. Nach wenigen Sekunden ist die Installation abgeschlossen und pilang erfolgreich installiert!

Jetzt müssen Sie noch einen Skript-Ordner für pilang-Programme anlegen. 
1. Erstellen Sie dazu einen beliebigen neuen Ordner (eine Möglichkeit wäre Meine Dokumente\pilang), und öffnen Sie diesen. 
2. Kopieren Sie anschließend den Pfad zu diesem Ordner in die Zwischenablage (Pfad in der oberen Leiste auswählen, `Strg`+`C`). 
3. Öffnen Sie die Eingabeaufforderung (`Windows-Taste` und suchen), geben Sie `cd` gefolgt von einem Leerzeichen ein und drücken Sie die rechte Maustaste im Fenster, um den Pfad einzufügen. Enter zum Ausführen. 
4. Geben Sie den Befehl `pilang` ein (Enter). "You have to at least specify the script!" sollte in der Konsole ausgegeben werden. Ist das der Fall, ist pilang korrekt aufgesetzt. Andernfalls kontaktieren Sie mich bitte (siehe Fußzeile). 

## Skripte erstellen

Um die Grundlagen der pilang Laufzeitumgebung zu erlernen, werden Sie hier durch die einzelnen Schritte in der Erstellung eines Beispielprojekts geführt. 

1. Öffnen Sie den mit der Installation erstellten Skript-Ordner. 
2. Erstellen Sie darin eine neue Datei `hello.pi` und öffnen Sie diese in einem beliebigen Texteditor. 
3. Geben Sie ein:
```pilang
notice debug;

debug.print("Hello World!");
```
4. Erstellen Sie anschließend eine weitere Datei `hello.pm` mit folgendem Inhalt: 
```pilang
debug
hello.pi
```
5. Rufen Sie nun wie in der Installationsanleitung beschrieben die Eingabeaufforderung für diesen Ordner auf. 
6. Geben Sie `pilang hello.pm` (dann Enter) ein, um pilang aufzurufen. Die erwartete Ausgabe in der Konsole ist "Hello World!"

Für alle weiteren Skripte (Übungen, eigene ...) können Sie nach demselben Prinzip verfahren. Beispiel: Sie wollen das Skript `example` erstellen. Erstellen Sie eine neue Datei `example.pi` mit ihrem eigenen Code. Anschließend eine neue Datei `example.pm` mit demselben Inhalt wie `hello.pm` aus dem obigen Beispiel, aber `hello.pi` ersetzt durch `example.pi`. Um das Skript auszuführen, muss der Befehl dann zu `pilang example.pm` abgeändert werden. 

## Variablen anzeigen lassen

Um selbst sehen zu können, welche Variablen Ihr Skript erstellt hat, hängen Sie einfach an den Befehl zum Aufrufen des Skripts `--variables` an. So könnte der vollständige Output dann aussehen (am Beispiel der Übung 1.1):

````console
$ pilang example.pm --variables

variables in script example:
Variable{name='height', type=float, value='2.7'}
Variable{name='maxHeight', type=float, value='2.7'}
````

Hier sehen Sie auch gut, dass die Ausgabe etwas mehr enthält als einfach nur den Wert der Variablen, sondern gleich den Namen (`name`) der Variable, den Typ (`type`), und den Wert (`value`). Nichtsdestotrotz kann man gut die wichtigen Informationen herauslesen: die Variable `height` ist korrekterweise nicht mehr `2.5`, sondern `2.7`, genauso wie `maxHeight`.  

# Lösungen zu den Übungen

## 1. Variablen

## 1.1 Grundlagen von Variablen

### Lösung zu Übung 1.1.1: Mit Variablen arbeiten

**Aufgabe** Erstellen Sie eine `float` Variable `height` und weisen Sie ihr den Wert `2.5` zu. Ändern Sie den Wert zu `2.7`. Anschließend soll einer neuen Variable `maxHeight` (vom selben Typ), der Wert von `height` zugewiesen werden.

**Lösungshinweis** Da das Skript selbst keine Ausgabe erzeugt, kann es hilfreich sein, sich die erstellten Variablen und ihre Werte ausgeben zu lassen. Lesen Sie dazu oben das Kapitel "Variablen anzeigen lassen" unter dem Installationsleitfaden. 

**Lösung**

Skript `exc-1-1-1.pi`: 
```pilang
float height = 2.5;
height = 2.7;
float maxHeight = height;
```

### Lösungen zu Übung 1.1.2: Verschiedene Datentypen

**Aufgabe** Erstellen Sie die folgenden Variablen:

1. `age` trägt Ihr Alter
2. `initial` trägt den Anfangsbuchstaben Ihres Namens
3. `pi` trägt die Kreiszahl Pi auf zwei Stellen genau
4. `sanity` trägt die Tatsache, ob Sie pilang mögen

**Lösung**

Skript `exc-1-1-2.pi`:
```pilang
int age = 13;
char initial = 'J';
float pi = 3.14;
bool sanity = true;
```

Output: 
```console
$ pilang exc-1-1-2.pm --variables

variables in script exc-1-1-2:
Variable{name='age', type=int, value='13'}      
Variable{name='initial', type=char, value=''J''}
Variable{name='pi', type=float, value='3.14'}   
Variable{name='sanity', type=bool, value='true'}
```

## 1.2 Rechnen

### Lösungen zu Übung 1.2.1: Rechenreihenfolge

**Aufgabe** Lösen Sie folgende zwei Terme auf: `4-2 * 10` und `0.5 + 0.5 * (7.0 - 6.9)`.

**Lösung**

`4-2 * 10` = `4 - 2 * 10` = `4 - 20` = `-16`

`0.5 + 0.5 * (7.0 - 6.9)` = `0.5 + 0.5 * 0.1` = `0.5 + 0.05` = `0.55`

### Lösungen zu Übung 1.2.2: Vergleichsoperatoren

**Aufgabe und Lösung** Bestimmen Sie die Ergebnisse der folgenden Ausdrücke:
- `200 == 200` ist `true`
- `4.0 != 4` ist `true`
- `6 != 7` ist `true`
- `4 > 4` ist `false`
- `7 <= 7` ist `true`
- `5 >= 3.9` ist `false`
- `true || true` ist `true`