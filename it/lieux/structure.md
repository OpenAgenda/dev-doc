# Struttura di un luogo

Un luogo è un punto di incontro fisico: un edificio, una località, uno spazio aperto... Ecco l'elenco completo dei campi che definiscono un luogo.

| Campo                  | Codice         | Modificabile | Obbligatorio | Descrizione                                                                                                                                                   |
| ---------------------- | -------------- | ------------ | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificativo         | `uid`          |              |              | Identificativo univoco del luogo (non modificabile)                                                                                                           |
| Nome del luogo ⁽ʳ⁾     | `name`         | ✅           | ✅           | Testo (max. 100 caratteri). Esempio: *Musée de la Folie Marco*                                                                                                |
| Identificativi esterni | `extIds`       | ✅           |              | Elenco di coppie chiave/valore che identificano il luogo in insiemi di dati esterni a OpenAgenda. Vedere [più sotto](#identificativi-esterni) per i dettagli. |
| Indirizzo ⁽ʳ⁾          | `address`      | ✅           | ✅           | Testo (max. 255 caratteri)                                                                                                                                    |
| Accesso                | `access`       | ✅           |              | Testo multilingue (max. 1000 caratteri). Indicazioni per l'accesso (es. `{ fr: "Métro 3, Pont de Levallois" }`)                                               |
| Descrizione            | `description`  | ✅           |              | Testo multilingue (max. 5000 caratteri). Presentazione del luogo (vedere l'esempio per Château de Villeneuve La Comtesse)                                     |
| Immagine               | `image`        | ✅           |              | URL o oggetto dell'immagine che illustra il luogo                                                                                                             |
| Crediti immagine       | `imageCredits` | ✅           |              | Crediti relativi all'immagine                                                                                                                                 |
| Slug                   | `slug`         |              |              | Identificativo testuale non modificabile                                                                                                                      |
| Insieme di luoghi      | `setUid`       |              |              | Identificativo dell'insieme di luoghi associato (non modificabile)                                                                                            |
| Regione                | `adminLevel1`  | ✅           |              | Regione (per i luoghi in Francia)                                                                                                                             |
| Dipartimento           | `adminLevel2`  | ✅           |              | Dipartimento (per i luoghi in Francia)                                                                                                                        |
| Intercomunalità        | `adminLevel3`  | ✅           |              | Intercomunalità                                                                                                                                               |
| Città                  | `adminLevel4`  | ✅           |              | Città o comune                                                                                                                                                |
| Arrondissement         | `adminLevel5`  | ✅           |              | Per le grandi città                                                                                                                                           |
| Quartiere              | `adminLevel6`  | ✅           |              | Quartiere                                                                                                                                                     |
| Codice postale         | `postalCode`   | ✅           |              | Codice postale                                                                                                                                                |
| Codice INSEE           | `insee`        | ✅           |              | Codice INSEE del comune                                                                                                                                       |
| Paese ⁽ʳ⁾              | `countryCode`  | ✅           | ✅           | Codice paese ISO 3166‑1 alpha 2 (es. `CH`)                                                                                                                    |
| Latitudine             | `latitude`     | ✅           |              | Coordinata geografica decimale (es. `48.4102778`)                                                                                                             |
| Longitudine            | `longitude`    | ✅           |              | Coordinata geografica decimale (es. `7.4511111`)                                                                                                              |
| Fuso orario            | `timezone`     | ✅           |              | Esempio: `Europe/Paris`                                                                                                                                       |
| Sito web               | `website`      | ✅           |              | URL principale                                                                                                                                                |
| Email                  | `email`        | ✅           |              | Indirizzo email di contatto principale                                                                                                                        |
| Telefono               | `phone`        | ✅           |              | Numero di telefono di contatto principale                                                                                                                     |
| Altri link             | `links`        | ✅           |              | Elenco di collegamenti ipertestuali (es. social network, sito esterno)                                                                                        |
| Stato                  | `state`        | ✅           |              | Stato del luogo: `0` (da verificare) o `1` (verificato)                                                                                                       |
| Data di creazione      | `createdAt`    |              |              | Data di creazione (non modificabile)                                                                                                                          |
| Data di aggiornamento  | `updatedAt`    |              |              | Data dell'ultimo aggiornamento (non modificabile)                                                                                                             |
| Identificativo esterno | `extId`        |              |              | **Deprecato**: riferimento al luogo in un insieme di dati esterno a OpenAgenda                                                                                |

**(g)** generato automaticamente tramite geocodifica se non fornito

## Identificativi esterni[​](#identificativi-esterni "Link diretto a Identificativi esterni")

È possibile associare a un luogo registrato su OpenAgenda identificativi diversi dal suo identificativo univoco (UID). Quest'ultimo è sempre definito e non può essere modificato.

Gli identificativi esterni servono a collegare il luogo ad archivi di riferimento esterni a OpenAgenda. Ad esempio, il dato seguente mostra un luogo che riporta un riferimento alla [base dei luoghi culturali del ministero della Cultura francese](https://basedeslieux.culture.gouv.fr/) e un altro riferimento a un repertorio della [metropoli di Nantes](https://metropole.nantes.fr)

```
{
  ...
  "extIds": [{
    "key": "MCCBLCID",
    "value": "62adc12a-3316-5d66-9e6f-ca989ada7a13?dc93fb2a-806a-45dc-90ed-b72324c12e69"
  }, {
    "key": "InfoNantes",
    "value": "7894"
  }],
  ...
}
```
