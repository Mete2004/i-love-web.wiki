# Sprint 7 

## 2 feb

Hoe link je bestanden vanuit je public map?
Je begint gewoon met / en laat public weg.
Dus je doet alsof die map niet bestaat.
Bijv: /styles/styles.css

Wanneer moet je je server herstarten?
Als je iets verandert in je serverbestand (server.js).

Wat moet je doen om je server te herstarten?
Terminal openen → ctrl + c om te stoppen → daarna npm start typen om opnieuw te runnen.

Heb je syntax highlighting voor liquid code aan staan?
Ja, ik gebruik Shopify Liquid daarvoor.

Hoe open je de terminal met je keyboard?
Met `ctrl + ``

Wat staat er in de node_modules map?
Daarin zitten alle dependencies van je project. Dus dingen die je hebt geïnstalleerd via npm.

Welke liquid filters heb je al gebruikt?
Ik gebruik {{ person.name }} en {{ person.age }} om data te laten zien.

## 4 feb

Hoe zou je Liquid beschrijven?
Een template taal die je gebruikt om dynamische dingen in je HTML te krijgen.

Wat kun je met Liquid filters doen?
Je kan data aanpassen of direct in je pagina tonen.

Kun je Liquid code in de browser zien als je de HTML broncode bekijkt?
Nee, want het wordt eerst verwerkt op de server en daarna pas als HTML gestuurd.

Waar wordt Liquid code uitgevoerd?
Op de server kant.

Waar wordt HTML uitgevoerd?
In de browser van de gebruiker.

Wat is een route?
Dat is het pad in de URL dat bepaalt welke pagina geladen wordt.

Wat hebben routes met bestandsnamen te maken?
Een route verwijst naar een bepaalde file die dan wordt weergegeven.

Kun je in je browser zien welke bestandsnamen je voor views hebt gebruikt? Kon dat vorig semester wel?
Ja, via de Network tab kun je requests zien. Vorig semester deden we geen server-side, dus toen niet.

Wat doet JSON.parse()?
Zet een string om naar een JSON object zodat je er in JS mee kan werken.

## 11 feb

Wat is een query parameter?
Dat is extra info die je aan een URL hangt, meestal na een ?. Daarmee kun je dingen meegeven aan je pagina.

Op wat voor soort data kun je for loops gebruiken?
Op data die uit meerdere items bestaat, zoals een lijst of array.

Welke Liquid tags ken je inmiddels?
Ik ken: {% if %}, {% else %}, {% elsif %}, {% endif %}, {% for %} en {% endfor %}.

Wat versta jij onder URL design, en nette URLs?
Dat je URLs duidelijk en simpel zijn, zodat je meteen snapt wat voor pagina het is zonder onnodige dingen erin.

# Sprint 8

## 9 mrt

Waar leg jij de grens qua nette URLs ontwerpen?
Voor mij moeten URLs duidelijk zijn maar ook niet te lang. Dus een beetje balans: kort houden, maar wel logisch. Als ik twijfel check ik het meestal even met anderen.

Wat heeft het driestappenplan te maken met server-side rendering en callbacks?
Dat gaat vooral over async werken, dus met async/await.

Welke van de drie manieren van routes aanmaken heb je al gebruikt?
Ik heb statische routes en dynamische routes met parameters gebruikt.

Wat zou je in jouw project nog anders dan HTML als response kunnen sturen?
Bijvoorbeeld JSON data, als je iets met API’s doet.

Wat moet een goede 404 pagina volgens jou bevatten?
Gewoon duidelijk dat iets niet gevonden is + een manier om terug te gaan naar een andere pagina.

Welke bron ga je raadplegen om meer over regular expressions te leren?
MDN Web Docs.

## 11 mrt

Welke notatie gebruik jij in je project om data op te halen uit Directus?
Ik gebruik bijvoorbeeld {{ story.id }} om data te laten zien.

Hoeveel experimenten met de query parameter in Directus heb je kunnen maken?
Ik heb wat basis dingen getest zoals filters, sorteren en velden kiezen.

Hoeveel van de 51 Liquid filters heb je al uitgeprobeerd?
Niet zoveel nog, een paar zoals if/else en for.

# Sprint 9

## 30 mrt

Welke User preference media features ga jij toepassen in jouw project?
@media (prefers-color-scheme) & @media (prefers-reduced-motion).

# Sprint 10 

## 13 apr

**Leg uit hoe je de feature kunt testen, veranderen of uitzetten in verschillende browsers**
- Je gaat via de devtools naar netwerk, en vervolgens zet je de font uit/ oftewel blokkeren. Zo kun je het testen

**Leg uit welke extensies hiervoor ingezet kunnen worden, en hoe makkelijk die werken**
- Whatfont: hiermee kun je zien welke font wordt gebruikt op de website.
- Web developer extention: hiermee kun je de font uitzetten

**Leg uit waar normale eindgebruikers tegenaan lopen; wij web developers zijn een uitzondering**
- Trage website 
- Fonts laden niet, en dit kan zorgen voor rare tekens op de website
- Adblock kan font blokkeren 

**Leg uit hoe je de problemen zou kunnen oplossen of voorkomen**
- Je zou gebruik kunnen maken van een fallback
- fonts lokaal hosten 
