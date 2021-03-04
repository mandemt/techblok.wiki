> #### Ep. 1



Markdown is een taal om tekst te schrijven. Je kunt het gebruiken voor een readme.md document.
Markdown is al vrij eenvoudig te lezen in de code editor, maar het wordt nog duidelijker als je de voorkant bekijkt van het bestand.
Wes Bos raadt aan om je markdown te schrijven in een code editor die je gewend bent. Ik schrijf het daarom in 
[Sublime Text](https://www.sublimetext.com/), en Wes Bos toevallig ook.
Het maken van een markdown wordt nog makkelijker met een package genaamd MarkdownEditing.
Ook zou je allerlei thema's kunnen installeren voor je code editor voor meer structuur en overzicht.









***

> #### Ep. 2 Paragraphs and Text Decoration

Als je een witregel zet tussen stukken tekst, wordt er een enter gemaakt in het HTML bestand.
Het HTML bestand is wat je van de buitenkant ziet, inclusief opmaak in plaats van `###h3 titel`, zie je 
### h3 titel

met `**woord**` krijg je een gedeelte van de tekst **dikgedrukt**

met `_woord_` krijg je een gedeelte van de tekst _schuingedrukt_


***


> #### Ep. 3 Creating + linking headings

Een heading krijg je dus met `#`. Dit kunnen er ook meer zijn.  `#` = h1,

 `##` = h2 

`###` = h3 etc. etc.

Ook kan je lijnen maken met meer dan 3 `=` tekens of `-` tekens

Soms wordt de tekst boven een lijn een h1, soms een h2. De tekst boven de **eerste** lijn wordt een h1. De rest h2.

 De tekst wordt dan ook automatisch een h1 of h2 etc.



***
> #### Ep. 4 Links maken

Een link maak je als volgt:
`[Naam voor de link](http://link.com/sfdjk)`

OF

`[Naam voor de link][1]`

en dan 1 verklaren door

`[1]: www.youtube.com`
***

> #### Ep. 5 Markdown images

Dat doe je als volgt:

`![Alternatieve tekst](image-url "tooltip")`

tooltip is optioneel, het ! symbool geeft aan dat het om een afbeelding gaat.

Met unsplash verandert het formaat dat je zelf invult.

Je kan ook `<img src="source">` doen, omdat de output .html is. (of CSS)

***

> #### Ep. 6 Lists
Een lijst maak je door voor een aantal woorden de iconen +, - of * te zetten. Het maakt niks uit. 

Voor ordered lists gebruik je 
gewoon in plaats van +, - of *

een 1., 2., 3. etc.
Er kunnen ook sublijsten gemaakt worden door binnen de lijst nog een * icoon te gebruiken. (of een van de andere)
***

> #### Ep. 7 Line breaks en blockquotes

Je breekt een zin af met `<br>`

dat kan er zo uit <br> gaan zien

Block quotes zien er zo uit.

* > Dit is een blockquote

Dan een stukje tekst

* > Dan weer een.

Je maakt dit met `>` voor een zin te zetten en een spatie tussen dit teken en de tekst.
***
> #### Ep. 8 Code blocks en syntax hightlighting

Een codeblock maak je met een backtick. Dat is  ` `` ` dit. Je kunt zo woorden van code schrijven zonder dat het wordt uitgevoerd in het HTML document

```js
var backTicks = `

var naam = "tom"
var code = "javascript"

```

Om aan te geven welke kleur gebruikt moet worden voor de code doe je ` ```js ` zodat de kleuren zich aanpassen aan de code.

1 backtick zorgt voor `dit`.
***
> #### Ep. 9

Tables

Een tabel maak je met een rechte lijn | zoals deze

|naam| achternaam | 
|:----:|------:|
|Tom|Mandemaker| 

Ziet er zo uit: 
```
|naam| achternaam | 
|:----:|------:|
|Tom|Mandemaker| 
```
***
> #### Ep. 10 Github
Een checkbox kan je zien op github.
Je maakt hem in het .md bestand door `* [ ]` dit te doen.
* [ ] op de spatie tussen [] letten.
* [x] een x tussen [] zetten als het lukt.



Bronnen:
[Wes Bos Mastering Markdown series](https://www.youtube.com/watch?v=8YC4kw9w89E&list=PLu8EoSxDXHP7v7K5nZSMo9XWidbJ_Bns3&index=3)