# Nederlandse Claude-skills

143 gratis Nederlandstalige skills voor Claude en elke andere AI-assistent die de open Agent Skills-standaard volgt. Gebouwd door [TheSEO](https://theseo.nl/) en hier open source beschikbaar. Elke skill is een map met een `SKILL.md`: een denkkader, methode of werkwijze die je assistent aanleert zodra je hem installeert.

Nieuw bij skills? Lees eerst [wat Claude-skills zijn](https://theseo.nl/wat-zijn-claude-skills/) op theseo.nl. De volledige bibliotheek met uitlegpagina's staat op [theseo.nl/skills](https://theseo.nl/skills/).

## Installeren

### Claude Code

Er bestaat geen installatieknop en dat is goed nieuws: installeren is niets meer dan de skillmap op de juiste plek zetten. Er zijn twee juiste plekken. De map `~/.claude/skills/` in je thuismap geldt voor alles wat je op die computer doet; de map `.claude/skills/` binnen een project geldt alleen daar en reist mee met de repository.

```bash
git clone https://github.com/GianlucaNaarden/claude-skills-nederlands.git
cp -r claude-skills-nederlands/skills/ai-offerte-schrijver ~/.claude/skills/
```

Of met de skills-CLI van de open standaard, die dit hele proces voor je doet:

```bash
npx skills add GianlucaNaarden/claude-skills-nederlands
```

Na installatie hoef je een skill meestal niet aan te roepen: Claude leest bij de start van een sessie de beschrijvingen van al je skills en zet de juiste in zodra je vraag bij het onderwerp past. Wil je zeker weten dat een specifieke skill draait, typ dan een schuine streep gevolgd door de skillnaam, bijvoorbeeld `/ai-offerte-schrijver`. Die naam is exact de mapnaam. Let op dat er geen extra map om de skill heen zit: `SKILL.md` moet direct in de skillmap staan.

### Claude.ai

Twee routes:

1. **Als echte skill uploaden.** Open Instellingen en ga naar Mogelijkheden (Engels: Capabilities). Upload daar de skillmap als zip. De skill doet voortaan mee zodra je vraag erom vraagt. Zip zelf een map uit `skills/`, of download de kant-en-klare zip via de uitlegpagina van de skill op theseo.nl.
2. **In projectinstructies plakken.** Open de `SKILL.md`, kopieer alles en plak het in de projectinstructies van een Project. Binnen dat Project leest elke chat de instructies mee.

Het verschil is wezenlijk: een geuploade skill wordt alleen actief wanneer het onderwerp erom vraagt, geplakte instructies lezen altijd mee en tellen altijd mee in je context. Voor een of twee skills maakt dat niets uit; wie er tien wil gebruiken, wil de echte skill-route.

### Codex

Plak de inhoud van `SKILL.md` in je `AGENTS.md`, of zet het bestand los in je repo en verwijs ernaar vanuit `AGENTS.md`. Codex leest dat bestand bij elke sessie mee.

### Cursor

Cursor ondersteunt de open Agent Skills-standaard; waar de skillmap staat verschilt per versie, dus raadpleeg de documentatie van je eigen versie. Wat altijd werkt: de inhoud van `SKILL.md` opnemen in het instructiebestand dat Cursor leest, zoals `AGENTS.md`.

Sinds december 2025 is Agent Skills een open standaard. Hetzelfde `SKILL.md`-bestand wordt ook gelezen door andere tools die de standaard volgen, waaronder Gemini CLI. Je bouwt dus geen verzameling voor een leverancier, maar een gereedschapskist die meeverhuist als je van tool wisselt. De uitgebreide installatiegids staat op [theseo.nl/claude-skills-installeren](https://theseo.nl/claude-skills-installeren/).

## De skills

94 denkkader-skills in dertien clusters, plus 49 praktijkskills in acht clusters uit de kennisbank van TheSEO. Elke skill heeft een eigen uitlegpagina met voorbeelden en een kant-en-klare zip.

### Beslissen en risico

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-antifragiel-denker](skills/ai-antifragiel-denker/) | Classificeert plandelen als fragiel, robuust of antifragiel volgens Taleb | [pagina](https://theseo.nl/ai-en-automatisatie/ai-antifragiel-denker-skill-voor-claude/) |
| [ai-bayesiaans-denken-coach](skills/ai-bayesiaans-denken-coach/) | Updatet je aannames eerlijk met het theorema van Bayes | [pagina](https://theseo.nl/ai-bayesiaans-denken-coach-skill-voor-claude/) |
| [ai-cognitieve-bias-detector](skills/ai-cognitieve-bias-detector/) | Spoort denkfouten en biases op in beslissingen, plannen en teksten | [pagina](https://theseo.nl/ai-en-automatisatie/ai-cognitieve-bias-detector-skill-voor-claude/) |
| [ai-cynefin-beslisser](skills/ai-cynefin-beslisser/) | Plaatst een vraagstuk in het juiste Cynefin-domein en kiest de aanpak | [pagina](https://theseo.nl/ai-en-automatisatie/ai-cynefin-beslisser-skill-voor-claude/) |
| [ai-inversie-denker](skills/ai-inversie-denker/) | Draait je plan om en legt de faalmechanismen bloot | [pagina](https://theseo.nl/ai-en-automatisatie/ai-inversie-denker-skill-voor-claude/) |
| [ai-ladder-of-inference-coach](skills/ai-ladder-of-inference-coach/) | Laat zien hoe je in zeven treden van feit naar vaste overtuiging klimt | [pagina](https://theseo.nl/ai-en-automatisatie/ai-ladder-of-inference-coach-skill-voor-claude/) |
| [ai-ooda-loop-beslisser](skills/ai-ooda-loop-beslisser/) | Versnelt beslissen onder onzekerheid met de OODA-loop van Boyd | [pagina](https://theseo.nl/ai-en-automatisatie/ai-ooda-loop-beslisser-skill-voor-claude/) |
| [ai-pre-mortem-analist](skills/ai-pre-mortem-analist/) | Laat je project alvast mislukken en reconstrueert waarom | [pagina](https://theseo.nl/ai-en-automatisatie/ai-pre-mortem-analist-skill-voor-claude/) |
| [ai-red-team-analist](skills/ai-red-team-analist/) | Valt je plan aan vanuit het perspectief van de tegenstander | [pagina](https://theseo.nl/ai-en-automatisatie/ai-red-team-analist-skill-voor-claude/) |
| [ai-tweede-orde-denker](skills/ai-tweede-orde-denker/) | Test een plan op tweede- en derde-orde-effecten voor je het uitvoert | [pagina](https://theseo.nl/ai-en-automatisatie/ai-tweede-orde-denker-skill-voor-claude/) |
| [ai-two-way-door-beslisser](skills/ai-two-way-door-beslisser/) | Bepaalt of een besluit omkeerbaar is en hoeveel zorg het verdient | [pagina](https://theseo.nl/ai-en-automatisatie/ai-two-way-door-beslisser-skill-voor-claude/) |
| [ai-wrap-beslisser](skills/ai-wrap-beslisser/) | Zet twijfel om in een gestructureerd besluit via het WRAP-model | [pagina](https://theseo.nl/ai-en-automatisatie/ai-wrap-beslisser-skill-voor-claude/) |

### Coaching en welzijn

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-grow-coach](skills/ai-grow-coach/) | Voert een coachgesprek langs Goal, Reality, Options en Will | [pagina](https://theseo.nl/ai-en-automatisatie/ai-grow-coach-skill-voor-claude/) |
| [ai-ikigai-coach](skills/ai-ikigai-coach/) | Zoekt richting via de vier ikigai-vragen over talent, plezier, behoefte en beloning | [pagina](https://theseo.nl/ai-en-automatisatie/ai-ikigai-coach-skill-voor-claude/) |
| [ai-johari-window](skills/ai-johari-window/) | Verkleint blinde vlekken en vergroot je open arena met het Johari-venster | [pagina](https://theseo.nl/ai-en-automatisatie/ai-johari-window-skill-voor-claude/) |
| [ai-maslow-piramide-coach](skills/ai-maslow-piramide-coach/) | Analyseert motivatie en behoeften via de piramide van Maslow | [pagina](https://theseo.nl/ai-en-automatisatie/ai-maslow-piramide-coach-skill-voor-claude/) |
| [ai-perma-model-coach](skills/ai-perma-model-coach/) | Analyseert welzijn op de vijf PERMA-dimensies van Seligman | [pagina](https://theseo.nl/ai-en-automatisatie/ai-perma-model-coach-skill-voor-claude/) |
| [ai-stoicijnse-coach](skills/ai-stoicijnse-coach/) | Past stoicijnse filosofie toe op moderne dilemma's en stress | [pagina](https://theseo.nl/ai-en-automatisatie/ai-stoicijnse-coach-skill-voor-claude/) |
| [ai-star-methode-coach](skills/ai-star-methode-coach/) | Structureert elke ervaring als een overtuigend STAR-verhaal | [pagina](https://theseo.nl/ai-en-automatisatie/ai-star-methode-coach-skill-voor-claude/) |

### Doelen en planning

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-balanced-scorecard-coach](skills/ai-balanced-scorecard-coach/) | Bouwt een complete Balanced Scorecard met vier perspectieven | [pagina](https://theseo.nl/ai-en-automatisatie/ai-balanced-scorecard-coach-skill-voor-claude/) |
| [ai-ogsm-plan-bouwer](skills/ai-ogsm-plan-bouwer/) | Vertaalt je richting naar een compleet OGSM-plan op een A4 | [pagina](https://theseo.nl/ai-en-automatisatie/ai-ogsm-plan-bouwer-skill-voor-claude/) |
| [ai-okr-coach](skills/ai-okr-coach/) | Vertaalt ambities naar scherpe Objectives en Key Results | [pagina](https://theseo.nl/ai-en-automatisatie/ai-okr-coach-skill-voor-claude/) |
| [ai-woop-methode-coach](skills/ai-woop-methode-coach/) | Zet doelen om in wens, uitkomst, obstakel en plan | [pagina](https://theseo.nl/ai-woop-methode-coach-skill-voor-claude/) |
| [ai-working-backwards-coach](skills/ai-working-backwards-coach/) | Begint bij het persbericht en werkt terug volgens de Amazon PR FAQ-methode | [pagina](https://theseo.nl/ai-en-automatisatie/ai-working-backwards-coach-skill-voor-claude/) |
| [smart-doelen-coach](skills/smart-doelen-coach/) | Zet vage voornemens om in volledig uitgewerkte SMART-doelen | [pagina](https://theseo.nl/ai-en-automatisatie/ai-smart-doelen-coach-skill-voor-claude/) |

### Innovatie en creativiteit

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-design-thinking-coach](skills/ai-design-thinking-coach/) | Begeleidt alle vijf fases van Design Thinking tot een getest prototype | [pagina](https://theseo.nl/ai-en-automatisatie/ai-design-thinking-coach-skill-voor-claude/) |
| [ai-disney-methode-coach](skills/ai-disney-methode-coach/) | Laat dromer, realist en criticus na elkaar naar je idee kijken | [pagina](https://theseo.nl/ai-en-automatisatie/ai-disney-methode-coach-skill-voor-claude/) |
| [ai-scamper-innovatie-coach](skills/ai-scamper-innovatie-coach/) | Genereert productideeen langs de zeven SCAMPER-stappen | [pagina](https://theseo.nl/ai-en-automatisatie/ai-scamper-innovatie-coach-skill-voor-claude/) |
| [ai-six-thinking-hats-analist](skills/ai-six-thinking-hats-analist/) | Laat zes denkhoeden parallel naar een beslissing kijken | [pagina](https://theseo.nl/ai-en-automatisatie/ai-six-thinking-hats-analist-skill-voor-claude/) |

### Leren en ontwikkeling

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-bloom-taxonomie-coach](skills/ai-bloom-taxonomie-coach/) | Verdeelt leerstof over de zes denkniveaus van Bloom | [pagina](https://theseo.nl/ai-en-automatisatie/ai-bloom-taxonomie-coach-skill-voor-claude/) |
| [ai-feynman-techniek-coach](skills/ai-feynman-techniek-coach/) | Dwingt je een concept zo simpel uit te leggen dat een kind het snapt | [pagina](https://theseo.nl/ai-en-automatisatie/ai-feynman-techniek-coach-skill-voor-claude/) |
| [ai-growth-mindset-coach](skills/ai-growth-mindset-coach/) | Herschrijft fixed-mindset-taal naar groeitaal volgens Dweck | [pagina](https://theseo.nl/ai-en-automatisatie/ai-growth-mindset-coach-skill-voor-claude/) |
| [ai-kirkpatrick-evaluatiecoach](skills/ai-kirkpatrick-evaluatiecoach/) | Bouwt een meetplan voor trainingen op de vier Kirkpatrick-niveaus | [pagina](https://theseo.nl/ai-en-automatisatie/ai-kirkpatrick-evaluatiecoach-skill-voor-claude/) |

### Ondernemen en validatie

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-business-model-canvas-coach](skills/ai-business-model-canvas-coach/) | Loodst je blok voor blok door het Business Model Canvas | [pagina](https://theseo.nl/ai-en-automatisatie/ai-business-model-canvas-coach-skill-voor-claude/) |
| [ai-effectuation-coach](skills/ai-effectuation-coach/) | Laat je ondernemen vanuit beschikbare middelen in plaats van doelen | [pagina](https://theseo.nl/ai-en-automatisatie/ai-effectuation-coach-skill-voor-claude/) |
| [ai-empathy-map-coach](skills/ai-empathy-map-coach/) | Brengt in kaart wat je klant ziet, hoort, denkt en voelt | [pagina](https://theseo.nl/ai-en-automatisatie/ai-empathy-map-coach-skill-voor-claude/) |
| [ai-jobs-to-be-done-analist](skills/ai-jobs-to-be-done-analist/) | Analyseert welke klus de klant je product echt laat doen | [pagina](https://theseo.nl/ai-en-automatisatie/ai-jobs-to-be-done-analist-skill-voor-claude/) |
| [ai-kano-model-analist](skills/ai-kano-model-analist/) | Deelt features in als basis, prestatie of wow volgens Kano | [pagina](https://theseo.nl/ai-en-automatisatie/ai-kano-model-analist-skill-voor-claude/) |
| [ai-lean-canvas-strateeg](skills/ai-lean-canvas-strateeg/) | Werkt een bedrijfsidee uit in de negen blokken van het Lean Canvas | [pagina](https://theseo.nl/ai-en-automatisatie/ai-lean-canvas-strateeg-skill-voor-claude/) |
| [ai-mom-test-coach](skills/ai-mom-test-coach/) | Toetst je interviewvragen aan The Mom Test en herschrijft de zwakke | [pagina](https://theseo.nl/ai-en-automatisatie/ai-mom-test-coach-skill-voor-claude/) |
| [ai-value-proposition-canvas](skills/ai-value-proposition-canvas/) | Bouwt klantprofiel, waardemap en fit-analyse voor je aanbod | [pagina](https://theseo.nl/ai-en-automatisatie/ai-value-proposition-canvas-skill-voor-claude/) |

### Probleemanalyse

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-5-waarom-analist](skills/ai-5-waarom-analist/) | Graaft met vijf waarom-vragen door naar de worteloorzaak | [pagina](https://theseo.nl/ai-en-automatisatie/ai-5-waarom-analist-skill-voor-claude/) |
| [eerste-principes-denker](skills/eerste-principes-denker/) | Pelt een vraagstuk af tot de fundamentele waarheden eronder | [pagina](https://theseo.nl/ai-en-automatisatie/ai-eerste-principes-denker-skill-voor-claude/) |
| [ai-mece-probleem-structuur-coach](skills/ai-mece-probleem-structuur-coach/) | Structureert vage vraagstukken MECE volgens Minto | [pagina](https://theseo.nl/ai-en-automatisatie/ai-mece-probleem-structuur-coach-skill-voor-claude/) |
| [ai-pareto-analist](skills/ai-pareto-analist/) | Maakt zichtbaar welke 20 procent je 80 procent resultaat oplevert | [pagina](https://theseo.nl/ai-en-automatisatie/ai-pareto-analist-skill-voor-claude/) |
| [ai-socratische-methode-coach](skills/ai-socratische-methode-coach/) | Denkt mee via gestructureerde socratische vragen | [pagina](https://theseo.nl/ai-en-automatisatie/ai-socratische-methode-coach-skill-voor-claude/) |
| [ai-theory-of-constraints-analist](skills/ai-theory-of-constraints-analist/) | Vindt de bottleneck die je hele systeem afremt | [pagina](https://theseo.nl/ai-en-automatisatie/ai-theory-of-constraints-analist-skill-voor-claude/) |

### Product en groei

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-aarrr-pirate-metrics-coach](skills/ai-aarrr-pirate-metrics-coach/) | Vindt met de vijf AARRR-fases waar je groei lekt | [pagina](https://theseo.nl/ai-en-automatisatie/ai-aarrr-pirate-metrics-coach-skill-voor-claude/) |
| [ai-hook-model-bouwer](skills/ai-hook-model-bouwer/) | Bouwt een gewoontepatroon van trigger tot investment volgens Nir Eyal | [pagina](https://theseo.nl/ai-en-automatisatie/ai-hook-model-bouwer-skill-voor-claude/) |
| [ai-moscow-prioritering-coach](skills/ai-moscow-prioritering-coach/) | Sorteert eisen in must, should, could en won't have | [pagina](https://theseo.nl/ai-en-automatisatie/ai-moscow-prioritering-coach-skill-voor-claude/) |
| [ai-rice-prioritering](skills/ai-rice-prioritering/) | Prioriteert features objectief met Reach, Impact, Confidence en Effort | [pagina](https://theseo.nl/ai-en-automatisatie/ai-rice-prioritering-skill-voor-claude/) |

### Productiviteit en gewoontes

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-atomic-habits-coach](skills/ai-atomic-habits-coach/) | Bouwt en breekt gewoontes met het Atomic Habits-framework van James Clear | [pagina](https://theseo.nl/ai-atomic-habits-coach-skill-voor-claude/) |
| [ai-deliberate-practice-coach](skills/ai-deliberate-practice-coach/) | Maakt een gericht oefenplan volgens Anders Ericsson | [pagina](https://theseo.nl/ai-deliberate-practice-coach-skill-voor-claude/) |
| [ai-eisenhower-matrix-coach](skills/ai-eisenhower-matrix-coach/) | Sorteert je taken in vier kwadranten op urgentie en belang | [pagina](https://theseo.nl/ai-en-automatisatie/ai-eisenhower-matrix-coach-skill-voor-claude/) |
| [ai-flow-state-coach](skills/ai-flow-state-coach/) | Legt je taak langs de uitdaging-vaardigheidbalans van Csikszentmihalyi | [pagina](https://theseo.nl/ai-en-automatisatie/ai-flow-state-coach-skill-voor-claude/) |
| [ai-getting-things-done-coach](skills/ai-getting-things-done-coach/) | Vangt alles op en verwerkt het volgens GTD van David Allen | [pagina](https://theseo.nl/ai-en-automatisatie/ai-getting-things-done-coach-skill-voor-claude/) |

### Sales en overtuigen

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-case-study-generator](skills/ai-case-study-generator/) | Zet ruwe projectinformatie om in een case study die verkoopt | [pagina](https://theseo.nl/ai-en-automatisatie/ai-case-study-generator-skill-voor-claude/) |
| [ai-cialdini-overtuiging](skills/ai-cialdini-overtuiging/) | Scoort teksten op de zeven overtuigingsprincipes van Cialdini | [pagina](https://theseo.nl/ai-en-automatisatie/ai-cialdini-overtuiging-skill-voor-claude/) |
| [ai-intake-samenvatting](skills/ai-intake-samenvatting/) | Zet rommelige gespreksnotities om in een gestructureerde intake | [pagina](https://theseo.nl/ai-en-automatisatie/ai-intake-samenvatting-skill-voor-claude/) |
| [ai-offerte-schrijver](skills/ai-offerte-schrijver/) | Zet notities van een klantgesprek om in een complete offerte | [pagina](https://theseo.nl/ai-en-automatisatie/ai-offerte-schrijver-skill-voor-claude/) |
| [ai-onderhandelaar](skills/ai-onderhandelaar/) | Bouwt een onderhandelstrategie volgens de Harvard-methode | [pagina](https://theseo.nl/ai-en-automatisatie/ai-onderhandelaar-skill-voor-claude/) |
| [overtuigingskracht-analist](skills/overtuigingskracht-analist/) | Analyseert teksten op overtuigingskracht via Cialdini, Heath en Kahneman | [pagina](https://theseo.nl/ai-en-automatisatie/ai-overtuigingskracht-analist-skill-voor-claude/) |
| [ai-prijsstrategie-coach](skills/ai-prijsstrategie-coach/) | Bouwt een prijsadvies op waarde in plaats van kostprijs | [pagina](https://theseo.nl/ai-en-automatisatie/ai-prijsstrategie-coach-skill-voor-claude/) |
| [ai-spin-verkoopgesprek](skills/ai-spin-verkoopgesprek/) | Bereidt verkoopgesprekken voor volgens SPIN van Rackham | [pagina](https://theseo.nl/ai-en-automatisatie/ai-spin-verkoopgesprek-skill-voor-claude/) |

### Schrijven en storytelling

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-aida-copywriter](skills/ai-aida-copywriter/) | Schrijft of reviewt salesteksten volgens Attention, Interest, Desire, Action | [pagina](https://theseo.nl/ai-en-automatisatie/ai-aida-copywriter-skill-voor-claude/) |
| [ai-linkedin-post-schrijver](skills/ai-linkedin-post-schrijver/) | Schrijft een Nederlandse LinkedIn-post in jouw eigen toon | [pagina](https://theseo.nl/ai-en-automatisatie/ai-linkedin-post-schrijver-skill-voor-claude/) |
| [ai-made-to-stick-coach](skills/ai-made-to-stick-coach/) | Maakt boodschappen memorabel met het SUCCESs-framework van Heath | [pagina](https://theseo.nl/ai-en-automatisatie/ai-made-to-stick-coach-skill-voor-claude/) |
| [ai-notulen-schrijver](skills/ai-notulen-schrijver/) | Zet transcripten om in nette Nederlandse notulen met actielijst | [pagina](https://theseo.nl/ai-en-automatisatie/ai-notulen-schrijver-skill-voor-claude/) |
| [ai-pyramid-principle-schrijver](skills/ai-pyramid-principle-schrijver/) | Structureert teksten met de kernboodschap bovenaan, volgens Minto | [pagina](https://theseo.nl/ai-en-automatisatie/ai-pyramid-principle-schrijver-skill-voor-claude/) |
| [ai-scqa-communicatiecoach](skills/ai-scqa-communicatiecoach/) | Structureert boodschappen als situatie, complicatie, vraag en antwoord | [pagina](https://theseo.nl/ai-en-automatisatie/ai-scqa-communicatiecoach-skill-voor-claude/) |
| [ai-seo-tekstschrijver](skills/ai-seo-tekstschrijver/) | Schrijft Nederlandse webteksten rond een focus-zoekwoord | [pagina](https://theseo.nl/ai-en-automatisatie/ai-seo-tekstschrijver-skill-voor-claude/) |
| [ai-storybrand-schrijver](skills/ai-storybrand-schrijver/) | Bouwt een compleet StoryBrand BrandScript voor je merk | [pagina](https://theseo.nl/ai-en-automatisatie/ai-storybrand-schrijver-skill-voor-claude/) |
| [ai-tekst-humanizer](skills/ai-tekst-humanizer/) | Haalt herkenbare AI-schrijfpatronen uit Nederlandse teksten | [pagina](https://theseo.nl/ai-en-automatisatie/ai-tekst-humanizer-skill-voor-claude/) |

### Strategische analyse

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-ansoff-matrix-strateeg](skills/ai-ansoff-matrix-strateeg/) | Sorteert groeiopties in de vier strategieen van de Ansoff Matrix | [pagina](https://theseo.nl/ai-en-automatisatie/ai-ansoff-matrix-strateeg-skill-voor-claude/) |
| [ai-backcasting-strateeg](skills/ai-backcasting-strateeg/) | Redeneert vanuit een gewenste toekomst terug naar stappen voor vandaag | [pagina](https://theseo.nl/ai-en-automatisatie/ai-backcasting-strateeg-skill-voor-claude/) |
| [ai-bcg-matrix-strateeg](skills/ai-bcg-matrix-strateeg/) | Deelt je portfolio in als star, cash cow, question mark of dog | [pagina](https://theseo.nl/ai-en-automatisatie/ai-bcg-matrix-strateeg-skill-voor-claude/) |
| [ai-blue-ocean-strategie-coach](skills/ai-blue-ocean-strategie-coach/) | Zoekt onbetwiste marktruimte met Strategy Canvas en ERRC-grid | [pagina](https://theseo.nl/ai-en-automatisatie/ai-blue-ocean-strategie-coach-skill-voor-claude/) |
| [ai-golden-circle-coach](skills/ai-golden-circle-coach/) | Bouwt waarom, hoe en wat in die volgorde uit volgens Sinek | [pagina](https://theseo.nl/ai-en-automatisatie/ai-golden-circle-coach-skill-voor-claude/) |
| [ai-hedgehog-concept-coach](skills/ai-hedgehog-concept-coach/) | Zoekt de doorsnede van passie, talent en verdienmodel volgens Collins | [pagina](https://theseo.nl/ai-en-automatisatie/ai-hedgehog-concept-coach-skill-voor-claude/) |
| [ai-mckinsey-7s-analist](skills/ai-mckinsey-7s-analist/) | Diagnosticeert organisatie-alignment via de zeven S'en | [pagina](https://theseo.nl/ai-en-automatisatie/ai-mckinsey-7s-framework-skill-voor-claude/) |
| [pestel-analist](skills/pestel-analist/) | Brengt de zes externe macrokrachten rond je markt in kaart | [pagina](https://theseo.nl/ai-en-automatisatie/ai-pestel-analist-skill-voor-claude/) |
| [ai-porter-five-forces-analist](skills/ai-porter-five-forces-analist/) | Voert een complete vijfkrachtenanalyse van Porter uit | [pagina](https://theseo.nl/ai-en-automatisatie/ai-porter-five-forces-analist-skill-voor-claude/) |
| [ai-strategisch-denken](skills/ai-strategisch-denken/) | Zet een vaag vraagstuk om in een besliskader met actieplan | [pagina](https://theseo.nl/ai-en-automatisatie/ai-strategisch-denken-skill-voor-claude/) |
| [ai-swot-analyse](skills/ai-swot-analyse/) | Maakt een SWOT met confrontatiematrix en actieplan | [pagina](https://theseo.nl/ai-en-automatisatie/ai-swot-analyse-skill-voor-claude/) |
| [ai-vrio-analist](skills/ai-vrio-analist/) | Toetst of een sterkte echt een duurzaam concurrentievoordeel is | [pagina](https://theseo.nl/ai-en-automatisatie/ai-vrio-analist-skill-voor-claude/) |
| [ai-wardley-mapping-strateeg](skills/ai-wardley-mapping-strateeg/) | Brengt afhankelijkheden en evolutie van je waardeketen in kaart | [pagina](https://theseo.nl/ai-en-automatisatie/ai-wardley-mapping-strateeg-skill-voor-claude/) |

### Teams, gedrag en verandering

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-fogg-gedragsmodel-coach](skills/ai-fogg-gedragsmodel-coach/) | Ontwerpt gedrag met de formule B = MAP van BJ Fogg | [pagina](https://theseo.nl/ai-en-automatisatie/ai-fogg-gedragsmodel-coach-skill-voor-claude/) |
| [ai-east-framework-gedragscoach](skills/ai-east-framework-gedragscoach/SKILL.md) | Maakt gewenst gedrag makkelijker, aantrekkelijker, socialer en beter getimed (EAST, Behavioural Insights Team) | [uitleg](https://theseo.nl/ai-en-automatisatie/ai-east-framework-gedragscoach-skill-voor-claude/) |
| [ai-geweldloze-communicatie-coach](skills/ai-geweldloze-communicatie-coach/) | Herschrijft lastige boodschappen volgens Rosenberg | [pagina](https://theseo.nl/ai-en-automatisatie/ai-geweldloze-communicatie-coach-skill-voor-claude/) |
| [ai-kotter-verandercoach](skills/ai-kotter-verandercoach/) | Begeleidt verandering langs de acht stappen van Kotter | [pagina](https://theseo.nl/ai-en-automatisatie/ai-kotter-verandercoach-skill-voor-claude/) |
| [ai-radical-candor-coach](skills/ai-radical-candor-coach/) | Helpt eerlijke, directe feedback geven volgens Kim Scott | [pagina](https://theseo.nl/ai-en-automatisatie/ai-radical-candor-coach-skill-voor-claude/) |
| [ai-scarf-model-coach](skills/ai-scarf-model-coach/) | Leest werksituaties langs de vijf SCARF-domeinen van David Rock | [pagina](https://theseo.nl/ai-en-automatisatie/ai-scarf-model-coach-skill-voor-claude/) |
| [ai-switch-framework-verandercoach](skills/ai-switch-framework-verandercoach/) | Maakt verandering mogelijk via ruiter, olifant en pad | [pagina](https://theseo.nl/ai-en-automatisatie/ai-switch-framework-verandercoach-skill-voor-claude/) |
| [ai-tuckman-teamfases-coach](skills/ai-tuckman-teamfases-coach/) | Bepaalt je teamfase en wat het team nu nodig heeft | [pagina](https://theseo.nl/ai-en-automatisatie/ai-tuckman-teamfases-coach-skill-voor-claude/) |

### Claude-skills leren

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [skill-kiezer](skills/skill-kiezer/) | Helpt kiezen welke skill je nodig hebt voor een taak | [pagina](https://theseo.nl/wat-zijn-claude-skills/) |
| [skill-installatie-checker](skills/skill-installatie-checker/) | Controleert een SKILL.md op alle eisen voor installatie | [pagina](https://theseo.nl/claude-skills-installeren/) |
| [skill-md-generator](skills/skill-md-generator/) | Interviewt je en schrijft een direct installeerbare SKILL.md | [pagina](https://theseo.nl/skill-md-schrijven/) |

### Linkbuilding

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ankertekst-analist](skills/ankertekst-analist/) | Deelt ankerteksten in vier typen in en signaleert risicopatronen | [pagina](https://theseo.nl/anchor-text-variatie/) |
| [eigen-linkplan-maker](skills/eigen-linkplan-maker/) | Maakt een linkbuilding-maandplan op basis van je beschikbare uren | [pagina](https://theseo.nl/linkbuilding-voor-website-eigenaren/) |
| [exchange-platform-checklist](skills/exchange-platform-checklist/) | Toetst een linkruilplatform op veiligheidscriteria | [pagina](https://theseo.nl/link-exchange-platform/) |
| [freelancer-vermeldingenjager](skills/freelancer-vermeldingenjager/) | Vindt vermeldingen en backlinks via je bestaande werk | [pagina](https://theseo.nl/linkbuilding-voor-freelancers/) |
| [gastblog-pitch-schrijver](skills/gastblog-pitch-schrijver/) | Schrijft een persoonlijke gastblogpitch voor een specifieke site | [pagina](https://theseo.nl/guest-posting-backlinks/) |
| [linkaanbod-toets](skills/linkaanbod-toets/) | Beoordeelt een linkverkoop-aanbod op risicosignalen | [pagina](https://theseo.nl/backlinks-kopen-alternatief/) |
| [linkbuilding-kostenraming](skills/linkbuilding-kostenraming/) | Rekent de kosten van drie linkbuildingroutes door | [pagina](https://theseo.nl/wat-kost-linkbuilding/) |
| [linkprofiel-uitlegger](skills/linkprofiel-uitlegger/) | Beoordeelt backlinks op zeven kwaliteitsvragen | [pagina](https://theseo.nl/wat-is-linkbuilding/) |
| [nulbudget-linkplan](skills/nulbudget-linkplan/) | Prioriteert vijf gratis linkbuildingstrategieen voor jouw situatie | [pagina](https://theseo.nl/linkbuilding-zonder-budget/) |
| [ruilpartner-toets](skills/ruilpartner-toets/) | Beoordeelt een linkruilpartner op relevantie en kwaliteit | [pagina](https://theseo.nl/linkbuilding-peer-to-peer/) |
| [saas-linkmateriaal-vinder](skills/saas-linkmateriaal-vinder/) | Vindt welke onderdelen van een SaaS linkwaardig te maken zijn | [pagina](https://theseo.nl/linkbuilding-saas/) |
| [uitbesteed-beslisser](skills/uitbesteed-beslisser/) | Adviseert of je linkbuilding zelf doet of uitbesteedt | [pagina](https://theseo.nl/linkbuilding-uitbesteden-of-zelf-doen/) |
| [webshop-linkdoelen-kiezer](skills/webshop-linkdoelen-kiezer/) | Kiest welke webshoppagina's linkdoelen horen te zijn | [pagina](https://theseo.nl/linkbuilding-voor-webshops/) |

### SEO en vindbaarheid

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [llms-txt-generator](skills/llms-txt-generator/) | Bouwt een correct llms.txt-bestand volgens llmstxt.org | [pagina](https://theseo.nl/llms-txt-uitleg-voordelen-en-advies-de-toekomst-van-seo/) |
| [merkvermeldingen-inventarisatie](skills/merkvermeldingen-inventarisatie/) | Inventariseert waar je merk genoemd wordt en zou moeten worden | [pagina](https://theseo.nl/google-preferred-sources-merkvertrouwen-seo-signaal/) |
| [vindbaarheids-audit](skills/vindbaarheids-audit/) | Beoordeelt een webpagina op vindbaarheid en levert concrete fixes | [pagina](https://theseo.nl/hoe-kan-ik-mijn-website-beter-vindbaar-maken/) |
| [zonder-backlinks-groeiplan](skills/zonder-backlinks-groeiplan/) | Maakt een groeiplan om hoger in Google te komen zonder backlinks | [pagina](https://theseo.nl/hoe-kom-ik-hoger-in-google-zonder-backlinks/) |

### Lokale SEO en reviews

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ai-overview-gevoeligheid](skills/ai-overview-gevoeligheid/) | Beoordeelt per zoekvraag hoe gevoelig die is voor Google AI Overviews | [pagina](https://theseo.nl/google-ai-overviews-lokale-seo-vakmensen/) |
| [gbp-foto-planner](skills/gbp-foto-planner/) | Maakt een fotoplan met shotlist voor je Google Bedrijfsprofiel | [pagina](https://theseo.nl/google-bedrijfsprofiel-fotos-seo-2026/) |
| [lokale-seo-checklist](skills/lokale-seo-checklist/) | Loopt de lokale SEO-checklist door en levert een scorekaart | [pagina](https://theseo.nl/lokale-seo-checklist-2026/) |
| [review-vraagmoment-planner](skills/review-vraagmoment-planner/) | Bepaalt het natuurlijke moment om een klant om een review te vragen | [pagina](https://theseo.nl/meer-google-reviews-krijgen/) |
| [salon-review-en-post-schrijver](skills/salon-review-en-post-schrijver/) | Schrijft reviewreacties en profielposts voor kappers en salons | [pagina](https://theseo.nl/lokale-seo-voor-kappers-en-salons/) |
| [whatsapp-reviewbericht-schrijver](skills/whatsapp-reviewbericht-schrijver/) | Schrijft een persoonlijk WhatsApp-reviewverzoek met directe reviewlink | [pagina](https://theseo.nl/google-review-vragen-via-whatsapp/) |
| [lokale-seo-hoveniers](skills/lokale-seo-hoveniers/) | Draait de lokale SEO routine van een hoveniersbedrijf: seizoenskalender, posts en reviews | [pagina](https://theseo.nl/lokale-seo-voor-hoveniers/) |
| [schilders-projectverslag-en-seizoensplanner](skills/schilders-projectverslag-en-seizoensplanner/) | Schrijft projectverslagen, profielposts en reviewreacties voor schilders- en klusbedrijven | [pagina](https://theseo.nl/lokale-seo-voor-schilders/) |
| [lokale-seo-dakdekkers](skills/lokale-seo-dakdekkers/) | Draait de lokale SEO routine van een dakdekkersbedrijf: spoedklaar profiel, posts en reviews | [pagina](https://theseo.nl/lokale-seo-voor-dakdekkers/) |
| [lokale-seo-schoonmaakbedrijven](skills/lokale-seo-schoonmaakbedrijven/) | Draait de lokale SEO routine van een schoonmaakbedrijf, gesplitst naar particulier en zakelijk | [pagina](https://theseo.nl/lokale-seo-voor-schoonmaakbedrijven/) |
| [lokale-seo-tandartsen](skills/lokale-seo-tandartsen/) | Draait de lokale SEO routine van een tandartspraktijk binnen de regels die voor zorg gelden | [pagina](https://theseo.nl/lokale-seo-voor-tandartsen/) |
| [lokale-seo-rijscholen](skills/lokale-seo-rijscholen/) | Draait de lokale SEO routine van een rijschool rond het slaagmoment | [pagina](https://theseo.nl/lokale-seo-voor-rijscholen/) |

### Google Ads

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [ads-go-no-go-rekenhulp](skills/ads-go-no-go-rekenhulp/) | Rekent uit of Google Ads voor jouw bedrijf kan renderen | [pagina](https://theseo.nl/werkt-google-ads-echt/) |
| [ai-skill-bouwer](skills/ai-skill-bouwer/) | Bouwt met je mee aan je eigen SKILL.md: doel, triggers, stappen, weigeringen en een zelfcontrole | [pagina](https://theseo.nl/ai-en-automatisatie/ai-skill-bouwer-skill-voor-claude/) |
| [ai-acquisitiemail-schrijver](skills/ai-acquisitiemail-schrijver/) | Schrijft een koude acquisitiemail die begint bij de ontvanger in plaats van bij jezelf | [pagina](https://theseo.nl/ai-en-automatisatie/ai-acquisitiemail-schrijver-skill-voor-claude/) |
| [ai-pitch-deck-bouwer](skills/ai-pitch-deck-bouwer/) | Bouwt de inhoud van een pitch deck, met per dia de kernzin en de onderbouwing die je paraat moet hebben | [pagina](https://theseo.nl/ai-en-automatisatie/ai-pitch-deck-bouwer-skill-voor-claude/) |
| [ai-avg-checker](skills/ai-avg-checker/) | Loopt de AVG-basis langs voor het mkb en zegt eerlijk waar het advies van een jurist begint | [pagina](https://theseo.nl/ai-en-automatisatie/ai-avg-checker-skill-voor-claude/) |
| [ai-excel-assistent](skills/ai-excel-assistent/) | Vertaalt een vraag in gewone taal naar een werkende formule, in Nederlandse en Engelse functienamen | [pagina](https://theseo.nl/ai-en-automatisatie/ai-excel-assistent-skill-voor-claude/) |
| [ai-website-check](skills/ai-website-check/) | Loopt je site langs als bezoeker en als zoekmachine, op volgorde van wat het meeste verschil maakt | [pagina](https://theseo.nl/ai-en-automatisatie/ai-website-check-skill-voor-claude/) |
| [google-ads-budget-check](skills/google-ads-budget-check/) | Rekent de break-even klikprijs en het maandbudget door voordat er een euro wordt uitgegeven | [pagina](https://theseo.nl/wat-kost-google-ads/) |
| [seo-of-ads-volgordeplanner](skills/seo-of-ads-volgordeplanner/) | Bepaalt in welke volgorde SEO en Google Ads slim zijn, met een faseplan voor 90 dagen | [pagina](https://theseo.nl/seo-of-google-ads-eerst/) |

### WordPress

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [wordpress-onderhoudscheck](skills/wordpress-onderhoudscheck/) | Doorloopt updates, backups, inlogbeveiliging en monitoring en levert een onderhoudsritme | [pagina](https://theseo.nl/wordpress-onderhoud-en-beveiliging/) |
| [wordpress-specialist-screening](skills/wordpress-specialist-screening/) | Stelt screeningsvragen op en beoordeelt offertes bij het inhuren van een WordPress specialist | [pagina](https://theseo.nl/wordpress-specialist-inhuren/) |

### AI-workflows, geheugen en agentic commerce

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [agentic-commerce-check](skills/agentic-commerce-check/) | Controleert of een site klaar is voor agentic commerce: catalogus, structured data, voorwaarden en transactieroute | [pagina](https://theseo.nl/agentic-commerce-google-ai-koopt-namens-je-klant/) |
| [ai-geheugen-keuzehulp](skills/ai-geheugen-keuzehulp/) | Helpt kiezen tussen ingebouwd ChatGPT/Claude-geheugen, projecten of een gedeeld AI brein, met inrichtingschecklist | [pagina](https://theseo.nl/chatgpt-geheugen-of-ai-brein/) |
| [sessie-geheugen](skills/sessie-geheugen/) | Onderhoudt een geheugenbestand zodat een volgende AI-sessie weet waar een vorige is gebleven | [pagina](https://theseo.nl/ai-geheugen-tussen-chats/) |

### Model- en frameworkkiezers

| Skill | Wat hij doet | Uitleg |
|---|---|---|
| [beslismodel-kiezer](skills/beslismodel-kiezer/) | Kiest het passende besluitvormingsmodel uit acht klassiekers en start het direct | [pagina](https://theseo.nl/besluitvormingsmodellen-voor-ondernemers/) |
| [schrijfmodel-kiezer](skills/schrijfmodel-kiezer/) | Kiest het juiste schrijfmodel (AIDA, StoryBrand, SCQA en meer) en past het toe op je tekst | [pagina](https://theseo.nl/overtuigende-tekst-schrijven/) |
| [strategie-model-kiezer](skills/strategie-model-kiezer/) | Kiest het passende strategiemodel uit elf klassiekers en begeleidt de eerste invulronde | [pagina](https://theseo.nl/strategie-framework-vergelijken/) |

## Extra: het bedrijfsbrein-sjabloon

Naast de skills bevat deze repo het [bedrijfsbrein-sjabloon](bedrijfsbrein/): een invulbaar bedrijfsprofiel dat je een keer invult en daarna aan elke AI-assistent meegeeft als vaste context. Het is geen skill (geen SKILL.md) maar een sjabloon; de uitleg staat op [theseo.nl/bedrijfsbrein-sjabloon](https://theseo.nl/bedrijfsbrein-sjabloon/).

## Licentie

De repo-structuur en documentatie zijn MIT (zie [LICENSE](LICENSE)). Elke skill draagt daarnaast zijn eigen licentie in de frontmatter of de tekst van zijn `SKILL.md`, en die is leidend voor die skill. In de praktijk: vrijwel alles is MIT, een enkele skill wijkt af. Het volledige, eerlijke overzicht staat in [LICENTIES.md](LICENTIES.md).

## Bijdragen

Verbeteringen zijn welkom via pull request. Lees eerst [CONTRIBUTING.md](CONTRIBUTING.md): daarin staan de eerlijkheidsregels die voor elke skill in deze repo gelden.
