# Welkom bij het vak API!
Welkom bij mijn wiki voor het vak API van de minor Web Design & Development. In deze wiki komt al mijn documentatie te staan van dit vak.


# Concept 1
Mijn idee voor een concept is eigenlijk niet heel ingewikkeld, maar wel iets wat mij grappig, en ook best nuttig lijkt om te maken. Ik wil graag als het ware een spinning wheel maken met verschillende categorieën voor activiteiten. Het wiel draait dan rond en komt op een van de categorieën van de bored API. Deze API zorgt er dan voor dat je een passende activiteit krijgt bij de categorie die je hebt gedraaid. Ik wil hier ook eigenlijk nog een soort filter lijst bij maken zodat je zelf wel een beetje kunt customizen wat je wel zou willen, en wat niet. Dit biedt de bored API namelijk ook aan. Ook wil ik iets van een storage toevoegen waardoor je voorgaande activiteiten terug kan vinden.

## Hoe kan mijn site werken?
- Overzichtspagina: Het draaiwiel met de categorieën

- Gebruiker stelt voorkeuren in en klikt op 'spin'

- Het wiel draait en kiest een categorie, zoals: 
   - Education
   - Recreational
   - Social
   - DIY
   - Charity
   - Cooking
   - Relaxation
   - Music
   - Busywork

- Daarna een fetch naar de Bored API voor een activiteit in die categorie
- Een detailpagine die de gekozen challenge toont inclusief info

## Welke web API's worden er dan gebruikt?
Fetch API / Bored API -> Activiteiten ophalen
Canvas API -> Draaiende wiel tekenen en draaien
LocalStorage API -> Laatste challenges bewaren


# Eerste checkout (01-04)
## Wat heb ik vandaag gedaan?
Vandaag zijn we begonnen met een presentatie over het vak en een korte workshop over Astro. Ik heb vandaag dus ook meteen mijn Astro project aangemaakt en al een klein beetje geoefend met het fetchen van API's. 

Na het opzetten van Astro ben ik begonnen met het bedenken van een idee. Na heel wat concepten te hebben bedacht ben ik eigenlijk uitgekomen op een soort anti-boredom generator. Hier staat meer over uitgelegd onder het kopje 'Het concept.'

Na het bedenken van mijn concept heb ik geprobeerd om alvast een deel van de data in te laden via Astro, en dat is al gelukt.


## Hoe lang duurde het?
Ik heb vandaag zo'n 4 uurtjes echt gewerkt aan mijn project. Dit was voor zowel het bedenken van mijn idee, als het fetchen van de data.


## Wat heb ik geleerd?
Ik heb geleerd wat Astro is en hoe dit ongeveer in elkaar zit. Ook heb ik weer even een kleine refresh gehad over het fetchen van API's.


## Wat ga ik morgen doen?
Ik heb morgen de feedback gesprekken waarin ik te horen krijg of mijn idee wordt goedgekeurd of niet. Daarna ga ik verder met wat er dan wordt besproken in het gesprek.


# Feedback gesprek (02-04)
Ik heb vandaag een feedback gesprek gehad samen met Cyd, en dit kwam uit dat gesprek:

- Het rad zelf draaien door scroll oid
- Het tekenen in canvas 
- gsap draggable, hier zit inersia in
- Ook alvast nadenken over uitbreidingsmogelijkheden voor als ik eerder klaar ben

Hier ga ik dan volgende week mee aan de slag



## Voortgang week 1 (02-04)
Ik heb deze week het begin gemaakt aan het vak API. We hebben een eerste idee bedacht en al een klein beetje geoefend met het fetchen van een API. Voor mijn eerste idee moest ik onderzoek doen naar verschillende API's die ik zou willen gebruiken. Dit staat allemaal bij het kopje [Concept 1](#concept-1) 


### Volgende week
Volgende week ga ik kijken of ik iets anders kan verzinnen voor een idee en hier natuurlijk ook een begin aan maken.


# Concept 2
Ik heb met Cyd gezeten en heb samen met haar een nieuw concept bedacht. In ga aan de hand van de Solar System OpenData API een solar system maken met Canvas. De API levert per hemellichaam fysieke en baan-data, waaronder onder meer isPlanet, semimajorAxis, meanRadius, gravity, sideralOrbit, moons en aroundPlanet. Daarmee kan ik een zonnestelsel tekenen en er een detailpagina / infopanel aan te koppelen.

Ik kan niet alles 1-op-1 op schaal kunnen tekenen. De afstanden in de API zijn groot en de radius ook, dus ik moet ze visueel gaan schalen. In de API wordt ook aangegeven dat waarden zoals semimajorAxis, perihelion en aphelion heel groot zijn.

## Aanpak
Ik ga dus het volgende doen:
- API gebruiken voor de echte data
- Een gestileerde versie van het zonnestelsel tekenen
- Afstanden en groottes apart schalen
- Banen animeren

Ik wil het op deze manier in elkaar zetten:
- Canvas met de zon in het midden van het scherm
- Planeten als cirkels op banen
- Klik op een planeet voor meer details

op de detailpagina komt dan te staan:
- Naam
- Radius
- Zwaartekracht
- Aantal manen
- Omlooptijd
- Eventueel als er tijd is afbeeldingen of extra content uit een tweede API?


# Tweede checkout (08-04)
## Wat heb ik vandaag gedaan?
We begonnen vandaag met een lange workshop over Astro, waar we hebben geleerd wat we precies kunnen doen met components ect.

Ik heb vandaag een drastische verandering gemaakt. Ik heb namelijk een compleet ander concept bedacht. Ik ga nu een zonnestelsel maken in canvas en API data gebruiken hiervoor. Dit staat verder omschreven bij het kopje [Concept 2.0](#concept-2).

Daarna ben ik meteen aan de slag gegaan met het fetchen van de data en dit een beetje ordenen zodat ik straks stap voor stap aan de slag kan gaan met het maken van mijn stelsel.

Na het fetchen van de data heb ik een soort opzet gemaakt met mijn canvas en dit samen met een camera gemaakt dat ik als het ware door het zonnestelsel heen kan zweven. 

<img width="621" height="214" alt="Screenshot 2026-04-08 at 16 15 54" src="https://github.com/user-attachments/assets/675a4c8a-8ccb-4848-b0b4-a4bcad3bbafa" />

<img width="678" height="786" alt="Screenshot 2026-04-08 at 16 16 21" src="https://github.com/user-attachments/assets/dd0804a3-1dbd-4ec4-92ed-b062648b272d" />

<img width="1728" height="959" alt="Screenshot 2026-04-08 at 16 17 13" src="https://github.com/user-attachments/assets/5d4a3e5c-5b13-4bcb-83be-d74c36e54b68" />

De planeten staan niet op de juiste plek, maar de namen komen wel uit de API :)


## Hoe lang duurde het?
Ik heb vandaag zo'n 3 uur aan mijn website gezeten.De rest van de tijd was de wordkshop en pauze.

## Wat heb ik geleerd?
Ik heb een basis van canvas gebruikt en dit ook deels gecombineerd met een camera, dit is ook de eerste keer dat ik dit gebruik.

Verder heb ik dus meer geleerd over hoe Astro werkt. Ik ben al deels bekend met het gebruiken van componenten, dus het was niet volledig nieuw voor mij.

## Wat ga ik morgen doen?
Verder met mijn idee uitwerken in canvas, en het toevoegen van API data om zo ook juiste groottes en afstanden te krijgen.








# Derde checkout (09-04)
## Wat heb ik vandaag gedaan?
Ik heb vandaag een aantal dingen gefixt. Ik heb het nu voor elkaar gekregen dat de planeten om de zon heen draaien, met de orbitTime die ik uit de API haal. Zo is de snelheid tussen de planeten onderling altijd juist.

Daarnaast heb ik ook de juiste radius uit de API kunnen halen voor de groottes van de planeten. Hier heb ik wel een eigen scaling aan toe gepast zodat deze niet HEEL groot zijn ineens. Maar elke planeet wordt op dezelfde manier berekend, waardoor het relatief gezien dus wel overeen komt met de echte data.

Ik heb vandaag ook de workshop van Jad gevolgd over localStorage en heb dit daarna ook meteen toegepast bij mijn project. Ik heb er voor gezorgd dat de positie van de planeten bewaard wordt wanneer je de pagina refreshed of verlaat. Dus dan kunnen de planeten vanaf hun laatste opgeslagen plek weer verder met hun rondje om de zon.

<img width="727" height="182" alt="Screenshot 2026-04-09 at 14 02 56" src="https://github.com/user-attachments/assets/1528a0f7-55be-4834-9cb1-627d36909229" />

<img width="702" height="241" alt="Screenshot 2026-04-09 at 14 03 38" src="https://github.com/user-attachments/assets/4cf9dbbc-fff2-4e7c-9b22-6a67c38116f1" />

Ik heb vandaag ook ervoor gezorgd dat je nu makkelijk kun in- en uitzoomen met je scrollwheel, waardoor navigatie iets makkelijker wordt door het zonnestelsel.

<img width="917" height="882" alt="Screenshot 2026-04-09 at 14 12 26" src="https://github.com/user-attachments/assets/f2255d1b-4646-4466-ab06-15081293825e" />

Om de dag mee te eindigen hadden we een weekly nerd van Johann Huijkman.


## Hoe lang duurde het?
Ik heb vandaag zeker zo'n 4 uur aan mijn project kunnen werken. De rest van de tijd was voor de workshop en voor pauze.

## Wat heb ik geleerd?
Ik heb geleerd hoe localStorage in elkaar zit en hoe ik dit ook voor sessions zou kunnen doen. Dit heb ik toe kunnen passen om de posities van mijn planeten te onthouden.

Verder heb ik geleerd hoe ik de planeten kan scalen, de afstand van de zon kan gebruiken en de orbit tijd kan gebruiken om zo kloppende data te gebruiken en deze aan te passen om het zo visueel kloppend te krijgen.

## Wat ga ik volgende keer doen?
Ik ga volgende keer aan de slag met het maken van de detail pagina. Ik ga het zo maken dat je op de planeten kan klikken en dat er dan een scherm komt met allemaal algemene data over de planeet. Daarna wil ik ook nog kijken of het me lukt om eventueel andere dingen toe te voegen zoals manen bij verschillende planeten.








# Bronnen
https://apis.scrimba.com/bored/documentation

https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API

https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch

https://www.google.com/search?q=spinning+wheel+icon+svg&sca_esv=4fc16205ae347f9a&rlz=1C5CHFA_enNL1083NL1084&udm=2&biw=816&bih=963&sxsrf=ANbL-n6UYd3gFn_RBRPb-3Gqi5XaqCeUKw%3A1775051527561&ei=ByPNaZ_9Id3qi-gPu72C4A0&ved=0ahUKEwjfnIie5syTAxVd9QIHHbueANwQ4dUDCBI&uact=5&oq=spinning+wheel+icon+svg&gs_lp=Egtnd3Mtd2l6LWltZyIXc3Bpbm5pbmcgd2hlZWwgaWNvbiBzdmdI-glQAFjOCHAAeACQAQCYAUygAasDqgEBOLgBA8gBAPgBAZgCBKACxgHCAgYQABgHGB7CAgQQABgemAMAkgcBNKAHqwOyBwE0uAfGAcIHAzAuNMgHBoAIAQ&sclient=gws-wiz-img#sv=CAMSVhoyKhBlLU5nUkVCXzdXOG9KX1ZNMg5OZ1JFQl83VzhvSl9WTToOLTVmSF9rOC1VWWtqM00gBCocCgZtb3NhaWMSEGUtTmdSRUJfN1c4b0pfVk0YADABGAcgicy4jAlKCBABGAEgASgB

https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Drawing_shapes

https://api.le-systeme-solaire.net/en/

https://gist.github.com/callumlocke/cc258a193839691f60dd

https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame

https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage

https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent

https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Basic_animations#moving-the-canvas-camera




