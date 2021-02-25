# Huiswerk voor 8 februari

### Samenvatting artikelen octocat:
> H1 - Pro git online book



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

> 1.2 History of git

2005: DVCS, bitkeeper en Linus Kernel gingen uit elkaar. Linux ontwikkelde iets nieuws waarvan hun doel was dat het snel zou zijn, simpel en paralelle branches werden onderhouden, zoals nu in deze repository /techblok een andere branch: readme-changes is. 

> 1.3 What is git

Git is een VCS die op een andere manier 'nadenkt' over de informatie De meeste VCS denken als delta based control. Alles dat niet bewerkt wordt in de volgende patch, wordt ook niet opnieuw opgeslagen. Wordt het wel bewerkt, dan komt er een driehoek voor de versie te staan en het versienummer van dat onderdeel. Github slaat de informatie op als snapshots. Wanneer één bestand wordt bewerkt, worden andere meegekloond als de laatste bewerkte versie van dat bestand. Hierdoor wordt alles opgeslagen. Op git is ook het grootste deel op de lokale schijf opgeslagen, hierdoor kun je altijd werken en is er haast geen latency. Git kan ook elke verandering zien en terughalen, als er grote problemen ontstaan bij het opslaan van de nieuwe versie.
Alles wordt opgeslagen, en kan haast niet verloren raken.

Git heeft 3 states, modify - stage - commit.
modify is niet gecommitte informatie, stage is klaargemaakt voor de volgende versie en commit is volledig opgeslagen.
***
