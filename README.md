# Per Polpetta

Biglietto di Natale illustrato. Contenuti in `lettera.json`, immagini in `assets/`, grafica in `index.html`.

## File
- `index.html` grafica, animazioni e musica. Legge `lettera.json`.
- `lettera.json` testi, nomi, significati e dediche dei fiori, percorsi delle immagini.
- `assets/` acquerelli e illustrazione finale.
- `.pages.yml` configurazione di Pages CMS.
- `.nojekyll` dice a GitHub Pages di pubblicare i file cosi come sono.

## Percorsi
Tutti i percorsi sono risolti rispetto alla cartella in cui si trova `index.html`: il sito funziona sia a `https://utente.github.io/nome-repo/` sia alla radice di un dominio. Pages CMS scrive le immagini come `/assets/nome.jpg`; la pagina le interpreta correttamente anche in sottocartella.

## Pubblicazione su GitHub Pages
Indirizzo definitivo, gia stampato sul biglietto: **https://stecac.github.io/buonnatalepolpetta/**

Per ottenerlo servono esattamente questi nomi: account `stecac`, repository `buonnatalepolpetta` (tutto minuscolo, senza trattini).

1. Accedi a GitHub come `stecac` e crea un repository chiamato `buonnatalepolpetta`. Con GitHub Free deve essere **pubblico**.
2. Carica nella radice del repository tutto il contenuto di questa cartella (non la cartella stessa): `index.html`, `lettera.json`, `.pages.yml`, `.nojekyll`, `README.md` e la cartella `assets/`.
3. Controlla che nel repository si vedano anche `.pages.yml` e `.nojekyll`. Sono file nascosti e il caricamento dal browser li salta facilmente. Se mancano, usa "Add file, Create new file", scrivi il nome del file, incolla il contenuto (per `.nojekyll` basta un file vuoto) e salva. Senza `.pages.yml` Pages CMS non funziona.
4. Nel repository: Settings, Pages. Alla voce "Build and deployment" scegli "Deploy from a branch", ramo `main`, cartella `/ (root)`, poi Save.
5. Dopo uno o due minuti la pagina Pages mostra l'indirizzo pubblicato, che deve essere quello sopra.
6. Prova da una finestra privata del browser, meglio dal telefono: la busta si apre, gli acquerelli compaiono, la musica parte al tocco del sigillo. Fallo prima di dare il biglietto.

Se l'indirizzo risponde "404", le cause piu comuni sono un nome del repository diverso, `index.html` non nella radice o la pubblicazione non ancora completata.

### Percorsi
La pagina risolve `lettera.json` e tutte le immagini rispetto alla cartella in cui si trova `index.html`, quindi funziona in `/buonnatalepolpetta/` senza altre impostazioni. Pages CMS scrive le immagini come `/assets/nome.jpg`: la pagina toglie la barra iniziale e le cerca dentro `/buonnatalepolpetta/assets/`.

### Privacy
Con GitHub Free, Pages funziona solo da un repository **pubblico**: chiunque trovi il repository puo leggere `lettera.json` e vedere le immagini. Anche con un repository privato (piano a pagamento) il sito pubblicato resta raggiungibile da chiunque abbia il link. `noindex` impedisce solo l'indicizzazione dei motori di ricerca. Se serve un accesso davvero limitato, serve un altro hosting (per esempio Cloudflare Pages con Cloudflare Access).

## Anteprima in locale
`index.html` non si apre con doppio clic, perche legge `lettera.json`. Dalla cartella:

    python3 -m http.server 8000

poi http://localhost:8000. Per una prova rapida c'e `Per_Polpetta_V5.html`, con tutto incorporato.

## Modifiche con Pages CMS
1. Vai su https://app.pagescms.org e accedi con GitHub (account `stecac`), autorizzando l'accesso al repository `buonnatalepolpetta`.
2. Apri il repository e poi "Lettera".
3. Dopo ogni salvataggio Pages CMS crea un commit sul ramo `main` e GitHub ripubblica da solo, di solito in uno o due minuti. Se non vedi subito la modifica, ricarica la pagina.

- **Dedica personale** di ogni fiore: da 30 a 70 parole circa. I testi attuali sono segnaposto e iniziano con `[DA SOSTITUIRE]`: toglila quando scrivi il testo definitivo. Se la dedica e vuota, la pagina mostra solo nome e significato.
- Una riga vuota nei campi di testo separa i paragrafi.
- I fiori si possono riordinare, aggiungere o togliere.
- Acquerelli consigliati in formato verticale 3:4.
- Le immagini caricate dal CMS finiscono in `assets/`.

## Musica
Silent Night (F. X. Gruber, 1818, pubblico dominio) sintetizzata nella pagina in forma di carillon, senza file audio. Parte al tocco del sigillo, a volume basso, e si silenzia con il pulsante in alto a destra. Su iPhone il tasto laterale del silenzioso puo zittirla.
