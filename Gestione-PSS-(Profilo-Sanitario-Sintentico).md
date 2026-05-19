# Regole Generali e Attori
Il PSS viene redatto e aggiornato dal Medico di **Medicina Generale (MMG)** o dal **Pediatra di Libera Scelta (PLS)** dell’assistito (Ruolo FSE: **APR**). 

Nel caso di variazione del MMG/PLS, il PSS deve essere nuovamente redatto dal nuovo medico titolare, in coerenza con quanto previsto dall’art. 4, comma 6 del decreto. 

__Nei casi in cui sia presente un medico sostituto formalmente incaricato__, quest'ultimo è legittimato alla compilazione del PSS, in quanto assimilato al MMG/PLS titolare. Per procedere alla registrazione ufficiale del sostituto, il sistema deve tassativamente invocare l'apposito [Servizio SAR](https://github.com/punto-zero/umbria-sar-support/wiki/Prescrittori#sostituzione-medico).

# Operazioni sul PSS
Di seguito vengono definite le operazioni tecniche necessarie all'orchestrazione del ciclo di vita del PSS.

## Operazione: Recupero PSS
Questa operazione consente di verificare l’esistenza di un PSS attivo per l'assistito, recuperandone sia i dati clinici storici sia i relativi metadati di contesto. Il processo si articola in due step tecnici sequenziali:
1. Chiamata di [recupero metadati](https://github.com/punto-zero/umbria-fse-support/wiki/Metadati#query-metadati) applicando come filtro il **typeCode** relativo.
1. Chiamata di [download documento](https://github.com/punto-zero/umbria-fse-support/wiki/Documenti#download-documento) associato al metadato individuato.

Le modalità di invocazione delle chiamate di recupero (Metadati e Download) variano in base alla relazione tra il medico operante e l'assistito:

### Stesso Medico Titolare / Sostituto
Per l'invocazione delle chiamate è obbligatorio inserire uno specifico claim aggiuntivo all'interno del token di firma, volto a certificare il diritto di accesso sul documento preesistente: `use_subject_as_author` con valore `true`

### Scenario di Nuovo Medico (Subentro Titolare)
* **Caso Consenso alla Consultazione PRESENTE:** La chiamata restituisce l'ultimo PSS attivo. Il sistema applicativo deve pre-popolare la scheda per consentire l'ereditarietà dei dati e dei metadati di interesse (esempio: policy di accesso P99).

* **Caso Consenso alla Consultazione ASSENTE:** La chiamata riceve in risposta un blocco per mancato consenso (codice di errore specifico). Il sistema inibisce il recupero dei dati storici e forza la redazione ex-novo.

## Operazione: Pubblicazione PSS
Questa chiamata viene utilizzata sia per la prima creazione del PSS, sia per l'aggiornamento ordinario (che genera un nuovo documento).
Vanno eseguite le seguenti chiamate:
1. Chiamata di [pubblicazione](https://github.com/punto-zero/umbria-fse-support/wiki/Documenti#pubblicazione-documento)

## Operazione: Rettifica per Errore PSS
Questa chiamata viene utilizzata nel caso in cui l'utente si accorge di un errore presente nel PSS.
Vanno eseguite le seguenti chiamate:
1. Chiamata di [cancellazione](https://github.com/punto-zero/umbria-fse-support/wiki/Documenti#cancellazione-documento)
1. Chiamata di [pubblicazione](https://github.com/punto-zero/umbria-fse-support/wiki/Documenti#pubblicazione-documento)

# Matrice dei Flussi di Lavoro

| Scenario   |      Chiamate da eseguire (In Ordine Sequenziale)   |  Regola di Business Associata |
|----------|:-------------:|------:|
| **Primo Accesso (Nuovo Medico con Consenso)** | 1. Recupero PSS Precedente <br> 2. Pubblicazione PSS | Eredita le informazioni e i metadati di interesse |
| **Primo Accesso (Nuovo Medico SENZA Consenso)** | 1. Recupero PSS Precedente (Esito Negato) <br> 2. Pubblicazione PSS | Creazione ex-novo. Nessun dato ereditato dal passato.|
| **Aggiornamento Ordinario** | 1. Recupero PSS Precedente con claim `use_subject_as_author=true` nel token di firma <br> 2.  Pubblicazione PSS | Il nuovo PSS sostituisce il precedente. Vengono ereditate le policy di sicurezza |
| **Rettifica per Errore** | 1. Cancellazione PSS errato <br> 2. Pubblicazione PSS corretto | Il documento errato viene eliminato; Il nuovo PSS corretto viene pubblicato. |
