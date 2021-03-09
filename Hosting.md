Ik probeer mijn site te hosten met heroku.

Ik vol de Getting Started methode, en de manier van stappen die verdeeld worden vind ik heel handig, omdat je een soort checklist hebt, zonder dat je ziet wat er daarna zou moeten komen. Hierdoor wordt alles in stappen verdeeld en heb je niet het idee dat je nog maar op een klein deel van het hele stappenplan zit. Een soort progressive enhancement.

Voor heroku moet ik een installer downloaden, het lukt mij niet om het via Terminal te doen, waarschijnlijk omdat ik dan brew nodig heb en dat is weer omslachtig als je het ook gewoon vanaf de schijf kan installeren.


Ik zet mijn git documenten in heroku door 

`git push heroku main`

te doen.
Daarna kan ik een server maken met 

`heroku create`

en ik moet in een config bestand genaamd `procfile` de regel `web: npm start` schrijven.

Ik hoopte dat dit in package.json kon via een script, maar dat kan niet.

Dan kies ik op welk web dyno ik mijn site wil zetten en doe ik `heroku open` om de server in de browser te openen.

Dan krijg ik dit:
![error](https://github.com/mandemt/techblok/blob/main/wiki/heroku%20error.png)

De log ziet er zo uit nadat ik `heroku logs` doe:

![heroku log](https://github.com/mandemt/techblok/blob/main/wiki/heroku%20log.png)

wordt vervolgd


## cloudno.de

Een andere hosting geprobeerd, omdat heroku steeds dezelfde error gaf en na 3 keer opnieuw installeren weet ik niet hoe ik het kan oplossen in een korte tijd voor de deadline. 

Voordat ik cloudno.de gebruikte, probeerde ik AWS, Amazon Web service, maar daar moet ik mijn adres invullen en ik wilde eerst iets anders proberen.

Cloudno.de installatie ging snel, daarna moest ik een SSH public key invullen. Ik heb deze opgevraagd via Terminal, zonder succes. Ik heb zelfs aan github de SSH code toegevoegd en daarna bij cloudno.de, maar het gaat boven mijn kennis om dit succesvol te laten verlopen, omdat ik steeds de melding krijg dat cloudno.de de key niet kan berekenen. Hierdoor is het mij nog steeds niet gelukt om het project te deployen.

https://docs.cloudno.de/quick-start-guide