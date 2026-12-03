# Creazione di un evento

## Metodo abituale[​](#metodo-abituale "Link diretto a Metodo abituale")

```
POST /v2/agendas/{agendaUID}/events
```

### In breve[​](#in-breve "Link diretto a In breve")

Questa rotta consente la creazione di un evento **nel contesto di un'agenda**. Ciò significa che, oltre ai valori dei [campi standard](https://developers.openagenda.com/it/it/evenements/structure.md#campi-standard) dell'evento, è possibile definire i valori associati ai campi aggiuntivi dell'agenda.

* `agendaUID` è l'identificativo univoco dell'agenda in cui sono referenziati gli eventi
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in scrittura tramite token di accesso
* Un parametro `lang` può essere indicato nell'header (`lang:fr`) per semplificare la formattazione degli eventi monolingue
* Gli eventi [fisici/in presenza](https://developers.openagenda.com/it/it/evenements/structure.md#modalit%C3%A0-di-partecipazione) devono essere collegati a un luogo tramite il suo identificativo. Quest'ultimo deve essere noto al momento della creazione dell'evento.
* In `application/json`, i dati che definiscono l'evento vanno inseriti direttamente nel corpo della richiesta; sono descritti in dettaglio [qui](https://developers.openagenda.com/it/it/evenements/structure.md). È ammesso anche racchiuderli in una chiave `data`: le due forme sono equivalenti.
* Se con l'evento viene caricata un'immagine tramite file, il `Content-Type` deve essere di tipo `multipart/form-data`; in tal caso i dati dell'evento vanno codificati in JSON e inseriti sotto una chiave `data`, mentre l'immagine è un file inserito sotto la chiave `image`.

### Esempi[​](#esempi "Link diretto a Esempi")

#### Caso più semplice[​](#caso-più-semplice "Link diretto a Caso più semplice")

Come minimo, un evento deve avere definite le informazioni seguenti: un titolo, una descrizione breve, una fascia oraria, un luogo.

##### node.js[​](#nodejs "Link diretto a node.js")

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

#### Un evento multilingue[​](#un-evento-multilingue "Link diretto a Un evento multilingue")

I campi `title`, `description`, `longDescription`, `keywords` e `conditions` sono multilingue. Le varianti di ciascuna lingua vanno inserite sotto chiavi corrispondenti al codice lingua.

##### node.js[​](#nodejs-1 "Link diretto a node.js")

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

#### Un evento con campi aggiuntivi[​](#un-evento-con-campi-aggiuntivi "Link diretto a Un evento con campi aggiuntivi")

[Vedere qui](https://developers.openagenda.com/it/it/agendas/schemas.md) per i dettagli sul funzionamento dei campi aggiuntivi.

In questo esempio, l'agenda ha definito il campo aggiuntivo seguente:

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

L'evento creato deve essere associato alla tematica `Culture`:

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

#### Evento con immagine fornita tramite file[​](#evento-con-immagine-fornita-tramite-file "Link diretto a Evento con immagine fornita tramite file")

##### node.js[​](#nodejs-2 "Link diretto a node.js")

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

## Creazione tramite identificativo esterno[​](#creazione-tramite-identificativo-esterno "Link diretto a Creazione tramite identificativo esterno")

Un evento può essere creato tramite un [identificativo esterno](https://developers.openagenda.com/it/it/evenements/structure.md#identificativi-esterni) a OpenAgenda. La stessa rotta serve anche per gli aggiornamenti, quando esiste già un evento per l'identificativo indicato:

```
PUT /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

### In breve[​](#in-breve-1 "Link diretto a In breve")

* `key` è il nome dell'identificativo, `value` il suo valore
* Se l'evento esiste già, verrà aggiornato
* Un evento può essere associato a più identificativi esterni
* Un evento associato a uno o più identificativi esterni conserva un identificativo OpenAgenda univoco `UID`.
