# Development tooling research

Ik wissel af van code editor, omdat ik sinds het vak internetstandaarden ben begonnen met 

[Sublime Text editor](https://www.sublimetext.com/).

Voor het schrijven van de server en het testen ervan gebruik ik [Visual Studio Code](https://visualstudio.microsoft.com/), omdat deze een ingebouwde terminal heeft. 

## Text Editor themes
Kleurthema's vanuit Visual Studio Code zelf:

Via preferences kan je een kleurenthema kiezen. 

Ik heb er twee gekozen.

 #### Een uit het systeem zelf: 

De categorieeen zijn hier light, dark en high contrast themes en elk thema is voor een gebruiker handig in een andere context. Solarized Light is bijvoorbeeld handig tegen vermoeide ogen en High Contrast voor het snel onderscheiden van elementen die gebruikt worden in de code.

Ik heb het thema Abyss gebruikt voor mijn javascript code in index.js van het project. 

> Voordelen:
* Goed kleurgebruik, ook voor mensen die kleurenblind zijn en het zorgt voor het snel onderscheiden van elementen.
* Woorden als var, const, let, res, en req zijn allemaal schuingedrukt en reserverd keywords (woorden van javascript zelf zoals ook var, const, etc.) krijgen een gedimde kleur.
* comment // een comment zijn ook gedimd.

Voorbeeld:

![Voorbeeld editing development tooling: Visual studio code local theme Abyss](https://github.com/mandemt/techblok/blob/main/wiki/sc%20editor%20research.PNG)
> Nadelen:
* De blauwe kleur is aan het begin even wennen omdat het een soort filter lijkt.
* De kleuren zijn vrij contrasterend in felle neonkleuren wat 's avonds natuurlijk vermoeiend kan zijn.


#### Een thema van de marketplace: SVCode dark thema, colourblind-friendly 

> Voordelen:
* Geschikt voor kleurenblinde developers, en niet-kleurenblinde developers om snel onderscheid te maken tussen de woorden in de code.
* Zwarte achtergrond, voor beter contrast met de tekst wat de leesbaarheid verbetered.
* Rustige kleuren

> Nadelen:
* Woorden als app.set, object.addEvenListener zijn heel donker. Verder is de code wel goed leesbaar.
* Comment zijn net iets te fel voor de hoeveelheid dat het gebruikt wordt.

Voorbeeld:

![Voorbeeld colour blind-friendly thema Visual studio code](https://github.com/mandemt/techblok/blob/main/wiki/sc%20editor%20research%202.PNG)


#### Monokai voor Sublime Text

Dit is een ingebouwd kleurenthema en het maakt de interface zwart en de codeachtergrond donkerbruin. 

> Voordelen:
* Kleurencontrast tussen achtergrond en code verbeterd leesbaarheid
* Donkerbruine achtergrond helpt tegen vermoeide ogen

> Nadelen: 
* Toch veel witte tekst die niet consistent is in soort tekst.

Voorbeeld:

![Sublime text thema: Monokai](https://github.com/mandemt/techblok/blob/main/wiki/sc%20editor%20research%203.PNG)


Als font voor sublime text heb ik arial geprobeerd, het ziet er netjes uit, maar ik vind de ruimten tussen bijvoorbeeld 

```js
app.get('/'etc..

```

Te dicht op elkaar.

Voorbeeld:

![Font arial voor sublime text 3](https://github.com/mandemt/techblok/blob/main/wiki/sc4%20editor%20researlsch.PNG)
## Text Editor Settings

Er is voor Visual Studio Code zoveel om aan te passen in de instellingen. Je komt er via preferences>settings.

Je kunt kiezen wat je ziet als je een woord selecteert, als je de terminal opent, wanneer een zin afbreekt en dat gaat nog heel lang door.
Voor mij is het nu prima met als thema Abyss, en verder hoeft de gebruikerservaring nog niet verbeterd te worden naar mijn voorkeuren, omdat dit de eerste maand is dat ik Visual Studio Code gebruik. Hierdoor moet ik nog veel leren, en als ik dus iets wil op zoeken hoe het werkt binnen VSC heb ik het liefst de standaard instellingen zodat ik de oplossing sneller kan vinden. 
> Voordelen:
* Je kunt alls aanpassen naar eigen smaak
* Het coderen gaat sneller
* Er is een interface gemaakt om niet per se te hoeven typen in settings.json

> Nadelen:
* Voor nieuwe gebruikers is het heel veel, zeker omdat je vaak nog niet eens alle features kent.
* Het kan voor fouten zorgen wanneer je iets verkeerd in settings.json zet.

## Text Editors Extensions

Een extension is [Browse Lite](https://marketplace.visualstudio.com/items?itemName=antfu.browse-lite). Die opent in een ander tabblad een soort browser via localhost:4000.

> Voordelen:
* Handig om direct de invloed te zien van het HTML/CSS bestand.

> Nadelen:
* Slechte documentatie en readme.md
* Omslachtige manier, er zijn ook eenvoudigere manieren.

## Command Line Interface thema.

Via [Deze repository](https://github.com/lysyi3m/macos-terminal-themes) kwam ik aan een `.zip` document dat 164 thema' s voor Terminal bevat. Het thema dat ik heb gekozen is Flatland en dat ziet er zo uit:

![Screenshot Thema Flatland](https://github.com/mandemt/techblok/blob/main/wiki/Schermafbeelding%202021-03-07%20om%2017.37.44.png)

> Voordelen: 
* Kleur komt overeen met animatiefilm Flatland
* Rustigere uitstraling

> Nadelen:
* Weinig kleurgebruik

De achtergrondkleur is ook zelf te veranderen met Terminal bij instellingen. Dat heb ik gedaan en het ziet er zo uit:

![Achtergrondkleur Terminal mandemt](https://github.com/mandemt/techblok/blob/main/wiki/Schermafbeelding%202021-03-07%20om%2017.37.44.png)


#### APA Bronvermelding

Microsoft. (2016, 14 april). Visual Studio Code Themes. https://code.visualstudio.com/docs/getstarted/themes

Color Highlighter - Packages - Package Control. (z.d.). Package Control. Geraadpleegd op 5 maart 2021, van https://packagecontrol.io/packages/Color%20Highlighter

Studio Styles - Visual Studio color schemes. (z.d.). Studio Styles. Geraadpleegd op 5 april 2021, van https://studiostyl.es/
