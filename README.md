# Byte Company — website

Broncode van [bytecompany.nl](https://bytecompany.nl). Statische site, geen build-stap: elke pagina is een op zichzelf staand html-bestand met eigen CSS en JavaScript erin.

## Bestanden

| Bestand | Wat het is |
|---|---|
| `index.html` | Homepage |
| `nc-compare.html` | Productpagina van NC Compare |
| `tools/nc-compare.html` | NC Compare zelf (V1.8.9), voor proberen en downloaden. Bij een nieuwe versie: bestand vervangen en het versienummer in de downloadnaam op `nc-compare.html` aanpassen |
| `diensten.html` / `process-scan.html` | Alleen nog doorverwijzing naar de homepage — **laten staan** voor oude links |
| `achtergrond.html` | Overzicht van artikelen en nieuws. Nieuw artikel: kaart bovenaan toevoegen en de pagina in `sitemap.xml` zetten |
| `achtergrond-bytecad.html` | Artikel over ByteCAD; kopieer dit bestand voor een nieuw artikel |
| `over-ons.html` | Verhaal, tijdlijn, werkwijze |
| `contact.html` | Contactgegevens + formulier (Formspree) |
| `logo.webp` / `logo.png` | Logo in de navigatie (WebP met PNG als terugval) |
| `band.webp` / `band.png` | Logo in de bandanimatie op de homepage |
| `cursor-shared.js` | Cursoranimatie op de subpagina's |
| `privacy-cookies.css` / `privacy-cookies.js` | Cookiebanner en cookie-instellingen |
| `favicon.ico` / `favicon.png` | Browserpictogram |
| `og-image.jpg` / `og-image.png` | Preview-afbeelding bij het delen van links (1200×630) |
| `sitemap.xml` | Pagina-overzicht voor Google |
| `robots.txt` | Instructies voor zoekmachines, verwijst naar de sitemap |
| `CNAME` | Koppelt GitHub Pages aan bytecompany.nl — **laten staan** |

## Lokaal werken (VS Code)

1. Open deze map in VS Code.
2. Bekijken kan door een html-bestand in de browser te openen, maar handiger is de extensie **Live Server**: rechtsklik op `index.html` → "Open with Live Server". De pagina ververst dan vanzelf bij elke wijziging.
3. Let op: het contactformulier en het aanmeldblok versturen ook lokaal echt — testberichten komen gewoon binnen.

## Wijzigingen live zetten

De site draait op GitHub Pages (repo `Byte-Company-website-public`, branch `main`). Gewijzigde bestanden uploaden of committen naar `main` is genoeg; na 1–2 minuten staat het live. Hard verversen in de browser (Cmd+Shift+R) om de cache te omzeilen.

Na inhoudelijke wijzigingen: `lastmod` in `sitemap.xml` bijwerken en de sitemap opnieuw indienen in Google Search Console.

## Afspraken die in de code verwerkt zitten

- **Menu op elke pagina gelijk**: Home, Tools, Over ons, Contact, met rechts de knop naar `nc-compare.html`. Nieuwe producten krijgen een blok in de toolsectie van `index.html`.
- **Bij elke tool staat wat hij niet doet.** Beloftes over lokaal draaien en geen installatie gelden per tool, niet voor heel Byte Company.
- **Nergens een e-mailadres** op de site; contact loopt via het formulier (endpoint staat in `contact.html` en `index.html`, variabele `FORM_ENDPOINT`; aanmeldingen voor updates herken je aan het onderwerp "Aanmelding updates"; het ontvangstadres stel je in bij Formspree zelf).
- **Placeholders** die nog ingevuld moeten worden: zoek in de html-bestanden op `PLACEHOLDER`.
- **Open Graph-tags** staan per pagina in de `<head>`; previews worden door platforms gecachet (verversen via LinkedIn Post Inspector).
- De JSON-LD staat bewust op één regel (meerdere regels braken eerder previews op iOS).

## Huisstijl in het kort

CSS-variabelen staan bovenin elke pagina:

```css
--pine:#0E3B36;  --pine-deep:#0A2E29;  --mint:#7FE8C3;  --mint-tint:#DDF7EC;
--mint-dark:#14574C;  --ink:#131A18;  --mist:#F4F7F6;  --slate:#5E6E69;  --line:#E1E8E5;
```

Spelregels: mint nooit als tekstkleur op wit (gebruik `--mint-dark`); logo-groen `#13E0A5` is exclusief voor het beeldmerk; sans voor tekst, mono voor labels/kickers.
