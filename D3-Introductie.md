# Wat is D3

## Data Driven Documents

D3 is een bibliotheek aan data visualisatie. De naam zegt het al en kan dus het DOM manipuleren. Je kan daardoor interactie beter verwerken als het draait om data. D3 maakt gebruikt van SVG (scalable vector graphics) hierdoor zijn de vormen die je maakt oneindig in kwaliteit.
Dit werkt voor snel en voorkomt hinders in het laden of slechte internet verbinding. Daarnaast zet jij eigenlijk de dynamische  gedrag van de visualisatie. 

## Selecties

De DOM manipuleren zorgt ervoor dat je niet oneindige svg in je html file hebt. Enige wat je nodig gaat hebben is een <svg></svg> en javascript doet de rest. Omdat het al gemaakt is moet je wel je eigen data in kunnen zetten. Daarom is vanilla.js een vereiste om het te implemenntern. 

Vereiste code in D3 is de `selectAll`. Hier ga je alles manipuleren met de `.attr .select . return` enz. Dat ziet er als volg uit:

```javascript
d3.selectAll("p").style("color", "blue");
```
Goed om te onthouden is dat D3 eigenlijk een selectie is van een simpele array aan nodes (html objecten)

## Dynamische eigendommen

De data die binnenkomt kan door functies worden aangestuurd. Dit is al eerder aanbod gekomen bij het maken van Functional Programming. Maar in D3 pas je de kennis van je JS toe. Simple voorbeeld uit D3.js.org;

```javascript
d3.selectAll("p").style("color", function() {
  return "hsl(" + Math.random() * 360 + ",100%,50%)";
});

// of

d3.selectAll("p").style("color", function(d, i) {
  return i % 2 ? "#fff" : "#eee";
});

```

Data is gespecificeerd als een array met waardes, elk waarde wordt dan doorgevoerd als de eerste argument (dataElement) naar een selectie van functies. En hierdoor wordt het in de DOM geplaatst als eerste element (node).
Als de data eenmaal is verbonden in het html dom kan je dit makkelijk aanpassen in de dom/js zonder het opnieuw te verbinden. 

## Enter en exit

Data kan dus worden gemanipuleerd waar onder selecteren en verwijderen. Je koppelt een element met een data array in een selectie. Als er meer elementen in de DOM zijn dan dat er data is, worden deze extra data elementen bij gevoegd met `.enter().append()`

```javascript
d3.select("body")
  .selectAll("p")
  .data([4, 8, 15, 16, 23, 42])
  .enter().append("p")
    .text(function(d) { return "I’m number " + d + "!"; });
```


## CheatSheet 

Wat eerder is vermeld is dat je met het manipuleren van de DOM  methodes toepas. Hier volgt een lijst;

* Attributen / `.attr`
* Select / `.select`
* `.data`
* `.enter().append('//welke in de DOM')
* elk d3 code eindigt met ; `.exit().remove()` zo haal je niet gebruikte data's weg.

> ## Update >> Enter >> Exit

Je verdeelt D3 in feite in drie methodes, update - enter en exit. Dit zorgt voor een specifieke en preciezere operaties van de elementen.

```javascript
// Update…
var p = d3.select("body")
  .selectAll("p")
  .data([4, 8, 15, 16, 23, 42])
    .text(function(d) { return d; });

// Enter…
p.enter().append("p")
    .text(function(d) { return d; });

// Exit…
p.exit().remove();
```
De reden hiervoor is omdat je dan meer controle hebt over de transities van de animatie en de prestaties van de DOM. 

> D3 lets you transform documents based on data; this includes both creating and destroying elements. D3 allows you to change an existing document in response to user interaction, animation over time, or even asynchronous notification from a third-party. A hybrid approach is even possible, where the document is initially rendered on the server, and updated on the client via D3. - D3js.org

## Transformatie en niet Representatie

Waar D3 vooral om gaat is de hoe de data in een visualisatie kan worden omgezet. Het is niet de nieuwste en mooiste oplossing aller tijden. Je maakt transformeert ruwe data in een presentatie niks meer of niks minder. Je bent vrij om het te stijlen en externe stijlsheet te gebruiken. Het handige aan D3 is de bruikbaarheid en het niet nodig hebben van bepaalde toolkits. 

## Transities 

D3 transformeert en animeert. Je kan het je eigen maken door de set van D3 te gebruiken zoals: `“elastic”, “cubic-in-out” and “linear”`.
Je kan dus op verschillende manier de DOM manipuleren. Een voorbeeld van het verander van de achtergrond kleur: 

```javascript
d3.select("body").transition()
    .style("background-color", "black");

//Or, to resize circles in a symbol map with a staggered delay:

d3.selectAll("circle").transition()
    .duration(750)
    .delay(function(d, i) { return i * 10; })
    .attr("r", function(d) { return Math.sqrt(d * scale); });
```

## Kortom:
Een library die je gemakkelijk en snel gebruiken. Het enige struikelblok is natuurlijk de javascript en hoe snel je alles kan manipuleren. Ook hier heeft D3 zijn eigen code die je makkelijk kan gebruiken. Het is waarschijnlijk alleen uitvinden waar alles zit en wanneer je bepaalde code kan gebruiken. 
Als ik D3 in een paar woorden moet omschrijven of wat mijn eerste gedachtes zijn, is het voorals "all over the place".
Ik denk dat het snel moeilijk kan zijn of juist heel makkelijk als het eenmaal door hebt. Maar je hebt dus weer codes die kan aanroepen en het voordeel wat ik nu heb ik dat ik een lijst heb gemaakt van nodige dingen. Zo weet ik dat ik daar in ieder geval niet snel vast gaat lopen.
