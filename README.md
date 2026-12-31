# Düsseldorf damals
 
Eine browserbasierte Karte mit historischen Fotos und Infos zu Orten in Düsseldorf. Jedes Foto (oder jeder Info-Punkt) steht als Pin an der Stelle, wo es aufgenommen wurde oder worum es geht. Ein Tipp auf den Pin zeigt Foto, Titel, Jahr, Erklärtext und Quelle. So lässt sich unterwegs eine Stadtführung "damals und heute" machen, z. B. auf dem Handy oder Tablet.
 
Die Seite läuft komplett auf **GitHub Pages**, es ist kein eigener Server und keine App nötig.
 
## Dateien
 
| Datei | Zweck |
|---|---|
| `karte.html` | Die öffentliche Ansicht. Diese Adresse gibst du weiter. Sie kann nur anzeigen, nicht ändern. |
| `daten.js` | Alle Einträge (Titel, Jahr, Text, Quelle, Koordinaten, Dateiname). Wird vom Admin automatisch geschrieben. |
| `fotos/` | Alle hochgeladenen Fotos (JPG, max. 1600 px). Wird vom Admin automatisch gepflegt. |
 
## Adressen
 
- Zum Teilen: `https://DEINNAME.github.io/duesseldorf-damals/karte.html`
 
## So funktioniert es
 
**Karte (`karte.html`)**
- Zeigt eine OpenStreetMap-Karte (Bibliothek: Leaflet) mit Pins.
- Roter Pin mit Punkt = Foto-Eintrag. Dunkelblauer Pin mit "i" = reiner Info-Punkt ohne Bild.
- Ein Tipp auf den Pin öffnet die Detailansicht. Ein Tipp auf das Foto zeigt es im Vollbild.
- Der Button "Liste" zeigt alle Einträge, "Standort" zeigt deine Position als blauen Punkt.
- Die Seite liest beim Öffnen `daten.js` und die Bilder aus `fotos/`.
 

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
