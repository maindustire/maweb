# AGENTS.md - MA Industrieservice Website

Diese Datei enthält wichtige Informationen für AI-Coding-Agenten, die an diesem Projekt arbeiten.

---

## Projektübersicht

**MA Industrieservice** ist eine deutsche Unternehmenswebsite für einen Personaldienstleister im Industriebereich. Die Website stellt Dienstleistungen wie Arbeitnehmerüberlassung und Personalvermittlung für Industrieprojekte vor.

| Attribut | Wert |
|----------|------|
| **Name** | MA Industrieservice |
| **Inhaber** | Mahir Aktas |
| **Standort** | Langenbach 11, 44866 Bochum, Deutschland |
| **Branche** | Personaldienstleistungen / Industrie |
| **USt-ID** | DE361777996 |

---

## Technologie-Stack

| Komponente | Version | Verwendung |
|------------|---------|------------|
| **Astro** | ^4.0.0 | Static Site Generator |
| **Tailwind CSS** | ^3.4.0 | CSS-Framework |
| **@astrojs/tailwind** | ^5.0.0 | Tailwind-Integration für Astro |
| **Font Awesome** | ^7.2.0 | SVG-Icons |
| **Node.js** | ESM | Module System |

### Ausgabe-Format
- **Output**: Statisch (`output: 'static'`)
- **Build-Format**: Verzeichnis (`format: 'directory'`)
- **HTML-Komprimierung**: Aktiviert

---

## Projektstruktur

```
├── public/                    # Statische Assets
│   ├── favicon.svg
│   ├── fonts/                 # Lokale Schriftarten (.gitkeep)
│   ├── hero.jpg               # Hero-Bild Startseite
│   ├── logo.jpg               # Firmenlogo
│   ├── leistung1.jpg - leistung6.jpg  # Leistungsbilder
│   ├── warumwir.jpg           # Über-uns Bild
│   ├── unserephilosophie.jpg  # Über-uns Bild
│   └── images/                # Bilder-Verzeichnis
│       ├── certificates/      # Zertifikatslogos
│       ├── services/          # Service-Bilder
│       └── team/              # Team-Fotos
│
├── src/
│   ├── components/            # Wiederverwendbare Komponenten
│   │   ├── CookieBanner.astro # DSGVO-Cookie-Banner
│   │   ├── Footer.astro       # Footer mit Kontaktinfo
│   │   ├── Header.astro       # Sticky Header + Mobile Menu
│   │   └── Icon.astro         # Font Awesome Icon-Komponente
│   │
│   ├── layouts/               # Layout-Komponenten
│   │   └── Layout.astro       # Basis-Layout mit SEO, Schema.org
│   │
│   ├── pages/                 # Seiten (Datei-basiertes Routing)
│   │   ├── index.astro        # Startseite
│   │   ├── leistungen.astro   # Leistungen-Seite
│   │   ├── ueber-uns.astro    # Über Uns
│   │   ├── kontakt.astro      # Kontaktformular
│   │   ├── impressum.astro    # Impressum
│   │   ├── datenschutz.astro  # Datenschutzerklärung
│   │   ├── 404.astro          # Fehlerseite
│   │   └── kontakt/
│   │       └── erfolg.astro   # Formular-Bestätigung
│   │
│   └── styles/
│       └── global.css         # Globale Styles + Font-Faces
│
├── astro.config.mjs           # Astro-Konfiguration
├── tailwind.config.mjs        # Tailwind-Konfiguration (Brand Colors)
├── netlify.toml               # Netlify-Deployment-Konfiguration
└── package.json               # NPM-Abhängigkeiten
```

---

## Build- und Entwicklungsbefehle

```bash
# Entwicklungsserver starten
npm run dev

# Produktions-Build erstellen
npm run build

# Build lokal testen
npm run preview

# Astro-CLI
npm run astro
```

### Build-Output
- Das Build-Ergebnis liegt im Verzeichnis `dist/`
- Die Website wird als statische HTML-Dateien generiert
- Alle Seiten werden zur Build-Zeit gerendert (SSG)

---

## Code-Stil und Konventionen

### Sprache
- **Website-Sprache**: Deutsch (de-DE)
- **Code-Kommentare**: Deutsch
- **Variablennamen**: Englisch (camelCase)

### Astro-Komponenten-Muster
```astro
---
// 1. Frontmatter: Imports und Daten
import Layout from '../layouts/Layout.astro';
import Component from '../components/Component.astro';
import '../styles/global.css';

const pageTitle = 'Seitentitel | MA Industrieservice';
const pageDescription = 'SEO-Beschreibung';

// Daten-Definition
const items = [
  { title: 'Titel', description: 'Beschreibung' },
];
---

<!-- 2. Layout-Wrapping -->
<Layout title={pageTitle} description={pageDescription}>
  <Header />
  
  <main id="main-content">
    <!-- Inhalt hier -->
  </main>
  
  <Footer />
  <CookieBanner />
</Layout>
```

### Tailwind-Konventionen
- Mobile-first Responsive Design
- Container-Klasse: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
- Farb-Token verwenden (siehe Brand Colors)
- ARIA-Attribute für Accessibility

### Brand Colors (Tailwind)
| Name | Hex-Wert | Verwendung |
|------|----------|------------|
| `primary` | `#2b2a28` | Hauptfarbe, Text, Header |
| `accent` | `#3ec8f6` | Akzentfarbe, CTA-Buttons |
| `light` | `#ffffff` | Hintergrund |
| `gray-50` bis `gray-900` | Tailwind-Default | Graustufen |

### Schriftarten
- **Primär**: Inter (lokal gehostet)
- **Fallback**: system-ui, sans-serif
- **Font-Dateien** in `public/fonts/`:
  - inter-regular.woff2 (400)
  - inter-medium.woff2 (500)
  - inter-semibold.woff2 (600)
  - inter-bold.woff2 (700)

---

## Komponenten-Architektur

### Layout-Komponente (`src/layouts/Layout.astro`)
- Basis-Layout für alle Seiten
- Enthält SEO-Meta-Tags (Title, Description, OpenGraph, Twitter Cards)
- Schema.org LocalBusiness JSON-LD
- Cookie-Consent-Check (localStorage)
- Preconnect zu api.web3forms.com
- Skip-Link für Accessibility

### Header (`src/components/Header.astro`)
- Sticky Header mit Shadow
- Responsive: Desktop-Nav + Mobile Menu
- Aktive Seite wird hervorgehoben
- Telefon-CTA Button
- ARIA-Label für Accessibility

### Footer (`src/components/Footer.astro`)
- 4-Spalten-Layout (Brand, Services, Company, Contact)
- Dynamisches Copyright-Jahr
- Kontaktdaten mit Schema.org-Markup

### CookieBanner (`src/components/CookieBanner.astro`)
- DSGVO-konformes Cookie-Consent
- Speicherung in localStorage (`cookie-consent`)
- Optionen: "Alle akzeptieren", "Ablehnen", "Nur Essentielle"
- Detail-Ansicht mit Cookie-Kategorien
- Dispatched Event: `cookieConsentChanged`

### Icon (`src/components/Icon.astro`)
- Font Awesome SVG-Icons
- Props: `name` (string), `class` (optional)
- Vordefinierte Icon-Map für häufige Icons

---

## Seiten-Architektur

| Seite | Route | Beschreibung |
|-------|-------|--------------|
| Startseite | `/` | Hero, Services-Grid, USPs, CTA |
| Leistungen | `/leistungen/` | 6 Service-Detail-Bereiche |
| Über Uns | `/ueber-uns/` | Unternehmensinfo, Werte, Philosophie |
| Kontakt | `/kontakt/` | Formular + Kontaktdaten + Karte |
| Kontakt Erfolg | `/kontakt/erfolg/` | Formular-Bestätigung |
| Impressum | `/impressum/` | Rechtliche Angaben |
| Datenschutz | `/datenschutz/` | DSGVO-Dokumentation |
| 404 | `/404/` | Fehlerseite |

### Routing-Besonderheiten
- Alle Routen enden mit Trailing Slash (`/`)
- Formular-Parameter: `/kontakt/?gewerk=rohrleitungsbau`
- 404-Seite wird von Netlify automatisch verwendet

---

## Kontaktformular

### Web3Forms-Integration
- **Endpoint**: `https://api.web3forms.com/submit`
- **Spam-Schutz**: Honeypot-Feld (`botcheck`)
- **DSGVO**: Checkbox erforderlich
- **Redirect**: `/kontakt/erfolg/`

### Konfiguration ERFORDERLICH
```html
<!-- In src/pages/kontakt.astro -->
<input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE" />
```
- Kostenlosen Key erhalten auf: https://web3forms.com/

### Formularfelder
- Firma (required)
- Ansprechpartner (required)
- E-Mail (required)
- Telefon (optional)
- Gewerk/Bedarf (Select, required)
- Nachricht (Textarea, required)
- DSGVO-Checkbox (required)

---

## DSGVO und Datenschutz

### Implementierte Features
- ✅ Cookie-Banner mit localStorage
- ✅ Keine externen Schriftarten (lokal gehostet)
- ✅ Keine Tracking-Scripts ohne Consent
- ✅ Kontaktformular mit Honeypot
- ✅ DSGVO-Checkbox im Formular
- ✅ Vollständiges Impressum
- ✅ Vollständige Datenschutzerklärung
- ✅ SSL-Verschlüsselung (Netlify)

### Cookie-Kategorien
1. **Essentielle Cookies**: Erforderlich für Basis-Funktionalität
2. **Analyse-Cookies**: Optional, für Statistiken

---

## Deployment

### Netlify-Konfiguration
- **Build Command**: `npm run build`
- **Publish Directory**: `dist`
- **Konfiguration**: `netlify.toml`

### Security Headers (netlify.toml)
```toml
X-Frame-Options = "DENY"
X-XSS-Protection = "1; mode=block"
X-Content-Type-Options = "nosniff"
Referrer-Policy = "strict-origin-when-cross-origin"
Content-Security-Policy = "..."
```

### Cache-Control
- CSS/JS/Images/Fonts: 1 Jahr (immutable)
- HTML: Kein Caching (Default)

---

## Accessibility (A11y)

### Implementierte Features
- Semantisches HTML5
- ARIA-Labels für Navigation und Formulare
- Skip-Link zum Hauptinhalt
- Fokus-Styles (`:focus-visible`)
- Alt-Texte für Bilder
- Lazy Loading (außer Hero-Bild)
- `prefers-reduced-motion` Support
- Keyboard-Navigation für Mobile Menu

### Wichtige Patterns
```astro
<!-- Skip Link -->
<a href="#main-content" class="skip-link">Zum Hauptinhalt springen</a>

<!-- ARIA-Current für aktive Navigation -->
aria-current={Astro.url.pathname === item.href ? 'page' : undefined}

<!-- Bild mit Lazy Loading -->
<img loading="lazy" ... />

<!-- Bild mit Eager Loading (Hero) -->
<img loading="eager" fetchpriority="high" ... />
```

---

## SEO

### Meta-Tags pro Seite
- Title (max. 60 Zeichen empfohlen)
- Description (max. 160 Zeichen)
- Canonical URL
- OpenGraph Tags
- Twitter Card Tags
- Robots: index, follow

### Schema.org Structured Data
- **Type**: LocalBusiness
- **Properties**: name, description, address, telephone, email, vatID

---

## Testing

### Manuelle Tests durchführen
1. Alle Seiten auf 404 prüfen
2. Mobile Navigation testen
3. Kontaktformular absenden (Test-Key)
4. Cookie-Banner-Funktionalität
5. Alle internen Links prüfen
6. Bilder laden korrekt

### Lighthouse-Ziele
- Performance: 90+
- Accessibility: 100
- Best Practices: 100
- SEO: 100

---

## Wichtige Dateien und Pfade

### Bilder (public/)
| Datei | Verwendung |
|-------|------------|
| `logo.jpg` | Header, Footer |
| `hero.jpg` | Startseite Hero |
| `leistung1.jpg` - `leistung6.jpg` | Leistungsseite |
| `warumwir.jpg` | Startseite (Warum Wir) |
| `unserephilosophie.jpg` | Über-uns Seite |

### Schriftarten (public/fonts/)
- `inter-regular.woff2` (400)
- `inter-medium.woff2` (500)
- `inter-semibold.woff2` (600)
- `inter-bold.woff2` (700)

---

## Bekannte TODOs

1. [ ] **Web3Forms Access Key**: In `src/pages/kontakt.astro` ersetzen
2. [ ] **Bilder**: Optional hochauflösendere Bilder hinzufügen
3. [ ] **Schriftarten**: Optional Inter-Fonts in `public/fonts/` ablegen
4. [ ] **Google Search Console**: Nach Deployment einrichten

---

## Kontakt und Support

Bei Fragen zur Website:
- **E-Mail**: ma-industrieservice@outlook.com
- **Telefon**: 02327 68 978 21

---

*Stand: März 2026*
