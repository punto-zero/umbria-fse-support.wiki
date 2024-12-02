# Documentazione REST API

Questa documentazione fornisce informazioni dettagliate su come interagire con le API FSE, tra cui autenticazione, endpoint disponibili, formati di richiesta/risposta e gestione degli errori.

Le API sono strutturate tramite URL orientati alle risorse, ritornano risorse in formato JSON e usano i codici di risposta e i metodi secondo standard HTTP.

> [!NOTE]
> BASE URL
>
> `https://fse-api-test.regione.umbria.it`



> [!NOTE]
> REPOSITORY ID
>
> `2.16.840.1.113883.2.9.2.100.4.5.2`

# Autenticazione
Le API FSE usano il medesimo metodo di auntenticazione definito dalle specifiche nazionali [FSE2.0](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#23-note-su-autenticazione-e-token-jwt)

Ogni client quindi dovrà essere in possesso di 2 certificati X.509

1. **autenticazione** - Certificato client utilizzato per MTLS
2. **firma** - Certificato utilizzato per la firma dei 2 token presenti in header

## Token JWT
Per la loro struttura e definizione rimandiamo alle [specifiche nazionali](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#131-campi-contenuti-nei-jwt).

### Auth
JWT presente nell'header `Authorization` con informazioni dell'utente che sta eseguendo la richiesta.

### Signature 
JWT presente nell'header `FSE-JWT-Signature` con informazioni a corredo della richiesta.

# Errori
FSE API utilizza codici di risposta HTTP convenzionali per indicare il successo o il fallimento di una richiesta API. 
In generale: 
* I codici nell'intervallo `2xx` indicano il successo. 
* I codici nell'intervallo `4xx` indicano un errore il cui motivo è indicato dalle informazioni fornite (ad esempio, un parametro obbligatorio è stato omesso, ecc.). 
* I codici nell'intervallo `5xx` indicano un errore con i server FSE. (Non dovrebbero accadere)

La struttura ritornata segue lo standard RFC 7807 Problem Detail
```json
{
    "type":"mw/validation-error",
    "title":"InvalidRequestContent",
    "status":400,
    "detail":"Request content not conform to API specification"
}
``` 

# Paginazione
Alcuni endpoint sono paginati di default, ovvero ritornano solo una parte della risposta. Questo per poter gestire al meglio risposte composte da parecchi dati. Le API di FSE utilizzano la paginazione basata sul cursore tramite i parametri `after` e `before`. Un cursore è rappresentato da una stringa di caratteri e punta ad un elemento della pagina ritornata. Un cursore punta sempre ad un elemento specifico, tuttavia potrebbe perdere di significato se l'elemento in questione viene ad esempio cancellato. Per questo motivo il client non deve mai salvare il cursore e/o asserire che questo sarà sempre valido in futuro.

Il formato di una risposta paginata è il seguente

```json
{
  "content": [],
  "paging": {
    "cursors": {
      "after": "MTIzNDU2Nzg5",
      "before": "OTg3NjU0MzIx"
    },
    "size": 1234
  }
}
```
## Parametri

* **limit:** Massimo numero di oggetti che possono essere ritornati.
* **after:** Cursore che punta all'ultimo elemento della pagina ritornata.
* **before:** Cursore che punta al primo elemento della pagina ritornata.

# Limitazioni
Di seguito vengono elencate le limitazioni tecniche presenti.

* **[AuthN]** _Certificati_ - Manca la gestione dei certificati (creazione, rinnovo) per la firma dei token e per MTLS. Siamo in attesa di chiarimenti delle specifiche nazionali.
