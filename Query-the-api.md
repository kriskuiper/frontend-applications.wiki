I like to work 'logic first'. That means that I get the data out of the db first, then build JavaScript logic and render HTML and then I build out the design with CSS.

## Definitions for getting data out of the database
To implement this workflow I first had to get the data out of the database. I decided on six different queries, based on the choices the user can make. Therefore I defined textual definitions:
1. Get all 'kleding';
2. Get all objects related to 'Religie en ritueel' in African culture
3. Get all 'wapens'
4. Get all 'sieraden'
5. Get all 
6. Get all objects related to 'ontspanning, sport en spel' from 'Azië'

## Queries to the database
### Get all objects related to 'Kleding'
```sql
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?result ?title ?description ?img WHERE {
  ?result edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2705> .
  ?result dc:title ?title .
  OPTIONAL { ?result dc:description ?description } .
  ?result edm:isShownBy ?img .
} LIMIT 24 OFFSET 0
```

### Get all objects related to 'Religie en ritueel' in African culture
```sql
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?result ?title ?subject ?subjectLabel ?description ?img WHERE {
  VALUES ?subjectLabel { "Afrikaans" "Iraans" }
  ?result edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2652> .
  ?result dc:subject ?subject .
  ?result dc:title ?title .
  OPTIONAL { ?result dc:description ?description } .
  ?result edm:isShownBy ?img .
  ?subject skos:prefLabel ?subjectLabel .
} LIMIT 24 OFFSET 0
```
NOTE: in the end I decided to also include 'Iraans' because 'Afrikaans' would only give me 55 results.

### Get objects related to 'weapons'
```sql
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?result ?title ?description ?img WHERE {
  ?result edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2091> .
  ?result dc:title ?title .
  OPTIONAL { ?result dc:description ?description } .
  ?result edm:isShownBy ?img .
  FILTER langMatches(lang(?title), "ned")
} LIMIT 24 OFFSET 0
```

### Get all 'sieraden' from the 20th century
```sql
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?result ?title ?description ?img ?time WHERE {
  ?result edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2713> .
  ?result dc:title ?title .
  OPTIONAL { ?result dc:description ?description } .
  ?result edm:isShownBy ?img .
  ?result dct:created ?time .
  FILTER(xsd:integer(?time) >= 1900 && xsd:integer(?time) <= 2000)
  FILTER langMatches(lang(?title), "ned")
} LIMIT 24 OFFSET 0
```