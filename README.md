# Forno Aurora — Landing page per un'attività locale

Sito vetrina one-page, responsive e animato per un panificio artigianale. **Progetto dimostrativo**: attività, prezzi e recensioni sono fittizi.

**Demo live:** https://davidebasili.github.io/local-business-landing/

| Desktop | Mobile |
|---|---|
| ![Hero desktop](docs/desktop.jpg) | ![Hero mobile](docs/mobile.jpg) |

![Menù filtrabile](docs/desktop-menu.jpg)

## Obiettivo
Mostrare come si costruisce da zero un sito professionale per un piccolo esercizio commerciale (menù, storia, galleria, orari, contatti): veloce, leggibile da smartphone e facile da trovare su Google.

## Stack
- HTML5 semantico
- CSS3 puro (nessun framework): layout responsive con Flexbox e Grid, custom properties
- JavaScript vanilla, nessuna libreria
- Icone SVG inline, nessuna immagine esterna da caricare

## Funzionalità
- Hero animata con gradiente dinamico e testo in fade-in
- Navigazione sticky con effetto blur allo scroll; colori che si adattano allo sfondo
- Menu mobile a schermo intero, accessibile (`aria-expanded`, chiusura con Esc)
- Statistiche con conteggio animato all'ingresso in viewport (Intersection Observer)
- Menù prodotti filtrabile per categoria (Pane / Dolci / Bevande)
- Timeline della storia dell'attività
- Galleria a griglia con icone SVG custom
- Slider recensioni con autoplay e navigazione a pallini
- Scroll-reveal sulle sezioni
- Meta description e tag Open Graph per anteprime curate su Google e social

## Come vederlo in locale
Apri `index.html` nel browser. Non serve nessun build step.

## Cosa dimostra
- Costruire un sito completo e curato senza dipendere da framework o template
- Interattività reale in JavaScript (filtri, slider, animazioni on-scroll)
- Attenzione a UX, tipografia, gerarchia visiva e accessibilità
- Codice leggibile, in un unico file facile da consegnare e pubblicare

## Licenza
MIT
