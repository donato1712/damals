# Düsseldorf damals
 
Eine browserbasierte Karte mit historischen Fotos und Infos zu Orten in Düsseldorf. Jedes Foto (oder jeder Info-Punkt) steht als Pin an der Stelle, wo es aufgenommen wurde oder worum es geht. Ein Tipp auf den Pin zeigt Foto, Titel, Jahr, Erklärtext und Quelle. So lässt sich unterwegs eine Stadtführung "damals und heute" machen, z. B. auf dem Handy oder Tablet.
 
Die Seite läuft komplett auf **GitHub Pages**, es ist kein eigener Server und keine App nötig.
 
## Dateien
 
| Datei | Zweck |
|---|---|
| `karte.html` | Die öffentliche Ansicht. Diese Adresse gibst du weiter. Sie kann nur anzeigen, nicht ändern. |
| `admin.html` | Die Pflege-Oberfläche. Nur mit Token kann man damit etwas verändern. |
| `daten.js` | Alle Einträge (Titel, Jahr, Text, Quelle, Koordinaten, Dateiname). Wird vom Admin automatisch geschrieben. |
| `style.css` | Gemeinsames Aussehen von Karte und Admin. |
| `fotos/` | Alle hochgeladenen Fotos (JPG, max. 1600 px). Wird vom Admin automatisch gepflegt. |
 
## Adressen
 
- Zum Teilen: `https://DEINNAME.github.io/duesseldorf-damals/karte.html`
- Für dich: `https://DEINNAME.github.io/duesseldorf-damals/admin.html`
 
## So funktioniert es
 
**Karte (`karte.html`)**
- Zeigt eine OpenStreetMap-Karte (Bibliothek: Leaflet) mit Pins.
- Roter Pin mit Punkt = Foto-Eintrag. Dunkelblauer Pin mit "i" = reiner Info-Punkt ohne Bild.
- Ein Tipp auf den Pin öffnet die Detailansicht. Ein Tipp auf das Foto zeigt es im Vollbild.
- Der Button "Liste" zeigt alle Einträge, "Standort" zeigt deine Position als blauen Punkt.
- Die Seite liest beim Öffnen `daten.js` und die Bilder aus `fotos/`.
 
**Admin (`admin.html`)**
- Zum Bearbeiten wird ein GitHub-Zugangsschlüssel (Token) benötigt. Er wird nur im Browser des jeweiligen Geräts gespeichert, nie in einer Datei.
- Änderungen werden zuerst als Entwurf im Browser gespeichert (IndexedDB). Sie gehen auch nicht verloren, wenn du die Seite schließt.
- "Veröffentlichen" schreibt Fotos und `daten.js` über die GitHub-API direkt ins Repository. Nach ein bis zwei Minuten ist die Karte aktualisiert.
- Vor dem Veröffentlichen liest der Admin den aktuellen Stand von GitHub und gleicht ihn mit deinen Änderungen ab. Ein Gerät überschreibt so nicht die Änderungen eines anderen, solange nicht derselbe Eintrag an beiden Geräten bearbeitet wurde. Dann gilt die zuletzt veröffentlichte Änderung.
- Die Zahl im Button "Veröffentlichen" zeigt, wie viele Änderungen noch offen sind.
 
## Bedienung im Admin
 
| Aktion | Vorgehen |
|---|---|
| Fotos hinzufügen | "+ Fotos", mehrere Bilder gleichzeitig möglich. Sie werden automatisch auf max. 1600 px verkleinert. |
| Info-Punkt ohne Foto | "+ Info-Punkt", dann Text eintragen und Ort setzen. |
| Foto später zu Info-Punkt | Eintrag öffnen, "Foto hinzufügen". |
| Ort setzen | Eintrag öffnen, "Ort setzen: auf Karte tippen", dann auf die Karte tippen. Alternativ Koordinaten eintippen oder den Pin verschieben. |
| Texte ändern | Eintrag öffnen, Titel / Jahr / Quelle / Text ändern, "Speichern". |
| Eintrag löschen | Eintrag öffnen, "Löschen". Beim Veröffentlichen verschwindet er aus `daten.js`, das Foto wird aus `fotos/` entfernt. |
| Veröffentlichen | "Veröffentlichen". Erst dann sehen Besucher die Änderung. |
 
Ein Foto kann nicht ausgetauscht werden. Zum Ersetzen den Eintrag löschen und neu anlegen.
 
## Einrichtung (einmalig)
 
**1. Repository und Pages**
1. Bei GitHub ein öffentliches Repository anlegen, z. B. `duesseldorf-damals`.
2. Die vier Dateien (`admin.html`, `karte.html`, `daten.js`, `style.css`) hochladen.
3. Unter **Settings, Pages** den Branch `main` und `/ (root)` auswählen und speichern.
 
**2. Token erzeugen**
1. Auf [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new) gehen.
2. Ablauf: maximal 1 Jahr. **Repository access:** *Only select repositories*, dein Repository wählen.
3. **Repository permissions, Contents:** *Read and write*.
4. Token erzeugen und sofort kopieren (beginnt mit `github_pat_`, wird nur einmal angezeigt).
 
**3. Token im Admin eintragen**
1. `admin.html` öffnen, auf ⚙ tippen.
2. Repository als `benutzername/duesseldorf-damals` eintragen, Branch `main`, Token einfügen.
3. "Speichern & verbinden". Auf jedem Gerät muss der Token einmal eingegeben werden.
 
## Datenformat (`daten.js`)
 
```js
window.FOTOS = [
 {
  "id": 1734567890123,
  "titel": "Rathaus am Marktplatz",
  "jahr": "ca. 1905",
  "text": "Das Rathaus mit dem Reiterstandbild.",
  "quelle": "Stadtarchiv Düsseldorf",
  "lat": 51.2257,
  "lng": 6.7727,
  "datei": "1734567890123.jpg"
 }
];
```
 
- `lat` und `lng` sind Zahlen mit Punkt als Dezimaltrenner. Ohne Koordinaten erscheint kein Pin.
- `datei` ist der Dateiname im Ordner `fotos/`. Ein leerer Wert (`""`) bedeutet Info-Punkt ohne Foto.
- Die Datei wird vom Admin geschrieben. Wenn du sie von Hand änderst, trage Änderungen auch im Admin nach, sonst werden sie beim nächsten Veröffentlichen überschrieben.
 
## Sicherheit
 
- Ändern kann nur, wer den Token besitzt. Die Seite `admin.html` selbst ist öffentlich sichtbar, aber ohne Token wirkungslos.
- Token geheim halten, nicht per Mail oder Chat weitergeben.
- Zwei-Faktor-Anmeldung bei GitHub aktivieren.
- Bei Verlust eines Geräts den Token unter **Settings, Developer settings, Personal access tokens** löschen.
- Das Repository ist öffentlich: Fotos, Texte und alle Dateien sind für jeden einsehbar. Nur das Ändern ist geschützt.
 
## Wichtige Hinweise
 
- **Token-Ablauf:** Nach spätestens einem Jahr läuft er ab. Dann erscheint "Token ungültig oder abgelaufen". Einfach einen neuen erzeugen und über ⚙ eintragen, die Daten bleiben erhalten.
- **Zwischenspeicher:** Wenn du `style.css` änderst, erhöhe die Versionsnummer im Link (`style.css?v=2` auf `?v=3`) in `karte.html` und `admin.html`, damit Browser die neue Datei laden.
- **Wartezeit:** Nach dem Veröffentlichen braucht GitHub Pages ein bis zwei Minuten. Bei veralteter Anzeige hilft Neuladen mit Strg+Umschalt+R oder ein privater Tab.
- **Entwürfe:** Nicht veröffentlichte Änderungen liegen nur im Browser des jeweiligen Geräts. Browserdaten nicht löschen, bevor veröffentlicht wurde.
- **Karte lädt nicht:** Die Seite braucht Internet für die OpenStreetMap-Kacheln.
 
## Fehlersuche
 
| Meldung / Problem | Ursache / Lösung |
|---|---|
| Kein Pin auf der Karte | `lat` / `lng` fehlen oder sind keine Zahlen. Ort im Admin setzen und veröffentlichen. |
| Bild fehlt | `datei` stimmt nicht mit dem Dateinamen in `fotos/` überein (Groß- und Kleinschreibung beachten). |
| "Token ungültig oder abgelaufen" | Neuen Token erzeugen und über ⚙ eintragen. |
| "Keine Berechtigung" | Token braucht *Contents: Read and write* für dieses Repository. |
| "Repository nicht gefunden" | Name im Format `benutzer/repo` prüfen, Token muss dem Repository zugewiesen sein. |
| "Konflikt auf GitHub" | Veröffentlichen erneut versuchen. |
| Admin zeigt alte Version | Privater Tab oder Strg+Umschalt+R. Nach dem Hochladen ein bis zwei Minuten warten. |
 
## Technik
 
- Leaflet 1.9.4 (Karte), OpenStreetMap (Kacheln), reines HTML / CSS / JavaScript ohne Build-Schritt.
- Speichern über die GitHub Contents API, lokale Entwürfe in IndexedDB.
- Schriftart Source Serif 4 über Google Fonts.
 
Kartendaten © OpenStreetMap-Mitwirkende.
