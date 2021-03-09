# Progressive enhancement findings

>Wat het is 

Met progressive enchancement kun je je site schrijven dat het door zo veel mogelijk apparaten ondersteund wordt, als je dat wilt.
Sommige apparaten ondersteunen geen javascript, en het schermformaat varieert vaak. 

Het belangrijkste is dat de site op ieder apparaat de kernfuncties en informatie als eerste weergeeft.
Extra elementen als een aside of een menu kan ingeklapt worden of worden weggelaten op kleinere schermen. 

De extra content verschilt dan per apparaat zodat er geen overweldigend gevoel ontstaat bij het openen van de site.

>Progresive enhancement zorgt voor een toegankelijkere ervaring en prestaties van de site


Dit komt omdat er minder gegevens worden opgevraagd door het device dat toch niet zichtbaar is op de telefoon. Ook kun je fonts aanpassen. Sommige fonts kosten namelijk meer tijd om in te laden, waardoor de gebruikservaring degradeert dus het is handig om een reserve font te hebben zodat de content tijdens het inladen wel zichtbaar is voor de gebruiker.

> Javascript + CSS

Je kunt objecten tevoorschijn laten komen en verdwijnen in css met:

```css

article p{

display:none;


}

.openen{
display:block;
}



```
De tekst in het artikel is standaard onzichtbaar volgens de css code. Maar als het article een class krijgt genaamd `"openen"`, dan verandert het property `display:none` in `display:block;` en verschijnt de tekst juist.

Om dit aan te roepen in javascript declareer je eerst het `article p` en er moet een knop zijn om het aan te roepen. en dat doe je zo:

```js
var artikelTekst = document.querySelector('body article p')
var aanRoepKnop = document.querySelector('body article button')

function verschijnen(){
    artikelTekst.classList.toggle('verschijnen')
}

aanRoepKnop.addEventListener('click', verschijnen)
```

met `function verschijnen(){` wordt bepaald dat het element `artikelTekst` een class krijgt. Als je op de knop klikt wisselt de class af. Hij gaat aan en weer uit bij twee keer klikken. Hierdoor kan je de tekst laten verdwijnen en verschijnen.

> Voorbeeld

Op shadowcalculator, een site van een API waarmee je de schaduw van een object kunt berekenen met google maps, maakt ook gebruik van progressive enhancement. 


Hier zie je de verkorte versie van de informatie over de zon.
![dicht](https://github.com/mandemt/techblok/blob/main/wiki/dicht.png)

Na het klikken op de drie puntjes opent het. Het .class van dit object is dan verandert.

![open](https://github.com/mandemt/techblok/blob/main/wiki/open.png)


## APA

* freeCodeCamp.org. (2018, 7 november). What is Progressive Enhancement, and why it matters. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/Matuzovic, M. (2020, 28 april).
* The beauty of progressive enhancement. matuzo. https://www.matuzo.at/blog/beauty-of-progressive-enhancement/Tse, T. (2017, 15 februari). 
* What is Progressive Enhancement and Why Should You Care? Shopify. https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care?utm_source=Medium&utm_campaign=Third%20Party%20Publications&utm_medium=BL&utm_content=What%20is%20progressive%20enhancement%20and%20why%20should%20you%20care%3F 
 
* Interested how long is shadow on your land/garden? (z.d.). Shadow Calculator. Geraadpleegd op 9 maart 2021, van http://shadowcalculator.eu/#/lat/52.344377373060574/lng/4.904325000657219
