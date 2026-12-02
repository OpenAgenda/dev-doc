---
title: Creazione di un luogo
description: Creare un luogo in un'agenda seguendo il metodo abituale o con un identificativo esterno a OpenAgenda
sidebar_position: 3
---

# Creazione di un luogo

```bash
POST /v2/agendas/{agendaUID}/locations
```

## In breve
* `agendaUID` è l'identificativo univoco dell'agenda in cui il luogo è registrato
* È richiesta un'[autenticazione](/authentification) in scrittura tramite token di accesso
* Se le coordinate del luogo non sono specificate, prima dell'operazione di creazione del luogo verrà eseguita una geocodifica.
* I dati che definiscono il luogo vanno inseriti direttamente nel corpo della richiesta; sono descritti in dettaglio [qui](/lieux/structure). Il `Content-Type` deve essere di tipo `application/json`.
* La risposta contiene i dettagli del luogo creato sotto una chiave `location`
* Se insieme al luogo viene caricata un'immagine, il `Content-Type` deve essere di tipo `multipart/form-data`; in tal caso i dati del luogo vanno codificati in JSON e inseriti sotto una chiave `data`, mentre l'immagine è un file inserito sotto la chiave `image`.

## Esempi

### Creazione con immagine

#### node.js

Esempio con `POST` in codifica `multipart/form-data` in cui un'immagine viene caricata insieme al luogo:

```js
import FormData from 'form-data';
import axios from 'axios';
import getImageURL from './getImageURL.js';
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';

const form = new FormData();
const imageURL = getImageURL();
const accessToken = getAccessToken();
const agendaUID = getAgendaUID();

form.append('data', JSON.stringify({
  name: 'Théâtre Beaulieu',
  address: '9 bis Bd François Blancho, 44200 Nantes',
  countryCode: 'FR',
  imageCredits: `Le nom de l'auteur`,
}));

const { data: imageStream } = await axios({
  method: 'get',
  url: getURLEncoded(imageURL)  ,
  responseType: 'stream',
});

form.append('image', imageStream);

const { data: { location: createdLocation } } = await axios({
  method: 'post',
  url: `https://api.openagenda.com/v2/agendas/${agendaUID}/locations`,
  headers: {
    ...form.getHeaders(),
    'access-token': accessToken,
  },
  data: form,
});
```

### Creazione senza immagine

#### node.js

Esempio con `POST` in codifica `application/json`:

```js
import axios from 'axios';
import getImageURL from './getImageURL.js';
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';

const { data: { location: createdLocation } } = await axios({
  method: 'post',
  url: `https://api.openagenda.com/v2/agendas/${getAgendaUID()}/locations`,
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json'
  },
  data: {
    name: 'Théâtre Beaulieu',
    address: '9 bis Bd François Blancho, 44200 Nantes',
    countryCode: 'FR',
    imageCredits: `Le nom de l'auteur`,
  },
});
```


## Creazione tramite un identificativo esterno a OpenAgenda

```bash
PUT /v2/agendas/{agendaUID}/locations/ext/{key}/{value}
```

### In breve

* `key` è il nome dell'identificativo, `value` il suo valore
* Se il luogo esiste già, verrà aggiornato
* Un luogo può essere associato a più identificativi esterni
* Un luogo associato a uno o più identificativi esterni conserva un identificativo OpenAgenda univoco (UID).

### Esempi

#### node.js

```js
import axios from 'axios';
import getImageURL from './getImageURL.js';
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';
import getInfoNantesID from './getInfoNantesID.js';

const { data: { location: createdLocation } } = await axios({
  method: 'put',
  url: `https://api.openagenda.com/v2/agendas/${getAgendaUID()}/locations/ext/infonantes/${getInfoNantesID()}`,
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json'
  },
  data: {
    name: 'Théâtre Beaulieu',
    address: '9 bis Bd François Blancho, 44200 Nantes',
    countryCode: 'FR',
    imageCredits: `Le nom de l'auteur`,
  },
});
```
