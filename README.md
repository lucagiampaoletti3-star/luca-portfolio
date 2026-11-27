# Luca Giampaoletti — Portfolio

Sito one-page di Luca Giampaoletti, consulente marketing, vendite e AI.
Online su https://lucagiampaoletti.netlify.app (Netlify ripubblica da solo a ogni push su `main`).

## File
- `index.html` — il sito (font, foto e icone incorporati, funziona da solo)
- `CV_Luca_Giampaoletti_2026.pdf` — il curriculum collegato dalla sezione contatti
- `og-image.png` — anteprima per WhatsApp e social (1200×630)
- `favicon.svg` — icona del sito

## Come si aggiorna
Non si modifica qui: il sorgente è `build/portfolio_template.html` nella cartella
«NUOVO CV LUCA + PRESENTAZIONE 2026». Si rigenera con `node build/build-portfolio.mjs`,
poi si copiano qui i file di `site-portfolio-2026/` e si fa commit e push.
