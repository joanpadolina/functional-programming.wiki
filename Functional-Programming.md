# Introductie
**Waarom bestaat er functional programming en wat is het doel hiervan.**
## INPUT > PROCESS > OUTPUT
![inputoutput](https://www.blogit.nl/wp-content/uploads/2016/12/functions.png)

Wanneer je functie aanmaak wil je dit hergebruiken waardoor je niet steeds verschillende functie er voor uitschrijft. Nu kan je met functional programming de code die je schrijft opdelen en elke stuk hergebruiken. 
Naast de functionaliteit is het ook beter te lezen omdat het ook een stuk korter wordt geschreven. Elk event of functie kan dus worden opgedeeld in kleinere functies. Het is dan ook niet meer nodig om hardcodes neer te zetten omdat je parameter gebruikt bij elke functie en functies buiten de scope kan aanroepen. Dit wordt de High order function genoemd.
Je geeft dus per functie de pure functie en dat betekent dat die functie maar één taak heeft. 

Als je geen ervaring heb met het aanroepen van functies in een functie kan dit nogal raar lezen. Maar als je stap gewijs opzoek gaan naar wat elke functie verricht, kom de logica misschien niet snel door maar je gaat er wel achterkomen dat het functioneler werkt dan alles in 1 code te schrijven. 

Programming paradigm 
Functional logic en purply function

Een programmeer taal die op een bepaalde manier is geschreven en dat bepaalt hoe jij het schijft.
Object georiënteerd en functioneel georiënteerd.

## Wikipedia!


``` Javascript
function calculate (parameter) {
    return tip = 0.15 * parameter
}

console.log(calculate(150));

// 22.5
```
Higher order function

**Syntactic sugars**

## Eerste array manipulatie
**Wat heb ik gedaan**

Voor de eerste manipulatie wilde ik in ieder geval de string veranderen in grote's ik  heb dus simpel aangepakt door toUpperCase te maken en hopen dat dit werkt. Tot mijn verbazing werkte het. Zie code:


```javascript

// Data manipulatie data van leesstijl veranderen


let studentList = `grotedata`

studentList.toUpperCase()
console.log(studentList)

// nieuwe variabel stringInStudent waarbij de studentList gesplits wordt bij elke enter
let stringInStudent = studentList.split('\n') 

// van de stringInStudent wil ik met map de hele array pakken en een functie meegeven waardoor
// ik alle elementen hoofdletters mee geef
let uppercaseArray = stringInStudent.map((el) => {
    return el.toUpperCase();
})

console.log(uppercaseArray);

// console.log(stringInStudent)

// alles wordt door elkaar gehaald met reverse en join
function reverseArrayValues(array){
    return array.map((el) => {
        return el.split("").reverse().join(""); // dit is "chainen" van functies in javascript. Lees makkelijk in een zin. Het split op elk karakter en doet alles achterstevoren met reverse en daarna voegt join alles bij elkaar weer op.
    })
}

function convertArrayValuesToUppercase(array){
    return array.map((el) => {
        return el.toLowerCase();
    })
}

let newarray = convertArrayValuesToUppercase(stringInStudent);
console.log(convertArrayValuesToUppercase(newarray))

```

## Studieschuld opschonen

**Wat heb ik gedaan?**

Voor mijn data opschoning heb ik als eerst alle "Geen studieschuld" veranderd naar een 0.
Daarna ben ik aan de slag gegaan met de data binnenin de string.

De string heb ik daarna met een functie gesplit op "-" en de waardes in een array geplaatst. Hierdoor kan ik de gemiddelde uithalen.

```javascript

let studieSchuldLijst = ` datadatadata `.split('\n')

function changeStringToNumber(array) {
    // voor elk item een loop 
    array.forEach((item, count) => { 
        // zoekt naar de gegeven string en vervangt het met 0
        array[count] = item.replace('Geen studieschuld', 0) 
    })
    // geef de array terug
    return array 
}
// console log de functie met de array
console.log(changeStringToNumber(studieSchuldLijst))


console.log(main(studieSchuldLijst))


// next function
// what do i want the function to do?
// + pak de waardes voor en na de "-"
// + voeg de eerste en de tweede getal bij elkaar op en pak het gemiddelde

function main(data) {

//if contains streepje
    return data.map((element) => {
        // console.log(element)
        if (element.includes('-')) {
            element = splitString(element).toString()
            console.log(element)
            
            return element
            
        }
        return element
    })
}

 //then split string into two strings and put in array
function splitString(data) {
    let splittedData = data.split('-')
    console.log(splittedData)
    return averageSum(splittedData[0], splittedData[1])
}

//convert strings to numbers
//sum both values in array
//divide by 2
// return average

function averageSum(a, b) {
    // stackoverflow average 
    return (a*1 + b*1) /2
}

console.log(main(studieSchuldLijst))

```

## Wat heb ik met mijn lege waardes gedaan?
Bij de studieschuld heb vond ik teksten zoals "geen studieschuld" en dit heb ik vervangen door een 0. Ik vond het zonde om dit te verwijderen aangezien ik dan minder data zou krijgen. Waardes met verschillende waardes heb daarna het gemiddelde ervan berekent waardoor dit meer pas bij de data.

## Reflectie

Functional Programming wordt je gedwongen om totaal anders te denken dan hoe javascript oorspronkelijk de regels leest. Omdat ik altijd dacht dat je alle regels onder elkaar plaats (op de manier hoe het wordt gelezen) kan je dus functies roepen in een functie die later wordt gegeven. Het is nog steeds regel voor regel maar dat gaat op een gegeven moment zo snel achter elkaar dat je gauw de weg kwijt raakt in je code. Logica en met een gezond verstand functie schrijven is een Pre. Ik heb best veel blokkade als het gaat om functies schrijven. Wat ik nodig heb is een stappenplan per functie en wat nu nog nodig is, is dat iemand mij een naar weg stuurt die ik moet lopen. Dan krijg ik ook meer het gevoel van rust en helderheid. Het gaat niet vlot, ik heb me eraan toe gegeven dat ik meer tijd en hulp nodig ga hebben voor de komende tijd. Maar met de functie schrijven en dit aanroepen in een functie is wellicht heet meest voorkomende iets wat je gaat leren en vooral doen in dit vak. 

Door het feit dat ik kleine stukjes functie, met eigenlijk 1 doel, heb geschreven en niet één grote maakt het meer soort van overzichtelijk maar tegelijkertijd is het wel veel code in één keer. Ik moet er maar aan wennen dat dit bestaat en voor mezelf een cheatsheet ergens vandaan halen om de verwarring te voorkomen tussen zelf geschreven functie en al bestaande functies. Goed begin van een cheatsheet zou deze [link](https://blog.templatetoaster.com/javascript-cheat-sheet/) zijn van template toaster. Eindelijk neem ik de tijd om daadwerkelijk een cheatsheet te vinden.