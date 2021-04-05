## Rollup.js

De bundler die ik installeer is rollup.js. 

Deze module splits onderdelen uit code op, om het duidelijker te volgen en het makkelijker maakt om fouten op te lossen. 

Ik installeer het met dit command:

`npm install --global rollup`

Daarna converteer ik mijn index.js naar bundle.js, waarin de code word omgezet in een bundle.

Dat gebeurt met dit command:

`rollup --format=cjs --file=bundle.js -- index.js
`


Bij mij verandert er nog weinig aan de code, omdat ik nog geen complexe code heb in dit stadium van backend.

#### NU een paar weken later:

De bundler heeft zo te zien alles dat iets required aangepast.

Voor:

```js
const dotenv = require('dotenv').config();
```

Na:

```js
require('dotenv').config();
```

Ook is 
```js
let db = null
``` 
compleet verdwenen. Volgens mij komt dat omdat het nergens gebruikt wordt en geen waarde heeft dus kan het verwaarloost worden. Maar in alle mongoDB projecten wordt dit gebruikt omdat het als het goed is wel in de code moet staan en ergens anders wordt gedefineerd.
## Browserify

Met Browserify krijg je de mogelijkheid om require te gebruiken, ondanks een browser dit niet ondersteund. Node ondersteund dit wel, wat te ziet is bij bijvoorbeeld require('express') om Express te gebruiken voor het schrijven van een server. 

Ik heb geprobeerd om de gebundelde versie als index.js te runnen, en de server loopt nog steeds zoals gewenst, dus er zijn geen problemen ontstaan tijdens de verbinding met de database, maar ik vrees dat wanneer er data wordt opgevraagd uit de database dat het ontbreken van `let db` wel een probleem is.

Je installeert browserify met dit command:

`npm install uniq`

Je zet het index.js besatnd om in bundle.js waardoor bundle.js een bestand wordt dat je in een html bestand kan stoppen als `<script>` regel.

Browserify doet dit door een require() regel om te zetten in een pad dat de naam een ID geeft om de functie uit te voeren die node wel kan, maar de browser niet.

Browserify is voor mijn project niet geschikt. Dit komt omdat een index.js en een script.js bijvoorbeeld heel veel verschillen. Mijn data is afkomstig uit een database en wordt op elke pagina geladen omdat de server niet runt in de browser, maar via node waardoor ik niet overal een apart script voor hoef aan te roepen.

Het is eigenlijk een soort converter die bestanden omzet.

#### APA Bronvermelding


Rollup. (z.d.). Rollup JS. Geraadpleegd op 21 maart 2021, van https://rollupjs.org/guide/en/

Browserify. (z.d.). Browserify. Geraadpleegd op 3 maart 2021, van http://browserify.org/

npm: dotenv. (2019a, oktober 16). Npm: Dotenv. https://www.npmjs.com/package/dotenv

Dulanga, C. (2021, 25 februari). Top 5 JavaScript Module Bundlers for 2021 - Better Programming. Medium. https://betterprogramming.pub/top-5-javascript-module-bundlers-for-2021-e6fe17657fb





