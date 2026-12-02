---
title: Creazione di un evento
description: Creare un nuovo evento su un'agenda seguendo il metodo abituale o con un identificativo esterno a OpenAgenda
sidebar_position: 3
---

# Creazione di un evento

## Metodo abituale

```bash
POST /v2/agendas/{agendaUID}/events
```

### In breve

Questa rotta consente la creazione di un evento **nel contesto di un'agenda**. Ciò significa che, oltre ai valori dei [campi standard](/evenements/structure#campi-standard) dell'evento, è possibile definire i valori associati ai campi aggiuntivi dell'agenda.

* `agendaUID` è l'identificativo univoco dell'agenda in cui sono referenziati gli eventi
* È richiesta un'[autenticazione](/authentification) in scrittura tramite token di accesso
* Un parametro `lang` può essere indicato nell'header (`lang:fr`) per semplificare la formattazione degli eventi monolingue
* Gli eventi [fisici/in presenza](/evenements/structure#modalità-di-partecipazione) devono essere collegati a un luogo tramite il suo identificativo. Quest'ultimo deve essere noto al momento della creazione dell'evento.
* In `application/json`, i dati che definiscono l'evento vanno inseriti direttamente nel corpo della richiesta; sono descritti in dettaglio [qui](/evenements/structure). È ammesso anche racchiuderli in una chiave `data`: le due forme sono equivalenti.
* Se con l'evento viene caricata un'immagine tramite file, il `Content-Type` deve essere di tipo `multipart/form-data`; in tal caso i dati dell'evento vanno codificati in JSON e inseriti sotto una chiave `data`, mentre l'immagine è un file inserito sotto la chiave `image`.

:::note La chiave `data` negli esempi axios
Negli esempi seguenti, `data` è l'opzione di axios che designa il corpo della richiesta: non fa parte del JSON inviato. Il primo esempio invia quindi `{"title": ..., "description": ..., "locationUid": ..., "timings": [...]}`.
:::

### Esempi

#### Caso più semplice

Come minimo, un evento deve avere definite le informazioni seguenti: un titolo, una descrizione breve, una fascia oraria, un luogo.

##### node.js

```js
import axios from 'axios';
import getImageURL from './getImageURL.js';
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';
import getLocationUID from './getLocationUID.js';

const {
  data: {
    event: createdEvent,
  },
} = await axios({
  method: 'post',
  url: `https://api.openagenda.com/v2/agendas/${getAgendaUID()}/events`,
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json',
    'lang': 'fr',
  },
  data: {
    title: 'Un été au ciné, cinéma en plein air - Donne moi des ailes',
    description: 'De Nicolas Vanier - 2019 / 1h53 - Avec Louis Vazquez, Jean-Paul Rouve, Mélanie Doutey',
    locationUid: getLocationUID(),
    timings: [{
      begin: '2025-08-06T21:30:00.000+0200',
      end: '2025-08-06T23:30:00.000+0200'
    }],
  }
});
```

#### Un evento multilingue

I campi `title`, `description`, `longDescription`, `keywords` e `conditions` sono multilingue. Le varianti di ciascuna lingua vanno inserite sotto chiavi corrispondenti al codice lingua.

##### node.js

```js
...

const {
  data: {
    event: createdEvent,
  },
} = await axios({
  method: 'post',
  url: `https://api.openagenda.com/v2/agendas/${getAgendaUID()}/events`,
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json',
  },
  data: {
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
  },
});
```

#### Un evento con campi aggiuntivi

[Vedere qui](/agendas/schemas) per i dettagli sul funzionamento dei campi aggiuntivi.

In questo esempio, l'agenda ha definito il campo aggiuntivo seguente:

```json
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

L'evento creato deve essere associato alla tematica `Culture`:

#####

```js
...

const {
  data: {
    event: createdEvent,
  },
} = await axios({
  method: 'post',
  url: `https://api.openagenda.com/v2/agendas/${getAgendaUID()}/events`,
  headers: {
    'access-token': getAccessToken(),
    'content-type': 'application/json',
  },
  data: {
    title: {
      fr: 'Un été au ciné, cinéma en plein air - Donne moi des ailes',
    },
    ...,
    thematique: [61],
  },
});
```

#### Evento con immagine fornita tramite file

##### node.js & axios

```js
import FormData from 'form-data';
import fs from 'fs';
import path from 'path';
import axios from 'axios';
import getAccessToken from './getAccessToken.js';
import getAgendaUID from './getAgendaUID.js';

const imageStream = fs.createReadStream(path.resolve('./image.png'));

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
form.append('image', imageStream);

await axios({
  method: 'POST',
  url: `https://api.openagenda.com/v2/agendas/${getAgendaUID()}/events`,
  headers: {
    ...form.getHeaders(),
    'access-token': await getAccessToken(),
  },
  data: form,
});
```

## Creazione tramite identificativo esterno

Un evento può essere creato tramite un [identificativo esterno](/evenements/structure#identificativi-esterni) a OpenAgenda. La stessa rotta serve anche per gli aggiornamenti, quando esiste già un evento per l'identificativo indicato:

```bash
PUT /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

### In breve

* `key` è il nome dell'identificativo, `value` il suo valore
* Se l'evento esiste già, verrà aggiornato
* Un evento può essere associato a più identificativi esterni
* Un evento associato a uno o più identificativi esterni conserva un identificativo OpenAgenda univoco `UID`.
