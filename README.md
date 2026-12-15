# Travel Blog

Mehrseitige Travel-Blog-Webseite, gebaut nach einer Figma-Vorlage. Die Seite stellt drei Reiseziele bzw. Artikel vor (Top 5 Beaches, Rio de Janeiro, Pattaya) und enthält FAQ, Kontaktformular sowie die rechtlichen Seiten (Imprint, Cookie Policy, Privacy Policy).

Das Projekt ist ein **Schulprojekt** (siehe Imprint) und dient ausschließlich Lern- und Informationszwecken. Es wurde im Team mit Git, GitHub und VS Code entwickelt.

**Technik:** reines HTML und CSS, kein JavaScript, kein Build-Schritt.

## Inhalt

- [Seiten](#seiten)
- [Features](#features)
- [Projektstruktur](#projektstruktur)
- [Projekt starten](#projekt-starten)
- [Responsive Design](#responsive-design)
- [Design](#design)
- [Hinweise](#hinweise)
- [Team](#team)

## Seiten

| Datei | Inhalt |
|---|---|
| `index1.html` | Startseite: Hero „Asuncion“, Highlights-Slider, FAQ, Kontaktformular |
| `index2.html` | Artikel „The World’s Most Breathtaking Beaches“ mit Slider „TOP 5 beach destinations for 2026“ |
| `index3.html` | Artikel „Rio de Janeiro in 3 Days“ mit eingebettetem YouTube-Video |
| `index4.html` | Artikel „Pattaya Pulse“ mit Grafiken (Regenzeit, Strandaktivitäten, Unterkunftskosten) |
| `Cookie.html` | Cookie Policy (verlinkt im Footer als „Cookie Preferences“) |
| `imprint.html` | Impressum |
| `privacy-policy.html` | Datenschutzerklärung (verlinkt im Kontaktformular) |

Alle Seiten haben denselben Rahmen: `header` (Navigation) → Inhalt → `footer`. Die Artikelseiten (`index2` bis `index4`) beginnen mit der Section `.begining-site` (Titel, Intro, Infozeile mit Datum/Lesezeit, Autorenkarte) und enden mit „Share with friends“.

## Features

- **Navigation:** Header mit Logo, Highlights, FAQ und Contact (Ankerlinks auf `index1.html`)
- **Highlights-Slider (Startseite):** 3 Slides, gesteuert über Radio-Buttons und `:has()`, ohne JavaScript
- **Beach-Slider (`index2.html`):** 5 überlappende Karten mit 3D-Neigung und Hover-Zoom; auf dem Handy wird er zum Slider mit Punkten
- **FAQ:** Akkordeon mit Checkboxen, ohne JavaScript
- **Kontaktformular:** Pflichtfelder, Datenschutz-Checkbox, Danke-Overlay per `:target`. Das Formular sendet keine Daten.
- **Video-Section (`.video-location`):** YouTube-iframe mit 16:9-Verhältnis
- **Handy-Navigation:** Unten fixierte Icon-Leiste (Home, Highlights, FAQ, Contact) bis 767px Breite
- **Lokale Schriften:** Arima, Palanquin und Palanquin Dark als `woff2` (kein Google-Fonts-Request)
- **Favicon:** Das Logo (`Logo-site.png`) wird auch als Favicon verwendet

## Projektstruktur

```
travel-blog/
├── index1.html
├── index2.html
├── index3.html
├── index4.html
├── Cookie.html
├── imprint.html
├── privacy-policy.html
├── css/
│   ├── Fonts.css                  Schriften (@font-face)
│   ├── style.css                  Basis-Styles, Danke-Overlay
│   ├── Style-footer-header.css    Header und Footer
│   ├── nav-bar-responsive.css     Navigationsleiste für Handy
│   ├── hero-animation-homepage.css  Hero der Startseite
│   ├── slider-homepage.css        Highlights-Slider
│   ├── FAQ.css                    FAQ-Akkordeon
│   ├── Conact.css                 Kontaktformular
│   ├── starter-page-card.css      Seitenanfang und Autorenkarte (Artikel)
│   ├── page-beaches.css           Texte und Listen (index2)
│   ├── slider-beaches.css         Beach-Slider (index2)
│   ├── rio-text.css               Texte (index3)
│   ├── video.css                  YouTube-Video (index3)
│   ├── graph.css                  Grafiken und Texte (index4)
│   ├── protips.css                Pro-Tipps-Box
│   ├── share-bottom.css           „Share with friends“
│   ├── cookie.css                 Cookie Policy
│   ├── imprint.css                Impressum
│   └── Privacy Policy.css         Datenschutzerklärung
├── assets/
│   ├── img/                       Fotos, Grafiken, Logo
│   ├── icons/                     Icons (Navigation, Social, Infozeile)
│   └── fonts/                     woff2-Schriftdateien
└── README.md
```

## Projekt starten

1. Repository klonen:
   ```bash
   git clone [REPOSITORY-URL]
   ```
2. Ordner in VS Code öffnen.
3. `index1.html` im Browser öffnen (oder mit der VS-Code-Extension „Live Server“ starten).

Es ist keine Installation nötig.

## Responsive Design

Jede CSS-Datei enthält am Ende ihre eigenen Media Queries mit zwei Breakpoints:

```css
/* Tablet / kleinere Desktops */
@media screen and (min-width: 768px) and (max-width: 1440px) { }

/* Handy */
@media screen and (max-width: 767px) { }
```

Für sehr schmale Geräte gibt es zusätzlich kleine Anpassungen bei max. 374px bzw. 375px (Highlights-Slider und FAQ). Die mobile Figma-Vorlage ist für eine Mindestbreite von 320px ausgelegt. Der Inhalt ist auf maximal 1440px begrenzt, die grünen Balken (Header und Footer) laufen über die volle Breite.

## Design

- **Farben:** Grün `#4EA487`, Gelb `#F1C953`, Braun `#54370D`
- **Schriften:** Arima (Überschriften), Palanquin (Fließtext)
- **Vorlage:** Figma

## Hinweise

- **Video:** Das Rio-Video ist per YouTube-iframe eingebunden, nicht lokal, damit die Seite schneller lädt. Es stammt von einem fremden Kanal. Die Datenschutzerklärung erwähnt eingebettete Inhalte wie YouTube.
- **Impressum:** Name, Adresse, E-Mail und Telefonnummer sind Platzhalter (Musterstraße, kontakt@beispiel.de). Vor einer echten Veröffentlichung ersetzen.
- **Kontaktformular:** Es dient nur zur Darstellung. Beim Absenden erscheint das Danke-Bild, es werden keine Daten verschickt.
- **Artikelangaben:** Autorin („Tamara Wallker“), Datum, Lesezeit und die Zähler „Read“ und „Shared“ sind feste Beispieltexte.
- **Bildnachweise:** Figma , Video="https://www.youtube.com/embed/fA7kQn-l6T4?si=Rjdy6EWK0eZGgRH7&autoplay=1&mute=1&playsinline=1"

## Team

- Justin Nichau
- Kai Schirrmacher
