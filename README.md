# radlvorrangnetz-export

Erzeugt jede Woche automatisch die München-Karten des MunichWays
RadlVorrang-Netzes und Dateien mit nützlichen Orten (POIs) für die MunichWays App.
Teil der [MunichWays-Übersicht](https://github.com/MunichWays).

*English: weekly GitHub Actions pipeline that turns the MunichWays V20 GeoJSON
into thematic map layers and exports drinking water, toilets and bike repair
stations from OpenStreetMap.*

## Worum geht es

Grundlage ist die Datei `IST_RadlVorrangNetz_MunichWays_V20.geojson`, die das
Repository [masterliste](https://github.com/MunichWays/masterliste) jeden Sonntag
auf dem Webspace `https://www.munichways.de/App/` veröffentlicht. Daraus
entstehen thematische Karten-Ebenen, die auf der Website unter
[Unsere Karten](https://www.munichways.de/unsere-karten/) verwendet werden.
Seit 2026 läuft das ohne die frühere Carto-/PostgreSQL-Datenbank.

| Skript | Ergebnis in `data/` |
|---|---|
| `build_all_radlvorrangnetz_ist.py` | `ALL_RadlVorrangNetz_Ist.geojson`: alle bewerteten Strecken |
| `build_nur_radlvorrangnetz_ist.py` | `NUR_RadlVorrangNetz_Ist.geojson`: nur RadlVorrang-Routen |
| `build_status_umsetzung.py` | `Status_Umsetzung_Radentscheid.geojson` |
| `build_ziel_radlvorrangnetz.py` | `ZIEL_RadlVorrangNetz.geojson`: Zielnetz |
| `build_kat_markierungen.py` | `Kategorie_Markierungen.geojson` |
| `build_kat_fussverkehr_getrennt.py` | `Kategorie_Fussverkehr_Getrennt.geojson` |

Der POI-Export liest OpenStreetMap über die Overpass-API für Oberbayern:
Trinkwasserstellen (nur `drinking_water=yes`), öffentliche Toiletten und
Fahrrad-Reparaturstationen. Die App lädt sie von `App/poi/`.

## Lokal starten

Voraussetzungen: Python 3.11 oder neuer.

```sh
python -m venv .venv
. .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

mkdir -p data
curl -L -o data/IST_RadlVorrangNetz_MunichWays_V20.geojson \
  https://www.munichways.de/App/IST_RadlVorrangNetz_MunichWays_V20.geojson

python scripts/build_all_radlvorrangnetz_ist.py   # oder ein anderes Skript aus der Tabelle
python scripts/build_osm_drinking_water.py        # POIs, braucht Internet (Overpass)
python -m unittest discover -s tests              # Tests
```

Für lokale Läufe sind keine Zugangsdaten nötig. Hochladen kann nur der Workflow.

## Wo läuft es

| Workflow | Zeitplan | Ziel |
|---|---|---|
| `export.yml` (Build RadlVorrangNetz App GeoJSON) | sonntags 19:00 UTC und manuell | Webspace `App/`, datierte Kopien in `App/save/` |
| `osmexport.yml` (Export OSM POIs) | montags 03:30 UTC und manuell | Webspace `App/poi/`, Kopien in `App/save/` |

Der Upload läuft per FTP mit TLS auf das Webhosting von munichways.de. Die
Zugangsdaten (`FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`) liegen als
Variablen und Secrets in den GitHub-Einstellungen der Organisation.

## Weiterführend

- Wiki: [GeoJSON-Datei erstellen](https://github.com/MunichWays/masterliste/wiki/GeoJSON-Datei-erstellen#v07-geojson-app-datei-erstellen)
- `scripts/old_radlvorrangnetz_app_v07.py`: früheres V07-Format der App-Datei
