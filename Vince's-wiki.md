# Gekozen API voor ons concept
Eerder heb ik onderzoek gedaan naar een relevante API voor ons concept. Ik moest er op letten dat dit geen sql bestand was maar JsON. 
De api die we gevonden hebben komt van de site https://rapidapi.com. De gekozen API heet **Beer**.

# Views
We zijn er enigszins over uit hoe de app er uit gaat zien. Dit betekend dat ik kan beginnen met het coderen van de front end. 
Om te starten zal ik views creëren. Deze keuze maak ik omdat dit makkelijk aan te passen valt mochten er nieuwe keuzes gemaakt worden in styling etc. 
Ik heb deze [video](https://www.youtube.com/watch?v=f3uCSh6LIY0) gebruikt om een navigatie te maken. Omdat het mobile first is is deze in de footer geplaatst, ik moet nog even navragen of dit best practice is. 

# Week 11

## lo-fi prototypes
Om een feel te krijgen van hoe de app eruit gaat zien en welke features op welke pagina komen heb ik wat lo-fi schermen gemaakt. 

![image](https://github.com/user-attachments/assets/147905d9-13b2-45ba-8655-c6826faece9b)


## Styleguide
Om te gaan ontwerpen vanuit lo-fi prototypes had ik een style guide nodig om mijn keuzes in lettertype en kleur te maken. Deze heb ik ontworpen en zal tijdens het ontwerpen hoogstwaarschijnlijk nog geïtereerd worden. 

![image](https://github.com/user-attachments/assets/a4976f2c-1fb7-4208-95e4-38c51abc479b)

# Start van ontwerp
Nu de stijl duidelijk was kon ik gaan beginnen met het ontwerpen van de home pagina. Het grootste deel van het werk bestaat uit het manipuleren van divs en het correct plaatsen met css. Als ik de css en html rond heb wil ik gaan starten met css.

De eerste itteratie van het home & quiz selectie scherm zien er zo uit:

<img width="379" alt="Screenshot 2025-03-17 at 15 23 17" src="https://github.com/user-attachments/assets/a17f1c3f-6923-42f2-9f67-6d5888517708" />

<img width="378" alt="Screenshot 2025-03-17 at 15 22 10" src="https://github.com/user-attachments/assets/5ca18985-0469-449b-804b-1943b5198abb" />

# week 12

## Stijl mooi maken
Ik deed nu een poging om een eigen stijl toe te passen met eigen kleurenpallet etc, maar dit ziet er niet erg profesioneel uit. Ik ga voor een betere bestaande stijl refereren naar de app Untappd, zodat ik niet opnieuw het wiel hoef uit te vinden.

**Hier zijn wat stijl impressies van untappd.**
![image](https://github.com/user-attachments/assets/c414e346-6195-4435-a6dd-99c804031f05)

## Planning week 12
Ik wil de quiz pagina maken met views. Hiervoor zal ik de Vraag dynamisch moeten maken en het formulier van antwoorden.

## Style update
Ik heb besloten te gaan voor een meer minimalistisch pallet, wat vooral grijs en wit gebruikt.
![Frame 2](https://github.com/user-attachments/assets/e50875e6-8939-4461-85ea-4a8662e86a95)


## Navigatie
Ik heb dmv <a> tags van de afbeeldingen in de footer links gemaakt met de bijhoorde ejs locaties. Daarnaast heb ik met een css trucje de footer weten laten hoveren boven de main content, wat het een speelse look geeft
<img width="378" alt="Screenshot 2025-03-19 at 11 39 44" src="https://github.com/user-attachments/assets/936f7da7-0501-4f9f-8ffa-8e57a322e9c6" />

## Profiel pagina
In de profiel pagina komt het werk van de backenders te staan; het formulier wat een gebruiker naar de database aanmaakt. Voor de styling hiervoor ga ik wat inspiratie opdoen van een aantal willekeurige apps. 
**Hieronder zal ik de screenshots neerzetten.**

![Profiel inspiratie](https://github.com/user-attachments/assets/1e203c2d-61ea-4a73-90be-49a56fd2eef1)

### lo-fi wireframe & eindresultaat in code profiel pagina
![Frame 3](https://github.com/user-attachments/assets/4b048636-9654-4e3f-a2e1-2d493b588250)

## Tussentijdse feedback
Ik vroeg om wat tussentijdse feedback van Berry. De aandachtspunten die ik kreeg gingen om styling;

**feedback:**
* -Grijs veranderen in wit
* -buttons kleurveranderen
* -achtergrond plaatje te chaotisch
* -Kijk naar speciaalbier als inspo
* -Maak visuele hierachie sterk

Op basis van deze feedback heb ik besloten een tweede iteratie te maken van mijn styleguide en op basis daarvan mijn css aan te passen.

### Bier labels als inspiratie
![image](https://github.com/user-attachments/assets/f52af94b-a3d9-4d00-8559-6c1809676b88)

# Week 13
## Feedbackvragen; 
### 1
-Is dit scherm een verbetering ten opzichte van het vorige ontwerp?
![image](https://github.com/user-attachments/assets/baccab8b-2152-4412-8e94-f40b161ec1c9)

### 2
-Bepaalde delen van de css zijn gegenereerd. Deze gegenereerde code maakt veel gebruik van classes. Wordt er nog afgerekend op het gebruiken van specifieke css selectoren? Voorbeeld: 
### Mijn code
`.quiz .answer-option{
    background-color: rgb(226, 226, 226);
    margin-bottom: 1rem;
    border-radius: 10px;
}`

### Gegeneerde code
`.quiz div:first-child div:last-child button{`
    `background-color: white;`
`}`

### 3
-Wat is in dit geval meer waard; een interessant lettertype of een goed leesbaar lettertype?
![image](https://github.com/user-attachments/assets/bdb39970-d80c-46a8-9e27-565557d3842a)

### ontvangen feedback
-Het scherm ziet er een stuk proffesioneler uit. De footer was nog een onderwerp van debat dus daar ga ik wat variaties voor maken. Qua lettertype viel het meest rechter voorbeeld het beste in de smaak, vanuit een hierachisch perfectief.

### Planning week 13
-De views voor de quiz beschikbaar maken
-Een logo maken
-Definitieve keuzes maken in stijl, en de drie hoofd pagina's maken
-Keuze maken over de look van de navigatie

## Navigatie stijlkeuzes 
Na aanleiding van gekregen feedback ben ik opnieuw gaan kijken naar het design van de navigatie in de footer. 
**Iteraties**
![image](https://github.com/user-attachments/assets/8268bd06-5055-4265-acff-ce0e6e9cddff)
Na overleg met mijn team besloot ik te gaan voor het middelste ontwerp. Dit vonden we visueel het sterkste er uit zien qua contrast en helderheid van functie.

## quiz views
Mijn team wou graag aan de slag met de quiz views, dus is het voor mij prioriteit om aan de slag te gaan met deze schermen zodat zij ervoor kunnen zorgen dat de schermen dynamisch zijn. 

Het blijkt dat het best moeilijk is een dynamisch formulier op de frontend klaar te zetten zonder hiervoor backend werk te doen. Dus ga ik in mongoDB een array voor de vragen maken.

## Hi-Fi footer(navigatie)
Ik probeerde dit effect voor elkaar te krijgen met javascript. Ik dacht als ik een class genaamd "active" maak, deze met js bij het klikken op de <a> tag zet het het gewenenste effect zou moeten opleveren. Het probleem was dat bij het klikken javascript elke manier ingeladen word dus de class bleef niet op active zitten. 
### Dit was mijn Code; 
`document.addEventListener('DOMContentLoaded', function() {`
    `const footerLinks = document.querySelectorAll('.footer-link');   `
    `footerLinks.forEach(link => {`
        `link.addEventListener('click', function(event) {`
            `footerLinks.forEach(l => {`
                `l.classList.remove('active');`
            `});`
            `this.classList.add('active');`
            `this.querySelector('img').src = this.getAttribute('data-active-image');`
            `footerLinks.forEach(l => {`
                `if (l !== this) {`
                    `l.querySelector('img').src = l.getAttribute('data-inactive-image');`
                `}`
            `});`

        `});`
    `});`
`});`



Na feedback te hebben gevraagd werd mij aangeraden "currentPath" te gebruiken. Dit heb ik onderzocht en [perplexity AI](https://www.perplexity.ai/) gebruikt.
### Dit was de code die ik kreeg;
`app.get('*', (req, res, next) => {`
  `res.locals.currentPath = req.path;`
  `next();`
`});`

`<ul class="nav" id="nav">`
  `<li class="<%= currentPath === '/' ? 'active' : '' %>"><a href="/">Home</a></li>`
  `<li class="<%= currentPath === '/about' ? 'active' : '' %>"><a href="/about">About</a></li>`
  `<li class="<%= currentPath === '/contact' ? 'active' : '' %>"><a href="/contact">Contact</a></li>`
`</ul>`

### Toepassing code
Het is me uiteindelijk gelukt deze code toe te passen op mijn code en ook on click een image te veranderen. 

## Feedback van andere teams
Ronde 1
***
* Gebruiker zelf posten
* comments 

Ronde 2
***
* Titel meer ruimte
* is settings nodig
* bookmark onder profiel (animeer naar acoount)
* kijken naar kleur heart

# Hi-Fi ontwerp in html & css.
Dit zijn de schermen voor mijn Hi-Fi ontwerp. Links is het Figma ontwerp en rechts is het gecodeerde eindresultaat.
![image](https://github.com/user-attachments/assets/1662b3ad-79e2-422a-9b5a-170bafa09c0c)

Nu dat ik het hoofdontwerp gedaan heb zijn er nog een aantal dingen die ik wil doen voor de deadline.
* Afbeeldingen en titels dynamisch maken.
* animaties maken waar relevant
* Css opschonen (prettier) 
* Ejs linter configureren.

# Week 14
## Feed pagina dynamisch maken
Ik wil graag de feed pagina vullen met dynamische content. Hiervoor wil ik ejs functies gebruiken om te laden vanuit een database. Ik ga vragen aan Berry of dit een taak voor mij is of iets wat ik zou moeten overlaten aan de backenders.
***
Het is mogelijk voor mij om te doen, maar na wat onderzoek te doen zou ik hiervoor ook veel back-end kennis nodig hebben, zoals de werking van mongoDB

## Animaties
Om duidelijk te maken waar de biertjes die je bookmarked worden opgeslagen, wil ik een animatie maken van een bookmark die naar de profielpagina gaat. 
***
Ik heb er nu voor gezorgd dat als je op de bookmark klikt deze goud kleurt en beweegt naar het profiel logo dmv een animatie. Het probleem waar ik nu tegen aan loop is dat ik niet weet hoe ik de class kan ontdoen bij een tweede click op de bookmark. Mijn logica was een else if statement die checked of de class voor een fill erop staat en zo ja de class fill vervangt door een regular. Ik moet even uitvogelen hoe ik deze logica kan toepassen.

## Quiz pagina
Thijs heeft een groot gedeelte van de javascript voor de quizpagina werkende gemaakt. We hebben nu de mogelijkheid om vragen te beantwoorden en op basis hiervan een biertje te koppelen aan de antwoorden. Nu is het aan mij om dit te **stylen** en **gebruiksvriendelijk** te maken.
***
1. Als eerste heb ik wat basis styling toegevoegd aan de elementen en de huisstijl toegepast
2. Daarna heb ik een index aan de javascript toegevoegd om op basis hiervan de quiz antwoorden met a, b, c etc te labelen.
3. Als volgede stap om de gebruikers ervaring te verbeteren heb ik de index van de huidige quizvraag toegevoegd.
4. Vervolgens ben ik gaan kijken naar hoe ik een bierglas kan ontwikkelen in css dat langzaam gevuld wordt naarmate de stappen vorderen.

## Animatie van gevuld bierglas.
Dit is iets wat we graag in ons product wouden en ik ook graag tijd aan wou besteden. Het idee was om per stap het glas langzaam aan meer te vullen, wat voor de gebruiker zou werken als een soort progressie bar.

### Werking
Eerder had ik elke vraag een index nummer gegeven. Op basis van dit indexnummer krijgt het glas, gemaakt van css divjes, een bepaalde class toegewezen. Elke class veranderd de "height" "property", zodat het lijkt dat het glass geleidelijk voller wordt.

## Detailpagina gekozen biertje
Als de quiz af is gerond en er een gepast biertje is gevonden moet dit visueel netjes eruit zien. Ook wil ik de optie geven om een biertje op te slaan en de gebruiker moet op de afbeelding kunnen klikken om meer info te krijgen.
***
Er werd mij gevraagd of ik een werkende bookmark functie kon maken, maar dit kan niet voordat: 
* Sessions werken
* De bier id's in mongodb staan

### to do: 
* -header terug naar home laten lijden.
* -afbeelding als site kop toevoegen
* -registratie stylen


# Herkansing
We hebben in Trello een taakverdeling gemaakt en besproken wie welke taken op zich zou nemen. De lijn tussen front-end en back-end is zeer dun bij dit project, dus besloot ik mij niet tegen te houden wanneer ik geen progressie kon boeken zonder aan de back-end bezig te zijn. 

## Mijn taken
Ik zet eerst alle taken op een rijtje en zal ze daarna taak voor taak behandelen.
* Github repo opschonen: node_modules en .env eruit
* Linter toevoegen en initialiseren
* Login & registratie stylen in overeenstemming met stijlgids
* profielpagina: data van gebruiker moet uit database komen (bijv. favoriete bieren)
* feed pagina: bieren uit API of database doorgeven aan view en tonen

### Github repo opschonen
Ik heb gezorgd dat node modules en .env niet meer worden weergeven op de Github repo. Dit koste heel veel moeite omdat het er eerst op leek dat ik via een externe tool de geschiedenis van Github moest bewerken. Uiteindelijk bleek het simpel op te lossen door de files te untracken en vervolgens lokaal aan te maken. Nu zal de gitignore het negeren.

### Linter (EsLinter)
Dmv de terminal heb ik de linter ge initialiseert. Ik heb de keuze gemaakt de aangeraden instellingen te laten hoe ze zijn, om te voorkomen dat we industriestandaarden niet nagaan.  Met het commando npm run lint heb ik errors nagelopen en deze gefixt/overbodige code verwijderd.

* Login & registratie stylen in overeenstemming met stijlgids
Ik heb de login stylen simpel gehouden, maar overeen laten komen met de rest van de site.

![image](https://github.com/user-attachments/assets/219c7ffb-0d7a-4815-b28d-725479002e8c)
![image](https://github.com/user-attachments/assets/43557bdf-13ae-4167-87ac-8dcb19a3a159)

### Profiel pagina
Ik heb code gecreëerd die ervoor zorgt dat er een demo gebruiker aangemaakt wordt die in de database staat waarin een aantal waardes voor het profiel worden meegegeven. De reden waarom ik voor enigzins statische data heb gekozen is omdat ik graag wou laten zien hoe het product werkt, en aan wou tonen dat ik data dynamisch kon weergeven op basis van gegevens uit de database. Dat doel heb ik hiermee bereikt.
Na het creëeren van de gebruiker haal ik met EJS de data uit MongoDB. Deze data (gekoppeld aan 1 van de demo gebruikers) wordt vervolgens weergeven op de profielpagina.

### Feed pagina
Ik heb ervoor gezorgd dat op de feed pagina een willekeurig biertje wordt laten zien met de relevante titel van het biertje er bij en gegevens van profielen die aangemaakt zijn in de database (de demogebruikers).








