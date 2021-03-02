> ## Inleiding

De client vraagt iets op (request) Bijvoorbeeld een webpagina.

De server geeft een antwoord, dus de webpagina. (response)

Het request wordt uitgevoerd door een url in te voeren. 
URL bestaat uit:


> ## [Express](https://expressjs.com/)

Express is een npm pakket om een server te schrijven.

Je kunt met Express ook de veiligheid van je server verbeteren.

Express moet je als vereiste instellen. Dat doe je in het bestand `index.js` en de regel daarvoor is: `const express = require('express')`

`express` is de functie in `const express..()` en deze moet je beschrijven in een nieuwe regel:

`express()
.get('/', onhome)
.listen(1900)`

`onhome` is een functie die ook een andere naam kan krijgen.

`.get` is het vragen om een bepaald pad. '/' verwijst naar de root folder.

De port van de server is 1900 in het voorbeeld. 

`onhome` is de callback. Er zijn ook andere methods dan `get` zoals delete etc.

Om te voorkomen dat je voor elke bijna identieke pagina een route moet aanmaken, kan je in plaats van path ('/asdf') ook ('/:id') gebruiken.

HTML pagina's die niet gerenderd hoeven te worden, zijn statisch en zet je in de folder /static die je aanmaakt.

Je moet hiervoor dan wel 

`app.use('/static', express.static('public'));` gebruiken.


> console.log('hallo world')

> const express = require('express');


> express()
>  .get('/', home)
>  .listen(3000)


> function home(req,res){
> 	res.send`('<h1>Home pagina</h1>')`
> }


 bron: [https://www.youtube.com/watch?v=SRHQ3FM39Qg](https://www.youtube.com/watch?v=SRHQ3FM39Qg)
