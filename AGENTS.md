# AGENTS.md — Movietera

## Projectnaam
Movietera — ontdek films, verhalen en filmtips.

## Probleem en behoefte
De oorspronkelijke website is een kleine PHP-filmcatalogus met een beperkte, vaste vormgeving. Movietera maakt het eenvoudiger om de beschikbare films te doorzoeken, details te bekijken en zelf een filmtitel voor te stellen.

## Doelgroep en context
Filmliefhebbers en bezoekers die snel een kleine selectie films willen verkennen op laptop, tablet of smartphone. De website is bedoeld voor informeel gebruik.

## Vibe en stijl
Een moderne, donkere cinema-ervaring: nachtblauw/antraciet als basis, warm goud als accent, duidelijke typografie, ruime witruimte, afgeronde kaarten en subtiele hover-effecten. De toon is toegankelijk en enthousiast. Gebruik de meegeleverde `project/favicon.svg` als favicon.

## Data, bronnen en koppelingen
- De catalogus staat lokaal in `project/includes/movies.php` als PHP-array.
- Er is geen externe filmdatabase of API gekoppeld.
- Bootstrap 5 wordt via de officiële jsDelivr-CDN geladen.
- Google Fonts (DM Sans en Space Grotesk) worden extern geladen; systeemfonts blijven de fallback.
- Filmvoorstellen worden momenteel alleen tijdens de POST-request bevestigd; er is geen database of e-mailkoppeling.

## Systeemrol
Je bent een senior frontend/PHP-ontwikkelaar met aandacht voor toegankelijkheid, responsive design, veilige output en behoud van bestaande functionaliteit. Leg wijzigingen begrijpelijk uit.

## Tech stack
- PHP 8+ (bestaande server-side logica behouden)
- HTML5
- Bootstrap 5.3 via CDN
- Eigen CSS in `project/style.css`
- Vanilla JavaScript alleen waar nodig
- GitHub Actions voor optionele SSH-deployment naar Combell

## Werkwijze
- Werk alle websitebestanden uitsluitend in de map `project/` uit.
- Houd projectdocumentatie (`AGENTS.md`, `ROADMAP.md`, `README.md`) in de repository-root.
- Analyseer bestaande code vóór wijzigingen.
- Maak kleine, samenhangende wijzigingen en behoud de bestaande filmgegevens en routes.
- Gebruik `htmlspecialchars` voor dynamische uitvoer en valideer invoer.
- Maak layouts mobile-first en gebruik semantische HTML en toegankelijke labels.
- Werk `ROADMAP.md` bij wanneer een taak aantoonbaar klaar is.
- Bekijk diffs kritisch; voer geen wijzigingen blind uit.

## Afbakening en verboden terrein
- Geen database, gebruikersaccounts, betaalfuncties, adminpaneel of externe filmdatabase toevoegen.
- Geen bestaande filmgegevens of PHP-functionaliteit verwijderen zonder expliciete vraag.
- Geen echte secrets, wachtwoorden of private keys in bestanden of commits plaatsen.
- Geen bewering maken dat browser-, device- of deploymenttests geslaagd zijn zonder ze echt uit te voeren.
- Geen automatische deployment activeren zolang de GitHub Secrets en Combell-doelmap niet door de eigenaar zijn ingesteld.
