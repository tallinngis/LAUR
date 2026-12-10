# Tallinn GIS - LAUR Koolide Kaugused API Dokumentatsioon

## Ülevaade
See repositoorium sisaldab LAUR-i koolide kauguste teenuse tehnilist dokumentatsiooni ja päringunäiteid. Andmetele pääseb ligi ArcGIS REST API kaudu. Teenus võimaldab X- ja Y-koordinaatide põhjal leida asukohale vastava aadressi ning tagastada selle aadressi jaoks eelnevalt arvutatud lähimate koolide andmed.

**Teenuse aadressid:**
```
Teenus: https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer
Andmete päring: https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer/0/query?
```

## Interaktiivne dokumentatsioon
Ava interaktiivne Swagger UI liides:
```
https://tallinngis.github.io/LAUR/swagger_ui.html
```

## Autentimine
Teenus vajab ArcGIS tokenit alates ...12.2026?
- Authorization: Bearer {API_KEY}?

## Otspunktid

### Teenuse tase
- `GET /` – Teenuse metaandmed  
  *Näide:* `/FeatureServer?f=json`

- `GET /layers` – Kuva kõik teenuse kihid  
  *Näide:* `/FeatureServer/layers?f=json`

### Kihi tase
- `GET /{layerId}` – Layer details  
  *Näide:* `/FeatureServer/{layerId}?f=json`

- `GET /{layerId}/query` – Päri objekte (toetab GET- ja POST-päringuid)  
  *Näide:* `/FeatureServer/{layerId}/query`

### Levinumad ArcGIS-i päringuparameetrid
- **`where`** – SQL-avaldis kirjete filtreerimiseks  
  *Näide:* `where=1=1` või `where=oppekeel='eestikeelne'`

- **`outFields`** – komadega eraldatud väljade loend, mida tagastada  
  *Näide:* `outFields=*` või `outFields=nimi,ehisid`

- **`geometry`** – ruumilise filtri geomeetria (point, envelope, polygon)  
  *Näide:* `geometry=6590137.73,541389.7`

- **`geometryType`** – sisendgeomeetria tüüp  
  *Näide:* `geometryType=esriGeometryPoint`

- **`inSR`** – sisendgeomeetria koordinaatsüsteem 
  *Näide:* `inSR=3301`

- **`outSR`** – väljundgeomeetria koordinaatsüsteem 
  *Näide:* `outSR=3301`

- **`spatialRel`** – ruumiline seos filtreerimiseks  
  *Näide:* `spatialRel=esriSpatialRelIntersects`

- **`distance`** – puhvri kaugus punktipäringute jaoks  
  *Näide:* `distance=10`

- **`units`** – puhvri kauguse mõõtühik
  *Näide:* `units=esriSRUnit_Meter`

- **`orderByFields`** – tulemuste sorteerimine ühe või mitme välja järgi  
  *Näide:* `orderByFields=rank ASC`

- **`returnGeometry`** – kas kaasata vastusesse geomeetria  
  *Näide:* `returnGeometry=true`

- **`resultRecordCount`** – maksimaalne tagastatavate kirjete arv 
  *Näide:* `resultRecordCount=10`

- **`resultOffset`** – nihe lehekülgede kaupa kuvamiseks  
  *Näide:* `resultOffset=0`

- **`returnDistinctValues`** – tagasta ainult unikaalsed väärtused 
  *Näide:* `returnDistinctValues=true`

- **`groupByFieldsForStatistics`** – väljad, mille järgi statistikat grupeerida 
  *Näide:* `groupByFieldsForStatistics=oppekeel`

- **`outStatistics`** – statistilisi tehteid määrav JSON 
  *Näide:*  
  ```json
  outStatistics=[{"statisticType":"avg","onStatisticField":"Distance","outStatisticFieldName":"avg_distance"}]
  ``
- **`f`** – väljundvorming   
  *Näide:* `f=json`

- **`token`** – ArcGIS-i autentimistunnus (kui nõutud)
  *Näide:* `token=YOUR_TOKEN`


## Päringu vormid

- **Protocol:** HTTPS  
- **Vastuse vorming:** JSON (ArcGIS REST API vastused on üldjuhul JSON-vormingus; toe olemasolul saab kasutada ka GeoJSON-i)  
- **Kodeering:** UTF-8  
- **Meetodid:** GET ja POST (eerukamate päringute või suuremate andmemahtude korral on soovitatav POST)  
- **Supported POST Content-Types:**  
  - `application/x-www-form-urlencoded` (soovitatav päringute tegemiseks)  
  - `multipart/form-data` (kasutatakse failide üleslaadimist hõlmavate toimingute puhul, nt manused)
  - 

## Kasutusloogika
1. Rakendus annab ette X,Y koordinaadid.
2. Otsitakse lähedusest aadressipunkt.
4. Päritakse kõik selle aadresspunktiga seotud koolid.
5. Koolid tagastatakse kauguse järjekorras.

## Quick Start Examples

### Näited
```http
GET https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer/0/query
  ?where=1=1 #kõik objektid
  &outFields=* #kõik väljad
  &f=json
  &resultRecordCount=10
```

### Näide: Ruumiline päring puhvriga

See näide tagastab kõik objektid 10 meetri raadiuses antud punktist.

**Parameetrid:**
- `geometry=<X>,<Y>` – sisendpunkti koordinaadid
- `geometryType=esriGeometryPoint` – geomeetria tüüp
- `inSR=3301` – sisendgeomeetria koordinaatsüsteem
- `distance=<tolerance>` – puhvri raadius (nt 10 meetrit)
- `units=esriSRUnit_Meter` – puhvri mõõtühik
- `returnGeometry=false` –  ära tagasta vastuses geomeetriat
- `outFields=*` – tagasta kõik väljad
- `f=json` – väljundvorming

**Päringu näide:**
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


### POST-päringu näide (application/x-www-form-urlencoded)
```bash
curl -X POST   'https://gis.tallinn.ee/arcgis/rest/services/Hosted/laur_koolide_kaugused/FeatureServer/0/query'   -H 'Content-Type: application/x-www-form-urlencoded'   --data-urlencode 'where=1=1'   --data-urlencode 'outFields=*'   --data-urlencode 'returnGeometry=true'   --data-urlencode 'f=json'   --data-urlencode 'resultRecordCount=10'   --data-urlencode 'token=YOUR_TOKEN'
```

### POST-päringu näide (application/json)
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
