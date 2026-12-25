# us2ever-web
us2ever.com: personvern, vilkår og sletting av konto

## Struktur
- Markedssider (nb/en): `/`, `/en/`, `/parspill/`, `/sporsmal-til-kjaresten/`, `/aktiviteter-for-par/`, `/langdistanse/` og engelske motstykker under `/en/`. Felles stil i `assets/site.css` (ingen eksterne skript, fonter eller analyse).
- `robots.txt` og `sitemap.xml` (med hreflang). Ny side = legg den inn i sitemap og sett canonical/hreflang.
- `/get/` sender til riktig butikk (noindex). Invitasjonslenker `https://us2ever.com/get/KODE` finnes ikke som fil: `404.html` sender dem til `/get/#ABCD-EFGH`, der koden vises med «Kopier kode». Ugyldig kode → vanlig `/get/`.
- GitHub Pages bygger fra `main` (rot). Push til main publiserer.
