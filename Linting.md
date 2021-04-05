Je kunt je code overzichtelijker en duidelijker maken voor de lezer met linters, beatuifiers en checkers. 

Zelf heb ik in Sublime Text de beautifier HTMLBeautify en die zorgt voor juiste uitlijning.

Een linter helpt de gebruiker om fouten in de code op te sporen. Ze analyseren de code en geven waarschuwingen als iets in de code niet duidelijk genoeg is en problemen kan opleveren, of als iets niet verklaart is in de overige code maar wel wordt benoemd.
Een linter lijkt op een validator zoals die van W3C, maar is net anders. Een linter kijkt iets specifieker naar de plek **waar** sommige variabelen worden gebruikt en of ze daarvoor al verklaart zijn.

ESLint installeren


Ik heb ESlint geinstalleerd met hulp van [](eslint.org)

Eerst doe je 
```
npm install eslint --save-dev
```

Hiermee kun je dus zien welke dingen in je code je moet aanpassen (omdat het een error is)

Dan doe ik 
```
$ npx eslint --init
```
De melding die ik krijg is hieronder te zien:
![vraag npx eslint](https://github.com/mandemt/techblok/blob/main/wiki/npx.png)

De antwoorden op de vragen die eslint mij stelt, komen in een bestand genaamd `eslintrc.js` , dit heb ik zelf aangegeven en hier kan ik eventueel nog opties aanpassen. Het is namelijk een configuratiebestand, ik kies ervoor om geen dingen aan te passen. 
Dan doe ik 
```
$ npx eslint index.js
```
Nu controleert ESlint of mijn code waarschuwingen of errors bevat.

Dit is de uitkomst daarvan in terminal:

```console
/Users/tomplaneet/techblok/index.js
   6:17  error  'require' is not defined                        no-undef
   9:7   error  'dotenv' is assigned a value but never used     no-unused-vars
   9:16  error  'require' is not defined                        no-undef
  10:23  error  'require' is not defined                        no-undef
  11:18  error  'require' is not defined                        no-undef
  13:5   error  'ejs' is assigned a value but never used        no-unused-vars
  13:11  error  'require' is not defined                        no-undef
  22:13  error  'process' is not defined                        no-undef
  26:1   error  'db' is assigned a value but never used         no-unused-vars
  26:22  error  'process' is not defined                        no-undef
  80:8   error  'interesse' is assigned a value but never used  no-unused-vars
  99:26  error  'next' is defined but never used                no-unused-vars

✖ 12 problems (12 errors, 0 warnings)
```

Het lijkt me dan ook tijd om deze errors aan te passen. Ik zag nameliijk dat haast alles gaat om het niet definiëren van variabelen, of dat ze wel gedefineerd worden, maar niet gebruikt. Dan kunnen ze in mijn opzicht dus weg.

De eerste op regel 6 klopt gewoon, omdat het een require is voor een package die eslint niet herkent.

Na goed te hebben gekeken is er inderdaad iets misgegaan bij het configureren van ESlint. Daarom stel ik het opnieuw in en controleert ESLint niet meer op import/export maar op `CommonJS (require/exports).` Ik neem aan dat dit de goede configuratie is omdat vooral require veel als error werd gezien.



Na de code aangepast te hebben, is dit de nieuwe uitkomst wanneer ik `npx eslint index.js` uitvoer in de terminal.

```console
/Users/tomplaneet/techblok/index.js
   9:7   error  'dotenv' is assigned a value but never used     no-unused-vars
  13:5   error  'ejs' is assigned a value but never used        no-unused-vars
  22:13  error  'process' is not defined                        no-undef
  26:1   error  'db' is assigned a value but never used         no-unused-vars
  26:22  error  'process' is not defined                        no-undef
  80:8   error  'interesse' is assigned a value but never used  no-unused-vars
  99:26  error  'next' is defined but never used                no-unused-vars
```

De regel

  `26:22  error  'process' is not defined                        no-undef` 

Hoort voor mijn gevoel geen error te zijn. Weer een foutje in de config volgens dit artikel op [StackOverflow](https://stackoverflow.com/questions/50894000/eslint-process-is-not-defined).

Na dat aan te passen heb ik nog maar 5 errors over!

De variabele 'next' dan. Dit hoort te kloppen. Maar volgens een issue op GitHub hoort `next` in een Express route alleen te gebeuren wanneer er niet gereageerd wordt. Echter gebeurd dat wel, door de req en res. 
Gelukkig gaat het om dit geval om een 404 response en kan next gewoon weg.

`const interesse` die niet gebruikt wordt. Dat wordt hij wel, maar niet in javascript. Ik kan dit tijdelijk wegwerken door bijvoorbeeld `console.log(interesse)` te doen.

db wordt pas gebruikt als ik data wil updaten of aanroepen in de database, dat komt later pas.

EJS is de view engine en die wordt indirect gebruikt maar niet in de code in index.js.

Na dit hebben aangepast krijg ik dit als error lijst:
```console
/Users/tomplaneet/techblok/index.js
   9:7  error  'dotenv' is assigned a value but never used  no-unused-vars
  13:5  error  'ejs' is assigned a value but never used     no-unused-vars
  26:1  error  'db' is assigned a value but never used      no-unused-vars

✖ 3 problems (3 errors, 0 warnings)
```

ESLint is leidend, en hoeft dus niet altijd een directe error te betekenen, de pagina runt zoals hij hoort op dit moment waardoor deze drie errors momenteel niet behandeld hoeven te worden.

bron: [StackOverflow](https://stackoverflow.com/questions/34140784/what-is-the-difference-between-a-linter-and-a-validator) 
video: [Wes Bos](https://www.youtube.com/watch?v=lHAeK8t94as)


ESLint - “process” is not defined. (2018, 17 juni). ESLINT process not defined. https://stackoverflow.com/questions/50894000/eslint-process-is-not-definedESLint.org. (z.d.).

ESLint. Geraadpleegd op 12 maart 2021, van https://eslint.orgHTMLBeautify 

Packages - Package Control. (z.d.). HTMLBeautify. Geraadpleegd op 5 april 2021, van https://packagecontrol.io/packages/HTMLBeautify

Wes Bos. (2019, 12 maart). ESLint + Prettier + VS Code — The Perfect Setup. https://www.youtube.com/watch?v=lHAeK8t94as

What is the difference between a linter and a validator? (2015, 7 december).
Stack Overflow. https://stackoverflow.com/questions/34140784/what-is-the-difference-between-a-linter-and-a-validator