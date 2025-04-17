Gestione dei Consensi di un assistito.

# Lettura Consensi

Recupera i consensi espressi da uno specifico assistito.

```
GET /fse/v1/patients/{patientId}/consents
```
* `patientId` - ID dell'assistito in formato CX

<details>
<summary>Dettaglio</summary>

### Esempio di chiamata
```
GET /fse/v1/patients/PROVAX00X00X000Y%5E%5E%5E%262.16.840.1.113883.2.9.4.3.2%26ISO/consents
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}
```


### Risposta
`HTTP 200` e in body il json che match il seguente json-schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "description": "Consent",
  "type": "array",
  "additionalProperties": false,
  "items": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "code": {
        "type": "string"
      },
      "patientId": {
        "type": "string"
      },
      "collectedAt": {
        "type": "string",
        "format": "date"
      },
      "status": {
        "type": "string",
        "enum": ["GRANTED", "DENIED"]
      },
      "disclosureId": {
        "type": "string"
      }
    },
    "required": [
      "code",
      "patientId",
      "status",
      "disclosureId"
    ]
  }
}
```
</details>

# Aggiornamento Consensi

Aggiorna i consensi espressi da uno specifico assistito.

```
PUT /fse/v1/patients/{patientId}/consents
```
* `patientId` - ID dell'assistito in formato CX

<details>
<summary>Dettaglio</summary>

### Esempio di chiamata
```
PUT /fse/v1/patients/PROVAX00X00X000Y%5E%5E%5E%262.16.840.1.113883.2.9.4.3.2%26ISO/consents
Content-Type: application/json
Authorization: Bearer {{auth-token}}
FSE-JWT-Signature: {{signature-token}}

[
    {
        "code": "C1",
        "patientId": "PROVAX00X00X000Y%5E%5E%5E%262.16.840.1.113883.2.9.4.3.2%26ISO",
        "collectedAt": "2025-04-14",
        "status": "GRANTED",
        "disclosureId": "100^0201"
    },
    {
        "code": "C2",
        "patientId": "PROVAX00X00X000Y%5E%5E%5E%262.16.840.1.113883.2.9.4.3.2%26ISO",
        "collectedAt": "2025-04-14",
        "status": "GRANTED",
        "disclosureId": "100^0201"
    },
    {
        "code": "C3",
        "patientId": "PROVAX00X00X000Y%5E%5E%5E%262.16.840.1.113883.2.9.4.3.2%26ISO",
        "collectedAt": "2025-04-14",
        "status": "DENIED",
        "disclosureId": "100^0201"
    },
    {
        "code": "C4",
        "patientId": "PROVAX00X00X000Y%5E%5E%5E%262.16.840.1.113883.2.9.4.3.2%26ISO",
        "collectedAt": "2025-04-14",
        "status": "DENIED",
        "disclosureId": "100^0201"
    }
]
```

### Risposta
`HTTP 204`
</details>