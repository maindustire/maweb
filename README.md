# MA Industrieservice Website

## 🚀 Schnellstart

Führe folgende Befehle in deinem Terminal aus:

```bash
# 1. Astro Projekt initialisieren (falls noch nicht geschehen)
npm create astro@latest . -- --template minimal --install

# 2. Tailwind CSS installieren
npx astro add tailwind -y

# 3. Abhängigkeiten installieren
npm install

# 4. Entwicklungsserver starten
npm run dev

# 5. Produktions-Build erstellen
npm run build
```

## 📁 Projektstruktur

```
├── public/
│   ├── fonts/          # Lokale Schriftarten (Inter)
│   ├── images/         # Bilder (hero.webp, team/, etc.)
│   └── favicon.svg
├── src/
│   ├── components/     # Wiederverwendbare Komponenten
│   ├── layouts/        # Layout-Komponenten
│   ├── pages/          # Seiten (index.astro, leistungen.astro, etc.)
│   └── styles/         # Globale CSS-Dateien
├── netlify.toml        # Netlify-Konfiguration
└── tailwind.config.mjs # Tailwind-Konfiguration
```

## 🎨 Brand Colors

- **Primary/Dark:** `#2b2a28`
- **Accent/Blue:** `#3ec8f6`
- **Background/Light:** `#ffffff`

## 📝 Wichtige Hinweise

1. **Lokale Schriften:** Kopiere die Inter-Font-Dateien nach `public/fonts/`
   - inter-regular.woff2
   - inter-medium.woff2
   - inter-semibold.woff2
   - inter-bold.woff2

2. **Bilder:** Platziere deine Bilder in `public/images/`
   - hero.webp (Startseite Hero)
   - team/ (Team-Fotos)
   - certificates/ (Zertifikats-Logos)

3. **DSGVO:** Der Cookie-Banner ist in jede Seite integriert und speichert die Zustimmung in localStorage

4. **Kontaktformular:** Web3Forms ist konfiguriert mit Honeypot-Spamschutz

## 🌐 Deployment

Die Website ist für Netlify optimiert:

1. Verbinde dein GitHub-Repo mit Netlify
2. Build-Einstellungen werden automatisch aus `netlify.toml` gelesen
3. Oder deploye manuell: Drag & Drop des `dist/`-Ordners
