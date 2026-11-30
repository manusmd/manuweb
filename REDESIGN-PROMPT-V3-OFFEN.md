# Claude-Design-Prompt V3 — offener Brief

> Gegenstück zu [REDESIGN-PROMPT-V2.md](REDESIGN-PROMPT-V2.md): V2 schreibt Farben, Typoskala,
> Raster und Bewegung exakt vor. V3 übergibt **alle** gestalterischen Entscheidungen an
> Claude Design und liefert nur Inhalt, Ziel und technische Pflichten.

---

```text
Du gestaltest das Portfolio von Manuel Schmid, Fullstack Developer aus Deutschland,
neu — als einzelne, in sich geschlossene HTML-Datei, die als visueller Entwurf dient.

SÄMTLICHE GESTALTERISCHEN ENTSCHEIDUNGEN LIEGEN BEI DIR.
Farbwelt, Typografie und Schriftwahl, Raster und Seitenaufbau, Reihenfolge der
Abschnitte, Bildsprache, Bewegung, Dichte, Stimmung, wie du Projekte und Lebenslauf
darstellst, ob es überhaupt Kacheln gibt — das ist alles deine Sache. Ich gebe dir den
Inhalt, das Ziel und ein paar technische Pflichten. Den Rest entscheidest du.

Wenn du der Meinung bist, dass eine andere Struktur die Person besser verkauft als die
unten skizzierte Abschnittsliste, mach es anders. Die Liste ist Inhaltsinventar, keine
Gliederungsvorgabe.

═══════════════════════════════════════════
WAS DIE SEITE LEISTEN MUSS
═══════════════════════════════════════════

Leser sind Hiring Manager, Tech Leads und potenzielle Auftraggeber im deutschsprachigen
Raum. Sie schauen zwischen dreißig Sekunden und drei Minuten.

In dieser Zeit sollen sie verstehen:
  1. Dieser Mensch baut echte, laufende Produkte — keine Übungsprojekte.
  2. Er hat eine erkennbare Haltung, keine Technologie-Sammlung.
  3. Er kann schreiben und argumentiert mit Belegen.

Die Haltung, die alle vier Projekte teilen und die den Kern der Person ausmacht:
Daten bleiben auf dem Gerät des Nutzers, und was gezählt wird, zählt deterministischer
Code — nicht ein Sprachmodell. Lokale Verarbeitung ist bei ihm keine Marketingfloskel,
sondern Architekturentscheidung. Wenn deine Gestaltung das spürbar macht, hat sie ihre
Aufgabe erfüllt.

═══════════════════════════════════════════
DIE PERSON
═══════════════════════════════════════════

Manuel Schmid · Fullstack Developer · Deutschland
info@manu-web.de
github.com/manusmd
linkedin.com/in/manusmd
Antwortet normalerweise innerhalb von 24 Stunden.

═══════════════════════════════════════════
DIE VIER PROJEKTE
═══════════════════════════════════════════

Alle vier laufen live. Alle Angaben sind echt — übernimm sie unverändert und erfinde
nichts dazu.

── ApplyX — fertig, 2026
Local-first Bewerbungs-Tracker. Liest das eigene Postfach per IMAP und klassifiziert
mit einem lokalen Ollama-Modell. Verfolgt die Pipeline von Beworben über In Prüfung
und Interview bis Angebot, erkennt sanfte Absagen, rekonstruiert Arbeitgebernamen, die
Indeed verbirgt, und beantwortet Fragen in normaler Sprache.
  Der Punkt: Keine Cloud-KI, kein OAuth, kein E-Mail-Forwarding — nichts verlässt
    den Rechner.
  Problem: Bewerbungsstände verteilen sich über Dutzende Mail-Threads ohne gemeinsamen
    Status.
  Hürde: Ein 7B-Modell verrechnet sich beim Zählen — also zählt Code, das Modell
    formuliert nur.
  Ergebnis: Deterministische Zahlen, formulierte Zusammenfassungen, vollständig auf
    dem eigenen Gerät.
  Stack: TypeScript, React, Fastify, PostgreSQL, Ollama, IMAP
  Live: https://applyx.projects.manu-web.de
  Code: https://github.com/manusmd/applyx
  Eigenfarbe der App, falls du sie brauchst: Indigo #4f7cff auf sehr dunklem Navy.
  Statusfarben der Pipeline: beworben #4f7cff, angebot #22c55e, abgelehnt #ef4444,
  ghosted #8b93a3.

── FingerMatch — fertig, 2026
Forensischer Minutien-Vergleich mit klassischer Computer Vision. Die vollständige
daktyloskopische Kette: Normalisierung, Orientierungsfeld, Gabor-Verstärkung,
Binarisierung, Skelettierung, Crossing-Number-Minutien, Poincaré-Singularpunkte,
RANSAC-Matcher. Jeder Zwischenschritt wird als Bild ausgegeben.
  Der Punkt: Echte Mathematik statt Modell-Blackbox — jeder Schritt bleibt sichtbar.
  Problem: Fingerabdruck-Vergleiche sind ohne nachvollziehbare Zwischenschritte
    nicht prüfbar.
  Hürde: Verrauschte Abdrücke erzeugen Falsch-Minutien; die Filterkette musste
    geometrisch abgesichert werden.
  Ergebnis: Eine Pipeline, die jeden Schritt als Bild ausgibt — prüfbar statt geglaubt.
  Stack: Python, FastAPI, OpenCV, scikit-image, React, TypeScript
  Live: https://fingermatch.projects.manu-web.de
  Code: https://github.com/manusmd/fingermatch
  Eigenfarbe der App: forensisches Teal #2dd4bf.
  Fachbegriffe, falls du sie darstellen willst: Minutien sind Linienenden und
  Gabelungen; Singularpunkte heißen Core und Delta.

── Feinwerk — fertig, 2026
Sechs Datei-Werkzeuge, die vollständig im Browser laufen: HEIC nach JPG, PDF
verkleinern, PDF zusammenfügen, Bilder komprimieren, QR-Code erzeugen, Passwort
erzeugen. Verarbeitung per WebAssembly und Canvas.
  Der Punkt: Kein Upload, kein Konto — die Dateien verlassen das Gerät nie.
  Problem: Für triviale Dateiaufgaben lädt man private Dokumente auf fremde Server.
  Hürde: Große PDFs im Browser zu verarbeiten, ohne den Tab zu blockieren.
  Ergebnis: Sechs Werkzeuge, null Serverkontakt, kein Konto nötig.
  Stack: Next.js, TypeScript, pdf.js, pdf-lib, WebAssembly, Canvas
  Live: https://feinwerk-tools.de
  KEIN öffentliches Repository — zeige hier keinen Code-Link.

── afterhive — in Arbeit, 2026
All-in-One-App für Vereine: Mitgliederverwaltung mit Aufnahmeanfragen, automatische
Beitragsläufe mit offenen Posten, Kalender und Anwesenheit, Kommunikation und
Aufgaben — dazu eine Vereins-Website, die sich per Klick veröffentlichen lässt.
  Der Punkt: Fünf Rollen, mandantenfähig, self-hostbar.
  Problem: Vereine verwalten Mitglieder, Beiträge und Termine über vier getrennte
    Werkzeuge.
  Hürde: Mandantenfähigkeit mit fünf Rollen sauber durchzusetzen — bis in jede
    Datenbankzeile.
  Ergebnis: Zugriffsregeln liegen im Schema, nicht in der UI — self-hostbar für
    jeden Verein.
  Stack: TypeScript, React, Fastify, Prisma, ZenStack, Better Auth
  Live: https://afterhive.de
  Code: https://github.com/manusmd/afterhive
  Eigenfarbe der App: Violett #8b5cf6.
  Die fünf Rollen: Vorstand, Kassenwart, Trainer, Mitglied, Gast.

═══════════════════════════════════════════
WERDEGANG — GENAU VIER STATIONEN
═══════════════════════════════════════════

Es sind exakt diese vier. Erfinde keine fünfte und keine Auszeichnungen.

  Nov 2023 — heute · Software Developer · SYNDIKAT7 GmbH · Appenweier, Remote
    React, Spring Boot, UX und Struktur. Frontend-Features für Großkunden;
    Mitgestaltung eines Automotive-Dashboards und einer digitalen
    Akten- und Dokumentenverwaltung; Mitarbeit an einer Auszubildenden-Plattform.

  Dez 2022 — Okt 2023 · Junior Software Developer · T-Systems onsite GmbH ·
    Leinfelden-Echterdingen
    Java, Spring Boot, Docker, Kubernetes, agile Arbeit. Mitwirkung an einem
    Remote-Docker-Service für Mitarbeitende.

  Feb 2022 — Jul 2022 · IT-Consultant mit Schwerpunkt Development · PRGH GmbH ·
    Hamburg, Remote
    HTML, CSS, JavaScript, React. Coaching von Programmiereinsteigern; Toolbau
    mit No-Code und Low-Code, wo sinnvoll.

  Sep 2021 — Dez 2021 · Trainee Web Development · neue fische · Köln, Remote
    540 Stunden Programmierpraxis mit eigenständiger Web-App als Abschlussprojekt.

Nebenbedingung der späteren Komponente: Einzelne Stationen können unter NDA stehen und
erscheinen dann nur als Badge "Geheim · NDA" ohne Details. Ob und wie du das im Entwurf
andeutest, ist deine Entscheidung — aber trage es nicht als echten Lebenslaufeintrag ein.

═══════════════════════════════════════════
GESCHRIEBENES
═══════════════════════════════════════════

Drei veröffentlichte Artikel, alle mit belegten Quellen — unter anderem METR, GitClear,
Google DORA, Veracode und Stanford. Dass hier mit Studien statt mit Meinungen
argumentiert wird, ist ein wesentliches Signal; wie sichtbar du das machst,
entscheidest du.

  09.07.2026 — Cloud-KI vs. lokale KI: eine Datenschutz-Entscheidung, nicht nur eine
    Kostenfrage
    Themen: KI, Datenschutz, local-first, Ollama
  09.07.2026 — Warum ich ApplyX gebaut habe: ein Local-first Bewerbungs-Tracker
    Themen: ApplyX, local-first, IMAP, Ollama
  08.07.2026 — Wo KI-Coding wirklich zusammenbricht: ein Jahr harte Daten
    Themen: KI, Coding, Produktivität, Softwarequalität

Ein vierter Artikel ist in Arbeit und darf als solcher gekennzeichnet erscheinen:
  Agentic Coding: was Agenten wirklich übernehmen — und wo sie scheitern
    Themen: KI, Agenten, Werkzeuge

═══════════════════════════════════════════
WEITERER INHALT
═══════════════════════════════════════════

· Ein Kontaktbereich mit E-Mail als wichtigstem Weg, dazu GitHub, LinkedIn und dem
  Hinweis auf die Antwortzeit von 24 Stunden.
· Ein Porträtfoto existiert und gehört auf die Seite. Im Entwurf hast du es nicht —
  wie du diese Stelle füllst, damit sie nicht wie ein Loch wirkt, ist deine Entscheidung.
· Screenshots aller vier Anwendungen existieren ebenfalls und werden später eingesetzt.
  Auch hier entscheidest du, wie du die Flächen im Entwurf behandelst.
· Impressum und Datenschutzerklärung müssen als Links vorhanden sein — in Deutschland
  Pflicht. Platzierung ist deine Sache.
· Die echte Seite ist zweisprachig, Deutsch und Englisch. Der Entwurf ist durchgehend
  deutsch; ob und wie du einen Sprachumschalter zeigst, entscheidest du. Baue aber kein
  Bedienelement, das beim Klick nichts sichtbar tut.

═══════════════════════════════════════════
TECHNISCHE PFLICHTEN — DAS EINZIGE, WAS NICHT VERHANDELBAR IST
═══════════════════════════════════════════

Keine davon ist eine gestalterische Vorgabe.

1.  Eine einzelne HTML-Datei, in sich geschlossen. CSS in einem <style>-Block mit
    benannten Klassen, nicht als style-Attribute an den Elementen — der Entwurf wird
    später nach React und Tailwind portiert.
2.  Layout und Breakpoints ausschließlich über CSS. Kein JavaScript, das
    window.innerWidth ausliest und daraufhin Stile setzt.
3.  Funktioniert ab 375px Breite ohne horizontales Scrollen.
4.  Heller und dunkler Modus, beide vollständig durchgestaltet — nicht der eine als
    Invertierung des anderen. Welcher die Voreinstellung ist, entscheidest du. Ein
    Umschalter soll vorhanden sein und echt funktionieren, mit localStorage in try/catch.
5.  Genau ein h1. Lückenlose Überschriftenhierarchie. Semantisches HTML.
6.  Zoom muss erlaubt bleiben: kein user-scalable=no, kein maximum-scale.
7.  Sichtbarer Fokusindikator für Tastaturbedienung. Textkontrast mindestens 4.5:1,
    Bedienelemente 3:1 — in beiden Modi geprüft.
8.  prefers-reduced-motion: reduce schaltet jede Animation ab, ohne dass Inhalt
    verschwindet oder unerreichbar wird.
9.  Keine externen Ressourcen außer Webfonts von Google Fonts. Alles Grafische inline.
10. Echte URLs an allen Projektlinks. Kein href="#".
11. Seitentitel: "Manuel Schmid — Fullstack Developer"

═══════════════════════════════════════════
KONTEXT, DEN DU KENNEN SOLLTEST — ABER NICHT BEFOLGEN MUSST
═══════════════════════════════════════════

Die bestehende Seite läuft auf Next.js mit Tailwind, ist dunkel gehalten, arbeitet mit
Blau-Violett-Verläufen, einer WebGL-Szene im Hero und viel Bewegung. Sie ist handwerklich
ordentlich. Ihre Schwächen: Der erste Eindruck steckt hinter einem Ladebildschirm, der
auf die 3D-Szene wartet; die Einstiegstexte sind austauschbar; die eigentliche Tiefe der
Projekte taucht auf der Startseite nicht auf.

Du darfst diese Sprache fortführen, brechen oder etwas völlig anderes vorschlagen.
Beides ist erlaubt. Der einzige Maßstab ist, ob ein Hiring Manager nach dreißig Sekunden
die drei Punkte oben verstanden hat.

Ein früherer Entwurf wurde als zu karg empfunden — die Flächen wirkten leer, weil
Abbildungen fehlten und zu viel in Schreibmaschinenschrift gesetzt war. Das ist kein
Verbot irgendeiner Richtung, nur ein Hinweis darauf, worauf du achten könntest.

═══════════════════════════════════════════
ABSCHLUSS
═══════════════════════════════════════════

Setze am Ende der Datei einen HTML-Kommentar mit fünf bis zehn Zeilen: welche
gestalterische Idee du verfolgt hast, warum diese Farbwelt und diese Schriften, und
welche Entscheidung du für die riskanteste hältst. Das hilft bei der Einordnung des
Entwurfs, ohne die Seite selbst zu belasten.

Entwirf etwas, das du selbst gut fändest.
```
