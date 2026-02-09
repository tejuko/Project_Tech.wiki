# Project Tech 2025/2026
## Week 1
**Maandag**
Vandaag was de kickoff van het project. Met toelichting over de eindopdracht, het rooster en de werkwijze. We hebben de opdracht gekregen om de Kennisbank te bestuderen van hoofdstuk 1 t/m 4, de kennisbank is hier te vinden: [Link Kennisbank](https://bnieskens.notion.site/Kennisbank-6aacb7846e5a4cd790950905e1adedde)
Deze hoofdstukken gaan over variabelen, datatypes, Logica en Arrays. Verder moeten we op Scrimba de opdrachten P001 tot P008 te maken. Dit is de link naar Scrimba: [Link Scrimba](https://v1.scrimba.com/playlist/pKVWv5BUB)

Voor de opdrachten heb ik w3schools gebruikt.
* PT 001: [JavaScript Variables](https://www.w3schools.com/js/js_variables.asp)
* PT 002: [JavaScript Scope](https://www.w3schools.com/js/js_scope.asp)
* PT 003: [JavaScript ](url)
* PT 004: [JavaScript ](url)
* PT 005: [JavaScript ](url)
* PT 006: [JavaScript ](url)
* PT 007: [JavaScript ](url)
* PT 008: [JavaScript Loops](https://www.w3schools.com/js/js_loops.asp)
* PT 009: [JavaScript ](url)
***
**Dinsdag**
Tijdens de eerste les kregen we meer uitleg over javascript en gingen we gezamelijk door een aantal opdrachten heen.

Tijdens de tweede les werd meer verteld over API's en welke soorten er zijn. We kunnen Browser Web API, of een Online Data API gebruiken voor dit project. [Chess.com API](https://www.chess.com/news/view/published-data-api) dit is een voorbeeld van een Web API, deze word aangesproken door Fetch. Hier is een lijst met public APIs die je kunt gebruiken: [API's](https://github.com/public-apis/public-apis) Meer over JSON, JSON is een indeling voor data die gemakkelijk te lezen en te schrijven is voor zowel mensen als machines. Hier een voorbeeld: <br>
{<br>
"naam": "Tess",<br>
"leeftijd": 23,<br>
"locatie": "Amsterdam",<br>
}<br>
Zoals je dus kunt zien, erg duidelijk en overzichtelijk. Dit zijn een paar API's die mij leuk lijken tot nu toe, ik zet ze hieronder:<br>
* [Rick & Morty API](https://rickandmortyapi.com/)
* [Magic the Gathering](https://magicthegathering.io/)
* [Meme maker](https://mememaker.github.io/API/)

Verder heb ik vandaag alle oefeningen op Scrimba afgemaakt.
***
**Donderdag**
Meer leren over commando's, zie lesmateriaal HTML en CLI. Dit moet ik nog even doornemen. Verder gaan we leren over Node.js en NPM, zie ook lesmateriaal Node.js en NPM op DLO. Ik heb tijdens de les van alles geïnstalleerd, Nodemon, node.js en express. npm init maakt een package.json. In de tweede les gingen we het meer over routes hebben. Client, Server, Database. We moesten nu onze express server uitbreiden, dit is wat ik heb gedaan: 
De Express-server maakt nu gebruik van routing om verschillende pagina’s te serveren. Static bestanden zoals CSS en afbeeldingen worden geserveerd via express.static. Met route parameters kan dynamische content worden opgehaald. POST-requests worden verwerkt met middleware en onbekende routes geven een 404-error. De req-parameter bevat informatie over het verzoek van de gebruiker en res wordt gebruikt om een antwoord terug te sturen. Na het inloggen wordt de gebruiker doorgestuurd naar zijn persoonlijke profielpagina met behulp van res.redirect(). De route parameter bevat de gebruikersnaam, waardoor dynamische profielpagina’s mogelijk zijn. <br>
| requests /responds | routes |
| --- | --- |
| req.params.username   // uit /profile/:username | / → homepage |
| req.body.username     // uit login form (POST) | /about → about pagina |
| req.method            // GET of POST | /login → login form |
| req.url               // de opgevraagde URL | login submit → POST request |
| res.send()        // stuurt tekst | /profile/jan → route parameter |
| res.sendFile()    // stuurt HTML bestand | /ietsdatnietbestaat → 404 error |
| res.status(404)   // zet HTTP status | --- |

##Week 2
**Maandag**
De les begon met uitleg over Git, hier weet ik wel al veel over en toevallig had ik alles van de Github Basics al gedaan dus dat was fijn, alleen wist ik nog niet veel over .gitignore. Dus daar heb ik aan gewerkt, en momenteel bezit mijn bestand dus een .gitignore file die de node-modules negeert. Ook heb ik een nieuwe Wiki pagina aangemaakt om daarin later de uitleg van mijn code in bij te houden, of meer informatie over de code. Zodat alles overzichtelijk blijft. Verder is [GitHub Docs](https://docs.github.com/en) een goede plek om meer informatie te vinden over GitHub en hoe bepaalde dingen werken.