# MA Industrieservice - Projektstruktur

## Übersicht aller erstellten Dateien

```
📁 ma-industrieservice/
├── 📄 astro.config.mjs              # Astro Konfiguration
├── 📄 netlify.toml                   # Netlify Deployment Config
├── 📄 package.json                   # NPM Dependencies
├── 📄 tailwind.config.mjs            # Tailwind CSS Config (Brand Colors)
├── 📄 README.md                      # Dokumentation
├── 📄 PROJEKT-STRUKTUR.md            # Diese Datei
│
├── 📁 public/                        # Statische Assets
│   ├── 📄 favicon.svg                # Firmenlogo als Favicon
│   │
│   ├── 📁 fonts/                     # Lokale Schriftarten
│   │   └── 📄 .gitkeep
│   │
│   └── 📁 images/                    # Bilder
│       ├── 📄 hero.webp              # Hero-Hintergrund (Austauschen)
│       ├── 📄 team-work.webp         # Team-Bild (Austauschen)
│       ├── 📄 ruhrgebiet.webp        # Region-Bild (Austauschen)
│       ├── 📄 map-placeholder.webp   # Karten-Platzhalter
│       │
│       ├── 📁 certificates/          # Zertifikats-Logos
│       │   └── 📄 .gitkeep
│       ├── 📁 services/              # Leistungs-Bilder
│       │   └── 📄 .gitkeep
│       └── 📁 team/                  # Team-Fotos
│           └── 📄 .gitkeep
│
└── 📁 src/
    ├── 📁 components/                # Wiederverwendbare Komponenten
    │   ├── 📄 Header.astro           # Sticky Header + Mobile Menu
    │   ├── 📄 Footer.astro           # Footer mit Links
    │   └── 📄 CookieBanner.astro     # DSGVO Cookie-Banner
    │
    ├── 📁 layouts/                   # Layout-Komponenten
    │   └── 📄 Layout.astro           # Basis-Layout mit SEO-Tags
    │
    ├── 📁 pages/                     # Seiten (Routen)
    │   ├── 📄 index.astro            # Startseite
    │   ├── 📄 leistungen.astro       # Leistungen-Seite
    │   ├── 📄 ueber-uns.astro        # Über Uns Seite
    │   ├── 📄 kontakt.astro          # Kontakt mit Web3Forms
    │   ├── 📄 impressum.astro        # Impressum
    │   ├── 📄 datenschutz.astro      # Datenschutzerklärung
    │   ├── 📄 404.astro              # Fehlerseite
    │   │
    │   └── 📁 kontakt/               # Kontakt-Unterseiten
    │       └── 📄 erfolg.astro       # Formular-Bestätigung
    │
    └── 📁 styles/                    # Globale Styles
        └── 📄 global.css             # Font-Faces + Base Styles
```

---

## Seiten-URLs (nach Build)

| Seite | URL |
|-------|-----|
| Startseite | `/` |
| Leistungen | `/leistungen/` |
| Über Uns | `/ueber-uns/` |
| Kontakt | `/kontakt/` |
| Kontakt Erfolg | `/kontakt/erfolg/` |
| Impressum | `/impressum/` |
| Datenschutz | `/datenschutz/` |
| 404 | `/404/` |

---

## Wichtige Konfigurationen

### 1. Web3Forms Setup (ERFORDERLICH)

In `src/pages/kontakt.astro` folgenden Platzhalter ersetzen:
```html
<input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE" />
```

→ Holen Sie sich Ihren kostenlosen Key auf: https://web3forms.com/

### 2. Lokale Schriftarten (OPTIONAL aber empfohlen)

Laden Sie die Inter Schriftarten herunter und legen Sie sie in `public/fonts/` ab:
- inter-regular.woff2
- inter-medium.woff2
- inter-semibold.woff2
- inter-bold.woff2

Alternative: Verwenden Sie System-Fonts (bereits als Fallback konfiguriert)

### 3. Bilder (OPTIONAL)

Platzieren Sie Ihre Bilder in `public/images/`:
- `hero.webp` - Startseite Hero-Hintergrund
- `team-work.webp` - Warum Wir? Sektion
- `ruhrgebiet.webp` - Über Uns Region-Sektion
- `map-placeholder.webp` - Kontaktseite Karte
- `services/*.webp` - Leistungsdetailbilder
- `team/*.webp` - Team-Fotos
- `certificates/*.svg` - Zertifikats-Logos

---

## DSGVO-Compliance Checkliste

- ✅ Cookie-Banner mit localStorage
- ✅ Keine externen Fonts (lokal gehostet)
- ✅ Keine Tracking-Scripts ohne Consent
- ✅ Kontaktformular mit Honeypot
- ✅ DSGVO-Checkbox im Formular
- ✅ Vollständiges Impressum
- ✅ Vollständige Datenschutzerklärung
- ✅ SSL-Verschlüsselung (Netlify)

---

## Lighthouse 100/100 Checkliste

- ✅ Semantisches HTML5
- ✅ Lazy Loading für Bilder (außer Hero)
- ✅ ARIA-Labels für Accessibility
- ✅ Meta-Tags (Title, Description, OpenGraph)
- ✅ Komprimierte Assets (Astro Build)
- ✅ Preconnect für externe Domains
- ✅ Responsive Images

---

## Deployment auf Netlify

### Option 1: Git-Integration (empfohlen)
1. Code auf GitHub/GitLab pushen
2. Netlify mit Repo verbinden
3. Build-Einstellungen werden automatisch aus `netlify.toml` gelesen

### Option 2: Manuelles Deployment
1. Lokal builden: `npm run build`
2. `dist/` Ordner auf Netlify deployen

---

## Nächste Schritte

1. [ ] Web3Forms Access Key eintragen
2. [ ] Bilder hinzufügen (optional)
3. [ ] Schriftarten hinzufügen (optional)
4. [ ] Domain bei Netlify konfigurieren
5. [ ] SSL-Zertifikat aktivieren (autom. bei Netlify)
6. [ ] Google Search Console einrichten
