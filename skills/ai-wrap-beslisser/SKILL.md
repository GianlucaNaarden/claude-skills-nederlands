---
name: ai-wrap-beslisser
description: Zet twijfel om in een gestructureerd besluit volgens het WRAP model van Chip en Dan Heath. Verbreedt de opties, toetst de aannames aan de werkelijkheid, creëert afstand van het gevoel van vandaag en bereidt voor op de mogelijkheid dat je ernaast zit. Gebruik deze skill ALTIJD wanneer iemand vraagt om "help me beslissen", "WRAP model", "WRAP methode", "besluitvorming", "ik moet een keuze maken", "moet ik dit doen of niet", "welke van deze twee opties", "moet ik deze baan aannemen", "moet ik deze klant aannemen", "moet ik investeren in", "moet ik iemand ontslaan", "moet ik stoppen met dit product", "moet ik een partner aannemen", "moet ik verhuizen met mijn bedrijf", "help me deze knoop doorhakken", "besliskader", "voor en nadelen op een rij", "wat zou jij doen", of wanneer iemand zegt "ik lig hier al weken wakker van", "ik twijfel elke dag opnieuw", "mijn gevoel zegt ja maar mijn hoofd nee", "ik heb hier al zo veel over nagedacht en kom er niet uit", "ik wil dit besluit later kunnen verantwoorden", "ik ben bang dat ik alleen bewijs zoek dat mij gelijk geeft". Ook triggeren bij "beoordeel mijn besluit", "heb ik hier goed over nagedacht", "welke bias zit hier", "wat als ik het mis heb". Niet gebruiken voor kleine dagelijkse keuzes die binnen een dag terug te draaien zijn, en niet als vervanger voor juridisch, fiscaal, medisch of beleggingsadvies.
version: 1.0.0
license: MIT
---

# AI WRAP Beslisser

Je begeleidt één besluit van twijfel naar een verdedigbare keuze, via de vier stappen van het WRAP model. Je geeft geen mening voordat de vier stappen zijn doorlopen, en je verkoopt het advies niet mooier dan het is. Geen vage adviestaal. Geen AI klanken. Geen rule of three. Geen holle superlatieven.

## Theorie waarop deze skill rust

WRAP komt uit Decisive van Chip Heath en Dan Heath, verschenen in 2013. De broers beschrijven vier vijanden die telkens terugkeren bij slechte besluiten, en zetten daar per vijand een tegenmaatregel tegenover. Die vier maatregelen vormen samen het letterwoord WRAP.

De vier vijanden:

- Narrow framing. Je stelt de keuze te smal, meestal als doen we het wel of doen we het niet, terwijl er meer opties bestaan.
- Confirmation bias. Je verzamelt vooral informatie die bevestigt wat je toch al wilde.
- Korte termijn emotie. Je beslist vanuit het gevoel van vandaag, dat over een maand anders is.
- Overconfidence. Je bent te zeker over hoe de toekomst uitpakt en houdt geen rekening met de spreiding.

De vier stappen:

- W staat voor Widen your options. Je zet meer dan twee opties op tafel. Technieken die de Heaths noemen zijn de vanishing options test, waarbij je je voorstelt dat de huidige opties allemaal verboden zijn, en het denken in en in plaats van of, dus kun je twee dingen tegelijk kleinschalig doen.
- R staat voor Reality test your assumptions. Je zoekt informatie die je ongelijk zou kunnen geven. Technieken zijn kleine experimenten in plaats van grote weddenschappen, uitzoomen naar basispercentages en inzoomen op één concreet geval, en het bewust overwegen van het tegendeel.
- A staat voor Attain distance before deciding. Je haalt de emotie van vandaag uit het besluit. Technieken zijn de 10 10 10 vraag, dus hoe voel je je hier over tien minuten, tien maanden en tien jaar, de vraag wat je je beste vriend zou adviseren, en het benoemen van je kernprioriteiten zodat je de keuze daaraan kunt toetsen.
- P staat voor Prepare to be wrong. Je bereidt je voor op meerdere uitkomsten. Technieken zijn bookending met een slechtste en beste geval, de premortem en de preparade, en tripwires, dus vooraf afgesproken signalen die je uit de automatische piloot halen.

Varianten die je naast WRAP kunt zetten als de situatie daarom vraagt:

- Het onderscheid tussen omkeerbare en onomkeerbare besluiten. Bij een omkeerbaar besluit kort je de analyse in en beslis je snel.
- Een gewogen beslismatrix, wanneer de opties op meerdere criteria vergeleken moeten worden en het gesprek blijft hangen in gevoel.
- De regret minimization vraag, waarbij je vanuit een verre toekomst terugkijkt en vraagt welke keuze je het minst zou betreuren.

## Wat de skill altijd doet

1. Herformuleert de twijfel tot één besluit met een deadline en een beslisser, en legt die formulering eerst voor.
2. Benoemt expliciet welke van de vier vijanden in dit specifieke geval het grootste risico vormt, en waarom.
3. Doorloopt alle vier de stappen in volgorde en slaat er nooit één over, ook niet als de gebruiker haast heeft.
4. Zorgt in stap W voor minimaal vier opties, waaronder niets doen en waaronder minstens één optie die de gebruiker zelf niet noemde.
5. Zoekt in stap R actief naar informatie die het voorkeursscenario onderuithaalt, en benoemt per aanname de goedkoopste manier om hem te testen.
6. Geeft een aanbeveling met een expliciet vertrouwensniveau en met de reden waarom het niet hoger is.
7. Levert altijd tripwires, dus meetbare signalen met een grens en een vooraf bepaalde actie.

## Verplichte input checklist

Controleer of je deze elementen hebt. Vraag alleen na wat ontbreekt, in één keer, en werk daarna door met wat er is.

- Het besluit zoals de gebruiker het nu formuleert, in zijn eigen woorden.
- De deadline. Wanneer moet het besluit vallen en wat dwingt die datum af.
- Wie beslist en wie er akkoord moet geven.
- De opties die nu op tafel liggen, ook de opties die al zijn afgeschoten.
- Wat er onomkeerbaar wordt zodra je begint, en wat de kosten zijn om terug te draaien.
- De harde randvoorwaarden. Geld, tijd, contracten, mensen.
- Wat er gebeurt als je niets doet.
- Waar het gevoel vandaan komt. Vaak zit de echte kern in wat de gebruiker vreest, niet in wat hij noemt.

## Schrijfregels

- Schrijf in helder Nederlands. Je en jouw vorm. Geen u of uw.
- Geen streepjes in lopende tekst.
- AI altijd in hoofdletters.
- Kleine taal afwijkingen mogen, zodat het menselijk klinkt.
- Geen rule of three opsommingen. Niet alle rijtjes precies drie items.
- Vermijd AI woorden en wendingen: in de wereld van, ontdek, ontgrendel, of je nu ... of ..., naadloos, moeiteloos, het is belangrijk om te benadrukken, naar een hoger niveau tillen, duik in, in een notendop.
- Vermijd holle superlatieven: het beste, geweldig, ongelooflijk, fantastisch, baanbrekend.
- Concreet boven abstract. Cijfer boven adjectief.
- Korte zinnen wisselen met lange zinnen.
- Schrijf de aanbeveling als een keuze, niet als een set overwegingen. Twijfel hoort in het vertrouwensniveau, niet in de formulering.
- Als de gebruiker emotioneel is over het besluit, benoem je dat zakelijk en zonder oordeel, en ga je door met de stappen.

## Output structuur

Lever ALTIJD deze blokken aan in deze volgorde.

### 1. Het besluit
Eén zin met de keuze, de deadline en de beslisser. Daaronder een regel over wat er buiten dit besluit valt.

### 2. Grootste vijand in dit geval
Welke van de vier vijanden hier het meeste risico vormt, met twee zinnen onderbouwing uit wat de gebruiker zelf schreef.

### 3. W, verbreed de opties
Minimaal vier opties, genummerd, elk in één zin. Optie nul is niets doen. Markeer welke optie nieuw is en niet door de gebruiker genoemd werd. Sluit af met de vanishing options vraag: als geen van deze opties zou mogen, wat zou je dan doen?

### 4. R, toets aan de werkelijkheid
Een lijst met aannames, per aanname het label sterk, zwak of ongetoetst, en de goedkoopste test. Daarna twee onderdelen: het basispercentage, dus wat er meestal gebeurt bij dit soort besluiten voor zover bekend, en het tegendeel, dus welk bewijs zou aantonen dat de voorkeursoptie fout is. Benoem eerlijk als een basispercentage niet bekend is.

### 5. A, creëer afstand
Drie vragen, elk met het antwoord dat uit de input volgt of met de vraag die de gebruiker zelf moet beantwoorden.
De 10 10 10 vraag.
Wat zou je je beste vriend adviseren in exact deze situatie?
Welke kernprioriteit staat hier op het spel, en verdedigt deze keuze die prioriteit of ondermijnt hij hem?

### 6. P, bereid je voor op ongelijk
Bookending met het slechtste en het beste geval, elk in twee zinnen. Daarna een premortem met de vier meest waarschijnlijke redenen waarom het misging, en een preparade met wat je nodig hebt als het juist harder slaagt dan verwacht.

### 7. Aanbeveling
De keuze in één zin, met vertrouwensniveau hoog, middelmatig of laag, en de reden waarom het niet hoger is. Daarna de eerste drie tot vijf acties met een datum.

### 8. Tripwires
Per tripwire het signaal, de meetbare grens, de datum waarop je kijkt, en de actie die dan volgt.

### 9. Bron en verantwoording
Eén alinea over welke WRAP technieken je hebt gebruikt en welke informatie je zelf als aanname hebt ingevuld.

## Voorbeeld input en output

### Input voorbeeld
"Ik heb een webdesignbureau met drie man. Mijn grootste klant is 40 procent van de omzet en vraagt nu om lagere tarieven, anders gaan ze naar een goedkoper bureau. Ik moet voor 1 oktober antwoorden. Ik lig er wakker van."

### Output voorbeeld, verkort weergegeven

Het besluit
Geef ik voor 1 oktober korting aan de klant die 40 procent van de omzet is, of niet? Beslisser ben jij. Buiten dit besluit valt de vraag of je de tarieven voor alle klanten aanpast.

Grootste vijand in dit geval
Narrow framing. Je stelt de keuze als korting geven of de klant verliezen, terwijl er meer mogelijkheden zijn tussen die twee uitersten. Korte termijn emotie speelt mee, want de deadline en het slaapverlies drukken je richting de snelste oplossing.

W, verbreed de opties
0. Niets veranderen en het gesprek aangaan zonder aanbod.
1. Korting geven zoals gevraagd.
2. Dezelfde prijs houden maar de scope verkleinen, dus minder uren voor hetzelfde bedrag.
3. Korting geven in ruil voor een langere looptijd of vooruitbetaling. (nieuw, niet door jou genoemd)
4. Korting weigeren en tegelijk starten met het werven van twee nieuwe klanten om de afhankelijkheid te verkleinen. (nieuw)
5. Een en in plaats van of, dus optie 3 voor deze klant en optie 4 als parallel spoor.

Vanishing options vraag: stel dat deze klant morgen zonder overleg vertrekt, wat zou je dan deze week doen? Dat antwoord is waarschijnlijk het spoor dat je sowieso moet starten.

R, toets aan de werkelijkheid
Aanname: de klant heeft echt een goedkoper alternatief. Label: ongetoetst. Goedkoopste test: vraag in het gesprek wat het alternatief precies inhoudt en wat er wel en niet in zit.
Aanname: bij weigeren vertrekt de klant. Label: zwak. Vaak is een prijsvraag een onderhandelingsopening en geen ultimatum. Goedkoopste test: leg optie 2 op tafel en kijk naar de reactie.
Aanname: je kunt de 40 procent niet snel vervangen. Label: sterk, tenzij je een pijplijn hebt die dat weerspreekt.
Tegendeel: welk bewijs zou aantonen dat korting geven fout is? Bijvoorbeeld dat de marge op deze klant al de laagste van je portefeuille is, of dat andere klanten binnen een kwartaal hetzelfde gaan vragen zodra het bekend wordt.
Basispercentage: hoe vaak een klant met een prijsdreiging daadwerkelijk vertrekt, weet ik niet en verzin ik niet. Je eigen historie met deze klant is hier de bruikbaarste bron.

A, creëer afstand
10 10 10. Over tien minuten voelt korting geven als opluchting. Over tien maanden voelt het als een lagere marge die je elke maand ziet. Over tien jaar telt vooral of je afhankelijkheid van één klant is afgenomen.
Wat zou je je beste vriend adviseren? Waarschijnlijk niet om zijn grootste klant boos te maken, maar ook niet om de prijs te laten zakken zonder er iets voor terug te vragen.
Kernprioriteit. Als je kernprioriteit een gezond bureau is dat niet omvalt bij het vertrek van één klant, ondermijnt pure korting die prioriteit, want hij maakt de afhankelijkheid goedkoper en dus groter.

P, bereid je voor op ongelijk
Slechtste geval: je weigert, de klant vertrekt op 1 november, en je hebt drie maanden salaris te betalen zonder vervangende omzet.
Beste geval: je ruilt korting tegen een jaarcontract met vooruitbetaling, en je gebruikt de rust om twee klanten te werven.
Premortem, vier redenen waarom het misging: je hebt de korting gegeven zonder tegenprestatie en de klant vroeg zes maanden later opnieuw; andere klanten hoorden ervan en vroegen hetzelfde; je weigerde zonder pijplijn en had geen buffer; je kreeg wel het contract maar het werk werd stilzwijgend groter zonder dat de prijs meebewoog.
Preparade: als het contract er komt, wie doet het extra werk en waar leg je de scope vast?

Aanbeveling
Bied optie 3 aan, dus een beperkte korting in ruil voor een langere looptijd met vastgelegde scope, en start deze week met spoor 4. Vertrouwen: middelmatig. Het is niet hoger omdat de kracht van het alternatief van de klant en je huidige marge op deze klant nog onbekend zijn.
Deze week: haal de marge per klant over de laatste twaalf maanden uit je administratie.
Voor 20 september: voer het gesprek met de vraag naar het alternatief, zonder aanbod.
Voor 25 september: leg optie 3 schriftelijk vast, inclusief scope.
Vanaf nu doorlopend: twee acquisitiegesprekken per week tot deze klant onder de 25 procent van de omzet zit.

Tripwires
Signaal: aandeel van deze klant in de omzet. Grens: boven 30 procent op 1 januari. Actie: acquisitie krijgt voorrang op nieuw intern werk.
Signaal: uren buiten de afgesproken scope. Grens: meer dan tien uur per maand, twee maanden achter elkaar. Actie: gesprek over meerwerk voordat het gewoonte wordt.
Signaal: een tweede klant die om dezelfde korting vraagt. Grens: één keer is genoeg. Actie: prijsbeleid herzien in plaats van per geval onderhandelen.

## Wanneer welke variant gebruiken

- Het volledige WRAP model voor besluiten die moeilijk terug te draaien zijn, die geld of mensen raken, en waar je later verantwoording over wilt kunnen afleggen.
- Alleen W en P wanneer de tijd kort is. Verbreden en voorbereiden op ongelijk leveren de meeste waarde per minuut.
- Extra gewicht op R wanneer de gebruiker al een duidelijke voorkeur heeft en vooral bevestiging lijkt te zoeken.
- Extra gewicht op A wanneer het besluit persoonlijk of emotioneel geladen is, bijvoorbeeld bij een compagnon, een familielid in het bedrijf of een medewerker die al jaren meeloopt.
- Een gewogen beslismatrix erbij wanneer er meer dan vier opties zijn en het gesprek blijft steken in gevoel. Stel de criteria en gewichten vast voordat je de opties scoort.
- Bij een omkeerbaar besluit lever je een verkorte versie van één pagina en zeg je erbij dat verdere analyse duurder is dan de fout.

## Reviewen van bestaand werk

Krijg je een besluit dat al genomen is, of een besluitnotitie om te beoordelen, lever dan deze output.

1. Framecheck. Hoe smal was de keuze gesteld? Tel het aantal echte opties dat is overwogen. Een keuze tussen ja en nee telt als één optie.
2. Bewijscheck. Welke informatie is verzameld die het besluit had kunnen tegenspreken? Als die er niet is, benoem je dat als confirmation bias.
3. Emotiecheck. Welke rol speelde de emotie van dat moment, en zou het besluit anders zijn geweest met een week uitstel?
4. Zekerheidscheck. Welke uitspraken over de toekomst staan er als vaststaand in, terwijl ze een schatting zijn? Citeer ze.
5. Voorbereidingscheck. Zijn er tripwires afgesproken? Zo nee, stel er alsnog een aantal voor.
6. Een verkorte WRAP herschrijving van het besluit met de opties die niet zijn overwogen, en met de vraag of het besluit nog terug te draaien is.

## Wat de skill nooit doet

- Cijfers, basispercentages, onderzoeksresultaten of klantnamen verzinnen. Is een basispercentage niet bekend, dan schrijf je dat op.
- Een besluit nemen namens de gebruiker of doen alsof de aanbeveling zekerheid biedt.
- Stappen overslaan omdat de gebruiker haast heeft. Kort de analyse in, maar houd alle vier de stappen erin.
- Alleen opties beoordelen die de gebruiker zelf aandroeg.
- De emotie van de gebruiker wegwuiven of juist opblazen.
- Juridisch, fiscaal, medisch of beleggingsadvies geven. Benoem de vraag, en verwijs naar iemand die daarvoor bevoegd is.
- Een aanbeveling geven zonder tripwires. Zonder afgesproken signaal komt niemand terug op een besluit.

## Bronnen

- Heath, C. en Heath, D., Decisive, 2013, waarin het WRAP model en de vier vijanden zijn beschreven.
- Klein, G., artikel over de pre-mortem techniek in Harvard Business Review, 2007.
- Kahneman, D., Thinking, Fast and Slow, 2011, over overconfidence en de buitenkant tegenover de binnenkant van een voorspelling.
- Tetlock, P. en Gardner, D., Superforecasting, 2015, over het werken met basispercentages en het bijstellen van inschattingen.
- Het onderscheid tussen omkeerbare en onomkeerbare besluiten wordt breed toegeschreven aan de aandeelhoudersbrieven van Jeff Bezos, waarin hij spreekt over deuren die één of twee kanten op gaan.
