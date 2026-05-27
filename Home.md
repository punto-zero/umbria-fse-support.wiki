Questa documentazione fornisce informazioni dettagliate su come interagire con le API FSE, tra cui autenticazione, endpoint disponibili, formati di richiesta/risposta e gestione degli errori.

Le API sono strutturate tramite URL orientati alle risorse, ritornano risorse in formato JSON e usano i codici di risposta e i metodi secondo standard HTTP.

> [!NOTE]
> **TEST**
>
> Base URL: `https://api-salute-test.regione.umbria.it`
>
> Repository ID: `2.16.840.1.113883.2.9.2.100.4.5.2`

> [!NOTE]
> **PRODUZIONE**
>
> Base URL: `https://api-salute.regione.umbria.it`
>
> Repository ID - Regione (Profilo Sanitario Sintetico e Taccuino): `2.16.840.1.113883.2.9.2.100.4.5.1`
>
> Repository ID - Azienda USL Umbria 1: `2.16.840.1.113883.2.9.2.100.4.5.2`
>
> Repository ID - Azienda USL Umbria 2: `2.16.840.1.113883.2.9.2.100.4.5.3`
>
> Repository ID - Azienda Ospedaliera di Perugia: `2.16.840.1.113883.2.9.2.100.4.5.4`
>
> Repository ID - Azienda Ospedaliera di Terni: `2.16.840.1.113883.2.9.2.100.4.5.5`
>
> Repository ID - Strutture private: `2.16.840.1.113883.2.9.2.100.4.5.11`

> [!IMPORTANT]
> I tipi di dato che vengono utilizzati seguono lo standard HL7 nel formato e le regole dell'Affinity domain Italia per la struttura. Per maggiori informazioni visitare:
> * [HL7 tipi di dato](https://hl7-definition.caristix.com/v2/HL7v2.5.1/DataTypes)
> * [Parametri GTW Nazionale](https://github.com/ministero-salute/it-fse-support/blob/main/doc/integrazione-gateway/README.md#13-drilldown-parametri-di-input)
> * [Affinity Domain Italia 2.6.1](https://www.fascicolosanitario.gov.it/sites/default/files/public/media/AffinityDomainItalia_v2.6.1.pdf)
>
> Con l'eccezione dei seguenti valori che devono rispettare la specifica regionale
> 
> <table>
>   <tr>
>    <td colspan="2" ><strong>IDENTIFICATIVO DOCUMENTO</strong></td>
>   </tr>
>   <tr>
>    <td><strong>PARAMETRO</strong></td>
>    <td><code>identificativoDoc</code></td>
>   </tr>
>   <tr>
>    <td><strong>DESCRIZIONE</strong></td>
>    <td>Da Affinity Domain, il metadato uniqueId deve essere strutturato nel seguente modo: 2.16.840.1.113883.2.9.2.[REGIONE].4.4^X, dove X rappresenta una specifica istanza di documento presente in regione. Per Regione Umbria il codice istanza X può essere generato in due diversi formati:<br/>
>       <ul>
>          <li>UUID</li>
>          <li>[CODICE_STRUTTURA].[IDENTIFICATIVO_DOCUMENTO_STRUTTURA]</li>
>       </ul>
>       Nel caso di utilizzo del secondo formato è in carico alla struttura inviante garantire l'univocità dell'identificativo del documento. Il codice struttura utilizzato deve essere compilato come da Affinity Domain Italia.
> </td>
>   </tr>
>   <tr>
>    <td><strong>ESEMPIO</strong></td>
>    <td>2.16.840.1.113883.2.9.2.100.4.4^9910967b-984d-4275-a7d2-0aeb7e0a37db<br/>
>    2.16.840.1.113883.2.9.2.100.4.4^100202123456.12345678901234567890</td>
>   </tr>
> </table>
> <table>
>   <tr>
>    <td colspan="2" ><strong>IDENTIFICATIVO SOTTOMISSIONE</strong></td>
>   </tr>
>   <tr>
>    <td><strong>PARAMETRO</strong></td>
>    <td><code>identificativoSottomissione</code></td>
>   </tr>
>   <tr>
>    <td><strong>DESCRIZIONE</strong></td>
>    <td>Metadato che rappresenta l’identificativo univoco dell’oggetto XDSSubmissionSet. Da Affinity Domain deve essere strutturato nel seguente modo: 2.16.840.1.113883.2.9.2.[REGIONE oppure INI].4.3.X, dove X rappresenta una specifica istanza di XDSSubmissionSet. Per Regione Umbria il codice istanza X deve essere generato secondo il formato: TIMESTAMP_MILLISECONDI.RANDOM_6_CIFRE Per ottenere un OID valido ciascuna porzione di OID (sezione tra due punti) può valere "0" ma se composto da più cifre non può iniziare con "0" quindi il numero random va generato tra 100000 e 999999. Il timespamp deve essere indicato nel formato yyyyMMddHHmmssSSS (sintassi Java) come da esempio
> </td>
>   </tr>
>   <tr>
>    <td><strong>ESEMPIO</strong></td>
>    <td>2.16.840.1.113883.2.9.2.100.4.3.20240923082141123.123456</td>
>   </tr>
> </table>

# Assistiti di test
In ambiente di test devono essere utilizzati i seguenti codici fiscali:

* CRSMRM80A01G478X
* CRSMRD80A41G478S

# Autenticazione
Le API FSE usano il medesimo metodo di autenticazione definito dalle specifiche nazionali [FSE2.0](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#23-note-su-autenticazione-e-token-jwt)

Ogni client quindi dovrà essere in possesso di 2 certificati X.509

1. **autenticazione** - Certificato client utilizzato per MTLS
2. **firma** - Certificato utilizzato per la firma dei 2 token presenti in header

> [!IMPORTANT]
> Il middleware regionale è configurato con la modalità [trasporto regionale, firma produttore](https://github.com/ministero-salute/it-fse-support/tree/main/doc/middleware-regionale#21-caso-1-trasporto-regionale-firma-produttore) quindi i token vengono inoltrati al gateway nazionale senza subire trasformazioni. E' pertanto necessario che i token JWT siano esattamente come previsto dal gateway nazionale; in particolare il claim audience deve assumere i seguenti valori:
>
> **test** https://modipa-val.fse.salute.gov.it/govway/rest/in/FSE/gateway/v1
>
> **produzione** https://modipa.fse.salute.gov.it/govway/rest/in/FSE/gateway/v1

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
