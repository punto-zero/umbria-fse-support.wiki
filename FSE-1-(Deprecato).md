> [!WARNING]
> Le API FSE-1 sono deprecate in favore dell'interfaccia comune.
> Per favore guardare le sezioni **Documenti Clinici** o **Metadati**.
> Per poter eseguire la medesima richiesta, over richiesto aggiungere l'header `Fse-Version=1`

L'attuale versione del Fascicolo Sanitario Elettronico.

# Pubblicazione Documento
Pubblica un nuovo documento in uno specifico repository.

```
POST /fse1/v1/repositories/{repositoryId}/documents
```

<details>
<summary>Dettaglio</summary>

**Body: multipart/form-data**

Il body è costruito inserendo due valori

#### 1. requestBody
Sezione della multipart il cui valore è un json definito da questi parametri

| **Parametri**               | **Formato**  | **Obbligatorio** | **IHE**                                     | **Affinity Domain**                           |
|-----------------------------|--------------|------------------|---------------------------------------------|-----------------------------------------------|
| title                       | string       | NO               | XDSDocumentEntry.title                      | XDSDocumentEntry.title                        |
| formatCode                  | string       | SI               | XDSDocumentEntry.formatCode                 | XDSDocumentEntry.formatCode                   |
| confidentialityCode         | string       | SI               | XDSDocumentEntry.confidentialityCode        | XDSDocumentEntry.confidentialityCode          |
| typeCode                    | string       | SI               | XDSDocumentEntry.typeCode                   | XDSDocumentEntry.typeCode                     |
| language                    | string       | NO               | XDSDocumentEntry.languageCode               | XDSDocumentEntry.languageCode                 |
| author.person               | XCN          | SI               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| author.institution          | XON          | SI               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| author.role                 | string       | NO               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| author.specialties          | List\<String\> | NO               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| author.telecommunications   | List\<XTN\>    | NO               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| creationTime                | DTM          | SI               | XDSDocumentEntry.creationTime               |                                               |
| referenceIdList             | List\<CXi\>    | NO               | XDSDocumentEntry.referenceIdList            | XDSDocumentEntry.referenceIdList              |
| patientId                   | CX           | SI               | XDSDocumentEntry.patientId                  |                                               |
| sourcePatientId             | CX           | SI               | XDSDocumentEntry.sourcePatientId            | XDSDocumentEntry.sourcePatientId              |
| mimeType                    | string       | SI               | XDSDocumentEntry.mimeType                   | XDSDocumentEntry.mimeType                     |
| isDigitallySigned           | boolean      | SI               |                                             | XDSDocumentEntry.Slot - documentSigned                     |
| tipologiaStruttura          | string       | SI               | XDSDocumentEntry.healthcareFacilityTypeCode | XDSDocumentEntry.healthcareFacilityTypeCode   |
| attiCliniciRegoleAccesso    | List\<String\> | NO               | XDSDocumentEntry.eventCodeList              | XDSDocumentEntry.eventCodeList                |
| identificativoDoc           | EI           | SI               | XDSDocumentEntry.uniqueId                   | XDSDocumentEntry.uniqueId                     |
| identificativoRep           | OID          | SI               | XDSDocumentEntry.repositoryUniqueId         | XDSDocumentEntry.repositoryUniqueId           |
| tipoDocumentoLivAlto        | string       | SI               | XDSDocumentEntry.classCode                  | XDSDocumentEntry.classCode                    |
| assettoOrganizzativo        | string       | SI               | XDSDocumentEntry.practiceSettingCode        | XDSDocumentEntry.practiceSettingCode          |
| dataInizioPrestazione       | DTM          | NO               | XDSDocumentEntry.serviceStartTime           |                                               |
| dataFinePrestazione         | DTM          | NO               | XDSDocumentEntry.serviceStopTime            |                                               |
| conservazioneANorma         | string       | NO               |                                             | XDSDocumentEntry.Slot - Conservazione a norma |
| tipoAttivitaClinica         | string       | SI               | XDSSubmissionSet.contentTypeCode            | XDSSubmissionSet.contentTypeCode              |
| identificativoSottomissione | OID          | SI               | XDSSubmissionSet.uniqueId                   | XDSSubmissionSet.uniqueId                     |
| descriptions                | List\<String\> | NO               |                                             | XDSDocumentEntry.Slot – description           |
| administrativeRequest       | List\<String\> | NO               |                                             | XDSDocumentEntry.Slot – administrativeRequest |

#### 2. file
Sezione della multipart contenente il documento sanitario da pubblicare.

### Esempio di chiamata
```
POST {{base-url}}/fse1/v1/repositories/2.16.840.1.113883.2.9.2.100.4.5.2/documents
Content-Type: multipart/form-data; boundary=PublishFormBoundary
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}

--PublishFormBoundary
Content-Disposition: form-data; name="requestBody"
Content-Type: application/json

{
  "title": "Referto laboratorio radiologico",
  "formatCode": "2.16.840.1.113883.2.9.10.1.1",
  "confidentialityCode": "N",
  "typeCode": "11502-2",
  "language": "it-IT",
  "author": {
    "person": "GTWGWY82B42G920M^Test^Matteo^^^^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
    "institution": "AUSL UMBRIA N.1^^^^^&2.16.840.1.113883.2.9.4.1.3&ISO^^^^100201",
    "role": "AAS",
    "specialties": ["Author specialty 64"],
    "telecommunications": ["^NET^Internet^prova.provax@example.com^^^^", "^^PH^^^^3340000000^"]
  },
  "creationTime": "20240221100200",
  "patientId": "PROVAX00X00X000Y^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "mimeType": "application/pdf",
  "isDigitallySigned": "false",
  "tipologiaStruttura": "Territorio",
  "identificativoDoc": "2.16.840.1.113883.2.9.2.100.4.4^test",
  "identificativoRep": "2.16.840.1.113883.2.9.2.100.4.5.2",
  "tipoDocumentoLivAlto": "REF",
  "assettoOrganizzativo": "AD_PSC002",
  "dataInizioPrestazione": "20141020110012",
  "dataFinePrestazione": "20151120100200",
  "conservazioneANorma": "CONS^^^&2.16.840.1.113883.2.9.3.3.6.1.8&ISO",
  "tipoAttivitaClinica": "ERP",
  "identificativoSottomissione": "2.16.840.1.113883.2.9.2.100.4.3.20241212198723",
  "priorita": false,
  "descriptions": [ "019655^Bentelan^2.16.840.1.113883.2.9.6.1.5" ],
  "administrativeRequest": ["SSN"],
  "attiCliniciRegoleAccesso": ["P99"]
}

--PublishFormBoundary
Content-Disposition: form-data; name="file"; filename="CDA.pdf"
Content-Type: application/pdf

< ../documento-sanitario.pdf
--PublishFormBoundary--
```

### Risposta
`HTTP 201`
</details>

# Cancellazione Documento
Elimina il documento

```
DELETE /fse1/v1/repositories/{repositoryId}/documents/{documentUniqueId}
```
<details>
<summary>Dettaglio</summary>

### Esempio di chiamata
```
DELETE {{base-url}}/fse1/v1/repositories/2.16.840.1.113883.2.9.2.100.4.5.2/documents/2.16.840.1.113883.2.9.2.100.4.4%5Etest
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}
```

### Risposta
`HTTP 204`
</details>

# Download Documento
Effettua il download del documento sanitario.

Aggiungendo  il query param `format=PDF` il server proverà a convertire il documento clinico nel formato PDF.
Se non dovesse riuscirci per qualche motivo, un `HTTP 502` verrà ritornato.

> [!IMPORTANT]
> Per poter effettuare il download del documento va prima effettuata una lettura dei suoi metadati

```
GET /fse1/v1/repositories/{repositoryId}/documents/{documentUniqueId}
```
<details>
<summary>Dettaglio</summary>

### Esempio di chiamata
```
GET {{base-url}}/fse1/v1/repositories/2.16.840.1.113883.2.9.2.100.4.5.2/documents/2.16.840.1.113883.2.9.2.100.4.4%5Etest
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}
```

### Risposta
`HTTP 200` e lo stream di bytes del documento selezionato.

</details>

# Sostituzione Documento
Sostituisce un documento esistente con quello della richiesta.

```
PUT /fse1/v1/repositories/{repositoryId}/documents/{existingDocumentUniqueId}
```
<details>
<summary>Dettaglio</summary>

**Body: multipart/form-data**

Il body è costruito inserendo due valori

#### 1. requestBody
Sezione della multipart il cui valore è un json definito da questi parametri

| **Parametri**               | **Formato**  | **Obbligatorio** | **IHE**                                     | **Affinity Domain**                           |
|-----------------------------|--------------|------------------|---------------------------------------------|-----------------------------------------------|
| title                       | string       | NO               | XDSDocumentEntry.title                      | XDSDocumentEntry.title                        |
| formatCode                  | string       | SI               | XDSDocumentEntry.formatCode                 | XDSDocumentEntry.formatCode                   |
| confidentialityCode         | string       | SI               | XDSDocumentEntry.confidentialityCode        | XDSDocumentEntry.confidentialityCode          |
| typeCode                    | string       | SI               | XDSDocumentEntry.typeCode                   | XDSDocumentEntry.typeCode                     |
| language                    | string       | NO               | XDSDocumentEntry.languageCode               | XDSDocumentEntry.languageCode                 |
| author.person               | XCN          | SI               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| author.institution          | XON          | SI               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| author.role                 | string       | NO               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| author.specialties          | List\<String\> | NO               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| author.telecommunications   | List\<XTN\>    | NO               | XDSDocumentEntry.author                     | XDSDocumentEntry.author                       |
| creationTime                | DTM          | SI               | XDSDocumentEntry.creationTime               |                                               |
| referenceIdList             | List\<CXi\>    | NO               | XDSDocumentEntry.referenceIdList            | XDSDocumentEntry.referenceIdList              |
| patientId                   | CX           | SI               | XDSDocumentEntry.patientId                  |                                               |
| sourcePatientId             | CX           | SI               | XDSDocumentEntry.sourcePatientId            | XDSDocumentEntry.sourcePatientId              |
| mimeType                    | string       | SI               | XDSDocumentEntry.mimeType                   | XDSDocumentEntry.mimeType                     |
| isDigitallySigned           | boolean      | SI               |                                             | XDSDocumentEntry.Slot - documentSigned                     |
| tipologiaStruttura          | string       | SI               | XDSDocumentEntry.healthcareFacilityTypeCode | XDSDocumentEntry.healthcareFacilityTypeCode   |
| attiCliniciRegoleAccesso    | List\<String\> | NO               | XDSDocumentEntry.eventCodeList              | XDSDocumentEntry.eventCodeList                |
| identificativoDoc           | EI           | SI               | XDSDocumentEntry.uniqueId                   | XDSDocumentEntry.uniqueId                     |
| identificativoRep           | OID          | SI               | XDSDocumentEntry.repositoryUniqueId         | XDSDocumentEntry.repositoryUniqueId           |
| tipoDocumentoLivAlto        | string       | SI               | XDSDocumentEntry.classCode                  | XDSDocumentEntry.classCode                    |
| assettoOrganizzativo        | string       | SI               | XDSDocumentEntry.practiceSettingCode        | XDSDocumentEntry.practiceSettingCode          |
| dataInizioPrestazione       | DTM          | NO               | XDSDocumentEntry.serviceStartTime           |                                               |
| dataFinePrestazione         | DTM          | NO               | XDSDocumentEntry.serviceStopTime            |                                               |
| conservazioneANorma         | string       | NO               |                                             | XDSDocumentEntry.Slot - Conservazione a norma |
| tipoAttivitaClinica         | string       | SI               | XDSSubmissionSet.contentTypeCode            | XDSSubmissionSet.contentTypeCode              |
| identificativoSottomissione | OID          | SI               | XDSSubmissionSet.uniqueId                   | XDSSubmissionSet.uniqueId                     |
| descriptions                | List\<String\> | NO               |                                             | XDSDocumentEntry.Slot – description           |
| administrativeRequest       | List\<String\> | NO               |                                             | XDSDocumentEntry.Slot – administrativeRequest |

#### 2. file
Sezione della multipart contenente il documento sanitario da pubblicare.

### Esempio di chiamata
```
PUT {{base-url}}/fse1/v1/repositories/2.16.840.1.113883.2.9.2.100.4.5.2/documents/2.16.840.1.113883.2.9.2.100.4.4%5Etest
Content-Type: multipart/form-data; boundary=PublishFormBoundary
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}

--PublishFormBoundary
Content-Disposition: form-data; name="requestBody"
Content-Type: application/json

{
  "title": "Referto laboratorio radiologico 2",
  "formatCode": "2.16.840.1.113883.2.9.10.1.1",
  "confidentialityCode": "N",
  "typeCode": "11502-2",
  "language": "it-IT",
  "author": {
    "person": "GTWGWY82B42G920M^Test^Matteo^^^^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
    "institution": "AUSL UMBRIA N.1^^^^^&2.16.840.1.113883.2.9.4.1.3&ISO^^^^100201",
    "role": "AAS"
  },
  "creationTime": "20240221100200",
  "patientId": "PROVAX00X00X000Y^^^&2.16.840.1.113883.2.9.4.3.2&ISO",
  "mimeType": "application/pdf",
  "isDigitallySigned": "true",
  "tipologiaStruttura": "Territorio",
  "identificativoDoc": "2.16.840.1.113883.2.9.2.100.4.4^test2",
  "identificativoRep": "2.16.840.1.113883.2.9.2.100.4.5.2",
  "tipoDocumentoLivAlto": "REF",
  "assettoOrganizzativo": "AD_PSC002",
  "dataInizioPrestazione": "20141020110012",
  "dataFinePrestazione": "20151120100200",
  "conservazioneANorma": "CONS^^^&2.16.840.1.113883.2.9.3.3.6.1.8&ISO",
  "tipoAttivitaClinica": "ERP",
  "identificativoSottomissione": "2.16.840.1.113883.2.9.2.100.4.3.20241212198723",
  "priorita": false,
  "descriptions": [ "019655^Bentelan^2.16.840.1.113883.2.9.6.1.5" ],
  "administrativeRequest": ["SSN"],
  "attiCliniciRegoleAccesso": ["P99"]
}

--PublishFormBoundary
Content-Disposition: form-data; name="file"; filename="CDA.pdf"
Content-Type: application/pdf

< ../documento-sanitario-2.pdf
--PublishFormBoundary--
```

### Risposta
`HTTP 204`
</details>

# Query Metadati
Recupera i metadati dei documenti. L'endpoint è paginato tramite cursori.

Per poter effettuare una ricerca bisogna definire la tipologia della [Query Hl7](https://profiles.ihe.net/ITI/TF/Volume2/ITI-18.html#3.18.4.1.2.4) e i relativi filtri.

Query implementate:
* **FindDocuments:** 14d4debf-8f97-4251-9a74-a90016b0af0d
* **GetDocuments:** 5c4f972b-d56b-40ac-a5fc-c8ca9b40b9d4

Ogni filtro va specificato come query param della richiesta e se consente più valori, allora questi vanno separati dal carattere pipe `|`.

```
GET /fse1/v1/documents/metadata
```
<details>
<summary>Dettaglio</summary>

### Esempio di chiamata FindDocuments
```
GET {{base-url}}/fse1/v1/documents/metadata
  ?queryId=14d4debf-8f97-4251-9a74-a90016b0af0d
  &$XDSDocumentEntryPatientId=PROVAX00X00X000Y%5E%5E%5E%262.16.840.1.113883.2.9.4.3.2%26ISO

Content-Type: application/json
FSE-JWT-Signature: {{signature-token}}
Authorization: Bearer {{auth-token}}

```

### Risposta
`HTTP 200` e in body il json che match il seguente json-schema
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