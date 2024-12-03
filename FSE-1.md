L'attuale versione del Fascicolo Sanitario Elettronico.

## Pubblicazione Documento
Pubblica un nuovo documento in uno specifico repository.

```
POST /fse1/v1/repositories/{repositoryId}/documents
```

**Body: multipart/form-data**
<details>
<summary>Dettaglio Body</summary>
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
POST {{base-url}}/fse1/v1/repositories/{{repositoryId}}/documents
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
</details>


