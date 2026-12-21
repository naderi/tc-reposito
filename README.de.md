# Reposito

[English](README.md) | **Deutsch**

Git im [Total Commander](https://www.ghisler.com) (Dateisystem-Plugin), 32 und 64 Bit.
Reposito zeigt deine Git-Repositories als Dateisystem: die Arbeitskopie mit Statusspalte, Branches, den Commit-Verlauf sowie Commit, Pull, Push, Fetch und Klonen – direkt im Panel, mit den gewohnten Tasten des Total Commander. Es nutzt das installierte `git.exe` und funktioniert deshalb mit jedem Git-Dienst (GitHub, GitLab, Bitbucket, Gitea, eigener Server) und mit lokalen Repositories. Nativ, ohne Laufzeitumgebung, nichts zu installieren außer dem Plugin und Git.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.png">
  <img src="docs/screenshot-light.png" alt="Reposito im Total Commander: links die Arbeitskopie eines Repositories mit dem Git-Status jeder Datei, rechts der Commit-Verlauf">
</picture>

## Aufbau

*Reposito* öffnest du über die Netzwerkumgebung / die Liste der Dateisystem-Plugins.

- Der Hauptordner listet deine Repositories sowie **(Repository hinzufügen)**, **(Klonen)** und **(Einstellungen)**. Ein Repository lässt sich aus der Liste entfernen; seine Dateien bleiben erhalten.
- Ein Repository-Ordner enthält **Arbeitskopie**, **Branches**, **Verlauf** und die Aktionen **(Alles committen)**, **(Gestagtes committen)**, **(Fetch)**, **(Pull)** und **(Push)**.
- Die **Arbeitskopie** zeigt die echten Dateien des Repositories mit ihrem Git-Status (geändert, gestaged, neu, gelöscht) als Symbol und in den Spalten. Normale Dateioperationen funktionieren wie gewohnt.
- **Branches:** Enter wechselt zum Branch, F7 legt einen neuen Branch an, Entf löscht ihn; Umbenennen und Mergen in den aktuellen Branch stehen im Kontextmenü.
- **Verlauf:** ein Eintrag pro Commit mit Hash, Betreff, Datum und Autor. F3 / F5 zeigt den Commit (`git show`); das Kontextmenü wechselt zum Commit, nimmt ihn zurück (Revert) oder kopiert den Hash.

## Aktionen

Das Kontextmenü (Alt+Enter oder Rechtsklick) bietet je nach Auswahl:

- Dateien und Ordner stagen / unstagen, Änderungen anzeigen (Diff), Änderungen verwerfen, zur `.gitignore` hinzufügen.
- Alles committen, Gestagtes committen oder nur die gewählte Datei bzw. den gewählten Ordner committen; die Nachricht wird in einem kleinen Fenster abgefragt.
- Verlauf einer Datei oder eines Ordners, letzte Änderung, Blame (zeilenweise). Diff, Verlauf und Blame öffnen sich im Lister oder auf Wunsch im Standard-Texteditor (Einstellung).
- Pull, Push und Fetch mit Fortschrittsfenster und Abbrechen-Schaltfläche; freundliche Hinweise, wenn ein Repository noch keinen Remote hat oder ein Branch nicht mit einem Remote-Branch verknüpft ist.
- Ein Repository per URL in einen Ordner deiner Wahl klonen; es wird der Liste hinzugefügt.
- Im Explorer anzeigen, Commit-Hash kopieren.

Helles und dunkles Design im Windows-11-Stil (das Einstellungsfenster folgt der Hell-/Dunkel-Einstellung und der Akzentfarbe von Windows), Oberfläche auf Deutsch und Englisch sowie in acht weiteren Sprachen.

## Download und Installation

1. Lade **`Reposito.zip`** vom [neuesten Release](https://github.com/naderi/tc-reposito/releases/latest) herunter.
2. Öffne die ZIP-Datei im Total Commander (Enter auf der Datei) und bestätige die Frage, ob das Plugin installiert werden soll.

Voraussetzung: Total Commander 32 oder 64 Bit unter Windows 10 oder 11 sowie [Git for Windows](https://git-scm.com/download/win). Wird `git.exe` nicht im Pfad gefunden, trage es in der `Reposito.ini` ein.

### Aktualisieren

Der Total Commander hält ein Dateisystem-Plugin bis zum Beenden geladen, deshalb lassen sich `Reposito.wfx` / `Reposito.wfx64` bei laufendem Total Commander nicht überschreiben. Beende den Total Commander und installiere die neue Version, oder benenne die geladene Datei um (zum Beispiel in `Reposito.wfx64.old`), kopiere die neue daneben und starte den Total Commander neu.

## Einstellungen

Rechtsklick auf *Reposito* in der Netzwerkumgebung und *Eigenschaften…* wählen (oder Alt+Enter auf `..` im Hauptordner). Das Fenster bietet:

- Diff, Verlauf und Blame im Standard-Texteditor öffnen,
- das Reposito-Menü beim Rechtsklick zeigen.

Die `Reposito.ini` (im Ordner des Plugins; ist dieser schreibgeschützt, neben der `wincmd.ini`) enthält die Einstellungen und deine Repository-Liste:

| Abschnitt / Schlüssel | Werte | Bedeutung |
|---|---|---|
| `[Repos]` | `Name=C:\Pfad\zum\Repo` | Die Repositories im Hauptordner |
| `[Settings]` `Git` | Pfad zur `git.exe` | Nur nötig, wenn Git nicht automatisch gefunden wird; darf `%COMMANDER_PATH%` enthalten oder relativ zum Total-Commander-Ordner sein |
| `[Settings]` `OpenAsText` | `1` / `0` (Standard `0`) | Diff, Verlauf und Blame im Standard-Texteditor statt im Lister öffnen |
| `[Settings]` `TextEditor` | Pfad eines Programms | Editor für diese Dateien statt des Programms für `.txt` |
| `[Settings]` `RightClickMenu` | `1` / `0` (Standard `1`) | Reposito-Menü beim Rechtsklick in einem Reposito-Panel zeigen |

## Portable Nutzung

Reposito ist zusammen mit einem portablen Total Commander portabel: Die `Reposito.ini` liegt im Ordner des Plugins, Einstellungen und Repository-Liste wandern also mit (eine frühere neben der `wincmd.ini` wird beim ersten Start übernommen). Außerhalb liegt nur `git.exe`: Lege [PortableGit oder MinGit](https://git-scm.com/download/win) irgendwo ab (zum Beispiel neben dem Total Commander) und trage den Pfad bei `Git` ein. Er darf mit `%COMMANDER_PATH%` (Ordner des Total Commander) beginnen oder relativ zu diesem Ordner sein und funktioniert dann auch nach einem Wechsel des Laufwerksbuchstabens:

```ini
[Settings]
Git=%COMMANDER_PATH%\..\PortableGit\cmd\git.exe
```

Jede andere Umgebungsvariable funktioniert ebenfalls. Ohne `Git`-Eintrag sucht Reposito im `PATH` und dann in den üblichen Git-for-Windows-Ordnern. Die Repositories unter `[Repos]` werden mit absoluten Pfaden gespeichert.

## Sprachen

Reposito gibt es auf Englisch, Deutsch, Spanisch, Französisch, Russisch, Ukrainisch, Chinesisch (vereinfacht), Hindi, Portugiesisch und Persisch. Es folgt der Windows-Anzeigesprache; eine andere Sprache wählst du mit `Language=<Name oder Kürzel>` im Abschnitt `[Reposito]` der `Reposito.ini` (zum Beispiel `Persian` oder `fa`; `auto` folgt Windows, `tc` folgt der Sprache des Total Commander).

Die Texte stehen in einfachen `.lng`-Dateien im Ordner `Languages`. Für eine neue Sprache kopierst du `Languages\Template.lng`, übersetzt die rechten Seiten und speicherst sie unter einem neuen Namen – sie erscheint in der Sprachliste.

Korrekturen und neue Übersetzungen von Muttersprachlern sind sehr willkommen – schick sie bitte als [Issue](https://github.com/naderi/tc-reposito/issues) in diesem Repository.

## Lizenz

Freeware – frei nutzbar, aber **nicht zum Verkauf**. Siehe [LICENSE](LICENSE).

## Unterstützung

Wenn Reposito dir Zeit spart, kannst du die Entwicklung auf Ko‑fi unterstützen. ☕

<a href='https://ko-fi.com/N7N123QIX0' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

---

© 2026 [Ali Naderi](https://github.com/naderi) · [digitalent.dev](https://digitalent.dev/de/)
