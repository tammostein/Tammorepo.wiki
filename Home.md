# Code-Review(extern) LEDschaltung.h

## Autor: 
Jannik Hansen

## Entwickler: 
Mitglieder

## Entwickler Team:
Die Programmierer

## Dateien:
LEDschaltungen.h    
LSA (main)

## git-log: 
commit 35b26f88fc14906706b8cd2a8afa2f14e1188411

## Untersuchte Funktionalität: 
Aufbau und Übersichtlichkeit des Codes, sowie Funktionalität und Fehleranfälligkeit 

## Review-Ergebnisse:

### Codierungsstandards:
Der Code ist an einigen Stellen sehr unübersichtlich. Geschweifte Klammern stehen zwar  in einer neuen Zeile, in der Main fehlen aber Einrückungen. Es wird Stellenweise schwer zu erkennen welche Klammern zu welcher Funktion gehören.
Klassen und Methoden wurden in Header-Dateien ausgelagert, es lässt sich aber nicht erkennen welche Klassen in welchen Header-Dateien enthalten sind.    
Die Funktionen und Variablen sind sinnvoll und nach Konvention benannt, jedoch könnten die Ports mit Namen benennt werden um Verwechslungen oder Zahlendreher zu vermeiden.    
```c++
{ […]
	case LOW:
				schalte.standard();
				break;
			}
			}
		while (digitalRead(26 == HIGH));
	}
```


### Kommentare:
Es wird stellenweise viel kommentiert, jedoch werden die Case-Fälle der Main nicht weiter erläutert, was deren Funktion unklar lässt. Auch könnten die Methoden in LEDschaltug.h genauer erläutert werden.  Allgemein wird eher die Funktionsweise des Codes beschrieben, statt zu erläutern was die einzelnen Funktionen bewirken.

### Logik:   
Es sind keine Logik-Fehler zu erkennen. Schleifen werden im Sinne der Loop-Funktion des Arduino beendet

### Fehlerbehandlung:
In der Main-Datei  sind die Einrückungen an einigen wenigen Stellen in zweiter Ebene vergessen worden. Es sind keine Fehler zu erkennen, welche die Lauffähigkeit des Programms beeinflussen.

### Codeentscheidungen:
Die Kommentare sollten weniger die Funktionsweisen des Codes erklären, als dem Anwender Informationen darüber zu geben was eine Funktion bewirkt und was die Parameter ändern.    
Der Code erfüllt dennoch seine Aufgabe.



# Code-Review(extern) Proto4.ino

## Autor: 
Tammo Stein

## Entwickler: 
alle Mitglieder

## Entwickler Team:
Die Programmierer

## Dateien:
Proto4.ino

## git-log: 
commit 35b26f88fc14906706b8cd2a8afa2f14e1188411

## Untersuchte Funktionalität: 
Ablauf des Codes; Übersichtlichkeit des Programms

## Review-Ergebnisse:

### Codierungsstandards:
Der Quelltext ist an einigen Stellen sehr unübersichtlich, da die Datei sehr viele Funktionsdefinitionen besitzt. 
Es wäre möglicherweise sinnvoller gewesen, diese in einer Header-Datei auszulagern. Über eine Klasse kann man sehr ähnliche Funktionen unter eine Methode zusammenfassen. Ein Bespiel hierfür wären die einzelnen Straßen-Funktionen.

Die zahlreichen Einrückungen sind für ein gutes Codeverständnis eher nachteilig. Dazu kommen falsche Einrückungen:
```c++
			schalte.standard();			//Standard: hauptstraße gruen, rest rot
			
		                                            	//N E B E N S T R A ß E
                                                 
			switch (digitalRead(20))
			{
  			case HIGH:
  				schalte.hptaufRot();	//Objekt schalte, Mehtode der Klasse Led; Aufruf der Funktion, die die Hauptstraße auf Rot schaltet
             if (digitalRead(22)==HIGH)   //breche Nebenstraßenschaltung ab damit Straßebbahnschaltung gestartet werden kann
                {break;}
  				schalte.nbnstr();
             if (digitalRead(22)==HIGH)   //breche Nebenstraßenschaltung ab damit Straßebbahnschaltung gestartet werden kann
                {break;}
  				schalte.hptaufGreen();
  				break;
  
  			case LOW:
  				schalte.standard();		//Hauptstraße gruen, Rest rot
  				break;
			}

```
Hier erkennt man, dass vor allem die if-Schleifen fehlerhaft eingerückt sind, da Leerzeichen anstatt der Tabulatortaste verwendet wurden. Außerdem ist ein Einrücken der if-Schleifen an dieser Stelle falsch, da der Methodenaufruf ``` schalte.nbnstr();``` keine Einrückung nach sich zieht. Die Klammern um den ```break;```Befehl sind ebenfalls nicht nötig.

 

### Kommentare:

Der Code besitzt zahlreiche Kommentare, welche das Verständnis unterstützen. Automatisch erstellte Kommentare, zum Beispiel der Autor, sollten zum Release gelöscht werden. Die verschiedenen Abschnitte werden sinnvoll eingeleitet. Jede Straße hat ihren festen Bereich, sodass bei Fehlern innerhalb einer Straße, diese einfach gefunden werden können. 
Eine Einleitung über die Funktionsweise des Codes sollte nicht innerhalb des Quellcodes passieren. Ein Auslagern, beispielsweise in eine Readme, wäre sinnvoll.

Kommentare die in der selben Zeile wie der dazugehörige Code stehen, sind in den meisten Zusammenhängen falsch platziert.
So entsteht bei Bearbeitung der Codezeile eine ungleichmäßige Einrückung der Kommentare. Demzufolge wird normalerweise der Kommentar in die Zeile über dem Code geschrieben. 

Es sollten noch weitere Kommentare eingebettet werden. Zum Beispiel sind die Methodenaufrufe nicht immer eindeutig erkennbar. 

### Logik:
   
Es sind keine Logikfehler zu erkennen. Durch mehrfaches Umschalten der Schalter könnten Probleme wie fehlerhafte Ampelstellungen entstehen. Durch ausgiebiges Testing muss solch eine Problemquelle vermieden werden.

### Fehlerbehandlung:

Da es keinen Input gibt, sind Fehler weitestgehend ausgeschlossen. Fehler würden sich nur in der falschen Anzeige der Ampeln zeigen. Arduino unterstützt kein Exception Handling, sodass Fehler durch ungültige Datentypumwandlung oder ähnliches, unbemerkt bleiben. 

### Codeentscheidungen:

Die Definition der Mehrheit der Funktionen in dem Hauptprogramm wirkt sich negativ auf die Codeübersicht aus. Innerhalb einer Klasse wird dies deutlich übersichtlicher. Möglicherweise können die einzelnen Ampelschaltungsfunktionen in einer zusammengefasst werden. 
Objekte einer Klasse sollten nicht in einer Funktion erstellt werden. Dadurch kann eine Mehrinstanziierung des selben Objekts vermieden werden.  
