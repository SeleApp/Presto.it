# Presto.it – esercitazione frontend

Versione statica del progetto didattico, distinta dalla [versione Laravel](https://github.com/SeleApp/presto_Favero_Alessandro).

- **Home:** `index.html`, `main.js` e `style.css`; Bootstrap, variabili CSS, navbar che cambia allo scorrimento.
- **Annunci:** `annunci.html` e `annunci.js`; caricamento di `annunci.json` con `fetch().then()`, card create in JavaScript e filtri per categoria, prezzo e parola combinati in `globalFilter()`.
- **Chi siamo:** `aboutUs.html` e `aboutUs.js`; flip card 3D con struttura `flip-card > inner > inner-face + inner-back`. La scelta di un profilo aggiorna immagine, nome e descrizione. La rotazione si vede al passaggio del mouse o selezionando il profilo.

Apri il prototipo con un server locale (per esempio Live Server oppure `python3 -m http.server 8000`) e vai a `http://localhost:8000`. L'apertura diretta del file HTML non è adatta alla chiamata `fetch`.

Prova in «Annunci»: abbassa il prezzo, scegli la categoria e inserisci una parola. Il risultato deve rispettare tutti e tre i filtri. Usa «Reset filtri» per tornare alla lista iniziale.
