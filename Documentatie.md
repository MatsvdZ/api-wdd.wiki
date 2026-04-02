# Welkom bij het vak API!
Welkom bij mijn wiki voor het vak API van de minor Web Design & Development. In deze wiki komt al mijn documentatie te staan van dit vak.


# Het concept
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


# Feedback gesprek 02-04
Ik heb vandaag een feedback gesprek gehad samen met Cyd, en dit kwam uit dat gesprek:

- Het rad zelf draaien door scroll oid
- Het tekenen in canvas 
- gsap draggable, hier zit inersia in
- Ook alvast nadenken over uitbreidingsmogelijkheden voor als ik eerder klaar ben

Hier ga ik dan volgende week mee aan de slag






# Bronnen
https://apis.scrimba.com/bored/documentation

https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API

https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch

https://www.google.com/search?q=spinning+wheel+icon+svg&sca_esv=4fc16205ae347f9a&rlz=1C5CHFA_enNL1083NL1084&udm=2&biw=816&bih=963&sxsrf=ANbL-n6UYd3gFn_RBRPb-3Gqi5XaqCeUKw%3A1775051527561&ei=ByPNaZ_9Id3qi-gPu72C4A0&ved=0ahUKEwjfnIie5syTAxVd9QIHHbueANwQ4dUDCBI&uact=5&oq=spinning+wheel+icon+svg&gs_lp=Egtnd3Mtd2l6LWltZyIXc3Bpbm5pbmcgd2hlZWwgaWNvbiBzdmdI-glQAFjOCHAAeACQAQCYAUygAasDqgEBOLgBA8gBAPgBAZgCBKACxgHCAgYQABgHGB7CAgQQABgemAMAkgcBNKAHqwOyBwE0uAfGAcIHAzAuNMgHBoAIAQ&sclient=gws-wiz-img#sv=CAMSVhoyKhBlLU5nUkVCXzdXOG9KX1ZNMg5OZ1JFQl83VzhvSl9WTToOLTVmSF9rOC1VWWtqM00gBCocCgZtb3NhaWMSEGUtTmdSRUJfN1c4b0pfVk0YADABGAcgicy4jAlKCBABGAEgASgB


