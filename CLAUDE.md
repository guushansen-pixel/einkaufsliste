# Einkaufsliste

Offline Android-App (Haushalts-Einkaufsliste mit adaptierbaren Kategorien,
Vorlagen-Katalog und Laden-Reihenfolgen), reine Web-App in einer Datei, die
per [apk-builder](../apk-builder) zur APK wird. Datenmodell, Funktionen und
die Paste-Import-Heuristik stehen in [README.md](README.md) - dort
nachlesen statt hier duplizieren.

## Build & Test

Kein Bundler, kein Build-Step für die Web-App selbst. Zum Testen **immer
über http**, nie per `file://` - dort ist localStorage still abgeschaltet
und jede Liste verschwindet beim Neuladen, ohne Fehlermeldung:

```powershell
.\tools\serve.ps1            # http://localhost:8101
```

Manuelle Test-Checkliste im Browser:
- Kategorie/Artikel in der Liste anlegen, umbenennen, löschen, per
  Auf/Ab-Pfeilen sortieren.
- Artikel abhaken (wandert ans Ende der Kategorie) und wieder aufheben.
- Vorlage-Tab: Artikel antippen (fügt der aktiven Liste hinzu / entfernt ihn
  wieder), Menü → "Aus Vorlage befüllen (alles)".
- Favoriten-Chip antippen, Stern an einem Listen-Artikel setzen.
- "Liste importieren" mit einem Textausschnitt im Format
  `KATEGORIE\n  Artikel\n  Artikel` **und** einmal mit einer flachen Liste
  ganz ohne Kategorie-Zeilen (muss unter "Unsortiert" landen).
- "Nach Laden sortieren" / "Laden-Reihenfolgen bearbeiten" mit mindestens
  zwei Kategorien und zwei Profilen.
- "Liste leeren" gefolgt von "Letzte Liste erneut verwenden".
- Reload-Test: Seite neu laden, geprüft dass localStorage-Stand
  (Liste, Vorlage, Favoriten, Laden-Profile) erhalten bleibt.
- PDF-Import: "Liste importieren" → "PDF oder Bild wählen" mit einem echten
  Samsung-Notes-Export (Backups unter
  `D:\sicherung pixel 9 ...\Download\Einkaufsliste_*.pdf`), Prüfliste gegen das
  gerenderte PDF abgleichen. Testdateien nie nach `web/` legen (landen sonst
  in der APK) - einen zweiten Server nutzen, der sie unter eigenem Pfad
  ausliefert. **Browser-Pane muss sichtbar sein**: pdf.js rendert über
  requestAnimationFrame und bleibt in einem versteckten Tab einfach stehen.

APK bauen - **immer über den Wrapper**, nie direkt mit apk-builder (er patcht
Teilen-Intent, `singleTask` und die Datei-Brücke nach, Details im Kopf von
`build.ps1`):

```powershell
.\build.ps1 -VersionName 1.3 -VersionCode <hochzaehlen>            # Debug
.\build.ps1 -VersionName 1.3 -VersionCode <hochzaehlen> -Release   # signiert -> dist\
```

`-Release` legt die APK als `dist\einkaufsliste-<Version>.apk` ab (alte werden
entfernt) - den Link oben im README mitziehen. Repo auf GitHub
(`guushansen-pixel/einkaufsliste`, öffentlich): jede Änderung committen und
pushen, die APK in `dist/` gehört mit ins Repo.

Was sich nur auf dem echten Gerät verifizieren lässt: WebView-Force-Dark-
Verhalten, Zurück-Wischgeste, Touch-/Scroll-Verhalten in den Overlays
(Menü, Import, Laden-Reihenfolgen), Dateiauswahl und "Teilen" (native
Brücke `window.ElAndroid`), OCR-Dauer auf dem Handy.

### Gerätetest am Pixel (seit 2026-12-23)

Immer mit `..\apk-builder\tools\pixel.mjs`, keine eigenen adb- oder uiautomator-Skripte.

1. Logik am PC prüfen (Selbsttest, Browser).
2. Testversion bauen (`.\build.ps1` ohne `-Release`) und aus `..\apk-builder` testen:
   `node tools\pixel.mjs test out\Einkaufsliste-debug-<Stempel>.apk ..\einkaufsliste\tools\geraetetest.mjs --shots <Ordner>`.
   Nur prüfen, was der PC nicht kann. Sie liegt mit eigenen, leeren Daten neben der echten App und wird danach gelöscht.
3. Echte App: `node tools\pixel.mjs update <release.apk>` (Update, Start, Absturz-Log).

Auch Kurz- und Nachtests laufen so: neue Prüfpunkte als Schritte in `geraetetest.mjs`, nicht als einzelne
adb-Taps mit Screenshots. In der echten App nur prüfen, was deren Daten oder Signatur braucht. Wer einen
Test beauftragt (Koordinator), schreibt das in den Auftrag.

Fehlt `tools/geraetetest.mjs`, beim ersten Gerätetest anlegen (Muster: `..\zirkus\tools\geraetetest.mjs`)
und vorher mit `pixel.mjs pc` ohne Handy proben. Vor jedem Lauf Daniel fragen, App und Umfang nennen;
ein Ja gilt für genau diesen Lauf. Cloud-Sitzungen erreichen das Handy nicht: Ablauf schreiben, Lauf offen melden.
HealthLog-Übergabe, Sicherung und Datenumzug nur an der Release-App prüfen. Details: `..\apk-builder\CLAUDE.md`.

## Konventionen

- Alles in `web/index.html` (HTML+CSS+JS inline), kein Framework, keine
  externen Abhängigkeiten - muss offline funktionieren. Einzige Ausnahme:
  die OCR-Bibliotheken in `web/vendor/` (lokal mitgeliefert, Quellen und
  SHA-256 in `web/vendor/README.md`). Dort nur klassische Skripte - kein
  `fetch()`, kein Worker, kein ES-Modul: die APK läuft unter
  `file:///android_asset/`, wo all das am `null`-Origin scheitert. **Den
  Origin nicht ändern** (z.B. auf einen https-Asset-Loader): localStorage
  hängt daran, Liste und Vorlage auf dem Gerät wären weg. `new-app.ps1` ohne
  `-Online` aufrufen.
- `icon.xml` liegt bewusst **neben** `web/`, nicht darin.
- localStorage-Keys sind versioniert (`el_list_v1`, `el_template_v1`,
  `el_favorites_v1`, `el_last_list_v1`, `el_storeProfiles_v1`,
  `el_settings_v1`) - bei einer Schemaänderung neue Versionsnummer statt
  stiller Migration.
- Artikel bleiben **ein einziges Freitextfeld** (Text inkl. Menge/Notiz wie
  "10x Eier", "sprite nicht zero!") - bewusste Entscheidung nach Abgleich
  mit einer echten Einkaufsliste, kein separates Mengen-/Einheitenfeld
  einführen.
- **Native `alert()`/`confirm()`/`prompt()` funktionieren in dieser WebView
  nicht** (kein `WebChromeClient` im apk-builder-Template registriert) -
  deshalb gibt es eigene Overlay-Dialoge (`confirmDialog()` /
  `textInputDialog()` in `index.html`). Neue Bestätigungen/Texteingaben
  immer darüber, nie über native Dialoge.
- Kein Netzwerkzugriff, keine KI/API-Anbindung (bewusst v1-Scope, siehe
  README "Zukünftige Phasen").

## Aktueller Stand

v1 fertig und im Browser durchgetestet (Playwright-artige Tool-Interaktion):
Kategorie-/Artikel-CRUD, Abhaken mit Sortierung ans Kategorie-Ende,
Favoriten (auto + manuell angepinnt), Vorlage-Tab mit Tap-to-Add/-Remove
und Verknüpfung zu bestehenden unverknüpften Artikeln (kein Duplikat mehr,
Bug beim ersten Testlauf gefunden und behoben), Paste-Import (Ziel Liste/
Vorlage/beides, mit Undo), Laden-Profile (anlegen/Reihenfolge bearbeiten/
anwenden), Letzte-Liste-Duplizieren, Liste leeren mit Snapshot.

v1.0 (Debug + signierte Release-APK) am 2026-09-26 gebaut und installiert.
Erstes Gerätefeedback ergab drei echte Bugs/Verbesserungen, alle behoben in
v1.1 (code 2, signiert installiert): Import-Heuristik erkannte eingerückte
Artikel mit Doppelpunkt ("Baguette:") fälschlich als Kategorie, und ein
angehängtes kleines "etc" in echten Kategorienamen ("MÜSLI BROT etc") ließ
die Großschreibungs-Erkennung fehlschlagen; Kategorie-/Artikel-Zeilen hatten
zu viele kleine Icons (jetzt ein "⋮"-Aktions-Sheet mit Textlabels); neu:
Artikel↔Kategorie hoch-/herabstufen zum manuellen Korrigieren von
Fehlklassifizierungen, plus ein Mengen-Stepper (+/-) am Artikel. Noch offen:
weiteres Gerätefeedback. Import des vollständigen Originaldokuments wurde
im Browser getestet: alle 15 echten Kategorien korrekt erkannt, 235 Artikel,
Mengen automatisch übernommen, Duplikat automatisch zusammengeführt - einzige
Restauffälligkeit sind ein paar durch die PDF-Textextraktion umgebrochene
Sätze, die als zwei Artikel ankommen (kein Parser-Bug, manuell in Sekunden
korrigierbar). v1.2 (code 3, signiert installiert): rein optisches Redesign
auf Wunsch (Schatten, Farbverläufe, Animationen, Icons), keine
Funktionsänderung. Geplant, aber bewusst nicht in v1: Sync zwischen
Geräten, KI-Import (siehe README).

v1.3 (code 4, 2026-10-17): PDF-/Bild-Import für Samsung-Notes-Exporte
(Offline-OCR, offen/abgehakt aus den Pixeln, Abgleich mit der Vorlage,
Prüfliste) plus "Teilen → Einkaufsliste". Im Browser gegen einen echten
12-Seiten-Export und einen Screenshot getestet; signierte APK in `dist/`.
Gerätetest 2026-10-17 (Pixel 11 Pro, 14-Seiten-Export): "Teilen" funktioniert,
Erkennung stimmt, aber 14 Seiten dauerten auf dem Handy spürbar lange.

v1.4 (code 5): schneller Import. Standardmäßig werden abgehakte Zeilen nicht
per OCR gelesen (Schalter "auch abgehakte Zeilen lesen"). Rohpixel gehen
direkt an Tesseract statt über PNG, das war der größte Einzelposten. Fix:
Zwei-Buchstaben-Kategorien ("TK") wurden vom Screenshot-Filter verworfen.

v1.5 (code 6, 2026-10-25): Edge-to-Edge - `.topbar`, `.sheet`, `.view`
(unten) und `.toast` polstern mit `var(--sat)` / `var(--sab)`; die echten
Leistenhoehen setzt das apk-builder-Template (`env(safe-area-inset-*)`
liefert im WebView 0).
Desktop 12 Seiten: 11 s → ~4 s. Auf dem Handy bestätigt (2026-10-17): "geht
viel schneller".
Auch als GitHub-Release `v1.4` mit APK veröffentlicht. Künftige Versionen:
Tag pushen, Release mit `dist/`-APK als Asset anlegen.

v1.6 (code 7, 2026-11-10), Ergebnis der Code-Durchsicht: **Backup** (Menü →
"Backup speichern (Datei)" / "Backup einspielen") schreibt Liste, Vorlage,
Favoriten, Laden-Profile, Einstellungen und letzte Liste in eine JSON-Datei
(`exportBackup()` / `importBackupText()`); vorher gab es keinen Weg, die
Vorlage auf ein neues Handy zu bringen. In der APK läuft das Speichern über
`ElAndroid.saveFile()` (neu in `build.ps1`, `ACTION_CREATE_DOCUMENT`,
Rückmeldung `window.elFileSaved`), das Einspielen über dieselbe Dateiauswahl
wie PDF/Bild: `checkSharedFile()` erkennt ein Backup am Inhalt
(`looksLikeBackup`, beginnt mit `{`) und schickt es nicht in die
Texterkennung. `pickFile()` lässt dafür zusätzlich JSON/Text/octet-stream zu.
Einspielen fragt nach und lässt sich per Toast rückgängig machen. Ebenso
"Erledigte löschen": `toast(msg, actionLabel, onAction)` kann jetzt eine
Aktion tragen. Im Browser geprüft (Export, Einspielen über simulierte Brücke,
Rückgängig, fremde Datei wird abgelehnt). Gebaut mit dem apk-builder-Template
vom selben Tag (Renderer-Absturz beendet die App nicht mehr - wegen der
Texterkennung hier am nützlichsten). **Am Gerät noch nicht getestet**:
Speichern-Dialog, Dateiauswahl für das Backup, "Teilen" einer .json.

v1.7 (code 8, 2026-12-03): Neu gebaut mit dem apk-builder-Template vom 2026-12-03: gemeinsame Sicherung über HealthLog (ab HealthLog 1.5). Die App schickt einmal am Tag beim Öffnen still ihren Datenstand an HealthLog und kann von dort wiederhergestellt werden (`AppBackup.java`). Am App-Code nichts geändert.

v1.7.1 (code 9, 2026-12-11): Neu gebaut mit der aktuellen Vorlage: schlaegt die gemeinsame Sicherung an HealthLog fehl, versucht die App es nach 1 Stunde erneut statt erst nach 20 Stunden. Sonst unveraendert.
