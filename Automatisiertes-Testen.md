# Der Test und die jungfräuliche Software

Testen ist ein geradezu unerschöpfliches Thema in der Softwareentwicklung. Manche hassen es und anderen würden am liebsten ihre Spring und Hibernate Konfigurationsdateien mit Unit-Tests abdecken. So weit zu gehen ist Schwachsinn, doch hat die Liebe solcher Fanatiker doch den richtigen Fokus. Denn ein sinnvoller automatisierter Test sichert Softwarequalität auch nach hunderten Commits.

## An der Quelle schnüffeln

Der Unit-Test mit Mockups ist wohl die gebräuchlichste Testmethode. Sie deckt nicht das Zusammenspiel zwischen Systemen ab und fährt auch nicht auf Datenbanken. Daher ist ein Projekt, in dem ausschließlich auf Unit-Tests mit Mockups gesetzt wird, ist kritisch zu beäugen. 

Dennoch hat diese Art des Testens einige Vorteile:

* einfach
* schnell
* läuft immer

## Teste die Integration

Hier geht es ausnahmsweise mal nicht nicht um Migranten, sondern um das Zusammenspiel aller Teile einer Applikation. Diese Tests sind komplexer und haben längere Laufzeiten, decken jedoch besser die Funktionalität der Software ab. Sie klicken sich durch die Anwendung, feuern auf die Datenbank oder andere Schnittstellen

Dazu gehören:

* GUI-Tests (Cucumber, Serenity, Selenium)
* Datenbanktests (Unit Tests, die auf die Datenbank fahren)
* Schnittstellentests (Java, Soap-UI, JMeter) - wird in diesem Projekt vermutlich nicht benutzt

## Entfessle den Sturm

Lasttests sind Integrationtests mit Dutzenden oder gar hunderten oder tausenden Aufrufen. Sie testen, wie das System unter Last funktioniert und reagiert. Ob und wie so etwas in Zukunft sinnvoll sein wird, sollte im teaminternen Chat besprochen werden.

## Die Beziehung zwischen Aufwand und Mehrwert

Ein Test sollte sinnvoll sein und dennoch sind manche Testfälle nicht lohnenswert. Manchmal tritt etwas so selten auf, dass der Aufwand für den Test nicht in Relation steht. In diesem Projekt kann der Aufwand jedoch fast immer in Angriff genommen werden, da wir dies in unserer Freizeit tun und es niemandem etwas kostet.

Gründe um einen Test nicht zu schreiben sind:

* zu kompliziert zu testen (wenn wichtig trotzdem testen)
* tritt kaum auf (wenn es sehr einfach zu testen ist, kann man dies tun)
* ist noch stark in progress (zB wenn noch mockups im Code sind)

![meme]( https://s-media-cache-ak0.pinimg.com/736x/60/ed/54/60ed5438959e923dc80ee13bb415a273--software-testing-software-development.jpg)