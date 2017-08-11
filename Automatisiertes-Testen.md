# Der Test und die jungfräuliche Software

Testen ist ein geradezu unerschöpfliches Thema in der Softwareentwicklung. Manche hassen es und anderen würden am liebsten ihre Spring und Hibernate Konfigurationsdateien mit Unit-Tests abdecken. So weit zu gehen ist Schwachsinn, doch hat die Liebe solcher Fanatiker doch den richtigen Fokus. Denn ein sinnvoller automatisierter Test sichert Softwarequalität auch nach hunderten Commits.

## An der Quelle schnüffeln

Der Unit-Test mit Mockups ist wohl die gebräuchlichste Testmethode. Sie deckt nicht das Zusammenspiel zwischen Systemen ab und fährt auch nicht auf Datenbanken. Ein Projekt, in dem ausschließlich Unit-Tests mit Mockup gesetzt wird, ist kritisch zu beäugen. 

Dennoch hat diese Art des Testens einige Vorteile

* einfach
* schnell
* läuft immer