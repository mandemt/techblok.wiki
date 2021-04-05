
## Katacoda
### Commands:

>$ git init

Maak een repository in de map waar je je bevindt

>$ git status

Kijken of er nog bestanden verwerkt moeten worden.

>$ git add .

Alle reeds bewerkte bestanden naar de staging state omzetten.

>$ git commit -m "opmerking"

De staged file committen

## Commit message

De opmerking (commit message) moet een goede inhoud bevatten.

Je moet doorgeven aan de ontwikkelaars die je project bekijken wat je hebt aangepast in je nieuwste versie. 

Het is handig om in ieder geval met drie dingen rekening te houden tijdens het schrijven van je commit message.

* Stijl
* Content
* Metadata

>Stijl

Gebruik interpunctie en hoofdletters zodat duidelijk is waar je zin begint en waar eindigt. Zo zie je meteen waar je moet kijken om de bewerkingen te kunnen zien.

>Content

Wat er in de commit message **moet** staan, en wat niet.

> Metadata

Geef alle bewerkingen een identiek label, zodat je eenvoudig kunt terughalen wat er veranderd is.


Chris Beams heeft zeven regels bedacht voor het maken van een commit message.

* De beschrijving en de aanpassing in het kort scheid je van elkaar met een enter.
* Maximaal 50 tekens
* Hoofdletter in de titel van je aanpassing
* Geen punten gebruiken aan het einde van je zin
* Spreek in gebiedende wijs
* Enter na 72 tekens.
* Vertel wat je hebt aangepast en waarom.

> Branches

Voor A2 zijn branches aangeraden. Dit zijn onderdelen van je repository die niet definitief zijn. Zo kan iedereen bijvoorbeeld in een eigen branch werken of per functie in een branch. Om van branch te wisselen in de terminal doe je `git checkout <branchnaam>` en alles wat je dan bewerkt en pusht gaat naar die branch toe.

De main branch wordt gezien als de juiste code. Dus het is belangrijk om daar de code in te zetten die werkt zonder errors. Deze code wordt gekopieerd naar de andere branches waardoor iedereen met de juiste code werkt.

Verder wordt het samenvoegen van branches mergen genoemd. Bij een merge komen ook merge conflicts voor, dat zijn veranderingen die in twee verschillende bestanden net anders zijn gedefineerd of benoemd. Dit kan je handmatig goed/ afkeuren en dan pas naar de main branch sturen.

Je kunt op je eigen repository instellen dat niet zomaar iedereen iets kan mergen naar de main branch, bijvoorbeeld dat er goedkeuring nodig is. De rolverdeling op github is vrij uitgebreid om te zorgen dat niet iedereen dezelfde macht heeft.


#### APA Bronvermelding

🔥 Slater your git add and git commit into a single command: In your terminal, run : Then just git ac “commit message”. (z.d.). Wes Bos. Geraadpleegd op 1 maart 2021, van https://wesbos.com/tip/slater-your-git-add-and-git-commit/

Git - git-commit Documentation. (z.d.). Git. Geraadpleegd op 5 april 2021, van https://git-scm.com/docs/git-commit

