# Redesign-Brief — manu-web.de (manuwebv2)

> Vollständige Bestandsaufnahme dessen, was ein Redesign abdecken **muss**, plus Designrichtung
> auf Basis der Portfolio-Trend-Research (Stand September 2026).
> Ziel dieses Dokuments: Nichts Bestehendes geht beim Redesign verloren, und die Richtung ist
> vor dem ersten Pixel festgelegt.

---

## 1. Projekt-Steckbrief

| Aspekt | Ist-Zustand |
|---|---|
| Framework | Next.js 16.2 (App Router, RSC), React 19.2 |
| Styling | Tailwind CSS v4 (`@theme inline` in `globals.css`), `@tailwindcss/typography` |
| i18n | `next-intl` v4 — Locales `de` / `en`, Routing `/[locale]/…` |
| Content | MDX via `next-mdx-remote` + `gray-matter`, Blogposts in `content/blog/{de,en}` |
| Motion | Framer Motion 12, GSAP 3.13, Lenis 1.3 (Smooth Scroll) |
| 3D | three.js 0.176 + @react-three/fiber + drei + @react-spring/three |
| Icons / Fonts | lucide-react; Inter (`--font-inter`), Cal Sans (`--font-display`), JetBrains Mono |
| Hosting | Vercel (Analytics + Speed Insights aktiv) |
| Qualität | TS strict, ESLint 9, Prettier, `npm run ci` = type-check + lint:strict + format:check + build |

**Domain / Identität**

- Name: **Manuel Schmid** — „Fullstack Developer"
- Site: `https://manu-web.de` · Mail: `info@manu-web.de`
- GitHub: `github.com/manusmd` · LinkedIn: `linkedin.com/in/manusmd`
- Standort: Deutschland · Antwortzeit-Versprechen: „innerhalb von 24 Stunden"

---

## 2. Informationsarchitektur — muss vollständig erhalten bleiben

### 2.1 Routen

| Route | Inhalt |
|---|---|
| `/[locale]` | One-Pager: Hero → About → Projects → Blog-Preview → Contact |
| `/[locale]/projects/[slug]` | 4 eigenständige Scroll-Story-Seiten (Case Studies) |
| `/[locale]/blog` | Listing mit Suche, Tag-Filter, Artikelzähler |
| `/[locale]/blog/[slug]` | Artikel + `not-found` |

### 2.2 Globale Chrome

- **Header**: sticky, `pt-16` Offset, Nav-Dropdown mit **Preview-Cards** (Projekte mit Thumbnail + Subtitle, letzte 4 Blogposts mit Cover), Mobile-Menü, Language-Switcher, Theme-Strings (`darkMode`/`lightMode`) bereits vorhanden.
- **Footer**: Brand-Gradient-Wortmarke, Kurzbeschreibung, Social-Icons, Copyright, „Gebaut mit {technologies}".
- **Scroll-System**: `ScrollProgress` (global), `SectionScrollNav` (Dot-Navigation über `SECTION_IDS`), `HashScrollHandler` (Deep-Links auf Sections), `SmoothScroll` (Lenis).
- **Transitions**: `PageTransition`, `BlogTransition` + `BlogBubbleOverlay` (Bubble-Morph beim Öffnen eines Artikels), `NavigationTracker`.

### 2.3 Section-IDs (feature-flagged)

`home` · `about` · `projects` · `blog` · `contact` — `projects` hängt an `PROJECTS_SECTION_ENABLED` (`src/constants/features.ts`).

---

## 3. Inhalte, die im Redesign auftauchen müssen

### 3.1 Hero

- Greeting „Hey, ich bin" + Name + Rolle „Fullstack Entwickler"
- Beschreibung, 2 CTAs (Projekte / Kontakt), Social-Row (GitHub, LinkedIn, Mail)
- Scroll-Cue nach unten
- **Interaktiv**: Name ist Trigger (`data-name-trigger`) für das Bug-Hunt-Easter-Egg

### 3.2 About — Timeline mit 4 Stationen

| Zeitraum | Rolle | Firma | Skills |
|---|---|---|---|
| Nov 2023 – heute | Software Developer | SYNDIKAT7 GmbH, Appenweier · Remote | React, Spring Boot, UX & Struktur |
| Dez 2022 – Okt 2023 | Junior Software Developer | T-Systems onsite GmbH, Leinfelden-Echterdingen | Java, Spring Boot, Docker, Kubernetes |
| Feb 2022 – Jul 2022 | IT-Consultant (Development) | PRGH GmbH, Hamburg · Remote | HTML, CSS, JavaScript, React |
| Sep 2021 – Dez 2021 | Trainee Web Development | neue fische, Köln · Remote | Web-App, Capstone |

Jede Station hat **Highlights** (Bullet-Liste) und **Skill-Tags**.
Sonderfall erhalten: `experienceIsSecretProject()` — NDA-Einträge zeigen Badge „Geheim · NDA" und blenden Highlights/Skills/Ort aus.

### 3.3 Projekte — 4 Stück, jeweils mit vollem Case-Study-Scrollytelling

| Projekt | Subtitle | Stack | Status | Live | Szenen |
|---|---|---|---|---|---|
| **ApplyX** | Local-first Bewerbungs-Tracker | TypeScript, React, Fastify, PostgreSQL, Ollama, IMAP | completed | applyx.projects.manu-web.de + GitHub | 8 (Erfassen, Pipeline, Indeed-Problem, Signal, Dein Rechner, Anzeige, Ask, Assistent) |
| **FingerMatch** | Forensischer Minutien-Vergleich | Python, FastAPI, OpenCV, scikit-image, React | completed | fingermatch.projects.manu-web.de + GitHub | 7 (Enhancement, Skelett, Minutien, Singularpunkte, Vergleich, Grenzen, Cockpit) |
| **Feinwerk** | Datei-Werkzeuge, komplett im Browser | Next.js, TypeScript, pdf.js, pdf-lib, WebAssembly, Canvas | completed | feinwerk-tools.de | Scroll-Story |
| **afterhive** | All-in-One-App für Vereine | TypeScript, React, Fastify, Prisma, ZenStack, Better Auth | in-progress | afterhive.de + GitHub | 7 (Warum, Produkt-Tour, Beiträge, Anwesenheit, Website, Rollen, Ausprobieren) |

**Projekt-Datenmodell** (`src/types/project.ts`) kennt zusätzlich: `category`, `status`, `featured`, `priority`, `isApp`, `tags`, `technologies[]` (mit Kategorie frontend/backend/database/tools/cloud/testing), `startDate`, `lastUpdated`, `features[]`, `challenges[]`, `learnings[]`, `links[]`.
→ `challenges` / `learnings` / `features` sind **definiert, aber ungenutzt**. Im Redesign aktivieren (siehe §7).

**Projekt-Screenshots vorhanden**: afterhive (8 Screens), fingermatch (11 Pipeline-Bilder), applyx (Dashboard), feinwerk (Card).

### 3.4 Blog — 4 Artikel, zweisprachig

| Datum | Titel (DE) | Tags |
|---|---|---|
| 2026-07-09 | Cloud-KI vs. lokale KI: eine Datenschutz-Entscheidung | ki, llm, datenschutz, local-first, ollama |
| 2026-07-09 | Warum ich ApplyX gebaut habe | — |
| 2026-07-08 | Nach dem Vibe: Wo KI-Coding wirklich zusammenbricht | ki, coding, llm, produktivität, softwarequalität |
| 2025-05-25 | Vibe Coding — Programmieren mit KI-Vibes | — |

Alle Artikel sind **quellenbelegt** (METR, GitClear, DORA, Veracode, Stanford, Garante) und verlinken intern auf Projektseiten. Das ist ein starkes E-E-A-T-Signal und muss im Redesign prominenter werden.

**Blog-Features, die erhalten bleiben müssen**: Table of Contents (ein-/ausklappbar, Abschnittszähler), Reading Progress mit „{time} Min. übrig" und „🎉 Fertig gelesen!", Reading Time, Social Share, Related Posts, Callout-Komponente, CodeBlock mit Copy-Button und Syntax-Highlighting, Cover-Image-Fallback (Frontmatter → erstes Inline-Bild), Artikel-Footer („Hat dir der Artikel gefallen?").

### 3.5 Contact

Avatar (`/manu.png`), Name, Rolle, Kurzbeschreibung, primärer Mail-CTA, Antwortzeit-Hinweis, GitHub/LinkedIn/Standort-Row.
Form-Strings (`contact.form.*`) sind übersetzt, aber **kein Formular implementiert** — Entscheidung im Redesign nötig: Formular bauen oder Strings entfernen.

---

## 4. Design-System IST (Ausgangspunkt)

### 4.1 Tokens (`src/app/globals.css`, HSL-Tripel)

```
Dark (Default)                       Light (.light)
--background      219 20% 5%         0 0% 100%
--foreground      219 10% 95%        219 20% 10%
--card            219 20% 7%         0 0% 100%
--primary         219 100% 60%       219 100% 50%
--muted           219 20% 10%        219 20% 96%
--muted-foreground 219 10% 65%       219 20% 40%
--border/--input  219 20% 15%        219 20% 90%
--radius          0.75rem
```

Akzente: `--accent-blue 213 94% 68%` · `--accent-violet 261 83% 58%` · `--accent-green 142 76% 36%`

### 4.2 Utilities, auf die Komponenten aufbauen

`.text-gradient` (blue→violet), `.glass` (bg/0.8 + blur(12px)), `.glow-blue/.glow-violet/.glow-green`, `.animate-float`, `.animate-glow`, `.animate-shimmer`, `.animate-fade-in-up`, Custom Scrollbar.

### 4.3 Per-Projekt-Retinting (starkes Konzept — beibehalten!)

Jede Case-Study-Seite färbt `--primary` um, sodass die Seite wie die App aussieht:

- `.fingermatch-detail` → forensisches Teal (`172 66% 50%`)
- `.afterhive-detail` → Liquid Violet (`258 90% 66%`)
- ApplyX bringt eigene Token-Datei mit (Canvas `#0a0e14`, Indigo `#4f7cff`, Status-Palette applied/review/interview/offer/rejected/ghosted)

### 4.4 Typografie

Inter (Body) · Cal Sans (`font-display`, Headlines) · JetBrains Mono (Code).
Hero nutzt `text-6xl`/`lg:text-8xl`, About-Headline bis `lg:text-7xl`.

---

## 5. Features & Interaktionen, die nicht verloren gehen dürfen

### 5.1 Easter-Egg-System (vollständig übersetzt, mit Persistenz)

| Trigger | Wirkung |
|---|---|
| Taste `D` | Developer-Mode: CSS-Inspector-Tooltip beim Hovern + Indicator „DEV_MODUS" |
| Taste `C` | Konfetti-Explosion |
| Taste `R` | Alle Easter Eggs zurücksetzen |
| Taste `A` | Easter-Egg-Guide-Overlay (Shortcuts, Maus-Aktionen, Spiele, Profi-Tipps) |
| Dreifachklick | Schwebende Herzen |
| Logo 10× klicken | Goldenes Konfetti + Zwischen-Hint ab Klick n |
| Name im Hero klicken | **Bug Hunt** startet (10 Bugs: common/rare/legendary, 10/25/50 Punkte, Fortschritt persistiert) |
| Blogartikel zu Ende lesen | Schaltet **Portfolio Snake** frei (Tech-Stack-Icons sammeln, Pfeiltasten/Swipe) |
| Konami-Code | Snake-Spiel-Freischaltung mit eigenem Notification-Flow |

Dazu: `NotificationSystem` (temporary/persistent, Icon, Actions), `PersistentGameButton`, `FirstBlogNotification`.

### 5.2 Performance- & A11y-Mechanik

- `use3DSceneReady` + `LoadingScreen` mit Fortschrittsanzeige (gated die Hero-Darstellung)
- `prefers-reduced-motion` wird **überall** respektiert (alle Keyframes, GSAP-Hero-Reveals, Scanline-Animationen)
- `@media (scripting: none)` Fallbacks für GSAP-versteckte Hero-Elemente
- `useMediaQuery` für Mobile-Reduktion (weniger Floating Dots, kleinere 3D-Scales, Spotlight aus)
- Code-Splitting: About/Projects/Contact via `next/dynamic`, SSR erhalten
- Safe-Area-Tokens für Notch-Geräte

### 5.3 SEO

Metadata-Template, Keywords, OpenGraph (`/manu.png`, 1200×630), Twitter Card, `metadataBase`, hreflang-Alternates (`en-US`/`de-DE`), `sitemap.ts`, `robots.txt`, `site.webmanifest`, Icons.

---

## 6. Schwachstellen im Ist-Zustand (Redesign-Anlass)

### 6.1 Technisch / Performance

1. **Hero-3D blockiert den Erstkontakt.** Drei `Blob3D`-Meshes via three.js + R3F, dahinter ein `LoadingScreen`, das die Hero-Inhalte verdeckt, bis alle drei Spheres gemeldet haben (`minLoadTime: 800ms`). WebGL-Szenen kosten typisch 800 kB–2 MB JS — genau das, was 2026 in Portfolio-Reviews als Performance-Risiko gilt. Ein Portfolio, dessen erste Handlung ein Ladebildschirm ist, verschenkt den wichtigsten Moment.
2. **Glas- und Blur-Flächen großflächig** (`.glass`, `backdrop-blur-xl` in Contact/Header). `backdrop-filter` kostet real messbar FPS, besonders auf Android.
3. **Doppelte Animations-Stacks**: Framer Motion **und** GSAP **und** Lenis **und** eigene CSS-Keyframes. Viel davon lässt sich 2026 durch native CSS Scroll-driven Animations + View Transitions ersetzen.
4. **`userScalable: false` + `maximumScale: 1`** im Viewport — verhindert Zoom, klares A11y-Problem (WCAG 1.4.4).

### 6.2 Inhaltlich / Positionierung

5. **Austauschbare Hero-Copy**: „coole User Experiences und innovative Technologien" / „außergewöhnliche digitale Erlebnisse" / „Leidenschaftlich für außergewöhnliche digitale Erlebnisse" — sagt nichts, was 10.000 andere Portfolios nicht auch sagen. Das eigentliche Profil (local-first, Datenschutz-getriebene Architektur, klassische CV statt Blackbox-ML, echte laufende Produkte) steht nirgends oben.
6. **Ungenutzte Case-Study-Felder**: `challenges`, `learnings`, `features` sind typisiert, aber leer. Genau diese Felder sind das, was in Hiring-Reviews zählt.
7. **Blog ist unterverkauft.** Vier substanzielle, quellenbelegte Artikel — im One-Pager nur eine Preview-Kachel.
8. **Kein Theme-Toggle sichtbar**, obwohl Light-Tokens und Strings existieren.
9. **Kontaktformular-Strings ohne Formular.**

### 6.3 Optik

10. **Blau-Violett-Gradient + Glow + Floating Dots + Blob-Hintergrund** ist der 2021/22-Portfolio-Standard. Der Look widerspricht dem, was die Projekte erzählen (präzise, instrumentenhafte, datennahe Software).
11. Die Case-Study-Seiten sind gestalterisch deutlich stärker als die Startseite — die Startseite fällt hinter das eigene Niveau zurück.

### 6.4 Rechtlich / Hygiene

12. **Kein Impressum, keine Datenschutzerklärung.** Bei einer Site unter eigener Domain mit Anbahnung beruflicher Kontakte und aktivem Vercel Analytics ist beides in Deutschland erforderlich (Impressumspflicht DDG, Informationspflicht DSGVO Art. 13). **Muss ins Redesign.**
13. `verification.google: 'your-google-verification-code'` — Platzhalter steht live im Head.
14. README ist noch das unveränderte `create-next-app`-Template.

---

## 7. Designrichtung für das Redesign

Basis: Trend-Research Portfolio-/Webdesign Stand September 2026 (siehe §9).

### 7.1 Leitidee

> **„Instrument, nicht Showreel."**
> Manuels Projekte sind alle Varianten desselben Gedankens: *Daten bleiben da, wo sie hingehören, und was gezählt wird, zählt deterministischer Code.* Die Oberfläche soll wie ein präzises Werkzeug wirken — messend, beschriftet, ruhig — nicht wie eine Agentur-Demo. Das ist gleichzeitig der stärkste Differenzierer gegenüber dem generischen Gradient-Portfolio.

### 7.2 Konkrete Richtungsentscheidungen

| Bereich | Entscheidung |
|---|---|
| **Layout** | Bento-Grid als Startseiten-Basis. Kacheln unterschiedlicher Gewichtung: großes Projekt-Feature, kompakte Stat-/Fakten-Kacheln, Blog-Kachel, „Jetzt"-Kachel, Kontakt-Kachel. Hover expandiert (Active Grid), statt nur zu verlinken. |
| **Typografie** | Exaggerated Hierarchy: sehr große Display-Headline gegen kleine Monospace-Meta-Labels. Monospace übernimmt alle Metadaten (Datum, Stack, Status, Zahlen, Eyebrows) — das ist der „Instrument"-Effekt und gleichzeitig der aktuelle Premium-Look. |
| **Farbe** | Dark bleibt Default, aber **weg vom Blau-Violett-Gradient**. Ein einzelner, kühler Signalakzent + neutrale Graustufen; Farbe wird bedeutungstragend (Status, Datenpunkte), nicht dekorativ. Per-Projekt-Retinting bleibt — das ist die beste Idee im Bestand. |
| **Motion** | Native CSS Scroll-driven Animations + View Transitions als Default. GSAP nur noch dort, wo die Case-Study-Scrollytelling-Szenen es wirklich brauchen. Framer Motion auf ein Minimum reduzieren. Lenis kritisch prüfen (nativer Scroll ist oft besser). |
| **Hero** | Kein WebGL-Blob, kein blockierender Ladebildschirm. Erster Eindruck ist sofort lesbar: wer, was, Beleg. Falls Bewegung im Hero: CSS/SVG, unter 20 kB. |
| **Glas** | `.glass` deutlich reduzieren — Kanten und Flächenkontrast statt Blur-Schichten. |
| **Beleg statt Behauptung** | Jede Projektkachel führt einen harten Fakt: „local-first, 0 Byte verlassen den Rechner", „klassische CV-Pipeline, kein Modell-Blackbox", „6 Tools, 0 Uploads", „5 Rollen, mandantenfähig". |
| **Case Studies** | `challenges` + `learnings` aktivieren. Struktur pro Projekt: Problem → Ansatz → Hürde → Ergebnis. Bestehende Scroll-Szenen bleiben als „Deep Dive" darunter. |
| **Blog** | Vom Anhängsel zur zweiten Säule. Eigene Bento-Kachel mit Quellen-Signal („belegt mit METR, GitClear, DORA, Veracode"). |
| **AI-Readability** | Schema.org JSON-LD (Person, BlogPosting, SoftwareApplication), `llms.txt`, saubere strukturierte Daten — damit das Portfolio in KI-vermittelter Suche zitierfähig ist. |

### 7.3 Was bewusst bleibt

- Zweisprachigkeit **vollständig** (jedes neue Label über `next-intl`, kein Text hardcoded)
- Easter-Egg-System komplett (es ist Persönlichkeit und passt zur Zielgruppe)
- Per-Projekt-Retinting
- Dot-Section-Navigation, Reading Progress, TOC, Blog-Bubble-Transition
- `prefers-reduced-motion`-Disziplin

---

## 8. Nicht verhandelbare Constraints fürs Redesign

1. **Jeder sichtbare String** kommt aus `src/messages/{de,en}.json` — keine hardcodierten Texte.
2. **Tokens sind Single Source of Truth** (`globals.css @theme`), keine Hex-Werte in Komponenten außer in den bewussten Projekt-Token-Dateien.
3. **Dark ist Default**, Light muss vollständig funktionieren (Tokens existieren bereits).
4. `prefers-reduced-motion: reduce` schaltet jede Animation ab — ohne Inhaltsverlust.
5. **Performance-Budget**: Startseite ohne blockierenden Loader, JS für die Hero-Darstellung minimal, keine WebGL-Abhängigkeit above the fold.
6. **A11y**: Zoom erlauben (`userScalable` raus), Fokus sichtbar, Kontraste AA, semantische Heading-Hierarchie, `aria-label` für Icon-Links (bereits gut gepflegt).
7. **Responsive** ab 375 px, Safe-Area-Tokens beibehalten.
8. `npm run ci` muss grün bleiben (type-check, lint:strict, format:check, build).
9. **Impressum + Datenschutzerklärung** werden Teil der Seitenstruktur (Footer-Links, eigene Routen, zweisprachig).

---

## 9. Research-Grundlage (September 2026)

- **Bento-Grid** ist Portfolio-Standard geworden; Weiterentwicklung „Active Grid" (Hover expandiert Inhalt).
- **Neo-Serif/Display + Monospace-Pairing** und extreme Typo-Hierarchie sind der aktuelle Premium-Look.
- **Dark Mode als Default**, über Design-Tokens statt Invertierung.
- **CSS Scroll-driven Animations sind Baseline** (~85 % Support seit Safari 26); zusammen mit der View Transitions API ersetzen sie den Großteil dessen, wofür GSAP/Framer Motion eingesetzt wurde.
- **Rückläufig**: WebGL-Hero-Szenen (JS-Last), Glassmorphism (FPS-Kosten), Kinetic Typography (A11y/CWV-Konflikte).
- **Neu**: AI-Readability-Layer (Schema, strukturierte Daten, `llms.txt`); AI-Chat-Interfaces als Portfolio-Navigation (noch Differenzierer, kippt schnell ins Generische).
- **Hiring-Realität**: 3–5 polierte Projekte schlagen viele oberflächliche; Live-Demo + Repo + Stack + Impact; Case-Study-Tiefe (Problem → Ansatz → Hürde → Ergebnis) wird höher bewertet als Animationsaufwand.

---

## 10. Prompt für Claude (visueller Redesign-Build)

> Diesen Block vollständig kopieren und an Claude geben. Er ist absichtlich selbsttragend —
> Claude braucht das Repo dafür nicht.

```text
Du baust den visuellen Redesign-Entwurf für das Entwickler-Portfolio von Manuel Schmid
(manu-web.de). Liefere eine einzelne, vollständige HTML-Seite mit inline CSS und minimalem
JS — ein visueller Prototyp, kein Next.js-Code. Sie soll so fertig aussehen, dass man sie
1:1 in Komponenten übersetzen kann.

## Wer das ist
Manuel Schmid, Fullstack Developer aus Deutschland. Seine Arbeit hat eine klare These:
Daten bleiben da, wo sie hingehören, und was gezählt wird, zählt deterministischer Code —
nicht ein Sprachmodell. Er baut echte, laufende Produkte, keine Tutorial-Klone.
Kontakt: info@manu-web.de · github.com/manusmd · linkedin.com/in/manusmd

## Leitidee der Gestaltung
"Instrument, nicht Showreel." Die Seite soll wirken wie ein präzises Messgerät:
ruhig, beschriftet, datennah. Kein Agentur-Showreel, kein Gradient-Glow-Portfolio.
Das Gegenteil des generischen Blau-Violett-Portfolios von 2021.

## Designsystem (verbindlich)
- Dark Mode ist der Default, Light Mode muss ebenfalls vollständig definiert sein.
  Alle Farben als CSS-Custom-Properties auf :root, Light-Variante über
  [data-theme="light"] UND @media (prefers-color-scheme) — Toggle sichtbar einbauen.
- Dunkler Grund: sehr dunkles, leicht kühles Neutral (nicht reines Schwarz).
- EIN Signalakzent, kühl, sparsam eingesetzt. Kein Blau-nach-Violett-Verlauf,
  kein Glow, keine Neon-Effekte. Farbe darf Bedeutung tragen (Status, Datenpunkte),
  nicht Dekoration sein.
- Typografie: große Display-Headline (geometrische Sans, fett, eng) gegen kleine
  Monospace-Labels. ALLE Metadaten in Monospace, uppercase, weit gesperrt:
  Datum, Stack, Status, Nummerierung, Eyebrows. Das ist der Kerneffekt — nicht sparen.
- Radius ca. 0.75rem, feine 1px-Kanten statt Schatten. Backdrop-Blur nur minimal.
- Reichlich Weißraum, klare Spaltenordnung, sichtbare Rasterlinien erlaubt.

## Struktur der Seite (in dieser Reihenfolge)

1) HEADER
   Wortmarke links, Nav (Über mich · Projekte · Blog · Kontakt), Sprachumschalter DE/EN,
   Theme-Toggle. Sticky, dezent.

2) HERO — kein Ladebildschirm, kein 3D, sofort lesbar
   "Hey, ich bin Manuel Schmid" + Rolle "Fullstack Developer".
   Ein Satz, der wirklich etwas sagt (nicht "außergewöhnliche digitale Erlebnisse"),
   sinngemäß: baut local-first Anwendungen, bei denen Daten das Gerät nicht verlassen.
   Zwei CTAs (Projekte ansehen / Kontakt), Social-Row.
   Darunter eine schmale Monospace-Statusleiste mit harten Fakten, z.B.:
   4 LAUFENDE PRODUKTE · 4 BELEGTE ARTIKEL · SEIT 2021 IM FELD · STANDORT DEUTSCHLAND
   Bewegung falls überhaupt: CSS/SVG, subtil, unter 20kB.

3) PROJEKTE als Bento-Grid — das Herzstück
   Vier Kacheln unterschiedlicher Größe, jede mit: Monospace-Eyebrow (Status + Jahr),
   Titel, Subtitle, EIN harter Beleg-Fakt, Stack-Tags in Monospace, Links (Live / Code).
   Auf Hover expandiert die Kachel und zeigt zusätzlich "Problem / Hürde / Ergebnis"
   in je einem Satz (Active Grid). Baue das wirklich funktionsfähig.

   - ApplyX — "Local-first Bewerbungs-Tracker" (groß, Feature-Kachel)
     Liest dein Postfach per IMAP, klassifiziert mit lokalem Ollama-Modell.
     Beleg: keine Cloud-KI, kein OAuth, kein Forwarding — nichts verlässt den Rechner.
     Hürde: ein 7B-Modell verrechnet sich beim Zählen — also zählt Code, das Modell
     formuliert nur. Stack: TypeScript · React · Fastify · PostgreSQL · Ollama · IMAP
     Status: FERTIG. Live + GitHub.
   - FingerMatch — "Forensischer Minutien-Vergleich"
     Klassische CV-Pipeline: Gabor-Verstärkung, Skelettierung, Crossing-Number-Minutien,
     Poincaré-Singularpunkte, RANSAC-Matcher. Beleg: echte Mathematik, keine
     Modell-Blackbox — jeder Schritt sichtbar. Stack: Python · FastAPI · OpenCV ·
     scikit-image · React. Status: FERTIG. Live + GitHub.
   - Feinwerk — "Datei-Werkzeuge, komplett im Browser"
     Sechs Tools: HEIC→JPG, PDF verkleinern & zusammenfügen, Bilder komprimieren &
     skalieren, QR-Code, Passwort. Beleg: kein Upload, kein Konto — Verarbeitung
     läuft per WebAssembly/Canvas lokal. Stack: Next.js · TypeScript · pdf.js ·
     WebAssembly · Canvas. Status: FERTIG. Live.
   - afterhive — "Die All-in-One-App für Vereine"
     Mitglieder, Beiträge, Kalender, Anwesenheit, Kommunikation und eine per Klick
     veröffentlichbare Vereins-Website. Beleg: fünf Rollen, mandantenfähig,
     self-hostbar. Stack: TypeScript · React · Fastify · Prisma · ZenStack ·
     Better Auth. Status: IN ARBEIT. Live + GitHub.

4) ÜBER MICH — Timeline, vier Stationen
   Monospace-Datumsspalte links, Inhalt rechts, durchgehende feine Linie.
   - Nov 2023 – heute · Software Developer · SYNDIKAT7 GmbH, Appenweier · Remote
     React, Spring Boot, UX & Struktur. Frontend-Features für Großkunden;
     Automotive-Dashboard und digitale Aktenverwaltung.
   - Dez 2022 – Okt 2023 · Junior Software Developer · T-Systems onsite GmbH
     Java, Spring Boot, Docker, Kubernetes. Remote-Docker-Service für Mitarbeitende.
   - Feb 2022 – Jul 2022 · IT-Consultant Development · PRGH GmbH, Hamburg · Remote
     HTML, CSS, JavaScript, React. Coaching von Programmiereinsteigern.
   - Sep 2021 – Dez 2021 · Trainee Web Development · neue fische, Köln · Remote
     540 Stunden Praxis, eigene Web-App als Abschlussprojekt.
   Sieh einen Sonderzustand vor: NDA-Einträge zeigen nur ein Monospace-Badge
   "GEHEIM · NDA" und keine Details.

5) SCHREIBEN — Blog als zweite Säule, nicht als Anhängsel
   Vier Artikel als Liste/Kacheln mit Monospace-Datum und Tags:
   - 09.07.2026 — "Cloud-KI vs. lokale KI: eine Datenschutz-Entscheidung, nicht nur
     eine Kostenfrage" · ki, datenschutz, local-first, ollama
   - 09.07.2026 — "Warum ich ApplyX gebaut habe: ein Local-first Bewerbungs-Tracker"
   - 08.07.2026 — "Nach dem Vibe: Wo KI-Coding wirklich zusammenbricht" ·
     ki, coding, produktivität, softwarequalität
   - 25.05.2025 — "Vibe Coding — Programmieren mit KI-Vibes"
   Setze ein sichtbares Qualitätssignal: diese Artikel sind quellenbelegt
   (METR, GitClear, DORA, Veracode, Stanford). Mach das als Monospace-Zeile sichtbar.

6) KONTAKT
   Avatar-Platzhalter, Name, Rolle, primärer Mail-CTA (info@manu-web.de),
   Hinweis "Antwortet normalerweise innerhalb von 24 Stunden",
   GitHub/LinkedIn/Standort-Zeile.

7) FOOTER
   Wortmarke, Copyright, Social — und Links auf Impressum und Datenschutz
   (als Platzhalter-Links, aber sichtbar vorhanden).

## Interaktion
- Scroll-Reveals ausschließlich über native CSS Scroll-driven Animations
  (animation-timeline: view()) mit sauberem Fallback — KEIN GSAP, KEIN Framer Motion,
  keine Animationsbibliothek.
- Bento-Hover-Expansion funktionsfähig.
- Theme-Toggle funktionsfähig.
- Alles unter @media (prefers-reduced-motion: reduce) abschaltbar, ohne dass
  Inhalt verschwindet.

## Harte Regeln
- Keine WebGL-/3D-Elemente, kein Ladebildschirm, kein Glow, keine Floating Particles,
  kein Blau-nach-Violett-Gradient — das ist genau der Look, den wir verlassen.
- Zoom muss erlaubt bleiben (kein user-scalable=no).
- Funktioniert ab 375px Breite ohne horizontales Scrollen, 16px Seitenrand.
- Kontraste mindestens AA, sichtbarer Fokus-Ring, semantisch korrekte
  Heading-Hierarchie (genau ein h1).
- Deutsch als Sprache der Oberfläche.
- Keine externen Bilder. Platzhalter als CSS/SVG-Flächen mit Monospace-Label.
- Schriften: nur von Google Fonts, oder System-Stacks.

Lege besonderen Wert auf: die Monospace-Meta-Ebene, den Größenkontrast zwischen
Display-Headline und Kleintext, und darauf, dass das Bento-Grid nicht nach
Standard-Template aussieht, sondern nach Instrumententafel.
```

### 10.1 Nach dem ersten Wurf

Mögliche Folge-Prompts an dieselbe Session:

1. „Gib mir dieselbe Seite als Light-Mode-Variante, Seite an Seite vergleichbar."
2. „Baue die Case-Study-Seite für ApplyX im selben System — 8 Scroll-Szenen, Problem→Ansatz→Hürde→Ergebnis oben, Deep-Dive darunter."
3. „Baue die Blog-Artikelseite: TOC, Reading Progress, Callouts, Code-Block mit Copy-Button."
4. „Zeig mir die Bento-Kachel-Komponente isoliert in allen vier Zuständen (ruhend, hover-expandiert, in Arbeit, archiviert)."

---

*Erstellt am 20.09.2026 · Grundlage: vollständige Repo-Analyse + Portfolio-Trend-Research September 2026*
