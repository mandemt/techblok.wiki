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


`this` verwijst namelijk naar hobbyLijst. Maar als ik dus this wil gebruiken op andere arrays, dan gebruik ik `bind()` 

ik kan namelijk met `bind(array)` een andere array kiezen voor dezelfde functie.

Een binding bestaat uit een scope. Er is een local en een global scope. Variabelen die worden gedeclareerd **in** een functie, zijn niet zichtbaar buiten de functie en bevatten dus een local scope. Je kunt deze dan ook niet uitroepen van buiten de functie. Variabelen die wel aangeroepen kunnen worden vanaf elke mogelijke plek in de code, vallen onder de global scope. Welke scopes wat kunnen 'zien' heet lexical scoping.


https://www.w3schools.com/js/js_scope.asp
https://eloquentjavascript.net/03_functions.html
