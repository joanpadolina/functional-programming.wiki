# Introductie

Op de pagina geeft ik de hoogtepunten van de college die voor mij handig zijn om een pagina erover te schrijven. Het draait voornamelijk om uitleg in code en introductie van programma's waarmee wij gaan werken.

## Dag 1 | Laurens functional programming github

**De vraag:** Hoe maak ik van een lijst githubpages een array en string?

**Nieuwe elementen**

* .split (je split de bepaalde onderwerpen door spaties of enters)
* .slice (je hakt een deel af van een tekst)
* .indexOf (de index van een content die een cijfer krijgt vanaf 0 maar ook -1) 
voorbeeld: 

"Joan" > de index is J = [0], o = [1], a = [2], n = [3]

* For loop `in and of`

Een nieuwe manier van het schrijven een loop.
```javascript
const array1 = ['a', 'b', 'c'];

for (const element of array1) {
  console.log(element);
}

// expected output: "a"
// expected output: "b"
// expected output: "c"
```
Hier word de waardes terug gegeven die zijn meegegeven in de array. 

Als je **of** veranderd in **in** krijg je de aantallen terug per array vanaf 0.

```javascript
const array1 = ['a', 'b', 'c'];

for (const element in array1) {
  console.log(element);
}

// expected output: "0"
// expected output: "1"
// expected output: "2"
```

Laurens heeft laten zien hoe je een lijst links in een array plaats en dit als een string meegeven. Deze string kan veranderen door het de split te gebruiken en de indexOf

Uiteindelijk is en functional programming een functie die je hergebruik en steeds voor een andere onderwerpen kan gebruiken. 

Uiteindelijk oplossing voor het veranderen van de _frontend-application_ naar _functional-programming_
```javascript
function changeStrings(stringArray, oldString, newString){
    var newArray = []
    var currentString = ""
    for (currentString of stringArray){
        var stringIndex = checkifStringExists(oldString, currentString)

        if (stringIndex != -1){
            newArray.push(currentString.slice(0, stringIndex -1) + newString)
        }
        else { 
            console.log("haven't found ", oldString, "replacing with etc.", currentString) 
        }
    }
    return newArray
}
function checkStringPosition(subString, superString){
    return superString.indexOf(subString)
}
changeStrings(["","frontend","htttp://frontend"],"frontend","functional")
```

## Dag 2 | Dinsdag Danny 

Een korte toelichting over het vak en de library D3.js. Ook wordt er verteld hoe je bepaalde grafische elementen met elkaar kan combineren en hoe data opgeschoond kan worden. 

## Dag 3 | Woensdag 
Vandaag was het een doe-het-zelf dag waarbij ik SparQL queries ben gaan schrijven voor mijn concept. Ivo heeft ij geholpen om een begin te maken van mijn concept. Waar ik al gauw achterkwam (Ivo ook) dat mijn concept te breed is voor de SparQl queries. Dit komt omdat ik landen en objecten aanroepen en je weinig resultaat gaat krijgen omdat de thesaurus daar verschillende subcategorien maken. 

Nu leek het toch handig om een onderwerp te kiezen waar ik het zelfde Sunburst sequence kan krijgen. Kleding is daarom ook aanbod gekomen. Als ik alle kleding ophaal van de collectie en dat onder verdeel in subcategorie zoals betekenis, bruikbaarheid, en doel van een bepaald kleding.

Robert:

[Robert Codepen](https://codepen.io/robertspier/pen/oNNqVNX?editors=0002)

## Dag 4 | Donderdag
Een functionele dag waarbij ik de hele dag stukje code heb geleerd via Free Code Camp. Hierbij ging het voornamelijk om de array manipulatie. Daarnaast ben ik aan de slag gegaan met het opschonen van data.
Wat ik vandaag anders heb gedaan is een stappenplan opzetten. Ik vind het moeilijk om een functie te maken en heb hier vaak hulp nodig om de stappen voor mij uit te zetten. Als ik er niet uitkom probeer ik goed de documentatie te lezen en het help mij al een stuk verder. Waar ik nogsteeds vast loop is de functie uitschrijven en ik vergeet het ook aan te roepen. Voortaan ga ik hier opletten en ben al trots op mezelf en dat stukje code dat ik geschreven heb. Bekijk mijn [wiki voor data opschonen](https://github.com/joanpadolina/functional-programming/wiki/Functional-Programming).

