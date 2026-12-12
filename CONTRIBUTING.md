# Beitragen zu auflinie

Fehler, Ideen und Gastbeiträge sind willkommen.

## Fehler melden und Ideen vorschlagen

Beides kommt als Issue. Bei einem Fehler helfen: was passiert ist, was erwartet war, die Schritte dorthin, Browser und Betriebssystem, bei Bedarf ein Screenshot.

## Gastbeitrag schreiben

Gastbeiträge kommen als Markdown-Datei nach der Vorlage [`assets/downloads/post-template.txt`](assets/downloads/post-template.txt), Bilder als eigene Dateien. Was der Gast liefert und wie der Beitrag eingepflegt wird, steht in [`docs/pflege.md`](docs/pflege.md#gastbeitrag-einspielen).

## Code beitragen

1. Repository forken und einen Branch nach STYLEGUIDE GIT-4 anlegen, etwa `feat/neues-thema`.
2. Den Commit-Hook einmal einschalten: `git config core.hooksPath .githooks` (siehe [`README_DEV.md`](README_DEV.md)).
3. Committen nach [`STYLEGUIDE.md`](STYLEGUIDE.md) 14.1, etwa `feat(fractal): …`.
4. Branch pushen und einen Pull Request öffnen.

Maßgeblich für Gestaltung, Code, Sprache und Sicherheit ist [`STYLEGUIDE.md`](STYLEGUIDE.md). Die Entwicklungsumgebung und die Prüfskripte beschreibt [`README_DEV.md`](README_DEV.md).
