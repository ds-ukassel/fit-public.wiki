## Landingpage (`/home`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/home_view.png|alt=home]]  
Nach regulärem Login ist dies die Startseite der Anwendung für jeden Nutzer. Diese besteht aus drei wesentlichen Bereichen. Der zentrale Bereich der Schnellübersicht ist hier gekürzt, um den Footer besser anzeigen zu können. Im Verlauf der Beschreibung werden die in der Abbildung enthaltenen lila Ziffern referenziert. Diese sind nicht Teil der Oberfläche, sondern nur für diese Erklärungen eingefügt worden.

### Navbar  
Am oberen Rand ist die Navbar der Anwendung zu sehen. Diese wird je nach Nutzergruppe der NutzerInnen um weitere Schaltflächen erweitert.  
**Grundfunktionen**
- `Home` leitet auf die Startseite (also die bereits hier zu sehende Ansicht) 
- `Kategorien` leitet auf eine Sammelansicht aller Kategorien. Nach Auswahl einer Kategorie können Nutzer die darin enthaltenen Artikel einsehen (sofern sie Zugriff auf diesen haben) 
- `Artikel` leitet auf eine Listenansicht aller Artikel. Hier können Artikel, die für ihn/sie "zugelassen" sind, einsehen.  
- `Einstellungen` leitet auf die Daten des eigenen Nutzers weiter. Hier können persönliche Angaben und die Newslettereinstellungen bearbeitet werden.
- `Kontakt` leitet auf eine Ansicht mit einer Kontaktmöglichkeit bei Problemen aller Art.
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

---

## Kategorien (`/topics`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/topics_view.png|alt=topics_view]]  
In der Sammelansicht der Kategorien sind diese, zusammen mit den Fachrichtungen dargestellt. Sofern vorhanden, wird eine Kurzbeschreibung angezeigt, welche das Verständnis für neue Nutzer vereinfachen soll. Beim Klick auf eines der Felder wechselt die Ansicht auf die [Artikel](https://github.com/sekassel-research/fit-frontend/wiki/Allgemein#artikel-articles)-Route und stellt die ausgewählte Kategorie/Fachrichtung als Filter ein.

## Artikel (`/articles`)
In der Listenansicht der Artikel wird dem Nutzer eine Übersicht der Daten ermöglicht. Dies kann in 2 Bereiche unterteilt werden:
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/articles_filter.png|alt=articles_filter]]  
Im oberen Teil der Ansicht kann die Liste der Artikel gefiltert werden. Die einfachen Optionen sind hier `Kategorie`, `Fachrichtung` und `Bundesland`. Bei der `Artikelsuche` wird mit einem Eintrag automatisch nach Übereinstimmungen in folgenden Feldern gesucht: Titel/Beschreibung/Kurzbeschreibung/Links/Englische-Links. Zusätzlich dazu kann über die Radiobuttongroup **1️⃣** eingestellt werden, ob es sich bei den Artikeln um `archivierte` (Gültigkeit bereits abgelaufen), um `aktuelle` (Gültigkeit **nicht** abgelaufen) oder um `dauerhafte` Artikel handeln soll. Wie im Rest der Anwendung auch wird der eingestellte Filter erst über einen klick auf den "Filter anwenden"-Button (**2️⃣**) angewendet.  
Darüber hinaus kann über die Schaltfläche unter den Filtern (**3️⃣**) eine Sortierung der Artikel vorgenommen werden. Standardmäßig ist hier das `Erstellungsdatum` eingestellt.  

[[https://github.com/sekassel-research/fit-frontend/wiki/assets/articles_list_view.png|alt=articles_list_view]]  
Im unteren Teil der Ansicht ist die eigentliche Auflistung der Artikel zu sehen. Diese zeigen den `Titel` und `Beschreibung` des Artikels, sowie dessen `Erstelldatum` und `Anmeldefrist`. Neben dem Titel des Artikels wird ein Stern angezeigt (**3️⃣**). Dieser kann ausgewählt werden um diesen Artikel in die Favoriten (und damit in der Auflistung auf rechten Seite der [Home](Home)-Ansicht) aufzunehmen.  
Der Button zum Bearbeiten des Artikels (**4️⃣**) ist auf dieser Ansicht nur dann zu sehen, wenn der Nutzer die `Admin`rolle hat oder selbst Autor des Artikels ist. Über den Button daneben (oder einen klick auf den Titel) gelangt man zur Detailansicht der Artikel.

## Artikel Detail (`/articles/:id`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/articles_detail_view.png|alt=articles_detail_view]]  
In dieser Ansicht ist der volle Umfang eines Artikels einsehbar. Von Oben nach Unten enthält diese folgende Informationen:  
`Titel`, `Favorit`-Stern, `Erstellungsdatum`, `Anmeldefrist`, `Art der Anmeldung`, `hinzugefügte Kategorien`, `Kurzbeschreibung`, `Beschreibung`, `Gültigkeitsdatum` und zuletzt die angegeben `Links`.  
Im Falle eines `dauerhaften Artikels` werden `Anmeldefrist` und `Gültigkeitsdatum` ausgeblendet.

---

## Settings (`/settings`)
Enthält die Auswahlmöglichkeiten **Profil** und **Newsletter** und lässt den Nutzer seine eigenen Stammdaten anpassen.

### Profil (`/settings/profile`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/settings_profile_view.png|alt=settings_profile_view]]  
In der obigen Ansicht können die Stammdaten des eigenen Nutzers geändert werden. Dies folgt den Regeln wie auch schon bei der [Registrierung](https://github.com/sekassel-research/fit-frontend/wiki/Oberfl%C3%A4che#register). Mit Ausnahme der Institution, diese kann nur noch von Admins geändert werden. Dies ist ebenfalls als Information in dem Tooltip hinterlegt. Darüber hinaus existieren hier die beiden Buttons `Passwort ändern` und `Account löschen`. Account löschen bewirkt nach einer weiteren Bestätigung in einem Modal genau das, was es aussagt.
Klickt man auf Passwort ändern, wird folgendes Modal aufgerufen:  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/update_password_view.png|alt=update_password_view]]  
Dieses Modal weist den Nutzer vor der tatsächlichen Änderung des Passwortes darauf hin, dass nach Betreten der Passwortänderung diese nicht verlassen werden kann, ohne dass ein neues Passwort gesetzt wurde. Wird versucht, die Anwendung neu zu laden, wird ebenfalls auf folgende Ansicht weitergeleitet:  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/new_password_view.png|alt=new_password_view]]  
In dieser Ansicht, welche Teil von Keycloak selbst ist, kann das neu gewählte Passwort gesetzt werden.

### Newsletter (`/settings/newsletter`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/settings_newsletter_view.png|alt=settings_newsletter_view]]  
In der obigen Ansicht können die Newsletter-Einstellungen des Nutzers angepasst werden. Neben den Angaben über das Interessengebiet und den Zeitpunkt des Newsletters können hier zusätzliche Einstellungen getätigt werden.
- **1️⃣** Zeigt eine Schaltfläche, über die festgelegt wird, dass der Nutzer alle Artikel seines Institutes zugesendet bekommt, auch wenn diese nicht in sein angegebenes Interessengebiet fallen.  
- **2️⃣** Zeigt eine Schaltfläche, über die festgelegt wird, ob der Nutzer interne Mitteilungen empfangen möchte, oder nicht.
- **3️⃣** Zeigt einen Button, über den der aktuell eingestellte Newsletter abgemeldet werden kann. Nach Betätigung des Buttons öffnet sich folgendes Modal:

[[https://github.com/sekassel-research/fit-frontend/wiki/assets/cancel_newsletter_view.png|alt=cancel_newsletter_view]]  
Bestätigt der Nutzer das Modal, wird der Newsletter abgemeldet und die Daten zurückgesetzt.
