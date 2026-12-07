# Movietera — [Naam auteur]

## 1. Korte beschrijving
Movietera is een compacte PHP-filmcatalogus waarin bezoekers films kunnen ontdekken, op titel zoeken, filmdetails bekijken en een nieuwe filmtitel voorstellen. Deze refactoring moderniseert de legacywebsite met Bootstrap 5, een eigen cinemavisuele stijl en een responsive mobile-first interface. Vul `[Naam auteur]` aan met je eigen naam.

## 2. Belangrijkste functionaliteiten
- Responsieve navigatie en filmcatalogus met Bootstrap 5.
- Zoeken op filmtitel met behoud van de bestaande PHP-functionaliteit.
- Filmkaarten met filmposters en doorklik naar een detailpagina met jaar, genre, regisseur en speelduur.
- Formulier om een filmtitel voor te stellen, met validatie en feedback.
- FAQ-accordion met informatie over het gebruik van de catalogus.
- Bootstrap-toast voor bevestiging van een geldig voorstel.

## 3. Hoe je de applicatie gebruikt
1. Zorg dat PHP 8 of hoger lokaal geïnstalleerd is.
2. Open een terminal in de repository-root.
3. Start de ingebouwde PHP-server met `php -S localhost:8000 -t project`.
4. Open `http://localhost:8000` in je browser.
5. Zoek een film, open `Meer informatie` of gebruik onderaan het formulier om een filmtitel voor te stellen.

De suggesties worden niet permanent bewaard; de huidige applicatie geeft enkel een bevestiging tijdens de request.

## 4. Gebruikte technologieën
- PHP 8+
- HTML5 en CSS3
- Bootstrap 5.3 via jsDelivr CDN
- Google Fonts: DM Sans en Space Grotesk (met fallback-fonts)
- Vanilla JavaScript voor Bootstrap-toast-interactie
- GitHub Actions voor voorbereide CI/CD-deployment naar Combell

## 5. Gebruikte AI-tool(s)
- ChatGPT (OpenAI) voor analyse, refactoringvoorstellen, documentatie en het voorbereiden van configuratiebestanden.

## 6. Waarvoor je AI hebt gebruikt
AI werd gebruikt om de aangeleverde legacybestanden te analyseren, een refactorplan op te stellen, de PHP-pagina's om te bouwen naar een Bootstrap-layout, een eigen stylesheet en favicon te maken en de documentatie en GitHub Actions-workflow voor te bereiden. De voorgestelde code moet door de student zelf worden nagekeken en lokaal getest. Beschrijf bij indiening alleen de stappen die je daadwerkelijk hebt uitgevoerd en begrepen.

## 7. Lijst van problemen en oplossingen
| Probleem | Oorzaak | Hoe opgelost? |
| :--- | :--- | :--- |
| Oude layout was beperkt responsief | Eigen grid met vaste kolomaantallen en beperkte breakpoints | Bootstrap-container, grid en responsive kolommen gebruikt |
| Navigatie was niet geschikt voor kleine schermen | Gewone horizontale links zonder mobiel menu | Bootstrap responsive navbar met toggler toegevoegd |
| Filmoverzicht had weinig visuele hiërarchie | Eenvoudige blokken met beperkte componentstructuur | Bootstrap-cards, badges en consistente spacing toegepast |
| Geen extra uitleg over de website | Geen FAQ-component aanwezig | FAQ-accordion toegevoegd |
| Formulierfeedback was weinig opvallend | Feedback stond enkel als gewone tekst onder het formulier | Bootstrap-toast toegevoegd; PHP-validatie behouden |

## 8. Wat was het moeilijkste onderdeel?
[Vul dit na je eigen test- en reviewronde in. Mogelijke onderwerpen: de bestaande PHP-logica behouden terwijl de HTML-structuur veranderde, of Bootstrap-componenten toegankelijk en responsive integreren.]

## 9. Zelf aangepaste gegenereerde code
Tijdens de review moet je minstens één concrete wijziging invullen die je zelf hebt gecontroleerd of aangepast. Voorbeeld om pas te gebruiken als dit overeenkomt met jouw review: de toast wordt alleen getoond wanneer PHP een geldig voorstel heeft bevestigd; de toast mag niet bij elke paginalading verschijnen. Noteer hieronder het exacte bestand, de codewijziging en waarom je die hebt gedaan.

- Bestand: `[vul in]`
- Aangepaste code: `[plak een kort codefragment]`
- Reden: `[leg uit wat je tijdens de review hebt vastgesteld]`

## 10. Toekomstige verbeteringen
- Filmsuggesties permanent opslaan in een database.
- Een uitgebreidere zoekfunctie met filters op genre en releasejaar.
- Filmposters lokaal opslaan in de repository en aanvullende metadata via een betrouwbare filmdatabase-API.
- Geautomatiseerde tests en toegankelijkheidscontrole toevoegen.
- Deployment naar Combell configureren en de liveversie controleren.


## Afbeeldingsbronnen
De filmposters worden in deze versie rechtstreeks geladen vanaf de volgende afbeeldingsbronnen:
- Inception: https://www.originalfilmart.com/products/inception-advance-ds
- The Dark Knight: https://www.impawards.com/2008/dark_knight_ver5_xxlg.html
- Interstellar: https://www.newdvdreleasedates.com/m1441/interstellar-dvd-release-date
- Spider-Man: Into the Spider-Verse: https://www.popmovee.com/spider-man-into-the-spider-verse-2018-movie-news-and-review.html
- The Shawshank Redemption: https://filmartgallery.com/products/the-shawshank-redemption-3
- The Lion King: https://filmartgallery.com/products/the-lion-king

De afbeeldingen worden extern gehost en vereisen een internetverbinding. Controleer bij publicatie de gebruiksrechten en eventuele hotlinkbeperkingen van de afbeeldingsbronnen.
