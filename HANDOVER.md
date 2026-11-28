# ParkPilot: overdrachtsdocument

Eerste versie 21 november 2026. **Laatst bijgewerkt: 28 november 2026, 19:15** (zie logboek, hoofdstuk 16). Doel: een nieuwe Claude-chat, ook in een ander account, kan hiermee zonder voorkennis verder bouwen. Alles wat nodig is staat hier of in de repo. Lees dit eerst helemaal, vooral de hoofdstukken 2, 3, 4.1, 12 en **15**.

**Vaste afspraak:** Claude werkt dit document bij na elke wijziging, beslissing of nieuwe kennis, in dezelfde beurt, zowel in het claude.ai-project "ParkPilot" (`claude/ParkPilot-HANDOVER.md`) als in de repo (`HANDOVER.md`). Wat Claude leert over Remco's werkwijze en voorkeuren, en alles wat hij een "framework feature" noemt, gaat naar hoofdstuk 15.

---

## 1. In het kort

**ParkPilot** is een mobile-first PWA (iPhone, "Zet op beginscherm") voor Disneyland Paris, technisch uitbreidbaar naar andere parken. Je volgt favoriete attracties en shows, ziet live wachttijden, storingen, showtijden en afstanden, en bouwt een persoonlijk dagprogramma.

- **Eigenaar/gebruiker:** Remco (GitHub: `RemcoNLD`). Nederlandstalig. Gebruikt de app zelf, en hooguit mensen die hij kent.
- **Live:** https://parkpilot.remco-dv.workers.dev
- **Repo:** https://github.com/RemcoNLD/parkpilot (publiek). Cloudflare Workers Builds bouwt en deployt automatisch bij elke commit.
- **Stack:** Vite + TypeScript (vanilla, geen framework) · één Cloudflare Worker (API + statische assets) · Cloudflare D1 (SQLite) · live data van ThemeParks.wiki.
- **Versie in de code:** `0.23.4` (28 nov 2026 ~19:15): storingstabel sluit een lopende storing af zodra de live-stand geen storing meer meldt (6.13). Daarvoor `0.23.3` (25 nov 2026 ~12:10): heel dunne verticale lijntjes op 9, 12, 15, 18 en 21 uur in de grafiek (6.5). Daarvoor `0.23.2` (24 nov 2026 ~20:30): help en rondleiding leggen uit dat een grijze grafieklijn op de laatst bekende wachttijd blijft en dat grijs onderin op 0 dicht/onderhoud is (6.5b). Daarvoor `0.23.1` (23 nov 2026 ~22:55): beheer-app met OpenStreetMap-kaart en versienummer altijd in beeld (6.15). Daarvoor `0.23.0` (23 nov 2026 ~22:45): kijkplekken alleen in het park en met ±50 m of beter; nieuwe plek onbevestigd in gebruik, vervangen/verwijderen pas na akkoord; **beheer-app** `/admin.html` met pushberichten (6.15). Daarvoor `0.22.3` (23 nov 2026 ~22:05): regel onder de naam "▼ −5 · @24 min geleden", bevestigd weg uit de rij, veranderd nooit recenter dan de bron (6.2). Daarvoor `0.22.2` (23 nov 2026 ~21:35): grafiek verspringt niet meer na bijwerken (6.5). Daarvoor `0.22.1` (23 nov 2026 ~21:10): uitlegteksten uit beeld naar Help (15.4 punt 15), "veranderd … / bevestigd …" (6.2), detailvenster van een show vanuit een andere dag (6.4), onleesbare verwachte tijd bij gevolgde show. Daarvoor `0.22.0` (23 nov 2026, gepusht naar `main` om ~20:42, commit 9012567): rondleiding begint met welkom + koppelcode en de keuze Meteen beginnen / Rondleiding (6.12); bezette eigen code → vraag om dat lijstje te openen (6.12); detailvenster opnieuw geordend met "Over deze cijfers" ingeklapt (6.4). Daarvoor `0.21.2`, gepusht naar `main` op 23 nov 2026 ~18:50: menu (☰) linksboven met uitklapmenu eronder, op de EVailability-manier (6.2, 15.3 punt 16). Daarvoor 0.21.1: storingstabel sorteerbaar via de kop (6.13). Daarvoor 0.21.0: langdurig dicht → Onderhoud (6.14) en storingen van vandaag als compacte tabel (6.13). Daarvoor 0.20.0 (storingen als tijdlijnen, door Remco afgekeurd) en 0.19.0 (commit a08faa6): grijs bij een stille bron (6.5b), rondleiding met schermafbeeldingen (6.12), menuknop ☰, waarschuwingen bij de koppelcode. Daarvoor 0.18.1 (grafiek opening–sluiting) en 0.18.0 (rondleiding, help, stippellijn). Nog niet door Remco bevestigd. 0.9.0 (single rider) bevestigd met "Werkt".
- **Beheer-app (sinds 0.23.0):** https://parkpilot.remco-dv.workers.dev/admin.html, eigen beginscherm-app "PP Beheer" met pushberichten, alleen voor Remco (wachtwoord). Zie 6.15.
- **Rondleiding en help (sinds 0.18.0):** zie 6.12. De menuknop **linksboven** (☰, sinds 0.21.2; daarvoor rechtsboven, tot 0.19.0 een tandwiel) klapt eronder open met Instellingen / Help / Rondleiding.
- **Bij elke nieuwe versie:** nummer ophogen in `version.ts` + `package.json` **én** een regel toevoegen bovenaan `apps/web/src/changelog.ts` (in de app: Instellingen > Wat is er nieuw), in het Nederlands (`changes`), Engels (`en`) én Portugees (`pt`), datum als `JJJJ-MM-DD`. Korte, gewone taal, gericht op wat Remco ziet.
- **Meertalig:** Nederlands, Engels (sinds 0.13.0) en Portugees (sinds 0.16.0). Elke tekst in de app staat in `apps/web/src/i18n.ts` (nl + en + pt). Nooit losse teksten in `main.ts`; nieuwe teksten altijd in alle drie de talen; zie 6.9.
- **Schermnamen (sinds 0.14.0):** "Alles" (was Overzicht, Engels All) en "Mijn dag" (was Mijn programma, Engels My day). In code en dit document heten ze nog `full`/Overzicht en `plan`/Mijn programma.
- **Fase:** fase 1 (basis + veel extra's) is af. Fase 2 (vertrekmeldingen, Web Push, looproutes) is nog niet begonnen.
- **Werkwijze sinds 21 nov 2026:** Claude commit zelf naar GitHub; Remco werkt vanaf zijn telefoon (zie 4.1).

---

## 2. Hoe Remco werkt, en wat hij van Claude verwacht

Dit is het belangrijkste hoofdstuk voor een nieuwe chat. De groeiende, volledige lijst staat in **hoofdstuk 15**; hier de kern.

- **Taal:** altijd Nederlands, direct en zonder omhaal. Geen lange recaps.
- **Kritisch zijn:** Remco zei letterlijk: "Wees kritisch als ik vragen stel want ik kan het niet altijd helemaal goed inschatten." Als een idee weinig oplevert, zeg dat eerlijk (voorbeeld: de geforceerde verversknop levert hooguit een halve minuut op omdat de bron zelf minuten oud is). Verzin niets: noem wat je niet kon controleren.
- **Hij kan niet met een terminal werken.** Hij wil geen commando's uitvoeren.
- **Hij werkt vanaf zijn telefoon.** Claude commit zelf naar GitHub (4.1); Remco vraagt, kijkt in de live app en keurt goed. Alleen als de koppeling niet werkt geldt de oude zip-route:
  1. Claude levert een **volledige `parkpilot.zip`**.
  2. Remco pakt die uit en sleept de mappen/bestanden naar de GitHub web-UI (Add file → Upload files).
  3. Cloudflare bouwt automatisch. Hij kijkt of de build "Ready" is.
  - Mapstructuur telt (eerder ontbrak `apps/web/index.html` of stonden bestanden in de root). Verwijderde/hernoemde bestanden verwijdert upload niet.
- **Hij werkt met screenshots** (vaak van een smal desktopvenster of telefoon) en beschrijft in korte zinnen wat hij wil. Interpreteer royaal, maar bouw niet meer dan gevraagd.
- **Versienummer:** altijd in de app zichtbaar (kop + voet + instellingen). Verhoog het bij elke app-levering, zodat hij kan controleren welke versie live staat.
- **Wat hij mooi/niet mooi vindt:** zie hoofdstuk 10 en 15. Lees die vóór je UI aanpast.
- Zijn tooncheck-vragen ("Is dat een idee?") zijn echte vragen. Eerst beantwoorden, pas bouwen als hij dat duidelijk vraagt ("Niet uitvoeren" betekent echt niet uitvoeren).
- **Dit document altijd bijwerken** (zie de vaste afspraak bovenaan).

---

## 3. Werkomgeving van Claude (sandbox) en beperkingen

Wat in de sessies tot nu toe gold (kan anders zijn in een nieuwe chat, controleer het):

- Projectmap: `/home/claude/parkpilot`, een clone van de repo. **Bron van waarheid is de GitHub-repo.** Begin een nieuwe chat met `add_repo` (RemcoNLD/parkpilot, push) en `git clone --depth 1`.
- **Bash had geen algemeen netwerk.** Geen `npm install`, geen `vite build`, geen `wrangler`. Wel `tsc` en Node 22 (met `node:sqlite`). Git naar GitHub loopt via een eigen proxy en werkt wel (4.1). Package-installs vereisen dat Remco netwerktoegang in zijn instellingen aanzet (werkt pas in een nieuwe chat).
- **WebFetch/WebSearch** werken, maar `api.themeparks.wiki` stond niet op de allowlist en Wikipedia was niet bereikbaar. Live API-gedrag is nooit zelf gezien, alleen afgeleid uit documentatie en screenshots van Remco.
- **Screenshots kunnen wél (ontdekt 21 nov 2026):** de sandbox had Bun (`/root/.bun/bin/bun`), Google Chrome (`/usr/bin/google-chrome`) en Playwright (`/opt/npm-tools/node_modules/playwright`). `[PP_LANG=en-US] [PP_HOURS=none|closed] [PP_RICH=1] bash tools/screenshot.sh [dark|light] [settings|history|main|lang|queue|game|tour|help|tourshots]` bouwt de app met Bun (zonder vite/npm install), serveert hem met nep-API-antwoorden via Playwright en maakt screenshots op 390×844 (iPhone-formaat) in `/tmp/ppshot/shots/`. Scenario's: `issues` (storingspagina met tijdlijn van vandaag; alleen zinvol met `PP_RICH=1`), `settings` (instellingenscherm), `history` (verloop online, zonder bereik uit de cache, en na herstel), `main` (overzicht, uitklappen, detailvenster) `lang` (taalschakelaar: EN kiezen, herladen, terug naar Auto; print de uitkomst) `queue` (inchecken in de rij, zie 6.10) en `game` (inchecken → vraag → naam → potje → einde met hiscores, zie 6.11; print de localStorage-sleutels van het spel), `tour` (alle stappen van de rondleiding, elke koppelcode-keuze, afsluiten en herladen; print of hij wegblijft) en `help` (tandwielmenu, helpscherm, onderwerp open, door naar koppelcode, kop in Mijn dag). Alle andere scenario's zetten `pp.tour` vooraf op `done`, anders staat de rondleiding over alles heen. Menu sinds 0.21.2: scenario's klikken op `.menu-btn` en dan `.menu button:nth-child(1)` (Instellingen) of `(2)` (Help). `PP_RICH=1` (automatisch bij `tourshots`): rijke nepdata met 9 attracties, favorieten, een storing, onderhoud, een attractie met stille bron (Cars ROAD TRIP), eigen positie en een vaste klok op 14:10 Parijse tijd (`page.clock.install`). **Afbeeldingen voor de rondleiding: `bash tools/tour-shots.sh`** (zie 6.12). Bestanden uit `apps/web/public` worden ook geserveerd. De nep-API heeft ook de stippellijn-gegevens (`?ref=weeks`, sleutel `'…/history/A1?ref'`), zichtbaar in `main` (uitklappen). `PP_LANG` = taal van de nep-telefoon (standaard `nl-NL`; `de-DE` test de terugval op Engels). Pas de stappen in `tools/screenshot.cjs` aan voor andere schermen. Gebruik dit bij UI-wijzigingen en bekijk de PNG met Read. Beperkingen: Chrome, geen iOS Safari; geen echte touch/gps; nepdata.
- **Gevolg:** vóór 0.12.1 is de frontend **nooit in een browser bekeken door Claude**; daarna alleen via deze screenshots. Zeg in elke oplevering wat wel en niet bekeken is ("in Chrome-screenshot gezien, niet op een iPhone").
- Typecheck frontend: zit nu in `bash tools/test-worker.sh` (stap "typecheck app", via `tools/tsconfig.web.json` + `tools/vite-shim.d.ts`). De oude filtermethode (`tsc -p apps/web | grep ...`) verborg echte fouten omdat de ontbrekende vite-types de check verstoorden; niet meer gebruiken.
- **Worker typecheck + test:** `bash tools/test-worker.sh`. Doet: typecheck van `worker/src` met `tools/cf-shim.d.ts` (minimale Cloudflare-typen, geen `npm install` nodig), compileert naar `.test-build/` (CommonJS, staat in `.gitignore`) en draait `tools/worker-test.cjs`: nep-D1 met `node:sqlite` en de echte migraties, nep-`fetch` voor ThemeParks.wiki met vaste nepdata op de Parijse datum. **Verwacht: drie geslaagde typechecks (worker, app), 42 × `ok` en "alles ok".** (De showprogramma-test controleert sinds 0.13.0 ook het veld `basis`.) Opnieuw opgebouwd op 21 nov 2026 (de oude `tools/` stond nooit in de repo). Gedekt: health/versie, parken, entiteiten, live (alleen lezen), schema, profiel, favorieten, voorkeuren, koppelcodes (sterk, eigen, 409, 404, rate limit), tracking-modi (uit / overdag met park dicht / open), cron-schrijfgedrag, wijzigingsdetectie, historie, vorige weken (gemiddelde zelfde weekdag, alleen open tijden, oude weken tellen niet), bewaartermijn 29 dagen, stille bron (één stale-regel, terug actief één open-regel, wijzigingsgegevens blijven kloppen), showprogramma (bron vandaag, verwacht morgen), datumgrenzen, kijkplekken, spel-hiscores (beste per naam, rang, onzin geweigerd), storingen van vandaag (periodes, lopend, al bezig vóór middernacht), langdurig dicht (`isLongClosed`). Showtijden in de nepdata staan om 12:00 en 23:00 Parijse tijd, zodat de test rond middernacht niet omvalt.
- tsc in de sandbox was versie 7 (Go-versie): `moduleResolution: node` bestaat daar niet meer; de test-tsconfig laat die optie daarom weg.
- Gebruikte ontwerpconventie: geen framework; DOM-helpers `h()` en `svg()` in `apps/web/src/dom.ts`.
- Dit document staat in het claude.ai-project én als `HANDOVER.md` in de repo. Houd beide gelijk; het projectdocument is leidend als ze verschillen.

---

## 4. Deploy-pipeline en bekende valkuilen

- Cloudflare Worker `parkpilot` is gekoppeld aan de GitHub-repo via **Workers Builds**.
  - Build command: `npm run build` (= `vite build apps/web`).
  - Deploy command: `npm run deploy:cloudflare` (= `wrangler deploy && wrangler d1 migrations apply DB --remote`).
  - Root directory: repo-root. `package.json` moet in de root van de repo staan.
- D1 wordt automatisch aangemaakt door wrangler (binding `DB` zonder `database_id`). Migraties in `worker/migrations/` draaien bij elke deploy (0001 t/m 0008).
- `wrangler.toml`: `[assets]` met `run_worker_first = ["/api/*"]` en `not_found_handling = "single-page-application"`; cron `*/5 * * * *`.
- Gezien in het verleden:
  - "package.json not found": bestanden stonden in een submap van de repo.
  - "Missing script deploy:cloudflare": oude `package.json`. "Retry build" bouwt dezelfde commit, dus zinloos; er moet een nieuwe commit komen.
  - "Could not resolve entry module apps/web/index.html": `index.html` ontbrak.
  - github.dev werkte niet.

### 4.1 Claude commit zelf (actief sinds 21 nov 2026)
**Hoe het is gekoppeld (route die werkte):**
1. Remco opende claude.ai/code en verbond GitHub (niet via "Add custom connector", dat is de verkeerde plek).
2. Daarna moest de **Claude GitHub App** nog op de repo worden geïnstalleerd: https://github.com/apps/claude/installations/select_target → RemcoNLD → parkpilot. Zonder die app kan Claude alleen lezen.
3. In de chat: `add_repo` (owner RemcoNLD, repo parkpilot, access push), dan `git clone --depth 1 https://github.com/RemcoNLD/parkpilot /home/claude/parkpilot`.

**Werkt / werkt niet (getest 21 nov 2026):**
- Clone en `git push` van een branch: **werkt** (`git -c push.negotiate=true push -u origin BRANCH`).
- Een remote branch verwijderen (`git push --delete`) en schrijven via `gh api`: **geblokkeerd** door de proxy. Claude kan dus geen branches opruimen; dat moet Remco in GitHub doen (Branches → prullenbak).
- Rechtstreeks naar `main` pushen: **werkt** (getest 21 nov 2026, commit f2ec320).
- **`add_repo` kan per chat mislukken** ("Unauthorized Access", gezien 21 nov 2026 rond 14:55). Dan geen schrijfrechten. In een volgende chat werkte het weer zonder dat Remco iets deed. **Let op:** code die niet gepusht is, bestaat niet meer in een nieuwe chat (de sandbox is leeg); die moet opnieuw gebouwd worden of via de zip-route naar GitHub.

**Afspraak:** wijzigingen gaan rechtstreeks naar `main` (meteen live, net als vroeger met uploads); elke app-versie is zichtbaar genummerd. Bij grote of risicovolle wijzigingen eerst overleggen. Als `main` geblokkeerd blijkt: push naar een branch `claude/...` en Remco voegt de pull request samen in de GitHub-app.

---

## 5. Architectuur en bestandskaart

```
parkpilot/
├─ package.json, wrangler.toml, README.md, HANDOVER.md, .gitignore
├─ packages/shared/src/
│   ├─ index.ts        gedeelde types en DEFAULT_PREFERENCES, TrackingMode
│   └─ version.ts      APP_VERSION
├─ worker/
│   ├─ migrations/     0001_init … 0008_location_review.sql
│   └─ src/
│       ├─ index.ts        router (fetch + scheduled)
│       ├─ parks.ts        parkconfiguratie (dlp-disneyland, dlp-studios)
│       ├─ themeparks.ts   upstream-client, ID-resolutie, getEntities/getLive/getSchedule
│       ├─ tracker.ts      wachttijd-historie, tracking-modus, cron (trackAll)
│       ├─ shows.ts        showtijden bewaren + programma per dag + verwachting
│       ├─ locations.ts    kijkplekken: parkgrens, nauwkeurigheid, inzendingen (6.8, sinds 0.23.0)
│       ├─ admin.ts        beheer-API /api/admin/… + versiebericht (6.15)
│       ├─ push.ts         Web Push zonder npm (VAPID + aes128gcm), van EVailability (6.15)
│       ├─ auth.ts, recovery.ts, util.ts
├─ apps/web/
│   ├─ index.html, vite.config.ts, tsconfig.json
│   ├─ public/ manifest.webmanifest, sw.js, iconen, admin.html + admin-sw.js + admin.webmanifest + admin-iconen (beheer-app, 6.15), tour/ (48 schermafbeeldingen voor de rondleiding, gegenereerd)
│   └─ src/
│       ├─ main.ts   (≈1300 regels) state, render, alle schermen
│       ├─ api.ts, dom.ts, format.ts, geo.ts, logic.ts, theme.ts
│       ├─ icons.ts, art.ts (park-skyline), kindart.ts (illustraties detailvenster)
│       ├─ info.ts   omschrijvingen/lengtes/gebied/jaar
│       ├─ i18n.ts   alle teksten (nl + en + pt), taalkeuze en -detectie (6.9)
│       ├─ changelog.ts  versiegeschiedenis voor "Wat is er nieuw" (nl + en + pt)
│       ├─ sim.ts    simulatiestand (verzonnen data)
│       ├─ game.ts   spelletje tijdens het wachten (Ballonvlucht, canvas) + hiscores (6.11)
│       ├─ onboarding.ts  rondleiding voor nieuwe gebruikers + helpscherm (6.12)
│       └─ style.css
└─ tools/  test-worker.sh, worker-test.cjs, screenshot.sh, screenshot.cjs, tour-shots.sh, tsconfig.worker.json, tsconfig.test.json, tsconfig.web.json, cf-shim.d.ts, vite-shim.d.ts
```

De oude losse bestanden in de repo-root (`dom.ts`, `main.ts` enz. van de eerste uploads) zijn op 21 nov 2026 verwijderd; ze werden niet door de build gebruikt. `.gitignore` toegevoegd (node_modules, dist, .wrangler, .test-build).

### Worker
- `GET /api/health` → `{ok, version}`
- `GET /api/parks`, `GET /api/parks/:id/entities` (vult kijkplekken van gebruikers in bij shows zonder bronlocatie: `locationSource: 'user'`, `locationAccuracy`, `locationUpdatedAt`; cache 120 s, was 3600)
- `GET /api/parks/:id/live[?fresh=1]`: live data, verrijkt met "gewijzigd"-gegevens uit D1. Alleen lezen. `fresh=1` slaat de ThemeParks-cache over (max 1x per 10 s per park per isolate).
- `GET /api/parks/:id/schedule`: openingstijden vandaag + komende dagen.
- `GET /api/parks/:id/shows?date=JJJJ-MM-DD` (vandaag t/m +13 dagen): programma per dag, tijden gemerkt `bron` of `verwacht`. Uitleg bij verwachte tijden: `expectedBasis` (Nederlandse zin, oud) en sinds 0.13.0 `basis: {kind: lastWeek|lastSeen|mixed, date}`, waar de app zelf een zin in de gekozen taal van maakt.
- `GET /api/parks/:id/history/:entityId?since=today|hours=N`: wachttijdverloop uit `wait_log`.
- `GET /api/parks/:id/incidents` (sinds 0.20.0): storingen van vandaag voor het hele park: `{date, from, incidents: [{entityId, start, end|null, startKnown}]}`. Aaneengesloten `down`-periodes uit `wait_log` (`buildIncidents()` in `tracker.ts`); `stale` breekt een storing niet af; `end: null` = loopt nog; `startKnown: false` = liep al bij middernacht. Twee leesquery's, cache 60 s. Zie 6.13.
- `GET /api/parks/:id/history/:entityId?ref=weeks` (sinds 0.18.0): zelfde weekdag in de vier voorgaande weken, per 5 min gemiddeld over de weken waarin de attractie open was; tijden omgezet naar vandaag; alleen wijzigingen; `dates` = gebruikte dagen. `buildWeekRef()` in `tracker.ts`. Cache 1 uur. Zie 6.5.
- `POST /api/profile`, `/api/profile/redeem`, `/api/profile/recovery-code`.
- `GET/PUT/DELETE /api/favorites/...`, `GET/PUT /api/preferences/:parkId`.
- `PUT/DELETE /api/locations/:parkId/:entityId` (profiel nodig): kijkplek van een show opslaan/verwijderen, zie 6.8. PUT met `{lat, lng, accuracy, replace}`; bestaat er al een plek en is `replace` niet `true`, dan `409 location_exists` met `current`. Alleen shows zonder bronlocatie (`409 has_source_location`). **Sinds 0.23.0:** `accuracy` verplicht en ≤ 50 m (`400 low_accuracy`), in het park (`400 outside_park`, was 3 km-cirkel), antwoord `{ok, pending}`: `pending: true` = voorstel wacht op de beheerder. 30 per uur per profiel. Entiteiten hebben `locationConfirmed`.
- `GET /api/admin/review`, `POST /api/admin/review/:id {action: approve|reject}`, `GET/POST /api/admin/push` (sinds 0.23.0, beheerderswachtwoord als Bearer; zie 6.15).
- `GET /api/game/:game/scores` (publiek, cache 15 s): top 10. `POST /api/game/:game/scores` (profiel nodig) met `{name, score}`: bewaart alleen de beste score per profiel + naam, geeft `{top, rank, best}`. Naam 1–16 tekens (stuurtekens en `<>` eruit), score geheel getal 1–9999, 60 per uur per profiel. Alleen spel `balloon` (`GAMES` in shared).
- `GET/PUT /api/settings/tracking`: `off | park-hours | always`, server-breed.
- `scheduled()` draait `trackAll` elke 5 minuten.

### Database (D1)
`profiles`, `devices`, `favorites`, `preferences`, `rate_limits` (0001) · `wait_state` (0007: kolom `stale`: > 0 = bron stil sinds, < 0 = weer actief sinds −waarde, 0 = nooit), `wait_log` (status ook `stale` sinds 0.19.0; 0002, sinds 0.18.0 29 dagen, was 7; `LOG_RETENTION_SEC` in `tracker.ts`) · `show_seen` (0003, 60 dagen) · `app_settings` (0004) · `user_locations` (0005: kijkplekken, één per show, met `accuracy_m`, `profile_id`, `updated_at`; 0008: `confirmed`) · `location_submissions` (0008: elke inzending new/replace/delete met status pending/approved/rejected/superseded, vlaggen, vorige plek; ook de geschiedenis) · `admin_push_subs` (0008: pushabonnementen beheer-app; VAPID-sleutel in `app_settings` `push_vapid`, laatst gemelde versie `notified_version`) · `game_scores` (0006: één regel per spel + profiel + naam met de beste score; groeit niet mee met het aantal potjes).

### Authenticatie (anoniem)
- Geen account. `POST /api/profile` geeft `deviceId.token`, bewaard in localStorage. Bearer-token, SHA-256-hashes in D1.
- **Koppelcode** laat hetzelfde profiel op meerdere toestellen werken. Eigen codes 4 tot 24 tekens; `409 code_taken` als bezet; "sterke" code is 12 tekens. Rate limit via D1. Zwakke codes zijn te raden: bewust geaccepteerd voor persoonlijk gebruik.

### Tracking (kostenbewust, zie hoofdstuk 8)
- Alleen de **cron** schrijft naar `wait_state`/`wait_log`, volgens de tracking-modus (`off`; `park-hours` = 30 min voor opening tot 30 min na sluiting; `always`).
- Showtijden elk uur in `show_seen`.
- De live-route leest D1, schrijft niet.

### Frontend-state en opslag
- localStorage: `pp.cache.<park>`, `pp.parks`, `pp.park`, `pp.pos`, `pp.theme`, `pp.lang` (alleen bij een vaste taalkeuze), `pp.density`, `pp.sim`, `pp.issuesSeen.<park>` (+ `.sim.`), `pp.hist.<park>` (wachttijdverloop van vandaag, zie 6.5), `pp.queue` (rij waar je nu in staat) en `pp.queueLog` (afgeronde rijen van vandaag), zie 6.10; `pp.gameName`, `pp.gameAsk` (`never` = niet vragen), `pp.gameBest` (record per naam) en `pp.gamePending` (nog niet verstuurde scores), zie 6.11; `pp.tour` (`done` = rondleiding gezien of overgeslagen), zie 6.12; `pp.ref.<park>` (stippellijn-gegevens van vandaag), zie 6.5; `pp.inc.<park>` (storingen van vandaag, voor de storingspagina bij slecht bereik) en `pp.incSort` (sortering van die tabel), zie 6.13. Alles in try/catch via een `store` helper.
- Service worker (`public/sw.js`): app-schil offline; `/api/*` niet bewaard. Navigatie netwerk-eerst met 5 s time-out, rest stale-while-revalidate.

---

## 6. Wat de app nu doet (gewenst gedrag, per scherm)

### 6.1 Opstarten
- Standaard park: **Disney Adventure World** (`dlp-studios`). Alleen een handmatige parkkeuze wordt onthouden.
- Start in **Mijn programma** als er favorieten zijn, anders in het **Overzicht**. Niet onthouden.
- Thema volgt het systeem met een wisselknop. Tekstgrootte "Compact"/"Comfortabel" (knop "Aa", ~20% groter via CSS `zoom`) wordt onthouden.

### 6.2 Overzicht
- Kop met parknaam, open/dicht-status, skyline-art, drie tegels:
  - **Storingstegel (links):** drie grote getallen, **geen labels**: groen = open, rood = storing, grijs = onderhoud. Park dicht: open = 0, storing = "–". Tik opent de **storingspagina** (Storing / **Vandaag** (tijdlijn, sinds 0.20.0, zie 6.13) / Onderhoud / Tijdelijk dicht met duur, "al minstens …" als het al liep vóór de meting). **Knippert rood** bij iets nieuws sinds het laatste bezoek.
  - Midden en rechts: gemiddelde en kortste wachttijd, **zonder "min"**.
- **Schakelaar Alles | Mijn dag (sinds 0.14.0):** klein pilvormig keuzeknopje linksboven (`viewSwitch()`, CSS `.vswitch`), in beide schermen op exact dezelfde plek (`.phead` heeft dezelfde padding als `.hero-top`), rechts daarvan de icoontjes. Vervangt de grote segmentknop en de knop "‹ Overzicht". Op Remco's verzoek (14:12): "Maak de switch tussen programma en overzicht beter … Knoppen of andere manier om te switchen bovenaan. De toggles kleiner en compacter." Namen gekozen door Remco uit voorstellen. "ParkPilot v…" staat nu klein onder de schakelaar. Parkknoppen, tabbladen (`.nav .segments`) en chips zijn kleiner.
- **Sinds 0.14.1** (Remco, 14:30: "The switcher must be a tiny bit sexier. I miss the little icon and the name of the park … second row below … Same height but start with the icon of the park and keep the theme color"): schakelaar 34 px hoog met icoontjes (raster voor Alles, hartje voor Mijn dag), actieve kant met verloop en schaduw. **Tweede rij in beide schermen, 34 px:** in Alles de twee parkknoppen (`.park-pill`), in Mijn dag één parkchip (`.park-chip`: icoon + korte parknaam + "· bij <attractie>", achtergrond met verloop in de parkkleur). Parkicoon: `parkIcon()` in `art.ts` (kasteel voor Disneyland Park, ijskristal voor Adventure World; eigen lijnicoontjes, geen Disney-logo's). "ParkPilot v…" staat onder de parkrij. In Mijn dag is de parkchip alleen informatie (geen park wisselen; mogelijke vervolgstap).
- **Menu linksboven (sinds 0.21.2, Remco 23 nov 18:36):** "Het menu in EVailabilty heeft een mooie plaats en opbouw. Neem dat op in ParkPilot. Verplaats eventueel dingen van rechts naar links en omgekeerd maar niet op een andere regel." Overgenomen uit `evailability.html` (repo RemcoNLD/apps): ronde knop van 38 px met rand van 2 px helemaal links in de eerste rij, in Alles én Mijn dag; tik → kaart met afgeronde hoeken **direct onder de knop** (links uitgelijnd, schaduw), regels van 17 px met een dunne scheidingslijn: Instellingen / Help / Rondleiding. Geen titel, geen Annuleren: tik ernaast, Escape of scrollen sluit. Knop krijgt de accentkleur zolang het menu open is. Volgorde rij 1 nu: ☰ · schakelaar · (ruimte) · ↻ Aa thema (Alles) of ↻ (Mijn dag). Om in het Portugees op 390 px te passen: tussenruimte 6 px, knoppen rechts 38 px breed (44 hoog), schakelaar 10 px opvulling per kant (was 12). Code: `menuButton()`/`setMenu()` in `main.ts` (open-stand in `menuOpen`, zodat een automatische `render()` het menu niet sluit), CSS `.menu-wrap`/`.menu-btn`/`.menu`. Het keuzemenu onderin (`actionSheet()`) blijft voor bevestigingen en keuzes elders (vegen, inchecken, kijkplek).
- **Menuknop (0.18.0–0.21.1, historie; icoon ☰ sinds 0.19.0, daarvoor een tandwiel):** de knop rechtsboven (in Alles én Mijn dag) opent een keuzemenu onderin (`openMenu()`, `actionSheet`): **Instellingen** / **Help** / **Rondleiding** / Annuleren. Reden: een vijfde knop (?) paste niet naast de schakelaar (gemeten: schakelaar 166–200 px + 5 × 44 px > 358 px; het tandwiel viel van het scherm, vooral in het Portugees). Remco koos dit uit vier opties (17:00). Remco (21:11): "Dat is inmiddels een menu geworden. Dus het tandwiel bestaat niet meer." → icoon `menu` (drie streepjes) en alle teksten zeggen "menu (☰)". Instellingen kost daardoor één tik extra. Knop "Aa" blijft in de kop (Remco wilde die niet kwijt).
- Tabs Attracties / Shows / Volgend, sorteerchips (Wachttijd, Afstand, Naam), filter "Alleen open" (houdt rekening met gesloten park). Shows-tab heeft een **dagkeuze** (zie 7.3).
- Rij: ring met wachttijd (<20 groen, <45 oranje, anders rood), naam, soortregel, afstand/looptijd, bronleeftijd. Storing = rood uitroepteken zonder ring; onderhoud = grijze moersleutel zonder ring; park dicht = gedimd met maantje.
- **Regel onder de naam (sinds 0.22.1)** (Remco, 20:50: "Laatste update en laatste keer terugkoppeling van de bron moet duidelijker. Wachttijd is laatst x minuten geleden veranderd. Voor het laatst bevestigd door de bron x minuten geleden. Die tekst efficiënter maar wel duidelijk."): "▼ −5 · veranderd 21 min geleden · ● bevestigd 5 min geleden" (stip/kleur = versheid bron: groen ≤10, oranje ≤30, rood). Niet gezien veranderen: "al 3 u gelijk". Statusregel bovenaan: "Opgehaald zojuist · bron bevestigd 2 min geleden"; in Mijn dag "bron bevestigd …". Teksten `changed`, `unchangedFor`, `confirmed`, `srcLatest`, `freshUpdated`, `srcAgo`, `wasPrev`.
- **Regel onder de naam (sinds 0.22.3)** (Remco, 21:41: "De teksten kunnen niet kloppen. Laatste update is recenter dan de laatste controle?"; daarna 21:54, na een eerste versie met twee iconen: "No we do it different. Show @ and then humanized time since change. So @24 minutes ago. Remove when it was last confirmed. Don't change the version number."): "▼ −5 · @24 min geleden" (`metaLine()`, `nowrap` + ellipsis). Niet zelf zien veranderen: "@meer dan 3 u 10 min geleden" (`T.atMoreThan`). Vanaf 48 u in dagen (`durHuman()` in `format.ts`). **Bevestigd staat niet meer in de rij**; versheid van de bron staat in de statusregel bovenaan ("bron bevestigd …") en als feit in het detailvenster. **Oorzaak van de onmogelijke tijden:** `changedAt` = moment dat onze cron (elke 5 min) de wijziging zag, `updatedAt` = moment van de bron; bij "al gelijk" begon onze meting later dan de laatste bron-update. Nu `changedAtMs()` = min(`changedAt`, `updatedAt`), in de rij én het detailvenster. Help › Wachttijden en tekens bijgewerkt (nl/en/pt). De iconen-versie (trapje/vinkje) is vervangen, nooit door Remco goedgekeurd. Bekeken in Chrome-screenshot donker/nl.
- **Tik op wachttijd/showtijd** klapt de rij uit. Bij attracties met single rider staat bovenin het uitklappen "Single rider" met de wachttijd (alleen getal, kleur per niveau) of "geen wachttijd bekend"; alleen als de attractie open is en het park open. Geldt in Overzicht én Mijn programma (`singleRiderLine()`). Ook in het detailvenster bij de feiten. **Tik op de naam** opent het detailvenster.
- **Geen omschrijvingen in lijsten.**

### 6.3 Mijn programma
- Kleine kop: schakelaar Alles | Mijn dag, park en "bij <dichtstbijzijnde attractie binnen 400 m>", ↻ en instellingen. Compacte sorteerschakelaar en bronleeftijd rechts (rood als niet vers; offline-melding).
- Alleen favorieten. **Shows bovenaan** (Wachttijd/Naam); bij **Afstand** alles door elkaar.
- **Shows inklappen (sinds 0.7.0):** knopje "Shows" naast de sorteerschakelaar (alleen als je shows volgt) of tik op de kop "Shows ▾". Ingeklapt staat er één tikbare regel "Shows (N) ▸" bovenaan, ook bij Afstand. Onthouden in localStorage `pp.planShows`. Op een smal scherm mag de bronleeftijd naar een tweede regel.
- **Attractierij:** naam, afstand/looptijd eronder, rechts wachttijd **groot, alleen getal**, ▲ rood / ▼ groen met verschil.
- **Wachttijd attracties extra groot (sinds 0.11.4):** 54 px (was 44), klasse `.pwait-xl`; shows en woorden (dicht/storing) houden hun maat.
- **Single rider (sinds 0.11.0, positie 0.11.2, badge 0.11.4):** klein getal **rechtsboven** de grote wachttijd in een **witte badge** (15 px, vet, afgeronde hoek, lichte schaduw), getal in niveaukleur. Op wit worden vaste donkere niveaukleuren gebruikt (#0f7d57 / #94600a / #c9301f), ook in het donkere thema, anders is oranje/geel op wit onleesbaar. **Sinds 0.11.5:** rechts van het grote getal een vaste strook (42 px) met onder elkaar: single-rider-badge boven, verschil (▲/▼) onder, links uitgelijnd op dezelfde lijn. Het verschil staat dus niet meer links van de wachttijd (meer ruimte voor de naam). `planLayout.side` = ergens single rider of een verschil → strook bij alle rijen (ook show-tijden bij Afstand). Remco bevestigde met screenshot (12:02) dat de bron voor DLP echte single-rider-getallen levert (bijv. Flight Force 50/30, Frozen 120/50). **Geen label** (Remco: "Het is wel duidelijk. Dus alleen getallen."). Alleen als de bron een getal geeft, de attractie open is en het park open. Grote wachttijd blijft even groot. Klasse `.pnumcol`/`.psr`. 0.11.1 had het eronder (-7px); Remco wilde het rechtsboven en strakker. In 0.11.2 schoof de grote wachttijd daardoor naar links bij rijen met single rider; Remco: "alles moet verticaal altijd netjes uitlijnen". **Sinds 0.11.3:** `planLayout` (berekend in `planNodes()`): als er ergens single rider is, krijgt elk groot getal rechts een vrije strook van 22 px (`.pnumcol.gutter`) waarin het single-rider-getal absoluut staat; alle grote getallen krijgen dezelfde minimale breedte (aantal cijfers van het breedste getal, in `ch`), rechts uitgelijnd. Daardoor staan grote getallen én pijltjes recht onder elkaar. Show-tijden aan het eind (sortering Afstand) krijgen dezelfde strook, zodat de rechterrand gelijk blijft. Woorden (dicht, storing) houden hun eigen breedte, rechts uitgelijnd. Delta (▲/▼) staat sinds 0.11.2 op dezelfde basislijn als de grote wachttijd (`.prow .pright { align-items: baseline }`).
- **Afgelopen shows** (geen tijden meer vandaag) blijven staan: gedimd, "–" en "geen shows meer vandaag", onderaan de shows (bij Wachttijd). Shows die niet meer in de bron staan, worden niet getoond. Remco vroeg 21 nov 2026 of afgelopen shows weggaan; voorstel om ze in te klappen ligt bij hem.
- **Showrij:** eerstvolgende tijd groot links, naam en "over 14 min" plus vertrektijd, rechts "daarna". Uitklappen toont alle tijden (geweest grijs, eerstvolgende onderstreept, "NU"-streepje).
- **Afstand-sortering:** groot afstandsblok vooraan ("150 m" + "2 min lopen"); bij shows starttijd groot aan het eind.
- Ververst elke minuut (Overzicht: 2 min), alleen zichtbaar + online. ↻ forceert (en werkt ook de locatie één keer bij).

### 6.3b Vegen in Mijn programma (sinds 0.8.0)
- **Naar links vegen = afstrepen als gezien**, met bevestiging (keuzemenu onderin: "Afstrepen als gezien" / "Annuleren"). Afgestreept: naam doorgestreept, rij half doorzichtig, blijft op zijn plek staan. Nog eens naar links: "Afstrepen ongedaan maken".
  - Opslag: localStorage `pp.done.<park>` = `{date, ids}`; geldt alleen voor vandaag (Parijse datum) en **alleen op dit toestel** (niet gedeeld via de koppelcode). Bewuste eenvoud; delen kan later via de server.
- **Naar rechts vegen = navigeren**: keuzemenu "Lopen naar <naam>" met Apple Kaarten / Google Maps / Annuleren.
  - Apple: `https://maps.apple.com/?daddr=LAT,LNG&dirflg=w`. Apple Kaarten opent met de looproute; **direct starten kan Apple niet via een link**, je tikt zelf op "Ga".
  - Google: eerst `comgooglemaps://?daddr=…&directionsmode=walking` (de app); als de PWA na 1,5 s nog zichtbaar is (app niet geïnstalleerd), de website `https://www.google.com/maps/dir/?api=1&destination=…&travelmode=walking&dir_action=navigate`. Of de Google-app meteen de navigatie start, is niet gecontroleerd.
  - Zonder bekende locatie van de attractie/show: melding dat navigeren niet kan.
- Techniek: `withSwipe()` in `main.ts` met pointer events, `touch-action: pan-y` (verticaal scrollen blijft werken), drempel 80 px, max 140 px uitslag. Tijdens een veeg wordt `render()` uitgesteld (`swipeBusy`/`renderPending`), anders zou de automatische verversing de rij onder je vinger vervangen. Na een veeg wordt de tik op de rij 400 ms genegeerd. Keuzemenu: `actionSheet()` (herbruikbaar, CSS `.asheet*`).
- **Afgestreepte verbergen (sinds 0.10.0):** knopje "Gezien" naast "Shows" (alleen zichtbaar als er vandaag iets is afgestreept). Uit = afgestreepte rijen weg; onderaan één tikbare regel "Afgestreept (N) ▸" die ze weer toont. Onthouden in `pp.planDone`. Werkt bij alle sorteringen en samen met shows inklappen.
- Niet gebouwd (mogelijke vervolgstappen): afstrepen delen tussen toestellen; dezelfde acties als knoppen in het detailvenster (voor wie niet veegt).

### 6.3a Locatie (sinds 0.6.0)
- **Eenmalig per keer dat de app opent** (`posAskedThisSession` in `main.ts`), daarna gaat de gps uit. Op Remco's verzoek (21 nov 2026). Daarvoor vroeg de app bij elke verversing (elke 1 à 2 min) opnieuw een gps-positie op.
- Opnieuw bepalen alleen bij: ↻ (forceRefresh), "Gebruik mijn locatie", of de app helemaal afsluiten en opnieuw openen. Een positie in localStorage (`pp.pos`) blijft 10 minuten bruikbaar.
- Gevolg: afstanden, looptijden, "bij <attractie>" en vertrektijden blijven gebaseerd op de plek waar je de app opende tot je ↻ tikt. Bewuste afweging; zo uitgelegd aan Remco en in Instellingen > Locatie.
- Let op iOS: een PWA die naar de achtergrond gaat en terugkomt, telt niet als "opnieuw openen". Pas na volledig afsluiten wordt de locatie opnieuw gevraagd.

### 6.4 Detailvenster
**Sinds 0.22.1:** de uitklapper "Over deze cijfers" is weer weg. Remco (20:50) wilde de teksten korter en duidelijker; daarna bleven er twee korte regels over, die staan nu gewoon bij de feiten onder het grote getal: **Veranderd** "21 min geleden, was 10" (of "al 3 u gelijk" als ParkPilot geen verandering zag) en **Bevestigd** "5 min geleden" (bron-`updatedAt`). De caveat en "Omschrijving … door ParkPilot samengesteld" staan in Help. **Show vanuit een andere dag** (Shows › Morgen › tik): `openDetail(entity, {date, slots})` toont onder het daglabel de tijden van die dag, niets afgestreept, verwachte tijden met streepjesrand (`.time.guess`); geen "volgende voorstelling"/vertrektijd (die gaan over vandaag). Bug gemeld door Remco (20:45: tijden van morgen werden afgestreept). Screenshot-scenario `PP_RICH=1 … days`.

**Volgorde sinds 0.22.0** (Remco, 23 nov 20:30: "De volgorde in het detailscherm moet anders want de tijden informatie onder de grafiek lijkt nu een soort technisch verhaal. Dan liever dat inklappen of zo."): kop · illustratie · grote wachttijd/status · **praktische feiten** (single rider, vertrektijd show, kijkplek, afstand) · grafiek "Verloop vandaag" (alleen met de storingsregel en de stippellijn-legenda) · showtijden · Jij vandaag · omschrijving (gebied, lengte, tip) · **uitklapper "Over deze cijfers"** (ingeklapt: Wachttijd gewijzigd, Daarvoor, Bron bijgewerkt, de caveat, en uit de grafiek de regels "Grijs = …" en "Vandaag laagst … hoogst …") · Volgen-knop. Techniek: `addTech()`/`techFacts` in `openDetail()`; grafiekregels met klasse `.chart-tech` worden na elke `paint()` naar de uitklapper verplaatst (in de uitgeklapte rij in de lijsten blijven ze staan). CSS `.tech-more`. Uitklapper verborgen als hij leeg is. Screenshot: `PP_RICH=1 bash tools/screenshot.sh dark main` → `detail-cars-*.png` (+ `-tech`).

Oorspronkelijk: illustratie per soort (eigen SVG's), grote wachttijd/status, grafiek "Verloop vandaag" (schaal **rechts**, 0/20/45/max), feiten, omschrijving (min. lengte alleen waar bevestigd, tip, gebied, openingsjaar), showtijden, favoriet-knop.

- **Volgen-knop (0.17.3):** Remco: "De hele knop moet reageren om hartje te zetten of weg te halen" (alleen het hartje leek te reageren). Nu: klasse `.fav-btn`, `display: block`, volle breedte, min. 52 px hoog, `touch-action: manipulation`, `user-select: none` (iOS kan een tik op selecteerbare tekst als selectiepoging opvatten), druk-feedback, `aria-pressed`. Het label wisselt **meteen** (vroeger pas na het antwoord van de server, wat bij slecht bereik voelde als "doet niks"); mislukt opslaan, dan springt het terug. **De oorzaak op de iPhone is niet met zekerheid vastgesteld** (geen iOS beschikbaar); Remco moet bevestigen. (Opnieuw gebouwd op 21 nov 17:10 omdat de eerste versie niet gepusht was.)

### 6.5 Grafiek
**Opbouw sinds 0.18.1** (Remco, 18:05: "Redesign van de historische grafiek. Start en einde moeten de openingstijden zijn. De historische lijn door de hele grafiek. De actuele tijden grafiek van links invullen zoals nu. Hulplijnen weghalen. Vertical schaling obv historie en evt hoger als moet obv actueel."):
- **Horizontaal: opening tot sluiting van vandaag** (`todayHours()`: vroegste `opens` tot laatste `closes` van de OPERATING-regels in `state.schedule`). As: openingstijd links, sluitingstijd rechts, "nu" eronder op de plek waar vandaag eindigt (alleen als het park open is en niet binnen 14% van een rand). Openingstijden onbekend: oude gedrag (eerste punt tot nu, rechts "nu").
- **Stippellijn door de hele dag** (opening tot sluiting); **vandaag van links tot nu** (na sluiting tot sluiting). De laatste stand van vóór de opening telt vanaf de opening.
- **Uurlijntjes (sinds 0.23.3)** (Remco, 25 nov 11:56: "Kun je in de grafieken een heel dun verticale indicator toevoegen van 9,12,15, 18 en 21u?"): heel dunne verticale lijn (`--muted`, 30%, 0,75 px, `.hour-mark`) op 9, 12, 15, 18 en 21 uur parktijd, achter alles, over de hele hoogte, zonder label. Alleen strikt binnen het bereik (dus niet op de opening- of sluitingstijd zelf; bij 09:30–21:00 zie je 12, 15 en 18). `hourMarks()` + `HOUR_MARKS` in `main.ts`. Geldt in uitklappen én detailvenster.
- **Geen hulplijnen** meer (de gestippelde lijnen op 20/45 zijn weg); de getallen rechts blijven (0/20/45/max).
- **Verticaal:** max = hoogste waarde van stippellijn én vandaag, afgerond naar boven op 10, minimaal 10 (was: minimaal 60).
- Voor de opening: alleen de stippellijn ("nog geen wachttijd gezien"). Zonder stippellijn en zonder punten: "wordt opgebouwd".
- Screenshot-tool: `PP_HOURS=none|closed` (standaard open: nu−5u tot nu+4u). Bekeken: open (licht/nl, donker/pt, detailvenster), dicht, onbekende tijden. Niet op een iPhone, niet met echte data.

Trapjes in niveaukleur, grijs bij dicht/onderhoud, **storingen als lichtrode zone + gestippelde rode lijn onderin**, "Storing: N keer, samen X". Resolutie ~5 min. Minder dan twee punten: "wordt opgebouwd".
- **Bekende vertraging** (gezien door Remco 21 nov 2026, screenshot Cars ROAD TRIP: 30 ▼20, grafiek eindigt op 50): het getal en het pijltje komen uit de live-route (bron vs. laatst opgeslagen staat, direct); de grafiek uit `wait_log`, dat alleen de cron elke 5 min schrijft, plus 60 s cache in de app (`loadHistory`) en 30 s HTTP-cache. De grafiek kon dus tot ~6 min achterlopen. **Opgelost in 0.10.1:** `withLiveTail()` in `main.ts` voegt de actuele live-stand als laatste punt toe als die afwijkt van het laatste opgeslagen punt (tijdstip = `changedAt` van de live-route, anders nu). Alleen in de app, geen extra schrijfacties. Geldt voor uitklappen en detailvenster, niet in de simulatie.
- **Cache bij slecht bereik (sinds 0.12.2):** Remco zag in het park "Verloop is nu niet beschikbaar" bij slechte verbinding (screenshot 13:45) en vroeg: "Cache de historie als die een keer is opgehaald. Toon met grijze achtergrond zolang die niet actueel is. Later wel updaten als je toevallig weer bereik hebt." Opgehaald verloop gaat naar localStorage `pp.hist.<park>` = `{date, items: {id: {at, data}}}` (alleen vandaag, Parijse datum). `histEntry()` vult het geheugen uit die opslag; `loadHistory()` haalt op (hooguit 1× per minuut, één tegelijk per attractie via `histLoads`) en markeert bij een fout `ok: false` zonder de oude gegevens weg te gooien. `historyNode()` tekent: actueel = gewone grafiek; niet actueel (laatste poging mislukt, of ouder dan 10 min) = `.chart-stale` (grijze achtergrond, grafiek deels ontkleurd) met "Niet actueel · gegevens van HH:MM" of "Bijwerken…". Herstel: bij elke geslaagde `refreshLive()` (elke 1–2 min, bij terugkeren naar de app en bij het `online`-event) worden open grafieken en alle mislukte verlopen opnieuw opgehaald. Detailvenster gebruikt dezelfde cache en werkt bij als het ophalen klaar is. Getest in Chrome-screenshots (online → zonder bereik herladen → grijs → `online` → weer in kleur).

- **Niet verspringen (sinds 0.22.2):** Remco (21:26, video-stills): na terugkomen uit de achtergrond of bij eerste keer openen toonde de grafiek eerst de bewaarde (grijze) stand en sprong dan naar de nieuwe. Oorzaak: de grijze stand had een extra regel "Bijwerken… (gegevens van …)" boven de grafiek en een kader met opvulling; de actuele stand niet, dus de grafiek schoof ~25 px omhoog en werd breder. Nu maakt `historyNode(entity, titleCls)` zelf de kop "Verloop vandaag" met het tijdstip **rechts in die kop** (`.chart-head`, `.stale-note` met ellipsis), en zit de grafiek altijd in `.chart-wrap` (zelfde opvulling, alleen de achtergrond verschilt). Detailvenster en uitklappen gebruiken dit allebei. Wat nog wel kan veranderen: de lijn zelf (nieuwe gegevens, schaal) en de stippellijn-legenda onder de grafiek als die later binnenkomt. Gecontroleerd met screenshots (donker/nl, licht/pt): grijs en actueel staan pixel-gelijk. Niet op een iPhone.
- **Stippellijn "vorige weken" (sinds 0.18.0):** Remco (17:05): "voeg nog even een stippellijntje toe dat in de wachttijden laat zien wat gemiddeld de vorige zelfde werkdag de wachttijden waren. Of eventueel als dat te veel opslag kost alleen die van vorige week." Gebouwd: gemiddelde van dezelfde weekdag in de **vier** voorgaande weken (alleen weken met gegevens tellen mee; per 5 min gemiddeld over de weken waarin de attractie open was; dicht/storing telt niet). Donkere gestippelde trede-lijn (`.ref-line`, `--text` 55%), alleen binnen het bereik van de grafiek (begin tot nu), schaal groeit mee. Onder de grafiek "┄ vorige zaterdag" of "┄ gemiddeld 3 vorige zaterdagen" (`T.refWeeks`, weekdag via `Intl` in de gekozen taal). Ophalen: één keer per dag per attractie (`loadRef()` naast `loadHistory()`), bewaard in `pp.ref.<park>` (alleen vandaag). Niet in de simulatie.
  - **Opslag (afweging, gemeld aan Remco):** `wait_log` schrijft alleen bij een wijziging (schatting ~6000 rijen/dag voor beide parken, ~1 MB/dag). Bewaartermijn van 7 naar **29 dagen** = ~25–30 MB, ruim binnen de gratis 5 GB van D1. Geen extra schrijfacties (verwijderen gebeurt hoe dan ook). Lezen: 8 kleine query's per opvraag via de bestaande index, hooguit eens per dag per attractie per toestel (plus 1 uur HTTP-cache). Dus geen reden om alleen vorige week te doen.
  - **Opbouw:** met 7 dagen bewaren was vorige week al deels weg (alles ouder dan precies 7 × 24 uur). Na de deploy van 21 nov ~17:15: vanaf zondag 22 nov een volledige lijn van 1 week; na vier weken het gemiddelde van vier. Vandaag (zaterdag) alleen het deel na ~17:15 van vorige zaterdag.
  - Niet gebouwd (mogelijke vervolgstap): de lijn voorbij "nu" doortrekken als verwachting voor de rest van de dag (grafiek loopt nu alleen tot nu); feestdagen/schoolvakanties apart behandelen.
  - Getest: worker-test (gemiddelde, alleen open, te oude week telt niet, tijden op vandaag; bewaartermijn 29 dagen); Chrome-screenshots met nepdata (licht/nl, donker/pt, licht/en). Niet met echte data of op een iPhone gezien.

### 6.5b Stille bron: grijs (sinds 0.19.0)
- Remco (21:11): "De grafieken tonen soms lange tijd dat er geen update was. Vandaag soms wel 4-5 uur lang. Maak de getoonde tijd op het 'alles' en 'mijn dag' dan grijs. En in de grafiek ook grijze lijn. Mocht het toch nog komen dan kun je altijd andere kleur tonen. Neem dat ook op in onboarding carousel."
- **Oorzaak onderzocht** (live-API van de Worker, 21:11): de bron (ThemeParks.wiki) werkt sommige attracties urenlang niet bij. Voorbeeld: attractie `8e229723…` met wachttijd 5, `updatedAt` van de bron 15:29 UTC (16:29 Parijs), bijna 5 uur oud, terwijl andere attracties elke paar minuten een `updatedAt` hadden. `updatedAt` verandert bij de bron ook zonder nieuwe wachttijd (gezien: gewijzigd 18:35, bijgewerkt 20:02), dus het is echte versheid. Onze cron werkte gewoon.
- **Regel:** open + wachttijd + bron-`updatedAt` ouder dan **30 min** (`SOURCE_STALE_MS` en `isSourceStale()` in `packages/shared`). Drempel door Claude gekozen (bron is normaal 2–5 min oud); bijstellen kan op één plek.
- **Server:** de cron zet bij de overgang één regel in `wait_log` met status `stale` (zelfde wachttijd), begin = laatste update van de bron (niet vóór de laatste regel), en bij herstel één regel `open`. Niets extra per cron-ronde zolang het zo blijft (2 schrijfacties per overgang). `wait_state.changed_at`/`prev_wait` blijven ongemoeid, dus "gewijzigd" en ▲/▼ kloppen nog. Stippellijn telt `stale` niet mee (alleen `open`).
- **App:** `srcStale()` (niet in simulatie, alleen bij open park): ring en getal grijs (`.nosrc`), geen ▲/▼, single rider ook grijs; detailvenster "bron stil sinds HH:MM"; grijze getallen tellen niet mee in gemiddelde en kortste wachttijd. Grafiek: `stale`-regels op de hoogte van de waarde in grijs, met regel "Grijs = de bron gaf geen update…"; `withLiveTail()` voegt meteen een grijs stuk toe als de live-stand al stil is (vóór de volgende cron). Komt er een update, dan kleur terug.
- Let op: verschil met het grijs van 0.12.2 (grijze **achtergrond** met tijdstip = jij had geen bereik). Uitgelegd in Help › Uitklappen en details.
- **Uitleg aangescherpt (0.23.2):** Remco (24 nov 20:24) vroeg waarom de grafiek grijs werd en niet de laatste stand toonde; de lijn stond al op de laatste stand, maar help en rondleiding zeiden dat niet. Help › Uitklappen en details: "Grijze lijn op hoogte = … blijft op de laatst bekende wachttijd staan. Grijze lijn onderin op 0 = dicht of onderhoud." Rondleiding (stap `stale`): "In de grafiek blijft de lijn op de laatst bekende wachttijd staan, maar dan grijs." Remco wil het gedrag zelf zo laten.
- Verloop van vóór 0.19.0 heeft geen `stale`-regels: de lange vlakke stukken van 21 nov blijven gekleurd.
- Getest: worker-test; screenshots met rijke nepdata (Cars ROAD TRIP stil) in Alles, Mijn dag en de grafiek, licht/donker, nl/pt. Niet met echte data of op een iPhone.

### 6.6 Instellingen
**Opbouw sinds 0.12.1 (compact, op verzoek van Remco: "Maak het instellingscherm compacter. Omschrijvingen mogen achter een expand of (I)"):** groepen in iOS-stijl (`row()`/`group()` in `openSettings()`, CSS `.set-*`), één regel per instelling met label links en keuze rechts; uitleg achter een ronde **(i)**-knop (`.info-btn`, klapt `p.set-info` open). Groepen: Weergave (Thema Auto/Licht/Donker, Tekst Normaal/Groot) · Shows en lopen (Op tijd bij show, Looptempo Rustig/Normaal/Vlot, Locatie "eenmalig per start") · Server en testen (Geschiedenis Uit/Overdag/Altijd, Simulatie Uit/Aan, "Ik sta bij" alleen zichtbaar als simulatie aan staat) · Meerdere toestellen (inklapbaar "Koppelcode": invoer + knop op één regel) · Over (Omschrijvingen "Kopieer (N)", "Versie X" + "Zoek update", inklapbaar "Wat is er nieuw"). Bekeken via Chrome-screenshot (licht en donker), niet op een iPhone.

Oorspronkelijke inhoud (labels inmiddels korter): Thema, tekstgrootte, sortering, aankomstmarge, looptempo, koppelcode, **Geschiedenis bijhouden** (Uit / Alleen overdag / Altijd), **Simulatie**, "Kopieer lijst zonder omschrijving", en onderaan de knop **"Versie 0.6.0 · zoek update"** (sinds 0.6.0): vraagt `/api/health` zonder cache op, laat de service worker op updates controleren, en herlaadt de app als de server een andere versie meldt; anders "Je hebt de nieuwste versie". Offline: duidelijke melding. Functie `checkForUpdate()` in `main.ts`. Daaronder een inklapbaar **"Wat is er nieuw"** (sinds 0.7.0) uit `changelog.ts`; versies vóór 0.6.0 zijn samengevat uit dit document (0.5.0 en "Eerder"), zonder datum omdat die niet bekend is.

### 6.8 Kijkplek van een show vastleggen (sinds 0.12.0)
- Voor shows **zonder locatie in de bron** (dan geen afstand, vertrektijd of navigatie). Remco legt ter plekke de beste kijkplek vast; die geldt **voor alle gebruikers** (server, tabel `user_locations`).
- **Lang drukken** (0,6 s stil, `withLongPress()` in `main.ts`) op de showrij in Overzicht (lijst en showkaart) en Mijn programma. Bewegen >10 px annuleert, dus scrollen en vegen blijven werken. Alleen bij shows waar `canSetSpot()` geldt (show, geen bronlocatie). Rij licht op tijdens het vasthouden (`.lp-hold`).
- Flow: menu "Je plek bepalen…" (Annuleren) → verse gps-meting (`getPrecisePosition()`, `maximumAge: 0`, met nauwkeurigheid) → **altijd bevestigen** met de nauwkeurigheid (±N m); boven 40 m de tip om even te wachten. **Bestaat er al een plek** (Remco, 12:58: "Vraag wel even bevestiging als er al een locatie is"): de bevestiging toont de nauwkeurigheid van de oude én de nieuwe plek, hoe lang geleden de oude is vastgelegd en de afstand ertussen; keuzes Vervangen / Kijkplek verwijderen / Annuleren. De server dwingt dit af (`replace: true` nodig); legt iemand anders intussen een plek vast, dan toont de app die en vraagt opnieuw.
- Detailvenster: feit "Kijkplek" (niet bekend + uitleg dat je de show kunt indrukken, of: door een bezoeker vastgelegd, ±N m, wanneer).
- Bronlocaties worden nooit overschreven.
- **Controle sinds 0.23.0** (Remco, 23 nov 22:05 plan gevraagd, 22:12 keuzes: "Na akkoord. Iedereen mag toevoegen. Vervangen alleen na akkoord. Ingang attracties mag later. Leaflet pas voor fase 4."): regels in `worker/src/locations.ts`:
  - **In het park:** binnen de convexe omhulling van alle bronlocaties van dat park (attracties + shows, binnen 1,5 km van het centrum) plus 150 m rand (`outsideParkM()`); in de rand: vlag `edge`. Te weinig bronpunten: 1,5 km van het centrum. Getest met de echte bronlocaties van Adventure World (de twee bestaande kijkplekken vallen erbinnen, kasteel en Disney Village erbuiten). Vervangt de 3 km-cirkel (Disney Village, hotels en station vielen daarbinnen).
  - **Nauwkeurigheid:** verplicht, ≤ 50 m (`LOC_MAX_ACCURACY_M`); boven 25 m vlag `weak`. De app meet nu tot 10 s met `watchPosition` en neemt de beste meting (stopt bij ≤ 12 m), met lopende "nu ±N m" in het menu; boven 50 m meteen "Te onnauwkeurig" met Opnieuw meten.
  - **Nog geen plek:** meteen in gebruik, onbevestigd (detailvenster "…, nog niet gecontroleerd"), inzending naar de beheerder.
  - **Wel een plek:** vervangen en verwijderen pas na akkoord; de oude blijft tot dan (app: "Voorstel verstuurd"). Vlag `far` boven 150 m. **Uitzondering:** je eigen, nog onbevestigde plek pas je zelf meteen aan of haal je weg. Een nieuwer voorstel van dezelfde persoon voor dezelfde show maakt het oude `superseded`.
  - Bestaande plekken van vóór 0.23.0 zijn onbevestigd en staan klaar in de beheer-app (migratie 0008).
  - Niet gebouwd (uit het plan): parkgebied per show (info.ts kent bij de meeste shows geen gebied; zou alleen markeren), vertrouwde personen, pin slepen op een kaart (Leaflet, fase 4), ingang van attracties.
- Niet in de simulatiestand (verzonnen locatie). De gemeten plek wordt ook je eigen positie.
- Andere gebruikers zien een nieuwe plek pas als hun app de entiteiten opnieuw laadt (bij openen/parkwissel; cache max. 2 min).

### 6.7 Simulatiestand
Doet alsof je in het park staat ("Ik sta bij …"): park open, eigen locatie, verzonnen wachttijden die elke 5 min verschuiven, enkele storingen/onderhoud, showtijden per 45 min, verzonnen dagverloop. Oranje balk "SIMULATIE" met Stop. Echte cache blijft; programma voor morgen blijft echt.

### 6.9 Taal (sinds 0.13.0)
- Op verzoek van Remco (13:51): "Voeg Engelse taal toe. Volg de taalinstelling op de telefoon. Als eigen taal niet beschikbaar is dan terugvallen op Engels. Elke keer laden checken en aanpassen als een taal dan wel beschikbaar is. Met een switcher in de instellingen."
- Talen: Nederlands, Engels en (sinds 0.16.0) **Portugees** (Europees, `pt-PT`; ook gekozen bij een Braziliaanse telefoon, `pt-BR`, want de detectie kijkt alleen naar het deel vóór het streepje). **Auto** (standaard): bij elke start kijkt de app naar `navigator.languages` (volgorde van de telefoon) en kiest de eerste taal die er is; anders Engels. De gevonden taal wordt **niet** bewaard, dus komt er later een taal bij, dan wordt die vanzelf gekozen. Verandert de telefoontaal terwijl de app openstaat (`languagechange`), dan volgt de app meteen.
- Instellingen > Weergave > **Taal**: Auto / NL / EN / PT. Een vaste keuze staat in `pp.lang`; Auto verwijdert die sleutel. Bij wisselen opent het instellingenscherm opnieuw in de nieuwe taal. De (i) toont welke taal Auto nu kiest.
- Techniek: `apps/web/src/i18n.ts`. Woordenboek `nl` is de bron; `en` heeft type `Dict` (= `typeof nl`), dus TypeScript weigert een ontbrekende of extra sleutel. Gebruik: `T.sleutel` of `T.functie(waarde)` (in `main.ts` geïmporteerd als `T`, omdat `t` daar al lokaal gebruikt wordt). `export let t` is een live binding: na `applyLang()` zien alle modules de nieuwe taal; `render()` bouwt alles opnieuw op. **Een taal toevoegen** (zo gedaan voor Portugees): woordenboek erbij in `DICTS` en `LANG_NAMES` (type `Dict`, dus TypeScript dwingt alle sleutels af); in `info.ts` elk tuple een element langer (`Text3` = `[nl, en, pt]`, plus `LANG_INDEX` en de lengtematen in `HEIGHT`; TypeScript dwingt ook hier alles af); in `changelog.ts` een veld per taal (`pt`) bij elke versie (`changesFor` pakt `c[lang]`, anders Engels). De taalschakelaar in Instellingen groeit vanzelf mee (knop per taal, hoofdletters van de code).
- Ook vertaald: tijden (`clock`, 24-uurs `en-GB`), datums, decimaalteken (`dec1`: 1,2 km / 1.2 km), duur (`dur`: "2 u 5 min" / "2 h 5 min"), soorten attracties (`kindName()`; de Nederlandse soortnaam blijft intern de sleutel voor iconen en illustraties), omschrijvingen en tips in `info.ts` (`[nl, en]` per regel; lengtematen via `heightText()`), changelog.
- **Niet vertaald:** namen van attracties/shows/gebieden (komen zo uit de bron), `manifest.webmanifest` (beschrijving blijft Nederlands; kan per toestel niet verschillen), foutmeldingen die al op het scherm staan blijven in de oude taal tot de volgende verversing.
- Engelse en Portugese teksten zijn door Claude vertaald, niet door een moedertaalspreker nagekeken. Engels: Britse spelling (favourite, colour). Portugees: Europees ("Definições", "telemóvel", "ecrã", "espetáculos"), aanspreekvorm u-achtig (3e persoon, "Toque em…"). Bewust korter gehouden omdat het niet paste: "Antecedência" (op tijd bij show) en "mínima" (kortste wachttijd-tegel). "Dark ride" en "Single rider" onvertaald, zoals in het park.
- Getest in Chrome-screenshots met telefoontaal nl-NL, en-US en de-DE (→ Engels), en de schakelaar (EN kiezen, herladen onthoudt, terug naar Auto). Portugees (0.16.0): `PP_LANG=pt-PT`, instellingen, Alles, Mijn dag, inchecken en detailvenster, licht en donker. Niet op een iPhone.

---

### 6.10 Inchecken in de rij (sinds 0.15.0)
- Op verzoek van Remco (14:50): "Maak een tap en hold voor attracties waarmee je incheckt als je de rij in gaat. Registreer de wachtrij. Laat gebruiker kiezen welke rij. Laat dan de tijd zichtbaar lopen zodat je kunt zien of je al bijna klaar bent. Aan het eind dan vergelijken met verwachte tijd. Dus 'aan de beurt' en 'eruit' zijn de andere statussen."
- **Lang drukken** (zelfde `withLongPress()` als kijkplekken, 0,6 s) op een attractierij in Alles én Mijn dag → keuzemenu "In welke rij sta je?": **Gewone rij · N** en, als de attractie een single-rider-rij heeft, **Single rider · N**. De verwachte tijd = de wachttijd van die rij op het moment van inchecken (leeg als dicht/onbekend: "verwachting onbekend").
- **Eén rij tegelijk.** Lang drukken op een andere attractie terwijl je in een rij staat: "Stoppen en hier inchecken" (de oude stopt zonder resultaat). Lang drukken op dezelfde attractie opent de opties.
- **Balk onderin** (`queueBar()`, CSS `.qbar`, vast onderin, in beide schermen): naam, rij, lopende tijd (m:ss, elke seconde bijgewerkt via `paintQueue()` zonder hele render), "verwacht N · nog ±M" of in rood "+M", voortgangsbalk (groen, rood boven de verwachting, verborgen zonder verwachting). Eén knop: **Aan de beurt**, daarna **Eruit**. Tik op de balk: Aan de beurt / Eruit / Inchecken ongedaan maken (na aan de beurt: Eruit / Toch nog in de rij / ongedaan maken). De rij in de lijst krijgt een accentstreep links (`.inq`). De voettekst krijgt extra ruimte (`.foot.qspace`) zodat de balk niets bedekt.
- **Statussen:** in de rij → aan de beurt → eruit. Bij Eruit een melding: "Je wachtte X. Verwacht was Y: Z sneller/langer. Rit tot eruit: R." **Sinds 0.17.2** staat in die melding de knop **Afstrepen als gezien** (zelfde afstrepen als vegen in Mijn dag, 6.3b), alleen als de attractie vandaag nog niet is afgestreept en je naar hetzelfde park kijkt; anders alleen Oké. Gewacht = inchecken tot aan de beurt, in hele minuten; is aan de beurt overgeslagen, dan tot eruit (met die opmerking).
- **Registratie:** alleen op dit toestel. Actief in `pp.queue` (blijft na afsluiten staan; de tijd loopt door omdat de starttijd bewaard is; na 12 uur vervalt hij). Afgerond in `pp.queueLog` = `{date, items}`, alleen vandaag (Parijse datum). Het detailvenster toont "Jij vandaag" per rit: tijd · rij: gewacht · verwacht N.
- Code: blok "Inchecken in de rij" in `main.ts` (`loadQueue`, `showQueueMenu`, `chooseLine`, `checkIn`, `queueOptions`, `markTurn`, `markOut`, `queueResult`, `queueBar`, `paintQueue`); teksten `q…` in `i18n.ts`; `store.remove` toegevoegd.
- Werkt ook in de simulatie (met verzonnen wachttijden).
- Niet gebouwd (mogelijke vervolgstappen): delen via de koppelcode/server; echte wachttijden van gebruikers gebruiken om de bron te ijken; knop in het detailvenster voor wie niet lang drukt; geschiedenis van eerdere dagen.
- Getest in Chrome-screenshots (`bash tools/screenshot.sh [light|dark] queue`, ook met `PP_LANG=en-US`): kiezen, lopen, over de verwachting, aan de beurt, resultaat, detailvenster. Niet op een iPhone: of lang drukken op een attractierij botst met scrollen, vegen of het iOS-tekstmenu is niet gecontroleerd; of iOS de timer na terugkeren uit de achtergrond meteen goed toont (zou moeten: rekent vanaf de bewaarde starttijd).

### 6.11 Spelletje tijdens het wachten (sinds 0.17.0)
- Op verzoek van Remco (16:14): "voeg een leuke minigame toe die niet te duur is en vraag bij het inchecken of gebruiker dat wil tijdens wachten. Laat naam opgeven en hou hiscores bij."
- **Ballonvlucht** (en Balloon Flight, pt Voo de Balão), eigen ontwerp in de stijl van Flappy Bird: tik = ballon stijgt, zwaartekracht trekt omlaag, vlieg tussen kasteeltorens door; elke toren = 1 punt. Wordt langzaam sneller en de opening kleiner. Plafond is veilig, grond en torens niet. Kleuren uit het thema (licht/donker × park).
- **Vraag bij inchecken:** na het kiezen van de rij een keuzemenu "Spelletje tijdens het wachten?" met Spelen / **Niet meer vragen** (sinds 0.17.1) / Nee, dank je. "Niet meer vragen" zet `pp.gameAsk` = `never` (alleen dit toestel). Weer aanzetten: Instellingen > Shows en lopen > **Spelletje: Vragen / Niet** (met (i)-uitleg; geen eigen groep om het scherm compact te houden). Spelen kan altijd: tik op de rijbalk → "Spelletje spelen".
- **Scherm:** volledig scherm boven de app. Bovenin: ✕, naam van de attractie, lopende wachttijd (elke seconde) en de knop **Aan de beurt** (sluit het spel en zet de rij op aan de beurt). Daaronder het speelveld met kaartjes voor menu / pauze / einde.
- **Naam:** gevraagd vóór het eerste potje (invoerveld, max 16 tekens), onthouden in `pp.gameName`, te wijzigen via "wijzig". Start is uitgeschakeld zolang er geen naam is.
- **Hiscores:** gedeeld voor iedereen (server, tabel `game_scores`), top 10, eigen naam gemarkeerd. Persoonlijk record per naam op het toestel (`pp.gameBest`). **Zuinig:** de app stuurt alleen een score in als die beter is dan het eigen record op dit toestel → hooguit een paar D1-schrijfacties per dag. Lijst ophalen alleen bij openen van het spel. Zonder bereik: score in `pp.gamePending`, opnieuw geprobeerd bij het volgende openen van het spel; melding "wordt later opgeslagen".
- **Batterij:** de animatie (requestAnimationFrame, tijdstap-gebaseerd zodat 60 en 120 Hz even snel zijn) draait alleen tijdens een potje; app naar de achtergrond = pauze. Canvas op max. 2× pixeldichtheid.
- Code: `apps/web/src/game.ts` (`openGame(hooks)`); koppeling in `main.ts` (`checkIn` → vraag, `playGame()`, optie in `queueOptions`); teksten `game…` in `i18n.ts`; CSS-blok "Spelletje" onderaan `style.css`; `fetchGameScores`/`postGameScore` in `api.ts`.
- **Misbruik voorkomen (advies aan Remco, 21 nov 2026 16:30, niet gebouwd):** een nepscore insturen kan nu met één zelfgemaakt verzoek. Opties, oplopend in moeite: (1) plausibiliteitscontrole op de server (score past bij de speelduur: max. ~1 toren per 1,2 s, app stuurt duur mee) + strengere limiet: klein, ~1 uur, houdt alleen luie valsspelers tegen; (2) potje-sessie: server geeft bij start een id + starttijd, controleert bij insturen de echte verstreken tijd: middel, ~2–3 uur, 1 extra schrijfactie per potje; (3) server speelt het potje na uit seed + tik-tijdstippen (deterministische physics gedeeld tussen app en Worker): groot, 1–2 dagen, eigenlijk alleen zinvol bij publiek gebruik; (4) beheer: knop om een score te verwijderen met een geheim: klein. Waterdicht is het nooit (de app draait op de telefoon van de speler). Advies: niets of (1)+(4) zolang het alleen bekenden zijn. Ook: namen zijn vrij in te vullen (iemand kan "Remco" kiezen); scheldwoorden worden niet gefilterd.
- Bekende zwaktes: iedereen kan een nepscore insturen met een eigen verzoek (geen controle op de server; prima voor persoonlijk gebruik). Eén persoon kan met verschillende namen meerdere plekken innemen. Moeilijkheid (zwaartekracht, snelheid, opening) is door Claude gekozen en niet door een mens gespeeld; misschien te makkelijk of te moeilijk. Bijstellen: constanten in `game.ts` (`H * 2.2`, `-H * 0.62`, `speed()`, `gapSize()`).
- Getest in Chrome-screenshots (licht/nl, donker/nl, licht/pt): vraag, naam, menu, potje, einde met hiscores. Niet op een iPhone: of tikken snel genoeg reageert, of het toetsenbord bij het naamveld het kaartje goed laat zien, en of de veilige zones (notch, thuisbalk) kloppen.

### 6.12 Rondleiding en help (sinds 0.18.0)
- Op verzoek van Remco (16:43): "Maak een onboarding voor nieuwe gebruikers. Belangrijkste functies en hoe te bedienen. Vooral stukje over code moet je uitleggen en vragen wat ze willen. En doe er meteen een help bij. Dus ergens een menu optie in de header toevoegen."
- **Wanneer:** bij de eerste start, als er nog geen `pp.tour` is **en** geen profiel (`pp.creds`). Wie al een profiel heeft (bestaande gebruikers, ook Remco) is geen nieuwe gebruiker: `pp.tour` wordt stil op `done` gezet. Bepaald in `boot()` vóór `ensureProfile()` (`tourWanted()`). Let op iPhone: de beginscherm-app heeft eigen opslag, dus wie eerst in Safari kijkt en dan installeert, krijgt de rondleiding in de app opnieuw (goed: daar is de koppelcode-vraag juist nuttig).
- **Opbouw sinds 0.22.0** (Remco, 23 nov 20:30: "de intro moet starten met uitleg en keuze voor de code. Daarna knoppen om meteen te beginnen of rondleiding te krijgen."): **stap 0 = welkom + koppelcode** (geen stippen, geen Overslaan; icoon `link`; uitleg app + geen accounts + de vier codekeuzes), onderin **Meteen beginnen** (sluit, zet `pp.tour`) en **Rondleiding** (naar stap 1). Daarna **7 uitlegstappen** met stippen (Alles en Mijn dag · Tikken · Grijs · Vegen · Vasthouden · Storingen · Klaar). De aparte stap Koppelcode en de oude welkomststap zijn weg (afbeelding `welcome` wordt nog gemaakt maar niet gebruikt). Via menu of Help begint hij bij stap 1; alleen de eerste start (`showTour(true)`) toont het welkom. `openTour(hooks, start)`. Teksten `tourGoNow`, `tourTake`.
- **Bezette eigen code (sinds 0.22.0)** (Remco: "als je bestaande code invoert als nieuwe code dan moet je … vragen of die geopend moet worden en dan moet je apparaat overschrijven want die op de server is leidend"): bij `409 code_taken` geen foutmelding meer maar `codeTakenOffer()` (`onboarding.ts`, ook in Instellingen): gele tekst "Deze code bestaat al. Wil je het lijstje van deze code openen? Wat nu op dit toestel staat, wordt dan vervangen …" met **Open dit lijstje** (`redeemRecoveryCode`: toestel stapt over naar dat profiel, lijstje opnieuw geladen) / **Andere code**. De server sluit het eigen profiel al uit, dus je eigen huidige code geeft geen vraag. **Risico (gemeld):** met een zwakke code (1234) open je zo het lijstje van een vreemde; het oude anonieme profiel blijft wees achter op de server. Rate limit van redeem geldt (429 → melding). Mock: eigen code `1234` geeft 409 in `tools/screenshot.cjs`.
- **Stappen 0.19.0–0.21.2 (historie; 9, volledig scherm, stippen bovenin, Overslaan, Terug/Volgende):** 1 Welkom (op iPhone in Safari: tip om eerst op het beginscherm te zetten) · 2 Alles en Mijn dag + hartje · 3 Tikken (uitklappen, stippellijn, naam = details, pijltjes) · 3b **Grijs = mogelijk oud** (sinds 0.19.0, icoon `stale`) · 4 Vegen in Mijn dag · 5 Even vasthouden (inchecken, spelletje, kijkplek) · 6 Storingstegel + locatie/↻ · 7 **Koppelcode** · 8 Klaar (Help zit in het menu ☰ linksboven). Iconen per stap uit `icons.ts` (nieuw: `help`, `swipe`, `timer`, `link`).
- **Koppelcode-stap:** legt uit dat er geen accounts zijn, dat het lijstje bij een anoniem profiel op dit toestel hoort, en wat een code doet. Vraagt dan "Wat wil je?" met vier keuzes: **Ik heb al een code** (invoer + Haal op; zijn er al favorieten, dan eerst een waarschuwing in de tekst en tweede tik gaat door, geen browser-popup; daarna `loadPark()`) · **Maak een sterke code voor me** (12 tekens, tonen + Kopieer; maar één keer per rondleiding gemaakt, ook bij terugbladeren) · **Ik kies zelf een code** (min. 4 tekens, advies 6+) · **Nu niet** (uitleg waar het later kan). Zelfde API en foutmeldingen als Instellingen.
- **Help:** menu ☰ (linksboven) › Help. Knop "Rondleiding opnieuw bekijken" en uitklapbare onderwerpen (iOS-stijl zoals Instellingen): Alles en Mijn dag, Wachttijden en tekens, Uitklappen en details (met stippellijn), Vegen en afstrepen, In de rij en spelletje, Shows en kijkplekken, Locatie en verversen, Instellingen, Privacy, Koppelcode (met knop "Naar koppelcode": opent Instellingen met Koppelcode uitgeklapt en in beeld, `openSettings('code')`).
- Code: `apps/web/src/onboarding.ts` (`tourWanted`, `openTour(hooks)`, `openHelp(hooks)`); koppeling in `main.ts` (blok "Help en rondleiding": `showTour`, `showHelp`, `openMenu`, `menuButton`); teksten `tour…`, `help…`, `menu`, `busy` in `i18n.ts` (nl/en/pt; `tourSteps` en `helpTopics` zijn lijsten); CSS-blok "Rondleiding en help" onderaan `style.css`.
- **Schermafbeeldingen per stap (sinds 0.19.0):** Remco (21:11): "Maak er ook screenshots bij die de slides illustreren. Hou die ook actueel." `bash tools/tour-shots.sh` maakt met de rijke nepdata (scenario `tourshots`) per taal (nl/en/pt) en thema (licht/donker) een uitsnede per stap: `welcome` (Alles bovenaan), `views` (Mijn dag), `tap` (Crush's Coaster uitgeklapt), `stale` (Cars ROAD TRIP grijs met grafiek), `swipe` (keuzemenu na vegen), `hold` (rijbalk na inchecken), `tiles` (de drie tegels), `menu` (menu open). WebP 640 px breed, ~1,1 MB voor alle 48. De rondleiding kiest `/tour/<taal>-<thema>-<naam>.webp` (`SHOTS` in `onboarding.ts`, sleutel = icoon van de stap); ontbreekt de afbeelding, dan het icoon. Koppelcode-stap heeft geen afbeelding (de keuzes nemen de ruimte). **Na elke UI-wijziging die in een stap te zien is: `bash tools/tour-shots.sh` opnieuw draaien en de afbeeldingen meecommitten** (ook het versienummer staat erop).
- **Koppelcode-waarschuwingen (sinds 0.19.0):** Remco (21:11): "Waarschuw gebruiker bij eigen code dat iedereen met die code het profiel kan bewerken. Beter om een unieke code te laten genereren. Bij unieke code waarschuwen dat ze die maar 1x te zien krijgen om hun profiel te beschermen. Kopieeroptie meteen toevoegen." Eigen code: gele waarschuwing (`ownCodeWarn`) in rondleiding en Instellingen; sterke code heet in de rondleiding "(aanbevolen)". Sterke code: code met **Kopieer** direct ernaast (`.code-row`) en gele melding (`strongNote`) dat je hem maar één keer ziet. Klopt technisch: de server bewaart alleen een hash en een nieuwe code vervangt de oude (`recovery.ts`).
- **Help bijhouden:** bij elke nieuwe functie of gewijzigde bediening ook `helpTopics` (en zo nodig `tourSteps` en de schermafbeeldingen) bijwerken, in alle talen. Bij twijfel Remco vragen of het nodig is (zie 15.3 punt 15).
- **Opnieuw gebouwd op 21 nov ~17:10:** de eerste versie (17:05) was niet gepusht en bestond niet meer in de nieuwe chat. Herbouwd volgens deze beschrijving; teksten kunnen in details afwijken van wat Remco eventueel in de zip zag.
- Getest in Chrome-screenshots (licht/nl, donker/pt, donker help/nl): alle stappen, elke koppelcode-keuze (nep-API), afsluiten en herladen (blijft weg), tandwielmenu, help, door naar koppelcode. Niet op een iPhone: veilige zones, toetsenbord bij de code-invoer, of de beginscherm-tip goed wordt herkend.

### 6.13 Storingen van vandaag op de storingspagina (sinds 0.20.0, tabel sinds 0.21.0)
- Remco (22:28): "Kun je op de storingspagina de historie van die dag tonen? Welke attracties, hoe laat en hoe lang? Zorg dat het er een beetje tof uit ziet."
- 0.20.0 had tegels + per attractie een tijdlijn-balk. **Afgekeurd** (22:43): "Ik ben niet stuk van die tijdlijnen van de storing. Ik dacht meer aan tijdstippen waarop er een storing was, de duur en dan de naam die in storing was. Bijna als een tabel. Neemt minder ruimte in verticaal."
- **Nu (0.21.0): blok "Vandaag"** tussen Storing en Onderhoud (ook als het park dicht is):
  - Eén regel samenvatting: "**6** storingen bij **5** attracties, samen **2 u 38 min**" (eerste getal rood).
  - Tabel in een afgeronde kaart, kop TIJD · DUUR · ATTRACTIE, **één regel per storing** (~33 px hoog): "11:15–12:05 · 50 min · Frozen Ever After". Kolommen in px (94 / 68 / rest), anders verspringt de kop omdat die een kleinere letter heeft. Lange namen afgekapt met …. Volgorde: lopend eerst, daarna nieuwste bovenaan. Lopend: lichtrode regel, tijd en duur rood, "13:30–nu", knipperend stipje voor de naam. Tik op een regel → detailvenster met grafiek.
  - **Alleen binnen de openingstijden telt:** periodes afgekapt op opening/sluiting (een `down` terwijl het park dicht is, is geen storing).
  - **Sorteren (sinds 0.21.1, Remco 22:52: "Ik wil de tabel … kunnen sorteren door op de kop te klikken/tappen. Zowel oplopend als aflopend."):** de koppen zijn knoppen (`.inc-sort`, `aria-sort`). Zelfde kop nog eens = omdraaien; andere kop: Tijd en Duur beginnen aflopend (nieuwste/langste), Attractie oplopend (A–Z). Pijltje ▲/▼ in de accentkleur bij de actieve kop. Gelijke waarden: nieuwste eerst. Alleen de tabel wordt opnieuw opgebouwd (`paintTable()`). Onthouden op dit toestel in `pp.incSort` (`{key: time|dur|name, dir: 1|-1}`), standaard Tijd aflopend. Sinds 0.21.1 staan lopende storingen niet meer apart bovenaan; ze sorteren gewoon mee (op begintijd).
  - Ophalen bij openen van de pagina (`loadIncidents()`, hooguit 1× per minuut), bewaard in `pp.inc.<park>` (alleen vandaag). Geen bereik: laatste stand grijs met "Niet actueel · gegevens van HH:MM" (zelfde aanpak als 6.5). Simulatie: `simulateIncidents()`.
- **Live-stand gaat voor (sinds 0.23.4):** Remco (28 nov 19:06, screenshots): Big Thunder Mountain stond in de tabel op "16:35–nu" terwijl "Storing (0)" erboven stond en de Disney-app hem open toonde. Onderzocht met de live-API: bron meldde hem om 19:02 weer open, onze cron zag dat om 19:05:48; screenshot was van 19:05. Oorzaak: de tabel komt uit `wait_log` (alleen de cron, elke 5 min, plus 60 s cache), de kop uit de live-route. Nu sluit `incidentsNode()` een storing met `end: null` zelf af als `state.live` voor die attractie geen `down` meer is, op de bron-`updatedAt` (niet vóór het begin, niet na nu). Alleen in de app, niet in de simulatie, server ongewijzigd. Screenshot-mock: `A3` lopend in het logboek maar live open.
- Nauwkeurigheid: 5 min (cron). Een storing korter dan één cron-ronde kan gemist worden.
- Kosten: alleen lezen (één query over de rijen van vandaag), cache 60 s, alleen bij openen van de storingspagina.
- Code: `buildIncidents()` in `worker/src/tracker.ts`, route `incidents`, type `IncidentsResponse`, `fetchIncidents`, `incidentsNode()`/`openIssues()` in `main.ts`, teksten `inc…` in `i18n.ts` (`incSummary` geeft afwisselend tekst en vet getal), CSS-blok onderaan `style.css`.
- Getest: worker-test; screenshots `PP_RICH=1 bash tools/screenshot.sh [light|dark] issues` (licht/nl, donker/pt; het scenario tikt ook op Duur, nog eens Duur en Attractie en maakt uitsneden `…-sort-*.png`). Niet met echte data of op een iPhone.

### 6.14 Langdurig dicht → Onderhoud (sinds 0.21.0)
- Aanleiding: de bron meldt renovaties vaak als gewoon `CLOSED` (Crush's Coaster, zie 7.1). Remco (22:43): "Ja doe maar die logica voor onderhoud."
- **Regel** (`isLongClosed()` en `LONG_CLOSED_MS` = 24 uur in `packages/shared`): status `closed` of `refurbishment` **en** bron-`updatedAt` meer dan 24 uur oud. Geldt ook als het park dicht is.
- **App:** `liveMap()` in `main.ts` zet zulke attracties bij het inlezen (cache, laden, verversen) op `refurbishment` met `longClosedSince = updatedAt`. Daardoor overal als onderhoud: grijze moersleutel, grijs getal in de storingstegel, sectie Onderhoud. Op de storingspagina "dicht sinds 6 sep (76 dagen)" (`T.longClosedSince`), gesorteerd op die datum. Uitleg in de hint onderaan de storingspagina en in Help.
- **Server ongewijzigd** (geen extra schrijfacties; `wait_log` houdt de echte status `closed`).
- Risico: een attractie die een paar dagen achter elkaar niet draait (bijv. seizoensgebonden), of die gisteren de hele dag dicht was, staat ook onder Onderhoud. Bewust: "meer dan een dag dicht" is dan ook waar. Eén echt voorbeeld gezien (Crush's Coaster); niet gecontroleerd of de bron bij een dichte attractie altijd stopt met bijwerken.
- Niet gebouwd: handmatig lijstje met aangekondigde heropeningsdatums ("verwacht: zomer 2027", met bron).

### 6.15 Beheer-app (sinds 0.23.0)
- Remco (22:12): "Maak mijn deel in een admin app. Zorg dat die push berichten krijgt voor updates of dingen die ik moet controleren. Baseer de admin app op die van EVailability qua design en opzet."
- **Waar:** `apps/web/public/admin.html` (één bestand, gewone JS, geen build-stap; Nederlands, alleen voor de beheerder) + `admin-sw.js` (scope `/admin`, alleen push) + `admin.webmanifest` ("PP Beheer", eigen id, start `/admin.html`) + eigen icoon (P met groen vinkje, `admin-icon-*.png`, `admin-touch-icon.png`). Op de iPhone: Safari › `/admin.html` › Deel › Zet op beginscherm. Pushberichten werken op de iPhone alleen in die beginscherm-app (iOS 16.4+).
- **Opzet en ontwerp van EVailability** (repo RemcoNLD/apps, `admin.html`, `admin-sw.js`, push in `src/evailability-worker.js`): zelfde kleuren (donker/licht via systeem), kaarten, "‹ ParkPilot" terug, wachtwoord + "Onthoud me", Vernieuwen/Uitloggen, sectie Meldingen (aan/uit per toestel, test, toestellen verwijderen).
- **Versienummer** (sinds 0.23.1): onder de titel "Versie X", ook zonder in te loggen (uit `/api/health`), en onderaan.
- **Inloggen:** beheerderswachtwoord (Remco heeft het, staat niet in de repo). In `worker/src/admin.ts` staat alleen de SHA-256 van `parkpilot-admin:<wachtwoord>` (`ADMIN_HASH`). Wijzigen zonder code: Worker-geheim `ADMIN_PASSWORD` in het Cloudflare-dashboard (gaat voor). Hoofdletters maken niet uit. 10 foute pogingen per uur per IP, daarna 429.
- **Te controleren:** per inzending een kaart met soort (Nieuw/Vervangen/Verwijderen), show, park, wanneer, wie (`profiel 3f2a` · naam bij het spelletje als die er is · aantal inzendingen/goedgekeurd), chips (±N m, afstand tot de vorige, rand van het park, onnauwkeurig), een **kaart met OpenStreetMap-tegels** (sinds 0.23.1; Remco 22:35: "Kun je in-app kaartje tonen? OSM heeft toch wel map tiles?"): tegels van `tile.openstreetmap.org` als `<image>` in een SVG, eigen Web-Mercator-rekenwerk, geen Leaflet of andere bibliotheek (`miniMap()` in `admin.html`). Zoom past zich aan de punten en nauwkeurigheidscirkels aan (ook tussen twee zoomniveaus in, tot 19), tegels één niveau dieper op halve grootte voor scherpte op de iPhone; donker thema dimt de tegels. Daarop: nieuwe plek oranje, plek in gebruik groen, vorige grijs, nauwkeurigheidscirkels, dichtstbijzijnde bronlocaties met naam (witte rand voor leesbaarheid), schaalstreep en verplichte naamsvermelding "© OpenStreetMap-bijdragers" (link). OSM-gebruiksregels: licht gebruik en naamsvermelding; hier alleen de beheerder, dus prima. OSM heeft geen satellietbeeld, daarom blijft de link naar Apple Kaarten (satelliet). Zonder bereik: grijze achtergrond met de punten. Voor de gewone app (bijv. kijkplek kiezen of slepen, fase 4) kan dezelfde aanpak zonder Leaflet; bij veel gebruikers dan een andere tegelaanbieder overwegen en links naar **Apple Kaarten (satelliet)** en Google Maps. Knoppen **Akkoord** / **Afwijzen**; "Wat gebeurt er?" (i) per soort. Daaronder "Laatst beslist" (30).
  - Akkoord nieuw = bevestigd; afwijzen nieuw = plek weer weg (als hij nog in gebruik is). Akkoord vervangen = deze plek wordt de bevestigde plek; afwijzen = niets. Akkoord verwijderen = weg.
- **Pushberichten** (`worker/src/push.ts`, Web Push zonder npm, overgenomen van EVailability; VAPID-sleutel maakt de Worker zelf bij het eerste gebruik en bewaart hem in D1): bij elke inzending ("Nieuwe kijkplek: <show>", met ±N m, afstand en het aantal te controleren; app-badge met dat aantal) en één keer per nieuwe versie (cron, `notifyNewVersion()`: "ParkPilot 0.23.0 staat live"). Tik op een bericht opent de beheer-app bij Te controleren. Het allereerste versiebericht na de deploy van 0.23.0 wordt bewust overgeslagen (alleen onthouden). Een mislukte build geeft geen bericht (dan draait de nieuwe Worker niet).
- `sw.js` van de gewone app laat `/admin…` nu met rust; anders zou het openen van de beheer-app de bewaarde app-schil vervangen.
- Getest: worker-test (wachtwoord, begrenzing, lijst, akkoord/afwijzen, vervangen, push aanmelden/test/opruimen, bericht bij inzending en nieuwe versie); versleuteling los nagerekend (bericht ontsleuteld volgens RFC 8291). Beheer-app in Chrome-screenshots (donker en licht, met nepdata op echte coördinaten). **Niet** op een iPhone en niet met echte pushdiensten van Apple/Google gezien.

## 7. Data, bronnen en wat we weten (en niet weten)

### 7.1 ThemeParks.wiki API v1
- In gebruik: `/destinations`, `/entity/{id}/children`, `/entity/{id}/live`, `/entity/{id}/schedule`.
- Live: status (OPERATING/DOWN/CLOSED/REFURBISHMENT), `queue.STANDBY.waitTime`, `queue.SINGLE_RIDER.waitTime`, `showtimes`, `lastUpdated`.
- **Single rider (sinds 0.9.0):** de Worker geeft `singleRider` (rij bestaat) en `singleRiderWait` (getal of null). **Niet gecontroleerd of de bron voor Disneyland Paris echt single-rider-wachttijden levert**; mogelijk is die meestal null. Dan toont de app "geen wachttijd bekend". Single-rider-tijden worden niet in de historie bijgehouden.
- **Geen wijzigingstijd van de wachttijd** in de bron; daarom de eigen tracker (5 min nauwkeurig).
- **Showtijden:** lijken alleen voor vandaag te komen; toekomst **niet bevestigd**. App toont voor andere dagen **verwachte** tijden (zelfde weekdag vorige week of laatst geziene dag), gemarkeerd. Nog te onderzoeken: `/entity/{showId}/schedule`.
- Bronleeftijd meestal 2 tot 5 min; geforceerd verversen maakt de bron niet verser.
- **Renovaties en langdurige sluitingen (onderzocht 21 nov 2026, 22:40):**
  - **Probleem gezien in echte data:** Crush's Coaster (dicht voor renovatie sinds 7 sep 2026, tot zomer 2027 volgens aankondigingen) staat bij ThemeParks.wiki als `CLOSED`, niet als `REFURBISHMENT`, met bron-`updatedAt` 6 sep 2026 20:21 UTC (id `f0d4b531…`, via onze live-API). De app zet hem daardoor onder "Tijdelijk dicht" (en verbergt hem als het park dicht is), niet onder Onderhoud. Eén voorbeeld; niet gecontroleerd of de bron `REFURBISHMENT` ooit gebruikt voor DLP.
  - **Geen betere machineleesbare bron gevonden.** Officieel: de pagina Park-uren van disneylandparis.com (gesloten attracties per datum) staat het ophalen door robots niet toe (`robots_disallowed`); geen publieke API. Disney Holidays verwijst daarnaar. Overige bronnen zijn handmatige maandlijsten (sortiraparis.com, mycastleclub.co.uk, DLP Report, wdwnt.com): bruikbaar om te lezen, niet om automatisch op te halen (geen API, opmaak wisselt, auteursrecht).
  - **Betere bron die we al hebben:** de bron-`updatedAt`. Een attractie die `CLOSED`/`REFURBISHMENT` is terwijl het park open is én waarvan de bron al > 24 uur niets heeft bijgewerkt, is vrijwel zeker langdurig dicht; `updatedAt` ≈ laatste werkdag (bij Crush 6 sep, sluiting 7 sep). **Gebouwd in 0.21.0** (6.14): zulke attracties staan onder Onderhoud met "dicht sinds 6 sep". Nog niet gebouwd: een klein handmatig lijstje met aangekondigde heropening ("verwacht: zomer 2027", met bron), zoals `info.ts`.

### 7.2 Parken
`dlp-disneyland` ("Disneyland Park") en `dlp-studios` ("Disney Adventure World", herkend via `/walt disney studios|disney adventure world/i`). Europe/Paris.

### 7.3 Showprogramma per dag
`buildShowDay` combineert bron-tijden met verwachte tijden uit `show_seen` (30 dagen).

### 7.4 Omschrijvingen en feiten (`apps/web/src/info.ts`)
- Eigen teksten, gekoppeld op naam. **Nooit feiten verzinnen.** Lengtematen alleen uit bronnen (tarifs.org, dlptips.com): Big Thunder 102 cm, Star Tours 102, Space Mountain 120, Indiana Jones 140, Crush's Coaster 107, Tower of Terror 102, RC Racer 120, Flight Force 120, Autopia en Parachute Drop 81 cm met volwassene/132 cm alleen. **Niet bevestigd:** Rock 'n' Roller Coaster, Raiponce Tangled Spin, Frozen Ever After ("geen minimum (verwacht)").
- Gebied (demagieexpert.nl) en openingsjaar in `FACTS`.
- **Afbeeldingen:** bewust geen foto's; eigen SVG's. Opties: eigen foto's of gecontroleerde Wikimedia Commons-bestanden.

---

## 8. Kostenontwerp (Cloudflare gratis laag)

"Laagste kosten maar nog acceptabel gebruik": alleen de cron schrijft naar D1 (verloop 29 dagen bewaard voor de stippellijn, ~25–30 MB, zie 6.5), rijen alleen bij wijziging; "alleen overdag" standaard; zuinig verversen; upstream-cache (bestemmingen 24 u, entiteiten 6 u, live 30 s, schedule 30 min). Ruim onder de gratis limieten bij persoonlijk gebruik.

---

## 9. Beveiliging en privacy

- Locatie alleen wanneer nodig, verlaat het toestel niet. Geen tracking of analyse.
- "Geschiedenis bijhouden" is server-breed met alleen een geldig profiel; bij breder delen een beheerder/geheim toevoegen.
- Korte koppelcodes: rate limiting beperkt brute force, sluit het niet uit.

---

## 10. Bewuste ontwerpbeslissingen en dingen die Remco afkeurde

1. **Geen omschrijvingen in lijsten of rijen.**
2. **Wachttijden alleen als getal, nooit "min".** "min" mag bij looptijd en "over 14 min".
3. **Storing = alleen rood uitroepteken, onderhoud = alleen grijze moersleutel**, zonder ring of driehoek.
4. **Storingstegel: alleen drie getallen, geen labels**, groen/rood/grijs.
5. **Pijltjes:** ▲ rood = langer, ▼ groen = korter.
6. **Grafiek:** schaal rechts; storingen als lichtrode zone + gestippelde rode lijn; van opening tot sluiting, geen hulplijnen (0.18.1).
7. **Mijn programma:** kleine kop, compact sorteren, shows bovenaan bij Wachttijd, afstand groot vooraan bij Afstand, tijden niet dubbel.
8. **Uitklappen in de rij** bij tikken op wachttijd/showtijd.
9. **Niets verzinnen:** liever "niet bekend"/"verwacht"; aannames zichtbaar gelabeld.
10. Standaard **Adventure World**.
11. **Simulatiestand** voor tests buiten het park, met niet alles gesloten.

---

## 11. Openstaande punten en bekende risico's

**Bevestigd door Remco op 21 nov 2026:** "Versie 0.5.0 is in orde." De laatste reeks wijzigingen staat live. Niet per onderdeel nagevraagd.

**Nieuw gevonden (21 nov 2026):**
- ~~`tools/` ontbrak~~ en ~~oude losse bestanden in de root~~: opgelost op 21 nov 2026 (28 tests, root opgeruimd).
- **Testbranch `claude/koppeltest`** staat nog op GitHub (Claude kan geen branches verwijderen). Remco kan hem verwijderen via GitHub → Branches.

**0.10.0 (21 nov 2026), door Remco te controleren:** knop "Gezien", regel "Afgestreept (N)", past de balk met drie knoppen nog op zijn scherm.

**0.23.1 (23 nov 2026), door Remco te controleren:** versie onder "Beheer" (ook uitgelogd); OSM-kaart bij elke inzending scherp en leesbaar op de iPhone, ook donker? (Echte tegels niet door Claude gezien: de sandbox kan OSM niet bereiken; getest met neptegels.)

**0.23.0 (23 nov 2026), door Remco te controleren:** beheer-app op het beginscherm zetten, inloggen, meldingen aan + Stuur test (komt het bericht?); de twee bestaande kijkplekken (Goofy, Elsa en Anna) staan als Nieuw te controleren: kaartje en satellietlink bruikbaar? In het park: kijkplek vastleggen (lopende nauwkeurigheid, "Te onnauwkeurig" boven 50 m, weigert buiten het park ten onrechte?). Het spot-menu in de app is alleen getypecheckt, niet in een screenshot bekeken.

**0.21.2 (23 nov 2026), door Remco te controleren:** menu linksboven, klapt eronder open; sluit het netjes bij tikken ernaast op de iPhone; past de bovenste rij (vooral Alles, met ↻ Aa thema) zonder dat iets wegvalt, ook met tekstgrootte Groot?

**0.21.1 (21 nov 2026), door Remco te controleren:** sorteren door op Tijd/Duur/Attractie te tikken, nog eens tikken draait om; reageert de kop goed op de iPhone?

**0.21.0 (21 nov 2026), door Remco te controleren:** staat Crush's Coaster nu onder Onderhoud met "dicht sinds 6 sep" (ook in de storingstegel grijs)? Staan er attracties ten onrechte onder Onderhoud? Tabel met storingen van vandaag: leesbaar, compact genoeg, worden namen te veel afgekapt?

**0.20.0 (21 nov 2026):** tijdlijnen afgekeurd, vervangen door de tabel in 0.21.0. Wel te controleren: kloppen tijden en duur met wat hij in het park zag? `wait_log` bevat de hele dag al, dus ook storingen van vóór de deploy zijn meteen te zien.

**0.19.0 (21 nov 2026), door Remco te controleren:** grijze getallen en grijs stuk in de grafiek bij een stille bron (drempel 30 min goed?); menuknop ☰; rondleiding met schermafbeeldingen (scherp genoeg, past alles op de iPhone?); waarschuwingen bij eigen en sterke code, kopieerknop.

**0.18.1 (21 nov 2026), door Remco te controleren:** grafiek van opening tot sluiting, stippellijn over de hele dag, vandaag van links tot nu, geen hulplijnen, schaal passend. Leesbaar op de iPhone ("nu"-label, sluitingstijd)?

**0.18.0 (21 nov 2026, live), door Remco te controleren:** stippellijn in het verloop (verschijnt pas waar er gegevens van vorige week zijn: vandaag alleen na ~17:15, vanaf morgen de hele dag; leesbaar naast de lichte hulplijnen op 20/45?); rondleiding (zie je hem als nieuwe gebruiker? Test: app van beginscherm verwijderen en opnieuw toevoegen, of een privévenster); koppelcode-keuzes; tandwielmenu met Instellingen/Help/Rondleiding; helpteksten kloppen en zijn duidelijk.

**0.17.3 (21 nov 2026), door Remco te controleren:** reageert de hele Volgen-knop in het detailvenster nu op de iPhone? Oorzaak niet zeker (zie 6.4).

**0.17.2 (21 nov 2026), door Remco te controleren:** na Eruit de knop Afstrepen als gezien; staat de attractie daarna doorgestreept in Mijn dag?

**0.17.1 (21 nov 2026), door Remco te controleren:** "Niet meer vragen" bij inchecken; Instellingen > Spelletje zet het terug.

**0.17.0 (21 nov 2026), door Remco te controleren:** inchecken → vraag om te spelen; naam opgeven; is Ballonvlucht leuk en niet te moeilijk/makkelijk; Aan de beurt bovenin het spel; komt je score in de hiscores (ook na geen bereik)?

**0.16.0 (21 nov 2026), door Remco te controleren:** Instellingen > Taal > PT zet alles in het Portugees (ook omschrijvingen en Wat is er nieuw); past alles op zijn iPhone? Europees of Braziliaans Portugees gewenst? Een moedertaalspreker zou de teksten moeten nalezen.

**0.15.0 (21 nov 2026), door Remco te controleren:** lang drukken op een attractie (Alles en Mijn dag) → rij kiezen; balk onderin met lopende tijd; Aan de beurt / Eruit; resultaatmelding; "Jij vandaag" in het detailvenster. Botst lang drukken niet met scrollen/vegen? Bedekt de balk niets belangrijks?

**0.14.1 (21 nov 2026), door Remco te controleren:** schakelaar met icoontjes, parkrij met icoon eronder (Mijn dag: past "bij <attractie>" erbij of wordt het afgekapt?).

**0.14.0 (21 nov 2026), door Remco te controleren:** schakelaar Alles | Mijn dag linksboven, verspringt niet bij wisselen; kleinere parkknoppen/tabbladen/chips prettig op zijn iPhone? Bekeken in Chrome-screenshots (licht/donker, nl/en), niet op een iPhone.

**0.13.0 (21 nov 2026), door Remco te controleren:** app volgt de taal van zijn iPhone (Nederlands); Instellingen > Taal > EN zet alles in het Engels, ook na afsluiten; Auto zet het terug. Lezen de Engelse teksten goed, passen knoppen en kopjes nog (Engels is soms langer)?

**0.12.2 (21 nov 2026), door Remco te controleren:** in het park bij slecht bereik: grijs verloop met tijdstip in plaats van "niet beschikbaar", en weer in kleur zodra er bereik is.

**0.12.1 (21 nov 2026), door Remco te controleren:** compact instellingenscherm op zijn iPhone (past alles op één regel, ook met tekstgrootte Groot?).

**0.12.0 (21 nov 2026), door Remco te controleren:** lang drukken op een show zonder locatie (botst het niet met scrollen/vegen of het iOS-tekstmenu?), gps-nauwkeurigheid in de bevestiging, vervangen-bevestiging met beide nauwkeurigheden, afstand/vertrektijd verschijnt daarna. Niet op een telefoon bekeken door Claude.

**0.11.1:** single-rider-getallen zichtbaar op screenshot van Remco (werkt).

**0.9.0:** door Remco bevestigd ("Werkt", 21 nov 2026 11:31).

**0.8.0 (21 nov 2026), door Remco te controleren:** vegen links/rechts op zijn iPhone (botst het niet met scrollen?), bevestigingsmenu, Apple Kaarten opent met looproute, Google Maps opent de app (en start die meteen de navigatie?).

**0.7.0 (21 nov 2026), door Remco te controleren:** shows inklappen (knop en kop), past de balk op zijn telefoon, "Wat is er nieuw" in Instellingen.

**0.6.0 (21 nov 2026), door Remco te controleren:**
- Gaat het gps-pijltje op de iPhone na de eerste positie uit en blijft het uit tijdens verversen?
- Updateknop: bij een nieuwe deploy herlaadt de app naar de nieuwe versie; zonder nieuwe versie de melding "nieuwste versie".
- Storingspagina toont bij open park geen los woord "null" meer (bug gevonden met de strengere typecheck: `append(null)`; mogelijk zag Remco dat al).

**Niet gecontroleerd door Claude (geen browser):**
- **Service worker** niet getest op een echte iPhone (oude versie blijft hangen? bijwerken na deploy?). Controleren bij 0.6.0.
- **Cron** en "alleen overdag" alleen met nepomgeving getest. Controle: detailvenster na een paar uur, of Cloudflare → Workers → parkpilot → Triggers.
- Migraties 0003/0004 alleen lokaal getest.
- **Showprogramma voor morgen** werkt pas na dagen historie.
- Deel van de **omschrijvingen/lengtes** uit eigen kennis; drempels 20/45 zijn een eigen keuze.
- CSS `zoom` voor "Comfortabel" visueel niet gecontroleerd.
- Oude CSS-regels (`.pchips`, `.ptime`/`.pwait`) opruimen.
- `main.ts` (~1300 regels) splitsen; alleen met akkoord. Kost Remco nu geen uploadwerk meer.

---

## 12. Aanbevolen start van een nieuwe chat

1. Lees dit document volledig, vooral 2, 4.1, 15 en het logboek (16).
2. `add_repo` RemcoNLD/parkpilot (push), `git clone --depth 1`. Werkt schrijven niet: Remco moet de Claude GitHub App installeren (4.1).
3. `bash tools/test-worker.sh` (36 × ok) en de frontend-typecheck draaien.
4. Verhoog bij de eerstvolgende app-levering het versienummer (`version.ts` en `package.json`).
5. Werk na elke stap dit document bij (project én repo).

**Voorbeeld-startprompt voor een nieuwe chat:**

> Ik werk aan ParkPilot, een PWA voor Disneyland Paris (repo RemcoNLD/parkpilot, live op parkpilot.remco-dv.workers.dev). Lees eerst het overdrachtsdocument in dit project volledig. Ik heb geen terminal en werk vanaf mijn telefoon; koppel de repo en commit zelf naar GitHub. Wees kritisch en eerlijk, zeg wat je niet hebt kunnen controleren, en werk het overdrachtsdocument altijd bij. We gaan verder met: [onderwerp].

---

## 13. Backlog (nog niet gebouwd)

1. **Vertrekmeldingen/Web Push** (fase 2): VAPID-sleutels als Worker-secrets, abonnementen in D1, tijdige verzending (fijnere cron of Durable Object/queue). iOS alleen als beginscherm-PWA (16.4+). Kosten en betrouwbaarheid eerst bespreken.
2. **Looproutes** met OpenStreetMap in plaats van hemelsbreed × 1,3.
3. **Efteling en andere parken.** ThemeParks.wiki lijkt het te dekken, niet geverifieerd. Alternatief Queue-Times.com ("Powered by Queue-Times.com"). Eerst een controle in de app of het park wordt gevonden.
4. **Echte foto's** met correcte licentie of eigen foto's.
5. **Toekomstige showtijden** via schedule-endpoints.
6. **Wachttijdhistorie uitbreiden:** zelfde weekdag vorige weken is gebouwd (0.18.0, stippellijn). Nog open: die lijn voorbij "nu" doortrekken als verwachting; gisteren.
7. Kleurdrempels, meer omschrijvingen, CSS opruimen, `main.ts` splitsen.
8. Beveiliging verscherpen bij breder delen.
9. **Framework-features losmaken** (15.3) als herbruikbare modules. Alleen op verzoek.
11. **Heropeningsdatums van renovaties** (optioneel): handmatig lijstje met aangekondigde heropening en bron, naast de automatische herkenning van 0.21.0 (6.14).
12. **Kijkplekken, vervolg (plan 23 nov):** vertrouwde personen (meteen bevestigd); pin plaatsen/slepen op een kaart met Leaflet + OpenStreetMap (fase 4, vraagt netwerktoegang voor package-installs); pins voor de ingang van attracties ("later als het nodig is"); meerdere kijkplekken per show (parade); automatisch bevestigen bij twee gelijke inzendingen.
10. **Profiel overzetten met een QR-code** (Remco, 21 nov 21:28, nog niet gebouwd; advies gegeven, wacht op zijn keuze). Zijn vraag: is het eenmalig tonen + hashen van de code nodig, of mag de eigen app de code gewoon laten zien? Advies Claude: hash op de server houden (kost niets, beschermt als de database uitlekt); de code wél op het eigen toestel bewaren en in Instellingen tonen (wie je ontgrendelde telefoon heeft, kan je lijstje toch al aanpassen). QR liefst met een kortlevende eenmalige overdrachtscode (bijv. 10 min) in plaats van de vaste code. Valkuil iPhone: de camera opent een QR-link in Safari, niet in de beginscherm-app (eigen opslag); daarom ook een korte code om over te typen en/of een scanner in de app (vergt een QR-bibliotheek, dus netwerktoegang voor package-installs in een nieuwe chat).

---

## 14. Handige referentie

- Frontendfuncties in `main.ts`: `render()`, `listNodes()`, `renderRow()`, `renderShowCard()`, `statusRing()`, `planNodes()`/`planShow()`/`planAttraction()`/`planHeader()`, `expandPanel()`, `sparkline()`, `openDetail()`, `openIssues()`, `openSettings()`, `refreshLive()`/`forceRefresh()`, `applySimulation()`, `parkStatus()`/`parkStats()`.
- Thema's: CSS-custom-properties met `data-theme` × `data-park` in `style.css`. iOS-statusbalk via `.statusbar`-div (black-translucent).
- Tijdzone-hulp Worker: `localDateStr`, `localTimeStr`, `zonedEpochMs`, `addDays`, `startOfLocalDaySec` in `worker/src/util.ts`.
- `h()` in `dom.ts`: `aria-*` met `true/false` worden strings "true"/"false".

---

## 15. Remco: werkwijze, voorkeuren en framework-features (groeit mee)

Claude vult dit aan zodra iets nieuws blijkt. Geldt **voor elke app** van Remco. Bij elk punt: datum en of hij het letterlijk zei of dat het is afgeleid.

### 15.1 Hoe Remco werkt
- Nederlands, kort, direct. Geen lange samenvattingen. (letterlijk/vast)
- Geen terminal, geen commando's. (letterlijk)
- Werkt vanaf zijn **telefoon**; Claude commit zelf via de GitHub-koppeling. (21 nov 2026, letterlijk)
- Stuurt screenshots en korte zinnen. (afgeleid)
- Een vraag is een vraag: eerst antwoorden, pas bouwen als hij dat zegt. (letterlijk)
- Controleert zelf in de live app; daarom altijd een zichtbaar, opgehoogd versienummer. (letterlijk)
- **Het overdrachtsdocument moet altijd actueel zijn**, met alles wat Claude over hem leert in een aparte sectie (dit hoofdstuk). (21 nov 2026, letterlijk)
- Batterij en privacy wegen zwaar: geen gps die blijft lopen. (21 nov 2026, afgeleid uit verzoek "locatie eenmalig, daarna gps uit")
- **Versienummers:** kleine verbetering of reparatie = laatste cijfer omhoog (0.10.0 → 0.10.1); nieuwe functie = middelste cijfer (0.10.x → 0.11.0). Remco noemde een kleine aanpassing een "minor update"; Claude koos 0.10.1 en meldde dat. Bij twijfel: zo houden tenzij hij anders zegt. (21 nov 2026)
- Bij iets wat een bestaande (gedeelde) waarde overschrijft: eerst bevestiging vragen, met de gegevens om te kunnen kiezen (bij kijkplekken: nauwkeurigheid van oud én nieuw). (21 nov 2026, letterlijk: "Vraag wel even bevestiging als er al een locatie is")
- Wil de app ook in het Engels, volgens de telefoontaal met Engels als terugval, en een schakelaar in Instellingen. (21 nov 2026, letterlijk) Gevolg voor Claude: nieuwe teksten altijd in beide talen.
- **Bij elke nieuwe app eerst vragen welke talen nodig zijn** en alles meteen vertaald opslaan (framework feature 15.3 punt 14). (21 nov 2026 14:02, letterlijk)
- Wil zien wat er per versie veranderd is, in de app zelf. (21 nov 2026, letterlijk: "Maak ook een changelog in de app")
- Bij "Probeer het opnieuw" na een mislukte push: opnieuw koppelen en pushen; als de lokale code weg is, die opnieuw bouwen in plaats van om de zip te vragen. (21 nov 2026, afgeleid)
- Bij instellingen in een webinterface (zoals koppelingen) komt hij soms op een verkeerd scherm; geef de exacte link en zeg wat hij níet moet kiezen. (21 nov 2026, afgeleid)
- **"Kleine fix" = alleen het laatste cijfer**, ook als het tegelijk met een nieuwe functie gebouwd wordt: dan krijgt de fix een eigen patchnummer in de changelog (0.17.3) en de functie het volgende minor-nummer (0.18.0). (21 nov 2026, letterlijk: "Kleine fix. Geen minor of major versienummer.")
- Bij een ontwerpkeuze met echte nadelen (zoals een knop weghalen om ruimte te maken) eerst opties voorleggen; Remco wees "Aa weghalen" af en koos zelf. (21 nov 2026, afgeleid)
- **"Pas het versienummer niet aan maar zet het in de releasenotes erbij"** = de toevoeging hoort bij de versie die nog niet (bevestigd) live staat: regel toevoegen aan die changelog-versie, geen nieuw nummer. (21 nov 2026 17:05, letterlijk)
- Geeft bij een opslagvraag zelf een terugvaloptie ("of alleen vorige week als dat te veel kost"): Claude rekent het door en kiest, en meldt de afweging met getallen. (21 nov 2026, afgeleid)
- Bedoelt met "tandwiel bestaat niet meer" dat een knop met een nieuwe functie ook zo moet heten en eruitzien; Claude verving het icoon door ☰ en meldde dat. (21 nov 2026, afgeleid)
- Een waarneming ("grafiek toont uren geen update") eerst laten onderzoeken op oorzaak met echte data, dan pas bouwen; gedaan via de publieke live-API van de Worker. (21 nov 2026, afgeleid)
- **Overzichten liever als compacte tabel dan als grafische tijdlijn:** bij "tof" bedoelt hij verzorgd en strak, niet meer beeld; verticale ruimte telt. (21 nov 2026 22:43, letterlijk: "Bijna als een tabel. Neemt minder ruimte in verticaal.")
- **Niet-gepushte code is in een nieuwe chat weg.** Bij "Ga verder" en een repo die achterloopt op het overdrachtsdocument: de ontbrekende versie opnieuw bouwen volgens het document, dan pas het nieuwe verzoek. (21 nov 2026 17:10, afgeleid; zo gedaan voor 0.17.3/0.18.0)

### 15.2 Wat Remco belangrijk vindt
- **Eerlijkheid boven gemak:** kritisch, niets verzinnen, benoemen wat niet gecontroleerd is. (letterlijk)
- **Geen verzonnen data in de app:** aannames zichtbaar labelen. (afgeleid)
- **Lage kosten** bij acceptabel gebruik. (letterlijk) Ook bij nieuwe functies ("niet te duur", 21 nov 2026): Claude vertaalt dat naar zo min mogelijk D1-schrijfacties (bijv. hiscores alleen bij een nieuw record) en geen animatie of gps die blijft lopen. (afgeleid)
- **Rustige, compacte UI:** getallen boven labels, geen overbodige tekst. (afgeleid; bevestigd 21 nov 2026 bij single rider: "Geen label. Het is wel duidelijk. Dus alleen getallen.")
- **Werkt in het park met wisselend bereik:** liever oude gegevens duidelijk gemarkeerd (grijs + tijdstip) dan niets; later vanzelf bijwerken. (21 nov 2026, letterlijk bij het verloop: "Toon met grijze achtergrond zolang die niet actueel is. Later wel updaten als je toevallig weer bereik hebt.")
- **Uitleg niet standaard in beeld:** omschrijvingen achter een (i) of uitklapper, zodat schermen compact blijven. (21 nov 2026, letterlijk: "Omschrijvingen mogen achter een expand of (I)")
- **Kleurlogica:** groen = goed, rood = fout. (letterlijk)
- **Alles verticaal netjes uitgelijnd:** getallen, pijltjes en kolommen recht onder elkaar, ook als sommige rijen extra informatie hebben. Reserveer liever vaste ruimte dan dat iets verspringt. (21 nov 2026, letterlijk: "alles moet verticaal altijd netjes uitlijnen")
- **Privacy:** geen accounts, geen analytics, locatie op het toestel. (afgeleid)
- **Testbaar zonder echte situatie:** simulatie-/demostand. (letterlijk)

### 15.3 Framework-features (horen in elke app)
**Letterlijk door Remco genoemd** staat erbij; de rest is afgeleid uit ParkPilot en moet hij nog bevestigen.

1. **Licht/donker-schakelaar, op de ParkPilot-manier.** *(Letterlijk door Remco genoemd als framework feature, 21 nov 2026.)*
   - Volgt standaard het systeem (`prefers-color-scheme`); één wisselknop in de kop, plus keuze in Instellingen.
   - Alleen een handmatige keuze wordt bewaard (localStorage `<app>.theme`); zonder keuze blijft het systeem leidend.
   - Eén attribuut op het root-element (`data-theme="light|dark"`); alle kleuren als CSS custom properties per thema. Tweede attribuut (bij ParkPilot `data-park`) voor een accent per context.
   - iOS-PWA: statusbalk `black-translucent` met eigen `.statusbar`-div.
   - Code: `apps/web/src/theme.ts` + `style.css`. **Nog te controleren:** thema vóór eerste render (geen witte flits) en meeveranderende `<meta name="theme-color">`.
2. **Zichtbaar versienummer** op drie plekken, uit één bron, ook via `/api/health`; elke levering ophogen. **Ook in elke bijbehorende pagina of app (beheer-app, hulppagina's), altijd zichtbaar, ook vóór inloggen.** *(Letterlijk door Remco, 23 nov 2026 22:35: "Voeg een versienummer toe en maak dat onderdeel van het framework zodat het in de toekomst altijd gebeurt." Aanleiding: de beheer-app toonde de versie pas na inloggen, onderaan.)* In Instellingen als **knop "Versie X · zoek update"** die geforceerd op een update controleert en zo nodig herlaadt (`checkForUpdate()`, vergelijkt `/api/health` met de app-versie). *(**Bevestigd door Remco als framework feature, 21 nov 2026.**)*
3. **Tekstgrootte Compact/Comfortabel** ("Aa", ~20%, onthouden). *(Afgeleid.)*
4. **Mobile-first PWA** met offline app-schil. *(Afgeleid.)*
5. **`store`-helper** voor localStorage met try/catch en app-prefix. *(Afgeleid.)*
6. **Anoniem profiel + koppelcode** voor meerdere toestellen. *(Afgeleid.)*
7. **Versheid en offline zichtbaar.** *(Afgeleid.)*
8. **Zuinig verversen** (zichtbaar + online, plus ↻). *(Afgeleid.)*
13. **Keuzemenu onderin** (`actionSheet()`, iOS-stijl) voor bevestigingen en keuzes in plaats van browser-popups. *(Afgeleid uit 0.8.0, nog bevestigen.)*
12. **Changelog in de app** ("Wat is er nieuw" onder de versieknop in Instellingen, gevoed uit één bestand). *(Gevraagd voor ParkPilot op 21 nov 2026; dat het in elke app hoort: afgeleid, nog bevestigen.)*
11. **Locatie zuinig:** alleen op verzoek, eenmalig per app-start, daarna gps uit; handmatig bijwerken via ↻. *(**Bevestigd door Remco als framework feature, 21 nov 2026.**)*
9. **Simulatie-/demostand** met gekleurde balk en Stop. *(Afgeleid.)*
10. **Instellingenscherm** als vaste plek voor voorkeuren. *(Afgeleid.)*
14. **Meertalig vanaf het begin.** *(**Letterlijk door Remco genoemd als framework feature, 21 nov 2026 14:02:** "altijd aan het begin vragen welke talen moeten worden ondersteund zodat het meteen wordt opgebouwd. En dus alles meteen ook vertaald opslaan.")*
   - **Bij de start van elke nieuwe app eerst vragen welke talen ondersteund moeten worden**, vóórdat er schermen gebouwd worden.
   - Vanaf de eerste regel alle teksten via een woordenboek (`i18n.ts`, getypte woordenboeken: de brontaal bepaalt de sleutels, elke andere taal moet ze allemaal hebben). Nooit losse teksten in de code.
   - **Elke tekst meteen in alle talen opslaan**, ook omschrijvingen, changelog-regels en meldingen; niet later bijvertalen.
   - Taalkeuze op de ParkPilot-manier: Auto = telefoontaal, anders Engels, bij elke start opnieuw bepalen; schakelaar in Instellingen (Auto + per taal); tijden, datums en decimalen per taal.

15. **Rondleiding voor nieuwe gebruikers + help.** *(**Letterlijk door Remco gevraagd als framework-notitie, 21 nov 2026 16:43:** "Maak een onboarding voor nieuwe gebruikers … En doe er meteen een help bij … Maak hier ook een notitie van voor het framework.")*
   - **Rondleiding** bij de eerste start van een nieuwe gebruiker (niet bij bestaande gebruikers: herken die aan bestaande opslag/profiel en zet de vlag stil). Volledig scherm, 5–8 korte stappen (één functie of gebaar per stap, groot icoon, titel, 2–3 zinnen), stippen bovenin, Overslaan altijd zichtbaar, Terug/Volgende onderin. Vlag in localStorage `<app>.tour`.
   - **Keuzes die de gebruiker moet maken horen in de rondleiding, met uitleg en de vraag wat hij wil** (bij ParkPilot de koppelcode: al een code / sterke code laten maken / zelf kiezen / nu niet), en altijd een "nu niet" met waar het later kan.
   - **Help-scherm** in iOS-stijl (uitklapbare onderwerpen, zelfde opmaak als Instellingen) met bovenaan "Rondleiding opnieuw bekijken" en waar nodig een knop rechtstreeks naar de juiste instelling.
   - **Bereikbaar via het menu in de kop** (bij ParkPilot ☰ linksboven: Instellingen / Help / Rondleiding, zie punt 16). Help en rondleiding bijwerken bij elke nieuwe functie of gewijzigde bediening, in alle talen.
   - **Schermafbeeldingen bij elke stap** die de functie laten zien, per taal en thema, automatisch gemaakt met nepdata (ParkPilot: `tools/tour-shots.sh`). *(**Letterlijk door Remco gevraagd als framework feature, 21 nov 2026 21:11:** "Maak er ook screenshots bij die de slides illustreren. Hou die ook actueel. Maak notitie in framework features.")* Houd ze actueel: na elke UI-wijziging die in een stap te zien is opnieuw maken.
   - **Help en rondleiding altijd bijwerken** als er iets verandert dat daar effect op heeft (nieuwe functie, andere bediening, andere naam of knop). **Bij twijfel Remco vragen of het nodig is.** *(**Letterlijk door Remco gevraagd, 21 nov 2026 21:11:** "maak ook een notitie in het framework feature document dat altijd de help moet worden bijgewerkt als er iets verandert dat daar effect heeft. Bij twijfel vragen of het nodig is.")* Aanleiding: de rondleiding noemde nog het tandwiel terwijl het een menu was.
   - **Koppelcode/toegangscode:** bij een zelfgekozen code waarschuwen dat iedereen die hem kent het profiel kan bewerken en een gegenereerde code aanraden; bij een gegenereerde code melden dat hij maar één keer te zien is, met een kopieerknop er direct naast. *(Remco, 21 nov 2026 21:11.)*
   - Code-voorbeeld: `apps/web/src/onboarding.ts`.

16. **Hoofdmenu (☰) linksboven, op de EVailability-manier.** *(**Letterlijk door Remco gevraagd als framework feature, 23 nov 2026 18:36:** "Het menu in EVailabilty heeft een mooie plaats en opbouw. Neem dat op in ParkPilot. … Zet het ook in de framework features dat dit de manier is.")*
   - **Plaats:** helemaal links in de bovenste rij van elk hoofdscherm, op exact dezelfde plek. Ronde knop (~38 px, rand 2 px in de gedempte tekstkleur, icoon drie streepjes). Overige knoppen en schakelaars blijven op die ene rij; ruimte maken door dingen tussen links en rechts te verschuiven en marges iets strakker te zetten, **niet** door iets naar een andere regel te verplaatsen.
   - **Opbouw:** tik → menu klapt **direct onder de knop** open (links uitgelijnd, 8 px eronder), kaart met afgeronde hoeken (12–14 px) en schaduw, regels van ~17 px met ruime opvulling (13 × 18 px) en een dunne scheidingslijn ertussen. Geen titel en geen Annuleren; tik ernaast (of Escape/scrollen) sluit. `aria-expanded` op de knop, `role=menu`/`menuitem`.
   - **Inhoud:** de minder vaak gebruikte onderdelen (Instellingen, Help, Rondleiding; bij EVailability Route wijzigen en Help). Bevestigingen en keuzes elders blijven in het keuzemenu onderin (punt 13).
   - Open-stand in een variabele bewaren als het scherm zichzelf ververst, anders klapt het menu dicht onder je vinger.
   - Code-voorbeelden: `evailability.html` (repo RemcoNLD/apps, `.menu-wrap`) en ParkPilot `menuButton()` in `main.ts` + CSS `.menu*`.

17. **Beheer-app op de EVailability-manier.** *(Afgeleid uit Remco's verzoek van 23 nov 2026 22:12: "Baseer de admin app op die van EVailability qua design en opzet"; nog bevestigen of dit voor elke app geldt.)* Aparte pagina `admin.html` met eigen manifest, eigen icoon en eigen service worker (scope `/admin`) zodat het een eigen beginscherm-app is; wachtwoord met "Onthoud me"; kaarten in de EVailability-stijl; sectie Meldingen met Web Push (VAPID-sleutel door de Worker zelf gemaakt, nooit in Git), test-knop en toestellenlijst; pushbericht bij alles wat de beheerder moet doen en bij een nieuwe versie; versienummer bovenaan, ook vóór inloggen (punt 2); kaarten met OpenStreetMap-tegels in een SVG zonder bibliotheek (ParkPilot 0.23.1). Wachtwoord nooit in een publieke repo: alleen een hash, met een Worker-geheim als vervanging. Code: ParkPilot `apps/web/public/admin.html`, `worker/src/push.ts`, `worker/src/admin.ts`.

### 15.4 Ontwerpregels voor elke app (vanaf de eerste versie)
*(Op verzoek van Remco, 21 nov 2026 14:14: "Zorg dat dit soort design keuzes in de framework instructies opgenomen worden. Het instellingenscherm nu echt prettig maar was dat niet." Bedoeling: deze keuzes meteen goed doen in een nieuwe app, niet pas na een paar rondes.)* Alles hieronder is in ParkPilot door Remco gevraagd of goedgekeurd.

1. **Instellingenscherm in iOS-stijl, compact vanaf het begin** (ParkPilot 0.12.1): groepen met een kopje in kleine hoofdletters; per instelling één regel met label links en keuze rechts (segmentknop of keuzelijst); uitleg niet in beeld maar achter een ronde **(i)** die openklapt; zeldzame onderdelen (koppelcode, wat is er nieuw) inklapbaar; versie + "Zoek update" onderaan in de groep Over. Code: `row()`/`group()` in `openSettings()`, CSS `.set-*`.
2. **Schakelen tussen hoofdschermen met één kleine pilvormige schakelaar bovenaan** (0.14.0/0.14.1), met een klein icoontje per keuze en een actieve kant met wat diepte (verloop, schaduw), in elk scherm op **exact dezelfde plek** (zelfde padding/hoogte), zodat er niets verspringt. Daaronder een tweede rij van dezelfde hoogte met de context (bij ParkPilot het park, met eigen icoontje in de themakleur). Geen grote segmentknoppen of "‹ terug"-knoppen voor gelijkwaardige schermen.
3. **Namen die zeggen wat je ziet**, kort (bijv. "Alles" / "Mijn dag"), niet naar een moment ("Voorbereiding") als het scherm ook op andere momenten gebruikt wordt. Bij twijfel: 2 à 4 voorstellen geven en Remco laten kiezen.
4. **Toggles, tabbladen en chips klein en compact:** knophoogte ~30 px, tekst 13–14 px, weinig ruimte ertussen. Grote knoppen alleen voor de belangrijkste actie op een scherm.
5. **Getallen boven labels:** geen eenheden of labels waar het getal duidelijk is (wachttijd zonder "min", storingstegel zonder tekst). Zie hoofdstuk 10.
6. **Alles verticaal uitgelijnd:** reserveer vaste ruimte voor extra's (badges, pijltjes) zodat kolommen niet verspringen.
7. **Keuzes en bevestigingen via een keuzemenu onderin** (`actionSheet()`), niet via browser-popups.
8. **Elke UI-wijziging eerst zelf bekijken** met de screenshot-tool (hoofdstuk 3), in licht én donker en in elke taal, en letten op verspringen, afgekapte tekst en uitlijning, vóór het naar Remco gaat.
9. **Kop met beperkte ruimte:** op 390 px breed passen naast de schermschakelaar het menu en hooguit drie knoppen. Zet minder gebruikte onderdelen (Instellingen, Help, Rondleiding) achter één menuknop (☰ linksboven, uitklapmenu eronder, zie 15.3 punt 16) in plaats van van het scherm te laten vallen. Meet de breedte in de langste taal. (ParkPilot 0.18.0, keuze van Remco; plaats en opbouw gewijzigd in 0.21.2)
10. **Knoppen reageren op hun hele vlak** en geven meteen zichtbaar resultaat (niet wachten op de server; terugdraaien als opslaan mislukt). (ParkPilot 0.17.3, letterlijk: "De hele knop moet reageren")
11. **Getoonde data die mogelijk verouderd is, grijs tonen** (bron zegt al lang niets): getal en grafiekstuk grijs, niet meetellen in samenvattingen, kleur terug zodra er weer data is. Gebruik de versheid van de bron zelf, niet "waarde veranderde niet". (ParkPilot 0.19.0, gevraagd door Remco)
13. **Lijsten van gebeurtenissen als compacte tabel** (één regel per item: tijd · duur · naam, kop in kleine hoofdletters, kolommen in px zodat kop en regels gelijk staan, nieuwste of lopende bovenaan), niet als grafische tijdlijn per item. (ParkPilot 0.21.0, gevraagd door Remco)
12. **Een knop heet en ziet eruit naar wat hij doet:** opent hij een menu, dan een menu-icoon (☰) en in teksten "menu". (ParkPilot 0.19.0)
14. **Hoofdmenu op de EVailability-manier:** zie 15.3 punt 16. Het keuzemenu onderin (punt 7) blijft voor bevestigingen en keuzes, niet meer voor het hoofdmenu.
15. **Geen uitlegteksten in beeld die bij elk bezoek hetzelfde zeggen.** Legenda's, "hoe werkt dit"-zinnen, bronvermeldingen en waarschuwingen die niet over de huidige toestand gaan horen in Help (of de rondleiding), niet onder grafieken, lijsten of in detailvensters. In beeld blijft alleen wat over deze situatie gaat (een storing van 15 min, geen bereik, lege toestand), zo kort mogelijk. Wat uit de grafiek af te lezen is (laagste/hoogste waarde staat op de as) niet nog eens in tekst. *(Remco, 23 nov 2026 20:50, letterlijk: "Loop de hele app na op redundante teksten zoals de grijze. Liever dan in de help of onboarding als uitleg …")* ParkPilot 0.22.1 haalde weg: grafiek ("Lichtrode zone en gestippelde lijn", "Grijs = …", "Vandaag laagst … hoogst … Alleen wijzigingen …"), programma andere dag (uitleg streepjesrand/ThemeParks.wiki, nu alleen "Morgen · park 09:30–21:00"), storingspagina (twee hints; park-dicht-zin ingekort), "Je bent niet in het park …", "Het park is nu dicht …" (kop zegt het al), detailvenster (caveat, omschrijvingsdisclaimer, kijkplek-uitleg ingekort tot "niet bekend"). Help-onderwerpen Wachttijden en tekens / Uitklappen en details / Shows en kijkplekken aangevuld in nl/en/pt.

---

## 16. Logboek

- **21 nov 2026, ochtend:** overdrachtsdocument opgesteld (einde vorige bouwsessie).
- **28 nov 2026, 19:15 — versie 0.23.4:** Remco (19:06): Big Thunder Mountain op storing in de tabel, open bij Disney. Onderzocht (6.13): live updates werken, tabel liep tot 5 min achter (cron). Remco: "Fix het maar." Tabel volgt nu de live-stand. Patch. 42 × ok; screenshot `issues` donker/nl. Niet op een iPhone. Eerste `add_repo` geweigerd, tweede werkte.
- **25 nov 2026, 12:10 — versie 0.23.3:** Remco (11:56): dunne verticale indicatoren op 9, 12, 15, 18 en 21 uur in de grafieken. Gebouwd (6.5). Patch. 42 × ok; screenshots licht en donker (nl, uitklappen + detailvenster); 48 rondleidingsafbeeldingen opnieuw. Niet op een iPhone.
- **24 nov 2026, 20:30 — versie 0.23.2:** Remco (20:24, screenshot): waarom is de grafiek soms grijs, waarom niet de laatste stand? Uitgelegd (6.5b); gedrag blijft. Help en rondleiding aangevuld in nl/en/pt. Patch, alleen teksten. Niet getest (geen node_modules, installeren kan niet); rondleidingsafbeeldingen niet opnieuw gemaakt, dus daarop staat nog 0.23.1. Eerste `add_repo` geweigerd, tweede werkte.
- **23 nov 2026, 22:55 — versie 0.23.1:** Remco (22:35): versienummer erbij en als framework vastleggen; in-app kaartje met OSM-tegels. Gebouwd: versie altijd zichtbaar in de beheer-app (framework 15.3 punt 2 uitgebreid), OSM-kaart zonder bibliotheek (6.15). Patch. 42 × ok; screenshots met neptegels (donker/licht); rondleidingsafbeeldingen opnieuw. Niet op een iPhone, echte tegels niet gezien.
- **23 nov 2026, 22:45 — versie 0.23.0:** Remco (22:05) vroeg een plan om kijkplekken te verbeteren (controle in het park, ver van de bekende plek, alleen bepaalde mensen, controle door hem op een kaart, zelf pins plaatsen); plan gegeven (stond tijdelijk als `claude/ParkPilot-plan-locaties.md`, nu verwerkt in 6.8 en backlog 12). Remco (22:12): "Koppel de repos. Bouw en deploy fase 1. Maak mijn deel in een admin app … push berichten … Baseer de admin app op die van EVailability" + keuzes (zie 6.8). Gebouwd: parkgrens + nauwkeurigheid + inzendingen (6.8), beheer-app met push (6.15), migratie 0008, framework 15.3 punt 17. Minor (nieuwe functies). 42 × ok; screenshots beheer-app donker/licht; 48 rondleidingsafbeeldingen opnieuw (versienummer). Niet op een iPhone.
- **23 nov 2026, 22:05 — versie 0.22.3:** Remco (21:41): veranderd recenter dan bevestigd kan niet; één regel met twee iconen. Eerst zo gebouwd; Remco (21:54) wilde het anders: "@24 min geleden", bevestigd weg, zelfde versienummer. Zie 6.2. Patch. 38 × ok; screenshot donker/nl. Niet op een iPhone.
- **23 nov 2026, 21:35 — versie 0.22.2:** Remco (21:26, drie stills uit een video): grafiek springt na laden van de bewaarde stand naar de nieuwe. Oorzaak en oplossing in 6.5. Patch. 38 × ok; screenshots `history` donker/nl en licht/pt. Niet op een iPhone.
- **23 nov 2026, 21:10 — versie 0.22.1:** Remco (20:50, drie screenshots): redundante uitlegteksten weg (naar Help), min/max niet in tekst, "veranderd/bevestigd" duidelijker, bug: detail van een show vanuit Morgen streepte tijden van vandaag af. Gebouwd (6.2, 6.4, 15.4 punt 15). Ook gevonden op zijn screenshot: gevolgde show met verwachte tijd had een leeg kader (donkere tekst op transparant), opgelost met `.slot.fav.guess`. Patch (opruimen + fixes). 38 × ok; screenshots donker/nl (`days`, `main` rijk). Rondleidingsafbeeldingen opnieuw. Niet op een iPhone.
- **23 nov 2026, 21:00 — versie 0.22.0:** Remco (20:30, drie screenshots): intro met uitleg + codekeuze eerst, daarna Meteen beginnen / Rondleiding; bezette eigen code → vragen om te openen, server leidend; detailvenster: technische regels onder de grafiek inklappen. Gebouwd (6.4, 6.12), help Koppelcode aangevuld (nl/en/pt), screenshot-scenario `tour` herschreven (welkom, alle keuzes incl. bezette code, Meteen beginnen, menu begint bij stap 1), `main` met `PP_RICH=1` maakt nu ook het detailvenster van Cars ROAD TRIP. Minor (nieuw gedrag). 38 × ok; screenshots donker/nl, licht/pt, detail donker/nl; 48 rondleidingsafbeeldingen opnieuw. Eerste poging: `add_repo` geweigerd ("Unauthorized Access"), zip geleverd. Remco (20:41): "Link de repo en push zelf." Tweede `add_repo` werkte, gepusht (commit 9012567); zip overbodig. Niet op een iPhone. Opgemerkt, niet gebouwd: afstand "505,5 km, 6740 min lopen" als je thuis bent (voorstel: verbergen boven ~5 km van het park).
- **21 nov 2026, 08:45:** Remco bevestigt 0.5.0. Wil vanaf telefoon werken. Afspraken toegevoegd: document altijd bijwerken; hoofdstuk 15 en dit logboek aangemaakt. Licht/donker-schakelaar als eerste framework feature benoemd.
- **21 nov 2026, 08:51–08:55:** GitHub gekoppeld (eerst per ongeluk op "Add custom connector"; juiste route in 4.1). Lezen werkte eerst, schrijven pas na installatie van de Claude GitHub App. Branch-push getest (werkt); branch verwijderen geblokkeerd, `claude/koppeltest` blijft staan. Bij het lezen gevonden: `tools/` ontbreekt, oude losse bestanden in de root, `HANDOVER.md` ontbrak.
- **21 nov 2026, 09:00:** `HANDOVER.md` toegevoegd aan de repo als eerste commit van Claude. Rechtstreeks naar `main` pushen werkt.
- **23 nov 2026, 18:50 — versie 0.21.2:** Remco (18:36, screenshot van EVailability): menu van EVailability overnemen (plaats en opbouw), dingen mogen links/rechts verschuiven maar niet naar een andere regel; vastleggen als framework feature. Gebouwd: ☰ linksboven met uitklapmenu eronder (6.2), framework 15.3 punt 16 (+ 15.4 punten 9 en 14). Help/rondleiding: "rechtsboven" → "linksboven" in nl/en/pt; screenshot-tool aangepast; 48 rondleidingsafbeeldingen opnieuw. Patchnummer (verbetering). 38 × ok; screenshots licht/pt en donker/nl (Alles met menu open, Mijn dag). Eerste versie zat rechts 18 px over de rand in het Portugees; marges strakker gezet. Niet op een iPhone.
- **21 nov 2026, 23:00 — versie 0.21.1:** Remco (22:52): storingstabel sorteren via de kop, oplopend en aflopend. Gebouwd (6.13), onthouden in `pp.incSort`. Patchnummer (kleine verbetering). 38 × ok; screenshots van drie sorteringen bekeken.
- **21 nov 2026, 22:50 — versie 0.21.0:** Remco (22:43): onderhoudslogica bouwen; tijdlijnen niet mooi, liever tijd/duur/naam als tabel, minder verticale ruimte. Gebouwd: `isLongClosed()` + `liveMap()` (6.14), tabel (6.13). Versie 0.21.0 (nieuwe functie). 38 × ok; screenshots licht/nl, donker/pt; rondleidingsafbeeldingen opnieuw.
- **21 nov 2026, 22:40 — versie 0.20.0:** Remco (22:28): historie van de dag op de storingspagina (welke attracties, hoe laat, hoe lang, "een beetje tof") en checken of er een betere bron is voor renovaties. Gebouwd: endpoint `incidents`, blok Vandaag met tegels, tijdlijn en chips (6.13). Bron onderzocht (7.1): geen betere bron; Crush's Coaster staat als `CLOSED`; voorstel om langdurige sluitingen te herkennen via bron-`updatedAt` (backlog 11). 37 × ok; screenshots licht/donker, nl/en/pt; rondleidingsafbeeldingen opnieuw gemaakt.
- **21 nov 2026, 21:45 — versie 0.19.0:** Remco (21:11): tandwiel in rondleiding corrigeren + framework-notitie help bijwerken; screenshots bij de slides en actueel houden + framework-notitie; waarschuwingen eigen/sterke code + kopieerknop; lange stukken zonder update grijs in Alles, Mijn dag en grafiek, ook in de rondleiding. Oorzaak eerst onderzocht met de live-API: de bron werkt sommige attracties uren niet bij (6.5b). Gebouwd: stale-registratie in de cron (migratie 0007), grijs in de app, menuknop ☰, 9e stap, `tools/tour-shots.sh` met 48 afbeeldingen, codewaarschuwingen. Versie 0.19.0 (nieuwe functies). 36 × ok; screenshots rondleiding (licht/nl, donker/pt), help, instellingen. Gepusht (commit a08faa6).
- **21 nov 2026, 18:15 — versie 0.18.1:** Remco: redesign grafiek (opening tot sluiting, stippellijn door de hele grafiek, vandaag van links, hulplijnen weg, schaal op historie en hoger als nodig). Gebouwd in `sparkline()` + `todayHours()` (6.5). Versie 0.18.1 (verbetering = patch, zie 15.1). 35 × ok; screenshots open/dicht/onbekend, nl/pt, licht/donker.
- **21 nov 2026, 17:14 — versie 0.18.0 live (+ 0.17.3), met stippellijn:** Remco (17:05): "Ga verder en voeg nog even een stippellijntje toe … vorige zelfde werkdag … Pas het versienummer niet aan maar zet het wel even in de toevoegingen erbij in releasenotes." Nieuwe chat: `add_repo` werkte; repo stond op 0.17.2 (zip niet geüpload), dus 0.17.3 en 0.18.0 eerst opnieuw gebouwd volgens 6.4/6.12, daarna de stippellijn (6.5): gemiddelde zelfde weekdag 4 weken, bewaartermijn 7 → 29 dagen, endpoint `?ref=weeks`. Alles in changelog-versie 0.18.0 (stippellijn als derde regel), 0.17.3 eigen regel. 35 × ok, typechecks ok, screenshots (tour licht/nl + donker/pt, help donker/nl, instellingen, Alles uitgeklapt licht/nl, donker/pt, licht/en). Rechtstreeks naar `main` gepusht (commit 5557b31). De eerder geleverde zip is overbodig.
- **21 nov 2026, 17:05 — versie 0.18.0 (+ 0.17.3), eerste poging:** rondleiding, help via tandwielmenu, 0.17.3 volgen-knop. Help-knop paste niet in de kop; voorstel "Aa weghalen" afgewezen; Remco koos "tandwiel wordt menu". `add_repo` geweigerd ("Unauthorized Access"): niet gepusht, geleverd als zip; code verloren met de chat.
- **21 nov 2026, 16:45 — versie 0.17.2:** Remco: "Minor update. Als je 'eruit' vragen om af te strepen." Knop Afstrepen als gezien in de Eruit-melding (6.10). Bestaande teksten hergebruikt. Screenshot licht/nl bekeken; 33 × ok.
- **21 nov 2026, 16:30 — versie 0.17.1:** Remco: "Voeg toe niet meer vragen als minor update en geef advies hoe ingewikkeld het is om misbruik te voorkomen." Optie "Niet meer vragen" + schakelaar in Instellingen; advies over misbruik vastgelegd in 6.11. Screenshots: vraag (licht/nl), instellingen (licht/nl, donker/pt).
- **21 nov 2026, 16:20 — versie 0.17.0:** Remco: minigame die niet te duur is, vraag bij inchecken, naam en hiscores. Gebouwd: Ballonvlucht (6.11), gedeelde hiscores (migratie 0006, `/api/game/...`), 2 nieuwe tests (33 × ok), screenshot-scenario `game`. Keuzes zelf gemaakt en gemeld: soort spel, gedeelde lijst (niet alleen op het toestel), elke keer vragen.
- **21 nov 2026, 16:15 — versie 0.16.0:** Remco: "Lees handover en voeg Portugees toe." Portugees (pt-PT) als derde taal: woordenboek in `i18n.ts`, alle omschrijvingen/tips in `info.ts` (tuples nu `[nl, en, pt]`), alle changelog-versies. Twee labels ingekort na screenshots (afgekapt). 31 × ok, typechecks ok. Gekozen voor Europees Portugees zonder het te vragen; gemeld aan Remco.
- **21 nov 2026, 15:01 — versie 0.15.0 live:** Remco: "Probeer het opnieuw." Nieuwe chat: `add_repo` werkte nu. De lokale commit uit de vorige chat was weg, dus 0.15.0 opnieuw gebouwd volgens 6.10 en rechtstreeks naar `main` gepusht (commit f1f5bc0). 31 × ok, typechecks ok, screenshots licht/nl en donker/en bekeken. De eerder geleverde zip is daarmee overbodig.
- **21 nov 2026, ~14:55 — versie 0.15.0 (eerste poging):** gebouwd, maar niet gepusht: `add_repo` geweigerd ("Unauthorized Access"). Geleverd als zip; commit bestond alleen lokaal.
- **21 nov 2026, 14:40 — versie 0.14.1:** schakelaar met icoontjes en diepte; tweede rij met park + parkicoon in parkkleur in beide schermen (6.2). Screenshot-tool: nep-API heeft nu twee parken.
- **21 nov 2026, 14:25 — versie 0.14.0:** Overzicht → "Alles", Mijn programma → "Mijn dag" (Remco koos uit vier voorstellen); kleine schakelaar linksboven op dezelfde plek in beide schermen; parkknoppen, tabbladen en chips compacter. Op Remco's verzoek (14:14) ontwerpregels vastgelegd als framework-instructies (15.4).
- **21 nov 2026, 14:02:** Remco: meertaligheid is een framework feature; bij elke nieuwe app eerst vragen welke talen, alles meteen vertaald opslaan (15.3 punt 14).
- **21 nov 2026, 14:05 — versie 0.13.0:** Engelse taal (6.9): volgt de telefoontaal, terugval Engels, elke start opnieuw bepaald; schakelaar Auto/NL/EN in Instellingen. Alle teksten naar `i18n.ts`, omschrijvingen en changelog vertaald. Worker stuurt bij verwachte showtijden ook `basis` (taalloos); test uitgebreid (31 × ok). Screenshot-tool kreeg `PP_LANG` en scenario's `main`/`lang`.
- **21 nov 2026, 13:55 — versie 0.12.2:** wachttijdverloop bewaard op het toestel; grijs met tijdstip als niet actueel, vanzelf bijgewerkt bij weer bereik (6.5).
- **21 nov 2026, 13:25 — versie 0.12.1:** instellingenscherm compact (groepen, één regel per instelling, uitleg achter (i), koppelcode inklapbaar). Ontdekt dat Claude de app met Bun + Chrome kan bouwen en screenshotten: `tools/screenshot.sh` (zie 3).
- **21 nov 2026, 13:10 — versie 0.12.0:** kijkplek van shows zonder bronlocatie vastleggen door lang drukken, gedeeld voor alle gebruikers (6.8). Op Remco's aanvulling: altijd bevestigen met gps-nauwkeurigheid, bij een bestaande plek van beide. Migratie 0005, 3 nieuwe tests (31 × ok).
- **21 nov 2026, 12:20 — versie 0.11.5:** verschil (▲/▼) onder de single-rider-badge, rechts van de wachttijd.
- **21 nov 2026, 12:16 — versie 0.11.4:** wachttijd attracties groter (54 px), single rider in witte badge.
- **21 nov 2026, 12:12 — versie 0.11.3:** alles in Mijn programma lijnt verticaal uit (vaste strook voor single rider, gelijke breedte grote getallen).
- **21 nov 2026, 12:08 — versie 0.11.2:** single rider rechtsboven de wachttijd; delta op de basislijn van de wachttijd. Bevestigd: bron levert single-rider-getallen voor DLP.
- **21 nov 2026, 11:58 — versie 0.11.1:** single-rider-getal strakker onder de wachttijd (-7px).
- **21 nov 2026, 11:55 — versie 0.11.0:** single-rider-wachttijd klein onder de gewone wachttijd in Mijn programma, zonder label.
- **21 nov 2026, 11:45 — versie 0.10.1:** grafiek sluit aan op het live-getal (`withLiveTail`). Remco vroeg om een "minor update"; uitgevoerd als 0.10.1 (patch), zie 15.1.
- **21 nov 2026, 11:40:** Remco vraagt waarom de grafiek achterloopt op het getal; uitgelegd (cron elke 5 min), oplossing voorgesteld, niet gebouwd. Tijden in dit logboek gecorrigeerd naar de echte berichttijden.
- **21 nov 2026, 11:33 — versie 0.10.0:** Remco bevestigt 0.9.0. Nieuw: afgestreepte attracties/shows verbergen in Mijn programma (knop "Gezien").
- **21 nov 2026, 11:25 — versie 0.9.0:** single-rider-wachttijd in het uitklappen (en detailvenster); Worker levert `singleRiderWait`; test uitgebreid.
- **21 nov 2026, 11:22 — versie 0.8.0:** vegen in Mijn programma: links = afstrepen als gezien (bevestiging, per dag, per toestel), rechts = lopend navigeren via Apple Kaarten of Google Maps (zie 6.3b).
- **21 nov 2026, 11:03 — versie 0.7.1:** fout van 0.7.0 hersteld: de nieuwe kop "Shows ▾" gebruikte de bestaande CSS-klasse `.ptoggle` (de knop van de grote tijd/wachttijd in Mijn programma) en overschreef de opmaak daarvan. Nu `.pshows-toggle`. Les: zoek altijd eerst of een klassenaam al bestaat (`grep -n "\.naam" style.css main.ts`). Remco vroeg ook of afgelopen shows verdwijnen: nee (zie 6.3); voorstel gedaan, nog niet gebouwd.
- **21 nov 2026, 11:00 — versie 0.7.0:** shows inklappen in Mijn programma (onthouden); changelog in de app (Instellingen > Wat is er nieuw, `changelog.ts`).
- **21 nov 2026, 10:55:** Remco bevestigt updateknop-met-versie en zuinige locatie als framework features (15.3 punten 2 en 11).
- **21 nov 2026, 10:52 — versie 0.6.0:** locatie eenmalig per app-start (gps daarna uit, ↻ werkt bij); updateknop met versie in Instellingen; storingspagina-bug ("null") opgelost; strengere app-typecheck toegevoegd aan `tools/test-worker.sh` (vond 3 oude typefouten, alle opgelost).
- **21 nov 2026, 09:15:** Op verzoek van Remco: tien oude losse bestanden uit de repo-root verwijderd, `.gitignore` toegevoegd, `tools/` met worker-typecheck en 28 tests opnieuw opgebouwd (alles ok). App-code ongewijzigd, versie blijft 0.5.0.

*Einde van het overdrachtsdocument.*
