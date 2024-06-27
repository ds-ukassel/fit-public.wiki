Unter dieser Route sind die Reiter `Administration` und `Eigene Statistiken` sowie deren Subrouten vereint (vgl. [Navbar](https://github.com/sekassel-research/fit-frontend/wiki/Allgemein#landingpage-home)). 

### Institution verwalten (`/subadmin/institution`)
Diese Ansicht lässt den Nutzer die Stammdaten der eigenen Institution verwalten. Neben dem Namen der Institution sind 5 weitere Datenpunkte festlegbar.  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/subadmin_institution_view.png|alt=subadmin_institution_view]]  

- **1️⃣** Hier kann die Art der Institution festgelegt werden. Die auswählbaren Daten stammen aus der Datei `utils.constants.ts` ([hier](https://github.com/sekassel-research/fit-frontend/blob/main/src/app/core/constants/utils.constants.ts)) und sind statisch.
- **2️⃣** Hier kann das Bundesland, in dem sich die Institution befindet, festgelegt werden. Die auswählbaren Daten stammen aus der Datei `utils.constants.ts` ([hier](https://github.com/sekassel-research/fit-frontend/blob/main/src/app/core/constants/utils.constants.ts)) und sind statisch.
- **3️⃣** Hier können die Bezeichnungen der Fachbereiche einer Institution festgelegt werden. Über die **+** und **-** Buttons werden diese hinzugefügt oder entfernt.
- **4️⃣** Hier können Kontaktpersonen für die Institution hinzugefügt werden. Kontaktpersonen bestehen aus `Name`, `E-Mail-Adresse` und einer `Telefonnummer`. Kontaktpersonen werden außerhalb dieser Ansicht nur in einer Übersicht über Kontaktpersonen im Bereich der Admins angezeigt. Die Notwendigkeit für diese Daten besteht darin, dass Kontaktpersonen nicht zwingend einen Account im FIT besitzen, diese aber bei Fragen oder Problemen mit Informationen ihre Institution betreffend von den Admins des FIT erreichbar sein müssen.
- **5️⃣** Hier können (Email-)Domains eingegeben werden, welche der Institution zugeordnet werden können. Bei der Registrierung eines Nutzers wird dessen E-Mail-Adresse gegen die Angaben der Domains aller Institutionen abgeprüft um festzustellen, ob dieser Teil des FIT-Netzwerkes ist und Zugriff auf dessen Funktionen haben darf (Institutionen zahlen Geld um das FIT nutzen zu dürfen).

### Interne Mitteilungen verwalten (`/subadmin/internalMessages`)
Diese Ansicht ist identisch zu der im Abschnitt [Author/Interne Mitteilungen](https://github.com/sekassel-research/fit-frontend/wiki/Author#internal-messages-authorinternalmessages) beschriebenen Oberfläche. Im Code stelle sie zwei verscheidene Komponenten dar, die ledigleich einen identischen Aufbau der Oberfläche besitzen. Der Unterschied beider Komponenten liegt darin, das in der Übersicht der Subadmin die Mitteilungen aller Nutzer des eigenen Institutes eingesehen und bearbeitet werden können, wärend es beim Author nur die eigenen Mitteilungen sind.

### Eigene Statistiklen (`statistics/subadmin/user`)
Diese Ansicht ist in 7 weitere unterteilt. Diese können über die Auswahl auf der linken Seite **1️⃣** eingebledet werden. Jede der hier enthaltenen Diagramme stellt die Nutzer der eigenen Institution nach unterschiedlichen Kriterien dar. Am oberen Rand der Diagramme **2️⃣** wird die Gesamtanzahl der Nutzer aus dem eigenen Institut dargestellt.  
Folgende Diagramme können hier eingesehen werden:

#### Neue Nutzer der Institution pro Jahr (`?sortBy=newUser`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/subadmin_statistics_newUser.png|alt=subadmin_statistics_newUser]]  
In diesem Balkendiagramm wird dargestellt, wie viele neue Nutzer pro Jahr hinzugekommen sind. Die Daten hierfür werden aus dem UUID des User-Objektes extrahiert (siehe Zeile 331ff [hier](https://github.com/sekassel-research/fit-backend-service/blob/master/src/statistic/statistic.service.ts#L329)).

#### Neue Nutzer der Institution pro Monat (`?sortBy=newMonthlyUser`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/subadmin_statistics_newMonthlyUser.png|alt=subadmin_statistics_newMonthlyUser]]  
In diesem Balkendiagramm wird dargestellt, wie viele neue Nutzer pro Monat eines ausgewählten Jahres hinzugekommen sind. Die Auswahl des Jahres geschrieht über die Schaltfläche am oberen Ende des Diagramms (**1️⃣**)
de
#### Nutzer der Institution nach Fachgebieten (`?sortBy=department`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/subadmin_statistics_department.png|alt=subadmin_statistics_department]]  
In diesem Tortendiagramm wird dargestellt, wie die Verteilung der Nutzer in den Fachgebieten der Institution ist. Das Tortendiagramm gibt diese Information in Prozent wieder. Über die Schaltfläche **1️⃣** kann auf eine Darstellung in einem Balkendiagramm umgeschaltet werden, welche die tatsächlichen Nutzerzahlen anzeigt.

#### Nutzer der Institution nach Personengruppen (`?sortBy=statusGroup`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/subadmin_statistics_status_group.png|alt=subadmin_statistics_status_group]]  
In diesem Torten- und Balkendiagrammm wird dargestellt, wie die Verteilung der Nutzer nach Personengruppen (wie z.B. Professor, Doktorand etc.) der Institution ist.

#### Empfängt alle Institutions Artikel (`?sortBy=institutionArtikle`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/subadmin_statistics_institution_article.png|alt=subadmin_statistics_institution_article]]  
In diesem Torten- und Balkendiagramm wird dargestellt, wie viele Nutzer die Option ausgewählt haben, alle Artikel ihres Institutes (ungeachtet der präferierten Kathegorien oder Interessensbereiche) im Neswletter zugesendet zu bekommen (vgl. [hier](https://github.com/sekassel-research/fit-frontend/wiki/Allgemein#newsletter-settingsnewsletter)). Zusätzlich wird auch angezeigt, welche Nutzer kar kein Abo angegeben haben. Das Tortendiagramm zeigt diese daten weider prozentual an, das Balkendiagramm die exakten Werte.

#### Empfängt Interne Mitteilungen (`?sortBy=internalMessages`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/subadmin_statistics_internal_messages.png|alt=subadmin_statistics_internal_messages]]  
In diesem Torten- und Balkendiagramm wird dargestellt, wie viele Nutzer die Option ausgewählt habe, keine internen Mitteilungen zu erhalten (vgl. [hier](https://github.com/sekassel-research/fit-frontend/wiki/Allgemein#newsletter-settingsnewsletter)). Dieser Wert ist nach Registrierung automatisiert auf `true` gesetzt. Die "kein Abonnement" Angaben ergeben sich aus fehlerhaften Datensätzen, bei denen dieser Wert auf `null` steht. 

#### Wochentag Übersicht (`?sortBy=daysMessages`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/subadmin_statistics_days.png|alt=subadmin_statistics_days]]  
In diesem Balkendiagramm wird dargestellt, an welchen Wochentagen die Nutzert angegeben haben, dass sie ihre Newsletter erhalten möchten.