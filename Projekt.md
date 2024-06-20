# Dependencies
Hier eine Kurzübersicht über die wichtigsten Dependencies des Projektes.

| Package                | Version   | Nutzen   |
| ---------------------- | --------: | ----- |
| Angular                | v16.02.12 | Haupt-Framework |
| angular-ex/semantic-ui | v16.1.1   | UI-Framework |
| Typescript             | v4.9.3    | Programmiersprache |
| keycloak-js            | v21.1.2   | Authentifizierungsservice |
| keycloak-angular       | v14.2.0   | Keycloak-Wrapper für Angular |
| ckeditor               | v41.3.1   | Texteditor für Artikel und weitere Nutzereingaben |
| chart.js               | v4.4.2    | Diagramme zur Übersicht über Nutzergruppen, Artikelzahlen usw. |
| ng2-charts             | v5.0.4    | chart.js-Wrapper für Angular |

# Struktur
Es folgt eine "Schnellübersicht" über die Ordnerstruktur des Fit-Frontend-Projektes.

- **\app**
    - **\config**  
    Enthält eine Liste an Key-Value-Paar-Objekten die vorrangig die Nutzerrollen (siehe Keycloak) beinhalten.

    - **\core**  
    Dieser Abschnitt ist der Sammelplatz für alle technischen Strukturen die entweder genutzt werden, um mit Schnittstellen anderer Services zu kommunizieren (`serive`, `guard`) oder anwendungsübergreifende Kontrollmechanismen bereitzustellen (`guard`, `interceptor`, `models` und Hilfsstrukturen). In diesem Projekt zählen ebenfalls einige Oberflächenelemente dazu (siehe `components`).
       - **\auth**  
        Enthält die `auth.guard.ts`. Der Guard bildet die Hauptkomponente, welche die Authentifizierung mit Keycloak händelt und überprüft ebenfalls die Zugriffsrechte für die unterschiedlichen Bereiche der Anwendung.

        - **\components**  
        Enthält einige Components, die als zentrale Strukturen der Anwendung zum Einsatz kommen. Dies sind zum einen die `contact` und `footer` Komponenten, welche wie `privacy` ausschließlich statischen Text zu jeweils Kontaktdaten und der Darstellung des Pagefooters enthalten.  
        Die Komponente `navigation-bar` beinhaltet die Navigationsleiste und wird in der `app.component.html` referenziert.  
        Die Komponente `home` beinhaltet die Landingpage der Anwendung und wird als Route in der `app-routing.module.ts` referenziert.

        - **\privacy**  
        Enthält eine einzelne Component. Diese beinhaltet die Datenschutzerklärung[^1] des FITs in der `.html`-Datei als (Semi-)Plain-Text.
        
        - **\services**
        Enthält eine Vielzahl an Unterordnern, jeder mit einem einzelnen Service. Diese sind nach Best-Practice[^2] aufgebaut und spiegeln die jeweilige API-Schnittstellen des Backends wider. Die API ist als RESTful-API basierend auf den Datenbank-Entitäten organisiert.
    - **\modules**  
    Enthält die eigentliche Funktionalität der Anwendung. Die Module umfassen die einzelnen Bereiche der Anwendung, welche durch bestimmte Routen voneinander unterteilt werden. Drei bestimmte Routen werden dabei bereits in der `app-routing.module.ts` festgelegt. Diese sind: `/home`, `/contact` und `/privacy`. Diese hierzu gehörigen Components sind nicht unter **\modules**, sondern unter **\core** bzw. **\core\components** zu finden.
        - **\admin**  
        Umfasst alle Routen, die mit `/admin` beginnen... (oder so ähnlich. Weiter mit Übersicht der Funktionen und Verweis zur OBERFLÄCHE Sektion für Details) 
        - **\archive**
        - **\author**
        - **\catalog**
        - **\settings**
        - **\statistics**
        - **\subadmin**

    - **\shared**  
    Dieser Abschnitt ist Sammelplatz aller Elemente, die über die gesamte Anwendung genutzt werden. Dies umfasst zum Beispiel das Datenmodell und wiederverwendbare Oberflächenkomponenten.
        - **\components**  
        Enthält eine Vielzahl an Angular-Components die in den Modulen der Anwendung verwendet werden. Diese sind hier eingeordnet, anstelle eines Unterordners eines Moduls, da sie in mehr als einem Hauptmodul (z.B. `modules/admin` etc.) Verwendung finden. Mit der Verallgemeinerung dieser Komponenten wird sichergestellt, dass das Verhalten einzelner Oberflächenelemente wiedererkennbar und konsistent für den Nutzer ist.
        - **\constants**  
        Enthält mehrere Dateien die, wie der Name vermuten lässt, konstante Werte enthalten, die in der gesamten Anwendung genutzt werden. Erwähnenswert ist hier, dass eine dieser Dateien die Basisrouten für die RESTfull API des Backends enthält (`URLs.constants.ts`).
        - **\directives**  
        Enthält eine Angular-Directive mit deren Hilfe die Validierung von E-Mail-Adressen bei manueller Nutzereingabe überprüft wird. 
        - **\models**
        Enthält die Datenbank-Entitäten der Anwendung. Diese sind `admin-mail`, `article`, `institutions`, `internal-message`, `topic`, `users`. Für eine tiefergehende Erklärung siehe den Abschnitt [Model](https://github.com/sekassel-research/fit-frontend/wiki/Projekt#model)
            - **http-params**  
            Enthält die DTO-Objekte, die für die HTTP-Kommunikation mit dem Backend genutzt werden. Für jede Modell-Entität existiert ein entsprechendes DTO (z.B `user.model.ts` -> `userHttpParameterDTO.interface.ts`)
        - **\utils**  
        Enthält eine einzelne Datei mit dem Namen `monday.helper.ts` (Brauchen wir nicht alle ein bisschen Hilfe an Montagen?). Diese berechnet den nächstmöglichen Montag, um interne Nachrichten zu versenden.

[^1]: DSGVO lässt grüßen.  
[^2]: vgl. [angular.io/guide/architecture-services](https://v17.angular.io/guide/architecture-services)

***

# Model
In diesem Abschnitt sollen die Modell-Objekte des Frontends vorgestellt und wenn nötig, deren Nutzen erläuter werden.

### AdminMail
Admin-Mails können nur von Admins (nicht von Subadmins) erstellt werden, um wichtige Informationen an **alle** Nutzer des FITs zu versenden. Diese können bei Erstellung entweder sofort abgesendet oder gespeichert werden.

```ts
AdminMail {
  _id?: string;         // MongoID
  title: string;        // Title of the mail
  text: string;         // Content of the mail
  createdBy: string;    // Plain ID of the User
  createdByUser?: User; // Optional populated user object
  sent?: boolean;       // Indicator that the mail was submitted
  plannedFor?: Date;    // Submission date-time for the mail
}
```
 Das `AdminMail` Schema wird (wie alle anderen Schemas der Anwendung) gleichzeitig auch für sämtliche Variationen genutzt, die normalerweise eigene Interfaces darstellen (z.B. Partials oder Aggregated Versionen). Der `?`-Operator kennzeichnet hierbei die Felder, die nicht immer angegeben werden oder Felder, die nicht immer aggregiert sind.


### Article
Artikel sind der Hauptinhalt der FIT Anwendung. Diese werden per Newsletter-Email an die Nutzer gesendet, wenn deren angegebenen Interessen mit den Angaben im Artikel übereinstimmen.

```ts
Article {
  _id: string;                          // MongoID
  title: string;                        // Title of the article
  shortDescription: string;             // Short description of the article
  description: string;                  // Full description of the article
  links: string[];                      // References for the articles content
  updated_at?: Date;                    // Update timestamp set in backend
  institutionRestrictions?: string[];   // Optional List of target institute
  federalStateRestrictions?: string[];  // Optional List of target states
  subjectAreas?: Topic[];               // Specification of subject area
  topics?: Topic[];                     // Specification of included topics
  registerForm?: string;                // Form of registration
  registerDate?: Date;                  // Due date for given registration
  validDate?: Date;                     // Optional expiration date
  permanentFlag?: boolean;              // Optional permanency indicator
  author?: User;                        // Optional populated article author
  authorId?: string;                    // Author id (don't know why optional)
  englishLinks?: string[];              // Optional english-language references
}
```
- `institutionRestrictions` legt fest, dass nur Nutzer der festgelegten Institute den Artikel einsehen können. Bei leerer Liste können alle Nutzer darauf zugreifen.  
- `federalStateRestrictions` legt fest, dass nur Nutzer der festgelegten Bundesländer den Artikel einsehen können. Bei leerer Liste können alle Nutzer darauf zugreifen.  
- `registerForm` beschreibt die Art der Registrierung für den beschriebenen Inhalt des Artikels. Beispiele hierfür sind "Anträge", "Veranstaltungsanmeldung" etc.  
- `validDate` sagt aus, wie lange die Informationen des Artikels gültig sind. Dies kann beim Erstellen eines Artikels festgelegt werden. Artikel mit "abgelaufener" Gültigkeit werden bei der Übersicht ausgeblendet.  
- `permanentFlag` bildet das Gegenstück zu `validDate`. Ist dieser gesetzt, wird der Artikel immer in der Übersicht angezeigt.

### (View)Contact
Kontakte sind ein Unterobjekt der Institute (`institute.model.ts`). Da Kontakte eine eigene Übersicht und API-Endpunkt besitzen, wurden ViewContacts angelegt, um als eigenständiges DTO genutzt werden zu können.
```ts
ViewContact {
  name: string;
  email: string;
  phone: string;
  institution: string;
}
```