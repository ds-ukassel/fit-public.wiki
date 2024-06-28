Dieser Bereich ist mit Rolle "Author" oder höher verfügbar.

### Artikel (`/author/articles`)
Diese Übersicht gleicht der Ansicht [/articles](https://github.com/sekassel-research/fit-frontend/wiki/Allgemein#artikel-articles). Einzige Ausnahme bildet die "Erstellen"-Button am oberen Ende der Ansicht. Bei einem Klick auf diesen öffnet sich eine Ansicht zur Erstellung eines Artikels. Zur Übersichtlichketi wird diese im folgenden in 2 Teile unterteilt:  

[[https://github.com/sekassel-research/fit-frontend/wiki/assets/author_article_create_first.png|alt=author_article_create_first]]  
Der erste Teil der Artikelerstellung umfasst den eigentlichen Inhalt des Artikel. Angefanen mir einem `Titel` einer `Kurzbeschreibung` und einer ausführlichen `Beschreibung`.  
Darauf folgt ein Feld (**1️⃣**) zur Spezifizierung der `Einreichungsform` (z.B. Anträge). Das Datumsfeld **2️⃣** legt die `Frist` für die zuvor angegebene Einreichungsform fest.  
Nachdem diese Angaben gemacht sind, kann über das Felde **3️⃣** die Institution und über Feld **4️⃣** das Bundesland eingestelltwerden, für die dieser Artikel relevant ist. Zuletzt muss noch eine `Link` eingefügt werden, über den weitere Informationen zu erhalten sind. **Pflichtfelder** sind `Titel`, `Einreichungsform` und dessen `Frist`, sowie mindestens ein `Link`.
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/author_article_create_second.png|alt=author_article_create_second]]  
Im zweiten Teil der Ansicht werden die anwendungsspezifischen Daten behandelt. Diese sind zunächst die Pflichtfelder für die `Fachrichtung` und die `Kategorie` unter die der erstellte Artikel eingeordet werden soll.  
Abschließend muss über das Datumsfeld **5️⃣** die `Gültikeit` des Artikels angegeben werden. In der Regel sind die `Frist` und die `Gültigkeit` eines Artikels dasselbe Datum. Nur in seltenen Ausnahmen ist dies nicht der Fall.  
Eine der geplanten Ausnahmen bildet der `Dauerhafte Artikel` der über den Toggle **6️⃣** eingestellt werden kann. Wird dies ausgewählt, entfallen `Frist` und `Gültigkeit`als Pflichfelder. Dauerhafte Artikel werden einal pro Quartal in einem gesonderten Abschnitt des Newsletters angegeben.

### Internal Messages (`/author/internalMessages`)
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/author_internal_message_view.png|alt=author_internal_message_view]]  
In der obigen Ansicht können die eigenen ausstehenden internen Nachrichten eingesehen werden. Interne Nachrichten werden bei der Erstellung automatisch dem Institut des Verfassers zugeordnet und werden auch nur an die Mitglieder dieses Instituts versendet.  
Zentral in dieser Ansicht ist die tabellarische Darstellung der Nachrichten. Neben einer Checkbox und dem Titel wird in der dritten Spalte angezeigt, ob die Nachricht bereits versendet wurde. Die vierte Spalte zeigt das Datum an, zu welchem die Nachricht versendet werden soll.  
**WICHTIG!:** Interne Nachrichten werden immer am darauffolgenden Montag zum Erstellungsdatum versendet. Dieser wird vom `monday.helper.ts` ([hier](https://github.com/sekassel-research/fit-frontend/blob/master/src/app/core/utils/monday.helper.ts)) berechnet.

Neben der Tabelle gibt es auf dieser Ansicht noch 2 weitere wichtige Funktionen:

**1️⃣** Ist ein Kontextmenü mit 3 Optionen. Alle in der Tabelle markierten Mitteilungen können folgenden Aktionen unterzogen werden:
- **Löschen**: alle markierten Mitteilungen werden unwiederbringlich gelöscht, ohne die Nachrichten zu versenden.
- **Versenden**: alle markierten Mitteilungen werden für den Versand am nächstmöglichen Montag markiert. Bereits versendete Nachrichten können so erneut versendet werden.
- **Nicht Versenden**: alle markierten Mitteilungen werden aus der Versandliste des folgenden Montags ausgetragen. Nicht gesicherte Mitteilungen (also als gesichert markiert) werden damit automatisch gelöscht.

**2️⃣** Ist ein Button, über den ein Modal zur Erstellung von internen Mitteilungen geöffnet werden kann. Dies ist dieselbe Komponente, die geöffnet wird, wenn eine bestehende Mitteilung aus der Tabelle bearbeitet wird.  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/internal_message_create_or_edit_view.png|alt=internal_message_create_or_edit_view]]  
Hier können Titel und Text, sowie Zusatzinformationen für eine interne Mitteilung eingegeben werden. Am unteren Ende der Eingabe kann der Nutzer festlegen, dass diese Mitteilung auch nach dem Versenden gesichert (also gespeichert) bleiben soll. Dies ist eine Möglichkeit, um Mitteilung mehrfach zu versenden. Beim Klick auf den `Sichern`-Button (egal ob anlegen oder aktualisieren) wird die Mitteilung automatisch für den nächstmöglichen Montag eingeplant. Wenn das Speichern erfolgreich war, wird dem Nutzer noch folgende Nachricht angezeigt:  
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/internal_message_success.png|alt=internal_message_success]]  