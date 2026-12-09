Questa sezione copre tutti gli endpoint relativi al recupero, all'aggiornamento e alla cancellazione dei metadati (indice)
di un documento clinico.

# Aggiornamento Metadati
Aggiorna i metadati di un documento pubblicato.
L'aggiornamento causa l'incremento di versione dei metadati.

```
PATCH /fse/v1/documents/{documentId}/metadata
```

> [!IMPORTANT]
> Dopo aver sostituito un documento su FSE 2.0 è necessario verificare che la transazione si sia completata correttamente utilizzando il servizio:
>
> [Recupero stato per workflowinstanceid](#recupero-stato-per-workflowinstanceid)
>
> All'interno della risposta JSON, è necessario navigare l'array transactionData e individuare l'oggetto che presenta la proprietà *eventType*: *INI_UPDATE*. Per tale oggetto, il valore del campo *eventStatus* deve essere tassativamente uguale a *SUCCESS*.


> [!IMPORTANT]
> L'aggiornamento metadati può essere eseguito solo dall'autore del documento ed è necessario valorizzare nel token FSE-JWT-Signature il claim *use_subject_as_author* a *true*


> [!IMPORTANT]
> Il claim *purposeOfUse* nel token FSE-JWT-Signature deve essere valorizzato con:
>
> *ACCESS UPDATE* nel caso si stia modificando anche una policy di accesso (ad esempio nel caso di oscuramento o deoscuramento del documento)
>
> *UPDATE* negli altri casi

## Request
#### Parametri Path
* `documentId`: Unique ID del documento di cui aggiornare i metadati

#### Parametri Header
* `Fse-Version`: 1/2

#### Body
`application/json`

<details open>
<summary>Dettaglio</summary>

| **Parametri**               | **Formato**    | **Obbligatorio** | **IHE**                                     | **Affinity Domain**                           |
|-----------------------------|----------------|------------------|---------------------------------------------|-----------------------------------------------|
| version                     | string         | SI               | XDSDocumentEntry.version                    |                                               |
| tipologiaStruttura          | string         | SI               | XDSDocumentEntry.healthcareFacilityTypeCode | XDSDocumentEntry.healthcareFacilityTypeCode   |
| attiCliniciRegoleAccesso    | List\<String\> | NO               | XDSDocumentEntry.eventCodeList              | XDSDocumentEntry.eventCodeList                |
| tipoDocumentoLivAlto        | string         | SI               | XDSDocumentEntry.classCode                  | XDSDocumentEntry.classCode                    |
| assettoOrganizzativo        | string         | SI               | XDSDocumentEntry.practiceSettingCode        | XDSDocumentEntry.practiceSettingCode          |
| dataInizioPrestazione       | DTM            | NO               | XDSDocumentEntry.serviceStartTime           |                                               |
| dataFinePrestazione         | DTM            | NO               | XDSDocumentEntry.serviceStopTime            |                                               |
| conservazioneANorma         | string         | NO               |                                             | XDSDocumentEntry.Slot - Conservazione a norma |
| tipoAttivitaClinica         | string         | SI               | XDSSubmissionSet.contentTypeCode            | XDSSubmissionSet.contentTypeCode              |
| identificativoSottomissione | OID            | SI               | XDSSubmissionSet.uniqueId                   | XDSSubmissionSet.uniqueId                     |
| descriptions                | List\<String\> | NO               |                                             | XDSDocumentEntry.Slot – description           |
| administrativeRequest       | List\<String\> | NO               |                                             | XDSDocumentEntry.Slot – administrativeRequest |

### Esempio di chiamata

```
PATCH {{base-url}}/fse/v1/documents/2.16.840.1.113883.2.9.2.100.4.4^test/metadata
Content-Type: application/json
Authorization: Bearer {{updateToken.authorization}}
FSE-JWT-Signature: {{updateToken.signature}}
Fse-Version: 2

{
  "version": "1",
  "tipologiaStruttura": "Ospedale",
  "tipoDocumentoLivAlto": "REF",
  "assettoOrganizzativo": "AD_PSC024",
  "tipoAttivitaClinica": "DIS",
  "identificativoSottomissione": "2.16.840.1.113883.2.9.2.100.4.3.{{submissionId}}"
}
```

</details>

## Response
Media Type: `application/json`

* **HTTP 204** - La richiesta è stata soddisfatta.

***

# Cancellazione Metadati
Elimina i metadati di un documento pubblicato.

```
DELETE /fse/v1/documents/{documentId}/metadata
```

## Request
#### Parametri Path
* `documentId`: Unique ID del documento di cui elimianare l'indice

#### Parametri Header
* `Fse-Version`: 1/2

<details open>
<summary>Dettaglio</summary>

### Esempio di chiamata

```
DELETE {{base-url}}/fse/v1/documents/2.16.840.1.113883.2.9.2.100.4.4^test/metadata
Authorization: Bearer {{updateToken.authorization}}
FSE-JWT-Signature: {{updateToken.signature}}
Fse-Version: 2
```

</details>

## Response
* **HTTP 204** - La richiesta è stata soddisfatta.
* **HTTP 404** - Se i metadati del documento non sono stati trovati

***

# Query Metadati
Recupera i metadati dei documenti. L'endpoint è paginato tramite cursori.

Per poter effettuare una ricerca bisogna definire la tipologia della [Query Hl7](https://profiles.ihe.net/ITI/TF/Volume2/ITI-18.html#3.18.4.1.2.4) e i relativi filtri.

Query implementate:
* **FindDocuments:** 14d4debf-8f97-4251-9a74-a90016b0af0d
* **GetDocuments:** 5c4f972b-d56b-40ac-a5fc-c8ca9b40b9d4

```
GET /fse/v1/documents/metadata
```

## Request

#### Parametri Header
* `Fse-Version`: 1

#### Parametri Query
* Filtro IHE ITI-18 della query selezionata. Se il filtro consente più valori, allora questi vanno separati dal carattere pipe `|`

<details open>
<summary>Dettaglio</summary>

### Esempio di chiamata FindDocuments
```
GET {{base-url}}/fse/v1/documents/metadata
  ?queryId=14d4debf-8f97-4251-9a74-a90016b0af0d
  &$XDSDocumentEntryPatientId=PROVAX00X00X000Y%5E%5E%5E%262.16.840.1.113883.2.9.4.3.2%26ISO

Content-Type: application/json
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}
```

</details>

## Response
* **HTTP 200** - La richiesta è andata a buon fine 

<details open>
<summary>Dettaglio</summary>

JSON-schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "description": "The Paged Document Entry",
  "type": "object",
  "properties": {
    "paging": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "size": {
          "type": "number"
        },
        "cursors": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "after": {
              "type": ["string", "null"]
            },
            "before": {
              "type": ["string", "null"]
            }
          },
          "required": [
            "after",
            "before"
          ]
        }
      },
      "required": [
        "size",
        "cursors"
      ]
    },
    "content": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "entryUUID": {
            "type": "string"
          },
          "version": {
            "type": "string"
          },
          "mimeType": {
            "type": "string"
          },
          "availabilityStatus": {
            "type": "string"
          },
          "title": {
            "type": ["string", "null"]
          },
          "comments": {
            "type": ["string", "null"]
          },
          "author": {
            "$ref": "#/definitions/author"
          },
          "classCode": {
            "$ref": "#/definitions/classification"
          },
          "confidentialityCode": {
            "$ref": "#/definitions/classification"
          },
          "eventCodes": {
            "type": "array",
            "items": {
              "$ref": "#/definitions/classification"
            }
          },
          "formatCode": {
            "$ref": "#/definitions/classification"
          },
          "healthcareFacilityTypeCode": {
            "$ref": "#/definitions/classification"
          },
          "practiceSettingCode": {
            "$ref": "#/definitions/classification"
          },
          "typeCode": {
            "$ref": "#/definitions/classification"
          },
          "patientId": {
            "type": ["string", "null"]
          },
          "uniqueId": {
            "type": ["string", "null"]
          },
          "referenceIds": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "repositoryUniqueId": {
            "type": ["string", "null"]
          },
          "serviceStartTime": {
            "type": ["string", "null"]
          },
          "serviceStopTime": {
            "type": ["string", "null"]
          },
          "sizeInBytes": {
            "type":["number", "null"]
          },
          "sourcePatientId": {
            "type": ["string", "null"]
          },
          "sourcePatientInfo": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "creationTime": {
            "type": ["string", "null"]
          },
          "hash": {
            "type": ["string", "null"]
          },
          "languageCode": {
            "type": ["string", "null"]
          },
          "legalAuthenticator": {
            "type": ["string", "null"]
          },
          "uri": {
            "type": ["string", "null"]
          },
          "storedProperly": {
            "type": ["string", "null"]
          },
          "documentSigned": {
            "type": ["string", "null"]
          },
          "descriptions": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "administrativeRequest": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "pinCode": {
            "type": ["string", "null"]
          },
          "accessionCode": {
            "type": ["string", "null"]
          },
          "subjectApplicationId": {
            "type": ["string", "null"]
          },
          "subjectApplicationVendor": {
            "type": ["string", "null"]
          },
          "subjectApplicationVersion": {
            "type": ["string", "null"]
          },
          "hasExternalViewerAdmission": {
            "type": "boolean"
          }
        }
      }
    }
  },
  "required": [
    "paging",
    "content"
  ],
  "additionalProperties": false,
  "definitions": {
    "author": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "person": {
          "type": "string"
        },
        "institution": {
          "type": "string"
        },
        "role": {
          "type": ["string", "null"]
        },
        "specialties": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "telecommunications": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    },
    "classification": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "code",
        "codingScheme",
        "description"
      ],
      "properties": {
        "code": {
          "type": "string"
        },
        "codingScheme": {
          "type": "string"
        },
        "description": {
          "type": "string"
        }
      }
    }
  }
}

``` 
</details>
