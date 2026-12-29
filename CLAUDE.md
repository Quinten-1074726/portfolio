# Portfolio Quinten van der Vlies

Persoonlijke portfoliowebsite van **Quinten van der Vlies**, laatstejaars CMGT (Creative Media and Game Technologies) aan de Hogeschool Rotterdam, met de minor Digital Humans. Doel van de site: een **afstudeerstage** vinden in **front-end development** en/of **AI**.

De site moet **professioneel en clean** zijn, met een eigen sfeer (zie "Look & feel") en **subtiele, soepele interacties**. Het draait om **styling en vibe**, niet om spectaculaire animaties.

## Afspraken voor Claude Code

- Communiceer met Quinten in het **Nederlands**. De **inhoud van de site is Engels**, tenzij Quinten anders aangeeft.
- Werk in **kleine stappen**: één onderdeel per keer, daarna kort uitleggen wat er veranderd is en hoe Quinten het bekijkt (`npm run dev`).
- Quinten kent React, Tailwind, React Router, Framer Motion, Node/Express, MongoDB, Laravel en React Native. **Astro is nieuw voor hem**: leg Astro-concepten (islands, `client:*`-directives, content collections, `.astro`-componenten, routing, View Transitions) kort uit wanneer ze voor het eerst opduiken.
- **Verzin geen inhoud.** Ontbrekende teksten, data of afbeeldingen: duidelijke placeholders (`TODO:`) en het aan Quinten melden. Case-teksten schrijft Quinten zelf; Claude mag een eerste concept maken uit de README van een repo, gemarkeerd als concept.
- **Eenvoud boven spektakel.** Kies steeds de simpelste oplossing die er goed uitziet: eerst CSS/Tailwind, dan Motion, pas daarna iets zwaarders. Geen WebGL-scènes, 3D of complexe scroll-choreografie tenzij Quinten erom vraagt.
- Houd componenten **klein, leesbaar en herbruikbaar**; Quinten wil de code zelf begrijpen en uitbreiden.
- **Kopieer geen ontwerpen of code** van de referentiesites; gebruik ze als inspiratie.
- Nieuwe beslissingen (fonts, kleuren, lijst vs. carousel, enz.) **vastleggen in dit bestand** onder "Besluiten".
- Schrijf code in **JavaScript** (`.js`, `.jsx`), niet in TypeScript. Quinten heeft tot nu toe alleen met JavaScript gewerkt. Alleen bestanden die Astro als `.ts` verwacht (zoals `content.config.ts`) mogen `.ts` blijven, met zo min mogelijk TypeScript-syntax.

## Tech stack

| Onderdeel | Keuze | Opmerking |
|---|---|---|
| Framework | **Astro** | Statische pagina's; interactie via React-"islands" |
| Interactieve componenten | **React** (`.jsx`) | Navbar (mobiel menu), projectlijst/carousel, preloader, later AI-features |
| Statische componenten | **Astro** (`.astro`) | Layouts, footer, timeline, projectpagina's |
| Styling | **Tailwind CSS v4** | Design tokens in `src/styles/global.css` via `@theme` |
| Animatie | **CSS/Tailwind-transitions** + **Motion** (`motion/react`, de opvolger van Framer Motion) | Motion alleen binnen React-componenten |
| Pagina-overgangen | **Astro View Transitions** (`<ClientRouter />`) | Ingebouwd, zachte fade/slide |
| Content | **Content collections** (Markdown) | Geen database, geen CRUD |
| Hosting | **Vercel** | Auto-deploy bij push naar GitHub; later serverless functions voor AI |

Niet nodig om mee te beginnen: GSAP, Lenis, Three.js. Alleen toevoegen als een concreet effect er echt om vraagt, en eerst met Quinten overleggen.

### Opzetten (stap 1)

Project aanmaken in de huidige (gekloonde) repo-map, bijvoorbeeld:

```bash
npm create astro@latest .     # template: minimal, TypeScript: base, git: al aanwezig, javascript is wat ik nu weet als je mijn github ook checkt.
npx astro add react
npx astro add tailwind
npm install motion
npm run dev
```

Daarna de mappenstructuur (zie onder) aanmaken en de structuur aan Quinten uitleggen. Commit na elke afgeronde stap.

## Look & feel

**Vibe**: sci-fi, filmisch en ingetogen, stille donkere vlakken, koel licht, een vleugje stof/korrel, met strakke, technische details (mono-labels, dunne lijnen, nummering). Hoofdreferentie voor **styling en sfeer** is **rogierdeboeve.com** (niet voor het animatieniveau).

### Kleuren (Tailwind tokens)

Startwaarden; samen met Quinten bijstellen en het resultaat noteren onder "Besluiten".

```css
/* src/styles/global.css */
@import "tailwindcss";

@theme {
  /* Achtergronden: bijna-zwart en donkergrijs, nooit puur zwart */
  --color-void: #0a0b0d;        /* pagina-achtergrond */
  --color-night: #121418;       /* secties, footer */
  --color-graphite: #1a1d22;    /* kaarten, vlakken (Rogier gebruikt #1a1a1a) */
  --color-steel: #2a2e35;       /* hover-vlakken, scheiding */

  /* Tekst */
  --color-bone: #ecebe7;        /* primaire tekst: gebroken wit */
  --color-ash: #9a9ea6;         /* secundaire tekst */
  --color-smoke: #62666e;       /* labels, meta, uitgeschakeld */

  /* Accent: koel blauw (Blade Runner-licht) — spaarzaam gebruiken */
  --color-signal: #6f9bff;
  --color-signal-dim: #3d5a99;

  /* Optioneel tweede accent: warm stof (Dune) — alleen heel beperkt */
  --color-dust: #c9a27e;

  /* Lijnen en glas */
  --color-line: rgb(255 255 255 / 0.08);
  --color-glass: rgb(255 255 255 / 0.06);

  /* Fonts */
  --font-sans: "Inter Tight", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;
}
```

Regels:
- Basis is zwart/donkergrijs met gebroken wit. **Blauw** is het enige echte accent: voor focus-states, kleine indicatoren (bijv. een "available"-bolletje), links bij hover en de gloed in de achtergrond.
- Contrast voldoet aan WCAG AA (vooral `ash` en `smoke` op donker controleren).

### Typografie

- Rogier gebruikt **Neue Haas Grotesk** (betaald) voor tekst en **JetBrains Mono** voor labels.
- Voorstel: **Inter Tight** (gratis) als grotesk voor koppen en tekst, **JetBrains Mono** voor meta (jaartallen, labels, sectienummers, tags). Alternatieven om te vergelijken: Geist, General Sans, PP Neue Montreal (gratis voor persoonlijk gebruik). Keuze met Quinten maken.
- Grote koppen met strakke letterafstand (licht negatieve tracking), dunne tot normale gewichten; kleine **mono-labels in hoofdletters** met ruime tracking.
- Veel witruimte; lange regels vermijden (max. ~70 tekens).
- Fonts zelf hosten via **Fontsource** (`@fontsource-variable/inter-tight`, `@fontsource-variable/jetbrains-mono`).

### Bewegende achtergrond (simpel)

Sfeer: een donkere, licht stoffige ruimte met een zachte, koel-blauwe gloed die heel langzaam beweegt. Geen 3D.

Aanpak, in deze volgorde:
1. **Pure CSS** (begin hiermee): een vaste laag achter de pagina met 1–2 grote, vervaagde radiale gradients (blauw/grijs, lage opaciteit) die met een trage `@keyframes`-animatie (30–60 s) verschuiven, plus een **korrel-overlay** (SVG `feTurbulence`-noise als achtergrondafbeelding, opaciteit ~0.04–0.08). Optioneel een vage vignette aan de randen.
2. Optioneel daarna: de gloed licht laten meebewegen met de muis (kleine React-island, `client:idle`).
3. Pas als Quinten meer wil: een lichte shader (bijv. via OGL). Niet zonder overleg.

Eisen: tekst altijd goed leesbaar; bij `prefers-reduced-motion` staat alles stil; geen merkbare impact op performance (alleen `transform`/`opacity` animeren).

### Glass-styling (navbar en knoppen)

Geïnspireerd op Apple's glass/"Liquid Glass"-look:
- Halftransparant vlak (`bg-white/5` à `bg-white/8`) met `backdrop-blur-xl` en iets extra `backdrop-saturate`.
- Dunne lichte rand (`border border-white/10`) en een subtiele **bovenste highlight** (bijv. `inset 0 1px 0 rgb(255 255 255 / 0.12)` als box-shadow), plus een zachte schaduw eronder.
- **Navbar**: zwevend boven de content, gecentreerd, **pill-vorm** (`rounded-full`), ronder dan die van nikolailehbr.ink. Actieve pagina subtiel gemarkeerd (lichter vlak of klein blauw puntje).
- **Knoppen**: zelfde glas, `rounded-full`; hover = iets lichter vlak + zachte gloed; actief = kleine `scale(0.98)`.
- Fallback zonder `backdrop-filter`: minder transparante achtergrond (`bg-graphite/90`).
- Glas alleen voor navbar, knoppen en kleine zwevende elementen, niet voor grote vlakken (blijft rustig en snel).

## Pagina's en layout

- **Home**: hero (naam, rol "Front-end developer", korte intro, "available for internship"-indicator), uitgelichte projecten, links naar Projects/About/Timeline, footer.
- **Projects** (`/projects`): alle projecten als **compacte, typografische index** (rijen). Eventueel later een lijst/grid-schakelaar of carousel; eerst de lijst.
- **Project detail** (`/projects/[slug]`): zie hieronder.
- **Timeline** (`/timeline`): opleiding en werk als stappenplan.
- **About** (`/about`): wie Quinten is, skills, contact, link naar cv (PDF).

Navigatie: Projects, Timeline, About, plus Contact (springt naar de footer of opent mail). Projecten zijn eventueel ook bereikbaar via een **dropdown** in de navbar (zoals Rogiers project-index), maar alleen als dat rustig blijft.

### Projectdetailpagina (layout naar Rogier)

Volgorde van boven naar beneden:
1. Link terug: **"← All projects"** (mono-label).
2. **Titel** groot.
3. **Hero-beeld** (cover), breed, eventueel met afgeronde hoeken en dunne rand.
4. **Korte beschrijving** (1–2 alinea's) naast of onder een **meta-blok** in dunne rijen: `Year`, `Type` (web app, mobile app, …), `Context` (school/eigen project · team/solo), `Role`, plus `Stack`.
5. Knoppen: **"View live"** en/of **"View code"** (glass-knoppen), alleen als `live`/`repo` bestaat.
6. De **case-tekst** (Markdown body) in een smalle, leesbare kolom.
7. **Galerij**: extra afbeeldingen en eventueel video's, groot onder elkaar.
8. **"Next project"**: groot, klikbaar blok naar het volgende project (op basis van `order`).

### Mappenstructuur

```
src/
  components/        # .astro en .jsx componenten
  layouts/           # BaseLayout.astro (head, achtergrond, navbar, footer, view transitions)
  pages/             # index, projects/index, projects/[slug], timeline, about
  content/
    projects/        # één .md per project (+ map met afbeeldingen)
    timeline/        # één .md per stap
  content.config.ts  # schema's voor de collections
  styles/global.css  # Tailwind import, @theme tokens, achtergrond, glass-utilities
public/              # favicon, cv.pdf, og-image
```

## Content

### Projecten

Elk project is een Markdown-bestand in `src/content/projects/`; het schema wordt gevalideerd:

```md
---
title: SonarPop
summary: One-line description for lists and cards.
year: 2026
role: Front-end developer
type: Web app         # wat het is: Web app, Mobile app, AI agent, ...
context: school       # school | personal
team: true            # true = team, false = solo
stack: [React, Tailwind, Framer Motion, Chart.js]
cover: ./sonarpop/cover.jpg
gallery: [./sonarpop/1.jpg, ./sonarpop/2.jpg]
featured: true
order: 1
repo: Quinten-1074726/TLE3-Frontend-SonarPop   # optioneel
live: https://...                                # optioneel
draft: false
---

Case-tekst: context/probleem, wat Quinten bouwde, keuzes, resultaat, wat hij leerde.
```

Een nieuw project toevoegen = nieuw `.md`-bestand + afbeeldingen, pushen; Vercel zet het online. Optioneel later: als `repo` is ingevuld, tijdens de build talen/laatste update ophalen via de GitHub-API (build mag niet falen als dat mislukt).

### Timeline

Eén Markdown-bestand per stap in `src/content/timeline/` met: `title`, `organisation`, `type` (education / work / minor / other), `start`, `end` (of "present"), `location`, korte omschrijving, optioneel `skills`. Bekend: CMGT aan de Hogeschool Rotterdam (laatste jaar) en de minor Digital Humans. Jaartallen, eerdere opleidingen en werk: **vragen aan Quinten**.

### Kandidaat-projecten

Alle repo's zijn openbaar op github.com/Quinten-1074726 en mogen gelezen worden voor details en een eerste concept.

1. **SonarPop** (TLE3, teamproject): React-dashboard voor het visualiseren van sonar-data; Tailwind, Framer Motion, Chart.js; communiceert met een backend-API en een AI-model. Repo: `TLE3-Frontend-SonarPop` (README bevat nog placeholders).
2. **CineMatch** (PRG08 Smart Technologies): AI-agent die helpt een film te kiezen, met document retrieval, tools en de OMDb-API (Azure OpenAI). Repo: `PRG08-Opdrachten` (agent-opdracht).
3. **CineFind**: React Native/Expo-app om bioscopen en theaters in Nederland te vinden: zoeken, filteren, favorieten (AsyncStorage), lijst/grid-schakelaar, kaart en afstand op basis van locatie; NativeWind. Repo: `CineFind`.
4. **ExpenseTracker**: full-stack. React + Vite + Tailwind met beveiligde routes; Express + MongoDB met REST, pagination en JWT-login. Repo's: `ExpenseTracker-Frontend`, `ExpenseTracker-Backend`.
5. **CineMap** (WAF): Laravel-webapp met filters, watchlist, adminomgeving en poster-upload; Tailwind en Alpine.js. Repo: `WAF-Praktijkopdracht-CineMap`.
6. **Detective-game met AI-chatbot** (PRG08): interactieve game met een taalmodel. Repo: `PRG08-Opdrachten`.
7. **Vintro** (TLE4, jaar 2, teamproject, groot): app om een volledig sollicitatieproces te oefenen (cv, motivatiebrief, proefgesprek met feedback). React + Tailwind (front-end), Laravel + SQLite (back-end). Repo: `semvde/Vintro` (Quinten is contributor).
8. **NatuurMoment** (schoolproject, team, groot): interactief groepsspel in de natuur op de telefoon (foto-bingo, meerkeuzevragen, live scorebord). Laravel 12, Livewire, Tailwind, Alpine.js. Repo: `HenkHR/NatuurMoment` (Quinten is contributor).

**Niet opnemen**: PRG07-Opdrachten, FullStackWD-oefeningen, TLE1 Anti-AI Captcha, RAC-Security.

Rode draad voor de About: drie projecten draaien om film en bioscoop (CineFind, CineMap, CineMatch) — past ook bij de filmische look.

## Inspiratie per onderdeel

Links zijn ter referentie; veel sites laden hun inhoud met JavaScript/WebGL, dus via web-fetch zie je weinig. **Deze beschrijvingen zijn leidend.**

- **rogierdeboeve.com**: sfeer, kleuren, typografie (grotesk + mono), bewegende achtergrond als idee, projectindex, **projectdetail-layout**. Niet: het animatieniveau.
- **nikolailehbr.ink**: **glow/lichtval** op elementen in grijs en wit; zwevende **navbar** (bij Quinten ronder en glassy); **skills-sectie** gegroepeerd (Frontend, Backend, Design, Tools); content die bij laden **omhoog infadet**.
- **chihebnouri.live/timeline**: de **timeline als stappenplan** (structuur en inhoud, niet de stijl).
- **mats.zip** — **footer**: bijna-zwart, **twee kolommen** ("Contact" en "Navigation") met een grote, dunne kop; daaronder rijen: Contact = platform links, handle/waarde rechts in grijs; Navigation = paginanaam links, klein **pijltje** rechts.
- **dennissnellenberg.com**: projecten **onder elkaar in een lijst** met hover-afbeelding; bij Quinten **compacter**.
- **chriskalafatis.com**: **rolling text hover** (tekst rolt omhoog weg en komt van onderen terug), **sectienummers** zoals "01 // 04", preloader met oplopend percentage.
- **Apple**: de glass-look voor navbar en knoppen.

**Rode draad**: dunne rijen met links een titel en rechts meta-info (grijs of mono). Consequent gebruiken in projectlijst, timeline, skills, projectmeta en footer.

## Interacties (simpel houden)

Allemaal met CSS/Tailwind of Motion; korte duur (150–600 ms), zachte easing.

- **Fade-up bij laden**: content komt licht omhoog en vervaagt in, staggered (Motion of CSS-animatie).
- **Scroll-reveal**: elementen faden in zodra ze in beeld komen (Motion `whileInView` of `IntersectionObserver`).
- **Rolling text hover** op navigatie-items en knoppen (twee keer dezelfde tekst in een `overflow-hidden` span, `translateY` bij hover). Pure CSS.
- **Hover in de projectlijst**: rij licht op, pijltje schuift iets op; optioneel een kleine preview-afbeelding die verschijnt (alleen op apparaten met hover).
- **Pagina-overgangen**: Astro View Transitions met een zachte fade.
- **Preloader** (later, optioneel): korte percentage-teller (max. ~1 s), alleen bij het eerste bezoek per sessie; overslaan bij `prefers-reduced-motion`.

Bij `prefers-reduced-motion`: geen beweging, alleen directe weergave.

## Uitgangspunten

- Recruiters moeten **projects en contact binnen een paar seconden** vinden.
- **Snel**: weinig JavaScript buiten islands, afbeeldingen via Astro `<Image />`, fonts zelf gehost. Doel: Lighthouse 90+.
- **Toegankelijk**: semantische HTML, toetsenbordnavigatie, zichtbare focus-states (blauw), alt-teksten, voldoende contrast.
- **Responsive**: mobiel eerst testen; navbar werkt op mobiel (compact menu).
- **SEO/delen**: per pagina title en description, Open Graph-afbeelding.

## Bouwvolgorde

1. Astro-project opzetten met React, Tailwind en Motion; structuur uitleggen.
2. Design tokens en fonts in `global.css`; een simpele testpagina met kleuren, typografie en een glass-knop.
3. Achtergrond (CSS-gloed + korrel).
4. `BaseLayout` met glass-navbar, footer (stijl mats.zip) en View Transitions.
5. Content collections en schema's; projecten als concept invullen vanuit de repo's.
6. Projects-overzicht en projectdetailpagina.
7. Timeline en About (met skills).
8. Home met hero en uitgelichte projecten.
9. Interacties: fade-up, scroll-reveal, rolling text, hovers.
10. Optioneel: preloader, muis-reactieve gloed, lijst/grid-schakelaar.
11. Toegankelijkheid, performance en SEO nalopen; deployen naar Vercel.

## Besluiten

_(Hier noteren wat onderweg besloten wordt: gekozen fonts, definitieve kleuren, lijst vs. carousel, enz.)_

- **Dust als subtiel tweede accent** (2026-11-10): iets zichtbaarder dan "alleen heel beperkt", maar nooit dominant. Gebruikt voor: tekstselectie (`::selection`) en de warme lichtrand bovenop glass-knoppen bij hover. Blauw blijft het hoofdaccent (focus, links, indicatoren, gloed).
- **Breder doel en inhoud** (2026-11-10): de site is een algemeen portfolio, niet alleen voor de stage. Geen teksten over stage zoeken, school of minor op de site (dus geen "available for internship", geen CMGT/minor-feiten op de home).
- **Geen sectienummers en decoratieve lijnen** (2026-11-10): geen "01 // 04"-labels en geen scheidingslijnen tussen secties. Dunne lijnen alleen waar ze een lijst ordenen (projectrijen, footer-rijen).
- **Breed layout** (2026-11-10): alle content in de `wrap`-utility (max 150rem, zijmarge `clamp(1.25rem, 4vw, 4rem)`), ook de footer. Footer compacter dan eerst.
- **Rol**: "Creative developer" (2026-11-10).
- **Fonts** (2026-11-23, definitief): koppen in **Space Grotesk** (`--font-display`), de naam op de home en de navbar in **Host Grotesk** (`--font-brand`, class `font-brand`), bodytekst Inter Tight, labels JetBrains Mono. Schibsted Grotesk, Geist en `/styleguide` zijn verwijderd.
- **Home** (2026-11-10): naam (regel-voor-regel animatie bij laden) → 3 projecten + "Discover more" → korte About met knoppen "More about me" en "Timeline" → footer.
- **Hero-naam** (2026-11-11): hoofdletters, gewicht 500. "QUINTEN" linksboven met klein verticaal mono "van der" ernaast (`name-vertical`), "VLIES" rechts eronder. Rol + intro staan vanaf `xl` links naast "Vlies", daaronder onder de naam.
- **Skills** (2026-11-11): compact paneel (`Skills.astro`, data in `src/data/skills.js`) met iconen via Simple Icons (initialen als fallback) en 3 niveaus: Proficient / Comfortable / Familiar. Figma = 2, Creative Cloud = 3.
- **Navbar** (2026-11-11): vanaf `sm` groter (meer padding, 15px tekst, grotere thema-knop); op mobiel compact.
- **Grote schermen** (2026-11-13): de naam schaalt mee met `min(13.5vw, 27svh)` (max 24rem) en `wrap` mag tot 150rem, zodat de hero op 1920px en op grotere schermen dezelfde verhoudingen heeft.
- **Typografische hiërarchie** (2026-11-13): sectiekoppen (`heading-xl`, `heading-lg`) in HOOFDLETTERS, gewicht 500, net als de naam in de hero. Inhoudstitels (zoals projecttitels) in gewone schrijfwijze, gewicht 300. Geen extra font nodig.
- **Kleur op About** (2026-11-13): blauw/dust-gloed achter de foto, jaartallen in dust, rij-titels blauw bij hover, Qualities warm bij hover. Light-mode dust donkerder gemaakt (#7d5f40, 5.1:1) voor leesbaarheid.
- **About-opbouw** (2026-11-13): kort, **tijdloos** verhaal bovenaan (geen opleidingen, scholen, projecten of tools noemen, zodat het niet steeds aangepast hoeft te worden) met openingszin "I'm Quinten, a Dutch creative developer…", design + development, front-end, nieuwsgierig naar AI, en interesses (creatief, games, voetbal, film/series) verwerkt in het verhaal. Geen aparte "Beyond code"-sectie. Daarna Education → Internships → Experience → Skills (tree) + Qualities.
- **Contact** (2026-11-13): e-mail quintenvdvlies@gmail.com, LinkedIn, GitHub en Behance (als "Earlier design work", werk van het Grafisch Lyceum) in de footer.
- **Logo + loader** (2026-11-13): QV-logo (`src/assets/logo.png`) links in de navbar (in light mode geïnverteerd; op mobiel vervangt het de Home-link) en als favicon. Page loader: logo + teller 000→100 + lijntje (~1 s), daarna schuift het scherm omhoog; alleen bij het eerste bezoek per sessie, nooit bij reduced motion.
- **Timeline** (2026-11-13): één chronologische lijn (nieuwste eerst) met opleiding, stages en werk door elkaar, uit dezelfde data als About (`cv.js` → `timeline.js`). Alles wit, alleen wat nu loopt is blauw (gevuld en gloeiend); legenda toont alleen "Now". Jaartal alleen bij een nieuw jaar. De lijn vult zich (wit) tijdens het scrollen. Vanaf `md` staat de lijn in het midden en wisselen de stappen links/rechts af (jaartal aan de overkant); op mobiel één kolom met de lijn links. Anders dan About (lijsten per categorie), zodat het niet dubbel voelt.
- **Hero-teksten** (2026-11-13): hero vult het eerste scherm (90svh). Rol "Creative developer" in mono, hoofdletters, ruime tracking. Tagline "Using creativity to bring design and code together in websites and apps that look and feel right." Rechtsonder alleen mono-labels "Based in the Netherlands" / "Design · Code" (geen knoppen, geen AI). About-preview opent met "Design-minded. Code-driven."
- **Projects** (2026-11-13): content collection `projects` (`src/content.config.js`, JavaScript) met één .md per project; `src/data/projects.js` haalt ze op (zonder drafts, op `order`). `/projects` is een lijst: grote titel links, rechts de stack als glass-chips (max 4 + "+N"), jaar en pijltje; bij hover opent de omschrijving met type en rol (geen "Updated"; die staat alleen op de detailpagina). GitHub-koppeling (`src/data/github.js`): talen en laatste update worden tijdens de build opgehaald (gecached, optioneel `GITHUB_TOKEN` in `.env`), en de build faalt nooit als GitHub niet bereikbaar is. `/projects/[slug]` volgt de detail-layout hierboven; home toont de projecten met `featured: true`. Opleiding/werk is géén collection maar `src/data/cv.js`. Projectdata is een concept uit CLAUDE.md + GitHub.
- **Projectvolgorde** (2026-11-16): nieuwste eerst (`year`, dan optioneel `month`, dan `order`); projecten zonder jaar onderaan. De home toont de projecten met `featured: true` (zelf gekozen, niet automatisch de nieuwste). Sinds 2026-12-29: Berrie, Vintro, SonarPop.
- **Projectdetailpagina** (2026-11-16): titel → links omschrijving + knoppen (GitHub-knop met icoon, "View live ↗"), rechts info-rijen (Year, Role, Type) met daaronder Stack en Languages **naast elkaar** als glass-chips (`Chip.astro`) → "About the project" (alleen About, geen feature-lijsten) links met rechts de preview (video, anders de cover) → collage van screenshots (`gallery`, `Collage.astro`: alleen staande beelden = rij naast elkaar, gemengd = masonry) → design-carousel (`designs` = wireframes/styleguide/Figma-beelden, optionele `figma`-link; `DesignCarousel.astro`). Verschijnt alleen als een project `designs` of `figma` heeft, ook in dev geen placeholder (niet elk project heeft design-werk) → Next project. Video in `public/projects/<slug>/`. Ontbrekende media tonen alleen in `npm run dev` een gestippelde placeholder (`MediaPlaceholder.astro`).
- **Accenten op de projectpagina** (2026-11-16): talen met een klein bolletje in de GitHub-taalkleur, jaartal in dust (mono), zachte blauw/dust-gloed achter de preview.
- **Media-workflow** (2026-11-16): Quinten zet ruwe bestanden in `media-inbox/<project>/` (staat in `.gitignore`); Claude verwerkt ze. Video's: H.264 MP4 (iPhone-HEVC speelt niet overal), zonder geluid, 30 fps, langste zijde ±1440–1600px, CRF 28, `+faststart`, liefst < 5 MB → `public/projects/<slug>/preview.mp4`. De preview-video houdt zijn eigen verhouding (staand of liggend), max 75svh hoog.
- **Type vs. Context** (2026-11-16): `type` = wat het project is (Web app, Mobile app, AI agent, Web game …), `context` = school of personal, `team` = true/false. Getoond als Type en Context ("School project · Team"); team/solo is voor bezoekers het belangrijkst, samen met de rol.
- **Collage** (2026-11-23): staande beelden (telefoonschermen) in een rij naast elkaar, liggende beelden daaronder als masonry; nooit meer kolommen dan er beelden zijn. Desktop-screenshots van een mobiele app worden bijgesneden tot het middelste deel (liever: screenshots maken in telefoonweergave via DevTools, Ctrl+Shift+M).
- **Design-sectie** (2026-11-23): eerst de wireframes, dan de styleguide (`designs: [wireframes, styleguide]`). Heeft nu: SonarPop, Vintro, NatuurMoment.
- **Lange projecttitels** (2026-11-23): de titel op de detailpagina (`heading-fit`) wordt kleiner als het langste woord niet in de breedte past (bijv. EXPENSETRACKER).
- **Ondertitels** (2026-11-23): de `summary` zegt in één zin **wat het project is en wat je ermee doet**, niet welke techniek of features (die staan in de Stack-chips en de About-tekst). "About the project" kort houden (±50–80 woorden), met de eigen rol erin bij teamprojecten.
- **404-pagina** (2026-11-23): "Lost in space" met knoppen naar Home en Projects.
- **CV-knop** (2026-11-23): "Download CV" verschijnt alleen als `public/cv.pdf` bestaat (wordt tijdens de build gecontroleerd). Quinten levert de PDF later aan.
- **Bewegende achtergrond** (2026-11-23): eerst CSS-vlekken geprobeerd (te weinig). Nu: donkere, golvende "rook" via een kleine WebGL-shader zonder library (`Background.astro`, domain-warped noise in void + koel blauwgrijs), plus CSS-korrel erover. Halve resolutie, max 30 fps, stil bij reduced motion, niet zichtbaar in light mode. Snelheid: `uTime * 0.025` in de shader.
- **Mobiel** (2026-11-23): `overflow-x: clip` op de body, zodat gloed-effecten de pagina niet zijwaarts laten scrollen.
- **Hosting** (2026-11-23): Vercel (gratis Hobby-plan), domein quintenvdvlies.nl bij OVH (DNS bij OVH). Hoofdadres is **www.quintenvdvlies.nl** (aanbeveling Vercel); quintenvdvlies.nl stuurt door. `site` in astro.config staat op de www-versie. Voor livegang: font definitief kiezen, ongebruikte fonts en `/styleguide` verwijderen, `site` in `astro.config` + Open Graph toevoegen.
- **Lightbox** (2026-12-29): screenshots in de collage en de design-carousel zijn klikbaar en openen groot in een `<dialog>` (`Lightbox.astro`), met pijltjes, teller ("2 / 6"), pijltjestoetsen, swipen en Esc. Collage en designs zijn aparte groepen. Animaties met de Web Animations API: de foto groeit uit de miniatuur en krimpt er bij sluiten in terug, bij bladeren schuiven oude en nieuwe foto tegelijk in elkaar over (grote versie eerst geladen). Gewone hand-cursor plus een klein glass "vergroot"-rondje bij hover (geen zoom-cursor). Uit bij reduced motion.
- **Berrie** (2026-12-29): het Digital Humans-project ("Berrie voor 't Zoet", repo `DH-Berrie`, live op dh-berrie.vercel.app) staat erbij, bevestigd door Quinten (full-stack, team). Stack inclusief 3D-tools Blender, Trellis en Mixamo.
