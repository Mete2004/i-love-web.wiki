1. Ik begrijp JavaScript-fundamenten (variabelen, functies, arrays, objecten, loops). **3/3**
- Jazeker [Functies, variabelen en een timer voor lang indrukken](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.svelte#L29-L77)

2. Ik begrijp gevorderde JavaScript-concepten (destructuring, promises, callbacks, closures). **2/3**
- Ik weet dat promises worden gebruikt voor code die later klaar is, bvb bij api-request. callbacks is een functie meegeven aan een andere functie om deze later uit te voeren.
- [Destructuring + promises (await fetch)](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%5Bslug%5D/%2Bpage.server.js#L5-L10)
- [Callback in setTimeout](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.svelte#L47-L50)

3. Ik weet wat TypeScript toevoegt aan JavaScript en kan basale type-annotaties lezen. **0/3**
- Ik heb hier niet mee geëxperimenteerd

4. Ik kan mijn eigen code debuggen in de context van SvelteKit. **3/3**
- Jazeker
- [Fout bij Netlify opgelost: GSAP bundelen voor SSR](https://github.com/fdnd-agency/snappthis/commit/7ec0a33)
- [Fout fontpad opgelost](https://github.com/fdnd-agency/snappthis/commit/12e2e6e)

5. Ik kan data ophalen van een REST API (zoals Directus) en verwerken in mijn project. **3/3**
- Jazeker
- [Groepen ophalen uit Directus in load](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.server.js#L8-L26)

6. Ik kan data opslaan in een database (zoals Directus) via het SvelteKit framework. **3/3**
- Jazeker
- [Groep aanmaken met POST naar Directus](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.server.js#L66-L83)
- [Groep verlaten (PATCH) en verwijderen (DELETE)](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.server.js#L86-L144)

7. Ik begrijp hoe file-based routing werkt binnen SvelteKit. **3/3**
- Jazeker
- [Mappenstructuur routes met dynamische route groups/[slug]](https://github.com/fdnd-agency/snappthis/tree/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups)

8. Ik kan url driven development toepassen op mijn project. **3/3**
- Jazeker
- [?create en ?menu uit de URL lezen](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.server.js#L21-L24)
- [Menu openen via de URL in de link](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.svelte#L126-L138)

9. Ik kan unieke layouts bouwen, die DRY zijn. **1/3**
- Nog niet gewerkt aan de layout.svelte omdat we een one page squadpage hebben gemaakt.

10. Ik kan herbruikbare componenten bouwen en die met props configureren. **3/3**
- Jazeker, hier een [Voorbeeld](https://github.com/kitkatwasvibing/your-tribe-for-life-squad-page/blob/7aa3e0d03ed7f0ee32ef8217c3c5ba3b05320a6e/src/routes/%2Bpage.svelte#L2)
- [Header met configureerbare props](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.svelte#L86-L93)

11. Ik kan nadenken over de opbouw van een component library / design system (herbruikbaarheid, consistentie). **3/3**
- Jazeker, hier een [Voorbeeld](https://github.com/fdnd-agency/snappthis/tree/dev/src/lib/components)

12. Ik kan beargumenteren waarom een bepaalde techstack (bijv. SvelteKit vs. React) past bij een project (UX/DX/CX-afwegingen). **1/3**
- Niet echt

13. Ik kan een informatie architectuur opzetten en overbrengen aan anderen. **1/3**
- Niet echt

14. Ik gebruik wat build tools en linters zijn en ik kan ze gericht inzetten. **1/3**
- Niet echt

15. Ik kan responsive afbeeldingen toepassen (bijv. srcset/sizes of art direction). **0/3**
-

16. Ik kan "the new responsive" toepassen: componentgebaseerd responsive ontwerpen met container queries in plaats van alleen media queries. **1/3**
- Niet echt

17. Ik kan typografie doordacht toepassen in een webdesign (schaal, leesbaarheid, hiërarchie). **0/3**
-

18. Ik kan compositieprincipes (hiërarchie, ruimte, kleur) toepassen in mijn ontwerp. **0/3**
-

19. Ik kan progressive enhancement toepassen (RAPPE: Responsive, Accessible, Performant, Progressively Enhanced). **3/3**
- Jazeker
- [Formulier werkt zonder JS, use:enhance als toevoeging](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/lib/components/organisms/CreateGroupForm.svelte#L1-L35)
- [Extra's alleen met JavaScript (.enhanced)](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.svelte#L244-L271)

20. Ik kan animaties toevoegen met CSS en/of een animatiebibliotheek, zoals GSAP, om een interface pleasurable te maken. **3/3**
- Jazeker
- [+ draait naar × met CSS en reduced motion](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/lib/components/organisms/Header.svelte#L153-L162)
- [GSAP: kaart slepen en draaien (spike)](https://github.com/fdnd-agency/snappthis/commit/8a05651)

21. Ik kan formulieren bouwen met goede validatie, client-side en server-side. **3/3**
- Jazeker
- [Client-side: required en maxlength](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/lib/components/organisms/CreateGroupForm.svelte#L15-L27)
- [Server-side: 5 checks met fail()](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.server.js#L30-L64)

22. Ik weet wanneer wel én wanneer niet ARIA toe te passen. **3/3**
- Jazeker
- [aria-invalid, aria-describedby en role="alert" bij fouten](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/lib/components/organisms/CreateGroupForm.svelte#L24-L32)
- [aria-expanded op het menu, toegevoegd na test](https://github.com/fdnd-agency/snappthis/commit/254f05f)

23. Ik ken de Core Web Vitals en kan ze meten (bijv. met Lighthouse). **3/3**
- Jazeker
- <img width="500" height="253" alt="image" src="https://github.com/user-attachments/assets/9be38bcd-0db7-41e1-b644-1140f4fea990" />
- [Verbeteringen na de test (o.a. woff2-font)](https://github.com/fdnd-agency/snappthis/pull/304)

24. Ik begrijp het verschil tussen server side rendering en client side rendering. **3/3**
- Jazeker
- [csr = false: deze pagina alleen server-side renderen](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%5Bslug%5D/%2Bpage.server.js#L1)

25. Ik ontwerp bewust met UI states (loading, error, empty, success) in gedachten. **3/3**
- Jazeker
- [Error state in het formulier](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/lib/components/organisms/CreateGroupForm.svelte#L29-L32)
- [Success state: melding na aanmaken, verlaten of verwijderen](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/src/routes/groups/%2Bpage.svelte#L100-L103)

26. Ik voeg bewust "UI delight" toe (kleine consistente details die de gebruikerservaring leuker maken). **0/3**
- Niet mee geëxperimenteerd

27. Ik kan mijn code laten voldoen aan vastgestelde code conventies en git flow, zoals die van FDND Agency. **3/3**
- Jazeker
- [Conventional commits op een feature branch (#285)](https://github.com/fdnd-agency/snappthis/commit/1d178a7)
- [CONTRIBUTING.md met workflow](https://github.com/fdnd-agency/snappthis/blob/e2398d6632d0678a130cbe52d82c9f168360c055/CONTRIBUTING.md#workflow)

28. Ik kan git op de terminal gebruiken. **3/3**
- Jazeker
- <img width="525" height="180" alt="image" src="https://github.com/user-attachments/assets/c69769d3-ee8b-443e-99a0-3b76f0a80421" />

- [Al mijn commits](https://github.com/fdnd-agency/snappthis/commits?author=Mete2004)

29. Ik kan issues en pull requests gebruiken volgens een vastgestelde workflow (feature branches, reviews). **3/3**
- Jazeker, hier een [Voorbeeld](https://github.com/kitkatwasvibing/your-tribe-for-life-squad-page/pull/26)
- [PR #299: menu-pijltje](https://github.com/fdnd-agency/snappthis/pull/299)

30. Ik kan meewerken in een Scrum/Agile werkwijze (planning poker, MoSCoW, refinement, sprintplanning, retrospectives). **2/3**
- Ik heb gewerkt met veel van de onderdelen, waaronder planning poker en MoSCoW.
- [Projectboard SnappThis](https://github.com/orgs/fdnd-agency/projects/117)

31. Ik kan de voortgang van een project inzichtelijk maken (bijv. met een burndown/burnup chart en projectboard). **2/3**
- Ik heb alleen gewerkt met een projectboard
- [Projectboard SnappThis](https://github.com/orgs/fdnd-agency/projects/117)

32. Ik kan een project professioneel opleveren, inclusief documentatie voor overdracht (quality assurance/handover). **1/3**
- Niet echt mee gewerkt

33. Ik kan een project live zetten via een hostingdienst (zoals Netlify) en begrijp de basis van DNS. **3/3**
- Jazeker
- [Live site SnappThis](https://snappthis.dev.fdnd.nl/)
- [Deploy preview op Netlify](https://github.com/fdnd-agency/snappthis/pull/304)

---

**Totaal: 69/99**