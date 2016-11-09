# Nutzer im FE (Suche nach Autoren)
* Nutzer geht auf GRO und sucht nach seinem Namen
* Es gibt eine Trefferliste mit Publikationen (nach der normalen Suche) und eine Möglichkeit nur nach Namen zu suchen
* Ziel: er findet eine Seite mit Informationen über sich und seinen Publikationen

# Nutzer im FE (Publikationsliste erstellen)
* Nutzer geht auf die Seite und markiert Publikationen
* Die markierten Publikationen können im Anschluss in verschiedene Formate exportiert werden

# Nutzer (PI) Seite
* die PIs wollen eine sprechende URL mit ihrem Namen, um sie im Antrag nennen zu können
* auf ihrer persönlichen Seite sollen alle relevanten Informationen zu finden sein
* die zehn wichtigsten Publikationen (auch in den Anträgen genannt) sollen wirksam präsentiert werden

# Nutzer im FE (Anzeige nach Gruppen)
* Nutzer wollen die Publikation einer Gruppe ansehen können (Fakultät, Arbeitsgruppe, ...)

# Nutzer im FE (Filtern des Publikationsliste)
* Nutzer möchten die Publikationsliste nach Zitationen in WoS filtern können
* 

# Wokflow Dateneingabe/Datenvalidierung
## Dateneingabe Autor:
* Nutzer loggt sich mit seiner Uni-Kennung in das System ein 
* Er kann neue Publikationen hinzufügen
* Sie sind entweder mit dem Status "public" (für jeden sichtbar) oder mit dem Status "private" (nur für den Autor im Backend sichtbar) markiert

## Automatischer Datenimport:
* Redaktionsteam (super_admin) loggt sich in das System ein und gibt neuen Publikationen, die aus externen Datenbanken bereitgestellt werden, eine Zuordnung der Personen und Einrichtungen (der Status wird auf private gesetzt)
* Nutzer loggt sich mit seiner Uni-Kennung in das System ein 
* Er bekommt eine Liste mit seinen Publikationen
* Sie sind entweder mit dem Status "public" (für jeden sichtbar), mit dem Status "private" (nur für den Autor im Backend sichtbar) markiert.
* Neue Publikationen (vom Redaktionsteam bearbeitet sind mit dem Status "private" versehen)
* Der Nutzer kann die Publikationen zurückziehen (Status return). Ein Löschen sollte aus Gründen der Persistens nicht möglich sein.

# offene Fragen
* soll die Publikationsliste der einzelnen Autoren unbegrenzt lang sein? https://pub.uni-bielefeld.de/person/86212

# Ideen
* Altmetrics Donut einfügen (in der Liste oder nur in der Detailansicht)