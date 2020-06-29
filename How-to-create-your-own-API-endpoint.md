## Wat is een API
Een API maakt het mogelijk om verbinding te leggen met een andere applicatie. Via deze manier kan je data opvragen, versturen, verwijderen of wijzigen binnen een andere applicatie. Je hebt verschillende mogelijkheden om een API aan te roepen:
- POST (maak een nieuw iets aan met bepaalde data)
- GET (verkrijg data)
- PUT (maak of vervang een bepaald element)
- PATCH (update een element of pas dit aan)
- DELETE (verwijder een element)

## Express
Voor dit voorbeeld zal ik gebruik maken van het [Express framework](http://expressjs.com/). Express is het meest populaire Node framework. Een aantal functionaliteiten van Express zijn:
- Het aanmaken van routes binnen je applicatie
- Via Express kan je gebruik maken met view rendering templates zoals EJS of Pug om zo pagina's met data te serveren.
- Het instellen van een bepaalde port die nodig is om connectie te leggen met je applicatie.  
- Het toevoegen van middleware tijdens requests.

Voor het maken van de API komt het eerste punt goed van pas.

## De API

Voor het aanmaken van een API, gebruik ik in dit voorbeeld een object met data wat via de API opgevraagd moet kunnen worden, later kan je dit natuurlijk veranderen met bijvoorbeeld data uit een database. Voor het voorbeeld zal ik het volgende object gebruiken:
```js
const myPerson = {
    age: '19',
    name: 'Giovanni',
    city: 'Amersfoort'
}
```

Om te beginnen moet er een server op de back-end worden aangemaakt, dit gaat via de volgende stappen:
```
1. Create a folder
2. npm init
3. npm install express
```
Vervolgens maak je een server.js aan in deze map en zorg je dat Express wordt geïmporteerd. 
```js
const express = require('express')
const app = express()

```
