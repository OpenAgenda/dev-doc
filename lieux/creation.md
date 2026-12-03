# Création d'un lieu

```
POST /v2/agendas/{agendaUID}/locations
```

## En bref[​](#en-bref "Lien direct vers En bref")

* `agendaUID` est l'identifiant unique de l'agenda où le lieu est référencé
* Une [authentification](https://developers.openagenda.com/authentification.md) en écriture par jeton d'accès est requise
* Si les coordonnées du lieu ne sont pas précisées, un géocodage sera effectué en amont de l'opération de création du lieu.
* Les données définissant le lieu sont à placer directement dans le corps de requête, elles sont détaillées [ici](https://developers.openagenda.com/lieux/structure.md). Le `Content-Type` doit être de type `application/json`.
* La réponse contient le détail du lieu créé sous une clé `location`
* Si une image est chargée avec le lieu, le `Content-Type` doit être de type `multipart/form-data`, auquel cas les données du lieux sont à encoder en JSON et placés sous une clé `data`, l'image étant un fichier placé sous la clé `image`.

## Exemples[​](#exemples "Lien direct vers Exemples")

### Création avec image[​](#création-avec-image "Lien direct vers Création avec image")

#### node.js[​](#nodejs "Lien direct vers node.js")

Exemple avec `POST` en encodage `multipart/form-data` où une image est chargée avec le lieu:

```
import getImageURL from './getImageURL.js';
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';

const form = new FormData();

form.append('data', JSON.stringify({
  name: 'Théâtre Beaulieu',
  address: '9 bis Bd François Blancho, 44200 Nantes',
  countryCode: 'FR',
  imageCredits: `Le nom de l'auteur`,
}));

const imageResponse = await fetch(getImageURL());

form.append('image', await imageResponse.blob(), 'image.jpg');

const response = await fetch(`https://api.openagenda.com/v2/agendas/${getAgendaUID()}/locations`, {
  method: 'POST',
  headers: {
    'access-token': getAccessToken(),
  },
  body: form,
});

const { location: createdLocation } = await response.json();
```

### Création sans image[​](#création-sans-image "Lien direct vers Création sans image")

#### node.js[​](#nodejs-1 "Lien direct vers node.js")

Exemple avec `POST` en encodage `application/json`:

```
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';

const response = await fetch(`https://api.openagenda.com/v2/agendas/${getAgendaUID()}/locations`, {
  method: 'POST',
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json'
  },
  body: JSON.stringify({
    name: 'Théâtre Beaulieu',
    address: '9 bis Bd François Blancho, 44200 Nantes',
    countryCode: 'FR',
    imageCredits: `Le nom de l'auteur`,
  }),
});

const { location: createdLocation } = await response.json();
```

## Création par un identifiant externe à OpenAgenda[​](#création-par-un-identifiant-externe-à-openagenda "Lien direct vers Création par un identifiant externe à OpenAgenda")

```
PUT /v2/agendas/{agendaUID}/locations/ext/{key}/{value}
```

\### En bref

* `key` est le nom de l'identifiant, `value` sa valeur
* Si le lieu existe déjà, il sera mis à jour
* Un lieu peut être associé à plusieurs identifiants externes
* Un lieu associé à un ou plusieurs identifiants externes garde un identifiant OpenAgenda unique (UID).

### Exemples[​](#exemples-1 "Lien direct vers Exemples")

#### node.js[​](#nodejs-2 "Lien direct vers node.js")

```
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';
import getInfoNantesID from './getInfoNantesID.js';

const response = await fetch(`https://api.openagenda.com/v2/agendas/${getAgendaUID()}/locations/ext/infonantes/${getInfoNantesID()}`, {
  method: 'PUT',
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json'
  },
  body: JSON.stringify({
    name: 'Théâtre Beaulieu',
    address: '9 bis Bd François Blancho, 44200 Nantes',
    countryCode: 'FR',
    imageCredits: `Le nom de l'auteur`,
  }),
});

const { location: createdLocation } = await response.json();
```
