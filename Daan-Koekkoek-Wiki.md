### Project Tech
#### Naam: Daan Koekkoek
#### Nummer: 500896803

***

### Inleiding
<details> 
<summary>  Taken per team </summary>
1.
2.
3.
4.
5.
6.
7.
8.
9.
10.
</details>

***

### Het concept
Het concept van ons is een spellen vinder

<details> 
<summary>  Taken per team </summary>
:)
</details>




***




### **Week 3 (Start van de opdracht)**
#### **Het concept**

<details>
<summary> **Samenvatting** </summary>
Na de introducties van mijn groepje, zijn we begonnen met het maken van ons concept. We waren bezig met het bedenken van welke matching website we wilde nemen. Uiteindelijk hebben we een "spellen & Games" matching site, waarbij we daarna verschillende opdrachtjes deden die ons concept een beeld geeft. 

Ik ben begonnen met het maken van de doelgroep visualiseren en het maken van Jobstories, deze jobstories heb ik samen met mijn team overlegt om deze zo sterk mogelijk te maken. Daarna was ik verder gegaan met het maken van mijn verbeeldingen in onze concept, overlegt welke functies in onze prototypes erin moeten zitten. 

</details>







### **Week 4 (Start van de opdracht)**
#### **API**

<details>
<summary> Samenvatting </summary>
Mijn deel van mijn opdracht was het maken en onderzoeken van het API gedeelte van de backend. Ik ben zelf erg slecht met het begrijpen van backend code & Javascript stijl schrijven. CSS & HTML is iets waar ik zelf veel ervaring heb, maar ik wilde backend kiezen zodat ik meer kennis kon leren in een onderdeel die ik erg lastig vond. 

Mijn start was vooral onderzoeken van API codes en hoe je bepaalde API kan toepassen in een template format. Daarna ben ik begonnen met het maken van een HTML bestand waarbij ik verschillende codes kan testen voor mijn ontwerp. Er waren verschillende tutorials die ik keek die verschilellende manieren gebruitk om de API te fetchen, maar mijn probleem ging meer om de API informatie in een template te stoppen. Het fetchen ging steeds beter, maar ik kon nogsteeds niet vinden hoe ik het in mijn html kon zetten als een basis template die de informatie genereert.

Uiteindelijk heb ik een code gevonden waarbij ik mijn info kon genereren, waar ik achter kwam was dat ik in javascript mijn bepaalde HTML elementen kon stoppen en die laten generen wanneer ik de naam geef van een bepaalde API route. Hierdoor kon ik mijn data genereren, visualiseren & aanpassen. 

**Code:**
`document.getElementById('searchButton').addEventListener('click', searchGame);`
`document.getElementById('gameinfo').innerHTML = gameInfo`

`function searchGame() {`
    `const apiKey = '6e440f5967c14e1a94ac6f44d69c4386';`
    `const apiUrl = 'https://api.rawg.io/api/games';`

    `const gameName = document.getElementById('gameNameInput').value;`

`fetch(`${apiUrl}?key=${apiKey}&search=${gameName}`)`
    `.then(response => {`
        `if (!response.ok) {`
            `throw new Error('Network response was not ok');`
        `}`
        `return response.json();`
    `})`
    `.then(data => {`
        `const game = data.results[0]; // Assuming first result is the desired game`

        `if (game) {`
            `const gameInfo = ``
              `<h1>${game.name}</h1>`
              `<p><strong>Released:</strong> ${game.released}</p>`
              `<p><strong>Rating:</strong> ${game.rating}</p>`
              `<p><strong>Metacritic:</strong> ${game.metacritic}</p>`
              `<p><strong>Ratings Count:</strong> ${game.ratings_count}</p>`
              `<p><strong>Reviews Text Count:</strong> ${game.reviews_text_count}</p>`
              `<p><strong>Playtime:</strong> ${game.playtime} hours</p>`
              `<img scr='background_image'> ${game.background_image}</img> `
            ``;`
            `document.getElementById('gameInfo').innerHTML = gameInfo;`
        `} else {`
            `document.getElementById('gameInfo').innerHTML = "<p>Game not found.</p>";`
        `}`
    `})`
    `.catch(error => {`
        `console.error('There was a problem with the fetch operation:', error);`
    `});`
`}`




<img width="100" alt="Screenshot 2024-03-15 at 13 10 00" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/ad918c1b-76d2-422e-aa77-3a96ae85b526"> <img width="100" alt="Screenshot 2024-03-12 at 17 27 41" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/5fb67ac0-d2b5-4ca9-b426-de58c34baf3e"> <img width="100" alt="Screenshot 2024-03-15 at 13 24 21" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/ba7edb15-0cc7-42d8-9c9b-b7e762463b71"> <img width="100" alt="Screenshot 2024-03-15 at 13 24 17" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/0b6365fd-557a-4a5c-b1ba-c1ce2d90f5ad">



</details>

### Week 5

<details>
<summary> Start van mijn week </summary>
Mijn eerste opdracht waarbij ik bezig ben geweest was het maken van een API en deze uiteindelijk fetchen naar een detail pagina. Ik vond het zelf erg lastig om te bepalen hoe ik het moest aanpakken. Ik ben onderzoek gaan doen naar API fetchen en nog goed gekeken in de github. Maar ik vond het nog steeds lastig om de API uiteindelijk in mijn website te krijgen. 

Het hielp ook niet mee dat mijn tijd in het algemeen de eerste week erg weinig was, door persoonlijke redenenen. Ik had eerst verschillende HTML detail bestanden gemaakt, om te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-15 at 13 10 00" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/ad918c1b-76d2-422e-aa77-3a96ae85b526">

te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-12 at 17 27 41" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/5fb67ac0-d2b5-4ca9-b426-de58c34baf3e">

te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-15 at 13 24 21" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/ba7edb15-0cc7-42d8-9c9b-b7e762463b71">

te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-15 at 13 24 17" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/0b6365fd-557a-4a5c-b1ba-c1ce2d90f5ad">

te kijken hoe ik mijn layout eruit wil laten zien.

</details>


### Week 6

<details>
<summary> Start van mijn week </summary>
Mijn eerste opdracht waarbij ik bezig ben geweest was het maken van een API en deze uiteindelijk fetchen naar een detail pagina. Ik vond het zelf erg lastig om te bepalen hoe ik het moest aanpakken. Ik ben onderzoek gaan doen naar API fetchen en nog goed gekeken in de github. Maar ik vond het nog steeds lastig om de API uiteindelijk in mijn website te krijgen. 

Het hielp ook niet mee dat mijn tijd in het algemeen de eerste week erg weinig was, door persoonlijke redenenen. Ik had eerst verschillende HTML detail bestanden gemaakt, om te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-15 at 13 10 00" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/ad918c1b-76d2-422e-aa77-3a96ae85b526">

te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-12 at 17 27 41" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/5fb67ac0-d2b5-4ca9-b426-de58c34baf3e">

te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-15 at 13 24 21" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/ba7edb15-0cc7-42d8-9c9b-b7e762463b71">

te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-15 at 13 24 17" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/0b6365fd-557a-4a5c-b1ba-c1ce2d90f5ad">

te kijken hoe ik mijn layout eruit wil laten zien.

</details>


### Week 7

<details>
<summary> Start van mijn week </summary>
Mijn eerste opdracht waarbij ik bezig ben geweest was het maken van een API en deze uiteindelijk fetchen naar een detail pagina. Ik vond het zelf erg lastig om te bepalen hoe ik het moest aanpakken. Ik ben onderzoek gaan doen naar API fetchen en nog goed gekeken in de github. Maar ik vond het nog steeds lastig om de API uiteindelijk in mijn website te krijgen. 

Het hielp ook niet mee dat mijn tijd in het algemeen de eerste week erg weinig was, door persoonlijke redenenen. Ik had eerst verschillende HTML detail bestanden gemaakt, om te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-15 at 13 10 00" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/ad918c1b-76d2-422e-aa77-3a96ae85b526">

te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-12 at 17 27 41" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/5fb67ac0-d2b5-4ca9-b426-de58c34baf3e">

te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-15 at 13 24 21" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/ba7edb15-0cc7-42d8-9c9b-b7e762463b71">

te kijken hoe ik mijn layout eruit wil laten zien.

<img width="400" alt="Screenshot 2024-03-15 at 13 24 17" src="https://github.com/QuyNg13/project-tech-team-5/assets/151542447/0b6365fd-557a-4a5c-b1ba-c1ce2d90f5ad">

te kijken hoe ik mijn layout eruit wil laten zien.

</details>

***

### Bronnen
<details> 
<summary> Onderzoek Bronnen </summary>

### API
* https://www.youtube.com/watch?v=cuEtnrL9-H0&ab_channel=WebDevSimplified
* https://www.youtube.com/watch?v=ubw2hdQIl4E&ab_channel=ColorCode
* https://www.youtube.com/watch?v=37vxWr0WgQk&ab_channel=BroCode
* https://www.youtube.com/watch?v=FN_ffvw_ksE&ab_channel=CodeBushi

### Backend
* https://www.youtube.com/watch?v=-bt_y4Loofg&ab_channel=Fireship
* https://github.com/cheatsnake/backend-cheats?tab=readme-ov-file
* https://medium.com/@ana.ariasgonz/the-big-backend-cheat-sheet-e279f36d43de

### Frontend
* https://www.youtube.com/watch?v=SBmSRK3feww&ab_channel=SuperSimpleDev
* https://www.youtube.com/watch?v=W6NZfCO5SIk&ab_channel=ProgrammingwithMosh
* https://www.youtube.com/watch?v=xwKbtUP87Dk&ab_channel=TopknotClare
* http://cheatsheets.shecodes.io/javascript
* https://ilovecoding.org/blog/js-cheatsheet
* https://github.com/mbeaudru/modern-js-cheatsheet

</details> 

***

<details> 
<summary> Bronnen externe hulp </summary>

</details>

***


<details> 
<summary>  Welke Compotenties moet ik aanhouden?  </summary>

Dit zijn de compotenties waaran je moet werken voor mijn project

A. Oriënteren en begrijpen
* Kiest en verantwoordt passende technische oplossingen bij het ontwerpprobleem

B. Verbeelden en conceptualiseren
* Vertaalt het belang van eindgebruikers naar ideeën en concepten.

C. Prototypen en uitwerken
* Maakt passende prototypes als onderdeel van het iteratief ontwerpproces
* Combineert onderbouwd principes, conventies en best-practices op het gebied van vormgeving, interactie en techniek om een ontwerp uit te werken

D. Evalueren
* Evalueert met belanghebbenden of het prototype beantwoordt aan randvoorwaarden
* Is kritisch op eigen werk met als doel te verbeteren en zoekt actief naar feedback
* Is bekend met evaluatiemethoden en -technieken en zet deze in overleg in om een ontwerp te verfijnen en valideren

E. Samen ontwerpen
* Geeft en herkent constructieve feedback, verwerkt feedback en vraagt hulp waar nodig
* Werkt in teamverband, is bekend met verschillende rollen en disciplines en kan dat proces omzetten naar het vertalen van het eindproduct naar de doelgroep

</details>


