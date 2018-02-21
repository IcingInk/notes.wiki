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

example: http://api.biodiversitydata.nl/v2/specimen/


