# Week 3
## Verslag

#### Product
> Wat heb je onderzocht? Waarmee heb je geëxperimenteerd?

Deze week stond in het thema van formulieren. Tijdens les 3.1 leerde we de basis en hoe we met simpele HTML & CSS al een gebruiksvriendelijke formulieren kunnen opzetten. Bij de lesopdracht analyseerde we een uitgebreid code-voorbeeld en kregen we uiteindelijk de opdracht om het formulier te koppelen aan de Data API van ons groepje. Als huiswerkopdracht voor de volgende les moesten we een formulier coderen voor het aanmaken van een account.
# 
       <form action="/account-aanmaken" method="POST">
        <h2>Registreren</h2>
        <p>Vul je gegevens in</p>

        <label for="naam">Gebruikersnaam</label>
        <input id='naam' type="text" name="naam">

        <label for="wachtwoord">* Wachtwoord</label>
        <label for="wachtwoord">Min. 6 letters + 1 cijfer/symbool</label>
        <input type="password" name="wachtwoord" id="wachtwoord" pattern="^(?=.*\d)(?=.*[!@$-_])[A-Za-z\d!@$-_]{6,12}$" title="Minimaal 6-12 tekens, 1 cijfer en 1 symbool vereist" required>
       
        <label for="geboortedatum">Geboortedatum</label>
        <input type="date" name="geboortedatum" id="geboortedatum">

        <input type="submit" value="Account aanmaken">
       </form>


<img width="1512" alt="Screenshot 2024-02-28 at 15 14 45" src="https://github.com/nielsbakker04/project-tech/assets/144062046/946d7a7a-595b-45ba-ba01-cafe184213f4">

Wat heb ik geleerd?
* Label toevoegen voor goede semantische code
* Geëxperimenteerd met verschillende input types
* Verdiept in patterns & regular expressions




#### Proces
> Welke keuzes heb je gemaakt en waarom?

***

## Feedbackvragen
> Vragen aan je teamleden en/of docent over jouw werk en/of functioneren

***

## Hulpvragen
> Welke aspecten van je taken/verantwoordelijkheden heb je hulp bij nodig?

