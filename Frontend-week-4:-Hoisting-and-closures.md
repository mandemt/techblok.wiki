## Hoisting

Hoisting houdt in dat het javascript gedrag alle declaraties bovenaan zet.

Een bestand dat er normaal zo uitziet:

```js
console.log('hallo world')

const express = require('express'); // express wordt gebruikt
const app = express(); 

var bodyParser = require('body-parser') // het package bodyParser wordt gebruikt om het verwerken van data uit een request makkelijker te maken

app.set('view engine', 'pug') // instellen voor view engine

app.use(express.static('static')) // nu worden er static files opgevraagd vanuit een nadere map.


const personen = [
	{"id": "mandemt", "gebruikersnaam": "mandemt", "interesses": ["vissen", "hakken", "zingen"]},
	{"id": "hans", "gebruikersnaam": "hans", "interesses": ["bakken", "braden", "hakken"]},
	{"id": "piet", "gebruikersnaam": "piet", "interesses": ["bakken", "zingen", "vissen"]},
	{"id": "admin", "gebruikersnaam": "admin", "interesses": ["zingen"]},
	
];


app.get('/', (req,res) => {
	res.render('index', {title: 'MagnetMatch'})
})
const port = 4000; // met localhost:3000 bezoek je de server in de browser

app.get('/inloggen.html', (req,res) => {
	res.render('inloggen', {title: 'Inloggen'})
})

```

wordt door javascript zo gelezen:

```js

console.log('hallo world')

const express = require('express'); // express wordt gebruikt
const app = express(); 
const port = 4000; // met localhost:3000 bezoek je de server in de browser

var bodyParser = require('body-parser') // het package bodyParser wordt gebruikt om het verwerken van data uit een request makkelijker te maken
const personen = [
	{"id": "mandemt", "gebruikersnaam": "mandemt", "interesses": ["vissen", "hakken", "zingen"]},
	{"id": "hans", "gebruikersnaam": "hans", "interesses": ["bakken", "braden", "hakken"]},
	{"id": "piet", "gebruikersnaam": "piet", "interesses": ["bakken", "zingen", "vissen"]},
	{"id": "admin", "gebruikersnaam": "admin", "interesses": ["zingen"]},
	
];
app.set('view engine', 'pug') // instellen voor view engine

app.use(express.static('static')) // nu worden er static files opgevraagd vanuit een nadere map.





app.get('/', (req,res) => {
	res.render('index', {title: 'MagnetMatch'})
})

app.get('/inloggen.html', (req,res) => {
	res.render('inloggen', {title: 'Inloggen'})
})

```

Hierdoor kun je variabelen aanroepen, zelfs voordat ze in het oorspronkelijke script zijn gedeclareerd.

```js

var x;
console.log(x)
x = 5;



```

**Hier** geeft de console het getal 5 aan. Dit komt dus omdat `x = 5` eerder wordt gelezen dan `console.log()`.

In ES5 wanneer iets eerder wordt aangeroepen dan dat het wordt gedeclareerd krijgt het de value `undefined`. In ES6 is het een `referenceError`.


## Closures

Closure is het bereiken van een global scope vanuit een local scope. Dus een in gesloten functie die bijvoorbeeld vraagt om een variabele van buiten de functie. **een** closure is juist dat hij uit andere afgesloten scopes onderdelen kan halen. 

Voorbeeld:

```js

function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();

```

makeFunc wordt opgevraagd uit een andere scope aan de local scope. Dit komt door de lexical scoping dat er gevraagd mag worden om makeFunc, en closure zorgt dat dit wordt meegenomen.

Functions :: Eloquent JavaScript. (z.d.). Eloquent JS. Geraadpleegd op 9 maart 2021, van https://eloquentjavascript.net/03_functions.htmlhttps://www.w3schools.com/js/js_hoisting.asp

Wakio, M. (z.d.). Understanding Hoisting in JavaScript. DigitalOcean. Geraadpleegd op 9 maart 2021, van https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript

JavaScript Hoisting. (z.d.). W3schools. Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_hoisting.asp