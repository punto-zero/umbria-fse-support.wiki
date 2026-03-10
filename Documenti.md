
***
Questa sezione copre tutti gli endpoint relativi alla creazione, al recupero e alla sostituzione dei documenti sanitari.

# Validazione Documento
Valida se il documento sanitario da inviare è conforme alle specifiche Nazionali.

```
POST /fse/v1/documents/validation
```

## Request

#### Parametri Header
* `Fse-Version`: 2

[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#3-servizio-di-validazione)

***

# Pubblicazione Documento
Pubblica un nuovo documento (_**utilizzabile esclusivamente dai repository delle strutture pubbliche**_). `Il nuovo documento non viene registrato nel repository.`
```
POST /fse/v1/documents
```

Valida e Pubblica un nuovo documento (_**utilizzabile esclusivamente dai repository delle strutture pubbliche**_). `Il nuovo documento non viene registrato nel repository.`
```
POST /fse/v1/documents/validate-and-create
```

Pubblica un nuovo documento in uno specifico repository (_**utilizzabile dalle strutture pubbliche e private**_).
```
POST /fse/v1/repositories/{repositoryId}/documents
```

> [!IMPORTANT]
> Dopo aver pubblicato un documento su FSE 2.0 è necessario verificare che la transazione si sia completata correttamente utilizzando il servizio:
>
> [Recupero stato per workflowinstanceid](#recupero-stato-per-workflowinstanceid)
>
> All'interno della risposta JSON, è necessario navigare l'array events e individuare l'oggetto che presenta la proprietà "eventType": "SEND_TO_INI". Per tale oggetto, il valore del campo "eventStatus" deve essere tassativamente uguale a "SUCCESS".

## Request

#### Parametri Path
* `repositoryId`: OID del repository dove il documento verrà pubblicato

#### Parametri Header
* `Fse-Version`: 1/2

#### Body
`multipart/form-data`

| Nome        | Content-Type     | Descrizione            |
|-------------|------------------|------------------------|
| requestBody | application/json | Metadati del documento |
| file        | application/pdf  | Documento clinico      |

<details open>
<summary>Dettaglio</summary>

### requestBody
JSON definito da questi parametri

| **Parametri**               | **Formato**    | **Obbligatorio** | **IHE**                                        | **Affinity Domain**                            | **Note**                         |
|-----------------------------|----------------|------------------|------------------------------------------------|------------------------------------------------|----------------------------------|
| title                       | string         | NO               | XDSDocumentEntry.title                         | XDSDocumentEntry.title                         |                                  |
| formatCode                  | string         | SI               | XDSDocumentEntry.formatCode                    | XDSDocumentEntry.formatCode                    |                                  |
| confidentialityCode         | string         | SI               | XDSDocumentEntry.confidentialityCode           | XDSDocumentEntry.confidentialityCode           |                                  |
| typeCode                    | string         | SI               | XDSDocumentEntry.typeCode                      | XDSDocumentEntry.typeCode                      |                                  |
| language                    | string         | NO               | XDSDocumentEntry.languageCode                  | XDSDocumentEntry.languageCode                  |                                  |
| author.person               | XCN            | SI               | XDSDocumentEntry.author.authorPerson           | XDSDocumentEntry.author.authorPerson           |Compilare sempre cognome e nome   |
| author.institution          | XON            | SI               | XDSDocumentEntry.author.authorInstitution      | XDSDocumentEntry.author.authorInstitution      |                                  |
| author.role                 | string         | SI               | XDSDocumentEntry.author.authorRole             | XDSDocumentEntry.author.authorRole             |                                  |
| author.specialties          | List\<String\> | NO               | XDSDocumentEntry.author.authorSpecialty        | XDSDocumentEntry.author.authorSpecialty        |                                  |
| author.telecommunications   | List\<XTN\>    | NO               | XDSDocumentEntry.author.authorTelecommunication| XDSDocumentEntry.author.authorTelecommunication|                                  |
| creationTime                | DTM            | SI               | XDSDocumentEntry.creationTime                  |                                                |                                  |
| referenceIdList             | List\<CXi\>    | NO               | XDSDocumentEntry.referenceIdList               | XDSDocumentEntry.referenceIdList               |                                  |
| patientId                   | CX             | SI               | XDSDocumentEntry.patientId                     | XDSDocumentEntry.patientId                     |                                  |
| sourcePatientId             | CX             | SI               | XDSDocumentEntry.sourcePatientId               | XDSDocumentEntry.sourcePatientId               |                                  |
| mimeType                    | string         | SI               | XDSDocumentEntry.mimeType                      | XDSDocumentEntry.mimeType                      |                                  |
| isDigitallySigned           | boolean        | SI               |                                                | XDSDocumentEntry.Slot - documentSigned         |                                  |
| tipologiaStruttura          | string         | SI               | XDSDocumentEntry.healthcareFacilityTypeCode    | XDSDocumentEntry.healthcareFacilityTypeCode    |                                  |
| attiCliniciRegoleAccesso    | List\<String\> | NO               | XDSDocumentEntry.eventCodeList                 | XDSDocumentEntry.eventCodeList                 |                                  |
| identificativoDoc           | EI             | SI               | XDSDocumentEntry.uniqueId                      | XDSDocumentEntry.uniqueId                      |                                  |
| identificativoRep           | OID            | SI               | XDSDocumentEntry.repositoryUniqueId            | XDSDocumentEntry.repositoryUniqueId            |                                  |
| tipoDocumentoLivAlto        | string         | SI               | XDSDocumentEntry.classCode                     | XDSDocumentEntry.classCode                     |                                  |
| assettoOrganizzativo        | string         | SI               | XDSDocumentEntry.practiceSettingCode           | XDSDocumentEntry.practiceSettingCode           |                                  |
| dataInizioPrestazione       | DTM            | NO               | XDSDocumentEntry.serviceStartTime              |                                                |                                  |
| dataFinePrestazione         | DTM            | NO               | XDSDocumentEntry.serviceStopTime               |                                                |                                  |
| conservazioneANorma         | string         | NO               |                                                | XDSDocumentEntry.Slot - Conservazione a norma  |                                  |
| tipoAttivitaClinica         | string         | SI               | XDSSubmissionSet.contentTypeCode               | XDSSubmissionSet.contentTypeCode               |                                  |
| identificativoSottomissione | OID            | SI               | XDSSubmissionSet.uniqueId                      | XDSSubmissionSet.uniqueId                      |                                  |
| descriptions                | List\<String\> | NO               |                                                | XDSDocumentEntry.Slot – description            |                                  |
| administrativeRequest       | List\<String\> | SI               |                                                | XDSDocumentEntry.Slot – administrativeRequest  |                                  |
| workflowInstanceId          | CXi            | NO               |                                                |                                                |                                  |

### Esempio di chiamata

```
POST {{base-url}}/fse/v1/documents
Content-Type: multipart/form-data; boundary=PublishFormBoundary
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}
Fse-Version: 2

--PublishFormBoundary
Content-Disposition: form-data; name="requestBody"
Content-Type: application/json

{
  "formatCode": "2.16.840.1.113883.2.9.10.1.1",
  "confidentialityCode": "N",
  "typeCode": "11502-2",
  "author": {
    "person": "GTWGWY82B42G920M^Test^Matteo^^^^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
    "institution": "AUSL UMBRIA N.1^^^^^&2.16.840.1.113883.2.9.4.1.1&ISO^^^^100201",
    "role": "AAS"
  },
  "creationTime": "20240221100200",
  "patientId": "PROVAX00X00X000Y^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "sourcePatientId": "PROVAX00X00X000Y^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "mimeType": "application/pdf+text/x-cda-r2+xml",
  "isDigitallySigned": "false",
  "tipologiaStruttura": "Territorio",
  "identificativoDoc": "2.16.840.1.113883.2.9.2.100.4.4^test",
  "identificativoRep": "2.16.840.1.113883.2.9.2.100.4.5.2",
  "tipoDocumentoLivAlto": "REF",
  "assettoOrganizzativo": "AD_PSC002",
  "tipoAttivitaClinica": "ERP",
  "identificativoSottomissione": "2.16.840.1.113883.2.9.2.100.4.3.20241212198723",
  "descriptions": [ "019655^Bentelan^2.16.840.1.113883.2.9.6.1.5" ],
  "administrativeRequest": ["SSN"]
}

--PublishFormBoundary
Content-Disposition: form-data; name="file"; filename="CDA.pdf"
Content-Type: application/pdf

< ../documento-sanitario.pdf
--PublishFormBoundary--
```

</details>

## Response
Media Type: `application/json`

* **HTTP 201** - La richiesta è stata soddisfatta.
```
{
  traceID: "trace-id-value",
  spanID: "span-id-value"
}
```

***

# Sostituzione Documento

Sostituisce un documento esistente con quello della richiesta (_**utilizzabile esclusivamente dai repository delle strutture pubbliche**_).
`Il nuovo documento non viene registrato nel repository.`
```
PUT /fse/v1/documents/{documentId}
```

Valida e Sostituisce un documento esistente con quello della richiesta (_**utilizzabile esclusivamente dai repository delle strutture pubbliche**_).
`Il nuovo documento non viene registrato nel repository.`
```
POST /fse/v1/documents/{documentId}/validate-and-replace
```

Sostituisce un documento esistente con quello della richiesta (_**utilizzabile dalle strutture pubbliche e private**_).
```
PUT /fse/v1/repositories/{repositoryId}/documents/{documentId}
```

> [!IMPORTANT]
> Dopo aver sostituito un documento su FSE 2.0 è necessario verificare che la transazione si sia completata correttamente utilizzando il servizio:
>
> [Recupero stato per workflowinstanceid](#recupero-stato-per-workflowinstanceid)
>
> All'interno della risposta JSON, è necessario navigare l'array events e individuare l'oggetto che presenta la proprietà "eventType": "SEND_TO_INI". Per tale oggetto, il valore del campo "eventStatus" deve essere tassativamente uguale a "SUCCESS".


## Request
#### Parametri Path
* `repositoryId`: OID del repository dove il documento esistente è presente
* `documentId`: Unique ID del documento da sostituire

#### Parametri Header
* `Fse-Version`: 1/2

### Body
`multipart/form-data`

| Nome        | Content-Type     | Descrizione            |
|-------------|------------------|------------------------|
| requestBody | application/json | Metadati del documento |
| file        | application/pdf  | Documento clinico      |

<details open>
<summary>Dettaglio</summary>

### requestBody
JSON definito da questi parametri

| **Parametri**               | **Formato**    | **Obbligatorio** | **IHE**                                        | **Affinity Domain**                            | **Note**                         |
|-----------------------------|----------------|------------------|------------------------------------------------|------------------------------------------------|----------------------------------|
| title                       | string         | NO               | XDSDocumentEntry.title                         | XDSDocumentEntry.title                         |                                  |
| formatCode                  | string         | SI               | XDSDocumentEntry.formatCode                    | XDSDocumentEntry.formatCode                    |                                  |
| confidentialityCode         | string         | SI               | XDSDocumentEntry.confidentialityCode           | XDSDocumentEntry.confidentialityCode           |                                  |
| typeCode                    | string         | SI               | XDSDocumentEntry.typeCode                      | XDSDocumentEntry.typeCode                      |                                  |
| language                    | string         | NO               | XDSDocumentEntry.languageCode                  | XDSDocumentEntry.languageCode                  |                                  |
| author.person               | XCN            | SI               | XDSDocumentEntry.author.authorPerson           | XDSDocumentEntry.author.authorPerson           |Compilare sempre cognome e nome   |
| author.institution          | XON            | SI               | XDSDocumentEntry.author.authorInstitution      | XDSDocumentEntry.author.authorInstitution      |                                  |
| author.role                 | string         | SI               | XDSDocumentEntry.author.authorRole             | XDSDocumentEntry.author.authorRole             |                                  |
| author.specialties          | List\<String\> | NO               | XDSDocumentEntry.author.authorSpecialty        | XDSDocumentEntry.author.authorSpecialty        |                                  |
| author.telecommunications   | List\<XTN\>    | NO               | XDSDocumentEntry.author.authorTelecommunication| XDSDocumentEntry.author.authorTelecommunication|                                  |
| creationTime                | DTM            | SI               | XDSDocumentEntry.creationTime                  |                                                |                                  |
| referenceIdList             | List\<CXi\>    | NO               | XDSDocumentEntry.referenceIdList               | XDSDocumentEntry.referenceIdList               |                                  |
| patientId                   | CX             | SI               | XDSDocumentEntry.patientId                     | XDSDocumentEntry.patientId                     |                                  |
| sourcePatientId             | CX             | SI               | XDSDocumentEntry.sourcePatientId               | XDSDocumentEntry.sourcePatientId               |                                  |
| mimeType                    | string         | SI               | XDSDocumentEntry.mimeType                      | XDSDocumentEntry.mimeType                      |                                  |
| isDigitallySigned           | boolean        | SI               |                                                | XDSDocumentEntry.Slot - documentSigned         |                                  |
| tipologiaStruttura          | string         | SI               | XDSDocumentEntry.healthcareFacilityTypeCode    | XDSDocumentEntry.healthcareFacilityTypeCode    |                                  |
| attiCliniciRegoleAccesso    | List\<String\> | NO               | XDSDocumentEntry.eventCodeList                 | XDSDocumentEntry.eventCodeList                 |                                  |
| identificativoDoc           | EI             | SI               | XDSDocumentEntry.uniqueId                      | XDSDocumentEntry.uniqueId                      |                                  |
| identificativoRep           | OID            | SI               | XDSDocumentEntry.repositoryUniqueId            | XDSDocumentEntry.repositoryUniqueId            |                                  |
| tipoDocumentoLivAlto        | string         | SI               | XDSDocumentEntry.classCode                     | XDSDocumentEntry.classCode                     |                                  |
| assettoOrganizzativo        | string         | SI               | XDSDocumentEntry.practiceSettingCode           | XDSDocumentEntry.practiceSettingCode           |                                  |
| dataInizioPrestazione       | DTM            | NO               | XDSDocumentEntry.serviceStartTime              |                                                |                                  |
| dataFinePrestazione         | DTM            | NO               | XDSDocumentEntry.serviceStopTime               |                                                |                                  |
| conservazioneANorma         | string         | NO               |                                                | XDSDocumentEntry.Slot - Conservazione a norma  |                                  |
| tipoAttivitaClinica         | string         | SI               | XDSSubmissionSet.contentTypeCode               | XDSSubmissionSet.contentTypeCode               |                                  |
| identificativoSottomissione | OID            | SI               | XDSSubmissionSet.uniqueId                      | XDSSubmissionSet.uniqueId                      |                                  |
| descriptions                | List\<String\> | NO               |                                                | XDSDocumentEntry.Slot – description            |                                  |
| administrativeRequest       | List\<String\> | SI               |                                                | XDSDocumentEntry.Slot – administrativeRequest  |                                  |
| workflowInstanceId          | CXi            | NO               |                                                |                                                |                                  |

### Esempio di chiamata

```
PUT {{base-url}}/fse/v1/repositories/2.16.840.1.113883.2.9.2.100.4.5.2/documents/2.16.840.1.113883.2.9.2.100.4.4^test
Content-Type: multipart/form-data; boundary=PublishFormBoundary
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}
Fse-Version: 2

--PublishFormBoundary
Content-Disposition: form-data; name="requestBody"
Content-Type: application/json

{
  "formatCode": "2.16.840.1.113883.2.9.10.1.1",
  "confidentialityCode": "N",
  "typeCode": "11502-2",
  "author": {
    "person": "GTWGWY82B42G920M^Test^Matteo^^^^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
    "institution": "AUSL UMBRIA N.1^^^^^&2.16.840.1.113883.2.9.4.1.1&ISO^^^^100201",
    "role": "AAS"
  },
  "creationTime": "20240221100200",
  "patientId": "PROVAX00X00X000Y^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "sourcePatientId": "PROVAX00X00X000Z^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "mimeType": "application/pdf+text/x-cda-r2+xml",
  "isDigitallySigned": "false",
  "tipologiaStruttura": "Territorio",
  "identificativoDoc": "2.16.840.1.113883.2.9.2.100.4.5^test",
  "identificativoRep": "2.16.840.1.113883.2.9.2.100.4.5.2",
  "tipoDocumentoLivAlto": "REF",
  "assettoOrganizzativo": "AD_PSC002",
  "tipoAttivitaClinica": "ERP",
  "identificativoSottomissione": "2.16.840.1.113883.2.9.2.100.4.3.20241212198723",
  "descriptions": [ "019655^Bentelan^2.16.840.1.113883.2.9.6.1.5" ],
  "administrativeRequest": ["SSN"]
}

--PublishFormBoundary
Content-Disposition: form-data; name="file"; filename="CDA.pdf"
Content-Type: application/pdf

< ../documento-sanitario-sostitutivo.pdf
--PublishFormBoundary--
```

</details>

## Response
Media Type: `application/json`

* **HTTP 200** - La richiesta è stata soddisfatta.
```
{
  traceID: "trace-id-value",
  spanID: "span-id-value"
}
```
***

# Cancellazione Documento
Elimina il documento e il relativo indice.

```
DELETE /fse/v1/repositories/{repository}/documents/{documentId}
```

> [!IMPORTANT]
> Dopo aver sostituito un documento su FSE 2.0 è necessario verificare che la transazione si sia completata correttamente utilizzando il servizio:
>
> [Recupero stato per workflowinstanceid](#recupero-stato-per-workflowinstanceid)
>
> All'interno della risposta JSON, è necessario navigare l'array events e individuare l'oggetto che presenta la proprietà "eventType": "INI_DELETE". Per tale oggetto, il valore del campo "eventStatus" deve essere tassativamente uguale a "SUCCESS".

## Request
#### Parametri Path
* `repositoryId`: OID del repository dove il documento è presente
* `documentId`: Unique ID del documento

#### Parametri Header
* `Fse-Version`: 1/2

<details open>
<summary>Dettaglio</summary>

### Esempio di chiamata

```
DELETE {{base-url}}/fse/v1/repositories/2.16.840.1.113883.2.9.2.100.4.5.2/documents/2.16.840.1.113883.2.9.2.100.4.4^test
Authorization: Bearer {{updateToken.authorization}}
FSE-JWT-Signature: {{updateToken.signature}}
Fse-Version: 2
```

</details>

## Response
* **HTTP 200** - La richiesta è stata soddisfatta.
```
{
  traceID: "trace-id-value",
  spanID: "span-id-value"
}
```
* **HTTP 404** - Il documento non esiste.

***

# Download Documento
Ritorna lo stream di byte del documento scelto.

> [!IMPORTANT]
> Per poter effettuare il download del documento va prima effettuata una lettura dei suoi metadati

```
GET /fse/v1/repositories/{repositoryId}/documents/{documentId}
```

## Request

#### Parametri Path
* `repositoryId`: OID del repository dove il documento verrà recuperato
* `documentId`: Unique ID del documento da scaricare

#### Parametri Query
* `format=PDF`: se presente viene forzata la conversione del documento nel formato PDF

<details open>
<summary>Dettaglio</summary>

### Esempio di chiamata

```
GET {{base-url}}/fse/v1/repositories/2.16.840.1.113883.2.9.2.100.4.5.2/documents/2.16.840.1.113883.2.9.2.100.4.4^test
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}
```

</details>

## Response
Media Type: `application/octet-stream`

* **HTTP 200** - La richiesta è stata soddisfatta.
* **HTTP 502** - La conversione del documento nel formato richiesto è fallita.

***

# Recupero Stato per WorkflowInstanceId
Recupera lo stato di una operazione eseguita su un documento in base al `WorkflowInstanceId`

```
GET /fse/v1/workflows/{workflowInstanceId}/status
```

[Dettaglio](https://github.com/ministero-salute/it-fse-support/tree/main/doc/integrazione-gateway#10-servizio-di-recupero-stato-transazione-per-workflowinstanceid)

***
