# GroeiRadar

GroeiRadar is een interactieve React-applicatie voor het ontwerpen en analyseren van portfolio-bewijsmateriaal op basis van leeruitkomsten en het 4Ps-framework:

- **Product** - tastbare eindproducten
- **Performance** - demonstraties in gecontroleerde omgevingen
- **Process** - navolgbare processen en reflectie
- **Practice** - handelen in authentieke beroepscontext

De app ondersteunt Nederlands en Engels en wordt gebouwd met React, Vite, Tailwind CSS en Recharts.

## Functionaliteiten

- Opsplitsen van leeruitkomsten in afzonderlijke onderdelen
- Koppelen van bewijsmateriaal aan leeruitkomsten en onderdelen
- Toewijzen van stakeholders aan bewijsmateriaal
- Analyseren van de dekking per leeruitkomst
- Visualiseren van de verdeling tussen Product, Performance, Process en Practice
- Exporteren van portfolio-overzichten naar Excel en PDF
- Importeren van eigen leeruitkomsten via Excel
- Aanpassen en opnieuw starten van analyses

## Vereisten

- Node.js 20 of hoger
- npm

## Lokale ontwikkeling

1. Clone deze repository:

   ```bash
   git clone https://github.com/GnaGna-devel/GroeiRadar.git
   cd GroeiRadar
   ```

2. Installeer de afhankelijkheden:

   ```bash
   npm ci
   ```

3. Start de ontwikkelserver:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000).

## Beschikbare scripts

| Opdracht | Beschrijving |
| --- | --- |
| `npm run dev` | Start de Vite-ontwikkelserver op poort 3000 |
| `npm run build` | Bouwt de productieversie in `dist/` |
| `npm run preview` | Start een lokale preview van de productiebuild |
| `npm run lint` | Voert TypeScript-controles uit met `tsc --noEmit` |
| `npm run clean` | Verwijdert de map `dist/` |

## Omgevingsvariabelen

De applicatie heeft normaal gesproken geen omgevingsvariabelen nodig. Zie `.env.example` voor een optionele configuratiefragment.

Als externe AI-functionaliteit wordt toegevoegd, kunnen API-keys via `.env.local` worden meegegeven:

```dotenv
GEMINI_API_KEY="jouw-api-key"
```

Gebruik API-keys niet in client-side productiecode of commits. Laad gevoelige configuratie in een beveiligde serveromgeving.

## Productiebuild

Maak een productiebuild met:

```bash
npm run build
npm run preview
```

De applicatie gebruikt relatieve asset-paden en kan daarom als statische site worden gehost, waaronder op GitHub Pages.

## Deployment

Pushes naar `main` of `master` worden via `.github/workflows/deploy.yml` automatisch gebouwd en gepubliceerd naar GitHub Pages. Deployment kan ook handmatig worden gestart via **Actions > Deploy React App to GitHub Pages > Run workflow**.
