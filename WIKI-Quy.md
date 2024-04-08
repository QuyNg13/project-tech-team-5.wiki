# Week 3
<details>

## Concept
Deze week heb ik me gericht op het bedenken van het concept samen met mijn team. Het is een website die zich richt op het vinden van andere mensen om mee te gamen. Ik heb job stories gemaakt om een beeld te krijgen van wat gebruikers nodig zullen hebben. Dit zorgde ervoor dat ik me kon concentreren op de behoeften en doelen van de gebruikers.

## Process
Ik heb me verdiept in het gebruik van MongoDB als database-oplossing, waarbij ik een poging heb gedaan om een eenvoudig formulier te maken om gebruikersinformatie op te slaan.

## Feedbackvragen
Welke functies zouden gebruikers graag zien op onze website om het matchen en gamen soepeler te laten verlopen?

## Hulpvragen
-
</details>

# Week 4
<details>

## Concept
Ik heb deze week een MongoDB-database gemaakt door middel van de instructie van MongoDB en ervoor gezorgd dat er gebruikers in opgeslagen kunnen worden door middel van een formulier. Ik heb deze code op GitHub gezet. Mijn doel was om een goede basis te bouwen waar mijn teamgenoten op konden bouwen met hun eigen features.

## Process
Ik heb hierbij uitgezocht hoe ik data kan toevoegen en data uit de database kan lezen en herschrijven. Ik heb in mijn eigen omgeving ervoor gezorgd dat een nieuwe gebruiker zich kan registreren en dat hij in de MongoDB-database verschijnt. Ik heb een formulier gemaakt waar mensen hun gegevens kunnen invullen en deze gegevens worden dan opgeslagen in de database. Vervolgens heb ik de code naar GitHub gepusht zodat de andere teamleden in de toekomst hun eigen features kunnen toevoegen.

## Feedbackvragen
Is wat ik heb gedaan duidelijk voor alle andere teamleden? Maak ik goed gebruik van GitHub?

## Hulpvragen
Hoe kunnen wij effectief samenwerken in GitHub? Hoe moeten wij daarmee omgaan?
</details>

# Week 5
<details>

## Concept
Ik heb deze week van het registreren en inloggen twee aparte pagina's gemaakt zodat de gebruiker makkelijker tussen de twee functies kan navigeren. Deze week heb ik er ook voor gezorgd dat de gebruiker foutmeldingen krijgt wanneer er iets fout gaat tijdens het inloggen om duidelijke feedback te geven aan de gebruiker. Ik heb deze toegevoegd omdat ik er achter kwam dat de gebruiker nog geen manier had om te zien wat er verkeerd ging bij het inloggen.

![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/095bd396-2fce-4cb9-9d9e-631c757d1c46)
![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/7f5c6fdb-5781-4178-9aa8-70cd49286439)
![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/52a1c74b-b73d-412c-b49f-2bd20ca0573f)

## Process
Ik heb ervoor gezorgd dat bij het inloggen de gebruiker automatisch wordt doorverwezen naar de homepagina na succesvolle authenticatie. Voor nieuwe gebruikers heb ik een stroom opgezet waarbij ze na registratie direct naar een pagina worden geleid waar ze hun profiel kunnen afronden. Dit zorgt voor een duidelijk onboardingproces. Ik heb er hierbij ook voor gezorgd dat het wachtwoord van de gebruiker gehashed opgeslagen word in de database door middel van bcrypt. Ik heb deze week ook eslint geïnstalleerd om mijn code gedurende dit project netjes te houden.
![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/acaf9971-5c11-4b2b-8515-b1434c40e9c2)

## Feedbackvragen
Zijn de stappen voor inloggen en registreren intuïtief genoeg voor de gebruiker? Zijn de foutmeldingen duidelijk en behulpzaam voor de gebruiker?

## Hulpvragen
Zijn er suggesties voor aanvullende functies die de gebruikerservaring kunnen verbeteren tijdens het inloggen en registreren?
</details>

# Week 6
<details>

## Concept
Deze week heb ik besteed aan het maken van het formulier waar een nieuwe gebruiker benodigde informatie in moet vullen. Dit formulier bestaat uit meerdere pagina's. de antwoorden worden opgeslagen in de database om vervolgens op te halen wanneer dat nodig is.

![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/c849dd73-2251-4e2f-a0a4-8e0db0b3df00)

Ik heb bij de vraag waarbij de gebruiker zijn favoriete games kan toevoegen een veld toegevoegd waar de gebruiker zijn game kan opzoeken met een soort zoekmachine. Ik heb ervoor gezorgd dat de waarde van het invoerveld word opgezocht in de RAWG-API en de hoogste resultaten geeft als optie. De gebruiker kan vervolgens op een van de resultaten drukken om hem te selecteren. de gebruiker kan hem ook weer verwijderen door op de verwijderknop te drukken. Ik heb deze API gekozen omdat hij heel veel games bevat, dat is ideaal voor een zoekmachine. Ook kan ik eigenschappen ophalen van de game die relevant zijn voor onze website.

![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/1a740801-1591-4f1e-ae44-6636dd21be43)

zodra alle vragen zijn antwoord word de gebruiker ingelogd en verstuurd naar de homepagina.



## Process
Ik wou graag dat het formulier bestond uit meerder pagina's waar de gebruiker doorheen gaat zodat de gebruiker niet alle vragen in één keer op het scherm krijgt. Ik heb dit gedaan door het formulier op te delen in secties en bij te houden in welke sectie de gebruiker zit door middel van een verborgen invoerveld.
![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/84a0f98f-f6a8-412e-acd0-b54512663971)
![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/8c2fd915-450e-4618-93b6-0ea48b368743)

Ik heb dit gedaan omdat ik merkte dat het heel veel vragen zijn en op het eerste gezicht de gebruiker niet zou aantrekken om hem in te vullen.

</details>

# Week 7
<details>

## Concept

###profielfoto
Gebruikers kunnen een profielfoto opslaan op de server door middel van Multer. voor elke gebruiker word een map aangemaakt met zijn eigen id als naam, in die map komt dan de profielfoto terecht van de desbetreffende gebruiker. Ik heb dit gedaan zodat ik de foto makkelijk ophalen wanneer ik van specifieke gebruikers hun profielfoto nodig heb.
![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/1c89a724-1a21-404f-b47b-fcef2e56e40e)

###favoriete games
Onderaan de detailpagina van een game staat een lijst met mensen die dat spel als favoriete game hebben ingesteld op hun profiel. hier staat de gebruikersnaam en profielfoto in. vanaf hier kan je dus naar iemands profiel en hem/haar een vriendschapsverzoek sturen. 

![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/507f71f3-3af0-46d0-8353-4bdc5593b5b6)


## Process
###profielfoto
Ik wil graag dat gebruikers een profielfoto kunnen instellen zodat we die kunnen laten zien bij onder andere de vriendenlijst en de detailpagina waar profielen gevonden kunnen worden. Het geeft de mogelijkheid voor gebruikers om zichzelf een soort identiteit te geven door middel van de profielfoto.

![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/dc883d67-3814-4c71-a0b1-36ec483e983b)


###favoriete games
door een lijst te hebben van mensen die het spel als favoriete game hebben kan een gebruiken op basis van een spel dat hij opzoekt nieuwe mensen vinden die dat spel regelmatig spelen. Wij vonden het belangrijk dat mensen snel hun eigen soort mensen konden opzoeken binnen onze site. Wat ik wel graag zou willen maar helaas niet is gelukt is om het ook mogelijk te maken om van een gebruikersprofiel naar de detailpagina te gaan van hun favoriete game.

## Feedbackvragen
Is er een betere manier om de profielfoto's op te slaan? Is de mappen structuur die ik heb gebruikt onnodig?

## Hulpvragen
Hoe kan ik voor elke game die een gebruiker op zij profiel heeft een link maken die naar de juiste bestemming gaat?
</details>

# Week 8
<details>

## Concept
Deze week heb ik een scherm gemaakt een gebruiker zijn eigen gegevens kan aanpassen door middel van een form. Deze lijkt erg op het form dat word gebruikt bij en registreren maar wordt niet weergegeven op meerdere pagina's. ook zijn alle velden all ingevuld met de informatie dat in de database staat. Hierdoor hoeft de gebruiker niet handmatig elk veld in te vullen. ook heb ik de "required" tag bij een aantal vragen weggelaten aangezien die niet automatisch gevuld konden worden. Dit kwam door dat het select opties waren die werden opgehaald uit een API. 

![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/a3125f53-3199-4596-9565-1a86075a70e3)


## Process
Ik heb ervoor gekozen om dit form in zijn geheel op het scherm te doen omdat de gebruiker hier waarschijnlijk alleen heen zou gaan om misschien 1 of 2 aanpassingen te doen. De gebruiker komt hier niet om het registratieproces opnieuw te doorlopen. 

Ook hier heb ik dezelfde zoekmachine ingebouwd om favoriete games toe te voegen. Het nadeel is alleen dat de favoriete games niet wordt aangevuld maar word overschreven. Door tijdnood heb ik het gelaten zoals het nu is. Ik zou hier later graag naar terug willen kijken.

aangezien niet alle vragen de "required" tag hebben is het mogelijk om een leeg veld te hebben in het form dat naar de database verstuurd wordt. Dit is niet de bedoeling. Ik heb het daarom zo gemaakt dat data alleen word verzonden als er iets ingevuld staat in een veld.

![image](https://github.com/QuyNg13/project-tech-team-5/assets/144113542/80429193-b3f6-46f4-9dfa-37e05346817c)

## Feedbackvragen
Is er een betere manier om een form zo te maken dat de data aangepast en aangevuld kan worden zonder dat data onbedoeld overschreven wordt?

## Hulpvragen

</details>


