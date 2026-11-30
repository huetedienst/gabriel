# Hütedienst Gabriel — Haus, Tier & Stall

Online-Buchungs- und Terminanfrage-Seite für **Manuela Gabriel** — persönliche Ferien- und Alltagshilfe in **Ennetmoos, Stans, Sarnen & Umgebung (NW/OW)**.

- **Live-Seite (`main`):** https://huetedienst.github.io/gabriel/
- **PR-Vorschau (`/preview/`):** https://huetedienst.github.io/gabriel/preview/

## Funktionen

- **Mehrsprachig (`DE` / `EN`):** Schweizer Hochdeutsch (`de-CH`, strikt ohne `ß`) und Englisch.
- **3 Betreuungskategorien & transparente CHF-Kalkulation:**
  - **Gruppe A (`CHF 38/Std.`):** Leichte Betreuung, Katzen & Kleintiere, Hundespaziergänge, Zimmerpflanzen & Briefkasten.
  - **Gruppe B (`CHF 52/Std.`):** Stallarbeit & Grosstiere (Pferde, Schafe, Ziegen, Kühe).
  - **Übernachtung (`CHF 135/Nacht`):** Anwesenheit über Nacht (ca. 19:00 bis 07:00 Uhr) inkl. Abend- & Morgenrunde.
- **Sichtbare Start- & Enddatum-Bereichsauswahl:** Direktes Anklicken von Start- und Enddatum im Schweizer Monatskalender (`Mo.`–`So.`) mit durchgehendem Bereichsband, automatischem Überspringen gesperrter Wochentage in Preis & `.ics`-Export sowie passenden Abend-Zeitfenstern für Übernachtungen.
- **Direkter Google-Formular-Connector + E-Mail / WhatsApp / Kalender:**
  - Übermittelt Anfragen automatisch im Hintergrund (`keepalive` POST) an das Google-Formular *Betreuungsanfrage*, sobald `mailto:` oder WhatsApp ausgelöst wird.
  - `.ics`-Kalenderexport (inkl. `RRULE` & `EXDATE`) sowie direkter Google-Kalender-Link.
- **Verfügbarkeit & Host-Ansicht:**
  - Globale Sperrwochentage und Ferientage über [`availability.json`](availability.json) steuerbar.
  - Lokale Host-Ansicht für Manuela Gabriel über `?admin=1` erreichbar (`https://huetedienst.github.io/gabriel/?admin=1`).

## Entwicklung & Vorschau-Workflow

Alle Details zu Architektur, Design-System und dem obligatorischen PR-Vorschau-Workflow stehen in [`AGENTS.md`](AGENTS.md).
