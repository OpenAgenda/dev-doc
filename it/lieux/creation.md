# Creazione di un luogo

```
POST /v2/agendas/{agendaUID}/locations
```

## In breve[​](#in-breve "Link diretto a In breve")

* `agendaUID` è l'identificativo univoco dell'agenda in cui il luogo è registrato
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in scrittura tramite token di accesso
* Se le coordinate del luogo non sono specificate, prima dell'operazione di creazione del luogo verrà eseguita una geocodifica.
* I dati che definiscono il luogo vanno inseriti direttamente nel corpo della richiesta; sono descritti in dettaglio [qui](https://developers.openagenda.com/it/it/lieux/structure.md). Il `Content-Type` deve essere di tipo `application/json`.
* La risposta contiene i dettagli del luogo creato sotto una chiave `location`
* Se insieme al luogo viene caricata un'immagine, il `Content-Type` deve essere di tipo `multipart/form-data`; in tal caso i dati del luogo vanno codificati in JSON e inseriti sotto una chiave `data`, mentre l'immagine è un file inserito sotto la chiave `image`.

## Esempi[​](#esempi "Link diretto a Esempi")

### Creazione con immagine[​](#creazione-con-immagine "Link diretto a Creazione con immagine")

#### node.js[​](#nodejs "Link diretto a node.js")

Esempio con `POST` in codifica `multipart/form-data` in cui un'immagine viene caricata insieme al luogo:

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

### Creazione senza immagine[​](#creazione-senza-immagine "Link diretto a Creazione senza immagine")

#### node.js[​](#nodejs-1 "Link diretto a node.js")

Esempio con `POST` in codifica `application/json`:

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

## Creazione tramite un identificativo esterno a OpenAgenda[​](#creazione-tramite-un-identificativo-esterno-a-openagenda "Link diretto a Creazione tramite un identificativo esterno a OpenAgenda")

```
PUT /v2/agendas/{agendaUID}/locations/ext/{key}/{value}
```

### In breve[​](#in-breve-1 "Link diretto a In breve")

* `key` è il nome dell'identificativo, `value` il suo valore
* Se il luogo esiste già, verrà aggiornato
* Un luogo può essere associato a più identificativi esterni
* Un luogo associato a uno o più identificativi esterni conserva un identificativo OpenAgenda univoco (UID).

### Esempi[​](#esempi-1 "Link diretto a Esempi")

#### node.js[​](#nodejs-2 "Link diretto a node.js")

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
