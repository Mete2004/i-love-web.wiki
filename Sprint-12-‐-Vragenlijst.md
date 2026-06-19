1. Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten (3/3)

Ja, soms is client-side handiger. Voor als je niet wil dat de hele pagina refresht bij filteren. Met client side kan je specifieke secties aanspreken. Ook heb ik de zelfde techniek toegepast voor een POST methode, review submitten.

2. Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen (2/3)

Hiervoor maak ik meestal gebruik van console.log, niet echt gebruik gemaakt van andere methodes. 

3. Ik kan GET en POST routes aanmaken en request parameters gebruiken (3/3)

jazeker, 

- [Voorbeeld 1](https://github.com/Mete2004/user-experience-enhanced-website/blob/6bc4c28a9bc3f9a1b9ffd36a1781953d53385c66/server.js#L55-L59) 

- [Voorbeeld 2](https://github.com/Mete2004/user-experience-enhanced-website/blob/6bc4c28a9bc3f9a1b9ffd36a1781953d53385c66/server.js#L65)

4. Ik kan server-side JSON data fetchen uit een REST API (3/3)

jazeker, [Voorbeeld](https://github.com/Mete2004/user-experience-enhanced-website/blob/6bc4c28a9bc3f9a1b9ffd36a1781953d53385c66/server.js#L55-L59)

5. Ik kan data uit een REST API filteren, sorteren en zoeken via query parameters (2/3)

jazeker, 

[Voorbeeld 1](https://github.com/Mete2004/user-experience-enhanced-website/blob/6bc4c28a9bc3f9a1b9ffd36a1781953d53385c66/server.js#L67-L70)

[Voorbeeld 2](https://github.com/Mete2004/user-experience-enhanced-website/blob/6bc4c28a9bc3f9a1b9ffd36a1781953d53385c66/server.js#L72-L76)

[Voorbeeld 3](https://github.com/Mete2004/proof-of-concept/blob/f536c4dcf4479b6cf798add56d85305b0b0e80ec/server.js#L42)

6. Ik snap wat de async en await keywords doen in JavaScript code (3/3)

ja, async maakt het wacchten mogelijk en await laat wachten.

7. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON (2/3)

Ik denk dat het try/catch is om fout op te vangen zonder enige crash in de code.

8. Ik kan met een client-side fetch een werkend formulier verrijken (3/3)

ik heb deze techniek toegepast om data op te halen, bvb filteren tussen stories. Zie
[Voorbeeld](https://github.com/Mete2004/user-experience-enhanced-website/blob/6bc4c28a9bc3f9a1b9ffd36a1781953d53385c66/public/js/script.js#L94-L157).

9. Ik kan multi-page en single-page view transitions inzetten en aanpassen (2/3)

Ik heb gebruik gemaakt van een single-page view transition. Namelijk voor de img carousel.

[Voorbeeld](https://github.com/Mete2004/proof-of-concept/blob/f536c4dcf4479b6cf798add56d85305b0b0e80ec/public/styles/style.css#L231-L238)

10. Ik kan verschillende manieren van responsive images uitleggen en toepassen (2/3)

ja, met picture element, via css of html (srcset)

11. Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen (3/3)

jazeker

[Voorbeeld](https://github.com/Mete2004/proof-of-concept/issues/20)

12. Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement (2/3)

jazeker, in dit geval heb ik een carousel gemaakt die een auto play heeft en stopt zodra de gebruiker interactie heeft met de carousel, Ook heb ik rekening gehouden met progressive enhancement waardoor je de afbeeldingen ook kunt bekijken zonder Javascript. 

13. Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers (2/3)

jazeker, ik heb gebruik gemaakt van @support om te checken of de browser het wel ondersteund 

[voorbeeld](https://github.com/Mete2004/proof-of-concept/blob/f536c4dcf4479b6cf798add56d85305b0b0e80ec/public/styles/style.css#L745-L769)

14. Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten (2/3)

jazeker

15. Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop (0/3)

niet echt.

16. Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen (3/3)

jazeker

17. Ik weet hoe ik formulieren pro-actief kan valideren met client-side code (0/3)

Niet mee geëxperimenteerd 

18. Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf (1/3)

Ik denk dat je ARIA alleen gebruikt als je het niet op een andere manier kan doen.

19. Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen (3/3)

jazeker, layout shift kan er voor zorgen dat de inhoud wordt verschoven nadat de afbeelding volledig is geladen. Om dit te voorkomen kan je via de HTML van te voren aangeven hoe veel ruimte de afbeelding ongeveer zal innemen. Dit wordt dan "gereserveerd" en zorgt er voor dat er geen content komt te staan op dat gebied.

20. Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren (1/3)

Er mee geëxperimenteerd, maar heb het nog niet volledig onder de knie.

21. Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen (2/3)

ja, zo kan je de gebruiker het gevoel geven dat de website sneller is. er zijn verschillende manieren om dit toe te passen, tot nu heb ik gebruik gemaakt van een loader animation, blur effect op de afbeeldingen tot ze volledig zijn geladen en lazy loading op bepaalde afbeeldingen.

22. Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren (2/3)

Ja zeker.

[Voorbeeld](https://github.com/Mete2004/proof-of-concept/blob/f536c4dcf4479b6cf798add56d85305b0b0e80ec/public/styles/style.css#L745-L769)

23. Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen (2/3)

ja, bvb pleasurable ui

24. Ik kan scroll-driven animations inzetten om de UI beter te maken (0/3)

Niet mee geëxperimenteerd.

25. Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS (2/3)

ja, bvb met mediaquerys en support. in js kun je gebruik maken van if statement

[Voorbeeld 1](https://github.com/Mete2004/proof-of-concept/blob/f536c4dcf4479b6cf798add56d85305b0b0e80ec/public/styles/style.css#L748)
[Voorbeeld 2](https://github.com/Mete2004/proof-of-concept/blob/f536c4dcf4479b6cf798add56d85305b0b0e80ec/public/js/script.js#L39)

(48/75)