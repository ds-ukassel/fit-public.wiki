# Admin-Mails
#### Sofortiger Versand
Admin-Mails können sofort bei der Erstellung an alle Nutzer versendet werden. (Bis alle E-Mails versendet wurden, können bis zu 30 Minuten vergehen -> Getakteter Output für über 12.000 Nutzer)

#### Geplanter Versand
_Der Versand findet am geplanten Tag um 7 Uhr statt._

Admin-Mails können auch geplant versendet werden.
Hierbei muss ein Versanddatum eingetragen werden. Der Versand wird dann automatisch über einen Cron-Job im Backend gestartet.

# Interne Mitteilungen
_Der Versand findet immer Montags um 8:30 Uhr statt._

Hierbei wird über alle Institutionen iteriert und überprüft, ob es Interne Mitteilungen gibt, welche für den Versand geplant sind.
Zudem werden vor dem Versenden alle Nutzer abgefragt, welche einer Institution angehören und interne Nachrichten erhalten wollen.

# Newsletter
_Der Versand findet täglich um 11:30 Uhr statt._

Zuerst werden beim Newsletter alle Nutzer geladen, welche den Newsletter am entsprechenden Tag erhalten möchten (0 = Sonntag, ..., 6 = Samstag).
Anschließend wird für jeden Nutzer geprüft, ob dieser ein Abonnement/E-Mail hat und ob eine Institution existiert (Abfangen von Fehlerfällen, da die Informationen wichtig sind für den folgenden Verlauf).
Sollte ein Nutzer neu sein, erhält dieser im ersten Newsletter alle Dauer-Artikel seiner Institution.
Zudem werden bei jedem Quartalswechsel alle Dauer-Artikel für Nutzer mit in den Newsletter aufgenommen (März -> April, Juni -> Juli, September -> Oktober, Dezember -> Januar).

Die Artikel eines Newsletters werden in vier Sektionen unterteilt:
1. Aktuelle Artikel die seit dem letzten Newsletter-Versand aktualisiert oder erstellt wurden.
2. Dauer-Artikel die seit dem letzten Newsletter-Versand aktualisiert oder erstellt wurden, außer es ist ein neues Quartal oder der Nutzer ist neu, dann ist es egal, ob ein Newsletter seit dem letzten Versand aktualisiert wurde. Dieser wird sowieso mit versendet. 
3. Aktuelle Artikel der Institution
4. Dauer-Artikel der Institution

**1. und 2. ->  Mit den Restriktionen an Kategorien/Fachrichtungen/Institution und Bundesland**

**3. und 4. -> Wird nur befüllt, falls der Nutzer alle Artikel seiner Institution erhalten möchte. Restriktion an Kategorie/Fachrichtung entfällt. Zudem werden Artikel herausgefiltert, welche in 1. und 2. bereits aufgekommen sind**

# Testing
Zum Testen dieser Aufteilung wurde ein Test-Versand implementiert.
Dieser Test-Newsletter wird aktuell an fit@uni-kassel.de und max@uni-kassel.de versendet.

Folgende Filter sind gesetzt:
- Bundesland: Hessen
- Institution: Uni Kassel
- Kategorien: Allgemeines, Veranstaltungen, DFG, BMBF + andere Bundesministerien
- Fachrichtungen: Natur- und Ingenieurwissenschaften, Mathematik

