# Changelog

## Unreleased — 2026-12-21

- Nieuwe positionering: software voor de maakindustrie, met NC Compare (gratis) en ByteCAD (binnenkort beschikbaar).
- Homepage opnieuw ingedeeld: beloftes, tools, wat er nog komt, aanmelden voor updates en kort over ons. Console in de hero vervallen.
- Nieuwe pagina `nc-compare.html`, met NC Compare V1.8.9 om te proberen of te downloaden (`tools/nc-compare.html`).
- `diensten.html` en `process-scan.html` verwijzen door naar de homepage.
- Over ons en contact aangepast aan de nieuwe positionering.
- Ervaring bijgewerkt van 25 naar 30 jaar.
- Nieuwe pagina `achtergrond.html` voor artikelen en nieuws, met het eerste artikel `achtergrond-bytecad.html`.
- Menu en footer: Home, Tools, Achtergrond, Over ons, Contact, met de knop "NC Compare gratis".
- Titels, omschrijvingen, Open Graph, structured data, deelafbeelding en sitemap bijgewerkt.
- Logo op alle pagina's 160px breed en als WebP met PNG als terugval; onderstreping in het menu overal via scaleX.
- Aanmelden voor updates: pop-up in het midden van het scherm zodra de aanmelding is verstuurd, zoals op bytecad.eu.
- Privacyverklaring aangevuld met de aanmelding voor updates en het gebruik van NC Compare.
- Algemene voorwaarden herzien voor alle software van Byte Company en maatwerk, met een verwijzing bij de knoppen van NC Compare.

## Unreleased — 2026-09-02

- Cursoranimatie (cijfers + glow) reageert ~40% directer: demping van 0.20 naar 0.29.
- Cursoranimatie goedkoper per frame: alleen de rastercellen binnen de straal, hergebruikte gradient en wissen van alleen het vorige gebied in plaats van het hele viewport.
- Logo in de hero-band scherper na de animatie: hele-pixel hoogte en een 1:1 blit in device-pixels, zodat de extra resample-stap vervalt.
- FAQ op process-scan: vraag "En als er weinig te verbeteren blijkt?" toegevoegd.

## Unreleased — 2026-08-15

- Halved cursor smoothing to reduce perceived lag.
- Restored full cursor/grid animation on homepage; kept bottom-hero glow-only.
- Added glow-only script for all subpages and fixed scrolling/client-coordinate bugs so the glow stays under the pointer.
- Removed temporary `cursor-glow.js` and consolidated behavior.

- Applied shared cursor glow to additional pages (consistent with homepage bottom section).


---

Release notes:
- Deploy these UX improvements to live site: cursor responsiveness and consistent glow across pages.
