# Open-NWI API

An open-source API to access [EPA's National Walkability Index](https://www.epa.gov/smartgrowth/smart-location-mapping#nwi) for any address recognized by US Census Geocoding, or for any US/PR zip code. Responses are available as JSON, form-encoded, or XML.

## Run it yourself

The repo ships a multi-stage Dockerfile that builds the API and compiles the SQLite database from the bundled CSV datasets (`src/NWI.csv`, derived from EPA's Smart Location Database v3, and `src/Zip_To_CBSA.csv`) at **image-build time**. Note the build context is `src/`:

```
docker build -t opennwi src/
docker run -d -p 8090:8090 opennwi
```

Then hit:

```
http://localhost:8090/scores/?zipcode=20050
```

Notes:

- The database is baked into the image from the bundled CSVs; no runtime data setup is needed.
- Caches are in-memory only (they rebuild on restart from the embedded DB).
- Auth is open by default: with no RapidAPI proxy secret configured, all requests are allowed (self-host mode).

A live instance runs on the maintainer's private tailnet; self-host for public access.

## Usage
### Input
```
/scores/?address=1600 Pennsylvania Avenue NW, Washington, DC
/scores/?address=1600 Pennsylvania Avenue NW, Washington, DC&format=xml
/scores/?zipcode=55111&limit=3&format=json
/scores/?zipcode=20050&limit=3&format=json&offset=130
```

### Output *out.json*
Where **nwi** is the total score of walkability for the given area. Scores range from 0-20.
```js
// address with zipcode
{
  rankID:61619
  geoid:110010062021
  cbsaName:"Washington-Arlington-Alexandria, DC-VA-MD-WV"
  nwi:18
  transitScore:20
  bikeScore:9
  searchedAddress:"1600 Pennsylvania Avenue NW, Washington, DC 20500"
  format:"json"
}

// address without zipcode (format=xml)
<result>
  <rankID>61619</rankID>
  <geoid>110010062021</geoid>
  <cbsaName>Washington-Arlington-Alexandria, DC-VA-MD-WV</cbsaName>
  <nwi>18</nwi>
  <transitScore>20</transitScore>
  <bikeScore>9</bikeScore>
  <searchedAddress>1600 Pennsylvania Avenue NW, Washington, DC</searchedAddress>
  <format>xml</format>
</result>

// list of score results (limit=3, format=xml)
<results>
  <result>
    <rankID>115880</rankID>
    <geoid>271630710031</geoid>
    <cbsaName>Minneapolis-St. Paul-Bloomington, MN-WI</cbsaName>
    <nwi>8.5</nwi>
    <transitScore>19</transitScore>
    <bikeScore>17</bikeScore>
    <format>xml</format>
  </result>
  <result>
    <rankID>115881</rankID>
    <geoid>271630710032</geoid>
    <cbsaName>Minneapolis-St. Paul-Bloomington, MN-WI</cbsaName>
    <nwi>8.333333333</nwi>
    <transitScore>19</transitScore>
    <bikeScore>17</bikeScore>
    <format>xml</format>
  </result>
  <result>
    <rankID>115882</rankID>
    <geoid>271630710033</geoid>
    <cbsaName>Minneapolis-St. Paul-Bloomington, MN-WI</cbsaName>
    <nwi>6.833333333</nwi>
    <transitScore>19</transitScore>
    <bikeScore>17</bikeScore>
    <format>xml</format>
  </result>
</results>

// list of scores (limit=3, offset=130, format=json)
[
  {
    rankID:15244
    geoid:511076118032
    cbsaName:"Washington-Arlington-Alexandria, DC-VA-MD-WV"
    nwi:11.33333333
    transitScore:20
    bikeScore:9
    format:"json"
  }
  {
    rankID:15258
    geoid:511790102053
    cbsaName:"Washington-Arlington-Alexandria, DC-VA-MD-WV"
    nwi:7.5
    transitScore:20
    bikeScore:9
    format:"json"
  }
  {
    rankID:15259
    geoid:511790102132
    cbsaName:"Washington-Arlington-Alexandria, DC-VA-MD-WV"
    nwi:5.166666667
    transitScore:20
    bikeScore:9
    format:"json"
  }
]
```

## Known issues
- `transitScore` and `bikeScore` fields are present in responses but currently always 0: the regional datasets needed to compute them are not bundled in the image. Only the walkability `nwi` score is supported.
- On address queries, if the Census geocoder is slow or unreachable, the request may return a 404 after a 30-second timeout.