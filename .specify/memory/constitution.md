# The Flying Flapper Constitution

## Core Principles

### I. Vanilla Web und Apps Script

- Code MUST aus reinem HTML, CSS und JavaScript sowie Google Apps Script bestehen.
- Frameworks (React, Vue, Angular usw.), Build-Schritte, Bundler und npm-Abhängigkeiten
  sind NICHT erlaubt.
- Jede Seite MUST direkt so lauffähig sein, wie sie im Repo liegt (statisches Hosting oder
  Apps-Script-Web-App).

Begründung: Die App ist klein, soll ohne Werkzeugkette wartbar bleiben und muss in Apps Script
eingebettet funktionieren.

### II. Handy zuerst

- Jede Oberfläche MUST zuerst für Smartphones im Hochformat gestaltet und dort geprüft werden
  (Referenzbreite 375 px).
- Die App MUST als Home-Bildschirm-App (PWA mit Manifest und Service Worker) nutzbar bleiben.
- Bedienelemente MUST mit dem Daumen gut treffbar sein (mindestens 44 × 44 px).
- Desktop ist eine Erweiterung, nie der Ausgangspunkt.

Begründung: Die Gäste des Krimidinners nutzen die App am Abend auf ihrem Handy.

### III. Art-déco-Stil der 1920er

- Gestaltung MUST dem Art-déco-Look der Gatsby- und Flapper-Zeit folgen: Gold, Schwarz und
  Creme, geometrische Ornamente, Schriften im Stil der 1920er.
- Neue Seiten MUST sich optisch an Einladungen und Spielerzentrale anlehnen, damit alles wie
  aus einem Guss wirkt.

Begründung: Die App ist Teil der Inszenierung und soll die Stimmung des Abends tragen.

### IV. Nichts geht live ohne Tonys Go (NICHT VERHANDELBAR)

- Keine Änderung darf ohne Tonys ausdrückliche Freigabe veröffentlicht, deployt oder in eine
  aktive Apps-Script-Bereitstellung übernommen werden.
- Merges in `main` erfolgen nur durch Tony oder nach seinem ausdrücklichen Go.

Begründung: Spieler sehen jede Live-Änderung sofort. Ein falscher Stand kann das Spiel verraten
oder stören.

### V. Keine Geheimnisse im öffentlichen Repo (NICHT VERHANDELBAR)

- PINs, Rätsellösungen, Täterauflösung, Spielleiter-Inhalte, API-Schlüssel, Tokens und
  Deployment-IDs mit Zugriffsrechten MUST NOT ins Repo gelangen.
- Solche Werte MUST in Apps-Script-Eigenschaften (Script Properties) oder an anderen privaten
  Orten liegen.
- Jeder PR MUST vor dem Merge auf versehentlich eingecheckte Geheimnisse geprüft werden.

Begründung: Das Repo kann öffentlich einsehbar sein. Ein Spoiler oder ein geleakter Schlüssel
lässt sich nicht zurücknehmen.

### VI. Nichts löschen, Änderungen nur über Branch und PR

- Bestehende Dateien, Inhalte und Funktionen MUST NOT ohne Tonys ausdrückliche Zustimmung
  gelöscht oder überschrieben werden.
- Jede Änderung MUST auf einem eigenen Branch entstehen und per Pull Request eingereicht werden.
- Direkte Pushes auf `main` sowie Force-Pushes und History-Umschreibungen auf geteilten
  Branches sind verboten.

Begründung: Tony braucht alle bisherigen Materialien weiterhin. Branches und PRs halten jeden
Schritt nachvollziehbar und umkehrbar.

### VII. Barrierefreiheit

- Text MUST gut lesbar sein: Fließtext mindestens 16 px, Kontrast mindestens 4,5:1 (WCAG AA),
  auch auf Gold- und Schwarztönen.
- Bilder mit Inhalt MUST einen Alternativtext haben, Bedienelemente eine erkennbare Beschriftung.
- Zierschriften sind nur für Überschriften erlaubt, nicht für längere Texte.

Begründung: Alle Gäste sollen auch bei gedämpftem Licht und kleinem Bildschirm mitspielen können.

### VIII. Immer mit ECC und Spec Kit arbeiten

- Jede Arbeit am Projekt MUST mit Spec Kit erfolgen: neue Funktionen und Änderungen laufen über
  `/speckit-specify`, `/speckit-plan`, `/speckit-tasks` und `/speckit-implement`.
- Dabei MUST immer zusätzlich der Skill „ecc“ (Everything Claude Code) genutzt werden, mit
  seinen Agenten, Skills und Befehlen für Planung, Code-Review, Tests und Sicherheitsprüfung.
- Ist ECC in einer Sitzung nicht installiert oder nicht verfügbar, MUST das vor Arbeitsbeginn
  gemeldet werden, statt stillschweigend ohne ECC weiterzuarbeiten.

Begründung: Ein fester, gleichbleibender Arbeitsablauf sorgt für nachvollziehbare und geprüfte
Ergebnisse.

## Technische Rahmenbedingungen

- Hosting: statische Dateien (PWA-Startseite) plus Google-Apps-Script-Web-App
  (Spielerzentrale), eingebettet oder verlinkt.
- Externe Ressourcen (Schriften, Bilder) SHOULD lokal im Repo liegen oder aus vertrauenswürdigen
  Quellen stammen. Neue Drittanbieter-Skripte brauchen Tonys Zustimmung.
- Die App MUST ohne Anmeldung bei Drittdiensten für Spieler nutzbar bleiben, abgesehen von dem,
  was Apps Script selbst erfordert.

## Entwicklungsablauf und Qualitätsprüfung

- Ablauf: Spec Kit (`/speckit-specify` → `/speckit-plan` → `/speckit-tasks` →
  `/speckit-implement`) auf einem eigenen Branch, danach ein Pull Request.
- Jeder PR MUST enthalten: kurze Beschreibung auf Deutsch, Hinweis auf gelöschte oder geänderte
  Dateien (Ziel: keine gelöschten), und bei sichtbaren Änderungen einen Handy-Screenshot.
- Vor dem PR MUST geprüft werden: Darstellung auf Handybreite, keine Fehler in der Browser-Konsole,
  keine Geheimnisse im Diff, Art-déco-Stil eingehalten.

## Governance

- Diese Constitution hat Vorrang vor allen anderen Arbeitsgewohnheiten im Projekt.
- Änderungen an der Constitution erfolgen nur über `/speckit-constitution`, per PR und mit Tonys
  Freigabe.
- Versionierung nach SemVer: MAJOR für entfernte oder neu definierte Grundregeln, MINOR für neue
  Grundregeln oder Abschnitte, PATCH für Klarstellungen und Wortlaut.
- Jeder PR und jeder Spec-Kit-Plan MUST die Einhaltung der Grundregeln prüfen. Abweichungen
  müssen begründet und von Tony freigegeben werden.

**Version**: 1.1.0 | **Ratified**: 2026-12-09 | **Last Amended**: 2026-12-10
