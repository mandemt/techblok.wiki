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


# Chapter summaries

Chapter 4: Datastructures: Objects and Arrays
Een boolean is een variabele met twee waarden. Deze kunnen zijn juist of onjuist.
Deze variabele is samen met nummers en een java string het begin van data structuren.
In het artikel wordt een code beschreven en het gaat over een persoon die af en toe in een eekhoorn verandert.
Hij wilt weten hoe het komt dat hij in een eekhoorn verandert dus hij houdt de data bij.
Hiervoor heeft hij een data structure nodig met daarin data sets: zo wil hij getallen 2,3,5,7 en 11 in een string stoppen maar dat levert problemen op. Echter heeft javascript een datatype voor getallen en dat is een array.
als je vraagt om de eerste waarde, vraag je om 0 en zo tel je door.

let listOfNumbers = [2,5,3,7,11]

length = hoeveel waarden erin zitten
max = hoogste waarde.
deze gaan over de property van een waarde. (eigenschap)

null en undefined hebben geen property.
property kan met een . of [x] gedaan worden.
namen doe je met brackets of een .
getallen doe je met een [1]

als je dus de lengte wilt weten van de array doe je gewoon
array.length of array[“length” ]
andere properties zijn bijvoorbeeld: toUpperCase of toLowerCase.
met push voeg je een waarde toe aan de array en met pop haal je er een weg. Je kiest zelf welke waarde.

Of hij een eekhoorn is doet hij met false of true. hij heeft ook events toegevoegd om te beschrijven wat hij doet. Als event heeft hij work, als description heeft hij work: “went to work”

met assign voeg je twee properties samen.

je kan met objects de property wel veranderen, met arrays niet.

in javacscript worden ook tabellen gemaakt.

de correlatie tussen boolean variabelen worden gemeten met het phi coefficient. Het meet de combinaties tussen de variabelen en ziet zo hoe vaak iets voorkomt.

Ook kies je met range(1,10) uit welke getallen er wordt gekozen.

Chapter 13: Javascript and the browser
javascript internet

De computer die data van de ene computer naar de andere stuurt, daarvan moet de ontvanger weten wat het is. Hoe hij het moet lezen en wat het betekent.
Een netwerk protocol geeft aan hoe de computer de data moet interpreteren.

HTTP protocol weet dus op welke manier hij het ontvangen bestand in de goede volgorde moet binnenhalen.
TCP moet openstaan voor de communicatie. Als hij dus niet luistert of wacht kan hij ook niets ontvangen. De luisteraars worden benoemd met een nummer, dat de port is zodat je kunt aanwijzen naar wie het gaat.

mensen op het internet luisteren op port 80 met als protocol HTTP.

Een link is gemaakt door een URL, dat is een uniform resource locator. Het bestaat uit een protocol, server en een pad. Het protocol is bijvoorbeeld HTTP. De server is waar op geluisterd wordt. Het pad is het document waar naar gevraagd wordt. Gebruikers hebben een IP adres en daar kan dan naar gevraagd of iets naar gestuurd worden.

Het HTML bestand is wat de server dan naar je toestuurd. De meeste sites hebben een modern HTML language dat wordt aangegeven in het HTML bestand met <!doctype html>
De opbouw van de site staat in het HTML bestand. De titels, de tekst, de links naar andere paths op dezelfde server of naar externe servers waar je dan heen gestuurd wordt. Iedere tag wordt weer afgesloten.

In HTML documenten worden ook scripts verwezen die iets kunnen doen dat wordt aangeroepen op de webpagina. Bijvoorbeeld een click functie waardoor er iets verandert bij het indrukken van een knop.

Er wordt gewaarschuwd over de gevaren van het internet. Als je iets download waarvan je niet weet wie het heeft gepubliceerd en wat het bestand doet. Gelukkig kunnen webpagina’ s niet kijken naar jouw bestanden. De code zit in een zandbak, omdat er geen gevaren zijn die buiten de zandbak vallen.

Veel browsers concurreren met elkaar. Internet Explorer was erg veel gebruikt en de features van websites waren vaak gericht op de bekendste browsers.

Chapter 14: The Document Object Model
DOM
Document Object Model is de afkorting, en je kunt het zien als een boom waaruit het HTML document uit bestaat.

De onderste tak (de boomstam) is de html pagina. deze bstaat uit een head en een body en mogelijk een footer, die allen los van elkaar staan. In de body zitten dan koppen h1 h2, etc.

De DOM module is niet gemaakt voor javascript. Wel voor XML en HTML.
Gelukkig kan je met javascript wel een childNodes property maken om dus te beschrijven hoe de hierarchie van het document werkt.

Je kunt met javascript alle attributen opvragen in javascript. Je vraagt bijvoorbeeld om ze uit de body te halen of een andere vertakking. Je kunt ook op naam of ID zoeken als er meer van dezelfde tags worden gebruikt in een nest.
De volgorde kan veranderen van de tags in javascript met insertBefore. Je geeft dan aan welke tags als eerste moeten worden weergegeven en hierdoor kan de volgorde helemaal veranderen. replaceChild is voor het vervangen van een child node.
Je kunt zelfs een nieuwe node maken met createTextNode.

De styling kan zelfs veranderd worden met een script. De styling attributen van elementen in een HTML bestand is bijvoorbeeld border of height. De hoogte kan je dan met console.log ook bekijken omdat dit veranderd bij het maken van een border. Je kunt het dan zo berekenen met een script.

In HTML word soms een woord gestyled met strong om aan te geven dat er extra nadruk gelegd moet worden op dit woord. Het woord is dikgedrukt, maar dit kan aangepast worden met CSS. De kleur van tekst wordt ook aangepast in HTML en kan worden opgevraagd in een script. Extra styling gebeurt dus met CSS.

Een querySelector is een methode om een specifiek element uit de HTML op te vragen en zo kun je ermee doorgaan in een functie / event.

De tijd van een animatie kun je verlengen of verkorten met javascript. Er komt veel wiskunde bij kijken als je waarden wilt aanpassen in HTML met javascript.



## APA

* freeCodeCamp.org. (2018, 7 november). What is Progressive Enhancement, and why it matters. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/Matuzovic, M. (2020, 28 april).
* The beauty of progressive enhancement. matuzo. https://www.matuzo.at/blog/beauty-of-progressive-enhancement/Tse, T. (2017, 15 februari). 
* What is Progressive Enhancement and Why Should You Care? Shopify. https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care?utm_source=Medium&utm_campaign=Third%20Party%20Publications&utm_medium=BL&utm_content=What%20is%20progressive%20enhancement%20and%20why%20should%20you%20care%3F 
 
* Interested how long is shadow on your land/garden? (z.d.). Shadow Calculator. Geraadpleegd op 9 maart 2021, van http://shadowcalculator.eu/#/lat/52.344377373060574/lng/4.904325000657219
