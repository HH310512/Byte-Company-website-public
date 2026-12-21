# Changelog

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
