# pesentiNodeJsWsMiddleware
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/pesentiNodeJsWsMiddleware)

> ⚠️ this repo is part of a group of repo that connect together so use to have a better understanding of the system before seeing this repo: https://github.com/Laaouatni/pesentiSmartParkingSystem

Middleware Node.js/TypeScript che collega tramite WebSocket i client del
progetto di parcheggio Pesenti: applicazione della fotocamera, telecomando
browser e firmware ESP32.

Il servizio non contiene la logica di rilevamento dei posti, non controlla i
cancelli e non gestisce la memoria applicativa. Riceve ogni payload da un client
connesso e lo reinvia agli altri client, creando un semplice canale broadcast
per il sistema distribuito.

## Ruolo nel sistema

```mermaid
flowchart LR
    Camera["App camera<br/>HTML, CSS, JavaScript"] -->|"slotsCameraInput:..."| Relay["Middleware WebSocket"]
    Remote["Telecomando web<br/>ingresso: / uscita:"] --> Relay
    Relay -->|"broadcast a altri client"| ESP["ESP32<br/>LED e servomotori"]
    ESP -->|"comunicazione WebSocket"| Relay
```

Il mittente non riceve il proprio payload dal server. Tutti gli altri client
connessi lo ricevono senza conoscere l'identità del mittente.

### Componenti correlati

- [Client ESP32](https://github.com/Laaouatni/pesentiEsp32ClientParcheggio)
- [Applicazione fotocamera](https://github.com/Laaouatni/pesentiCameraParcheggioApp)
- [Telecomando web](https://github.com/Laaouatni/pesentiTelecomandoParcheggio)
- [Repository contenitore](https://github.com/Laaouatni/pesentiSmartParkingSystem)
- [Documento di progetto e materiali](https://docs.google.com/document/d/1FFdVeKuMIhmwBgXV3jw8s4W6VjJ6XbyIKw_SbB01VEA/edit?usp=drivesdk)

## Tecnologie

- Node.js
- TypeScript
- HTTP server nativo di Node.js
- libreria [`ws`](https://github.com/websockets/ws)
- TypeScript compiler
- pnpm lockfile
- Heroku Procfile

Dipendenze dichiarate in `package.json`:

- `ws`
- `@types/ws`
- `typescript`
- `@types/node`

Non è utilizzato Express, né sono implementate route HTTP REST o autenticazione.

## Struttura del codice

```text
.
├── index.ts
├── logic.ts
├── package.json
├── pnpm-lock.yaml
├── Procfile
└── tsconfig.json
```

### `index.ts`

Il punto di ingresso:

1. importa `thisLogic` da `logic.ts`;
2. registra un handler per `uncaughtException`;
3. avvia `thisLogic()`;
4. stampa messaggi informativi prima e dopo l'avvio.

L'handler delle eccezioni usa soltanto `console.log` e non esegue una strategia
di riavvio interna. Il comportamento dipende quindi dal runtime esterno:
Heroku o il processo locale devono gestire la vita del processo.

### `logic.ts`

`thisLogic()` crea:

1. un HTTP server con `createServer()`;
2. un `WebSocketServer` sopra lo stesso server;
3. un `Set<WebSocket>` per i client attualmente connessi.

Alla connessione:

- il WebSocket viene aggiunto al `Set`;
- viene registrato un handler per i messaggi;
- viene registrato un handler per la chiusura.

Alla ricezione di un messaggio:

1. il server percorre tutti i client;
2. ignora il client mittente;
3. ignora i client con stato `WebSocket.CLOSED`;
4. reinvia il payload originale agli altri client con `send(thisMessage)`.

Alla chiusura, il client viene rimosso dal set.

## Comportamento del relay

Il servizio usa una topologia semplice:

- ogni payload viene inviato come messaggio senza trasformazione;
- il mittente viene escluso dal broadcast;
- non viene eseguito parsing JSON;
- non viene verificata una chiave, una stanza o un ruolo;
- non viene mantenuta una cronologia dei messaggi;
- non viene controllato chi può inviare o ricevere;
- i payload binari vengono reinviati senza conversione;
- i payload testuali vengono reinviati così come sono ricevuti.

Questo codice presuppone che i client usino già la convenzione testuale
`chiave:valore` del sistema di parcheggio.

## Protocollo utilizzato dalle applicazioni

Il server non implementa le chiavi; si limita a propagare i payload. Le
applicazioni devono interpretare il testo ricevuto. Le chiavi osservate nei
componenti del sistema sono:

| Payload | Mittente atteso | Destinatario | Effetto atteso |
| --- | --- | --- | --- |
| `slotsCameraInput:0,1,0,0,1,0,0,1,0` | Camera | ESP32 e altri client | Aggiornamento dei nove stati dei posti |
| `ingresso:1` | Telecomando | ESP32 | Apertura del cancello d'ingresso |
| `ingresso:0` | Telecomando | ESP32 | Chiusura del cancello d'ingresso |
| `uscita:1` | Telecomando | ESP32 | Apertura del cancello d'uscita |
| `uscita:0` | Telecomando | ESP32 | Chiusura del cancello d'uscita |

Il protocollo è basato su stringhe e separatore `:`. Il middleware non valida
le chiavi, i valori, il formato dei payload o i vincoli applicativi.

## Porta e avvio

La porta viene letta da `process.env.PORT`. Se la variabile non è definita,
viene usata `8080`.

### Avvio locale

```bash
pnpm install
pnpm start
```

Lo script `start` in `package.json` esegue prima:

```bash
npx tsc index.ts --esModuleInterop
```

Poi avvia:

```bash
node index.js
```

È importante notare che il comando compila `index.ts` da solo. Poiché
`index.ts` importa `./logic`, TypeScript produce anche `logic.js` come parte
della compilazione. Entrambi i file JavaScript vengono quindi creati nella
directory del progetto.

Il file `.gitignore` esclude `node_modules/` e tutti i file `*.js`, quindi i
JavaScript compilati non fanno parte della sorgente versionata.

### Modalità pnpm

Il repository contiene `pnpm-lock.yaml`. npm può comunque installare le
dipendenze dichiarate in `package.json`, ma pnpm è coerente con il lockfile.

```bash
corepack enable
pnpm install
pnpm start
```

## Deploy su Heroku

Il repository contiene un `Procfile`:

```text
web: npx tsc index.ts --esModuleInterop && node index.js
```

Heroku deve assegnare `PORT` all'app. Il server usa `process.env.PORT`,
quindi l'applicazione può restare sulla porta assegnata dalla piattaforma.

La configurazione attuale non usa:

- HTTPS/TLS configurato direttamente da Node.js;
- certificati del server;
- proxy o reverse proxy della libreria;
- origine CORS;
- gestione delle credenziali;
- redistribuzione tra più istanze;
- persistenza di WebSocket o Redis.

Su Heroku la connessione WebSocket deve essere servita sullo stesso endpoint
HTTP configurato dal deploy. Il client ESP32 usa WSS verso l'host del servizio
alla porta 443.

## Configurazione TypeScript

`tsconfig.json` configura:

- target ECMAScript 2017;
- moduli CommonJS;
- controllo strict;
- interop con moduli CommonJS;
- librerie DOM;
- `outDir` impostato su `dist`;
- inclusione dei file `*.ts` e `*.tsx` della directory principale;
- esclusione di `node_modules` e `__tests__`.

`outDir` e lo script `start` sembrano descrivere due modalità di compilazione
diverse:

- `tsconfig.json` indica `dist`;
- lo script può usare `npx tsc index.ts ...`, che ignora la configurazione
  relativa all'output e genera `index.js` e `logic.js` accanto ai file sorgente.

Il comando attuale deve quindi essere considerato il comportamento effettivo
per sviluppo e deploy, indipendentemente dalla configurazione `outDir`.

## Gestione degli errori

Esiste un handler globale per `uncaughtException`:

```text
restarto il server a causa dell'errore: ...
```

La gestione stampa l'errore ma non:

- chiude esplicitamente i client;
- chiude il server;
- elimina lo stato dal set;
- avvia un processo riavviato;
- registra separatamente l'origine dell'eccezione;
- usa un logger strutturato.

Il runtime del processo è responsabile del riavvio o del comportamento
successivo all'eccezione.

I singoli messaggi non sono racchiusi in try/catch. Un'eccezione durante il
processing o durante `send()` può arrivare al handler globale se non viene
intercettata altrove.

## Lancio manuale tramite WebSocket

Da un client WebSocket compatibile è possibile collegarsi al server. L'esempio
seguente suppone un deployment locale sulla porta 8080:

```javascript
const socket = new WebSocket("ws://localhost:8080");

socket.addEventListener("open", () => {
  socket.send("ingresso:1");
});

socket.addEventListener("message", (event) => {
  console.log(event.data);
});
```

Un secondo client riceverà il payload. Il primo client non lo riceverà come
eco dal server.

Il formato è indipendente dal protocollo HTTP. La porta e il server possono
essere verificati con il processo in ascolto e con i log:

```text
🚀 WebSocket server in ascolto PORTA 8080
```

## Limiti attuali

- Nessuna autenticazione o autorizzazione.
- Nessuna distinzione tra fotocamera, telecomando ed ESP32.
- Nessuna stanza o partizione dei client.
- Nessuna validazione dei payload.
- Nessun controllo del tipo di messaggio.
- Nessun ack o conferma applicativa.
- Nessuna persistenza dei dati.
- Nessun elenco dello stato più recente.
- Nessuna riconnessione implementata dal middleware.
- Nessun heartbeat/ping configurato dal codice.
- Nessun limite di payload o rate limit.
- Nessuna gestione esplicita di client lenti.
- Nessun buffer o backlog applicativo.
- Nessuna replica distribuita tra più istanze.
- Nessun protocollo di riassegnazione dei client dopo il riavvio.
- Un solo set in memoria; il contenuto viene perso al riavvio.
- Lo script di avvio lascia in locale file JavaScript compilati non versionati.
- `uncaughtException` registra l'errore ma non contiene una politica completa
  di shutdown e restart.
- Il progetto non contiene test automatici.

Questi limiti non impediscono al prototipo di trasmettere comandi in tempo
reale, ma richiedono una progettazione ulteriore per uso pubblico o produzione.

## Esperimenti e storia

La cronologia Git contiene dieci commit tutti concentrati il 14 aprile 2025.
Molti sono checkpoint di sviluppo (`save`) e non rappresentano release
stabili.

Gli esempi di evoluzione mostrati dai messaggi sono:

- progetto iniziale;
- importazione dello stesso middleware da un repository precedente;
- prova di un endpoint semplice su Vercel;
- esperimento con CommonJS e `require`;
- tentativo di portare il server su Heroku;
- aggiunta della libreria `ws`;
- revisione fino alla versione attuale.

I commit `using require instead of import` e quelli successivi mostrano che
il deploy era stato affrontato sperimentalmente, confrontando import ES
modules, CommonJS e procedure di compilazione TypeScript.

La soluzione attuale usa ES import in TypeScript, compilazione TypeScript verso
JavaScript e il server `ws`.

## Sicurezza

Il server accetta tutte le connessioni WebSocket senza:

- controllo dell'host;
- password;
- token;
- sessione;
- elenco autorizzato di origini;
- verifica del ruolo.

Non esporre il relay su un dominio pubblico senza aggiungere autenticazione,
chiusura delle connessioni non autorizzate, validazione dei payload e limiti
operativi. I valori inviati al firmware possono modificare lo stato dei
cancelli, quindi un sistema reale deve controllare chi può inviare i comandi.
