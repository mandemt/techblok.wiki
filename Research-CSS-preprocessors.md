## Sass
Sass wordt beschreven als een professionele CSS extentie die met elke versie van CSS gebruikt kan worden.

## Installatie

Je kunt het installeren met applicaties of via de CLI. Daarvoor typ je de volgende command in:

`npm install -g sass` 

Met Sass kun je sommige styling een naam geven. Bijvoorbeeld als de stijl van een object het volgende is:

```css
$hoofdkleur: darkgray;


nav ul{

background-color: $hoofdkleur;
}

footer{

color: $hoofdkleur;
}

```
 
Dan zou je voor ieder ander object dat je dezelfde indeling/styling wilt geven dit moeten overtypen.


Met Sass kun je dus het $id invullen van de styling en door het sass (` .scss`) bestand om te zetten naar css, vervangt de extensie automatisch de code `$hoofdkleur` naar `darkgray`.

Dit kan voor complexere code of repetitieve code veel tijd besparen.

Ook het nesten met Sass zorgt juist voor een betere leesbaarheid, omdat alleen het parent element ingevuld hoeft bovenaan, en de children elementen daaronder worden gezet. Hierdoor hoef je dus slechts 1x bijvoorbeeld `ul` in te vullen, en de children `li` en `p` ook maar 1x, in plaats van `ul`, `ul li` en `ul p ` omdat het .css document dit uiteindelijk weergeeft na het omzetten vanuit `.scss`. Verder maakt Sass ook gebruik van Mixins, wat ook te zien is bij [Pug](https://github.com/mandemt/techblok/wiki/Server-side:-Features-van-pug). 

Met dank aan deze tool kan je dus met veel minder regels dezelfde aantal dingen stylen. Maar dit is handig om te weten vanaf het begin. Als je dit later wilt doen, kan je een converter als [deze](https://beautifytools.com/css-to-scss-converter.php) gebruiken. Mijn CSS code is van 241 regels naar 164 gegaan. Dat is 32% minder code!

De overeenkomsten worden ook samengevoegd en dat is hier goed te zien:

![sass](https://github.com/mandemt/techblok/blob/main/wiki/sass.png)

Bron: [Sass](sass-lang.com/install)



## PostCSS

Een PostCSS extensie die ik gebruik is stylelint, afkomstig van deze repository: [Stylelint](github.com/stylelint/stylelint)

Ik installeerde het via Terminal met het command
 
`npm install --save-dev stylelint stylelint-config-standard`

Daarna maak je een `.stylelintrc.json` bestand die de volgende code bevat:

```

{
"extends": "stylelint-config-standard" // om aan te geven dat er stylelint wordt gebruikt
}

```

En om het .css document te controleren op errors, doe je in Terminal het volgende command:

`npx stylelint "pad/style.css"`

Bij mij had stylelint problemen met de config, wat ik niet heb kunnen verhelpen. 

#### APA Bronvermelding


stylelint/stylelint. (z.d.). GitHub. Geraadpleegd op 5 april 2021, van https://github.com/stylelint/stylelint

CSS To SCSS Converter - BeautifyTools.com. (z.d.). CSS to Sass. Geraadpleegd op 5 april 2021, van https://beautifytools.com/css-to-scss-converter.php

Sass: Syntactically Awesome Style Sheets. (z.d.). Sass. Geraadpleegd op 10 maart 2021, van https://sass-lang.com/


