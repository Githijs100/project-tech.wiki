**Registreren**

## Samenvatting van de registratie-backend:
Het doel van deze code is om een nieuwe gebruiker te registreren door hun gegevens, zoals gebruikersnaam, e-mail en wachtwoord, op te slaan in een MongoDB-database. Het wachtwoord wordt daarbij veilig opgeslagen door het te hashen. Hieronder volgt een gedetailleerde uitleg over hoe dit is opgebouwd en hoe ik tegen een paar uitdagingen aanliep en deze heb opgelost:

## 1. Verbinding maken met de MongoDB-database:
Het eerste probleem waar ik tegenaan liep, was het verbinden van de server met de MongoDB-database. Dit heb ik opgelost door gebruik te maken van Mongoose. Met Mongoose kon ik eenvoudig verbinding maken met de MongoDB-database door de URI van de database op te slaan in een .env-bestand en vervolgens mongoose.connect(uri) te gebruiken om de verbinding te maken. Als de verbinding succesvol is, krijg ik een melding in de terminal: "Verbonden met MongoDB via Mongoose". Als er een fout optreedt, wordt het programma afgesloten met process.exit(1).

## 2. Gebruikers aanroepen via een user.js bestand:
De gebruikers worden beheerd via een Mongoose model dat in het bestand user.js is gedefinieerd. Dit model wordt gebruikt om gebruikers in de database op te slaan. Het bestand user.js bevat de definitie van de User-schema, waarmee ik de structuur van de gegevens kan bepalen die ik wil opslaan (zoals gebruikersnaam, e-mail en wachtwoord). In de route /registreren wordt een nieuw User-object aangemaakt en opgeslagen in de MongoDB-database met de methode save().

## 3. Wachtwoord hashen:
Een andere uitdaging was het veilig opslaan van het wachtwoord van de gebruiker. Het is niet veilig om wachtwoorden in platte tekst op te slaan. Daarom heb ik bcrypt gebruikt om het wachtwoord te hashen. In de code wordt de wachtwoordhashing uitgevoerd met de bcrypt.hash()-methode. Het wachtwoord wordt eerst gehasht voordat het wordt opgeslagen in de database. Ik heb gekozen voor een saltRounds van 10, wat een goede veiligheid geeft aan het wachtwoord, omdat er hierdoor meer tekens kunnen worden gegenereerd. Na het hashen wordt het wachtwoord opgeslagen in de database samen met de andere gegevens van de gebruiker: 
![image](https://github.com/user-attachments/assets/56badf85-0b0a-44dd-a269-c90b05eed66a)


## Hoe het werkt:
Bij een POST-verzoek naar de route /registreren, worden de gebruikersgegevens (gebruikersnaam, e-mail en wachtwoord) opgehaald uit de request body.
Het wachtwoord wordt gehasht met bcrypt.hash().
Er wordt een nieuwe gebruiker gemaakt met de gehashede wachtwoord en de andere gegevens.
De nieuwe gebruiker wordt opgeslagen in de MongoDB-database via Mongoose.
Bij succes wordt een bevestigingsbericht gestuurd naar de gebruiker. Bij een fout wordt er een foutmelding geretourneerd.
Samenvattend:
Deze backend-registratiefunctie zorgt ervoor dat gebruikers veilig kunnen worden geregistreerd met hun gegevens, waarbij de verbinding met de MongoDB-database via Mongoose wordt gelegd, gebruikers worden beheerd via een model (user.js), en wachtwoorden veilig worden opgeslagen door ze te hashen met bcrypt.

## Via res.redirect('/profiel'); wordt de gebruiker na het registreren doorverwezen naar zijn profiel pagina met zijn gegevens (gebruikersnaam en e-mailadres).
![image](https://github.com/user-attachments/assets/994529d3-b0d1-4ad3-8385-fad73233a63a)


# Quiz
De quiz die we maken heeft verschillende vragen én verschillende antwoorden. De vraag is nu: Hoe combineren we de vragen met de antwoorden en bepalen we welk biertje er wordt getoond bij welke antwoorden.

## Hoe werkt het?

Dit proces begint met het laden van een JSON-bestand, waarin alle relevante biergegevens zijn opgeslagen, zoals land van herkomst, alcoholpercentage, biersoort en aanbevolen foodpairing. 
![image](https://github.com/user-attachments/assets/d02c3264-15f0-4ba4-8b13-f69c6ef9faba)


### Stap 1: Het laden van de biergegevens
Zodra de gebruiker de quiz start, wordt er een asynchrone fetch-aanroep uitgevoerd naar het bestand bieren.json. De ingeladen gegevens worden opgeslagen in de variabele beerData. Wanneer er een fout optreed tijdens dit proces, wordt dit aangegeven met een foutmelding in de console: "fout bij het laden van de bieren".

### Stap 2: De quiz vragen tonen
De quiz bestaat uit een reeks vragen die de gebruiker begeleiden naar een bierkeuze die het best bij hen past. Elke vraag heeft een specifieke key (bijv. food_pairing, country, alcohol, sub_category_3 (de categorie van de bieren)) waarmee later gefilterd wordt.

Bij sommige vragen worden de antwoordopties statisch gedefinieerd, zoals het land van herkomst en de biersoort. voedselvoorkeuren vragen worden dynamisch gegenereerd uit de JSON-data. Dit gebeurt door een verzameling van unieke waarden te maken met behulp van new Set(), zodat er geen dubbele antwoord opties verschijnen.

### Stap 3: Gebruikerskeuzes opslaan en filteren
Elke keer dat een gebruiker een antwoord selecteert, wordt hun keuze opgeslagen in het object userChoices, en de quiz gaat automatisch naar de volgende vraag. Nadat de gebruiker alle vragen heeft beantwoord, begint het filterproces. 

Het filteren van bieren gebeurt op basis van de ingevulde voorkeuren:

De voedselpairing moet overeenkomen met wat in de JSON staat.

Het land van herkomst moet overeenkomen met de keuze van de gebruiker.

Het alcoholpercentage wordt omgezet naar een numerieke waarde, zodat er correct gefilterd kan worden op ‘Mild’ (<7%) of ‘Sterk’ (>7%).

De biersoort moet overeenkomen met de voorkeur van de gebruiker.

Stap 4: Het resultaat tonen
Als de filtering meerdere bieren oplevert, wordt er willekeurig één bier gekozen en getoond aan de gebruiker. Het resultaat bestaat uit de naam van het bier, het land van herkomst, het alcoholpercentage en de biersoort. 
![image](https://github.com/user-attachments/assets/12f34a22-33f2-478b-9040-c7bb1df2d9dd)


Mocht er geen bier gevonden worden dat aan alle voorkeuren voldoet, dan krijgt de gebruiker een melding met de suggestie om andere keuzes te proberen: "Geen passende bieren gevonden. Probeer andere keuzes!"

# JSON naar quizopties

Voor de vragen van de quiz wilde we per vraag een aantal opties laten zien die vanuit het JSON bestand kwamen, zoals: Het land van afkomst van het biertje, een sterk biertje (>7%) of een mild biertje (<7%) en welke categorie bier. Om het wat dynamischer te maken hadden we bedacht dat de gebruiker als eerste vraag kreeg: "welk soort eten heb je zin in?" Waarna er een aantal opties verschijnen met allerlei soorten eten, dit zorgt ervoor dat de gebruiker een biertje krijgt toegewezen die bij dat gerecht past. Wanneer de gebruiker een biertje kiest die niet gelinkt is met het eten dat is gekozen, dan krijgt de gebruiker als resultaat: "Geen passende bieren gevonden. Probeer andere keuzes!". 

De code om per vraag opties uit de API aan te roepen ziet er als volgt uit: 
![image](https://github.com/user-attachments/assets/bc801251-8419-4f7c-9c59-3ef6b35ce028)


# JSON naar MongoDB

In eerste instantie wilde ik het JSON bestand naar MongoDB importeren door het volgende te doen:
![image](https://github.com/user-attachments/assets/df996001-9d42-47cd-9457-05492fbc85da)

Uiteindelijk bleek er een veel makkelijkere optie te zijn: Namelijk het kopieëren van het json bestand, een nieuwe database aanmaken in MongoDB en vervolgens het json bestand plakken in een nieuw document.

## Bieren opslaan

Nadat de gebruiker een biertje krijgt aanbevolen is de bedoeling dat hij deze kan opslaan, het biertje wordt toegevoegd aan het account van de gebruiker via de database op MongoDB en het biertje teruggevonden kan worden bij zijn profiel. 


De code om het biertje op te slaan ziet er als volgt uit:
![image](https://github.com/user-attachments/assets/6e833f92-66cd-4a50-81f6-292a9a180ce3)

In eerste instantie moet de gebruiker ingelogd zijn om een biertje op te slaan.

Wanneer de gebruiker is ingelogd en een biertje opslaat krijgt hij de pop-up: "Biertje opgeslagen in favorieten!". Het biertje is nu te zien in de database maar staat nog als 'undifined' genoteerd, omdat het ID van het biertje niet werd herkent. 

# Weergave van error states

Wanneer de gebruiker verkeerde inloggegevens invoert - krijgt hij een pop-up in de browser te zien die aangeeft dat er iets fout is gegaan bij het inloggen.

![image](https://github.com/user-attachments/assets/cff6946a-1a9b-49fb-90ce-683b8d698cef)

Ik heb dit gedaan door in de server.js een foutmelding toe te voegen, om deze foutmelding te tonen aan de gebruiker heb ik de foutmelding in de HTML verwerkt.

![image](https://github.com/user-attachments/assets/cf277902-fae6-467f-9e0d-65ed10d0887a)
![image](https://github.com/user-attachments/assets/79c7afd5-fe2b-4fe5-99a5-a064b605a6e6)

# Pop-ups - biertje opslaan

Wanneer de gebruiker **niet** is ingelogd, en een biertje wil opslaan - wordt er een pop-up weergegeven die verteld dat de gebruiker eerst ingelogd moet zijn.

![image](https://github.com/user-attachments/assets/35d5edff-ed07-4391-801b-271fc7896bd7)
![image](https://github.com/user-attachments/assets/e939eb01-90ed-4a1a-95c0-907e3b41fa44)

Zo ziet dat er in de server.js uit:

![image](https://github.com/user-attachments/assets/09fde672-3505-4c1c-9a29-a2a3a5b37648)

# SSL

Ook heb ik de site beter beveiligd door SSL toe te voegen, dit zorgt ervoor dat de gegevens die de gebruiker invult op een website — zoals wachtwoorden, creditcardgegevens of persoonlijke info — niet zomaar kunnen worden onderschept door bijvoorbeeld hackers terwijl ze over het internet worden verzonden.

![image](https://github.com/user-attachments/assets/04d4bc23-6ea7-49a0-8c34-a33857c175e0)

Ik heb een key en certificatie laten schrijven om de URL werkend te krijgen, deze roep ik op in de server.js als volgt:

![image](https://github.com/user-attachments/assets/a7fb11ad-b6ed-48a9-9367-660a1f8bdf9a)













