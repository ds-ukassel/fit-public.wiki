In diesem Abschnitt sollen die Funktionalitäten der Anwendung anhand ihrer Oberfläche erläutert werden. Für den Fall, dass sich eine Ansicht zwischen den Nutzergruppen unterscheidet, wird deutlich gemacht, welche Elemente, für welche Nutzergruppe sichtbar sind. Beim einfügen von Bildern wird darauf geachtet, dass diese die Höche von 450pt nicht übersteigen.

## Registrierung
Im ersten Abschnitt wird der Ablauf einer Registrierung beschrieben.

### Login
[[https://github.com/sekassel-research/fit-frontend/wiki/assets/login_view.png|alt=login]]  
Dies ist die Anmeldemaske des FIT. Diese nimmt standardmäßig Emailadresse und Passwort eines Nutzers entgegen sollte bereits ein Account bestehen. Über den Button "Noch kein FIT-Abo? Hier registrieren" gelangt man zur Registriegunsmaske.

### Register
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
