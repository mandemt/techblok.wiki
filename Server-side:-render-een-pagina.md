# Een pagina renderen met pug

Dit doe je door de `res.send` regel die je normaal invult onder `app.get('/', (req,res)` te vervangen door `res.render ('pugtemplatebestand.pug', {title:'paginatitel', message: 'boodschap op site'.`

In het pugtemplatebestand zet je dan een paar regels neer zoals

`html`

`head`

`title=title`

`body`

`h1=message `  de message :'boodschap op site'` is dan in een h1 fontsize