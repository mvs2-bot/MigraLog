# KopfschmerzTracker (MigraLog)

Single-File-PWA aus der mvs2-App-Familie: Kopfschmerztage, Schmerzstärke, Auslöser und Medikamente
mit wenigen Fingertipps erfassen. Gleiche Designsprache und gleicher Kontozugang wie DailyMind.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `index.html` | die komplette App: HTML, eigenes CSS, Alpine.js und supabase-js über CDN |
| `manifest.json`, `sw.js` | installierbar, App-Hülle offline verfügbar |
| `icon.svg`, `icon.png`, `apple-touch-icon.png`, `icons/` | App-Icon im Langschatten-Stil (Kopf mit Blitz auf Pflaume), maskable und Favicon |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io` geladen (Zurück/Neu laden in der iOS-Web-App) |
| Datenbank | Migration `…_migralog_core` im Repo `supabase-core` |

## Erfassung (ein Eintrag pro Tag)

Bereich „Heute“ mit Tageswechsel wie in DailyMind. Schmerzstärke 0–5, Kopfschmerzart (Migräne, Spannungskopfschmerzen,
stechend, dumpf), Beginn, Begleitsymptome, mögliche Auslöser (auch eigene), Ort und Phase (Warnzeichen/Aura, aktiver Anfall,
abklingend, schmerzfrei) als kompakte Auswahllisten, Medikation (Kaffee, Ibuprofen) mit Einnahmezeit und Wirkung,
Einschränkung im Alltag, Notiz.
Gespeichert wird automatisch. Ohne Netz bleibt der Eintrag auf dem Gerät und wird nachgeschickt.

## Auswertung (Bereich „Verlauf“)

- Zeitraum umschaltbar: Woche, Monat, Jahr, Gesamt (jeweils mit Vergleich zum Zeitraum davor).
- Kopfschmerztage, Ø Schmerzstärke, häufigster Auslöser und stärkster Tag, schmerzfreie Tage in Folge
  (Tage ohne Eintrag zählen als schmerzfrei), Einträge des Zeitraums zum Ausklappen.
- Kalender mit Farbe je Tag: Salbei schmerzfrei, Bernstein 1–2, Orange 3, Himbeere 4–5.
  Die Datenbank erlaubt weiter 0–10; ältere Werte über 5 zählen als stark.
- Ab 10 Tagen mit Schmerzmitteln im Monat ein sanfter Hinweis (`MED_DAYS_HINT`).
- Trend der letzten 12 Monate: Balken je Monat (Höhe = Kopfschmerztage, Farbe = Ø Stärke), Tippen wählt den Monat.
- Export als CSV für den Arzttermin (Profilmenü oder „Verlauf“).

## Rollen und Datenschutz

- Zugang mit mindestens Rolle **Mitglied** für die App `migralog` (Admin-Einstellungen im Dashboard).
- Einträge sind **strikt privat** (RLS): auch Admins sehen keine fremden Einträge. Admins bekommen
  im Profilmenü den Link zu den Admin-Einstellungen.
- Name, Profilbild und Hell/Dunkel kommen aus dem gemeinsamen Konto (`overall_profiles`, `overall-theme`).

## Design

Wie DailyMind: Systemschrift, Überschriften in New York, weiße Karten auf `#f2f2f7`, dunkel `#1c1c1e` auf Schwarz.
Akzent Pflaume `#7a4a8f` (dunkel `#cfa6e6`). Handy bis 1023 px einspaltig, ab 1024 px eigenes Layout
(„Heute“ zentriert auf 720 px; „Verlauf“ mit vier Statistik-Karten, darunter Kalender und Einträge nebeneinander, max. 1200 px).
Bei Änderungen die Cache-Version in `sw.js` hochzählen.
