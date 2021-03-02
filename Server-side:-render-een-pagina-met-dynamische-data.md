
#### Ik heb gekozen om pug als templating engine te gebruiken omdat deze o.a werd gebruikt in de voorbeelden op de site van express zelf. Zo kwam ik meteen bij de juiste oplossing terecht en de documentatie was duidelijk.

## Een pagina renderen met pug


Dit doe je door de `res.send` regel die je normaal invult onder `app.get('/', (req,res)` te vervangen door `res.render ('pugtemplatebestand.pug', {title:'paginatitel', message: 'boodschap op site'.`

In het pugtemplatebestand zet je dan een paar regels neer zoals

`html`

`head`

`title=title`

`body`

`h1=message `  de message :'boodschap op site'` is dan in een h1 fontsize

## En nu met dynamische data

#### Ik heb eerst een extra `.pug` bestand gemaakt, genaamd `dynamic.pug` voor een nieuwe layout.

De layout is:

 `>html`

 `>head`

 `>title=title`

`>body`

 `>h2 afkomstig van layout zelf `om te testen

 `>p mijn naam is #{voorNaam}`

`>p mijn interesses is #{interesses}`

#### In index.js staat dan ook een array:

`const voorNaam = ["Hans", "Tom", "Piet"]`

`const interesses = ["vissen", "gooien", "zagen"]`


Bron: [https://dev.to/nkratzmeyer/displaying-dynamic-data-with-pugjs-18km](https://dev.to/nkratzmeyer/displaying-dynamic-data-with-pugjs-18km)

Bron: [https://pugjs.org/language/tags.html](https://pugjs.org/language/tags.html)
