# WCAG Audit – HEMA

Voor deze WCAG Audit heb ik gekozen om de website van [HEMA](https://www.hema.nl/) te bekijken.

Ik heb het volgende getest:

- De toegankelijkheid en welke testen goed en fout zijn gegaan
- De navigatie met het toetsenbord
- Een screenreader
- De interactieve elementen
- De headings en landmarks

## Accessibility

Na het doen van een toegankelijkheidstest met Lighthouse in Google Chrome, kan je hieronder zien hoe toegankelijk de website is.
<img width="1470" height="956" alt="Screenshot 2026-10-20 at 21 24 35" src="https://github.com/user-attachments/assets/629de5fb-1843-4358-8c44-d941069d432e" />


### Geslaagde testen

- **`<html>` element heeft een `[lang]` attribuut**
  - De website gebruikt Nederlands als hoofdtaal. Dit is belangrijk omdat screenreaders moeten weten welke taal ze moeten gebruiken als ze de tekst voorlezen.
  - Zonder het juiste taal attribuut kan een screenreader woorden verkeerd uitspreken. Hierdoor kan het moeilijker zijn om de website te begrijpen.

- **Er zijn links om de navigatie over te slaan**
  - De website heeft links zoals "ga naar hoofdinhoud" en "ga naar zoeken".
  - Dit is handig voor mensen die het toetsenbord gebruiken. Ze kunnen hiermee de navigatie overslaan en direct naar de inhoud of zoekbalk gaan.
  - Hierdoor hoeven ze niet steeds door alle navigatielinks heen te gaan.

### Niet van toepassing

- **Button, link en menuitem elementen hebben duidelijke namen**
  - Deze test is niet van toepassing omdat Lighthouse geen elementen heeft gevonden die deze specifieke test nodig hadden.
  - Dit is belangrijk omdat knoppen en links duidelijke namen moeten hebben. Zo weten mensen die een screenreader gebruiken wat ze doen.

- **Select elementen hebben bijbehorende labels**
  - Deze test is niet van toepassing omdat er geen select elementen waren die getest moesten worden.
  - Dit is belangrijk omdat gebruikers moeten begrijpen wat ze moeten kiezen als ze een formulier invullen.

- **Alle heading elementen hebben inhoud**
  - Deze test is niet van toepassing omdat Lighthouse geen lege headings heeft gevonden die getest moesten worden.
  - Dit is belangrijk omdat headings helpen om de structuur van een website te begrijpen. Ook kunnen mensen met een screenreader makkelijker tussen verschillende onderdelen van de website gaan.

## Keyboard navigation

Na het bekijken van de website heb ik gekeken naar welke onderdelen je met een toetsenbord kunt gebruiken.

### Geslaagde testen

- **Links om de navigatie over te slaan**
  - HEMA heeft een link met de tekst "ga naar hoofdinhoud". Hiermee kunnen gebruikers de navigatie overslaan en direct naar de hoofdinhoud gaan.
  - Dit is handig voor mensen die geen muis gebruiken. Ze hoeven dan niet eerst door alle navigatielinks heen te gaan.

- **Links en knoppen zijn aanwezig**
  - De website heeft verschillende links en knoppen om door de categorieën te gaan, de zoekbalk te openen en andere onderdelen van de website te gebruiken.
  - Dit is belangrijk omdat mensen die een toetsenbord gebruiken dezelfde dingen moeten kunnen doen als mensen die een muis gebruiken.

### Niet geslaagde testen

- **De volgorde van de toetsenbordnavigatie moet gecontroleerd worden**
  - Een gebruiker moet op een logische manier door de website kunnen gaan door op de Tab-toets te drukken.
  - Als de selectie steeds naar een andere plek springt of belangrijke onderdelen overslaat, kan het moeilijk worden om de website te gebruiken.

- **Het moet duidelijk zijn welk onderdeel geselecteerd is**
  - Als je op Tab drukt, moet je kunnen zien welk onderdeel op dat moment geselecteerd is.
  - Zonder een duidelijke selectie kunnen mensen die een toetsenbord gebruiken niet goed zien waar ze zijn op de website.

## Screen reader

Voor deze test heb ik gekeken naar hoe de HEMA website is opgebouwd voor mensen die een screenreader gebruiken.

Een screenreader leest de inhoud van een website hardop voor. Hierdoor kunnen mensen die moeite hebben met zien de website toch begrijpen en gebruiken.

### Geslaagde testen

- **Afbeeldingen hebben beschrijvingen**
  - De website heeft afbeeldingen met beschrijvingen zoals "nieuw", "feestdagen", "baby" en "dames".
  - Deze beschrijvingen kunnen mensen met een screenreader helpen om te begrijpen wat er op de afbeeldingen staat.
  - Dit is belangrijk omdat mensen die de afbeeldingen niet kunnen zien toch moeten kunnen begrijpen wat erop staat.

- **Navigatielinks hebben duidelijke namen**
  - De website heeft verschillende links met namen zoals "klantenservice", "winkels" en "inspiratie".
  - Hierdoor kunnen mensen die een screenreader gebruiken beter begrijpen waar de links naartoe gaan.

### Niet geslaagde testen

- **Sommige afbeeldingen moeten gecontroleerd worden op alternatieve tekst**
  - Afbeeldingen die belangrijke informatie bevatten, moeten een alternatieve tekst hebben die uitlegt wat er op de afbeelding staat.
  - Als een afbeelding geen alternatieve tekst heeft, kan een screenreader misschien niet uitleggen wat er op de afbeelding te zien is.

- **Herhaalde inhoud kan de navigatie langer maken**
  - Sommige categorieën en onderdelen van de navigatie komen meerdere keren voor op de website.
  - Hierdoor kan het langer duren voor mensen met een screenreader om door de website te gaan, vooral als ze deze onderdelen niet kunnen overslaan.

## Interactive elements

Voor deze test heb ik gekeken naar de verschillende interactieve onderdelen op de HEMA website en hoe gebruikers deze kunnen gebruiken.

### Geslaagde testen

- **Zoekbalk**
  - HEMA heeft een zoekbalk waar gebruikers kunnen zoeken naar producten die ze willen kopen.
  - Dit is handig omdat gebruikers snel kunnen vinden wat ze zoeken zonder eerst door alle categorieën te gaan.

- **Knoppen hebben teksten**
  - De website heeft verschillende knoppen, zoals "waar ben je naar op zoek?" en andere knoppen waarmee gebruikers verschillende onderdelen van de website kunnen gebruiken.
  - Dit is belangrijk omdat gebruikers moeten begrijpen wat een knop doet voordat ze erop klikken.

- **Formulieren hebben zichtbare labels**
  - De website heeft invulvelden voor bijvoorbeeld de nieuwsbrief, het zoeken naar winkels en het inloggen op een account.
  - Deze velden hebben teksten zoals "e-mailadres" en "vul postcode of plaats in".
  - Hierdoor weten gebruikers welke informatie ze moeten invullen.

### Niet geslaagde testen

- **Interactieve elementen moeten met een toetsenbord te gebruiken zijn**
  - Alle interactieve onderdelen moeten te gebruiken zijn zonder dat je een muis nodig hebt.
  - Als je een knop of ander interactief onderdeel niet met een toetsenbord kunt bereiken, kunnen sommige gebruikers deze functie niet gebruiken.

- **Knoppen moeten duidelijk laten zien dat er iets gebeurt**
  - Als gebruikers op een knop klikken, moet het duidelijk zijn dat er iets is gebeurd.
  - Dit is belangrijk omdat gebruikers moeten weten of hun actie gelukt is of dat ze nog iets anders moeten doen.

## Headings and landmarks

Voor deze test heb ik gekeken naar de headings en landmarks op de HEMA website en hoe deze zijn opgebouwd.

### Geslaagde testen

- **Headings worden gebruikt om verschillende onderdelen te verdelen**
  - De website heeft verschillende headings, zoals "doordraaikorting", "nu in de aanbieding", "nog meer HEMA" en "ontdek alles".
  - Deze headings maken het makkelijker om te begrijpen waar elk onderdeel van de website over gaat.
  - Dit is vooral handig voor mensen met een screenreader. Zij kunnen tussen de verschillende headings gaan in plaats van de hele pagina te moeten laten voorlezen.

- **De website heeft een navigatiegedeelte**
  - HEMA heeft verschillende categorieën in de navigatie, zoals baby, kind, dames, heren en wonen en slapen.
  - Hierdoor kunnen gebruikers makkelijker het onderdeel vinden waar ze naar op zoek zijn.

- **De website heeft een footer**
  - Onderaan de website staan verschillende onderdelen, zoals klantenservice, over ons en internationaal.
  - Hierdoor kunnen gebruikers extra informatie vinden zonder de hele website te hoeven doorzoeken.

### Niet geslaagde testen

- **De volgorde van de headings moet gecontroleerd worden**
  - Headings moeten een logische volgorde hebben. Je begint met een H1 en gebruikt daarna H2 en H3 voor de verschillende onderdelen.
  - Als headings een niveau overslaan of in de verkeerde volgorde staan, kan de structuur verwarrend zijn voor mensen die een screenreader gebruiken.

- **Landmarks moeten gecontroleerd worden**
  - Een website moet duidelijke landmarks hebben, zoals `header`, `nav`, `main` en `footer`.
  - Deze landmarks helpen mensen met een screenreader om direct naar verschillende onderdelen van de website te gaan.
  - Als deze landmarks ontbreken of verkeerd gebruikt worden, kan het moeilijker zijn om door de website te navigeren.