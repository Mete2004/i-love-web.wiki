Op deze pagina houd ik bij welke ontwikkelingen in webdevelopment ik heb gevolgd, wat ik ervan heb geleerd en waar ik het heb toegepast.

## 1. Iconen als CSS custom properties
**Bron:** Lea Verou, *The best way to use icons in Web UIs* (2026): https://lea.verou.me/blog/2026/icons/

**Wat ik las:** Iconen hoeven geen inline `<svg>` in je HTML te zijn. Je kunt een icoon opslaan als CSS custom property (een design token) en het tonen met `mask` en `background-color: currentColor`. Het icoon krijgt dan altijd de kleur van de tekst, en de HTML blijft overzichtelijk.

**Hoe ik het toepaste:** In SnappThis heb ik de iconen voor leave en delete in het groepsmenu verplaatst naar `styleguide.css` (`--icon-leave`, `--icon-delete`). Elke knop toont zijn icoon met `::before` + `mask`.
- Issue: https://github.com/fdnd-agency/snappthis/issues/285
- PR: https://github.com/fdnd-agency/snappthis/pull/316

**Wat ik leerde:** Een mask werkt alleen voor iconen met één kleur. Tijdens de review ontdekte een teamgenoot dat de iconen verdwenen in forced colors mode (hoog contrast), omdat de achtergrondkleur daar wordt overschreven. Ik heb dit opgelost met `forced-color-adjust: none` en de systeemkleur `CanvasText`.

## 2. CSS text-box-trim
**Bron:** Adam Argyle, *CSS text-box-trim*, Chrome for Developers (14 jan 2025): https://developer.chrome.com/blog/css-text-box-trim

**Wat ik las:** Elke regel tekst heeft extra ruimte boven en onder de letters. Daardoor staat tekst naast een icoon of element niet precies in het midden, ook niet met `align-items: center`. Met `text-box: trim-both cap alphabetic` haal je die ruimte weg, zodat het tekstvak precies zo hoog is als de hoofdletters.

**Hoe ik het toepaste:** In het formulier voor een nieuwe snappmap staat de tekst naast de checkbox "Allow uploads from roll" nu precies in het midden van het vakje.
- Issue: https://github.com/fdnd-agency/snappthis/issues/292

**Wat ik leerde:** Sinds augustus 2026 (Firefox 154) is het Baseline, zie https://web.dev/blog/web-platform-08-2026. Oudere browsers negeren het en tonen de tekst 1px hoger. Dat is prima: progressive enhancement.

## 3. GSAP en CSS 3D (creative coding spike 1)
**Bronnen:**
- GSAP Draggable: https://gsap.com/docs/v3/Plugins/Draggable/
- GSAP cube dial tutorial: https://gsap.com/community/cube-dial-tutorial/
- MDN, `perspective`: https://developer.mozilla.org/en-US/docs/Web/CSS/perspective
- MDN, `backface-visibility`: https://developer.mozilla.org/en-US/docs/Web/CSS/backface-visibility

**Wat ik onderzocht:** Hoe je met CSS een kaart in 3D laat draaien (`perspective`, `transform-style: preserve-3d`, `backface-visibility`), en hoe je met de JavaScript-library GSAP een element laat slepen en animeren.

**Hoe ik het toepaste:** Een kaart op een burlesque-podium die je in alle richtingen kunt slepen en omdraaien. Bij loslaten klikt hij naar de dichtstbijzijnde kant. GSAP Draggable zet de muisbeweging om in een draaiing.
- Issue: https://github.com/fdnd-agency/snappthis/issues/314
- PR: https://github.com/fdnd-agency/snappthis/pull/315
- Live: https://spike-1-mete.netlify.app/spike-1-mete

**Wat ik leerde:** Een library als GSAP werkt niet altijd zomaar op de server. Netlify kon `gsap/Draggable` niet laden, wat ik heb opgelost met `ssr.noExternal` in `vite.config.js`.

## 4. CSS scroll-driven animations (creative coding spike 2)
**Bronnen:**
- MDN, Scroll-driven animations: https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll-driven_animations
- Bramus, scroll-driven-animations.style: https://scroll-driven-animations.style/
- WebKit, *A guide to scroll-driven animations with just CSS*: https://webkit.org/blog/17101/a-guide-to-scroll-driven-animations-with-just-css/
- Josh W. Comeau, *Scroll-driven animations*: https://www.joshwcomeau.com/animation/scroll-driven-animations/

**Wat ik onderzocht:** Met `animation-timeline: scroll()` hangt een CSS-animatie aan het scrollen in plaats van aan de tijd. Met `animation-range` bepaal je wanneer een animatie start en stopt. Er is geen JavaScript nodig.

**Hoe ik het toepaste:** Een scrollscène van schemering naar nacht. Tijdens het scrollen verschijnen de sterren, zakken de bergen (parallax) en komt de maan in beeld.
- Issue: https://github.com/fdnd-agency/snappthis/issues/320
- PR: https://github.com/fdnd-agency/snappthis/pull/323
- Live: https://spike-2-mete.netlify.app/spike-2-mete

**Wat ik leerde:** De animatie staat alleen binnen `@supports (animation-timeline: scroll())` en `prefers-reduced-motion: no-preference`. Zonder ondersteuning zie je meteen het eindbeeld, dat is progressive enhancement. Door de afbeeldingen om te zetten naar WebP (11,8 MB → 339 kB) ging de Lighthouse-score van 82 naar 99.

## 5. View Transitions API (creative coding spike 3)
**Bronnen:**
- MDN, View Transition API: https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API
- MDN, `document.startViewTransition()`: https://developer.mozilla.org/en-US/docs/Web/API/Document/startViewTransition
- MDN, `view-transition-name`: https://developer.mozilla.org/en-US/docs/Web/CSS/view-transition-name

**Wat ik onderzocht:** Met de View Transition API laat de browser een element vloeiend overgaan naar een ander element. Ze moeten dan dezelfde `view-transition-name` hebben. Dat kan binnen één pagina (`startViewTransition`) en tussen twee pagina's (`@view-transition { navigation: auto; }`).

**Hoe ik het toepaste:** Als je in SnappThis een groep aanmaakt, morpht het formulier naar de nieuwe groep bovenaan de lijst. Zo zie je meteen welke groep je net hebt gemaakt. De code staat in een herbruikbare hulpfunctie (`src/lib/viewTransition.js`), zodat het formulier voor snappmaps hem later ook kan gebruiken.
- Issue: https://github.com/fdnd-agency/snappthis/issues/337
- PR: https://github.com/fdnd-agency/snappthis/pull/346

**Wat ik leerde:** Zonder JavaScript werkt de morph ook, via de cross-document view transition. Bij `prefers-reduced-motion` zet ik de beweging uit en blijft er alleen een korte fade over. Een `view-transition-name` mag maar één keer tegelijk op de pagina staan.