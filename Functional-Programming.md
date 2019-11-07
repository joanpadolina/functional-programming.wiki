# Introductie

Waarom bestaat er functional programming en wat is het doel hiervan.


Programming paradigm 
Functional logic en purply function

Een programmeer taal die op een bepaalde manier is geschreven en dat bepaalt hoe jij het schijft.
Object georiënteerd en functioneel georiënteerd.

Wikipedia!

INPUT > PROCESS > OUTPUT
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

```javascript

// Data manipulatie data van leesstijl veranderen


let studentList = `
Wat vind je de belangrijkste eigenschap voor een ontwerper?
Creatief
Kan met feedback omgaan
Creatief en doorzettingsvermogen
Empathie
Oog voor detail
Ruim denkend, openstaand
Open staan voor ideeen
Leergierig zijn
kritisch zijn
Creativiteit 
Creativiteit
Moet kunnen denken aan de gebruiker
Oog voor detail
eigen stijl
Creativiteit
Leergierig
goed kunnen verplaatsen
Feedback-bestendig
Het begrijpen wat mensen willen en dat vertalen naar een ontwerp
Creatief denken
Authentiekiteit
Oog voor detail en be the user
Goed kunnen samenwerken met andere diciplines
Empathie
Creatief denken
Veelzijdigheid
Personal touch aan ontwerpen
Creatief
-
Gepassioneerd
Kunnen inleven in anderen
Een open blik hebben, je kwetsbaar op kunnen stellen, kritiek kunnen hebben en bereid zijn je eerste opvattingen te kunnen discarden
creativiteit
Creativiteit/out of the box
Communicatie
Originaliteit
Durven
creatief
Openstaan voor kritiek
Oog voor detail
Creativiteit 
Ethiek
Eerlijkheid
Growth mindset
Openminded
Creativiteit en open staande voor veranderingen
Doorzettings vermogen
Creativiteit
talent
Dynamiek
Empathie, het begrijpen van de gebruiker
Meedenkend vermogen
Inclusiviteit
Orginaliteit
Met feedback om kunnen gaan
Gevoel voor kleur en vorm
Creativiteit
goed oog voor details
Consistency
Inspelen op de doelgroep
nieuwsgierigheid 
Creativiteit
Creativiteit
Professioneel in combinatie naar handelen op gevoel
nieuwsgierig
eerlijk zijn
Ruimdenkend 
Creativiteit
Creatief
nieuwsgierig zijn
Creatief zijn
Zelf reflectie
Goed luisteren naar de opdrachtgever
Iets toevoegen met je werk
kritiek ontvangen en gebruiken
Netjes werken
Kritisch itereren
luisteren
Consistent zijn
Gevoel voor vorm`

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
        return el.split("").reverse().join(""); // een manier om het leesbaarder te maken.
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


## Code snippets

.map 
Loop door het hele array en maakt direct een nieuwe array aan

.forEach
pakt elke item en de functie controleert elke item 

.replace
best te gebruiken met forEach zodat je elke in item loopt en zonodig vervangt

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