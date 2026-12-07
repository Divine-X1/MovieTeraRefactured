# ROADMAP — Movietera

## Analyse van de legacywebsite
- PHP-catalogus met zes lokaal gedefinieerde films in `project/includes/movies.php`.
- `index.php` toont een zoekbare catalogus en verwerkt een filmsuggestie via POST.
- `movie.php` toont detailinformatie op basis van `?id=`.
- De oorspronkelijke CSS gebruikte een eigen grid en vaste breakpoints; Bootstrap en herbruikbare componenten ontbraken.
- Filmvoorstellen worden niet permanent opgeslagen. Dit blijft buiten scope.

## Refactorplan en status

### Structuur en documentatie
- [x] Legacybestanden onderbrengen in de map `project/`.
- [x] Instructies, doelgroep, stijl, stack en scope vastleggen in `AGENTS.md`.
- [x] Dit actieplan opstellen in `ROADMAP.md`.
- [x] Einddocumentatie structureren volgens de tien verplichte README-onderdelen.

### Interface en functionaliteit
- [x] Bootstrap 5.3 toevoegen via CDN.
- [x] Donker cinema-thema met goudkleurig accent en eigen typografie uitwerken.
- [x] Responsieve navigatiebalk met mobiel inklapmenu toevoegen.
- [x] Filmcatalogus ombouwen naar responsieve Bootstrap-cards en grid.
- [x] Zoekformulier toegankelijk en mobiel bruikbaar maken.
- [x] Zinvolle accordion met praktische FAQ toevoegen.
- [x] Bootstrap toast gebruiken voor feedback na een geldig filmsuggestieformulier.
- [x] Detailpagina moderniseren met responsive layout en facts-panel.
- [x] Favicon toevoegen.
- [x] Bestaande PHP-routes, filmgegevens en output-escaping behouden.

### Kwaliteitscontrole en oplevering
- [ ] PHP lokaal uitvoeren en beide pagina's handmatig controleren.
- [ ] Desktop-, tablet- en mobiele weergave controleren in een browser.
- [ ] Zoekfunctie, ongeldige film-ID en suggestieformulier handmatig testen.
- [ ] Eigen code review uitvoeren en eventuele issues oplossen.
- [ ] Duidelijke Git-commits maken en naar GitHub pushen.
- [ ] GitHub Secrets voor Combell instellen en deploymentworkflow testen.
- [ ] Live website op Combell controleren.

> De code en configuratie zijn voorbereid. De nog openstaande controles vereisen toegang tot de lokale PHP-omgeving, browser, GitHub en Combell en zijn daarom niet als uitgevoerd afgevinkt.
