## Adminbereich (`/admin`)
Dieser Abschnitt ermöglicht den Zugriff auch sämmntliche Daten der Anwendung. Administratoren können hier von Artikeln über Kategorien bis hin zu Nutzerdaten alles einsehen und bearbeiten.

### Kategorien (`/admin/topics`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_topics.png|alt=admin_topics]]  
In dieser Übersicht werden Kategorien in einer Tabelle dargestellt. Kategorien werden genutzt, um erstellte Artikel näher zu spezifizieren. Nutzer können in ihrem Newsletter-Abonnement Kategorien auswäher die sie interessieren. Mittels des Erstellen Buttons oben rechts in der Ansicht (**1️⃣**) können weitere Kategorien angelegt werden. Bei einem klick auf eine Spalte der Tabelle mit den bestehenden Kategorien können diese bearbeitet werden. Beide Aktionen öffnen dabei folgende Ansicht:

[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_topic_create_or_edit.png|alt=admin_topic_create_or_edit]]  
Neben den Freitexten für Namen und Beschreibund der Kathegorie, sind die folgenden 3 Angaben dafür zuständig, den Nutzer der Kathegorie weiter zu spezifizieren.

- **1️⃣** Unter "Art der Kategorie" kann eine Auswahl zwischen den Werten `Artikelart` und `Ausschreibende Einrichtung` getätigt werden. Für die Artikel macht dies noch keinen größeren Unterschried, da ungeachtet der Wahl in deisem Feld die Kategorien einem Artikel zugewiesen werden können. Die Spezifikation ist nur für die Nutzer wichtig.

- **2️⃣** Durch die Auswahl des Toggelbuttons kann festgelegt werden, das die Kategorie als Fachrichtung eingeordent werden soll. Auf die Datenmenge reduziert, sind diese beiden Informationen identisch und wurden daher in eine Datenbankentität zusammengefasst und werden lediglich mit einem boolean (`isSubjectArea`) unterschieden.  
Die Unterscheidung der zwischen Kategorie und Fachrichtung ist sowohl durch die Angabe bei der Erstellung eines Artikels, als auch durch die damit verknüpften Statistiken motiviert. Diese sollen, wenn auch vom Unfang identisch, von den Nutzern als zwei verscheidene Kriterien angesehen werden.

- **3️⃣** Durch die Auswahl des Toggelbuttons kann festgelegt werden, das die Kategorie als "unsichtbar" markiert wird. Im aktuellen Stand der Anwendung (`v3.0.2`) wird dies in keiner Abfrage berücksichtigt. Ursprüglich war geplant, dies dazu zu verwenden die Kategorie für Nutzer auszublenden, sollte die Kategorie nicht mehr relevant sein.

### Artikel (`/admin/articles`)
Diese Übersicht gleicht der Ansicht [auhtor/article](https://github.com/sekassel-research/fit-frontend/wiki/Author#artikel-authorarticles). Einzige Ausnahme bildet die Navigationsleiste auf der linken Seite des Adminbereichs.

### Fachrichtungen (`/admin/subjectareas`)
Diese Übersicht gleicht der Ansicht [admin/topics](https://github.com/sekassel-research/fit-frontend/wiki/Admin#kategorien-admintopics). Einzige Ausnahme bildet das keine "Art der Kategorie" in der Tabelle angezeigt wird.

### Institutionen (`/admin/insitutions`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_institution.png|alt=admin_institution]]  
In dieser Übersicht werden Institutionen in einer Tabelle dargestellt. Mittels des Erstellen Buttons oben rechts in der Ansicht (**1️⃣**) können weitere Institutionen angelegt werden. Bei einem klick auf eine Spalte der Tabelle mit den bestehenden Institutionen können diese bearbeitet werden. Beide Aktionen öffnen dieselbe Ansicht wie bei der bearbeitung im Bereich der Subadmins (vgl. [subadmin/institution](https://github.com/sekassel-research/fit-frontend/wiki/Subadmin#institution-verwalten-subadmininstitution))

---

## Alle Statistiken (`/statistics`)
Dieser Abschnitt ist in die Subrouten **Artikel** und **Nutzer** unterteilt. Die jeweiligen Diagramme umfassen die Daten der gesammten Anwendung und besitzen keine restriktionen durch Institutionen o.ä.

### Artikel (`/statistics/articles`)
Die 4 Unteransichten dieses Abschnittes werden, wie sonst auch in der Anwendung, über das Seitenmenu angesteuert.

**Artikel pro Jahr**  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_statistics_articles_year.png|alt=admin_statistics_articles_year]]  
In diesem Balkendiagramm wird dargestellt, wie viele Artikel in einem Jahr insgesammt auf der FIT Platform angelegt wurden.  

**Artikel nach Fächergruppen**
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_statistics_article_groups.png|alt=admin_statistics_article_groups]]  
In diesem gestabelten Balkendiagramm wird dargestellt, wie viele Artikel in einem Jahr für eine der existierenden Fächergruppen angeleget wurden. 

**Artikel nach Kategorien**
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_statistics_article_categorie.png|alt=admin_statistics_article_categorie]]  
In diesem gestabelten Balkendiagramm wird dargestellt, wie viele Artikel in einem Jahr für eine der existierenden Kategorien angeleget wurden. 

**Artikel nach Institutionen**
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_statistics_article_institution.png|alt=admin_statistics_article_institution]]  
In diesem gestabelten Balkendiagramm wird dargestellt, wie viele Artikel in einem Jahr von den verscheidenen Institutionen angelegt wurden. 

### Nutzer (`/statistics/uses`)
Die 3 Unteransichten dieses Abschnittes werden über das Seitenmenu angesteuert.

**Nutzer nach Institution**
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_statistics_user_institution.png|alt=admin_statistics_user_institution]]  
In diesem Balkendiagramm wird dargestellt, wie viele Nutzer pro Institution einen Account erstellt haben.

**Nutzer pro Jahr**
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_statistics_user_year.png|alt=admin_statistics_user_year]]  
In diesem Balkendiagramm wird dargestellt, wie viele Nutzer pro Jahr einen Account erstellt haben.

**Nutzer nach Personengruppen**
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/admin_statistics_user_group.png|alt=admin_statistics_user_group]]  
In diesem Torten- und Balkendiagrammm wird dargestellt, wie die Verteilung der Nutzer nach Personengruppen (wie z.B. Professor, Doktorand etc.) ist.
