`Credits to [Mike Bostock](https://gist.github.com/mbostock/6fead6d1378d6df5ae77bb6a719afcb2)`

# Introductie

Na het lezen van de wiki van D3 begon ik mij iets comfortable te voelen in de werking ervan. Maar dit betekent niet dat ik het helemaal begrijp. Om een begin te maken heb ik een voorbeeld opgezocht die past bij mijn concept. Daarna ben ik dit verder gaan uitwerken zodat ik mijn eigen data kan toe voegen.

## Allereerst excel!
Om mijn data te versimpelen heb ik het in een excel bestand geplaatst en dat ziet er als volg uit:
![excel](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/excel.png)

Daarna om het uit te beelden heb ik een chart gepakt van excel om te kijken hoe dit eruit ziet als je het visualiseert.
![chart excel](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/excel_chart.png)

Zo heb ik toch even snel een beeld dat bijvoorbeeld Azie heel erg uitspringt. Ik vind deze versprongen data best interessant want mijn doe ik laten zien waar de collectie het meest verzameld is. 

## De D3.js van MBOSTOCK

[Radial bar Chart van mbostock!](https://gist.github.com/mbostock/6fead6d1378d6df5ae77bb6a719afcb2)

![from-tutorial](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/radialchart_tut.png)

## Setup D3
Aller eerst heb ik alle index.html en d3-scale.js gekopieerd zodat ik als een begin heb ik de programma. Daarna ben ik gaan kijken naar de opzet van de hele code op de gist.github. Hier viel mij de data op en kon zo zien hoe het is opgezet.
![data_realset](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/data_set.png)

En hieronder kan zien hoe het in de code editor uitzag en kon makkelijk mijn data intypen (geen convert of imports, ruwe data getypt om te zien wat er zou gebeuren)
> dit is de data uit de github
![breakdown](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/breakdown_datacsv.png)

Simpel gedaan om begrip te hebben hoe de data uit ziet. Hier heb ik het per land de beeldmaterialen ter vervanging van de data die er al stond. 

> dit is mijn data met de continenten

![csv](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/data-is%20csv.png)

Dit is een tweede versie van de data maar hier pak ik alle categorie van de collectie. 

> dit is mijn data met alleen de categorie

![data_second](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/dataset_second.png)


> Code opzet waar ik alleen getallen veranderd om te kijken wat er allemaal veranderd en of dit voor mij van toepassing is. 
![code from tut](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/d3code_tutorial.png)

## Uiteindelijk visualisatie test

> De verzameling van beeldmaterialen van het tropenmuseum Dit klopt niet helemaal omdat ik de aantal materialen wilde hebben en de aantal foto's apart zetten. Nu voegt ie alles bij elkaar op wat natuurlijk niet de bedoeling is.

![radial2types](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/radialchart_2types.png)

> De categorie collectie van het tropen museum. Niet echt leesbaar maar wel goed om te laten zien.

![radial_1type](https://github.com/joanpadolina/functional-programming/blob/master/wiki%20assets/radialchrt-first.png)

## Wat heb ik zelf gedaan uit de voorbeeld van Mike Bostock

Om het mijn eigen data in de visualisatie te krijgen heb ik alleen data.csv veranderd naar mijn data om in ieder geval te tonen hoe het eruit ziet. Verder heb ik bijna alles gehouden van wat er al staat in de d3-scale-radial.js en de d3_index.js van Mike. Dit heb ik zo gedaan omdat het voor mij te snel en ingewikkeld werd als ik nog achter liep met de kennis van javascript.

Kort maar eerlijk.

