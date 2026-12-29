# Rotterdam Oil Tanker Tracker (Geospatial Intelligence)

Reaaliaikainen Geospatial Intelligence (GIS) -seurantatyökalu Rotterdamin sataman öljytankkereille. Ohjelma hyödyntää maantieteellisesti rajattua WebSocket-datavirtaa, analysoi laivojen datan, arvioi lastin koon syväyksen perusteella ja ylläpitää historiallista tietokantaa trendien seurantaa varten.

## Ohjelmistoarkkitehtuuri

Projekti on rakennettu modulaariseksi (Separation of Concerns). Ydinajatuksena on tehokas paikkatietopohjainen suodatus: lataamme vain sen datan, mitä tarvitsemme.

```mermaid
graph TD
    A[Aisstream.io WebSocket API] -->|Koordinaattiraja: Bounding Box Filter| B(api.py - Paikkatietohaku)
    B -->|Jäsennelty Pandas DataFrame| C{app.py - Streamlit Pääohjelma}
    
    C -->|Tallenna tunneittain tilannekuva| D[(database.py - SQLite)]
    D -->|Hae historialliset keskiarvot ja aikasarjat| C
    
    C --> E[Folium GIS-Kartta]
    C --> F[KPI Mittaristot]
    C --> G[Trendikaaviot]
```

## Teknologiavalinnat

* **Bounding box, WebSockets ja `asyncio`:** Koko globaalin live-laivaliikenteen lataaminen olisi hidasta ja kuormittavaa. Aisstream.io-rajapintaan voidaan lähettää bounding box -koordinaatit, jolloin data suodatetaan jo palvelimen päässä. `asyncio` ylläpitää reaaliaikaista WebSocket-yhteyttä tehokkaasti.
* **Geospatial-visualisointi (`Folium` ja `streamlit-folium`):** Pelkät leveys- ja pituuspiirit eivät ole sellaisenaan havainnollisia. Folium hyödyntää Leaflet.js-kirjastoa dynaamisten GIS-karttojen luomiseen Pythonilla, jolloin alusten sijainnit ja syväyksen perusteella arvioitu öljylasti näkyvät suoraan karttamerkeissä.
* **Datan laskenta ja prosessointi (`Pandas`):** JSON-paikkatietovirran käsittely pelkillä Python-silmukoilla on hidasta. Pandas DataFrame mahdollistaa vektoroidut laskutoimitukset, joilla sijaintidata, laivojen staattiset tiedot sekä syväyksen ja kapasiteetin pohjalta tehtävä lastiarvio yhdistetään selkeästi.
* **Historiatallennus (`sqlite3`):** Pelkkä karttanäkymä ei säilytä aiempaa tilaa. Pythonin sisäänrakennettu `sqlite3` tarjoaa kevyen paikallisen analytiikkatietokannan ilman erillistä tietokantapalvelinta, jolloin sataman tilannekuvat tallentuvat ja nykyistä tilannetta voidaan verrata historialliseen keskiarvoon.
