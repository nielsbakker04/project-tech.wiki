
# Verslag

#### Product
> Wat heb je onderzocht? Waarmee heb je geëxperimenteerd?

Deze week stond in het thema van formulieren. Tijdens les 3.1 leerde we de basis en hoe we met simpele HTML & CSS al een gebruiksvriendelijke formulieren kunnen opzetten. Bij de lesopdracht analyseerde we een uitgebreid code-voorbeeld en kregen we uiteindelijk de opdracht om het formulier te koppelen aan de Data API van ons groepje. 

Als huiswerkopdracht voor de volgende les moesten we een formulier coderen voor het aanmaken van een account.


`<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulier</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <section class="formulier">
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
    </section>
    `
#### Proces
> Welke keuzes heb je gemaakt en waarom?

***

## Feedbackvragen
> Vragen aan je teamleden en/of docent over jouw werk en/of functioneren

***

## Hulpvragen
> Welke aspecten van je taken/verantwoordelijkheden heb je hulp bij nodig?

