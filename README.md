# Tallinn GIS - LAUR Koolide Kaugused API Dokumentatsioon

## Ülevaade
See repositoorium sisaldab LAUR-i koolide kauguste teenuse tehnilist dokumentatsiooni ja päringunäiteid. Andmetele pääseb ligi ArcGIS REST API kaudu. Teenus võimaldab X- ja Y-koordinaatide põhjal leida asukohale vastava aadressi ning tagastada selle aadressi jaoks eelnevalt arvutatud lähimate koolide andmed.

**Base URL:**
```
Teenus: https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer
Andmete päring: https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer/0/query?
```

## Kasutamine
Ava interaktiivne Swagger UI liides:
```
https://tallinngis.github.io/LAUR/swagger_ui.html
```

## Autentimine
Teenus vajab ArcGIS tokenit.
- Authorization: Bearer {API_KEY}?

## Otspunktid

### Teenuse tasand
- `GET /` – Service metadata  
  *Example:* `/FeatureServer?f=json`

- `GET /layers` – List all layers in the service  
  *Example:* `/FeatureServer/layers?f=json`

### Kihi tasand
- `GET /{layerId}` – Layer details  
  *Example:* `/FeatureServer/{layerId}?f=json`

- `GET /{layerId}/query` – Query features (supports GET and POST)  
  *Example:* `/FeatureServer/{layerId}/query`

### Parameetrite kirjeldused (levinumad ArcGIS-i päringuparameetrid)
- **`where`** – SQL expression to filter features  
  *Example:* `where=1=1` or `where=oppekeel='eestikeelne'`

- **`outFields`** – Comma-separated list of fields to return  
  *Example:* `outFields=*` or `outFields=nimi,ehisid`

- **`geometry`** – Spatial filter geometry (point, envelope, polygon)  
  *Example:* `geometry=6590137.73,541389.7`

- **`geometryType`** – Type of geometry provided  
  *Example:* `geometryType=esriGeometryPoint`

- **`inSR`** – Spatial reference of input geometry  
  *Example:* `inSR=3301`

- **`outSR`** – Spatial reference for output geometry  
  *Example:* `outSR=3301`

- **`spatialRel`** – Spatial relationship for filtering  
  *Example:* `spatialRel=esriSpatialRelIntersects`

- **`distance`** – Buffer distance for point queries  
  *Example:* `distance=10`

- **`units`** – Units for buffer distance  
  *Example:* `units=esriSRUnit_Meter`

- **`orderByFields`** – Sort results by one or more fields  
  *Example:* `orderByFields=rank ASC`

- **`returnGeometry`** – Whether to include geometry in the response  
  *Example:* `returnGeometry=true`

- **`resultRecordCount`** – Maximum number of records to return  
  *Example:* `resultRecordCount=10`

- **`resultOffset`** – Offset for pagination  
  *Example:* `resultOffset=0`

- **`returnDistinctValues`** – Return distinct values only  
  *Example:* `returnDistinctValues=true`

- **`groupByFieldsForStatistics`** – Fields to group by for statistics  
  *Example:* `groupByFieldsForStatistics=oppekeel`

- **`outStatistics`** – JSON defining statistical operations  
  *Example:*  
  ```json
  outStatistics=[{"statisticType":"avg","onStatisticField":"Distance","outStatisticFieldName":"avg_distance"}]
  ``
- **`f`** – Output format  
  *Example:* `f=json`

- **`token`** – ArcGIS authentication token (if required)  
  *Example:* `token=YOUR_TOKEN`


## Päringu vormid

- **Protocol:** HTTPS  
- **Response format:** JSON (ArcGIS REST API responses are typically JSON; GeoJSON may be used if supported)  
- **Encoding:** UTF-8  
- **Methods:** GET and POST (POST recommended for complex queries or large payloads)  
- **Supported POST Content-Types:**  
  - `application/x-www-form-urlencoded` (recommended for query operations)  
  - `multipart/form-data` (used for operations involving file uploads, e.g., attachments) 

## Quick Start Examples

### GET Example
```http
GET https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer/0/query
  ?where=1=1 #all objects
  &outFields=* #all fields
  &f=json
  &resultRecordCount=10
```

### Example: Spatial Query with Buffer

This example returns all features within a 10-meter radius of a given point.

**Parameters:**
- `geometry=<X>,<Y>` – Input point coordinates
- `geometryType=esriGeometryPoint` – Geometry type
- `inSR=3301` – Spatial reference of input geometry
- `distance=<tolerance>` – Buffer distance (e.g., 10 meters)
- `units=esriSRUnit_Meter` – Units for buffer
- `returnGeometry=false` – Do not return geometry in response
- `outFields=*` – Return all fields
- `f=json` – Output format

**Example Request:**
```http
GET https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer/0/query
  ?geometry=6579566.77,535528.24
  &geometryType=esriGeometryPoint
  &inSR=3301
  &distance=10
  &units=esriSRUnit_Meter
  &outFields=*
  &returnGeometry=false
  &f=json

```
### Lähima aadressipunkti leidmine

ArcGIS FeatureServer ei arvuta automaatselt kaugust sisendpunkti ja leitud objektide vahel ning ruumipäringu tulemusi ei saa sorteerida geomeetrilise kauguse järgi.

Kui puhvri sisse võib jääda mitu aadressipunkti ja on vaja leida neist geograafiliselt lähim, tuleb see loogika realiseerida kliendirakenduses:
1. Päri kõik puhvri sisse jäävad aadressipunktid.
2. Tagasta objektide geomeetria (returnGeometry=true).
3. Arvuta sisendpunkti ja iga tagastatud objekti vaheline kaugus.
4. Vali väikseima kaugusega objekt.

Näide:

GET .../query
 ?geometry=<X>,<Y>
 &geometryType=esriGeometryPoint
 &inSR=3301
 &distance=10
 &units=esriSRUnit_Meter
 &outFields=adrid
 &returnGeometry=true
 &f=json
Märkus: resultRecordCount=1 piirab tagastatavate objektide arvu ühega, kuid ei taga, et tegemist on geograafiliselt lähima aadressipunktiga. Kui rakenduse loogika nõuab lähima aadressi leidmist, tuleb kaugused arvutada kliendipoolel.

Lisainfo: https://developers.arcgis.com/rest/services-reference/enterprise/query-feature-service-layer/


### POST Example (application/x-www-form-urlencoded)
```bash
curl -X POST   'https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer/0/query'   -H 'Content-Type: application/x-www-form-urlencoded'   --data-urlencode 'where=1=1'   --data-urlencode 'outFields=*'   --data-urlencode 'returnGeometry=true'   --data-urlencode 'f=json'   --data-urlencode 'resultRecordCount=10'   --data-urlencode 'token=YOUR_TOKEN'
```

### POST Example (application/json)
```bash
curl -X POST   'https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer/0/query'   -H 'Content-Type: application/json'   -d '{
    "where": "1=1",
    "outFields": "*",
    "returnGeometry": true,
    "resultRecordCount": 10,
    "f": "json",
    "token": "YOUR_TOKEN"
  }'
```

## Veatöötlus ja veakoodid

ArcGIS REST API tagastab ka autentimis- ja päringuvigade korral **HTTP staatuskoodi `200 OK`**. Tegelik veateade edastatakse JSON-vastuses `error` objekti sees, mistõttu tuleb pärast iga päringut kontrollida `error` võtme olemasolu (mitte tugineda ainult HTTP staatuskoodile).

### Näide veavastusest
```json
{
  "error": {
    "code": 499,
    "message": "Token Required",
    "details": []
  }
}
```

### Peamised veakoodid

| Veakood (`error.code`) | Teade (`message`) | Põhjus | Soovitatav tegevus |
| :--- | :--- | :--- | :--- |
| **`499`** | `Token Required` | Päringuga ei saadetud API võtit kaasa (puudub `X-Esri-Authorization` päis või `token` parameeter). | Kontrollida, et API võti lisatakse igale päringule. |
| **`498`** | `Invalid Token` | API võti on vigane, aegunud, tühistatud või sellel puudub ligipääs antud teenusele. | Kontrollida API võtme kehtivust, teenuse õigusi ja `Referer` piiranguid. |
| **`403`** | `User does not have permissions...` | Võti on kehtiv, kuid sellega seotud kontol/rakendusel puuduvad õigused operatsiooni teostamiseks. | Võtta ühendust teenuse halduriga õiguste kontrollimiseks. |
| **`400`** | `Unable to complete operation` / `Invalid query` | Süntaksiviga päringu parameetrites (nt vigane SQL `where`-tingimus, valed koordinaadid või olematu väljanimi). | Logida päringu parameetrid ja `error.details` massiiv vea parandamiseks. |
| **`500`** | `Error performing query operation` | Sisemine serveri või andmebaasi tõrge (nt ajutine ülekoormus või teenuse katkestus). | Rakendada viivitusega korduspäringut (*retry*) ja kuvada kasutajale üldine veateade. |

### Tühi tulemus vs tehniline viga
* Kui päring on tehniliselt korrektne, kuid vastavaid kirjeid ei leidu (nt küsitud koordinaadil puuduvad andmed või uue õppeaasta arvutused pole veel avalikustatud), **ei tagasta teenus `error` objekti**, vaid eduka vastuse tühja nimekirjaga (`"features": []`).
* Kogu õppeaasta andmete olemasolu saab kontrollida parameetriga `returnCountOnly=true` (nt `where=oppeaasta=2027&returnCountOnly=true&f=json`).
