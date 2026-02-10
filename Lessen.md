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

**Dinsdag**
We begonnen met het doornemen van de termen uit week 1, Node, Nodemon, Express, Markdown, Npm, Npm.js, Npmjs.com, Npm init, Npm install <br>
* **Node:** Node.js is een open-source, cross-platform JavaScript-runtimeomgeving waarmee ontwikkelaars JavaScript-code buiten een webbrowser kunnen uitvoeren, voornamelijk voor het bouwen van snelle, schaalbare netwerktoepassingen aan de serverzijde. Het is gebouwd op de V8 JavaScript-engine van Chrome en maakt gebruik van een niet-blokkerend I/O-model, wat het ideaal maakt voor real-time applicaties. 
* **Nodemon:** Nodemon is een ontwikkeltool voor Node.js die automatisch je applicatie herstart wanneer er bestandswijzigingen worden gedetecteerd. Het is een "wrapper" voor het node-commando, waardoor je niet telkens handmatig de server hoeft te stoppen en starten tijdens het programmeren. Het versnelt de ontwikkelcyclus en vereist geen codeaanpassingen.
* **Express:** Express.js is een minimalistisch, flexibel en populair webframework voor [Node.js](https://nodejs.org/en), ontworpen om snel server-side webapplicaties en API's te bouwen. Het biedt een dunne laag met essentiële functies—zoals routing, HTTP-helpers en middleware—zonder de mogelijkheden van Node.js te verbergen, waardoor het ideaal is voor het ontwikkelen van schaalbare backend-logica.
* **Markdown:** Markdown is een lichte opmaaktaal, in 2004 gecreëerd door John Gruber, waarmee je platte tekst kunt opmaken met eenvoudige symbolen (zoals * en #). Het is ontworpen voor leesbaarheid en converteert gemakkelijk naar HTML. Het wordt veel gebruikt voor documentatie, notities en webcontent, omdat het schrijven sneller gaat dan met opmaakknoppen. 
* **Npm:** NPM (Node Package Manager) is de standaard pakketbeheerder en 's werelds grootste software-register voor de JavaScript-runtimeomgeving Node.js. Het stelt ontwikkelaars in staat om eenvoudig herbruikbare JavaScript-codebibliotheken (pakketten) te installeren, beheren en delen, wat het ontwikkelproces versnelt. 
* **Npm init:** npm init is een opdrachtregelopdracht (CLI) die wordt gebruikt om een nieuw Node.js-project te initialiseren door een [package.json]-bestand aan te maken. Het stelt vragen over projectdetails zoals naam, versie en beschrijving, en configureert de basisinstellingen voor het beheer van pakketafhankelijkheden.
* **Git:** Git is een gedistribueerd versiebeheersysteem voor het bijhouden van wijzigingen in bestanden (vooral broncode), waardoor ontwikkelaars efficiënt kunnen samenwerken, wijzigingen kunnen beheren en eerdere versies kunnen herstellen, met nadruk op snelheid, integriteit en flexibiliteit. Het stelt teams in staat om parallel aan code te werken zonder elkaar in de weg te zitten en biedt een volledige geschiedenis van alle veranderingen.
* **GitHub:** GitHub is een enorm populair online platform dat programmeurs en ontwikkelaars gebruiken om softwarecode op te slaan, te beheren en met anderen samen te werken. Het is gebouwd rond Git, een versiebeheersysteem, waardoor het de standaardplek is voor miljoenen ontwikkelaars om aan open-source projecten en professionele software te werken.
* **Verschil Git en GitHub:** Git is een lokale, open-source versiebeheersoftware die wijzigingen in code bijhoudt op je eigen computer. GitHub is een op de cloud gebaseerd platform dat Git-repositories host en samenwerking mogelijk maakt via tools zoals pull requests en issue-tracking. Je hebt GitHub niet nodig om Git te gebruiken, maar wel Git om GitHub te gebruiken.