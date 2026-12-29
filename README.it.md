# piumaStream

Interfaccia web multilingua per Plex e TV in diretta, installabile sul proprio server e pensata per Amazon Echo Show e il browser Amazon Silk, utilizzabile anche su smartphone, tablet e browser desktop.

Website: https://r3tro80.github.io/piumastream/ · Repository: `piumastream`.

[English](README.md) · [Novità](CHANGELOG.md) · [Sicurezza](SECURITY.md) · [Licenze di terze parti](THIRD-PARTY-NOTICES.md)

## Sostieni il progetto

piumaStream è gratuito e open source. Se ti piace utilizzarlo, puoi sostenerne lo sviluppo con un contributo volontario. Tutte le funzionalità rimangono gratuite per tutti.

[♡ Tip su Ko-fi](https://ko-fi.com/r3tro80)

## Novità della 1.2.0

- HLS.js 1.7.5 e tutti e sette i font WOFF2 sono inclusi localmente. Nessun CDN esterno è necessario per caricare l'interfaccia o riprodurre un flusso HLS raggiungibile in rete locale.
- Popup centrale di ripresa con countdown configurabile e pulsanti Riprendi da e Comincia da capo; barra inferiore del player più pulita.
- Piuma e scritta Stream seguono il colore accent del tema anche in anteprima; spigolo vivo nell'angolo inferiore destro del menu delle copertine.
- Timeout di otto secondi per la playlist TV facoltativa: una playlist esterna irraggiungibile non blocca indefinitamente l'avvio.

## Funzioni

Ricerca e navigazione Plex, continua a guardare, riprodotti di recente, ripresa, autoplay, qualità di transcodifica, audio e sottotitoli, stato di visione, informazioni e scansione librerie. Dieci slot TV configurabili, importazione M3U, dieci temi e cinque lingue. Menu delle locandine con effetto pagina ripiegata (grafica 48 px, area tattile 44 px) e comando fullscreen dell’intera pagina.

## Installazione

Scaricare `piumaStream-v1.2.0.zip` dalla sezione Releases del repository.

1. Copiare i file in una cartella dedicata del server web con PHP (consigliato PHP 8.2).
2. Copiare `config.example.xml` in `config.xml` oppure lasciare che `config.php` lo crei al primo avvio. Consentire al processo PHP la scrittura necessaria.
3. Limitare l'accesso agli utenti fidati e impedire l'accesso HTTP diretto a `config.xml`. Consultare [SECURITY.md](SECURITY.md).
4. Aprire `index.html` tramite HTTP/HTTPS, non come file locale.
5. Configurare Plex e/o i canali TV dalle impostazioni e salvare.

Solo per reti private fidate: non esporre direttamente l’applicazione su Internet. Non sono inclusi token personali o flussi TV. Utilizzare solo sorgenti autorizzate. Il browser deve raggiungere il server Plex e i flussi; CORS, HTTPS, DRM e codec possono limitare la riproduzione. HLS.js 1.7.5 e i font sono distribuiti localmente con le rispettive licenze.

## Funzionamento in rete locale

L'interfaccia, l'orologio, le traduzioni e le dipendenze incluse vengono caricati dal proprio server. Per la riproduzione Plex locale, il browser deve raggiungere l'applicazione PHP e Plex Media Server, che deve consentire l'accesso richiesto. Internet può essere necessario per i servizi dell'account Plex, i flussi remoti, le playlist, i loghi di terzi o i metadati. Il timeout di una playlist esterna è di otto secondi. Non è un'app completamente offline: non utilizza un service worker per memorizzare contenuti o credenziali.

## Traduzioni

Usare `translator-template.xml`, impostare il locale e compilare le traduzioni senza modificare ID, source e segnaposto. Salvare il file nella cartella `languages/`. Inglese come lingua di fallback. I titoli e le trame dei contenuti rimangono nella lingua dei metadati della libreria Plex.

## Screenshot

Galleria di riferimento: screenshot reali della versione 1.1.0 e fotografie di un Echo Show fisico. Alcuni dettagli grafici (come il popup di ripresa e il logo dinamico) differiscono nella 1.2.0. Gli esempi mostrano un’installazione configurata privatamente; loghi, locandine e contenuti di terzi non sono distribuiti come risorse dell’applicazione. Indirizzi del server e dei flussi oscurati.

![Home desktop – tema piumaStream](docs/assets/screenshots/01-home-desktop.webp)

![Home su Echo Show reale](docs/assets/screenshots/11-echo-show-home.webp)

[Informazioni contenuto – tema Azure](docs/assets/screenshots/02-content-information.webp) · [Riproduzione Plex – tema Azure](docs/assets/screenshots/03-plex-playback.webp) · [TV in diretta – tema Azure](docs/assets/screenshots/04-live-tv.webp) · [Impostazioni e temi – tema Netflix (valori privati oscurati)](docs/assets/screenshots/05-settings.webp) · [Serie e stagioni – tema Netflix](docs/assets/screenshots/06-series-browsing.webp) · [Layout orizzontale compatto](docs/assets/screenshots/07-tablet-layout.webp) · [Layout verticale smartphone](docs/assets/screenshots/08-mobile-layout.webp) · [Slot TV e playlist (indirizzi dei flussi oscurati)](docs/assets/screenshots/09-tv-settings.webp) · [Riproduzione Plex su Echo Show reale](docs/assets/screenshots/10-echo-show-playback.webp)

## Licenza

Il codice originale del progetto è distribuito con [licenza MIT](LICENSE). Le risorse di terzi mantengono le rispettive licenze; HLS.js è Apache-2.0 e i font OFL-1.1. Consultare [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) e le licenze e i checksum nella cartella `assets/vendor/`. piumaStream è un progetto indipendente e open source, non affiliato, approvato o sponsorizzato da Plex o Amazon. Plex, Amazon, Echo Show, Amazon Silk e gli altri marchi e risorse di terzi appartengono ai rispettivi proprietari e i marchi sono citati solo per indicare la compatibilità. I loghi delle emittenti della configurazione privata non sono inclusi in attesa di verifica dei diritti.

## Aggiornamento dalla 1.1.0

Eseguire un backup dell'installazione esistente, in particolare del proprio `config.xml` privato. Estrarre la 1.2.0 sopra i file pubblici esistenti, preservando `config.xml` e la configurazione dei loghi privati. Copiare per intero la nuova cartella `assets/vendor/` e ricaricare la pagina senza cache. Non occorre migrare l'XML o modificare credenziali, librerie, lingua e slot TV. Non è necessario installare npm o compilare il progetto.

## Aggiornamento dalla 1.0.0

Eseguire un backup dell’applicazione e conservare il proprio `config.xml` privato. Prima dell’avvio rinominare manualmente i tag di apertura e chiusura della radice in `piumastreamConfig` e, se desiderato, spostare `activeLanguage` e `activeTheme` in cima come nell’esempio. Se il logo Plex di una versione preliminare usa `id="plex"`, sostituirlo con `tvg-id="plex"`. Sostituire i file pubblici e aggiungere `assets/` e `manifest.webmanifest`. Il tema grafite e azzurro tenue è il predefinito delle nuove installazioni; la selezione già salvata viene rispettata. Per cambiarla selezionare **piumaStream (Predefinito)** nelle impostazioni e salvare. Il vecchio tema è disponibile come **Plex**, con lo stesso ID XML. Nessuna migrazione di credenziali o contenuti. Il manifest dichiara icone e avvio standalone; installabilità e fullscreen dipendono dal browser e dal contesto sicuro. Non è previsto un service worker offline.

### Loghi SVG personalizzati facoltativi

Nella sezione `svgLogos` del proprio `config.xml`, aggiungere un elemento `logo` per ogni SVG utilizzando l'attributo `tvg-id` e inserendo il codice SVG nel CDATA. I loghi televisivi sono selezionati in base al TVG-ID del canale. L'identificativo riservato `tvg-id="plex"` indica il logo facoltativo del pulsante Plex; se assente o non valido, compare PLEX. Consultare `config.example.xml` per il formato. Utilizzare esclusivamente SVG autorizzati e non pubblicare la configurazione privata.
