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
Elke vraag filtert de bierlijst. Bijvoorbeeld:

Vraag 1: Kies je voor blond of donker?

Kies je donker ➝ Alle category: "blond" bieren worden verwijderd.

Vraag 2: Kies je voor sterk (>7%) of mild (<7%)?

Kies je sterk ➝ Alle bieren met alcohol_percentage < 7 worden verwijderd.

Zo wordt de lijst steeds kleiner totdat een paar bieren overblijven.
