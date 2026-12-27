# devsoftiq.cloud

Landing statica in italiano, senza build e senza dipendenze da installare.

Apri `index.html` nel browser. Per un'anteprima HTTP, dalla cartella del progetto:

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

Poi apri `http://localhost:8080`.

## File

- `index.html`: contenuti, metadati e dati strutturati.
- `assets/site.css`: layout responsive e temi scuro/chiaro.
- `assets/site.js`: filtro per settore, tema, animazioni di ingresso e menu mobile.
- `assets/logo-mark.webp` e `assets/logo-wordmark.png` contengono il simbolo e la scritta di devsoftiq.cloud, ricavati dal file locale `Logo_devsoftiq.cloud.png`. La barra, la ruota e il piè di pagina condividono il simbolo da 320 px. Sul tema scuro la scritta usa la sagoma originale con colori più chiari.
- `assets/logo-mark.png` è il simbolo trasparente da 512×337 per i dati strutturati. `assets/logos/devsoftiq.png` è la variante da 176×116. Le icone da 32 e 192 px e quella Apple da 180 px riprendono il solo simbolo.
- `assets/logos/`: loghi originali dei prodotti.
- `privacy.html`, `cookie.html`, `note-legali.html`, `termini.html`: informazioni legali della vetrina.
- `CNAME`, `.nojekyll`, `robots.txt`, `sitemap.xml`: configurazione della pubblicazione statica.
- `CONFIGURAZIONE-DNS.md`: record GitHub Pages e istruzioni Aruba.
- `_archive/index-original.html`: copia integrale dell'HTML precedente. Per ripristinare la versione originale, copiala al posto di `index.html`.
- `_shots/after-*.png`: immagini della revisione.
- `_review/AGGIORNAMENTO.md`: verifica della versione aziendale corrente.
- `_review/VERIFICA.md`: controlli della prima revisione.

## Contenuti

Il catalogo comprende 18 schede, ripartite fra Studi (7), Tecnici e trasporti (5), Impresa (3) e Persone (3). Su desktop GenomeOS e GTM.IQ occupano una riga ciascuno, con FiscalSearch e LegalSearch affiancati nella sezione Studi. Su telefono le schede sono in colonna singola.

LegalSearch presenta la ricerca giuridica per avvocati e il controllo offline delle citazioni. La versione per Windows è in preparazione e la scheda usa il contatto email di devsoftiq.cloud. GTM.IQ, nella sezione Impresa, rimanda a [gtmiq.net](https://gtmiq.net/) per la versione Windows dedicata alle agenzie di marketing. I due loghi provengono dai rispettivi progetti.

OCRIQ (anteprima Windows) e MedIQ Studio (download in preparazione, scheda collegata a `https://www.laboros.it/mediq/`) riprendono stato, piattaforme e prezzi dai rispettivi README. I loghi sono ritagli 176×176 dei simboli originali in `assets/logos/ocriq.*` e `assets/logos/mediq.*`. Il bundle LaborOS è presentato separatamente e comprende solo PortalWeb e Control Hub. FiscalSearch usa il logo originale ottimizzato in WebP e un contatto email, senza anticipare sito pubblico, prezzi o disponibilità commerciale. IndexOS Azienda è presentato separatamente da IndexOS, con il logo fornito. Ogni scheda distingue la descrizione breve dai dettagli tecnici.

I prezzi di GTM.IQ sono quelli della pagina pubblica al 25 dicembre 2026. Per gli altri prodotti restano valide le fonti della revisione precedente. Il testo sul controllo dei dati distingue i prodotti locali dai flussi connessi.

Il design "2040" usa una notte indaco come tema iniziale e un giorno perla come alternativa. Il browser ricorda la scelta manuale. I quattro colori delle famiglie formano lo spettro dell'orbita dei 18 prodotti nell'hero e della luce di sfondo. Sotto i 768 px la ruota si dispone sotto il testo e il nome del prodotto selezionato con la tastiera appare sotto il logo centrale. L'unico movimento non richiesto è l'accensione dei nodi al caricamento, disattivata con la riduzione del movimento. Il carattere è DM Sans, servito da assets/fonts con licenza OFL. I file Fraunces restano in assets/fonts ma non sono più usati. Senza JavaScript tutte le schede e i dettagli sono disponibili e i controlli che richiedono script vengono nascosti.

La sezione `#partner`, raggiungibile da navigazione, hero e footer, presenta i percorsi da valutare con agenzie, integratori e distributori: distribuzione commerciale, integrazioni e progetti pilota. Le FAQ distinguono i prezzi delle licenze finali dagli accordi commerciali e descrivono un eventuale approfondimento dei sorgenti in forma riservata. Le richieste di collaborazione e demo aprono il client email con oggetto e traccia del messaggio; il sito non invia messaggi né raccoglie dati tramite form.

Nessun font, script o foglio di stile viene caricato da CDN.

Repo: https://github.com/CELOTTOA/devsoftiq-landing

Il sito viene pubblicato con GitHub Pages dal branch `main`, cartella radice. Il dominio previsto è `https://devsoftiq.cloud`; i puntamenti DNS e il certificato HTTPS sono gestiti secondo `CONFIGURAZIONE-DNS.md`.

Le cartelle `_archive`, `_shots` e `_review` restano locali e non sono incluse nel repository pubblico.

## SEO

La home usa titolo e descrizione dedicati ai software per professionisti e imprese, URL canonico HTTPS, metadati Open Graph e Twitter con anteprima locale 1200×630, favicon quadrate e dati strutturati JSON-LD `Organization`, `WebSite`, `CollectionPage` e `ItemList`. Il catalogo strutturato riprende i nomi, le descrizioni e i collegamenti delle 18 schede visibili. Quando cambiano i prodotti, aggiornare anche i dati strutturati, i conteggi, l’orbita e l’anteprima social. Il catalogo non contiene recensioni o offerte commerciali aggiunte per ottenere risultati avanzati.

`sitemap.xml` contiene gli URL canonici della vetrina ed è indicata in `robots.txt`. Aggiornare `lastmod` solo per le pagine effettivamente modificate. Le pagine legali rimandano alla home con `/`, evitando collegamenti alla variante `/index.html`.

GitHub Pages ha **Enforce HTTPS** attivo; il dominio canonico è `https://devsoftiq.cloud/`.

`assets/og-devsoftiq.png` è l'anteprima di condivisione. Se cambia il marchio, aggiornare anche questa immagine, le icone, le dimensioni in JSON-LD e la versione degli URL nelle cinque pagine e in `assets/site.css`. Le immagini Facebook in `social_assets/` sono separate dalle risorse caricate dal sito.

`assets/logos/indexos-azienda.webp` è la variante ottimizzata per i loghi di 38–40 pixel; il PNG originale resta disponibile. Il meta tag di verifica Google è conservato nella home.

Per il monitoraggio, inviare `https://devsoftiq.cloud/sitemap.xml` nella proprietà verificata di Google Search Console e usare Controllo URL sulla home. La configurazione del codice non equivale all'avvenuta indicizzazione.

Riferimenti: [nome del sito](https://developers.google.com/search/docs/appearance/site-names), [dati dell'organizzazione](https://developers.google.com/search/docs/appearance/structured-data/organization), [sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).

## Archteathos

La landing del prodotto è autonoma su `https://archteathos.it/`, pubblicata dal repository dedicato `CELOTTOA/archteathos-landing`. Contatti e pagine legali usano `info@archteathos.it`, con la stessa P. IVA IT01374730933. La scheda del catalogo, il footer e i dati strutturati collegano il dominio dedicato.

I vecchi indirizzi sotto `/archteathos/` reindirizzano alle corrispondenti pagine di `archteathos.it`. Gli asset storici rimasti in questa cartella non sono utilizzati dalla Pages indipendente.
