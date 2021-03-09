Codeplan

![Codeplan](https://github.com/mandemt/techblok/blob/main/wiki/IMG_5208.jpg)
![Codeplan](https://github.com/mandemt/techblok/blob/main/wiki/IMG_5210.jpg)
# Chapter summaries

Chapter 15: Handling events
Als een programma wilt weten of een bepaalde toets wordt ingedrukt, moet het constant controleren wat de status is van die toets. Dat wordt als gevaarlijk gezien omdat de timing ook verkeerd kan gaan en de toets niet wordt geregistreerd.

Soms gaat het op een manier dat de ingedrukte toets wordt opgeslagen in een rij, en dat het programma zo nu en dan de rij bekijkt, en als daar een toets in staat, dat hij dat registreerd. Dit heet polling en wordt ook niet zo vaak gebruikt omdat je dan moet wachten totdat het programma heeft gekeken naar de rij.

Zo is er dus een andere manier die wel veel wordt gebruikt. Het programma ontvangt een signaal als er een event gebeurd. Je geeft specifiek aan in welk gedeelte van de code een eventListener wordt beschreven en als daar de aangegeven toets wordt gebruikt, ontvangt het programma een signaal.

De event die gebeurd kunnen verschillende dingen zijn, vaak is het click maar er zijn nog heel veel andere attributen.
Het event object is informatie over het event. Bijvoorbeeld welke knop ingedrukt is en waar dit opgeslagen is verschilt per event. Een event is een gebeurtenis, dus een soort voorwaarde wat er moet gebeuren om een functie aan te roepen.

De prioriteit (propagation) van events zijn als volgt:

Een eventlistener die op een parent tag luisteren, luisteren automatisch ook naar de events die gebeuren bij de child elementen en worden dus ook opgenomen.
Bij meerdere events, krijgt de handler met de meest specifieke selector voorrang.
De code kan ook geblokkeerd worden om te luisteren met stopPropagation.

Toetsen op het toetsenbord worden beschreven als keydown en keyup. Dit is wanneer een toets wordt ingedrukt en weer losgelaten. Dit kan elke toets zijn, net hoe je ze instelt. Dit geldt ook voor mousedown en mouseup. En natuurlijk kan je ook dblclick instellen.

Met touchscreen werkt het anders, omdat je de muis niet kan volgen aangezien je vinger niet constant op het scherm zit. Daar moet je rekening mee houden en kun je dus click gebruiken of touchstart wanneer het scherm wordt aangeraakt en touchmove en touchend wanneer de gebruiker het scherm weer loslaat zodat je toch zoveel mogelijk het touchscreen kunt registreren.

Scroll vents houden bij wanneer je scrollt, zo kun je zien waar de gebruiker zich bevindt op de pagina of je kan laten zien hoe ver de pagina nog doorloopt. Een focus en load event valt niet onder propagation.

Chapter 18: HTTP and Forms
HTTP en forms

HTTP staat voor Hypertext Transfer Protocol en het is een protocol om vanaf de client-side een aanvraag te sturen van bestanden aan de server.

De server antwoordt, of het bestand beschikbaar is of niet. Als het beschikbaar is, stuurt hij het opgevraagde bestand naar de gebruiker en als het niet zo is stuurt hij een code, zoals 404 (page not found).

HTTP requests voorbeelden zijn GET, DELETE, PUT, POST.

Dit zijn dingen die gevraagd worden aan de server.

GET vraagt een bron op.
DELETE verwijdert een bron
PUT maakt of vervangt een bron
POST stuurt informatie naar de server.

Als antwoord stuurt de server als eerste de HTTP versie, bijvoorbeeld 1.1 of 2. Daarna een code die begint met 2, 4 of 5 enzovoort. 2 is een succesvol verwerkte aanvraag. 4 is een aanvraag waarvan de bron niet gevonden kan worden en 5 is een error in de server. Dit helpt bij de probleemoplossing.

De aanvraag bevat ook een header, waarin staat welk soort bestand wordt opgevraagd en bijvoorbeeld wanneer en hoe groot het bestand is (aantal tekens).

De header kan ook in een response zitten en er moet in de vragende queue een IP adres zitten zodat de informatie naar de juiste computer wordt gestuurd.

De HTTP request kan je in een form zetten in de html pagina. Als je GET in een form doet als method, dan wordt na het versturen van het formulier een nieuwe pagina opgevraagd en de informatie wordt een query aan het einde van een URL. De query begint met een ?.
In de query worden sommige leestekens vervangen. Een vraagteken IN de query, wordt %3F.

Als de method GET wordt vervangen door POST, wordt de informatie in het formulier geen query aan het einde van het formulier, maar wordt het in de request body gezet. Onder de informatie over welk bestand en de grootte, komt het dus te staan.

Met fetch kan je met javascript request sturen. Je kunt informatie opvragen uit de HTTP header. Als er bij de URL geen http: voorstaat, wordt het gezien als een relatief bestand in dezelfde map en als het er wel staat, als een andere site.