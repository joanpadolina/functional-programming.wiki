# Introductie

Mijn concept wil ik alle verzamelde objecten naar voren halen en dit weergeven in een Sunburst Sequence. Daarvoor heb ik een query nodig om objecten per continent te hebben.

## Ivo's feedback

Ik heb tijdens de aanwezigheid van Ivo een querie samen gesteld die past bij mijn concept. We liepen wel tegen bepaalde punten aan met mijn concept door het ophalen van het meest verzamelde objecten van het NWVC. Het wordt een zoektocht om alle objecten binnen te halen en hebben ik mijn concept compacter gemaakt om één onderwerp te kiezen namelijk: Kleding. Hoeveel van de verzamelde kledij komt nou waar vandaan. 

## De querie
```javascript
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?typeLabel ?placeName (COUNT(?cho) AS ?choCount) WHERE {
  # plaatsen in Afrika
  <https://hdl.handle.net/20.500.11840/termmaster3> skos:narrower* ?place .
  ?place skos:prefLabel ?placeName .

  # subtypes onder beedlmateriaal
  <https://hdl.handle.net/20.500.11840/termmaster5929> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .

  ?cho edm:object ?type .
  ?cho dct:spatial ?place .

} GROUP BY ?typeLabel ?placeName
ORDER BY DESC(?choCount)
```

Hier wordt alleen nog de termmaster van heel afrika opgehaald deze moet nog vervangen worden naar termmaster continent en kleding.
In feite hoef ik alleen de continent op te halen en dan wordt de rest opgehaald met dit stukje code.