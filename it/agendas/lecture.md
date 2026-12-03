# Configurazione di un'agenda

Consultare la configurazione, una sintesi del contenuto e lo schema di un'agenda;

```
GET /v2/agendas/{agendaUID}
```

## In breve[​](#in-breve "Link diretto a In breve")

* L'identificativo di un'agenda `agendaUID` è mostrato in fondo alla barra laterale della sua pagina su <https://openagenda.com>.
* È necessaria un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md).
* L'opzione `?detailed=1` permette di recuperare il dettaglio della configurazione di un'agenda.

## Proprietà[​](#proprietà "Link diretto a Proprietà")

| Chiave           | Caricato con `detailed` | Tipo     | Descrizione                                                                                                                                                                      |
| ---------------- | ----------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `uid`            |                         | intero   | Identificativo univoco                                                                                                                                                           |
| `title`          |                         | testo    | Titolo                                                                                                                                                                           |
| `description`    |                         | testo    | Descrizione                                                                                                                                                                      |
| `slug`           |                         | testo    | Identificativo URL                                                                                                                                                               |
| `url`            |                         | link     | Link associato all'agenda, che punta a un contenuto di riferimento, come il sito dell'organismo rappresentato dall'agenda, delle istruzioni o altro contesto legato all'agenda   |
| `official`       |                         | intero   | 1 se si tratta di un'agenda ufficiale, 0 altrimenti                                                                                                                              |
| `networkUid`     |                         | intero   | Identificativo della rete collegata all'agenda, quando definita                                                                                                                  |
| `locationSetUid` |                         | intero   | Identificativo dell'insieme di luoghi collegato all'agenda, quando definito                                                                                                      |
| `updatedAt`      |                         | data     | Data dell'ultimo aggiornamento dell'agenda                                                                                                                                       |
| `createdAt`      |                         | data     | Data di creazione dell'agenda                                                                                                                                                    |
| `memberSchemaId` |                         | intero   | Identificativo dello schema esteso del modulo membro, quando definito                                                                                                            |
| `officializedAt` |                         | data     | Data di ufficializzazione                                                                                                                                                        |
| `image`          |                         | link     | link all'immagine associata                                                                                                                                                      |
| `private`        |                         | booleano | Carattere privato dell'agenda. 1 se sì                                                                                                                                           |
| `indexed`        |                         | booleano | Stato di indicizzazione dell'agenda. 1 per indicizzata, 0 per non indicizzata                                                                                                    |
| `settings`       |                         | oggetto  | Configurazioni varie dell'agenda: tracking, filtri, messaggistica, parametri di contribuzione                                                                                    |
| `summary`        |                         | oggetto  | Dati statistici dell'agenda, aggiornati regolarmente, sulle parole chiave associate, sui conteggi degli eventi pubblicati futuri, sul riquadro geografico, sulle lingue definite |
| `network`        | sì                      | oggetto  | Informazioni relative alla rete collegata, quando definita, come il titolo (`title`), l'identificativo (`uid`), l'identificativo dello schema di rete (`formSchemaId`)           |
| `locationSet`    | sì                      | oggetto  | Informazioni relative all'insieme di luoghi, come l'identificativo (`uid`), il titolo (`title`)                                                                                  |
| `schema`         | sì                      | oggetto  | Schema evento proprio dell'agenda                                                                                                                                                |

## Esempio[​](#esempio "Link diretto a Esempio")

```
{
    "uid": 4443516,
    "title": "Service Culturel - Université de Rennes",
    "description": "Découvrez les événements culturelles de l'université. Spectacles, expositions, projets arts & sciences, patrimoine scientifique et artistique…",
    "slug": "culture-univ-rennes",
    "url": "https://culture.univ-rennes.fr/",
    "official": 1,
    "networkUid": 18279479,
    "locationSetUid": 2447036,
    "updatedAt": "2025-07-22T09:09:38.000Z",
    "createdAt": "2020-07-08T08:25:10.000Z",
    "officializedAt": "2022-05-06T10:36:43.000Z",
    "image": "https://cdn.openagenda.com/main/agenda4443516.jpg",
    "settings": {
        "contribution": {
            "type": 2,
            "defaultState": 2,
            "canPublish": [
                "administrators",
                "moderators"
            ],
            "moderateOnChangeBy": [],
            "defaultLang": null,
            "allowLocationCreate": true,
            "messages": {
                "instructions": null,
                "complete": null,
                "publication": null,
                "GDPRInformation": null
            },
            "useFields": false
        }
    },
    "summary": {
        "keywords": [
            "Rennes",
            "Paimpont",
            "Brélévenez",
            "Saint-Malo",
            "Ille-et-Vilaine",
            "Côtes-d'Armor",
            "Bretagne",
            "cinéma",
            "Cinéma",
            "sciences",
            "concert",
            "patrimoine",
            "Science",
            "théâtre",
            "collections",
            "Concert",
            "Patrimoine"
        ],
        "publishedEvents": {
            "current": 0,
            "passed": 408,
            "upcoming": 14
        },
        "languages": {
            "fr": 422,
            "de": 3,
            "en": 3,
            "es": 3,
            "it": 3
        },
        "recentlyAddedEvents": {
            "contribution": 5,
            "shared": 0,
            "aggregation": 0
        },
        "viewport": {
            "topLeft": {
                "latitude": 48.72958996798843,
                "longitude": -3.462547017261386
            },
            "bottomRight": {
                "latitude": 48.00230098888278,
                "longitude": -1.6339340060949326
            }
        }
    },
    "network": {
        "uid": 18279479,
        "formSchemaId": 23982,
        "title": "Université Rennes"
    },
    "locationSet": {
        "uid": 2447036,
        "title": "Lieux de l'université de Rennes 1"
    },
    "schema": {
        "fields": [
            {
                "field": "thematique",
                "label": {
                    "fr": "Thématique"
                },
                "optional": true,
                "display": true,
                "enable": true,
                "enableWith": null,
                "optionalWith": null,
                "min": null,
                "max": null,
                "options": [
                    {
                        "id": 2,
                        "value": "culture",
                        "label": {
                            "fr": "Culture"
                        },
                        "info": null,
                        "display": true
                    },
                    {
                        "id": 6,
                        "value": "formation-orientation",
                        "label": {
                            "fr": "Formation / Orientation"
                        },
                        "info": null,
                        "display": true
                    },
                    ...
                ],
                "fieldType": "checkbox",
                "schemaId": 23982,
                "schemaType": "network"
            },
            ...
        ]
    }
}
```
