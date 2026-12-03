# Création d'un événement

## Méthode usuelle[​](#méthode-usuelle "Lien direct vers Méthode usuelle")

```
POST /v2/agendas/{agendaUID}/events
```

### En bref[​](#en-bref "Lien direct vers En bref")

Cette route permet la création d'un événement **dans le contexte d'un agenda**. Ceci signifie qu'au delà des valeurs des [champs standard](https://developers.openagenda.com/evenements/structure.md#champs-standards) de l'événement, les valeurs associées aux champs additionnels de l'agenda peuvent être définis.

* `agendaUID` est l'identifiant unique de l'agenda où les événements sont référencés
* Une [authentification](https://developers.openagenda.com/authentification.md) en écriture par jeton d'accès est requise
* Un paramètre `lang` peut être précisé en entête (`lang:fr`) pour simplifier le formatage d'événements monolingues
* Pour les événements [physiques/in situ](https://developers.openagenda.com/evenements/structure.md#mode-de-participation), il est nécessaire de les lier à un lieu par son identifiant. Ce dernier doit être connu au moment de la création de l'événement.
* En `application/json`, les données définissant l'événement sont à placer directement dans le corps de requête, elles sont détaillées [ici](https://developers.openagenda.com/evenements/structure.md). Les envelopper dans une clé `data` est également accepté, les deux formes sont équivalentes.
* Si une image est chargée par fichier avec l'événement, le `Content-Type` doit être de type `multipart/form-data`, auquel cas les données de l'événement sont à encoder en JSON et à placer sous une clé `data`, l'image étant un fichier placé sous la clé `image`.

### Exemples[​](#exemples "Lien direct vers Exemples")

#### Cas le plus basique[​](#cas-le-plus-basique "Lien direct vers Cas le plus basique")

À minima, un événement doit avoir les informations suivantes de définies: un titre, une description courte, une plage horaire, un lieu.

##### node.js[​](#nodejs "Lien direct vers node.js")

```
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';
import getLocationUID from './getLocationUID.js';

const response = await fetch(`https://api.openagenda.com/v2/agendas/${getAgendaUID()}/events`, {
  method: 'POST',
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json',
    'lang': 'fr',
  },
  body: JSON.stringify({
    title: 'Un été au ciné, cinéma en plein air - Donne moi des ailes',
    description: 'De Nicolas Vanier - 2019 / 1h53 - Avec Louis Vazquez, Jean-Paul Rouve, Mélanie Doutey',
    locationUid: getLocationUID(),
    timings: [{
      begin: '2025-08-06T21:30:00.000+0200',
      end: '2025-08-06T23:30:00.000+0200'
    }],
  }),
});

const { event: createdEvent } = await response.json();
```

#### Un événement multilingue[​](#un-événement-multilingue "Lien direct vers Un événement multilingue")

Les champs `title`, `description`, `longDescription`, `keywords` et `conditions` sont multilingues. Les variantes de chaque langue sont à placer derrière des clés correspondant au code langue.

##### node.js[​](#nodejs-1 "Lien direct vers node.js")

```
...

const response = await fetch(`https://api.openagenda.com/v2/agendas/${getAgendaUID()}/events`, {
  method: 'POST',
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json',
  },
  body: JSON.stringify({
    title: {
      fr: 'Un été au ciné, cinéma en plein air - Donne moi des ailes',
      en: 'A summer at the movies, open-air cinema - Give me wings',
    },
    description: {
      fr: 'De Nicolas Vanier - 2019 / 1h53 - Avec Louis Vazquez, Jean-Paul Rouve, Mélanie Doutey',
      en: 'From Nicola Vanier - 2019 / 1h53 - With Louis Vazquez, Jean-Paul Rouve, Mélanie Doutey',
    },
    keywords: {
      fr: ['ciné', 'projection'],
      en: ['movies', 'projection'],
    },
    ...
  }),
});

const { event: createdEvent } = await response.json();
```

#### Un événement avec champs additionnels[​](#un-événement-avec-champs-additionnels "Lien direct vers Un événement avec champs additionnels")

[Voir ici](https://developers.openagenda.com/agendas/schemas.md) pour des détails sur le fonctionnement des champs additionnels.

Pour cet exemple, l'agenda à le champ additionnel suivant de défini:

```
{
  "field": "thematique",
  "label": "Thématique",
  "optional": false,
  "options": [
      {
          "id": 15,
          "value": "vie-associative",
          "label": "Vie associative"
      },
      {
          "id": 8,
          "value": "numerique",
          "label": "Numérique"
      },
      {
          "id": 61,
          "value": "culture",
          "label": "Culture"
      },
      ...
  ],
  "fieldType": "checkbox",
  "schemaType": "network"
},
```

L'événement créé doit être associé à la thématique `Culture`:

#####

```
...

const response = await fetch(`https://api.openagenda.com/v2/agendas/${getAgendaUID()}/events`, {
  method: 'POST',
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json',
  },
  body: JSON.stringify({
    title: {
      fr: 'Un été au ciné, cinéma en plein air - Donne moi des ailes',
    },
    ...,
    thematique: [61],
  }),
});

const { event: createdEvent } = await response.json();
```

#### Événement avec image fournie par fichier[​](#événement-avec-image-fournie-par-fichier "Lien direct vers Événement avec image fournie par fichier")

##### node.js[​](#nodejs-2 "Lien direct vers node.js")

```
import { readFile } from 'node:fs/promises';
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';

const image = new Blob([await readFile('./image.png')], { type: 'image/png' });

const form = new FormData();

form.append('data', JSON.stringify({
  title: `Titre de l'événement`,
  description: `Description courte de l'événement`,
  attendanceMode: 2,
  onlineAccessLink: 'https://openagenda.com',
  timings: [{
    begin: '2025-08-30T10:00:00+0200',
    end: '2025-08-30T11:00:00+0200',
  }]
}));
form.append('image', image, 'image.png');

await fetch(`https://api.openagenda.com/v2/agendas/${getAgendaUID()}/events`, {
  method: 'POST',
  headers: {
    'access-token': await getAccessToken(),
  },
  body: form,
});
```

## Création par identifiant externe[​](#création-par-identifiant-externe "Lien direct vers Création par identifiant externe")

Un événement peut être créé via un [identifiant externe](https://developers.openagenda.com/evenements/structure.md#identifiants-externes) à OpenAgenda. La même route sert également pour les mise à jour, lorsqu'un événement existe déjà pour l'identifiant donné:

```
PUT /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

### En bref[​](#en-bref-1 "Lien direct vers En bref")

* `key` est le nom de l'identifiant, `value` sa valeur
* Si l'événement existe déjà, il sera mis à jour
* Un événement peut être associé à plusieurs identifiants externes
* Un événement associé à un ou plusieurs identifiants externes garde un identifiant OpenAgenda unique `UID`.
