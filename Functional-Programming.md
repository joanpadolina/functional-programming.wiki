# Introductie

Op de pagina geeft ik de hoogtepunten van de college die voor mij handig zijn om een pagina erover te schrijven. Het draait voornamelijk om uitleg in code en introductie van programma's waarmee wij gaan werken.

## Dag 1 | Maandag Laurens functional programming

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

Laurens heeft laten zien hoe je een lijst links in een array plaats en dit als een string mee geven. Deze string kan veranderen door het de split te gebruiken en de indexOf

Uiteindelijk is en functional programming een functie die je hergebruik en steeds voor een andere onderwerpen kan gebruiken. 