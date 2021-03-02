## Includes
#### Wat het doet

Het vraagt in een .pug layout om een ander vereist document dat hier ook bij hoort.

#### Gebruik

Als je in een .pug document de volgende regel zet

`include includes/head.pug`

Wordt de layout uit het bestand head.pug gebruik in het bestand waar je de regel in hebt gezet. Zo hoef je niet steeds alles opnieuw in te voeren als je dezelfde styling/layout wilt gebruiken.

## Conditionals

#### Wat het doet

Dingen als `if` statements die je kunt toevoegen aan je .pug layout.

#### Gebruik

Zelfde gebruik als javascript conditions.

## Mixins

#### Wat het doet

Het geeft de kans om meerdere html-blokken snel te gebruiken zodat je niet alles opnieuw hoeft te schrijven.
Mixins kan ook namen uit javascript gebruiken, zoals uit een array.
#### Gebruik

`mixin _naam_`

`ul`

`li tom`

`li piet`

`li hans`

`+naam` herhaalt de lijst met _naam_ 

`+naam`





Bron: [https://pugjs.org/language/includes.html](https://pugjs.org/language/includes.html)

k