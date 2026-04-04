1. Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken (3/3)

Dankzij NodeJS kan ik Javascript op de server draaien. Express dus server,js is soort framework wat makkelijker maakt om server en routes te maken. Met liquid gebruiken we om dynamische data te genereren. 

2. Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code (3/3)

Ik weet dat je package.json kan installeren via de terminal met npm install, die zorgt er voor dat ik mijn pages live kan zetten door npm start.

3. Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is (3/3)
 
Jazeker, Ik start het door npm start in te toetsen in de terminal en met cntrl C kan je hem stoppen. Elke keer als er wat gewijzigd wordt in Express hoor je het project te herstarten. 

4. Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server (1/3)

ik heb er mee gewerkt maar heb het nog niet helemaal onder de knie. 

5. Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken (3/3)

je hebt het pad bijvoorbeeld /nieuw-west 
je hebt query parameters bijvoorbeeld ?id=10

6. Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp (3/3)

jazeker

``app.get('/oost', async function (req, res) {``

7. Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken (3/3)

request gebruik je om data op te halen zoals url parameters 
response gebruik je om data terug te sturen zoals een pagina of een redirect 

8. Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen (3/3)

query parameter is extra info in de url zoals ?id=10, deze kan je in de server-side code uitlezen met req.query. je kan het aanpassen via links en via formulieren. 

``<a href="/details/{{ story.id }}"``

9. Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is (3/3)

GET wordt gebruikt om data op te halen van de server, POST wordt gebruikt om data op te slaan zoals een formulier. 

client: browser 
server: nodejs 

10. Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints (3/3)

Ik kan JSON data fetchen van verschillende endpoints, valide JSON data is volgensmij checken of de structuur van de data klopt. 

``async function getComments() {
  const res = await fetch("https://fdnd-agency.directus.app/items/buurtcampuskrant_stories_comments");
  const data = await res.json();
  return data.data;
}``

11. Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen (3/3)

jazeker, bijvoorbeeld door ?district=nieuw-west.

12. Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen (3/3)

Liquid is een template taal waarmee je dynamisch HTML kan maken, in de view kun je de liquid variabelen aantonen. server-side is eigenlijk dat de server eerst de HTML met data vult en daarna pas naar de browser stuurt.

13. Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials (3/3)

jazeker, ik maak best vaak gebruik van partials en data meegeven. om een voorbeeld te geven, ik heb een partial voor de User Generated Content (comment) aangemaakt en deze gerenderd in de details.liquid. Hier geef ik de data mee: story, reacties, hascomment, success en error

14. Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken (3/3)

jazeker, ik heb dit gebruikt voor het tonen van de datum van de reacties. In eerste instantie kreeg je een hele timestamp vervolgens heb ik | date: "%d-%m-%Y"; gebruikt om alleen dag maand en jaar te tonen. Liever had ik wel "Maart" ipv. "03" maar zodra ik de %m hoofdletter maakte kreeg ik "00" te zien. Hoogstwaarschijnlijk te maken met de directus.

15. Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter (0/3)

Niet echt

16. Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view (3/3)

ja, om alle reacties te tonen gebruik ik for en bijvoorbeeld om een empty state te tonen gebruik ik if.

``
             {% if hasComments %}
                {% for reactie in reacties %}
                <div class="comment">
                    <p class="comment-name">{{ reactie.name }}</p>
                    <p class="comment-text">{{ reactie.comment }}</p>
                    <p class="comment-date">{{ reactie.date_created | date:"%d %B %Y" }}</p>
                </div>
                {% endfor %}
            {% endif %}
``

17. Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript (3/3)

variabelen is om data op te slaan, objects en arrays is om data te groeperen, functions zijn herbruikbare code die je kan uitvoeren, keywords zijn woorden zoals let en if, strings gebruiken we voor stukjes tekst, voor statements en espressions heb ik een ezelsbrug: statement= actie expression= uitkomst.

18. Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises (3/3)

ja, async maakt het await mogelijk en await wacht op het resultaat. promises is volgensmij de fetch die je terug krijgt.

19. Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS (3/3)

ja de client-side Js draait in de browser van de gerbuiker en de server-side js op de server. het is onbetrouwbaarder omdat de gebruiker de js kan aapassen en of uitschakelen, waardoor je er niet op kunt vertrouwen. De server-side js kan niet aangepast worden door de gebruiker waardoor het veiliger is.

20. Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views (3/3)

jazeker, in mijn geval is dit een reactie kunnen plaatsten onder elke nieuwsartikel. 

21. Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter (3/3)

hier heb ik gebruik van gemaakt, om natuurlijk de reacties te tonen die bij de juiste artikel horen. ik stuur de story id mee tijdens het posten van een reactie en vervolgens alleen die story id ophalen via GET.

22. Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code (3/3)

Jazeker, eerst de inhoud voor dat ik en design maak/bedenk, omdat het belangrijk is om eerst te weten watvoor en hieveel data er is voordat ik een design bedenk. en mock data dus nep data om en functionaliteiten te testen. 

23. Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix (3/3)

jazeker

24. Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen (3/3)

jazeker, dat betekent dat ik mijn website moet gaan testen voor eindgebruikers in verschillende browsers en devices.

25. Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection (2/3)

ja, progtessive enhancement betekent dat ik eerst een basis bouw die voor iedereen werkt en daarna extras toevoeg voor betere browsers. 

@support
cascade 
Media querys
polyfills
progressive enhancement binnen HTML

(69/75) punten
[hier](https://github.com/Mete2004/the-web-is-for-everyone-interactive-functionality/blob/6180a8239b1182f0897254bf039a53dacb1496dc/server.js#L27-L31)


