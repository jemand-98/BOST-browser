# BOST browser - leichter Liquid-Glass-Browser

Ein minimalistischer Browser für Windows 11, gebaut mit **Tauri v2 + WebView2**.
Die gesamte Oberfläche („Chrome“) ist schwebendes Liquid Glass über nativen
WebView2-Seiten. Kein Electron, keine überflüssigen Leisten.

- **Installer:** 2,11 MB (NSIS) / 2,96 MB (MSI) — WebView2 ist auf Windows 11 vorinstalliert
- **Frontend-Bundle:** ~66 KB JS (19 KB gzip) + ~42 KB CSS (8,5 KB gzip) und
  Inter Variable (~340 KB eingebettet, zur Laufzeit werden nur die Latin-Subsets
  geladen), Vanilla TypeScript + Vite
- **Design:** Liquid Glass in einer einzeiligen SlimBar, 12 Presets und einem
  eigenen Design-Builder in den Einstellungen. Schrift ist Inter Variable im
  Font-Stack direkt hinter SF Pro.

## Features (V1)

- **Tabs** — erstellen, schließen (auch per Mittelklick), duplizieren, per
  Rechtsklick „andere schließen“, zuletzt geschlossene Tabs wieder öffnen
- **Adressleiste** — URL- oder Such-Eingabe, Vorschläge aus Verlauf &
  Lesezeichen, Schloss-Status (HTTPS/HTTP/Inkognito), Stern für Lesezeichen
- **Navigation** — Zurück/Vorwärts/Neu laden/Stoppen, Ladefortschbalken
- **Verlauf & Lesezeichen** - interne Seiten, Favoritenleiste, alles lokal in
  `%APPDATA%\com.bost.browser\bost-store.json` (eine bestehende
  `com.vela.browser\vela-store.json` wird beim ersten Start automatisch übernommen)
- **Privatsphäre / Inkognito** — separate Inkognito-Tabs (WebView2-InPrivate):
  kein Verlauf, keine persistierten Cookies; außerdem „Webseiten-Daten löschen“
- **Downloads** — landen automatisch in `%USERPROFILE%\Downloads`, mit Liste,
  Öffnen und „Im Explorer anzeigen“
- **Seite suchen** — Strg+F mit Trefferzahl, gelesen aus dem Text der Seite
- **Zoom** - pro Tab, Strg+Plus/Minus/0, Anzeige in der Adressleiste
- **Browser-Skalierung** - in den Einstellungen (Allgemein) lässt sich nur die
  Browser-Oberfläche von 75 % bis 200 % skalieren; Webseiten und die
  Windows-Skalierung bleiben unberührt
- **Popups** (`window.open`) öffnen neue Tabs statt neuer Fenster
- **Startseite** mit zuletzt besuchten Seiten und gespeicherten Lesezeichen

Standard-Suchmaschine ist DuckDuckGo (kein Tracking), umstellbar in den
Einstellungen (Google/Bing).

## Was ist neu in V3

- **SlimBar** — Tabs, Adressleiste und alle Buttons teilen sich eine 42-px-Zeile
  (gesamt ~65 px inkl. Abständen). Bei wenig Platz schrumpfen Tabs zu Icons,
  die Adressleiste bleibt flexibel. Die Leiste ist ziehbar, die Fensterknöpfe
  sitzen ganz rechts.
- **Zwölf Designs** — Crystal, Nebula, Midnight (Mitternachtsblau mit
  Smaragd-Akzenten), Ocean, Forest, Sakura, Sunset, Aurora, Lavender, Arctic,
  Accent Tint und Mono Minimal. Ocean/Forest sind immer dunkel; Sakura, Sunset,
  Lavender und Arctic passen sich Hell/Dunkel an. Midnight und Ocean haben
  eigene Vorschaubilder in der Galerie.
- **Design-Builder** — Typ **Normal**, **Gradient** oder **Neutral Glas**,
  ein bis drei Farben, separate Akzentfarbe (oder automatisch abgeleitet),
  Deckkraft 15–70 %, Blur 8–56 px. Alles wird live angewendet und als
  „Mein Design“ gespeichert; das Design erscheint danach in der Galerie.
- **Einstellungen** — zweispaltige Design-Galerie mit Live-Miniaturen,
  Modus-Schalter System/Hell/Dunkel und Scrollspy-Sidebar. Der Menüeintrag
  „Design: …“ springt direkt in den Designbereich.
- **Feinschliff** — kompakteres Hauptmenü, ruhigere Menü-Glasflächen,
  durchgängig deutsche Texte.

## Tastaturkürzel

| Kürzel | Aktion |
|---|---|
| Strg+T | Neuer Tab |
| Strg+Umschalt+N | Inkognito-Tab |
| Strg+W | Tab schließen |
| Strg+Umschalt+T | Geschlossenen Tab wieder öffnen |
| Strg+Tab / Strg+Umschalt+Tab | Tab wechseln |
| Strg+L | Adressleiste fokussieren |
| Strg+F | Seite durchsuchen |
| Strg+D | Lesezeichen umschalten |
| Strg+H / Strg+J | Verlauf / Downloads |
| Strg+R oder F5 | Neu laden |
| Alt+← / Alt+→ | Zurück / Vorwärts |
| Strg+Plus / Minus / 0 | Zoom |

Die Kürzel funktionieren auch, wenn der Fokus auf der Webseite liegt: Seiten
leiten sie über einen einzigen, eng berechtigten IPC-Befehl an die Chrome-UI
weiter (siehe „Sicherheit“).

## Starten

Voraussetzungen: Node.js, Rust (MSVC-Toolchain) und die WebView2-Runtime
(auf Windows 11 vorhanden).

```powershell
npm install
npm run tauri dev     # Entwicklung (Vite + Debug-App)
npm run tauri build   # Release-Build + Installer (NSIS/MSI)
```

Die fertigen Installer liegen nach dem Build in
`src-tauri/target/release/bundle/`.

## Architektur

```
┌────────────────────────────────────────────────────────┐
│ Rust Core (Tauri, "unstable" Multi-WebView-API)        │
│  Tab-Manager · Layout · Downloads · Speicher (JSON)    │
└───────┬──────────────────────────────────┬─────────────┘
        │                                  │ add_child
┌───────▼──────────────┐       ┌───────────▼──────────────┐
│ Chrome-WebView       │       │ 1 Page-WebView pro Tab   │
│ Liquid-Glass-UI      │       │ echte Webseiten (WebView2)│
│ (lokales Tauri-HTML) │       │ inaktiv = versteckt      │
└──────────────────────┘       └──────────────────────────┘
```

- Das Hauptfenster ist ein *plaines* Tauri-Fenster (ohne WebView). Die
  Chrome-WebView belegt oben einen Streifen; die aktive Page-WebView beginnt
  darunter. Menüs/Vorschläge erweitern den Chrome-Streifen vorübergehend,
  interne Seiten (Start/Verlauf/…) nutzen die volle Fensterhöhe.
- Windows-Acrylic (DWM) liegt hinter dem transparenten Fenster; die
  Glas-Pillen nutzen zusätzlich CSS-`backdrop-filter`.
- Pro Tab gibt es eine native WebView2-Ansicht. Inaktive Tabs werden nur
  versteckt — Scroll-Position und Zustand bleiben erhalten.

## Sicherheit

- Nur die Chrome-WebView (`capabilities/default.json`, per `webviews`-Label
  gescoped) darf die Browser-Befehle aufrufen. Das ist über den Tauri
  App-Manifest (`build.rs`) plus Permission-Dateien (`permissions/`) erzwungen.
- Eingebettete Webseiten (`tab-*`) erhalten genau **einen** Befehl:
  `browser_shortcut` — ausschließlich zum Weiterleiten der Tastaturkürzel.
  Die Aktion wird in Rust gegen eine Allowlist geprüft.
- Externe Seiten haben keinen Zugriff auf Dateien, Verlauf oder Einstellungen.

## Bekannte Grenzen (Stand V3)

- Kein Session-Restore nach einem Absturz (geplante V1.1-Funktion,
  „Sitzung wiederherstellen“).
- Das eigene Rechtsklick-Menü gilt für die Chrome-UI (Tabs, Leiste,
  interne Seiten). Das Kontextmenü *innerhalb* einer Webseite ist das
  Standardverhalten von WebView2.
- Seiten-Suche zählt die Treffer über einen Read-only-Textscan; markiert
  wird wie in Chromium üblich über `window.find`.
- Keine Browser-Erweiterungen, kein Sync, kein Passwort-Manager.

## Projektstruktur

```
index.html                  Chrome-Skelett (SlimBar + interne Seiten)
src/main.ts                 Chrome-Logik (Tabs, Omnibox, interne Seiten …)
src/styles.css              Liquid-Glass-Design-System
src-tauri/src/lib.rs        Fenster, Tab-Manager, alle Commands
src-tauri/src/storage.rs    Verlauf / Lesezeichen / Downloads / Einstellungen
src-tauri/capabilities/     IPC-Berechtigungen pro WebView
src-tauri/permissions/      Befehls-Allowlisten
```
