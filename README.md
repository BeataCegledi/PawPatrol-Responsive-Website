# PawPatrol-Responsive-Website

> Responsive Fan-Club-Website mit drei Seiten, Mobile First mit Flexbox und Grid — entwickelt im Rahmen der Umschulung zur Fachinformatikerin Anwendungsentwicklung.

## Projektbeschreibung
Die Website eines fiktiven Paw Patrol Fan Clubs entstand als Projektaufgabe „Deine responsive Website" in der CSS-Woche. Sie besteht aus einer Startseite mit Gewinnspiel, einer Heldenseite mit animierter Kartengalerie und einer Kontaktseite mit Mitgliedsformular, Events und Kontaktdaten. Das Layout passt sich vom Smartphone bis zum großen Desktop-Bildschirm an.

## Gestaltung
Die Farben sind bewusst kräftig und verspielt gewählt, weil sich die Website an Kinder als Zielgruppe richtet. Gleichzeitig habe ich auf eine einheitliche, klare Struktur geachtet: gleich aufgebaute Bereiche (Blasen), wiederkehrende Abstände und eine feste Farbpalette aus Blau- und Goldtönen, die zentral als CSS-Variablen definiert ist und dadurch überall gleich bleibt. So entsteht ein Gleichgewicht zwischen einer lebendigen, kindgerechten Gestaltung und einer übersichtlichen Ordnung, in der sich auch Erwachsene gut zurechtfinden: bunt, aber nicht überladen.

## Funktionsumfang

### Seiten
| Seite | Inhalt |
|---|---|
| `index.html` | Begrüßung, Über den Fan Club, Gewinnspiel mit Formular |
| `helden.html` | Heldenkarten auf einem animierten Bogen, Superkräfte, Fun Facts |
| `kontakt.html` | Mitgliedschaft, Fan-Treffen-Events (auch als PDF), Kontaktformular |

### Breakpoints
| Bildschirmbreite | Layout |
|---|---|
| unter 600px | Mobile: alles einspaltig untereinander |
| ab 600px | Tablet: mehr Innenabstand, mehrspaltige Fun Facts |
| ab 1024px | Desktop: zweispaltige Grid-Bereiche, Bild und Text nebeneinander |

## Verwendete HTML-/CSS-Konzepte

| Konzept | Anwendung im Projekt |
|---|---|
| Semantisches HTML5 | `header`, `nav`, `main`, `section`, `article`, `figure`, `address`, `footer` |
| Mobile First | Basis-CSS für Mobile, Erweiterungen mit `@media (min-width: ...)` |
| CSS Grid | Startseite, Kontaktseite und Fun-Facts-Liste, `grid-column: 1 / -1` für übergreifende Bereiche |
| Flexbox | Navigation, Ryder-Bereich, Superkräfte, Kontaktblasen |
| CSS-Variablen (Custom Properties) | Zentrale Farbpalette in `:root` (`--blau`, `--golden`, `--hellgolden`), eine eigene Farbe pro Held (`--marshall`, `--chase` ...), die über `--heldfarbe` auf die Karten übertragen wird, und `--blasenrand`, das pro Breakpoint neu gesetzt wird |
| `@keyframes` + `offset-path` | Heldenkarten laufen auf einem Bogen, versetzt per `animation-delay` |
| `<details>` / `<summary>` | Heldenkarten öffnen ohne JavaScript, `name` sorgt für nur eine offene Karte |
| Attribut-Selektoren | `[required]`-Felder mit goldenem Rahmen, `a[href^="mailto:"]` mit Briefumschlag |
| `:focus-visible` | Sichtbarer Fokusrahmen bei Tastaturbedienung |
| `prefers-reduced-motion` | Animationen werden bei reduzierter Bewegung abgeschaltet |
| `srcset` / `sizes` | Passende Bildgröße je Bildschirm und Pixeldichte |
| `@font-face` | Lokal eingebundene Schriften (Henny Penny, Playpen Sans, Playwrite DE SAS) |

## Ausführen

**Live-Demo:** https://beatacegledi.github.io/PawPatrol-Responsive-Website/

Lokal: `index.html` im Browser öffnen.

> **Voraussetzungen:** Ein aktueller Browser — kein Server und keine externen Bibliotheken nötig

## Bildnachweis und Hinweis

Paw Patrol und alle Figuren sind Marken und urheberrechtlich geschützte Werke von Spin Master Ltd. Die Bilder sind teils KI-generiert (Google Gemini), teils aus dem Internet heruntergeladen. Dies ist ein nicht-kommerzielles Schulprojekt ohne Verbindung zu Spin Master; die GitHub-Pages-Version dient nur zur Demonstration. Die Schriften stehen unter der SIL Open Font License (siehe `fonts/*/OFL.txt`).

## Über die Entwicklerin

Dieses Projekt entstand als Projektaufgabe in der Umschulung zur Fachinformatikerin Anwendungsentwicklung.
Es zeigt meine Fähigkeit, ein responsives Layout nach dem Mobile-First-Prinzip mit Grid und Flexbox umzusetzen, CSS sauber zu strukturieren und zu kommentieren sowie Animationen und Barrierefreiheit (Alt-Texte, Fokusrahmen, reduzierte Bewegung) zu berücksichtigen.
