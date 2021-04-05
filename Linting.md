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

```
/Users/tomplaneet/techblok/index.js
   3:17  error  'require' is not defined          no-undef
  35:26  error  'next' is defined but never used  no-unused-vars

✖ 2 problems (2 errors, 0 warnings)
```

bron: [StackOverflow](https://stackoverflow.com/questions/34140784/what-is-the-difference-between-a-linter-and-a-validator) 
video: [Wes Bos](https://www.youtube.com/watch?v=lHAeK8t94as)