# Introductie

Tijdens het ophalen van mijn Beeldmaterialen per land kwam ik er achter dat ik eigenlijk alleen de `choCount` nodig heb om het totaal aantal beeldmaterialen te krijgen. 

Het ophalen van de data heb ik gebruik gemaakt van Laurens zijn code waarbij ik het in een JSON plaats. Daarna heb ik uitgezocht dat ik de reduce functie nodig had om dit voor mekaar te krijgen. 

Waar ik tegen aanliep was de specifieke choCount te krijgen van de json maar ik was hier snel uit gekomen door de console.log uit te klappen en zo stap gewijs de juiste informatie te krijgen. 

```js
 let results = json.results.bindings // dit is hoe ik in de juiste resultaat terecht kom
```

Hier onder kan zien hoe de resultaten zijn gelogged als ik geen results.binding heb maar alleen results. Wat ik uiteindelijk nodig heb ik de waarde in de choCount ( die ik nu ook open heb staan).
![result](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/results.png)

Ik ben daarna door deze results gaan mappen om de juiste (choCount) te verkrijgen in mijn console.log

```js
choCountItems = results.map(item => {
        // de * 1 is nodig om de cijfers bij elkaar toe te voegen anders worden de getallen achter elkaar geplakt
        return item.choCount.value * 1
    })
```
![choCount](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/choCount.png)

Wat ik hier doe is een functie maken waardoor ik de `item` terug geeft met de waardes die er aangekoppeld is. dit vermenigvuldig is door 1 om 1 getal terug te krijgen. Als ik dit weg zou laten zouden alle waardes achterelkaar worden geplakt wat dus niet de bedoeling is. Dit is een tip ik mee gekregen heb van Wiebe Kremer. Dit heb ik allemaal in een variabel choCountItems gestopt zodat ik dit later kan aanroep met de juiste functie

En wat krijg ik terug van de console?

```js
// dit komt uit MDN dit is de basis manier van het gebruik van de reduce.

   const reducer = (accumulator, currentValue) => accumulator + currentValue;

// Nu roep ik de de variabel aan met de functie reduce en daarin de reducer

    console.log(`Er zijn ${choCountItems.reduce(reducer)} beeldmaterialen gevonden`)

// Hiermee print ik alle data uit die ik heb gekregen uit de query
    console.log('Alle data vind je hier',results)
```

En tadaaa!
De aantal beeldmaterialen in Afrika. Precies wat ik nodig had. Dit werkt dan als ik telkens de termmaster van het continent verander.

![print](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/print%20totaal.png)

