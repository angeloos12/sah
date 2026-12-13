# Șah – analiză și joc contra motorului

Aplicație web (PWA) care se poate pune pe ecranul principal al iPhone-ului și merge și fără internet.

## Componente
- `lib/stockfish.js` – Stockfish 10 compilat în JavaScript (stockfish.js 10.0.2), licență GNU GPL v3. Cod sursă: https://github.com/nmrugg/stockfish.js
- `lib/chess.min.js` – chess.js 0.10.3, licență BSD-2. Cod sursă: https://github.com/jhlywa/chess.js

## Actualizare
După ce modifici fișierele, schimbă `CACHE` din `sw.js` (de ex. `sah-v2`) ca telefoanele să le reîncarce.
