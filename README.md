# auflinie

Persönliche Website mit Blog, Lebenslauf und Fraktalen, gebaut mit Jekyll 4 und dem Theme Minimal Mistakes. Live unter <https://grenzenloseSchublade.github.io/auflinie/>.

## Dokumentation

| Datei | Inhalt |
|---|---|
| [`docs/pflege.md`](docs/pflege.md) | Inhalte ändern: jede Inhaltsart in höchstens fünf Schritten, Prüfen vor dem Push |
| [`STYLEGUIDE.md`](STYLEGUIDE.md) | einzige normative Quelle für Gestaltung, Code, Sprache, Sicherheit und Arbeitsweise |
| [`README_DEV.md`](README_DEV.md) | Entwicklungsumgebung, Commit-Hook, Hilfsskripte, Hero und CRT |
| [`.devcontainer/README.md`](.devcontainer/README.md) | Dev Container und Versionsquellen |
| [`tests/README.md`](tests/README.md) | Tests, Browser-Projekte, lokale Ausführung |
| [`docs/features/`](docs/features/) | Seitenwechsel, TV-Umschalt-Effekt, Skill-Chips und Skill-Graph |
| [`docs/commit-bereiche.md`](docs/commit-bereiche.md) | alte Commit-Bereiche und ihre Zuordnung zu GIT-8 |
| [`docs/audits/`](docs/audits/) | Audit- und Sicherheitsbericht vom 1. 10. 2026 (Momentaufnahme, nicht normativ) |

## Inhalte pflegen

| Fall | Datei |
|---|---|
| Blogbeitrag, Gastbeitrag | `_posts/JJJJ-MM-TT-titel.md` nach `assets/downloads/post-template.txt`, Bilder in `assets/images/posts/` |
| Lebenslauf, Skills | `_data/cv_content.yml`, Skill-Katalog mit Graph `_data/skills.yml` |
| Startseite | `_data/home.yml` |
| Über mich, neue Seite | `_pages/*.md` |
| Fraktal-Texte | `_data/mandelbrot.yml`, Knöpfe und Hinweise der Panels `_data/fractal_panel.yml` |
| Menü und Footer | `_data/navigation.yml` |
| Datenschutzerklärung | `_pages/datenschutz.md` |
| Kontakt, Social-Links | `_config.yml` → `author.links` |
| Hinweis über dem Blog | `_pages/posts.md` → `blog_notice` |

Vor dem Push: `python3 scripts/content-check.py`. Die CI meldet typische Fehler mit Datei, Zeile und Lösung.

## Lokal starten

Am einfachsten im Dev Container (`.devcontainer/`), er richtet Ruby, Node und alle Pakete ein. Ohne Container: Ruby aus `.ruby-version` installieren, dann

```bash
bundle install
bundle exec jekyll serve
```

und <http://localhost:4000/auflinie/> öffnen. Bei Build-Fehlern hilft oft `bundle exec jekyll clean`.

Der Service Worker läuft nur im Production-Build (`JEKYLL_ENV=production`). Lokal meldet die Seite vorhandene Worker ab und löscht deren Caches, nach einem Wechsel von Production zu Dev reichen zwei Reloads. In Production kommen Seiten cache-first aus dem Precache, ein neuer Build meldet sich per Toast („Neu laden“). Der Worker fasst nur Caches mit dem Präfix `kraftstoff-cache-` an, weil sich alle Projekte unter `grenzenloseSchublade.github.io` einen Origin teilen.

## Seitenoptionen im Front Matter

| Schlüssel | Wirkung |
|---|---|
| `mathjax: true` | lädt das selbst gehostete MathJax 4, Formeln als `$…$` und `$$…$$` |
| `toc: true` | Inhaltsverzeichnis aus den Überschriften, dazu `toc_label`, `toc_icon`, `toc_sticky` |
| `toc_collapse: true` | Inhaltsverzeichnis ausklappbar, der Zustand bleibt im `localStorage` |

In `_data/*.yml` brauchen Inline-Formeln doppelte Backslashes (`$\\{z_n\\}$`), Display-Formeln einfache (STYLEGUIDE MD-3). `content-check.py` prüft das.

## Deployment

Ein Push auf `main` baut und veröffentlicht die Site über GitHub Actions (`.github/workflows/jekyll-gh-pages.yml`), nicht über den nativen Pages-Build, weil `jekyll-paginate-v2` und `jekyll-last-modified-at` nicht auf dessen Whitelist stehen. Ein manueller Start auf einem anderen Branch baut und prüft nur. In den Repository-Einstellungen muss unter **Pages → Build and deployment** die Quelle **GitHub Actions** stehen.

## Lizenz

Leitgedanke: Wissen soll weitergegeben und weiterverwendet werden. Deshalb ist das Repository so offen wie möglich lizenziert, mit wenigen begründeten Ausnahmen.

| Bestandteil | Lizenz |
|---|---|
| **Code**: JavaScript (`assets/js/`), SCSS (`assets/_sass/`), Liquid/HTML-Templates (`_includes/`, `_layouts/`), Bedientexte der Fraktal-Panels (`_data/fractal_panel.yml`), Skripte (`scripts/`, `tests/`), Konfiguration | [MIT](LICENSE) |
| **Wissens-Texte**: Blogbeiträge (`_posts/`), Fraktal-Erklärungen (`_data/mandelbrot.yml`, `_pages/mandelbrot.md`), `assets/downloads/` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de) – Weiterverwendung erlaubt, mit Nennung „Hans Müller, auflinie“ und Link |
| **Persönliches**: Lebenslauf und Profil (`_pages/cv.md`, `_pages/about.md`, `_data/cv_content.yml`, `_data/skills.yml`), Startseiten-Texte (`_data/home.yml`) | Alle Rechte vorbehalten |
| **Bilder und Marke**: Logo und Favicons (`assets/images/Logo.svg`, `favicon*`, `apple-touch-icon.png`), `mandelbrot-preview*.jpg`, das eigene Hero-Motiv `hero-eigen.jpg` mit dem Vorschaubild `og-vorschaubild-eigen.jpg` (erzeugt mit `scripts/hero-motiv/`) | Alle Rechte vorbehalten |
| **`assets/images/background.jpg`** und das daraus abgeleitete Vorschaubild **`assets/images/og-vorschaubild.jpg`** | Adobe-Stock-Lizenz, darf nicht weitergegeben oder weiterverwendet werden |

### Komponenten Dritter

Theme, Bibliotheken und Schriften von Dritten behalten ihre eigenen Lizenzen. Die vollständige Liste mit Version, Herkunft und Lizenz steht in [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
