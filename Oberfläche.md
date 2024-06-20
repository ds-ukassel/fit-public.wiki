In diesem Abschnitt sollen die Funktionalitäten der Anwendung anhand ihrer Oberfläche erläutert werden. Für den Fall, dass sich eine Ansicht zwischen den Nutzergruppen unterscheidet, wird deutlich gemacht, welche Elemente für welche Nutzergruppe sichtbar sind. Beim Einfügen von Bildern wird darauf geachtet, dass diese die Höhe von 450pt nicht übersteigen.

# Registrierung
Im ersten Abschnitt wird der Ablauf einer Registrierung beschrieben.

## Login
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/login_view.png|alt=login]]  
Dies ist die Anmeldemaske des FIT. Diese nimmt standardmäßig E-Mail-Adresse und Passwort eines Nutzers entgegen, sollte bereits ein Account bestehen. Über den Button "Noch kein FIT-Abo? Hier registrieren" gelangt man zur Registrierungsmaske.

## Register
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/register_view.png|alt=register]]  
Für die Registrierung im FIT-System werden **Email**, **Vorname**, **Nachname** sowie ein **Passwort** benötigt. Sind alle Angaben valide, muss darüber hinaus die folgende Datenschutzerklärung bestätigt werden.  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/dsgvo_view.png|alt=dsgvo]]  
Daraufhin wird der Nutzer darüber informiert, das er/sie zum Abschluss (des ersten Schrittes) der Registrierung die angegebene E-Mail-Adresse verifizieren muss. Nach Bestätigen der E-Mail-Adresse werden die Nutzer zu folgender Oberfläche geleitet.  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/register_finish_view.png|alt=register_finish]]  
In dieser Ansicht werden die letzten Angaben der Nutzer abgefragt. **Ohne diese kann die App nicht genutzt werden**. Daher wird bei jeder Anmeldung zunächst diese Ansicht angezeigt, bis die gefragten Daten eingegeben wurden. Optionale Angaben sind hier das Geschlecht, der Titel und das Department der Nutzer. Die Auswahl des Departments (siehe **1️⃣**) ist dabei erst sichtbar, wenn eine Institution ausgewählt wurde.

**Pflichtfelder**  
sind hier **Statusgruppe** (z.B. Professor oder Student) und **Institution** (z.B. Universität Kassel). Diese beiden Angaben können später angepasst werden.  
Weiterhin müssen hier bereits die Angaben zum Newsletter gemacht werden, um die Registrierung zu finalisieren. Dazu muss zunächst eine **Kategorie**, dann eine **Fachrichtung** und zuletzt ein **Wochentag** ausgewählt werden. Diese bestimmen Inhalt und Zeitpunkt des Newsletters. Alle drei Angaben lassen eine Mehrfachauswahl zu. Wurden alle Angaben korrekt getätigt, so wird folgende Meldung angezeigt und die Registrierung ist abgeschlossen.  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/register_success_view.png|alt=register_success]]  

# Nutzung

## Landingpage (`/home`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/home_view.png|alt=home]]  
Nach regulärem Login ist dies die Startseite der Anwendung für jeden Nutzer. Diese besteht aus drei wesentlichen Bereichen. Der zentrale Bereich der Schnellübersicht ist hier gekürzt, um den Footer besser anzeigen zu können. Im Verlauf der Beschreibung werden die in der Abbildung enthaltenen lila Ziffern referenziert. Diese sind nicht Teil der Oberfläche, sondern nur für diese Erklärungen eingefügt worden.

### Navbar  
Am oberen Rand ist die Navbar der Anwendung zu sehen. Diese wird je nach Nutzergruppe der NutzerInnen um weitere Schaltflächen erweitert.  
**Grundfunktionen**
- `Home` leitet auf die Startseite (also die bereits hier zu sehende Ansicht) 
- `Kategorie` leitet auf eine Listenansicht aller Kategorien. Nach Auswahl einer dieser, können Nutzer die darin enthaltenen Artikel einsehen (sofern sie Zugriff auf diesen haben) 
- `Archiv` leitet auf eine Listenansicht aller Kategorien. Nach Auswahl einer dieser, können Nutzer die darin enthaltenen **archivierten** Artikel einsehen (TODO PRÜFEN)  
- `Einstellungen` leitet auf die Daten des eigenen Nutzers weiter. Hier können persönliche Angaben und die Newslettereinstellungen bearbeitet werden.
- `Kontakt` leitet auf eine Ansicht mit (einer einzigen) Kontaktmöglichkeit bei Problemen aller Art.
- `Artikelsuche` sucht den gegebenen Begriff in sämtlichen Daten aller Artikel (Titel, Beschreibung, Links etc.) und wechselt zu einer Auflistung dieser (selbe Ansicht wie nach Kategorieauswahl).
- `Logout`-Button loggt den Nutzer aus.

**Author** Erweiterung (blau)
- `Publizieren`: Besitzt die Auswahlmöglichkeiten **Artikel** und **Interne Mitteilungen**. Unter diesen können die jeweiligen Entitäten angelegt werden.

**Subadmin** Erweiterung (grün)
- `Administration`: Besitzt die Auswahlmöglichkeiten **Institute verwalten** und **Interne Mitteilungen verwalten**. Unter diesen können die jeweiligen Entitäten bearbeitet werden, auch wenn diese nicht vom Nutzer selbst angelegt wurden, sondern von einem anderen Nutzer derselben Institution.
- `Eigene Statistiken`: Hier können Statistiken über Nutzer und Artikel des eigenen Institutes eingesehen werden.

**Admin** Erweiterung (rot)
- `Alle Statistiken`: Besitzt die Auswahlmöglichkeiten **Artikel** und **Nutzer**. Unter diesen können anwendungsweite Statistiken zu den jeweiligen Entitäten eingesehen werden.
- `Adminbereich`: Besitzt die Auswahlmöglichkeiten **Kategorien**, **Artikel**, **Fachrichtungen**, **Institutionen**, **Nutzer**, **Kontaktpersonen** und **Admin-Mail**. Unter diesen können die Stammdaten der jeweiligen Entitäten eingesehen und bearbeitet werden. Ausnahme bildet der Punkt **Admin-Mail**. Hier können E-Mail-Nachrichten verfasst und versendet werden, die alle Admin-Nutzer der Anwendung erreichen sollen.

### Schnellübersicht
Die Schnellübersicht der Landingpage stellt drei separate Listen dar, welche nach dem Login einen Eindruck der aktuellen Veränderungen widerspiegeln soll. Diese Listen sind von links nach rechts
- **1️⃣** `neuste Artikel`: Hier werden die 14 neusten Artikel angezeigt, welche der Nutzer nach den für ihn geltenden Bedingungen einsehen kann.
- **2️⃣** `nächste Fristen`: Hier werden die 14 Artikel angezeigt, deren Ablauffrist als nächstes erreicht werden.
- **3️⃣** `Lesezeichen`: Hier werden die Artikel (mit Beschreibung und Ablaufdatum) angezeigt, welche der Nutzer als Favoriten markiert hat.

### Footer 4️⃣
Befindet sich auf jeder Seite der FIT-Anwendung. Neben einer E-Mail-Adresse für Rückfragen können über einen integrierten Link die Datenschutzbestimmungen der Anwendung eingesehen werden.

## Author (`/author`)
Dieser Bereich kann nur mit den Rollen 

### Artikel (`/author/articles`)
Implementierung WIP

### Internal Messages (`/author/internalMessages`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/author_internal_message_view.png|alt=author_internal_message_view]]  
In der obigen Ansicht können die eigenen ausstehenden internen Nachrichten eingesehen werden. Intern Nachrichten werden bei der Erstellung automatisch dem Institut des Verfassers zugeordnet und auch nur an die Mitglieder dieses Instituts versendet.  
Zentral in dieser Ansicht ist die Tabelarische darstellung der Nachrichten. Neben einer Checkbox und dem Titel wird in der dritten Spalte angezeigt, ob die Nachricht bereits versendet wurde. Die vierte Spalte zeigt das Datum an, zu welchem die Nachricht versendet werden soll.  
**WICHTIG!:** Interne Nachrichten werden immer am daraufolgenden Montag zum Erstellungsdarum versendet. Dieser wird vom `monday.helper.ts` ([hier](https://github.com/sekassel-research/fit-frontend/blob/master/src/app/core/utils/monday.helper.ts)) berechnet.

Neben der Tabelle gibt es auf dieser Ansicht noch 2 weitere wichtige Funktionen. **1️⃣** Ist ein Kontextmenü mit 3 Optionen. Alle in der Tabelle markierten Mitteilungen können folgenden Aktionen unterzogen werden:
- **Löschen** alle markierten Mitteilungen werden undwiederbringlich gelöscht, ohne die Nachrichten zu versenden.
- **Versenden** alle markierten Mitteilungen werden für den Versand am nächst möglichen Montag markiert. Bereits versendete Nachrichten können so erneut versendet werden.
- **Nicht Versenden** alle markierten Mitteilungen werden aus der Versandliste des folgenden Montags ausgetragen. Nicht gesicherte Mitteilungen (also als gesichert markiert) werden damit automatisch gelöscht.

**2️⃣** Ist ein Button über den eine Modal zur Erstellung von internen Mitteilungen geöffnet werden kann. Dies ist dieselbe Komponente, die geöffnet wird, wenn eine bestehende Mitteilung aus der Tabelle bearbeitet wird.  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/internal_message_create_or_edit_view.png|alt=internal_message_create_or_edit_view]]  
Hier können Titel und Text, sowie Zusatzinformationen für eine interne Mitteilung eigegeben werden. Am unteren Ende der Eingabe kann der Nutzer festlegen, das diese Mitteilung auch nach dem Versenden gesichert (also gespeichert) bleiben soll. Dies ist eine Möglichkeit um Mitteilung mehrfach zu versenden. Beim klick auf den `Sichern`-Button (egal ob anlegen oder aktualisieren) wird die Mitteilung automatisch für den nächst möglichen Montag eingeplant. Wenn das speicher erfolgreich war, wird dem Nutzer noch folgende Nachricht angezeigt  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/internal_message_success.png|alt=internal_message_success]]  

## Subadmin (`/subadmin`)
Unter dieser Route sind die Reiter `Administration` und `Eigene Statistiken` sowie deren Subrouten vereint (vgl. [Navbar](https://github.com/sekassel-research/fit-frontend/wiki/Oberfl%C3%A4che#navbar)). 

### Institution verwalten (`/subadmin/institution`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/subadmin_institution_view.png|alt=subadmin_institution_view]]  

## Settings (`/settings`)
Enthält die Auswahlmöglichkeiten **Profil** und **Newsletter** und lässt den Nutzer seine eigenen Stammdaten anpassen.

### Profil (`/settings/profile`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/settings_profile_view.png|alt=settings_profile_view]]  
In der obigen Ansicht können die Stammdaten des eigenen Nutzers geändert werden. Dies folgt den Regeln wie auch schon bei der [Registrierung](https://github.com/sekassel-research/fit-frontend/wiki/Oberfl%C3%A4che#register). Darüber hinaus existieren hier die beiden Buttons `Passwort ändern` und `Account löschen`. Account löschen bewirkt nach einer weiteren Bestätigung in einem Modal genau das, was es aussagt.
Klickt man auf Passwort ändern, wird folgendes Modal aufgerufen:  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/update_password_view.png|alt=update_password_view]]  
Dieses Modal weist den Nutzer vor der tatsächlichen Änderung des Passwortes darauf hin, dass nach Betreten der Passwortänderung diese nicht verlassen werden kann, ohne dass ein neues Passwort gesetzt wurde. Wird versucht, die Anwendung neu zu laden, wird ebenfalls auf folgende Ansicht weitergeleitet:  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/new_password_view.png|alt=new_password_view]]  
In dieser Ansicht, welche Teil von Keycloak selbst ist, kann das neu gewählte Passwort gesetzt werden.

### Newsletter (`/settings/newsletter`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/settings_newsletter_view.png|alt=settings_newsletter_view]]  
In der obigen Ansicht können die Newsletter-Einstellungen des Nutzers angepasst werden. Neben den Angaben über das Interessengebiet und den Zeitpunkt des Newsletters können hier zusätzliche Einstellungen getätigt werden.
- **1️⃣** Zeigt eine Schaltfläche, über die festgelegt wird, das der Nutzer alle Artikel seines Institutes zugesendet bekommt, auch wenn diese nicht in sein angegebenes Interessensgebiet fallen.  
- **2️⃣** Zeigt eine Schaltfläche, über die festgelegt wird, ob der nutzer interne Mitteilungen empfangen möchte, oder nicht.
- **3️⃣** Zeigt einen Butten, über den der aktuell eingestellte Newsletter abgemeldet werden kann. Nach betätigung des Buttons öffnet sich folgendes Modal:

[[https://github.com/sekassel-research/fit-frontend/wiki/assets/cancel_newsletter_view.png|alt=cancel_newsletter_view]]  
Bestätigt der Nutzer das Modal, wird der Newsletter abgemeldet und die Daten zurückgesetzt.