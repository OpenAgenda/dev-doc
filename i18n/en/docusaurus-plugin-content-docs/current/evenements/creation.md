---
title: Creating an event
description: Create a new event on an agenda using the standard method or with an external identifier
sidebar_position: 3
---

# Creating an event

## Standard method

```bash
POST /v2/agendas/{agendaUID}/events
```

### In brief

This route allows creating an event **in the context of an agenda**. This means that beyond the values of the event's [standard fields](/evenements/structure#standard-fields), the values associated with the agenda's additional fields can be defined.

* `agendaUID` is the unique identifier of the agenda where the events are referenced
* A write [authentication](/authentification) via access token is required
* A `lang` parameter can be specified in the header (`lang:fr`) to simplify formatting for monolingual events
* For [in-person/on-site](/evenements/structure#attendance-mode) events, they must be linked to a location by its identifier. This identifier must be known at the time of event creation.
* With `application/json`, the data defining the event goes directly in the request body; it is detailed [here](/evenements/structure). Wrapping it in a `data` key is also accepted: both forms are equivalent.
* If an image is uploaded as a file with the event, the `Content-Type` must be `multipart/form-data`. The event data is then JSON-encoded and placed under a `data` key, the image being a file placed under the `image` key.

### Examples

#### Most basic case

At minimum, an event must have the following information defined: a title, a short description, a time slot, a location.

##### node.js

```js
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

#### A multilingual event

The `title`, `description`, `longDescription`, `keywords` and `conditions` fields are multilingual. Each language variant should be placed behind keys corresponding to the language code.

##### node.js

```js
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

#### An event with additional fields

[See here](/agendas/schemas) for details on how additional fields work.

For this example, the agenda has the following additional field defined:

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

The created event must be associated with the `Culture` theme:

#####

```js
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

#### Event with image provided by file

##### node.js

```js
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

## Creation by external identifier

An event can be created via an [external identifier](/evenements/structure#external-identifiers) external to OpenAgenda. The same route also serves for updates, when an event already exists for the given identifier:

```bash
PUT /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

### In brief

* `key` is the name of the identifier, `value` is its value
* If the event already exists, it will be updated
* An event can be associated with multiple external identifiers
* An event associated with one or more external identifiers retains a unique OpenAgenda `UID` identifier.
