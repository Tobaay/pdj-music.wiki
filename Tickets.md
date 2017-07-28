# Tickets und ihr Nutzen

Tickets haben den Vorteil, dass Arbeit nicht vergessen wird. Wenn jemandem beispielsweise auffällt, dass eine Funktion manchmal einen Fehler wirft, aber man nicht sofort Zeit dafür hat, dann legt man ein Ticket an. Die anderen im Projekt sehen dann das Ticket und können es sich zuweisen.

## Wo finde ich Tickets?

In der Repository Ansicht in Github unter Projects und dann im jeweiligen Projekt. Dort gibt es mehrere Spalten:

* Open - das Ticket ist niemandem zugewiesen
* in progress - das Ticket ist in Arbeit
* in test - das Ticket befindet sich in der Testphase und muss von mindestens einem weitern Teammitglied getestet werden
* done - (Kategorie) - abgeschlossen. Abnahme nur durch einen oder mehrere Tester (niemals selbst eigenes Ticket auf done ziehen!)

## Warum heißt ein Ticket in Github issue?

Es gibt Notes und Issues. Notes haben den Nachteil, dass es keinen eigenen Chat gibt, wo darüber diskutiert und der progress mitgeteilt werden kann. Grundsätzlich ist es jedoch egal wie so etwas heißt, solange es funktioniert.

## Wie weise ich mir ein Ticket zu?

* Schritt 1 - Das Ticket auf in progress ziehen
* Schritt 2 - Issue öffnen und rechts bei asignees klicken und sich selbst zuweisen

## Welche Arten von Tickets gibt es?

* **(F)eatures** - neue Funktionalität (beinhaltet auch immer Unit Tests und unter umständen Integration/UI-Tests). Auf Clean-Code achten. "Hacky"-Lösungen werden nicht gemerged!
* **(T)est** - Wenn jemandem auffällt, dass Tests zu einer oder mehreren Klassen fehlen, kann er ein Test-Ticket anlegen. Diese Art des Tickets ist unter allen Umständen zu vermeiden und sollte die absolute Ausnahme sein! Bei Abnahme Diskussion mit dem Team, warum dieses Ticket notwendig war.
* **(W)artung** - Dies sind allfällige Tickets für diverse Dinge: Bugs, Automatisierung, Backups, etc. Auch Refactoring fällt unter diese Kategorie. Hier selbes Spiel wie bei Test-Tickets. Warum notwendig? Mit Team klären!
* **(D)esign** - Diese Art von Ticket lässt sich nicht so einfach testen wie die anderen Kategorien. Beinhaltet Mockups, Logos und andere Dinge, die z.B. mit Photoshop erstellt werden.

## Aussehen eines Tickets:

Tickets werden grundlegend immer gleich formatiert:

* Anfangsbuchstabe der Ticketart - F
* Ticketnummer - 0001
* Titel - Login Funktionalität

F0001 - Login Funktionalität

## Wo findet man die letzte Ticketnummer?

Steht nach dem Erstellen dabei (#13 usw.). Ticketnummern sind jeweils eindeutig und werden nicht nach Kategorie unterschieden! 

## Wer darf Tickets anlegen?

Grundsätzlich jeder. Bei Fragen oder Unsicherheit an [Tobaay](https://github.com/Tobaay) wenden. Bitte auf Eindeutigkeit der Ticketnummer achten!

![](http://m.memegen.com/r2heiy.jpg)