# Huiswerk voor 8 februari

## Samenvatting artikelen octocat:
>## [H1 - Pro git online book](https://git-scm.com/book/en/v2)


Version control is een systeem om het verleden van je bestand op te nemen.
Met een VCS - Version Control System kun je bestanden herstellen.
Bestanden kun je constant kopiëren naar een nadere map, maar het is dus beter om het te doen met een VCS.

**Local version control**

RCS sloeg alleen de verschillen in een bestand op van de voorgaande versies. De patch sets.

**Centralized version control system**

Hiermee kunnen andere developers ook deelnemen aan het bekijken en/of bewerken van een bestand.
Echter zal bij een server storing het bestand niet meer te bereiken zijn.


**Distributed version control system**

DVCS is onder andere git. Het maakt een volledige kloon van de repository van beide computers die deelnemen aan de ontwikkeling, inclusief de volledige geschiedenis.
Hierdoor kun je altijd samenwerken, ook als een computer uitgaat.

>## [H2 - History of git](https://git-scm.com/book/en/v2)

2005: DVCS, bitkeeper en Linus Kernel gingen uit elkaar. Linux ontwikkelde iets nieuws waarvan hun doel was dat het snel zou zijn, simpel en paralelle branches werden onderhouden, zoals nu in deze repository /techblok een andere branch: readme-changes is. 

>## [H3- What is git](https://git-scm.com/book/en/v2)

Git is een VCS die op een andere manier 'nadenkt' over de informatie De meeste VCS denken als delta based control. Alles dat niet bewerkt wordt in de volgende patch, wordt ook niet opnieuw opgeslagen. Wordt het wel bewerkt, dan komt er een driehoek voor de versie te staan en het versienummer van dat onderdeel. Github slaat de informatie op als snapshots. Wanneer één bestand wordt bewerkt, worden andere meegekloond als de laatste bewerkte versie van dat bestand. Hierdoor wordt alles opgeslagen. Op git is ook het grootste deel op de lokale schijf opgeslagen, hierdoor kun je altijd werken en is er haast geen latency. Git kan ook elke verandering zien en terughalen, als er grote problemen ontstaan bij het opslaan van de nieuwe versie.
Alles wordt opgeslagen, en kan haast niet verloren raken.

Git heeft 3 states, modify - stage - commit.
modify is niet gecommitte informatie, stage is klaargemaakt voor de volgende versie en commit is volledig opgeslagen.
***

>## [Artikel Starting an open source project](https://opensource.guide/starting-a-project/)

Bestanden met een open source license betekent in het kort dat iedereen alles met je project mag doen. 
De reden om deze licentie te kiezen is om transparantie te geven over je project, of om samen te werken met anderen.

Vaak zijn bestanden met een open source license gratis.

In een open source zet je een license, een readme, de guidelines (hoe mag je deelnemen) en een code of conduct. Dit is hoe je verwacht van de deelnemers dat ze zich gaan gedragen.
In de readme zet je wat je project doet, waarom het nuttig is, hoe je begint en waar je terecht kunt voor hulp.

>## [Artikel - A designers guide to terminal](https://react.design/terminal)
 Je kunt zelf het ontwerp van de terminal kiezen hoe je bepaalde variabelen weergeeft in bijvoorbeeld kleur.
Ik heb zelf deze voorlopige layout gekozen omdat het simpel is en een rustige kleurcontrast heeft.
![nieuw thema](https://github.com/mandemt/techblok/blob/main/wiki/Schermafbeelding%202021-03-07%20om%2017.37.44.png)
Er zijn ook veel commands
* pwd - waar ben ik 
* ls - list
* cd - change directory (cd .. - bovenliggende map)
* mv - move file
* touch - maak bestand
* mkdir - maak map
* rm - remove
* open
* / root dir
* ~ user dir
* . current dir

#### APA Bronvermelding

Starting an Open Source Project. (z.d.). Open Source Guides. Geraadpleegd op 5 april 2021, van https://opensource.guide/starting-a-project/

Git - Book. (z.d.). Git Book. Geraadpleegd op 1 maart 2021, van https://git-scm.com/book/en/v2

A Designer’s Guide to the Terminal. (z.d.). React for Design. Geraadpleegd op 5 april 2021, van https://react.design/terminal

