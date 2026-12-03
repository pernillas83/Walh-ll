# Walhöll – one-pager (utkast)

Statisk sida + Sveltia CMS. Inget byggsteg.

- `index.html` – hela sidan. Läser innehållet från `content/*.json`.
- `content/` – allt Christopher kan ändra: nyheter, meny, öl, kommande, kontakt.
- `media/` – bilder, video och menyns PDF (`media/meny.pdf` är en platshållare).
- `admin/` – Sveltia CMS. Christopher går till `/admin`, loggar in med GitHub och redigerar från mobilen.
- `artifact.html` – samma sida utan `<head>`, används bara för förhandsvisningen på claude.ai.

## Titta lokalt
Sidan hämtar JSON med fetch, så den måste köras via en server, inte dubbelklickas:

    npx serve .        # eller: python -m http.server

## Kvar innan lansering
- Riktiga bilder/video, öllista, meny-PDF, kontaktuppgifter, öppettider, adress.
- Vendions bokningslänk (`boka_url` i `content/installningar.json`).
- Sätt `platshallare` till `false`.
- GitHub-repo + hosting (Cloudflare Pages eller Netlify), fyll i `repo` i `admin/config.yml`.
- Ny logga ersätter textloggan i sidhuvudet.
