# The Netherlands Biodiversity API

Naturalis 
Naturalis Specimen Collection
Digitasation on a Large Scale
- 33 million

publishing Natural History Collection Data
2 main types of data services.

1. Netherlands biodiversity API (NBA)
2. Persistent .....

integration with international initiatives.
- gbif (dwca)
- idigbio
- europeana collections


NBA overview:

NDS.
1. NoSQL database
2. 4 types of data in NDS (Naturalis Document Store)

NBA - built in java 
1. near real-time search on NDS with elastisearch engine
2. total 98 endpoints
3. includes java client (direct HTTP access) and a very helpful scratchpad
4. underlying engine for Bioportal (Web entrance to Naturalis Collection)

indexed 200 fields ....

naturalis MediaLib (Photos, Videos, Drawings. 3-D Scans)
using ABCD ....

## Taxon Data Type

Species checklist , hosted at Naturalis:
1. Dutch species register ...

## geoarea data type

polygons encoded in GeoJSON-format

## HTTP  Services Summary

Mönster:
base url + Data type {specimen, taxon, multimedia, geo, metadata } + dwca +  service name {query, find, count, getDistinctValues/} + query parameters

example: http://api.biodiversitydata.nl/v2/specimen/query/?sex=female
sen lägger på flera filter efter female med '&'-tecknet ...

'we built a testtool to test queries ...'

visar ett exempel i 'curl'

NBA scratchpad:
api.biodiversitydata.nl/scratchpad

Finns -> java-client : naturalis.github.io/naturalis_data_api/javadoc/v2/all
Kommer -> planned R-client (2018)

docs.biodiversitydata.nl
code is on github, not easily portable ....
ser ut som swagger ...

### Future directives (2018)
**more types of data**
1. host occurence data from waarneming.nl and offer access through NBA
2. host birds sounds from xeno-canto.org and offer access through NBA
3. make storage units available
4. molecular sequence data

better data
1. enrich data with geographical coordinates (to date ~5% referenced)
2. linked open data

more clients
1. implement and publich R client

deep learning ?

? fråga, when it comes to the API endpoints ... following any specification, additions ... , like the jsonapi.org?
1.0 is current -> http://jsonapi.org/format/ 
1.1 is upcoming - http://jsonapi.org/format/upcoming/


cetaf is all about agreeing on strategies ....
anton pratar om web-api:s , swagger is brilliant ... 