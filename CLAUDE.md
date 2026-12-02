# Utility Hub – arbeidsregler

Kenneth Hansens egen app (ikke Bergen Hydraulic AS sin). Publiseres via GitHub Pages fra `main`.
Svar brukeren på norsk.

## Publisering
- Endringer pushes rett til `main` etter testing (avtalt med Kenneth). GitHub Pages publiserer på ca. 1 min.
- **Øk `APP_VERSION` i index.html ved hver publisering** (format `ÅÅÅÅ-MM-DD.n`, n sammenlignes som tall; 2026-12-02 ble avsluttet på .90 for å nå eldre klienter som sammenlignet som tekst). Ellers får ikke åpne enheter varsel om ny versjon, og gammel kode kan synke over ny.
- Commit-meldinger på norsk, korte og konkrete.

## Struktur
- `index.html`: hele appen. All JS ligger i siste `<script>` i en IIFE som slutter med `})();`.
- `sw.js`: service worker, kun for offline-lasting av siden (nett først). Ikke la den cache aggressivt.

## Testing før push
- Syntaks: trekk ut siste `<script>` til en fil og kjør `node --check`.
- Funksjonstest i Playwright/Chromium mot en kopi der `window.__ev=function(c){return eval(c);};` er satt inn før siste `})();`. Blokker nettverk.
- Firestore: ingen `undefined`, ingen nøstede arrays.

## Data
- Ikke dikt opp identifikatorer (tag-nr, dokumentnr., artikkelnr.). Mangler de, står feltet tomt.
- Synk v2: tagger/prosjekter får `updatedAt` når innholdet endres (fingeravtrykk ved autosave). Nyeste versjon vinner. Sletting huskes i `deletedIds`.
