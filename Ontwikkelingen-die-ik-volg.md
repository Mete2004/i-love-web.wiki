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