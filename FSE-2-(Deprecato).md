> [!WARNING]
> Le API FSE-2 sono deprecate in favore dell'interfaccia comune.
> Per favore guardare le sezioni **Documenti Clinici** o **Metadati**.
> Per poter eseguire la medesima richiesta, over richiesto aggiungere l'header `Fse-Version=2`

La nuova versione del Fascicolo Sanitario Elettronico.

Il formato delle richieste e delle risposte segue quello definito dal [Gateway Nazionale](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway)

# Validazione Documento
Valida se il documento sanitario da inviare è conforme alle specifiche Nazionali.

```
POST /fse2/v1/documents/validation
```
[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#3-servizio-di-validazione)

# Pubblicazione Documento
Pubblica un nuovo documento in uno specifico repository.

```
POST /fse2/v1/repositories/{repositoryId}/documents
```
[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#4-servizio-di-creazione)

# Cancellazione Documento
Elimina il documento

```
DELETE /fse2/v1/repositories/{repositoryId}/documents/{documentUniqueId}
```
[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#5-servizio-di-eliminazione-documento)

# Sostituzione Documento
Sostituisce un documento esistente con quello della richiesta.

```
PUT /fse2/v1/repositories/{repositoryId}/documents/{existingDocumentUniqueId}
```

[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#6-servizio-di-sostituzione-documento)

# Aggiornamento Metadati
Aggiorna i metadati di un documento esistente

```
PUT /fse2/v1/repositories/{repositoryId}/documents/{existingDocumentUniqueId}/metadata
```

[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#7-servizio-di-aggiornamento-metadati)

# Validazione e Pubblicazione
Valida e Pubblica il documento in un unico step.

```
POST /fse2/v1/repositories/{repositoryId}/documents/validate-and-create
```

[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#8-servizio-di-validazione-e-pubblicazione-creazione-contestuale)

# Validazione e Sostituzione
Valida e Sostituisce il documento in un unico step.

```
PUT /fse2/v1/repositories/{repositoryId}/documents/validate-and-replace/{existingDocumentUniqueId}
```

[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#9-servizio-di-validazione-pubblicazione-sostituzione-contestuale)

# Recupero Stato per WorkflowInstanceId
Recupera lo stato di una operazione eseguita su un documento in base al `WorkflowInstanceId`

```
GET /fse2/v1/status/{workflowInstanceId}
```

[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#10-servizio-di-recupero-stato-transazione-per-workflowinstanceid)

# Recupero Stato per TraceId
Recupera lo stato di una operazione in base al `TraceId`

```
GET /fse2/v1/status/search/{traceId}
```

[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#11-servizio-di-recupero-stato-transazione-per-traceid)