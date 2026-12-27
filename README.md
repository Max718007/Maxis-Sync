# MaxisSync 1.0

Hält Ordner und einzelne Dateien auf lokalen Laufwerken, Netzlaufwerken und USB-Geräten gleich. Aussehen und Bedienung orientieren sich an Maxis DPM.

## Starten

`Programm\MaxisSync.exe` doppelklicken. Benötigt wird Windows x64 mit der **.NET 8 Desktop Runtime**.

Beim ersten Start legst du den Administrator an oder wählst **Ohne Benutzeranmeldung verwenden**. Lege danach die drei Sicherheitsfragen fest: Ohne sie kommst du bei einem vergessenen Administrator-Passwort nur noch über die `Einstellungen.json` neben der Datenbank hinein.

Die ausführliche Anleitung mit Suche öffnest du in der App links unten über **Hilfe**.

## Ablauf

1. **Aufträge → ＋ Neuer Auftrag**: Leer anfangen oder eine Vorlage wählen, zum Beispiel „Dokumente auf USB-Stick sichern“. Seite A, Seite B und Richtung festlegen. Auf Wunsch filtern: nur bestimmte Unterordner oder Dateiendungen oder alle außer diesen, dazu nach Dateigröße und Änderungsdatum. Unter **Kopieren** lässt sich jede Kopie prüfen und das Tempo in MB pro Sekunde begrenzen. Mit **Geöffnete Dateien mitnehmen** kopiert der Auftrag auch, was gerade in Word, Excel oder Outlook offen ist. Nur für ganz gesperrte Dateien fragt Windows dabei einmal nach Administratorrechten. Mit **⧉** kopierst du einen Auftrag samt Einstellungen, und Gruppen ordnen eine lange Liste. Hakst du mehrere Aufträge an, stellt **✎ Gemeinsam ändern** Zeitplan, Filter oder Tempo für alle auf einmal um. Mit **＋ Weiteres Ziel** überträgt ein Auftrag von A auf mehrere Ordner, zum Beispiel auf NAS und USB-Platte (nur Spiegeln und Aktualisieren). Fehlt ein Ziel, laufen die anderen trotzdem.
2. **Simulieren**: Die Vorschau zeigt, was passieren würde. Bis hier wird keine deiner Dateien verändert.
3. Zeilen abwählen, Konflikte entscheiden (**👁 Ansehen** zeigt beide Fassungen von Bildern und Texten nebeneinander), dann **Jetzt synchronisieren**.

Die **Übersicht** beim Start zeigt letzte Läufe, nächste Termine, offene Konflikte, freien Speicherplatz und je Auftrag die Zahl der Läufe, die übertragene Menge und die Dauer. Ein Diagramm zeigt Menge oder Dauer pro Tag, bei längeren Zeiträumen pro Monat oder Jahr. Lief ein Auftrag seit 14 Tagen nicht erfolgreich, steht das dort ebenfalls und Windows erinnert dich daran. Die Tage stellst du unter **Einstellungen → Benachrichtigungen** ein.

**Ausführen** in der Auftragsliste synchronisiert sofort und hält nur bei offenen Konflikten und auffällig vielen Löschungen oder Änderungen an. **Alle ausführen** startet alle oder die markierten Aufträge nacheinander und lässt dabei liegen, was eine Entscheidung braucht. Unter **Zeitplan** im Auftrag lässt er sich automatisch starten: täglich zu festen Uhrzeiten, nur an bestimmten Wochentagen oder Tagen im Monat, alle X Minuten, sofort bei Änderungen, beim Einstecken des USB-Laufwerks oder sobald ein anderer Auftrag fertig ist, mit Bestätigung bei Konflikten und Löschungen oder ohne jede Nachfrage. War die App zu einer festen Uhrzeit aus, holt sie den Lauf beim nächsten Start nach (je Auftrag abschaltbar). Dafür muss die App laufen, im Hintergrund genügt: Mit ✕ verschwindet nur das Fenster, das Symbol neben der Uhr bleibt. Ganz beendet wird sie dort per Rechtsklick. Beides und den Start mit Windows stellst du unter **Einstellungen → Start & Hintergrund** ein. Fehler, nötige Bestätigungen und fertige lange Läufe meldet Windows als Benachrichtigung (**Einstellungen → Benachrichtigungen**).

Unter **Befehle** im Auftrag startest du vor und nach dem Lauf ein Programm oder Skript (.exe, .com, .bat, .cmd, .ps1). Danach kann der PC auch herunterfahren oder in den Energiesparmodus gehen, sobald kein Auftrag mehr läuft. Vorher zählt ein Fenster 60 Sekunden herunter, darin lässt es sich verhindern. Zum Einrichten ist ein eigenes Recht nötig.

Unter **Einstellungen → Sperrzeiten & Akku** legst du Zeiten fest, in denen nichts automatisch läuft oder nur gedrosselt, zum Beispiel Montag bis Freitag 8:00–17:00. Fällige Aufträge laufen danach, einzelne lassen sich ausnehmen. Von Hand starten geht immer. Auf derselben Seite lässt du automatische Aufträge auch warten, solange der PC auf Akku läuft oder die Verbindung getaktet ist, zum Beispiel über einen Handy-Hotspot.

| Richtung | Wirkung |
|---|---|
| Zwei-Wege | Änderungen und Löschungen gehen in beide Richtungen |
| Spiegeln | B wird exakt wie A |
| Aktualisieren | Neues und Geändertes von A nach B, ohne Löschen |

Umbenannte und verschobene Dateien werden bei Zwei-Wege und Spiegeln erkannt und auf der anderen Seite nur umbenannt, nicht neu kopiert.

## Schutz vor Datenverlust

- Alte Läufe im Protokoll löscht die App nur, wenn du unter **Einstellungen → Historie / Protokoll** eine Anzahl Tage festlegst. Die Statistik der Übersicht bleibt dabei erhalten.
- **Papierkorb** und **Protokoll** lassen sich nach Dateiname (auch `*.pdf`), Auftrag und Zeitraum durchsuchen. Das Protokoll zeigt zu jedem Lauf auch Dauer und Menge und lässt sich danach sortieren.
- Gelöschtes und Überschriebenes landet im Papierkorb: im versteckten Ordner `.syncpapierkorb` auf derselben Seite oder in einem eigenen Ordner. Automatisch geleert wird er nur, wenn du unter **Einstellungen → Papierkorb** eine Anzahl Tage oder eine Obergrenze in GB festlegst.
- Fehlt ein Laufwerk oder steckt ein anderer USB-Stick, bricht die Prüfung ab, statt Dateien als gelöscht zu werten. Hat der richtige Stick nur einen anderen Buchstaben, wird er gefunden.
- Ab 5 Löschungen, die mindestens 30 % einer Seite ausmachen, ist eine zusätzliche Bestätigung nötig.
- **Frühere Fassungen:** Der Knopf im Papierkorb und im Protokoll zeigt alle alten Fassungen einer Datei, vergleicht sie mit der jetzigen und holt sie zurück. Beim Spiegeln und Aktualisieren kommt die Fassung auf beide Seiten.
- **Datierte Stände:** Unter **Kopieren** im Auftrag einschaltbar (nur Spiegeln und Aktualisieren). Nach jedem Lauf mit Änderungen entsteht auf Seite B unter `MaxisSync-Versionen` ein Ordner mit Datum. Vorgabe: die letzten 7 Tage und 4 Wochen. Unveränderte Dateien sind darin Hardlinks und brauchen kaum Platz, Seite B braucht dafür NTFS. **🗓** in der Auftragsliste zeigt, kopiert und löscht sie. Dateien darin und auf Seite B nicht direkt bearbeiten, sonst ändern sich die Stände mit.
- **Seite B verschlüsseln:** Unter **Kopieren** im Auftrag einschaltbar (nur Spiegeln und Aktualisieren). Auf USB-Stick oder NAS liegen die Dateien dann mit der Endung `.mxsafe` und sind ohne Passwort nicht lesbar (AES-256). Ordner- und Dateinamen, Größe und Datum bleiben sichtbar. Lesbar machst du sie mit **🔓** in der Auftragsliste oder auf einem neuen PC unter **Import / Export**, dort genügt das Passwort. Vergisst du es, sind die Dateien verloren.
- **Server und Cloud:** Seite B kann mit **☁** im Auftrag auch per SFTP oder WebDAV auf einem Server, in Nextcloud, auf dem NAS oder in OneDrive liegen, ohne eingebundenes Laufwerk. Zugangsdaten sind verschlüsselt gespeichert und gelten nur für dein Windows-Konto auf diesem PC. Der Papierkorb bleibt auf dem Server. Datierte Stände gehen dort nicht. OneDrive braucht ohne das OneDrive-Programm eine eigene, kostenlose Anwendungs-ID von Microsoft, die Schritte stehen in der Hilfe unter **Server und Cloud**.
- **Ordner hineinziehen:** Ein Ordner aus dem Explorer, ins Hauptfenster gezogen, öffnet einen neuen Auftrag mit Name und Seite A. Mit zwei Ordnern sind gleich beide Seiten ausgefüllt, eine einzelne Datei geht auch.
- **Konfliktregeln je Dateityp:** Bei Bildern gewinnt zum Beispiel immer die neuere Datei, bei Word-Dateien wirst du gefragt. Einstellbar je Auftrag mit Zwei-Wege, auch für automatische Läufe.
- **Rechtsklick im Explorer:** „Mit Maxis Sync synchronisieren“ und „Frühere Fassungen anzeigen“ direkt an der Datei oder am Ordner. Einschalten unter Einstellungen → Start & Hintergrund, in Windows 11 zu finden unter „Weitere Optionen anzeigen“.
- **Speicherplatz-Prognose:** Die Übersicht zeigt, wann ein Laufwerk voraussichtlich voll ist, berechnet aus den bisherigen Läufen. Windows warnt auf Wunsch rechtzeitig, einstellbar unter Einstellungen → Benachrichtigungen.
- **Doppelte Dateien finden:** Zeigt gleiche Dateien auf einer Seite eines Auftrags und wie viel Platz sie kosten (Knopf 📑 in der Auftragsliste). Das Suchen allein löscht nichts.
- **Update-Hinweis:** Liegt in einem gewählten Ordner, zum Beispiel auf einem Netzlaufwerk, eine neuere `MaxisSync.exe`, meldet das die App. Einschalten unter Einstellungen → Start & Hintergrund. Eingespielt wird nichts von selbst.
- **Vorschau exportieren:** Speichert die Liste der geplanten Änderungen als PDF (mit Platz für eine Unterschrift) oder CSV, zum Beispiel zur Freigabe durch jemand anderen (Knopf 📤 Exportieren in der Vorschau).
- **Ordner auf einen Tag zurücksetzen:** Du wählst einen Tag, und die App stellt einen Ordner oder den ganzen Auftrag auf beiden Seiten wieder so her, wie er damals war, aus Papierkorb und datierten Ständen (Knopf ⏪ in der Auftragsliste).
- **Wiederherstellung testen:** Die App holt regelmäßig ein paar zufällige Dateien aus Seite B, Papierkorb und datierten Ständen probeweise zurück und prüft sie. Das Ergebnis steht in der Übersicht, Anzahl und Abstand stellst du unter Einstellungen → Start & Hintergrund ein.
- **Nach Datum einsortieren:** Fotos und Videos landen beim Kopieren auf Seite B in Ordnern wie 2026\12, nach Aufnahmedatum. Je Auftrag ein- und ausschaltbar unter „Ordner & Richtung“, bei „Spiegeln“ und „Aktualisieren“.
- **Als ZIP sichern:** Statt einzelner Dateien legt jeder Lauf mit Änderungen auf Seite B eine geprüfte ZIP-Datei mit Datum an, zum Beispiel die letzten 7 Tage und 4 Wochen. Einzelne Dateien und ganze Ordner kommen daraus wie gewohnt zurück, auch ohne die App. Nur beim Spiegeln, je Auftrag einschaltbar.
- **Attribute und Berechtigungen übertragen:** Auf Wunsch kommen „schreibgeschützt“, „versteckt“ und eigene Windows-Berechtigungen mit auf die andere Seite, für jeden Auftrag einzeln einschaltbar.
- **USB-Stick auswerfen:** Nach dem Lauf meldet Windows den USB-Stick oder die externe Festplatte auf Wunsch ab, und eine Meldung sagt, wann du abziehen kannst. Für jeden Auftrag einzeln einschaltbar.
- **Datei suchen:** Sucht einen Dateinamen in allen Aufträgen und zeigt, auf welcher Seite, in welchem Papierkorb und in welchen datierten Ständen oder ZIP-Dateien die Datei liegt (Strg+F).
- **Platzfresser:** Der Knopf 📊 beim Auftrag oder neben einem Laufwerk in der Übersicht zeigt die größten Ordner und Dateien einer Seite, samt Papierkorb und datierten Ständen.
- **Doppelte Dateien aufräumen:** Überflüssige Kopien ankreuzen und in den Papierkorb verschieben. Eine Kopie bleibt immer, und im Protokoll lässt sich das Aufräumen rückgängig machen.
- **Aus der Vorschau ausschließen:** Per Rechtsklick auf eine Zeile werden die Datei, ihr Ordner oder alle Dateien mit dieser Endung künftig ausgelassen. Gelöscht wird dadurch nichts.
- **Auftrag pausieren:** Mit ⏸ in der Auftragsliste ruht ein einzelner Auftrag bis zu einem Tag deiner Wahl und startet dann von selbst wieder. Von Hand geht es jederzeit.
- **Notiz am Auftrag:** Ein Textfeld für Hinweise wie „Stick liegt in der Schublade links“. Die Notiz steht in der Auftragsliste und in der Meldung, wenn ein Laufwerk fehlt.
- **Übersicht anpassen:** „✎ Anpassen“ verschiebt die Bausteine der Übersicht (ziehen oder Pfeile), blendet sie aus und ändert die Breite der Spalten, je Benutzer gespeichert. „Laufwerke …“ zeigt auf Wunsch auch Laufwerke ohne Auftrag.
- **Tutorials:** Beim ersten Start führt ein kurzes Tutorial bis zum ersten Auftrag. Weitere für jeden Bereich stehen in den Einstellungen unter „🎓 Tutorials“.
- **Notausgang Einstellungen.json:** Neben der Datenbank liegt eine `Einstellungen.json`. Sind alle Passwörter vergessen, dort `"Benutzeranmeldung": false` eintragen und die App neu starten, dann ist die Anmeldung aus.
- **Lauf rückgängig machen:** Der Knopf im Protokoll stellt den Stand vor einem Lauf wieder her. Seitdem geänderte Dateien bleiben unberührt, die jetzigen kommen in den Papierkorb. Der Auftrag startet erst wieder von selbst, wenn er einmal vollständig von Hand synchronisiert wurde. Läufe aus älteren Fassungen der App gehen nicht.
- **Verschlüsselungstrojaner:** Würden mindestens 20 Dateien und 30 % einer Seite ersetzt, oder ist bei mindestens 5 Dateien der Inhalt nicht mehr erkennbar, hält der Auftrag ganz an und wartet auf eine Bestätigung, auch beim automatischen Lauf ohne Nachfrage. Je Auftrag unter **Kopieren** abschaltbar.
- Was sich nach der Vorschau noch ändert, wird nicht angefasst.
- **Abgebrochene Kopien:** Dateien ab 16 MB machen nach Abbruch, gezogenem Kabel oder Absturz dort weiter, wo sie aufgehört haben. Bis dahin liegt der Anfang als `.synctmp` neben dem Ziel.
- **Vollprüfung:** Über 🔬 in der Auftragsliste oder alle X Tage nach Zeitplan liest die App jede Datei auf beiden Seiten ganz und findet so auch still beschädigte Dateien (gleiche Größe, gleiches Datum, anderer Inhalt). Die gute Fassung lässt sich übernehmen, die beschädigte kommt in den Papierkorb.

Bitte trotzdem zuerst mit Testordnern ausprobieren. Ein Sync ersetzt kein Backup.

## Design und Sprache

Unter **Einstellungen → Erscheinungsbild** wählst du Dunkel, Hell oder Wie Windows, unter **Sprache** Deutsch oder Englisch. Beides darf jeder wählen und wird nach einem Neustart der App wirksam. Das Design gilt für den PC, die Sprache mit Benutzeranmeldung je Benutzer. Gemerkt wird es in `darstellung.json` im Startordner.

## Benutzer & Rechte

Rollen: Administrator, Verantwortlicher, Bediener, Nur ansehen – oder einzelne Rechte frei vergeben. Die Rechte gelten für Aktionen **in der App**. Wer unter Windows Zugriff auf die Ordner hat, kann sie weiterhin im Explorer ändern.

Je Benutzer einstellbar: Ablaufdatum, automatisches Abmelden nach X Minuten ohne Eingabe, kurze Sperre und Kontosperre nach X falschen Passwörtern. Dazu eigene Rollen und die Mindestlänge für Passwörter. „Ansehen als …“ zeigt die App mit den Rechten eines anderen Benutzers, ohne dass sich dabei etwas ändern lässt. Mindestens ein Administrator bleibt immer aktiv, unbefristet und nicht gesperrt.

Administratoren können die Anmeldung unter **Benutzer & Rechte → Anmeldung ausschalten** abschalten. Dann startet die App direkt, und jeder darf alles außer der Benutzerverwaltung. Die Benutzer bleiben gespeichert. Über **Anmeldung einschalten** oben rechts und das Passwort eines Administrators ist sie wieder aktiv.

**Passwort vergessen:** Wer seine drei Sicherheitsfragen richtig beantwortet, setzt im Anmeldefenster ein neues Passwort. Festgelegt werden sie oben rechts unter **Sicherheitsfragen** oder von der Verwaltung unter **Benutzer & Rechte**. Nach fünf Fehlversuchen ist das Zurücksetzen 15 Minuten gesperrt.

**Passwort speichern:** Füllt die Anmeldung beim nächsten Start aus. Das Passwort liegt verschlüsselt in der Datenbank und ist nur mit demselben Windows-Konto lesbar. Nicht empfohlen, denn wer an diesem Konto sitzt, kommt ohne Passwort hinein.

Aufträge, Benutzer und Protokoll liegen in `%LOCALAPPDATA%\MaxisSync`, also je Windows-Konto. Die Datenbank `sync.db` verschiebst du unter **Einstellungen → Daten & Backup → Speicherort der Datenbank** in einen anderen lokalen Ordner, Logs und Backups bleiben dabei, wo sie sind. Den neuen Ort merkt sich die Datei `speicherort.txt` im Standardordner. Einen ganz eigenen Satz aus Datenbank, Logs und Backups startest du mit `MaxisSync.exe --daten "D:\Ordner"`.

## Historie, Logs und Fehler

- **Historie** (unten links) zeigt die letzten Änderungen, das **Änderungsprotokoll** darin alle, mit Filtern und CSV-Export. Es steht in der Datenbank. Zu jedem Lauf stehen dort Beginn, Ende, Dauer, Zahl der Dateien und übertragene Menge. Einträge erscheinen in der gewählten Sprache, gespeichert werden sie auf Deutsch.
- `Logs\info.log` und `Logs\fehler.log` liegen im Datenordner. Ordner, Größe und Anzahl stehen unter **Einstellungen**.
- Unerwartete Fehler beenden die App nicht: Das Fehlerfenster zeigt die Einzelheiten, **Fortfahren** macht weiter. Dabei entsteht unter `Fehler-Backups` eine Kopie von Datenbank und Logs. Sie enthält auch verschlüsselte Passwörter, also nur an Vertraute weitergeben.
- In Debug-Builds löst `Strg+Umschalt+F12` einen Testfehler aus.
- Die Historie sieht und die Einstellungen ändert zunächst nur der Administrator, nur Design und Sprache darf jeder wählen. Beides lässt sich unter **Benutzer & Rechte** einzeln vergeben.

## Backup und Stammdaten

- **Einstellungen → Daten & Backup:** Backups der App-Daten (`Backups\Backup_<Zeit>` im Datenordner oder in einem eigenen Ordner) von Hand, bei Anlässen wie Tagesstart und Beenden und nach Zeitplan. Vollständig oder nur Änderungen, jedes wird geprüft. Die synchronisierten Dateien sind **nicht** enthalten.
- **Wiederherstellen** prüft das Backup, sichert den aktuellen Stand (wenn das nicht ausgeschaltet ist) und ersetzt dann Aufträge und Einstellungen, bei Administratoren auch die Benutzer. Papierkorb und Protokolle bleiben. Der gemerkte Stand wird geleert, damit ein alter keine falschen Löschungen auslöst.
- **Import / Export** (unten links) gibt Aufträge, Benutzer und Einstellungen als JSON-Dateien weiter. Der Import liest auch Backups und zeigt vorher eine Vorschau.
- Backups und exportierte Benutzer enthalten verschlüsselte Passwörter, also nur an Vertraute weitergeben.

## Grenzen

- Automatische Läufe nur, solange die App läuft (auch im Hintergrund). Änderungen auf USB-Laufwerken lösen keinen Lauf aus
- Leere Ordner werden nur mit dem Haken **Auch leere Ordner übertragen** im Auftrag berücksichtigt
- Ändert sich an einem Namen nur die Groß- oder Kleinschreibung, wird das nicht übertragen
- Windows-Berechtigungen und Dateiattribute werden nur übertragen, wenn du es im Auftrag unter **Kopieren** einschaltest. Der Besitzer einer Datei wird nie übertragen
