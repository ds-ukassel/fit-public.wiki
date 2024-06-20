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