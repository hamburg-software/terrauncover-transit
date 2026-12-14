# TerraUncover – ÖPNV-Liniennetze (Schiene)

Offline-Liniennetze für die App TerraUncover: Straßenbahn, U-Bahn, S-Bahn und Regionalbahn
(ohne Bus), abgeleitet aus OpenStreetMap.

**Status:** Aufbau. Noch keine Daten veröffentlicht.

## Lizenz und Quelle

- Daten: **Open Database License (ODbL) 1.0**, siehe `LICENSE-DATA`.
- Quelle: © OpenStreetMap contributors, https://www.openstreetmap.org/copyright
- Geofabrik-Extrakte (https://download.geofabrik.de/), ODbL 1.0.
- Skripte: MIT, siehe `LICENSE`.

Veränderungen: Gleisverläufe werden aus OSM-Wegen gebaut, vereinfacht und in ein
kompaktes JSON-Format umgewandelt. Jede Datei enthält das Quelldatum (`sourceDate`).

## Aufbau (geplant)

```
transit/index.json     Katalog aller Regionen
transit/<region>.json  eine Datei je Bundesland
```

Auslieferung über jsDelivr, analog zu `terrauncover-data`.
