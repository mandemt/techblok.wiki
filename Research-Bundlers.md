## Rollup.js

De bundler die ik installeer is rollup.js. 

Deze module splits noderdelen uit code op, om het duidelijker te volgen en het makkelijker maakt om fouten op te lossen. 

Ik installeer het met dit command:

`npm install --global rollup`

Daarna converteer ik mijn index.js naar bundle.js, waarin de code word omgezet in een bundle.

Dat gebeurt met dit command:

`rollup --format=cjs --file=bundle.js -- index.js
`
Bij mij verandert er nog weinig aan de code, omdat ik nog geen complexe code heb in dit stadium van backend.