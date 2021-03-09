## Scope en context

Met de functie `bind()` kan je zorgen dat je met `this.naam` een juiste output krijgt.

```js

var knop = document.querySelector('body button');
var hobbyLijst = {
    hobby: "schaken"}

    function welkeHobby (){
        console.log(this.hobby);
    }
knop.addEventListener('click',welkeHobby);
    

```

In de console staat nu: schaken


`this` (context) verwijst namelijk naar hobbyLijst. `this` verwijst naar elke gedeclareerde variabele, als het maar in de juiste functie staat. Maar als ik dus this wil gebruiken op andere arrays, dan gebruik ik `bind()` 

ik kan namelijk met `bind(array)` een andere array kiezen voor dezelfde functie.

Een binding bestaat uit een scope. Er is een local en een global scope. Variabelen die worden gedeclareerd **in** een functie, zijn niet zichtbaar buiten de functie en bevatten dus een local scope. Je kunt deze dan ook niet uitroepen van buiten de functie. Variabelen die wel aangeroepen kunnen worden vanaf elke mogelijke plek in de code, vallen onder de global scope. Welke scopes wat kunnen 'zien' heet lexical scoping.

```js
let boundFunc = func.bind(thisArg[, arg1[, arg2[, ...argN]]])

```

Hierin worden de variabelen arg1, thisArg, arg2 allemaal samengevoegd en zal `this` dus naar beiden verwijzen.


https://www.w3schools.com/js/js_scope.asp
https://eloquentjavascript.net/03_functions.html
