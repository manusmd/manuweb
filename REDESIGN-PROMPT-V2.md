# Claude-Design-Prompt V2 — Portfolio Manuel Schmid

> Ersetzt Abschnitt 10 aus [REDESIGN-BRIEF.md](REDESIGN-BRIEF.md).
> V1 ist gescheitert an: Bildverbot (→ Schraffur-Platzhalter), Monospace-Überdosis
> (→ Admin-Panel-Look), Richtung nur über Verbote definiert (→ flach), JS-Responsive.
> V2 korrigiert alle vier und liefert feste Zahlenwerte statt Adjektive.

---

```text
Du baust einen vollständigen visuellen Redesign-Entwurf für das Entwickler-Portfolio von
Manuel Schmid (manu-web.de). Liefere EINE HTML-Datei mit EINEM <style>-Block im <head>.

WICHTIG ZUR CODE-FORM: Arbeite mit CSS-Klassen in diesem einen Stylesheet. Schreibe KEINE
style="..."-Attribute an die Elemente. Der Entwurf wird später nach React/Tailwind portiert —
ein Stylesheet mit benannten Klassen und Custom Properties ist portierbar, tausend
Inline-Styles sind es nicht. Layout ausschließlich über CSS Media Queries, niemals über
JavaScript, das window.innerWidth liest.

═══════════════════════════════════════════════════════════════════
1. WER DAS IST UND WAS DIE SEITE BEHAUPTEN SOLL
═══════════════════════════════════════════════════════════════════

Manuel Schmid, Fullstack Developer, Deutschland.
info@manu-web.de · github.com/manusmd · linkedin.com/in/manusmd

Seine vier Projekte sagen alle dasselbe: Daten bleiben auf dem Gerät, und was gezählt
wird, zählt deterministischer Code — nicht ein Sprachmodell. Er baut laufende Produkte,
keine Übungsklone.

Gestalterische Leitidee: MESSGERÄT, NICHT SHOWREEL.
Die Referenzen sind Laborinstrumente und technische Messtechnik — Braun, Teenage
Engineering, Oszilloskop-Frontplatten: präzise, beschriftet, mit klarem Signalfarbton auf
neutralem Korpus. NICHT: Agentur-Showreel, Startup-Landingpage, Glassmorphism-Dashboard.

═══════════════════════════════════════════════════════════════════
2. WOHER DIE VISUELLE DICHTE KOMMT — LIES DAS ZUERST
═══════════════════════════════════════════════════════════════════

Ein früherer Entwurf ist daran gescheitert, dass er nur wusste, was er NICHT sein darf,
und deshalb flach und leer wirkte. Diese vier Quellen erzeugen hier die Dichte. Nutze
sie alle:

(a) ECHTE INTERFACE-MOCKS. Jedes Projekt bekommt eine detaillierte Abbildung seiner
    tatsächlichen Oberfläche, gebaut als Inline-SVG bzw. HTML/CSS. Keine grauen Kästen,
    keine Schraffur-Platzhalter, keine "Bild folgt"-Labels. Die genauen Inhalte dieser
    Mocks stehen in Abschnitt 7 — halte dich daran, das sind echte Daten.
(b) GRÖSSENKONTRAST. Display-Headlines bis 112px direkt neben 11px-Meta. Der Sprung
    selbst ist das Gestaltungsmittel.
(c) ECHTE FARBE. Ein kräftiger Signalton, an wenigen Stellen mit voller Sättigung
    eingesetzt — Buttons, Statuspunkte, Zahlen, Diagrammlinien. Zusätzlich trägt jede
    Projektkachel den Eigenton ihrer App (Abschnitt 7).
(d) ECHTE EBENEN. Korpus, angehobene Fläche, Karte mit Schatten — drei klar
    unterscheidbare Tiefenstufen, nicht fünf fast identische Grautöne.

═══════════════════════════════════════════════════════════════════
3. FARBSYSTEM — EXAKTE WERTE, NICHT INTERPRETIEREN
═══════════════════════════════════════════════════════════════════

Alles als Custom Properties auf :root. Dark ist Default.

DARK (:root)
  --canvas:        oklch(0.148 0.013 252)
  --surface:       oklch(0.196 0.015 252)
  --surface-up:    oklch(0.243 0.017 252)
  --hairline:      oklch(0.318 0.016 252)
  --hairline-soft: oklch(0.256 0.013 252)
  --ink:           oklch(0.972 0.005 252)
  --ink-2:         oklch(0.775 0.013 252)
  --ink-3:         oklch(0.610 0.015 252)
  --signal:        oklch(0.780 0.165 68)     /* warmes Signal-Amber */
  --signal-ink:    oklch(0.200 0.050 68)     /* Text AUF Signal */
  --signal-soft:   oklch(0.780 0.165 68 / 0.14)
  --shadow-card:   0 1px 0 rgb(255 255 255 / 0.045) inset,
                   0 28px 64px -44px rgb(0 0 0 / 0.85)

LIGHT ([data-theme="light"]) — eigenständig entworfen, NICHT invertiert
  --canvas:        oklch(0.968 0.004 252)
  --surface:       oklch(0.995 0.002 252)
  --surface-up:    oklch(0.930 0.006 252)
  --hairline:      oklch(0.845 0.010 252)
  --hairline-soft: oklch(0.900 0.007 252)
  --ink:           oklch(0.205 0.014 252)
  --ink-2:         oklch(0.415 0.016 252)
  --ink-3:         oklch(0.520 0.016 252)
  --signal:        oklch(0.560 0.150 52)
  --signal-ink:    oklch(0.990 0.010 52)
  --signal-soft:   oklch(0.560 0.150 52 / 0.12)
  --shadow-card:   0 1px 2px rgb(0 0 0 / 0.05), 0 18px 40px -32px rgb(0 0 0 / 0.30)

Spiegle den Light-Block zusätzlich unter
@media (prefers-color-scheme: light) { :root:not([data-theme="dark"]):not([data-theme="light"]) { … } }

Warmes Amber auf kühlem Blaugrau ist die Kernentscheidung: Es ist ein Messgeräte-Signalton
und unterscheidet sich klar vom Blau-Violett der jetzigen Seite. Erzeuge am Ende der Datei
zusätzlich einen auskommentierten Alternativ-Block mit
--signal: oklch(0.800 0.140 196) (forensisches Teal), damit beide vergleichbar sind.

═══════════════════════════════════════════════════════════════════
4. TYPOGRAFIE — EXAKTE SKALA
═══════════════════════════════════════════════════════════════════

Schriften (Google Fonts):
  Display + UI: "Archivo", Fallback system-ui, sans-serif
  Mono:         "JetBrains Mono", ui-monospace, monospace

Skala:
  .t-display  clamp(44px, 9.5vw, 112px) / 0.88 / -0.04em / 800
  .t-h2       clamp(30px, 5vw, 56px)    / 1.02 / -0.035em / 800
  .t-h3       clamp(21px, 2.9vw, 32px)  / 1.12 / -0.025em / 700
  .t-lead     clamp(18px, 2.1vw, 24px)  / 1.52 / -0.01em / 400 / Farbe ink-2
  .t-body     17px / 1.65 / 400 / Farbe ink-2
  .t-small    15px / 1.55 / 400 / Farbe ink-2
  .t-mono     12px / 1.3 / 0.13em / 500 / uppercase
  .t-mono-lg  15px / 1.2 / 0.06em / 700  (nur für Zahlen in der Kennzahlenleiste)

Zeilenlänge: Fließtext maximal 68ch, Lead maximal 58ch.

─── MONOSPACE-REGEL, STRIKT EINHALTEN ───
Der Vorgängerentwurf hat Monospace für alles benutzt und sah dadurch aus wie ein
Admin-Panel. Monospace ist hier Gewürz, nicht Grundierung. Höchstens etwa 15 % des
sichtbaren Textes.

  ERLAUBT (nur hier):
    · Abschnittsnummern 01–05
    · Status-Badges ("Fertig", "In Arbeit")
    · Datumsangaben
    · Stack-Chips
    · Zahlen in der Kennzahlenleiste
    · Projektindizes (P—01) und Artikelindizes (A—01)
    · die Eyebrow-Zeile über der Hero-Headline
    · Beschriftungen INNERHALB der Interface-Mocks

  VERBOTEN (immer normale Sans):
    · Navigation
    · sämtliche Buttons und CTAs
    · alle Überschriften
    · Fließtext, Lead, Beschreibungen
    · Firmen-, Orts- und Rollennamen in der Timeline
    · Kontaktdaten und E-Mail-Adresse als sichtbarer Text
    · Footer-Links
    · die Labels "Problem / Hürde / Ergebnis" in den aufgeklappten Kacheln

Uppercase + Sperrung nur bei .t-mono. Niemals bei Fließtext, niemals bei Buttons.

═══════════════════════════════════════════════════════════════════
5. RASTER, ABSTÄNDE, FORM
═══════════════════════════════════════════════════════════════════

Container: max-width 1200px, Seitenrand clamp(16px, 4vw, 40px).
Abstandsskala (nur diese Werte): 4 8 12 16 24 32 48 64 96 128.
Sektionsabstand vertikal: clamp(80px, 11vw, 160px). Zwischen Sektionen eine 1px
--hairline-soft Linie über die volle Breite, nicht nur über den Container.
Radien: Karten 16px, Chips/kleine Elemente 10px, Pills 999px.
Breakpoints: 640px, 900px, 1200px. Ausschließlich CSS.

Ebenenregel:
  --canvas    = Seitengrund
  --surface   = Kacheln, Karten (mit 1px --hairline)
  --surface-up = Elemente INNERHALB einer Karte, Mock-Hintergründe
  --shadow-card nur auf Projektkacheln und der Kontaktkarte, sonst nirgends.

═══════════════════════════════════════════════════════════════════
6. SEITENAUFBAU
═══════════════════════════════════════════════════════════════════

──── HEADER ────
Sticky, 64px hoch, --canvas mit 84 % Deckkraft, backdrop-filter: blur(10px),
unten 1px --hairline-soft.
Links Wortmarke "MS." (Sans, 700, Punkt in --signal).
Rechts Navigation in Sans, 14px, --ink-2: Über mich · Projekte · Schreiben · Kontakt.
Danach zwei Steuerelemente: DE/EN-Umschalter (Segmented Control, DE aktiv) und
Theme-Toggle mit Sonne/Mond-Icon als Inline-SVG.
Der DE/EN-Umschalter ist im Entwurf rein visuell — die ganze Seite ist deutsch. Baue
KEINEN State, der beim Klick nichts sichtbar verändert.
Der Theme-Toggle muss echt funktionieren (data-theme auf <html>, in localStorage gemerkt,
in try/catch gekapselt).
Unter 900px: Navigation ausblenden, stattdessen ein Hamburger-Button, der ein
Vollbild-Overlay-Menü öffnet. Rein mit CSS + einem <details> oder einem minimalen
Klick-Handler.

──── 1 · HERO ────
Voller Container, großzügig, kein Ladebildschirm, keine 3D-Szene.

  Eyebrow (.t-mono, --signal): "Fullstack Developer · Deutschland · seit 2021"
  H1 (.t-display, genau ein h1 auf der Seite):
      Hey, ich bin
      Manuel Schmid.
    Der Punkt in --signal. "Manuel Schmid" bekommt eine dezente Hover-Affordanz
    (Unterstreichung wächst von links) — auf der echten Seite startet ein Klick hier
    ein verstecktes Spiel, die Andeutung soll sichtbar sein.
  Lead (.t-lead, max 58ch):
    "Ich baue local-first Anwendungen, bei denen die Daten das Gerät nicht verlassen —
     und in denen gezählt wird, was Code zählen kann. Ein Sprachmodell formuliert,
     es rechnet nicht."
  Buttons (Sans, 15px, 600, Radius 12px, Höhe 48px):
    primär "Projekte ansehen" → --signal Fläche, --signal-ink Text
    sekundär "Kontakt" → transparent, 1px --hairline
  Darunter drei Textlinks in Sans, 14px, --ink-3: GitHub ↗ · LinkedIn ↗ · info@manu-web.de

  Rechts daneben (ab 900px, zweispaltig 5/7): ein SIGNAL-PANEL.
  Das ist das Bild, das der Hero braucht. Baue eine Inline-SVG-Messtafel auf
  --surface: ein feines Punktraster als Grund, darauf eine Linienkurve in --signal,
  vier Rasterlinien mit Monospace-Achsenbeschriftung, ein blinkender Cursor-Punkt am
  Kurvenende. Darunter eine Zeile in .t-mono: "LOKAL · 0 BYTE AUSGEHEND".
  Die Kurve darf sich bewegen (CSS stroke-dashoffset, 6s, linear, infinite) — unter
  prefers-reduced-motion steht sie still.
  Unter 900px steht das Panel unter dem Text, Höhe 200px.

──── KENNZAHLENLEISTE ────
Volle Breite, --surface, oben und unten 1px --hairline-soft. Vier Felder, durch
1px-Linien getrennt, jeweils Zahl (.t-mono-lg, --signal) plus Label (.t-mono, --ink-3):
  4 · laufende Produkte
  3 · quellenbelegte Artikel
  2021 · im Feld seit
  DE/EN · zweisprachig
Unter 640px zweispaltig.

──── 2 · PROJEKTE ────
Sektionskopf für alle Sektionen einheitlich: Nummer (.t-mono, --signal), Titel (.t-h2),
rechtsbündig eine Hinweiszeile (.t-mono, --ink-3), darunter 1px --hairline.
Hinweiszeile hier: "Hover oder Fokus öffnet das Protokoll".

12-Spalten-Raster, gap 24px. ECHTES Bento mit wechselnder Dichte — nicht viermal
dasselbe Format:

  ApplyX      span 8, hoch, mit großem Interface-Mock
  FingerMatch span 4, hochkant, Mock füllt die obere Hälfte
  Feinwerk    span 4, kompakt, Mock ist das Werkzeugraster
  afterhive   span 8, breit, Mock liegt rechts neben dem Text

  Unter 900px: alles span 12.

Aufbau jeder Kachel (--surface, 1px --hairline, Radius 16px, --shadow-card,
Innenabstand 24–32px):
  1. Kopfzeile: Statuspunkt + Status (.t-mono) · Jahr (.t-mono, --ink-3) ·
     rechts Index P—01…P—04 (.t-mono, --ink-3)
     Status "Fertig" = gefüllter Punkt in der Projektfarbe.
     Status "In Arbeit" = ungefüllter Ring in --ink-2.
  2. Titel (.t-h3) + ein Satz Beschreibung (.t-body)
  3. DER INTERFACE-MOCK (Abschnitt 7) — auf --surface-up, Radius 10px, 1px --hairline-soft
  4. Beleg-Satz: linker 2px-Balken in der Projektfarbe, Hintergrund deren 12 %-Tint,
     Text in --ink, 16px Sans
  5. Aufklapp-Panel, per CSS grid-template-rows 0fr → 1fr bei :hover/:focus-within,
     Übergang 320ms. Inhalt: drei Zeilen Problem / Hürde / Ergebnis, Labels in SANS
     600 13px --ink-3, Text .t-small.
  6. Stack-Chips (.t-mono, 1px --hairline, Radius 10px, Innenabstand 6px 10px)
  7. Links unten: "Live ansehen ↗" und "Quellcode ↗" — Sans 14px 600.
     Verwende die echten URLs aus Abschnitt 7.

Jede Kachel setzt eine lokale --project-Variable auf ihre Projektfarbe; Statuspunkt,
Belegbalken und Mock-Akzente benutzen diese, nicht --signal. Das ist Absicht: Jede
Fallstudie trägt den Ton ihrer App.

──── 3 · ÜBER MICH ────
Hinweiszeile: "Vier Stationen · 2021 bis heute".
Zweispaltig ab 900px: links klebt (position: sticky) ein kurzer Absatz
"Vier Rollen — vom Bootcamp bis ins Produktteam." plus das Portrait (Abschnitt 7).
Rechts die Timeline: durchgehende 1px-Linie, pro Station ein Punkt (aktuellste
Station --signal gefüllt, die übrigen --hairline).

  Nov 2023 — heute · Software Developer · SYNDIKAT7 GmbH · Appenweier · Remote
    React, Spring Boot, UX & Struktur. Frontend-Features für Großkunden;
    Automotive-Dashboard und digitale Akten-/Dokumentenverwaltung.
  Dez 2022 — Okt 2023 · Junior Software Developer · T-Systems onsite GmbH ·
    Leinfelden-Echterdingen
    Java, Spring Boot, Docker, Kubernetes. Remote-Docker-Service für Mitarbeitende.
  Feb 2022 — Jul 2022 · IT-Consultant Development · PRGH GmbH · Hamburg · Remote
    HTML, CSS, JavaScript, React. Coaching von Programmiereinsteigern.
  Sep 2021 — Dez 2021 · Trainee Web Development · neue fische · Köln · Remote
    540 Stunden Praxis, eigene Web-App als Abschlussprojekt.

  Datum in .t-mono --signal bzw. --ink-3, Rolle in .t-h3, Firma/Ort in SANS 14px
  --ink-3 (NICHT mono), Beschreibung .t-body.

  WICHTIG: Es gibt genau diese vier Stationen. Erfinde keine fünfte.
  Zeige stattdessen nach der Liste eine kleine abgesetzte Notiz, dass Einträge unter
  NDA als Badge "Geheim · NDA" ohne Details erscheinen können — als Zustandsbeispiel
  der Komponente gekennzeichnet, nicht als echter Lebenslaufeintrag.

──── 4 · SCHREIBEN ────
Volle Breite auf --surface, oben/unten 1px --hairline-soft.
Hinweiszeile: "Belegt statt behauptet".
Unter dem Sektionskopf eine Quellenzeile: "Quellen in diesen Artikeln:" (Sans, --ink-2)
gefolgt von Chips METR · GitClear · DORA · Veracode · Stanford (.t-mono, 1px --hairline).

Drei Artikel als Liste, je Zeile durch 1px --hairline-soft getrennt, dreispaltig ab
900px (Datum 120px | Titel flexibel | Tags 220px):
  09.07.2026 | Cloud-KI vs. lokale KI: eine Datenschutz-Entscheidung, nicht nur eine
               Kostenfrage | ki · datenschutz · local-first · ollama
  09.07.2026 | Warum ich ApplyX gebaut habe: ein Local-first Bewerbungs-Tracker
             | applyx · local-first · imap · ollama
  08.07.2026 | Wo KI-Coding wirklich zusammenbricht — ein Jahr harte Daten
             | ki · coding · produktivität · softwarequalität

Darunter eine vierte Zeile, visuell abgesetzt (gestrichelte Linie, --ink-3):
  in Arbeit | Agentic Coding: was Agenten wirklich übernehmen — und wo sie scheitern
           | ki · agenten · werkzeuge

Titel in .t-h3, Hover hebt den Titel auf --ink und blendet links einen 2px --signal
Balken ein. Datum und Tags in .t-mono.

──── 5 · KONTAKT ────
Eine breite Karte, --surface, --shadow-card, Radius 16px, Innenabstand clamp(28px,4vw,48px).
Links das Portrait (Abschnitt 7, 128px). Mitte: "Manuel Schmid" (.t-h2, kleinere Stufe),
darunter "Fullstack Developer · Deutschland" (Sans 15px --ink-2), darunter
"Antwortet normalerweise innerhalb von 24 Stunden" (Sans 15px --ink-3).
Rechts ein großer primärer Button "info@manu-web.de" (Höhe 56px, --signal).
Darunter eine Zeile mit GitHub ↗ · LinkedIn ↗ · Standort: Deutschland (Sans 14px).

──── FOOTER ────
1px --hairline-soft oben, --surface. Links "MS." und "© 2026 Manuel Schmid".
Rechts: Impressum · Datenschutz · GitHub · LinkedIn (Sans 14px --ink-3).
Impressum und Datenschutz sind Pflichtlinks und müssen sichtbar sein.

═══════════════════════════════════════════════════════════════════
7. DIE INTERFACE-MOCKS — ECHTE DATEN, BAU SIE SORGFÄLTIG
═══════════════════════════════════════════════════════════════════

Das ist der wichtigste Abschnitt. Diese Mocks tragen die ganze visuelle Dichte.
Baue sie als Inline-SVG oder HTML/CSS, detailliert, mit echten Beschriftungen.
Kein einziger grauer Kasten, keine Diagonalschraffur, kein "Platzhalter"-Text.

── ApplyX · Projektfarbe #4f7cff · Mock-Grund #0a0e14 ──
Ein Pipeline-Board mit vier Spalten. Spaltenköpfe in Mono 10px:
  Beworben · In Prüfung · Interview · Angebot
Darin insgesamt sieben kleine Karten (Höhe ~34px, Radius 6px, 1px Rahmen in der
jeweiligen Statusfarbe bei 45 % Deckkraft, Fläche bei 12 %), jede mit einem
Firmennamen in Mono 9px und einem Rollenkürzel in noch kleinerem Grau:
  Beworben: "Acme · Frontend Eng.", "Northwind · Frontend"
  In Prüfung: "Globex · React Dev", "Initech · Fullstack"
  Interview: "Northwind Labs · Frontend"
  Angebot: "Umbrella · Senior FE"
Statusfarben: applied #4f7cff, review #6b8afd, interview #4f7cff, offer #22c55e.
Über dem Board eine schmale Zeile: links ein Briefsymbol mit "no-reply@acme.io",
ein Pfeil "→", rechts drei extrahierte Felder als Mini-Chips:
  "Firma: Acme" · "Rolle: Frontend Engineer" · "Ort: Berlin"
Unter dem Board ein gestrichelter Rahmen mit der Mono-Beschriftung "localhost" und
darin durchgestrichen: "Cloud-KI · OAuth · E-Mail-Forwarding" plus Badge "blockiert"
in Rot #ef4444.

── FingerMatch · Projektfarbe #2dd4bf · Mock-Grund sehr dunkles Blaugrün ──
Ein Fingerabdruck als SVG: 14 bis 18 konzentrische, unregelmäßig verlaufende Linien
(stroke #2dd4bf bei 35 % Deckkraft, 1px), die oben eine Schleife bilden.
Darauf Minutien-Marker:
  6 Quadrate 5×5px, stroke #2dd4bf voll deckend  → Legende "Ende"
  5 Dreiecke 6px, stroke #2dd4bf voll deckend    → Legende "Gabelung"
  1 Kreis mit Fadenkreuz                          → Legende "Core"
  1 Dreieck größer, gestrichelt                   → Legende "Delta"
Eine waagerechte Scanlinie (1px, #2dd4bf, Verlauf zu transparent an den Enden) wandert
in 3,4s von oben nach unten — unter prefers-reduced-motion steht sie still.
Unten rechts Mono 9px: "47 MINUTIEN · SCORE 0.86".
Die Legende steht rechts daneben, Mono 9px, mit den vier Symbolen.

── Feinwerk · Projektfarbe #38bdf8 ──
Ein 3×2-Raster aus sechs Werkzeugfeldern. Jedes Feld: ein einfaches, selbstgezeichnetes
Inline-SVG-Icon (20px, stroke #38bdf8, 1.5px) plus Mono-Label 9px darunter:
  HEIC → JPG · PDF verkleinern · PDF zusammenfügen ·
  Bild komprimieren · QR-Code · Passwort
Darunter eine Statuszeile über die volle Breite: links Mono "0 UPLOADS · 0 KONTEN",
rechts ein kleiner gefüllter Punkt in #22c55e mit "lokal verarbeitet".

── afterhive · Projektfarbe #8b5cf6 ──
Ein Dashboard-Ausschnitt, zweigeteilt.
Links eine Mitgliedertabelle: Kopfzeile Mono 9px "Name · Beitrag · Status",
vier Zeilen mit Platzhalternamen (M. Weber, S. Klein, T. Bauer, L. Ott), Beträgen
(24 €, 24 €, 36 €, 24 €) und Status-Pills: dreimal "bezahlt" in #22c55e-Tint,
einmal "offen" in #f59e0b-Tint.
Rechts ein Kalenderraster 7×4 aus kleinen Quadraten, drei davon in #8b5cf6 markiert,
darüber Mono 9px "Training · Mi".
Unten über beide Spalten fünf Rollen-Badges in Mono 9px:
  Vorstand · Kassenwart · Trainer · Mitglied · Gast

── PORTRAIT (Über mich und Kontakt) ──
Kein grauer Kreis. Baue eine gestaltete Platzhalterkarte: Radius 16px, Hintergrund ein
weicher Radialverlauf von --surface-up nach --surface, darin eine schlichte
Inline-SVG-Silhouette (Kopf und Schultern, nur Kontur, 1.5px, --ink-3), darunter eine
Mono-Zeile 9px "IMG: /manu.png". So sieht man sofort, dass dort ein echtes Foto
hinkommt, und es wirkt trotzdem wie ein gestaltetes Element.

═══════════════════════════════════════════════════════════════════
8. BEWEGUNG
═══════════════════════════════════════════════════════════════════

Ausschließlich CSS. Keine Animationsbibliothek, kein GSAP, kein Framer Motion.

Scroll-Reveals über animation-timeline: view(), gekapselt in
@supports (animation-timeline: view()). Ohne Unterstützung ist alles sichtbar.

  ENTSCHEIDEND: Die Reveals hängen an den EINZELNEN Elementen, nicht am Container.
  Der Vorgängerentwurf hat das ganze Projektraster als einen Block eingeblendet, was
  wie ein Seiten-Fade wirkte. Hier bekommt jede Kachel, jede Timeline-Station und jede
  Artikelzeile eine eigene Sichtbarkeitsachse, mit leicht versetzter animation-range,
  sodass sie nacheinander hochkommen.

  Bewegungsumfang: opacity 0 → 1 und translateY(18px) → 0. Mehr nicht.
  animation-range etwa: entry 5% cover 22%.

Weitere erlaubte Bewegungen:
  · Kachel-Hover: Rahmen nach --project, Hintergrund nach --surface-up,
    translateY(-2px), 220ms
  · Aufklapp-Panel: grid-template-rows 0fr → 1fr, 320ms
  · Hero-Kurve: stroke-dashoffset, 6s linear infinite
  · FingerMatch-Scanlinie: 3,4s
  · Links: Farbwechsel nach --ink beim Hover, plus wachsende Unterstreichung.
    Links dürfen beim Hover NIE unauffälliger werden als im Ruhezustand.

@media (prefers-reduced-motion: reduce): alle Animationen und Transitions aus, alle
Aufklapp-Panels dauerhaft offen, alles sichtbar. Kein Inhalt geht verloren.

Schreibe keine toten CSS-Regeln (etwa transition auf transform, wenn nie ein transform
gesetzt wird).

═══════════════════════════════════════════════════════════════════
9. ECHTE DATEN — GENAU SO ÜBERNEHMEN
═══════════════════════════════════════════════════════════════════

ApplyX — Fertig · 2026 · P—01 · Farbe #4f7cff
  Beschreibung: Local-first Bewerbungs-Tracker. Liest das Postfach per IMAP und
    klassifiziert mit einem lokalen Ollama-Modell.
  Beleg: Keine Cloud-KI, kein OAuth, kein Forwarding — nichts verlässt den Rechner.
  Problem: Bewerbungsstände verteilen sich über Dutzende Mail-Threads ohne gemeinsamen
    Status.
  Hürde: Ein 7B-Modell verrechnet sich beim Zählen — also zählt Code, das Modell
    formuliert nur.
  Ergebnis: Deterministische Zahlen, formulierte Zusammenfassungen, vollständig auf
    dem eigenen Gerät.
  Stack: TypeScript · React · Fastify · PostgreSQL · Ollama · IMAP
  Live: https://applyx.projects.manu-web.de
  Code: https://github.com/manusmd/applyx

FingerMatch — Fertig · 2026 · P—02 · Farbe #2dd4bf
  Beschreibung: Forensischer Minutien-Vergleich mit klassischer Computer Vision —
    Gabor-Verstärkung, Skelettierung, Crossing-Number-Minutien, Poincaré-Singularpunkte,
    RANSAC-Matcher.
  Beleg: Echte Mathematik statt Modell-Blackbox — jeder Schritt bleibt sichtbar.
  Problem: Fingerabdruck-Vergleiche sind ohne nachvollziehbare Zwischenschritte nicht
    prüfbar.
  Hürde: Verrauschte Abdrücke erzeugen Falsch-Minutien; die Filterkette musste
    geometrisch abgesichert werden.
  Ergebnis: Eine Pipeline, die jeden Schritt als Bild ausgibt — prüfbar statt geglaubt.
  Stack: Python · FastAPI · OpenCV · scikit-image · React · TypeScript
  Live: https://fingermatch.projects.manu-web.de
  Code: https://github.com/manusmd/fingermatch

Feinwerk — Fertig · 2026 · P—03 · Farbe #38bdf8
  Beschreibung: Sechs Datei-Werkzeuge, komplett im Browser — HEIC nach JPG, PDF
    verkleinern und zusammenfügen, Bilder komprimieren und skalieren, QR-Code, Passwort.
  Beleg: Kein Upload, kein Konto — Verarbeitung läuft per WebAssembly und Canvas lokal.
  Problem: Für triviale Dateiaufgaben lädt man private Dokumente auf fremde Server.
  Hürde: Große PDFs im Browser zu verarbeiten, ohne den Tab zu blockieren.
  Ergebnis: Sechs Werkzeuge, null Serverkontakt, kein Konto nötig.
  Stack: Next.js · TypeScript · pdf.js · pdf-lib · WebAssembly · Canvas
  Live: https://feinwerk-tools.de
  Kein öffentliches Repository — zeige hier KEINEN Code-Link.

afterhive — In Arbeit · 2026 · P—04 · Farbe #8b5cf6
  Beschreibung: Die All-in-One-App für Vereine — Mitglieder, Beiträge, Kalender,
    Anwesenheit, Kommunikation und eine per Klick veröffentlichbare Vereins-Website.
  Beleg: Fünf Rollen, mandantenfähig, self-hostbar.
  Problem: Vereine verwalten Mitglieder, Beiträge und Termine über vier getrennte
    Werkzeuge.
  Hürde: Mandantenfähigkeit mit fünf Rollen sauber durchzusetzen — bis in jede
    Datenbankzeile.
  Ergebnis: Zugriffsregeln liegen im Schema, nicht in der UI — self-hostbar für
    jeden Verein.
  Stack: TypeScript · React · Fastify · Prisma · ZenStack · Better Auth
  Live: https://afterhive.de
  Code: https://github.com/manusmd/afterhive

Verwende echte href-Werte. Keine href="#" bei Projekt-Links.

═══════════════════════════════════════════════════════════════════
10. ZUGÄNGLICHKEIT UND TECHNISCHE PFLICHTEN
═══════════════════════════════════════════════════════════════════

· Genau ein <h1>. Überschriftenhierarchie lückenlos h1 → h2 → h3.
· Kein user-scalable=no, kein maximum-scale. Zoom muss erlaubt bleiben.
· :focus-visible sichtbar: 2px --signal, offset 3px.
· Kontrast mindestens 4.5:1 für Text, 3:1 für Bedienelemente — in BEIDEN Themes prüfen.
  Besonders --ink-3 auf --surface gegenchecken.
· Dekorative SVGs bekommen aria-hidden="true". Die Interface-Mocks bekommen
  role="img" und ein aussagekräftiges aria-label.
· Semantik: <header> <main> <section> <article> <footer> <nav> <time> <dl>.
  Timeline als <ol>, Artikel als <ul>.
· Ab 375px Breite kein horizontales Scrollen, 16px Mindestseitenrand.
· Keine externen Ressourcen außer Google Fonts. Alle Grafiken inline.
· Alle localStorage-Zugriffe in try/catch.
· <title>: "Manuel Schmid — Fullstack Developer"

═══════════════════════════════════════════════════════════════════
11. SELBSTPRÜFUNG VOR DER AUSGABE
═══════════════════════════════════════════════════════════════════

Geh diese Liste durch, bevor du ausgibst:
  [ ] Kein style="..."-Attribut im gesamten Dokument
  [ ] Kein JavaScript, das Layout oder Breakpoints steuert
  [ ] Jedes Projekt hat einen detaillierten Interface-Mock mit echten Beschriftungen
  [ ] Nirgends eine Diagonalschraffur oder das Wort "Platzhalter" als sichtbarer Text
  [ ] Monospace nur in den unter Abschnitt 4 erlaubten Rollen
  [ ] Navigation, Buttons und alle Überschriften sind Sans
  [ ] Bento-Raster hat wirklich wechselnde Dichte (8/4/4/8), nicht viermal dasselbe
  [ ] Alle Projekt-Links tragen echte URLs, Feinwerk hat keinen Code-Link
  [ ] Genau vier Timeline-Stationen, keine erfundene fünfte
  [ ] Drei Artikel plus eine als "in Arbeit" markierte Zeile
  [ ] Reveals hängen an Einzelelementen, nicht an Containern
  [ ] Light-Theme vollständig durchgestaltet und kontrastgeprüft
  [ ] Impressum und Datenschutz im Footer sichtbar
  [ ] Keine toten CSS-Regeln
  [ ] Alternativ-Akzent als Kommentarblock am Dateiende

Was du besonders gut machen sollst: die vier Interface-Mocks (sie tragen die ganze
Seite), den Größensprung zwischen Display-Headline und Meta-Ebene, und die
Zurückhaltung beim Monospace.
```
