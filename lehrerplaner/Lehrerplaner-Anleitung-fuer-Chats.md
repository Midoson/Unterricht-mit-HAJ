# Lehrerplaner – Anleitung für Chats

Diese Datei gehört in jedes Projekt, das mit dem Lehrerplaner arbeitet (Schulplaner/Arbeitszeit, Unterrichtsplanung, Reihenplanung). Im Wochenplanungs-Projekt liegt sie als `07_Lehrerplaner.md` und ersetzt `07_Wochenplan-Seite.md`.

## Wo der Planer liegt

- Artefakt: **Mein Lehrerplaner**
- Slug: `5f2c3945-84c9-4612-89c9-e2c79d0e2b15`
- Link: https://claude.ai/artifact/Ckdrw8DK2y55MrTgheGwqv
- Die Daten sind privat und liegen unter `data/users/<id>/…`. Die `<id>` liefert `db_whoami` mit dem Slug. Nicht raten, immer abfragen.

## Lesen (db_get)

Jeder Bereich ist ein Dokument `data/users/<id>/<schlüssel>` mit einem Feld `v`. `v` ist ein JSON-Text und muss erst geparst werden.

| Schlüssel | Inhalt |
|---|---|
| `zeit` | Arbeitszeit: Fenster `fA`/`fB` (Woche A/B, Minuten pro Tag), `tage` (Ausnahmen pro Datum), `auf` (Schreibtisch-Blöcke) |
| `folgen` | Feinplanung je Lerngruppe: Liste von Stunden `{id, thema, note (Obsidian-Name), ziel, mat, kopien, pack, ds (Doppelstunde), done (Datum gehalten), slot, fix}` |
| `grob` | Grobplanung je Lerngruppe: `meta` (Klassengröße, Infos, Themen) und `w` (Wochen ab Montag: `z` = Mo–Fr, `e` = Einheit, `b` = Bemerkung) |
| `plan`, `planB` | Stundenplan Woche A und B (`"Mo-1": {k, f, r}`) |
| `settings` | u. a. `abRef` (ein Montag der Woche A), `zeiten`, `aus` (Tage, an denen die Lehrerin fehlt) |
| `termine` | Kalendertermine |
| `extra` | Zusätzliche Einträge je Datum: `{"2026-12-10": [{id, art, std, thema, mat, note}]}` |
| `settings.aus`, `settings.ausS`, `settings.ausG` | Ausfall: ganze Tage, einzelne Stunden (`"Datum|Stundenindex ab 0"`), Grund je Tag |
| `settings.sj` | Schuljahr und Ferien (`start`, `end`, `name`, `ferien`), wenn in den Einstellungen geändert; sonst gilt 2026/27 |

Ein Schreibtisch-Block in `zeit.auf` sieht so aus:
`{id, t, sub, m (Minuten), c ("v" Vorbereitung, "k" Korrektur, "a" Verwaltung), g (Lerngruppe), frist, fT, day (geplanter Tag), ns (★ nicht nötig), done (abgehakt), skip (gestrichen), les ("Datum|Stundenindex"), wo (Montag der Woche bei wöchentlichen Aufgaben, Regel 15), ist (echte Minuten, nur wenn gemessen)}`.
Für den Wochencheck und den Feierabend zählen `done`, `skip` und `ist`. Abgehakt und gestrichen zusammen heißt: schon erledigt, soll aber keine Zeit mehr nehmen (03). Ein leeres `ist` bleibt leer: nicht schätzen.

## Schreiben: nur über den Eingangskorb

**Nie direkt in `folgen`, `zeit` oder andere Dokumente schreiben.** Der Planer hält seinen Stand im Speicher und würde eine direkte Änderung beim nächsten Speichern überschreiben.

Stattdessen pro Eintrag **ein neues Dokument** anlegen (db_write, `op: "set"`):

`data/users/<id>/lists/eingang/<eindeutige-id>`

Der Planer holt den Eingang ab, sobald er offen ist oder das nächste Mal geöffnet wird. Er sortiert die Einträge ein und löscht dann die Eingangsdokumente. Ein leerer Eingang heißt also: alles ist übernommen.

### Eine Stunde eintragen oder überarbeiten

```json
{
  "gruppe": "LK 11 Deutsch",
  "id": "lk11-emilia-07",
  "thema": "Odoardos Entscheidung",
  "obsidian": "D07 - Odoardos Entscheidung [Emilia Galotti - Frauenbilder im Drama und in der Aufklärung] Klasse 11-13",
  "ziel": "Ich kann Odoardos Handeln aus dem Bürgerlichen Trauerspiel heraus deuten.",
  "material": "Reclam S. 80–86\nhttps://…",
  "kopien": "AB Figurenkonstellation\n2× Folie Tafelbild",
  "pack": "Reclam-Klassensatz",
  "doppel": true,
  "datum": "2026-12-17",
  "fest": false,
  "zeit": "2026-12-08T10:15"
}
```

- `gruppe` wie im Planer (z. B. „5b Mathe“, „9ad Mathe“, „10AD Mathe“, „GK 12 Deutsch“, „GK 12 Mathe“, „LK 11 Deutsch“). Schreibweisen wie „11 LK Deutsch“ werden auch erkannt.
- `thema`: der kurze Name, so wie die Stunde im Planer und im Obsidian-Wochenplaner erscheinen soll.
- `obsidian`: der **genaue Dateiname der Stundennotiz in Obsidian, ohne `.md`**, Zeichen für Zeichen (Bindestriche, eckige Klammern, Leerzeichen). Daraus wird beim Wochen-Export `[[obsidian|thema]]`. Ein falscher Name ergibt in Obsidian einen toten Link. Den Namen deshalb aus der fertigen Stunde übernehmen, nicht neu bilden.
- `doppel: true`: Die Stunde füllt eine Doppelstunde (beide Stunden). Ohne `doppel` belegt sie eine Einzelstunde. In einer Doppelstunde stehen dann zwei Stunden hintereinander, die beim Export mit „+“ verbunden werden.
- `leistung: true`: Die Stunde ist eine Leistungsüberprüfung (Klassenarbeit, Test, HÜ) und wird im Planer gelb unterlegt und automatisch 📌 festgehalten (mit `datum` an diesem Tag, sonst an dem Tag, auf dem sie gerade liegt). Nur `fest: false` verhindert das Festhalten. `leistung: false` nimmt die Markierung wieder weg.
- `vorbereitet: true`: Die Stunde ist fertig vorbereitet, auch ohne Obsidian-Notiz (z. B. Film). Sie zählt dann in der Arbeitszeit als ☑️, offene Vorbereitungsblöcke dazu werden abgehakt. Eine Stunde mit `obsidian` zählt automatisch als vorbereitet. **Entwürfe zählen nie** – auch nicht mit `entwurf: true` und Obsidian-Notiz.
- **`id` immer mitgeben** und für dieselbe Stunde gleich lassen. Gibt es die `id` schon, wird die Stunde **überarbeitet** statt doppelt angelegt (Regel 12: ersetzen statt ergänzen).
- `kopien`: eine Zeile je Kopiervorlage. Ohne Zahl rechnet der Planer mit der Klassengröße, mit „2×“ am Anfang mit dieser Anzahl.
- `pack`: was eingepackt werden muss, eine Zeile je Sache.
- **Keine Hausaufgaben** (`ha`) eintragen: Die Lehrerin pflegt sie an anderer Stelle, der Planer zeigt sie nicht mehr an.
- Die Stundenfolgen heißen im Planer **Feinplanung** (Datenschlüssel bleibt `folgen`).
- `nach`: `id` einer vorhandenen Stunde; die neue Stunde kommt direkt dahinter (für die Stunden einer Reihe). Ohne `nach` und ohne `datum` kommt sie ans Ende der offenen Stunden.
- `datum` ohne `fest`: Die Stunde wird so eingereiht, dass sie auf diesen Tag fällt. Fällt vorher etwas aus, rückt sie mit.
- `datum` mit `"fest": true`: Die Stunde bleibt an diesem Tag (📌), z. B. eine Kursarbeit. Sie belegt alle Stunden der Lerngruppe an diesem Tag.
- Weglassen, was sich nicht ändern soll. Nur mitgeschickte Felder werden überschrieben.
- Stunde löschen: `{"gruppe": "…", "id": "…", "loeschen": true}`.
- `zeit` ist optional und legt die Reihenfolge fest, wenn mehrere Einträge auf einmal kommen.

### Einen Schreibtisch-Block eintragen oder ändern (Wochencheck)

```json
{
  "typ": "aufgabe",
  "id": "kw51-lk11-korrektur",
  "t": "LK 11: 13 Vorträge bewerten",
  "sub": "Korrektur, 45 Min pro Vortrag laut 02",
  "m": 585,
  "c": "k",
  "g": "LK 11 Deutsch",
  "frist": "2026-12-22",
  "day": "2026-12-19"
}
```

- Gleiche `id` überschreibt den Block. `{"typ": "aufgabe", "id": "…", "loeschen": true}` entfernt ihn.
- Für den Wochenplan nach dem Wochencheck: alte Blöcke der Woche löschen bzw. per `id` ersetzen, damit es pro Sache nur einen gültigen Stand gibt (Regel 12).
- Weitere Felder: `"woche": "2026-12-14"` (Montag der Woche) für WebUntis, E-Mails, Schreibtisch und Ordner, Woche planen. Dann zieht „Plan neu ordnen“ sie nie in die Vorwoche (Regel 15). `"ist": 40` trägt die echte Zeit ein, `"erledigt": true` hakt ab, `"gestrichen": true` streicht.

### Eine Einheit in die Grobplanung eintragen (Reihenplanung)

```json
{"typ": "grob", "gruppe": "9ad Mathe", "woche": "2027-01-11", "einheit": "Lineare Funktionen", "bemerkung": ""}
```

- `woche` ist ein Datum in der Woche (wird auf den Montag gesetzt). Die Einheit steht in der Woche, in der sie **beginnt**.
- Optional `"tage": ["1","","2","1",""]` für die Felder Mo–Fr. Ohne `tage` bleiben die Felder unverändert.
- Gleiche Gruppe und Woche überschreibt Einheit und Bemerkung (Regel 12).

### Stunden einer Reihe als Entwurf (Reihenplanung)

Wie „Eine Stunde eintragen“, aber **ohne** `obsidian`. Die `id` folgt dem Muster `<gruppe>-<reihe>-<nr>`, zum Beispiel `9ad-linfkt-03`. Die Unterrichtsplanung liest später `folgen`, findet den Entwurf über Thema und Reihenfolge und schreibt die fertige Stunde **mit derselben `id`** und dem genauen Obsidian-Namen. So entsteht kein Doppel.

### Ausfall eintragen (krank, Ausflug, Fortbildung)

```json
{"typ": "ausfall", "datum": "2026-12-08", "grund": "krank"}
```

- Ohne `stunde`: der ganze Tag fällt aus. Mit `"stunde": 3` nur die 3. Stunde (für eine Doppelstunde beide Stunden einzeln schicken).
- Die Stunden erscheinen im Planer durchgestrichen mit „❌ fällt aus – Grund“. Die Feinplanung rückt nach; feste Stunden (📌) bleiben.
- `"loeschen": true` nimmt den Ausfall zurück.

### Zusätzlicher Eintrag (Vertretung, Fortbildung, Konferenz, Aufsicht, Sonstiges)

```json
{"typ": "eintrag", "id": "vt-2026-12-10-3", "datum": "2026-12-10", "stunde": "3.", "art": "Vertretung", "thema": "7c Englisch, Raum A1.04", "material": ["Arbeitsblätter vom Kollegen"], "notiz": ""}
```

- Erscheint als graue Karte am Tag und im Wochen-Export als `["Do","3.","Vertretung","Sonstiges","7c Englisch, Raum A1.04",["…"],"Notiz"]`.
- Gleiche `id` überschreibt, `"loeschen": true` entfernt. Ein Eintrag streicht keine eigenen Stunden; dafür zusätzlich einen `ausfall` schicken.

### Ein Tagesfenster ändern (Arzttermin, langer Konferenztag)

```json
{"typ": "fenster", "datum": "2026-12-16", "min": 45}
```

`"min": null` setzt den Tag zurück auf das feste Fenster aus Woche A/B.

### Einen Termin eintragen

```json
{"typ": "termin", "id": "konf-2026-12-16", "datum": "2026-12-16", "titel": "Gesamtkonferenz", "zeit": "14:00", "bis": "", "frei": false}
```

`frei: true` macht den Tag (bis `bis`) unterrichtsfrei. Gleiche `id` überschreibt, `"loeschen": true` entfernt.

## Prüfen

Nach dem Schreiben mit `db_list` auf `data/users/<id>/lists/eingang` nachsehen:
- Liegt der Eintrag noch dort, war der Planer seitdem nicht geöffnet. Die Lehrerin soll ihn einmal öffnen.
- Ist der Eingang leer, steht der Eintrag im Planer. Das kann man mit db_get auf `folgen` oder `zeit` bestätigen.

## Wochen-Export für Obsidian

Unter „Diese Woche“ erzeugt der Planer den Block für den Obsidian-Wochenplaner (`### KW …` und `dataviewjs`), auf Wunsch nur mit den abgehakten (gehaltenen) Stunden. Kurs und Farbe pro Lerngruppe: 12 GK/12m, 12 GK/12d, 5b/5b, 9ad E2/9ad, 10ad E2/10ac, 11 LK/11lk.

## Schuljahresende

Der Lehrerplaner bleibt derselbe (gleiche Adresse, gleiche Anleitung). In den Einstellungen unter „Schuljahr abschließen“:
1. „Obsidian-Export (.md)“ und „Sicherung (.json)“ speichern lassen.
2. „Neues Schuljahr beginnen“ mit Namen, erstem und letztem Schultag und Ferien (live nachgesehen). Geleert werden Stundenplan, Stundenfolgen, Grobplanung, Kopier-Liste, Arbeitszeit-Blöcke und Ausfalltage. Zeitfenster, Zeitfaktoren, gemessene Zeiten (`zeit.mess`), Notizen und künftige Termine bleiben.
