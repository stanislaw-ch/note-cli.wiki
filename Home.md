# Aufbau von note-cli

note-cli ist ein Bash-Skript zum Speichern, Auflisten und Löschen von Notizen.

## Speicherung

Jede Notiz ist eine einfache Textdatei unter `.notes/db/`.
Der Dateiname ist der SHA-256-Hash ihres Inhalts.
Die Dateien haben keinen Titel und keine Dateiendung.

## Befehle

- `./note add <text>` speichert eine Notiz und gibt ihren Hash aus.
- `./note list` zeigt die gespeicherten Notizen mit ihrem Hash.
- `./note delete <hash>` löscht die entsprechende Notiz.

## Branches

- `main` enthält die Befehle `add` und `list`.
- `feature/delete` basiert auf dem Commit für `add` und ergänzt `delete`.
- `gh-pages` ist für die statische Landingpage vorgesehen.