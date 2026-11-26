# Protein-Mittag

Kleine Handy-App für ein schnelles Mittagessen ohne Kochen mit ca. 40–60 g Protein. Alle Zutaten gibt es im Supermarkt.

## Funktionen

- **Schalter:** Büro (riecht nicht), Mit Vorbereitung, Keine Reste, Vegetarisch, Mikrowelle da, Heiße Theke, Favoriten
- **Protein-Bereich** per Schieberegler
- **Nährwerte** je Gericht: Protein, kcal, Kohlenhydrate, Fett und die Energieverteilung
- **Einkaufsliste** zum Abhaken und Kopieren
- **Eigene Gerichte:** neu anlegen oder ein vorhandenes als Variante anpassen. Diese Gerichte werden nur auf dem jeweiligen Gerät gespeichert und lassen sich über die Fußzeile kopieren und auf einem anderen Gerät einfügen.
- **Offline nutzbar**, sobald die App einmal geladen wurde

## Auf den Home-Bildschirm legen

- **iPhone (Safari):** Teilen → „Zum Home-Bildschirm“
- **Android (Chrome):** Menü ⋮ → „App installieren“ oder „Zum Startbildschirm hinzufügen“

## Gerichte für alle dauerhaft ergänzen

Die Daten liegen in zwei Dateien:

- `data/zutaten.json`: Nährwerte je 100 g (`kcal`, `p` = Protein, `kh` = Kohlenhydrate, `f` = Fett)
- `data/gerichte.json`: die Gerichte. Die Nährwerte berechnet die App selbst aus den Zutaten.

Beispiel für ein Gericht:

```json
{
  "id": "mein-gericht",
  "name": "Mein Gericht",
  "prep": 1,
  "buero": true, "ohneReste": true, "veggie": false, "suess": false, "mikrowelle": false, "theke": false,
  "items": [
    { "z": "skyr", "g": 450, "m": "1 großer Becher" },
    { "z": "banane", "g": 120, "m": "1 Stück" }
  ],
  "schritte": ["Banane reinschneiden."],
  "rest": "optional: was übrig bleibt",
  "hinweis": "optional: Warnhinweis"
}
```

`prep`: 0 = nur auspacken, 1 = kurz belegen, 2 = zubereiten. `buero: false` bedeutet, dass das Gericht im Büro riecht.

Nach einer Änderung an den Dateien in `sw.js` den Wert von `CACHE` hochzählen (z. B. `protein-mittag-v2`), damit Handys die neue Version sicher laden.

## Hinweis

Alle Werte sind Richtwerte aus typischen Nährwertangaben und schwanken je nach Marke.
