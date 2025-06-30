# Het werken met de API
Er zijn meerdere doelen die we uit onze API willen halen. We gaan er voor zorgen dat je naar een specifiek biertje kan zoeken en dat je via een quiz een bepaald biertje kan vinden. Ik ga hier mee aan de slag.

# Week 1 en 2
## Werken aan opdrachten
De eerste 2 weken waren niet echt belangrijk voor het project. Ik was hier alleen bezig met de voorbereidingen om uiteindelijk zo makkelijk mogelijk door het project heen te komen.

# Week 3
## De juiste API zoeken
Nu gaan we echt aan het project beginnen en het eerste wat ik ging doen was de juiste api vinden. Het was hierbij belangrijk dat het een api was met een json bestand. We hebben uiteindelijk een api gevonden genaamd **_Beer_**. De api is te vinden op rapidapi.com

<img width="521" alt="Scherm­afbeelding 2025-04-03 om 23 05 30" src="https://github.com/user-attachments/assets/945ec4c3-baff-4a33-919b-9aada964cc7a" />


## Lo-Fi schermen maken
Voordat we gingen programmeren wilde we eerst een ruwe schets hebben van hoe het er uit zou kunnen komen te zien. Iedereen heeft een eigen versie gemaakt. Hieronder de mijne:
<br>
<img width="178" alt="Scherm­afbeelding 2025-04-03 om 22 55 52" src="https://github.com/user-attachments/assets/7c840705-9e38-45ab-bebd-36aa7ca4d373" />
<img width="175" alt="Scherm­afbeelding 2025-04-03 om 22 56 16" src="https://github.com/user-attachments/assets/c285db18-6d02-41dc-aab8-4f07b45cac05" />
<br>
<img width="174" alt="Scherm­afbeelding 2025-04-03 om 22 56 48" src="https://github.com/user-attachments/assets/0acfa91a-5223-49e8-9b1a-fc642dde7439" />


# Week 4
## Server aanmaken
Het begon gewoon met een simpele server. 

<img width="359" alt="Scherm­afbeelding 2025-04-03 om 23 09 48" src="https://github.com/user-attachments/assets/338e581f-e652-4925-9d77-351e44e70077" />

## Node modules geinstaleerd
<img width="333" alt="Scherm­afbeelding 2025-04-03 om 23 07 12" src="https://github.com/user-attachments/assets/d9e4e930-55dc-405b-b298-be6d6c0d6bb5" />

Hierin staan alle geinstalleerde npm's

# Week 5
## Env bestand aanmaken
<img width="943" alt="Scherm­afbeelding 2025-04-03 om 23 00 11" src="https://github.com/user-attachments/assets/2181a3f4-b32e-4907-b079-76c0874d7374" />

## Resultaten pagina
Bij het maken van deze pagina ging in het begin heel veel fout. Uiteindelijk lukte het gelukkig wel.

<img width="709" alt="Scherm­afbeelding 2025-04-03 om 23 19 15" src="https://github.com/user-attachments/assets/1a780f29-719b-45ba-a5db-ce09fb4862c2" />

# Week 6
## API verwerken in de app
Ik ben deze week vol aan de slag gegaan met de api. Dit bleek uiteindelijk nog best wel een uitdaging te zijn. Ik heb er voor gezorgd dat de zoekbalk interactief werd. Nu als je daar een biertje in opzoekt zou je op het scherm dat biertje moeten zien verschijnen. Dat doet die alleen nog niet. Ik weet wel dat die het doet, want hij laat in de terminal wel alle gegevens zien, alleen niet op het frond-end vlak.

<img width="375" alt="Scherm­afbeelding 2025-03-24 om 13 15 10" src="https://github.com/user-attachments/assets/9bb53830-6918-43d9-a992-1ebb7288134a" />

Zoals je kan zien laat die wel alle data zien in de terminal
<img width="530" alt="Scherm­afbeelding 2025-03-24 om 13 41 40" src="https://github.com/user-attachments/assets/bcebff72-26fe-476a-adf5-1c54a6e0ccc6" />

Een ander probleem waar ik achter kwam bij het testen is dat bij de gratis versie van onze api er een limiet zit aan de api key. Dit was alleen op te lossen door een andere key te gebruiken

De api werkt als volgt:
Je kan bieren ophalen uit de api. Ik heb dit gedaan door te kunnen zoeken naar specifieke bieren. Maar de api haalt niet alleen de bier namen op, maar ook de kenmerken ervan. De volgende kenmerken staan er allemaal in.
sku:""

name:""

brewery:""

rating:""

category:""

sub_category_1:""

sub_category_2:""

sub_category_3:""

description:""

region:""

country:""

abv:""

ibu:""

calories_per_serving_12oz:""

carbs_per_serving_12oz:""

tasting_notes:""

food_pairing:""

suggested_glassware:""

serving_temp_f:""

serving_temp_c:""

beer_type:""

features:""


Het enige nadeel van deze api is dat die geen plaatjes heeft.


# Week 7
## Profiel
Als je je profiel pagina in ging stond er nu nog "gebruikersnaam" terwijl hier de naam van de persoon moet komen te staan. Als je je registreerd komt je naam in de database te staan en kan je dit simpel eruit halen.

<img width="461" alt="Scherm­afbeelding 2025-04-03 om 23 20 37" src="https://github.com/user-attachments/assets/6474a03b-4228-4d62-890b-3c0faa403aaa" />

# Week 8
## API alweer fixen
Er was ergens wat fout gegaan bij een merge, waardoor de code van de api er helemaal uit was. Het was gelukkig wel alleen fout in de main en niet de de branch waar ik het in had gemaakt. Alleen elke keer dat ik hem ging uittesten, kon die weer geen data ophalen. Na lang zoeken had ik eindelijk de fout gevonden. De fout zat uiteindelijk in een van de eerste regels in de server.js. Er stond 'const fetch = require("node-fetch"). Dit is een npm die we helemaal niet hebben en ook niet nodig is, aangezien in ingebouwd in het systeem zit. Door die regel te verwijderen werkte alles weer.

## Plaatjes toevoegen
Heb geprobeerd plaatjes toe te voegen, zodat we niet de hele tijd hetzelfde plaatje zien. Dit is mij alleen helaas niet gelukt. Onze api heeft standaard geen plaatjes, dus die moeten we zelf toevoegen. Voor de quizpagina is het gelukt om plaatjes toe te voegen. Voor de zoekfunctie naar bieren niet. Dit werkt alleen helaas niet. Het is vast wel mogelijk, maar toch lukt het ons niet.
## Bier opslaan
Ik ben bezig geweest met ervoor kunnen zorgen dat de gebruiker biertjes kan opslaan.
<img width="380" alt="Scherm­afbeelding 2025-04-03 om 14 34 20" src="https://github.com/user-attachments/assets/66410d4f-b584-474b-8e71-61d30418c3b6" />

## Quiz
Ik ben met de quiz bezig geweest met de plaatjes.
Hoe ik dit heb gedaan is in de json files de "image" toe te voegen.
<img width="415" alt="Scherm­afbeelding 2025-04-03 om 23 04 32" src="https://github.com/user-attachments/assets/35af6337-f568-46e6-a9bd-a881f98a56dc" />




# Herkansing
## Quiz
Ook al was mijn expertise bij dit project meer gefocust op de back-end, heb ik toch ook een beetje front-end gedaan. Ik heb er bij de quiz voor gezorgd dat er er was duidelijker uit ziet en wat meer in de huisstijl is. 
<img width="372" alt="Scherm­afbeelding 2025-06-30 om 22 42 40" src="https://github.com/user-attachments/assets/1f1c6fdc-c8d1-4edd-aa0c-3fd115555d53" />
<img width="370" alt="Scherm­afbeelding 2025-06-30 om 22 46 14" src="https://github.com/user-attachments/assets/09fa4d16-dc18-4746-8641-55a4d6a98d0c" />

## Readme
Voor de herkansing was onze readme nog niet volledig. Ik heb er nu voor gezorgd dat alles wat er in de readme hoort er nu ook in staat.
<img width="1178" alt="Scherm­afbeelding 2025-06-30 om 22 44 39" src="https://github.com/user-attachments/assets/cd5c501e-930e-422b-ac5e-f2b69f9868e8" />
