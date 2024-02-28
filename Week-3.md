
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
    
<style>body{
    opacity: 0.8;
    opacity: 0.8;
    background-image: radial-gradient(#444cf7 0.5px, #e5e5f7 0.5px);
    display: grid;
    align-content: center;
    justify-content: center;
    height: 100vh;
    width: 100vw;
    font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
}

.formulier{
    background-color: white;
    display: grid;
    width: 25em;
    height: 30em;
    border-radius: 1em;
    justify-items: center;
    align-items: center;
    box-shadow: rgb(191, 186, 186) 1px 1px 15px;
}

.formulier>form{
    align-items: center;
    display: grid;
    width: 60%;
}

form h2{
    font-size: 2em;
    margin-bottom: -0.3em;
}

form p {
    margin-bottom: 2em;
    font-size: 0.9em;
}

.formulier>form>input{
border-radius: 0.2em;
border: grey 1px solid;
margin-bottom: 1.5em;
min-height: 2em;
}

form label{
    font-family:system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
    font-size: 0.8em;
    margin-bottom: 0.5em;
    font-weight: 700;
}

form input[type=submit]{
    padding: 0.5em 0.9em 0.5em 0.9em;
    width: 13em;
    height: 2.5em;
    border: none;
    font-weight: 700;
    color: white;
    background-color: #444cf7;
}

form label:nth-of-type(3){
    font-size: 0.6em;
    font-weight: 500;
    margin-top: -0.5em;
    margin-bottom: 0.8em;
}

input:required:valid{
    outline: green solid 1px;
}

input:required:invalid{
    outline: red solid 1px
}
</style>
</body>
</html>`

#### Proces
> Welke keuzes heb je gemaakt en waarom?

***

## Feedbackvragen
> Vragen aan je teamleden en/of docent over jouw werk en/of functioneren

***

## Hulpvragen
> Welke aspecten van je taken/verantwoordelijkheden heb je hulp bij nodig?

