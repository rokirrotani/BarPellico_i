<a href="https://www.caffepellico.it/">
  <img src="assets/caffe-pellico.jpg" alt="Caffè Pellico, Saluzzo — Sito web e menù digitale" width="100%">
</a>

<p align="center">
  <strong><a href="https://www.caffepellico.it/">Visita il sito</a></strong> &nbsp; · &nbsp;
  <a href="https://www.caffepellico.it/menu-caffetteria">Caffetteria</a> &nbsp; · &nbsp;
  <a href="https://www.caffepellico.it/menu-pranzi">Pranzi</a> &nbsp; · &nbsp;
  <a href="https://www.caffepellico.it/menu-bevande">Bevande</a>
</p>

# Caffè Pellico · Sviluppo full stack

Ho progettato, sviluppato e pubblicato il sito del **Caffè Pellico di Saluzzo**, dal menù consultabile via QR code al pannello di gestione, dalle API REST al deploy su Linux.

La scelta centrale è stata separare **la pubblicazione del software dall’aggiornamento del menù**. Il QR code punta a un indirizzo stabile. Quando il personale cambia un prezzo, il nuovo valore è disponibile alla successiva apertura della pagina, senza ricompilare il frontend o ristampare i codici sui tavoli.

| Area | Tecnologie | Scelta progettuale |
| :--- | :--- | :--- |
| Frontend | React 18, React Router 6, Vite 7, CSS | Caricare il codice di ogni pagina su richiesta e condividere i componenti dei tre menù. |
| Backend | Node.js, Express 4, JavaScript ES modules | Esporre API distinte per la consultazione pubblica e le operazioni del personale. |
| Dati | MySQL, InnoDB, mysql2 | Riutilizzare le connessioni e separare le query SQL dalla struttura delle risposte JSON. |
| Accessi | bcryptjs, JWT, Helmet, CORS | Verificare l’identità sul server prima di consentire modifiche o mostrare le statistiche. |
| Produzione | Ubuntu, Nginx, systemd, Let’s Encrypt | Servire frontend e API sullo stesso dominio HTTPS, con un processo dedicato per Node.js. |

[Architettura](#architettura) · [Interfaccia mobile](#interfaccia-mobile) · [Pannello di gestione](#pannello-di-gestione) · [API e dati](#api-e-dati) · [Deploy e verifiche](#deploy-e-verifiche)

## Architettura

<img src="assets/architettura.svg" width="100%" alt="Il browser raggiunge Nginx via HTTPS. Nginx serve la build Vite e inoltra le richieste API a Express, che interroga MySQL.">

Quando un cliente apre [Pranzi](https://www.caffepellico.it/menu-pranzi) dal QR code, Nginx serve al browser i file dell’applicazione React. Il componente `MenuDynamic` richiede poi `GET /api/menu/pranzi` per ottenere categorie, piatti e prezzi.

Il client usa `fetch` con `cache: 'no-store'` e Express imposta `Cache-Control: no-store` sulle risposte API. Il browser richiede quindi il listino a ogni apertura. Per vedere una variazione su una pagina già aperta occorre ricaricarla.

## Interfaccia mobile

<img src="assets/menu-mobile.jpg" alt="Caffetteria, Pranzi e Bevande su smartphone con indice delle categorie e navigazione fissa in basso" width="100%">

**Una sola interfaccia per tre carte.** `MenuDynamic` gestisce la richiesta e i suoi stati. `MenuPage` ricava l’indice e le sezioni dallo stesso elenco di categorie. La carta dei vini può mostrare produttori e descrizioni, mentre la caffetteria mantiene una lista compatta.

**Caricamento su richiesta.** Con `React.lazy` e `Suspense`, Vite genera moduli separati per le pagine. Chi apre il menù dal tavolo evita di scaricare il codice della dashboard. La homepage usa immagini WebP diverse per telefono e desktop e rinvia il caricamento delle foto più in basso.

**Connessioni lente.** Se la richiesta supera 12 secondi, `AbortController` la interrompe e l’interfaccia offre il comando **Riprova**. Quando il visitatore cambia pagina, React annulla anche la richiesta rimasta in sospeso.

Il [modulo di contatto](https://www.caffepellico.it/contatti) prepara la richiesta di prenotazione e la apre in WhatsApp. Il cliente può rileggerla prima dell’invio e concordare i dettagli con il locale in chat.

## Pannello di gestione

Il personale può inserire, modificare e rimuovere le voci dei tre menù. La dashboard affianca all’editor le pagine più viste, la classifica dei menù e i clic verso i canali social.

<img src="assets/pannello-demo.jpg" alt="Pannello di amministrazione con statistiche a sinistra ed editor della caffetteria a destra" width="100%">

*Schermata dell’applicazione eseguita in locale con un profilo dimostrativo. Le visualizzazioni e i clic provengono dalle prove di integrazione.*

### Come viene verificata una modifica

Quando il personale cambia il prezzo di un piatto, il pannello esegue un controllo in tre passaggi.

1. Invia `PATCH /api/admin/menu/item/:itemId`. Express verifica il token e il controller seleziona i campi ammessi.
2. Dopo la scrittura, il client richiede l’elenco aggiornato e individua la voce tramite il suo ID.
3. Confronta nome, descrizione, produttore e prezzo con i valori inseriti. Se i dati divergono, segnala che la verifica è fallita.

La rilettura aggiunge una richiesta per salvataggio. In cambio, la conferma che vede il personale si basa sui dati restituiti dal server.

### Autenticazione e statistiche

- **Autenticazione.** `bcryptjs` confronta la password con l’hash memorizzato. Al login, il server rilascia un JWT valido otto ore. `AdminProtectedRoute` gestisce la navigazione nel browser e il middleware `requireAuth` verifica il token sulle API riservate.
- **Controlli HTTP.** Helmet imposta gli header di sicurezza, CORS usa l’origine configurata e un gestore centralizzato restituisce un errore generico al client in caso di eccezioni interne.
- **Statistiche interne.** Il frontend invia gli eventi dopo il consenso. `ViewTracker` usa `sessionStorage` per scartare visualizzazioni consecutive della stessa pagina entro cinque secondi. Un errore nel tracciamento lascia il menù consultabile.

## API e dati

Il backend restituisce **due rappresentazioni degli stessi dati**. Il sito pubblico riceve categorie con foto, note e articoli già raggruppati. L’editor riceve una lista di righe con identificativi stabili, così può aggiornare una singola voce.

| Livello | Responsabilità nel progetto |
| :--- | :--- |
| Route e middleware | Associano metodo e percorso al controller e verificano l’accesso alle operazioni riservate. |
| Controller | Validano l’input e applicano le regole del menù. Per esempio, i dolci del giorno chiudono sempre la carta dei pranzi. |
| Data Access Object | `MenuDAO`, `AuthDAO` e `AnalyticsDAO` isolano le operazioni di lettura e scrittura. |
| Data Transfer Object | `MenuItemDTO` e `MenuCategoryDTO` trasformano le righe SQL nella struttura usata dal sito. `AdminDTO` espone solo i campi del profilo. |

**Modello dei prezzi.** Il listino include voci come «da 10 a 12 EUR». Per questo `menu_items.price` è un campo testuale. Il sistema conserva la dicitura mostrata al cliente. Per calcolare totali o gestire pagamenti servirebbero importi numerici separati.

<details>
<summary><strong>Contratto HTTP e codici di risposta</strong></summary>

Tutti i percorsi hanno prefisso `/api`. Le operazioni riservate richiedono un token Bearer.

| Metodo e percorso | Accesso | Funzione |
| :--- | :--- | :--- |
| `GET /menu/:menuType` | Pubblico | Restituisce uno dei tre menù con le categorie ordinate. |
| `POST /auth/login` | Pubblico | Verifica le credenziali e restituisce token e profilo. |
| `GET /auth/me` | Riservato | Recupera il profilo autenticato. |
| `GET /admin/menu/:menuType/items` | Riservato | Carica le voci modificabili. |
| `POST /admin/menu/:menuType/items` | Riservato | Crea una voce con nome, prezzo e categoria. |
| `PATCH /admin/menu/item/:itemId` | Riservato | Aggiorna i campi forniti. |
| `DELETE /admin/menu/item/:itemId` | Riservato | Rimuove la voce selezionata. |
| `POST /analytics/view` | Pubblico | Registra una visualizzazione. |
| `POST /analytics/social-click` | Pubblico | Registra un clic verso Instagram, Facebook o WhatsApp. |
| `GET /analytics/summary` | Riservato | Restituisce totali e classifiche. |
| `GET /health` | Pubblico | Verifica che il processo HTTP risponda. |

La creazione restituisce `201`. Una voce priva dei campi obbligatori produce `400`, una richiesta riservata senza token valido restituisce `401` e un menù pubblico inesistente restituisce `404`.

</details>

<details>
<summary><strong>Persistenza, concorrenza e sviluppo locale</strong></summary>

In produzione, `mysql2/promise` gestisce un pool di massimo dieci connessioni. Le query usano parametri per i valori e una lista di colonne ammesse per costruire gli aggiornamenti parziali.

- `menu_items` contiene articoli, categorie, ordine e metadati di presentazione.
- `admins` conserva i profili e gli hash delle password.
- `page_views` e `social_clicks` raccolgono gli eventi che la dashboard aggrega con `COUNT` e `GROUP BY`.

All’avvio, il backend crea le tabelle mancanti e carica il menù iniziale solo se la tabella è vuota. In locale, `DB_MODE=file` permette di eseguire le stesse API su JSON. Una coda serializza le scritture nel processo Node.js e ogni aggiornamento passa da un file temporaneo prima di sostituire la copia precedente.

</details>

## Deploy e verifiche

In sviluppo, `concurrently` avvia client e server insieme. Il proxy di Vite inoltra `/api` a Express, mantenendo gli stessi percorsi usati in produzione. `dotenv` carica la configurazione e Morgan registra le richieste HTTP. Per i materiali da tavolo, il progetto usa `qrcode` e PDFKit.

Sul VPS Ubuntu, Nginx serve la build statica e termina HTTPS con un certificato Let’s Encrypt. Il backend gira come servizio `systemd` con riavvio automatico. La procedura di rilascio prevede la build del frontend, il riavvio del servizio, il controllo della configurazione Nginx e la verifica dei servizi.

### Risultati delle prove locali

| Verifica | Risultato |
| :--- | :--- |
| Build di produzione con Node.js 22 e Vite 7.3.1 | 65 moduli trasformati. Il file JavaScript principale pesa 61,25 kB con gzip, esclusi i moduli caricati su richiesta e le immagini. |
| Consultazione e accessi | Tutti e tre i menù restituiscono categorie. Verificati anche i casi `400`, `401` e `404`. |
| Ciclo di modifica | Creazione di una voce, aggiornamento del prezzo, rilettura dal pannello e dal menù pubblico, eliminazione e verifica della rimozione. |
| Statistiche | Sei visualizzazioni inviate in parallelo e un clic hanno prodotto i totali e la classifica attesi. |

Le prove HTTP comprendono **24 richieste** su un’istanza locale con dati di esempio e `DB_MODE=file`. MySQL e il VPS di produzione sono esclusi da queste prove.

---

<a href="https://www.caffepellico.it/chi-siamo">
  <img src="assets/saluzzo.jpg" alt="Il Caffè Pellico visto dalla vetrina, uno spritz al banco e la sala al piano superiore" width="100%">
</a>

<p align="center">
  <a href="assets/homepage-desktop.jpg">Homepage su desktop</a> &nbsp; · &nbsp;
  <a href="https://www.caffepellico.it/chi-siamo">Il locale</a> &nbsp; · &nbsp;
  <a href="https://www.caffepellico.it/contatti">Corso Italia 75, Saluzzo</a>
</p>
