# TaskFire

Ein To-do-Programm mit Boards, die Unter-Boards haben können – jedes mit eigenen Aufgaben und Kategorien.
Wird eine Aufgabe fällig, **fängt sie Feuer** und steigt bis zum obersten Board auf, wo du sie siehst. Alles liegt
in deinen eigenen Dateien, ohne Server.

[Readme English](readmeEN.md) · [Download (Releases)](https://github.com/softindustries-de/TaskFire/releases/latest)

![Hauptansicht mit Boards, Aufgaben und Editor](images/main.png)

## So funktioniert es

- **Boards** in einem Baum, z. B. Privat › Haus › Garten. Jedes Board hat Kategorien (Backlog, Diese Woche,
  Warten auf …), die Aufgaben darin sind nach Wichtigkeit sortiert.
- **Feuer**: Erreicht eine Aufgabe ihre Erinnerung oder ihr Fälligkeitsdatum, brennt sie (🔥) und steigt bis zum
  obersten Board auf – oder bis zu einem Board, das als Löschstelle markiert ist. Neue Feuer zeigt das Board mit
  einer blauen Zahl, frisch angekommene Aufgaben mit 🚨.
- **Zurückschicken** (↩) löscht das Feuer und legt die Aufgabe in eine Kategorie ihres Boards zurück; die
  Schnellwahl verschiebt die Erinnerung (morgen, nächste Woche …).

## Aufgaben

- Titel, Notizen, **Erinnerung** und **Fälligkeit**, **Wichtigkeit** mit 1–5 Sternen
- **Checkpoints** (Unteraufgaben) zum Abhaken
- **Links** auf Webseiten, Dateien und Ordner, Anhänge im Datenbank-Ordner; Outlook-Mails per Drag & Drop
- Kurze IDs wie `B-12` zum Wiederfinden
- **Suche** über alle Unter-Boards mit Filter „ab X Sternen“, auch in gelöschten Aufgaben – mit Wiederherstellen

## Tags

Checkpoints, die mit einem Zeichen beginnen, werden zu farbigen Tags: z. B. `@Installateur anrufen` für Personen,
`$Netzteil 60 W` für den Einkauf. Die Tag-Ansicht (#) sammelt alle offenen Punkte je Tag über alle Aufgaben –
praktisch als Einkaufs- oder Anrufliste.

![Tag-Ansicht](images/tags.png)

## Zusammen arbeiten

- Eine Datenbank kann **geteilt** werden; jede Person trägt auf ihren Geräten ihren Namen ein.
- **Übergeben an**: Eine Aufgabe geht an eine andere Person, sie landet in deren **Eingang**. Status (offen,
  übernommen), **Rückfragen** und Antworten laufen über die Aufgabe; bei dir bleibt ein Verweis.
- **Ich übernehme** für Aufgaben auf geteilten Projekt-Boards.
- Wird eine übergebene Aufgabe erledigt, bekommt der Auftraggeber Bescheid.

## Synchronisierung ohne Server

Jedes Gerät schreibt seine eigene Datei in einen Sync-Ordner – Syncthing, OneDrive, Dropbox oder ein
Netzlaufwerk – und liest die Dateien der anderen. Auch Kategorien und Links, die auf zwei Geräten verschieden
ergänzt wurden, werden zusammengeführt; nur wirklich verschiedene Änderungen an derselben Stelle zeigt der
Editor nebeneinander zur Auswahl. Mehrere Datenbanken (z. B. Arbeit und Privat) in eigenen Ordnern sind möglich.

## Benachrichtigungen

- Meldung, sobald eine Aufgabe Feuer fängt – einmal, egal auf welchem Gerät du sie zuerst siehst
- Tray-Symbol und Zahl neuer Aufgaben am Taskleisten-Symbol; Schließen versteckt die App im Tray

## Handy

TaskFire läuft auch auf Android: Boards, Aufgaben und Editor als eigene Seiten, wischen zum Wechseln, die
Zurück-Taste geht eine Seite zurück.

<p>
  <img src="images/phone-1.png" alt="Aufgabenliste auf dem Handy" width="260">
  <img src="images/phone-2.png" alt="Editor auf dem Handy" width="260">
</p>

## Installation

- **Windows**: In den [Releases](https://github.com/softindustries-de/TaskFire/releases/latest) die
  `TaskFire_<version>_x64-setup.exe` herunterladen und starten. Updates kommen automatisch (mit Rückfrage,
  optional auch Vorabversionen).
- **Android**: APK auf Anfrage.

Unter **Einstellungen** (⚙) den Sync-Ordner, deinen Namen, Schriftgröße und Aufbewahrung gelöschter Aufgaben
einstellen.

**Von Version 0.x umsteigen**: Version 2 ist eine Neuentwicklung (Tauri statt Avalonia). Bestehende Datenbanken
werden einmalig übernommen, auf Wunsch mit einem durchsuchbaren Archiv der gelöschten Aufgaben; die alte Version
bleibt in den Releases verfügbar.

## Danke an

- [Tauri](https://tauri.app/) und [React](https://react.dev/)
- Version 0.x: [AvaloniaUI](https://avaloniaui.net/), [ReactiveUI](https://www.reactiveui.net/),
  [LiteDB](https://www.litedb.org/), [Velopack](https://velopack.io/)
