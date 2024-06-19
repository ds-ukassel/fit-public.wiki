In diesem Abschnitt sollen die Funktionalitäten der Anwendung anhand ihrer Oberfläche erläutert werden. Für den Fall, dass sich eine Ansicht zwischen den Nutzergruppen unterscheidet, wird deutlich gemacht, welche Elemente, für welche Nutzergruppe sichtbar sind. Beim einfügen von Bildern wird darauf geachtet, dass diese die Höche von 450pt nicht übersteigen.

# Registrierung
Im ersten Abschnitt wird der Ablauf einer Registrierung beschrieben.

## Login
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/login_view.png|alt=login]]  
Dies ist die Anmeldemaske des FIT. Diese nimmt standardmäßig Emailadresse und Passwort eines Nutzers entgegen sollte bereits ein Account bestehen. Über den Button "Noch kein FIT-Abo? Hier registrieren" gelangt man zur Registriegunsmaske.

## Register
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/register_view.png|alt=register]]  
Für die Registreirung im FIT-System werden **Email**, **Vornamen**, **Nachname** sowie ein **Passwort** benötigt. Sind alle Angaben valide, muss dar über hinnaus die folgende Datenschutzerklärung bestätigt werden.  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/dsgvo_view.png|alt=dsgvo]]  
Daraufhin wird der Nutzer darüber informiert, das er/sie zum Abschluss (des ersten Schrittes) der Registrierung die angegebene Emailadresse verifizieren muss. Nach bestätigen der Emailadresse werden Nutzer zu folgender Oberfläche geleitet.  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/register_finish_view.png|alt=register_finish]]  
In dieser Ansicht werden die letzten Angaben der Nutzer abgefragt. **Ohne diese kann die App nicht genutzt werden**. Daher wird bei jeder Anmeldung zunächst diese Ansicht angezeigt, bis die gefragten Daten eingegeben wurden. Optionale Angaben sind hier das Geschlecht, der Titel und das Department der Nutzer. Die Auswahl des Departments (siehe <1>) ist dabei erst sichtbar, wenn ein Institute ausgewählt wurde.

**Pflichtfelder**  
sind hier **Statusgruppe** (z.B. Professor oder Student), **Institut** (z.B. Universität Kassel). Diese beiden Angaben können später angepasst werden.  
Weiterhin müssen hier bereits die Angaben zum Newsletter gemacht werden, um die Registreirung zu finalisieren. Dazu muss zunächst eien **Kathegorie**, dann eine **Fachrichtung** und zuletzt ein **Wochentag** ausgewählt werden. Diese bestimmen Inhalt und Zeitpunkt des Newsletters. Alle 3 Angaben lassen eine Mehrfachauswahl zu. Wurden alle Angaben korrekt getätigt, so wird folgende Meldung angezeigt und die Registrierung ist abgeschlossen.  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/register_success_view.png|alt=register_success]]   

# Nutzung

## Landingpage (`/home`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/home_view.png|alt=home]]  
Nach regulärem Login ist dies die Startseite der Anwendung für jeden Nutzer. Diese besteht aus 3 wesentlichen Bereichen. Der zentrale Bereich der Schnellübersicht ist hier gerkürzt um den Footer besser anzeigen zu können. Im Verlauf der Beschreibung werden die in der Abbildung enthaltenen lila Ziffern referenziert. Diese sind nicht Teil der Oberfläche, sondern nur für diese Erklärungen eingefügt worden.

### Navbar  
Am oberen Rand ist die Navbar der Anwednung zu sehen. Diese wird je nach Nutzergruppe der NutzerInnen um Auswahlmöglichkeiten erweitert.  
**Grundfunktionen**
- `Home` leitet auf die Startseite (also die Ansicht hier) 
- `Kathegorie` leitet auf eine Listenansicht aller Kategorien. Nach Auswahl einer dieser können Nutzer die darin enthaltenen Artikel einsehen (sofern sie Zugriff auf diesen haben) 
- `Archiv` leitet auf eine Listenansicht aller Kategorien. Nach Auswahl einer dieser können Nutzer die darin enthaltenen **archivierten** Artikel einsehen (TODO PRÜFEN)  
- `Einstellungen` leitet auf die Daten des eigenen Nutzers weiter. Hier können persöhnliche Angaben und die Newslettereinstellungen bearbeitet werden.
- `Kontakt` leitet auf eine Ansicht mit (einer einzigen) Kontaktmöglichkeit bei Problemen aller Art.
- `Artikelsuche` sucht den gegebenen Beriff in sämtlichen Daten aller Artikel (Titel, Berschreibung, Links etc.) und wechselt zu einer Auflistung dieser (selbe Ansicht wie nach Kategorieasuwahl).
- `Logout`-Button logt den Nutzer aus.

**Author** Erweiterung (blau)
- `Publizieren`: Besitzt die Auswahlmöglichkeiten **Artikel** und **Interne Mitteilungen**. Unter diesen können die jeweiligen Entitäten angelegt werden.

**Subadmin** Erweiterung (grün)
- `Administartion`: Besitzt die Auswahlmöglichkeiten **Institute verwalten** und **Interne Mitteilungen verwalten**. Unter diesen können die jeweiligen Entitäten bewarbeitet werden, auch wenn diese nicht vom Nutzer selbst angelegt wurden, sondern von einem anderen Nutzer derselben Institution.
- `Eigene Statistiken`: Hier können Statistiken über Nutzer und Artikel des eigenen Institutes eingesehen werden.

**Admin** Erweiterung (rot)
- `Alle Statistiken`: Besitzt die Auswahlmöglichkeiten **Artikel** und **Nutzer**. Unter diesen können Anwendungsweite Statistiken zu den jeweiligen Entitäten eingesehen werden.
- `Adminbereich`: Besitzt die Auswahlmöglichkeiten **Kategorien**, **Artikel**, **Fachrichtungen**, **Institutionen**, **Nutzer**, **Kontaktpersonen** und **Admin-Mail**. Unter diesen können die Stammdaten der jeweiligen Enitäten eingesehen und bearbeitet werden. Ausnahme bildet der Punkt **Admin-Mail**. Hier können Email Nachrichten verfasst und versendet werden die an alle Admin Nutzer der Anwendung erreichen sollen.

### Schnellübersicht
Die Schnellübersich der Landingpage stellt 3 seperate Listen dar, welche nach dem Login einen Eindruck der aktuellen Veränderungen wiederspiegeln soll. Diese Listen sind von links nach rechts
- **(1)** `neuste Artikel`: Hier werden die 14 neusten Artikel angezeigt, welche der Nutzer nach den für ihn geltenden Bedingungen einsehen kann.
- **(2)** `nächste Fristen`: Hier werden die 14 Artikel angezeigt deren Ablauffrist als nächstes erreicht werden.
- **(3)** `Lesezeichen`: Hier werden die Artikel (mit Beschreibung und Ablaufdatum) angezeigt welche der Nutzer als Favoriten markiert hat.

### Footer (4)
Befindet sich auf jeder Seite der FIT Anwendung. Neben einer E-Mailadresse für Rückfragen können über einen intergrieten Link die Datenschutzbestimmungen der Anwendung eingesehen werden.

## Settings (`/settings`)
Enthält die Auswahlmöglichkeiten **Profil** und **Newsletter** und lässt den Nutzer seine eigenen Stammdaten anpassen.

### Profil (`/settings/profile`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/settings_profile_view.png|alt=settings_profile_view]]  
In der obigen Ansicht können die Stammdatend es eigenen Nutzers geändert werden. Dies folgen den Regeln wir auch schon bei der [Registrierung](https://github.com/sekassel-research/fit-frontend/wiki/Oberfl%C3%A4che#register). Darüber existieren hier die beiden Buttons `Passwort ändern` und `Account löschen`. Account löschen bewirkt nach einer weiteren Bestätigung in einem Model genau das, was es aussagt.
Klickt man auf Passwort ändern, wird folgendes Modal aufgerufen:  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/update_password_view.png|alt=update_password_view]]  
Dieses Modal weißt den Nutzer vor der tatsächlichen Änderung des Passwortes darauf hin, dass nach betreten der Passwortänderung diese nicht verlassen werden kann ohne das ein neues Passwort gesetzt wurde. Wir versucht die Anwendung neu zu laden, wird ebenfalls auf folgende Ansicht weitergeleitet:  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/new_password_view.png|alt=new_password_view]]  
In dieser Ansicht, welche Teil von Keycloak selbst ist, kann das neu gewählte Passwort gesetzt werden.

### Newsletter (`/settings/newsletter`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/settings_newsletter_view.png|alt=settings_newsletter_view]]  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/cancel_newsletter_view.png|alt=cancel_newsletter_view]]