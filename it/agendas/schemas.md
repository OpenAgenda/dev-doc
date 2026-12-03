# Schemi e campi aggiuntivi

Dettaglio del funzionamento dello schema evento di un'agenda e dei campi aggiuntivi.

## Lo schema evento di un'agenda[​](#lo-schema-evento-di-unagenda "Link diretto a Lo schema evento di un'agenda")

Alla sua creazione, un'agenda propone un modulo evento derivato da uno schema evento standardizzato sulla piattaforma. I campi che compongono questo schema sono definiti sotto la chiave `schema.fields` della [configurazione di un'agenda](https://developers.openagenda.com/it/it/agendas/lecture.md).

```
{
  "title": ...,
  "summary": {...},
  "settings": {...},
  ...,
  "schema": {
    "fields": [
      ...
    ]
  },
  ...
}
```

Ogni campo è descritto dalle chiavi seguenti:

| Chiavi                                | Tipo       | Descrizione                                                                                                                                                                                                                                                                | Valori                                                                                                             |
| ------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `field`                               | testo      | Il codice del campo, derivato dall'etichetta iniziale                                                                                                                                                                                                                      | Esempio: `thematiques`                                                                                             |
| `fieldType`                           | testo      | Il tipo del campo                                                                                                                                                                                                                                                          | Esempi: `checkbox`, `radio`, `select`, `multiselect`, `integer`, `multilingual`, `textarea`, `markdown`, `text`... |
| `label`, `info`, `placeholder`, `sub` | testo      | Testo o multilingue. Valori delle etichette utilizzate per la visualizzazione del campo nel modulo.                                                                                                                                                                        | Esempio: `{ "fr": "Thématiques" }`                                                                                 |
| `optional`                            | booleano   | Per impostazione predefinita `true`. Il carattere facoltativo del campo. Se è `false`, il campo deve essere compilato a ogni creazione o aggiornamento dell'evento.                                                                                                        |                                                                                                                    |
| `options`                             | oggetto\[] | Elenco di opzioni per i campi a scelta (es.: `radio`, `checkbox`, `select`...). Per le creazioni/gli aggiornamenti di un evento, è la sottochiave `id` dell'opzione desiderata che deve essere specificata nel corpo della richiesta in corrispondenza del nome del campo. | Esempio: `[{"id": 1, "label": {"fr": "Musique"}, "value": "musique"}]`                                             |
| `schemaType`                          | testo      | Il tipo di schema da cui proviene il campo: `event` per i campi standard, `agenda` o `network` per i campi aggiuntivi.                                                                                                                                                     |                                                                                                                    |
| `languages`                           | testo\[]   | L'elenco delle lingue nel caso di campi di testo multilingue. Elenco vuoto per i campi in cui la scelta delle lingue è libera                                                                                                                                              | Esempio `["fr", "de"]`                                                                                             |

Ad esempio, il titolo di un evento è descritto così:

```
{
  "languages": [],
  "field": "title",
  "fieldType": "text",
  "optional": false,
  "max": 150,
  "label": {
    "fr": "Titre",
    "en": "Title",
    "it": "Titolo",
    "de": "Titel",
    "es": "Título"
  },
  "placeholder": {
    "fr": "Le titre de votre événement",
    "en": "Title of your event",
    "it": "Il titolo del tuo evento",
    "de": "Titel Ihrer Veranstaltung",
    "es": "El título de su evento"
  },
  "purpose": {
    "fr": "Titre de l'événement",
    "en": "Title of the event",
    "es": "Nombre del evento"
  },
  "schemaType": "event"
}
```

## I campi aggiuntivi[​](#i-campi-aggiuntivi "Link diretto a I campi aggiuntivi")

Lo schema standard evento può essere completato da campi detti aggiuntivi, definiti a livello di un'agenda oppure di una rete. In tal caso, questi campi compaiono nella configurazione `schema` e hanno un `schemaType` che precisa la provenienza dell'aggiunta: `agenda` o `network`.

### Tipi[​](#tipi "Link diretto a Tipi")

Il tipo di ogni campo è precisato sotto la chiave `fieldType`. I tipi si suddividono principalmente in tre categorie:

* **I campi testuali**: testo semplice, testo su più righe, HTML, markdown, multilingue. In questi casi, i valori sono associati direttamente alle chiavi "field" dei campi senza alcuna conversione particolare.
* **I campi a opzioni**: elenco a scelta singola, a scelta multipla, select o multi-select. I valori associati alle chiavi in questo caso sono gli identificativi delle opzioni selezionate (vedere l'esempio più sotto).
* **I campi file**: non sono gestibili tramite API

Eccone l'elenco completo:

| Tipo               | Chiave      | A opzioni | Multilinguismo possibile |
| ------------------ | ----------- | --------- | ------------------------ |
| Radio              | radio       | x         |                          |
| Checkbox           | checkbox    | x         |                          |
| Select             | select      | x         |                          |
| Multiselect        | multiselect | x         |                          |
| Intero             | integer     |           |                          |
| Numero             | number      |           |                          |
| Testo              | text        |           | x                        |
| Testo su più righe | textearea   |           | x                        |
| Markdown           | markdown    |           | x                        |
| HTML               | html        |           | x                        |
| Immagine           | image       |           |                          |
| File               | file        |           |                          |

### Esempio[​](#esempio "Link diretto a Esempio")

Il caso più frequente è quello di un modulo evento standard completato da un campo di categorie o tematiche: un campo a scelta di tipo `radio` o `checkbox`:

```
{
  "field": "categories",
  "label": "Catégories",
  "optional": false,
  "options": [
      {
          "id": 1,
          "value": "balade-decouverte-visite",
          "label": "Balade - découverte - visite"
      },
      {
          "id": 2,
          "value": "conference-rencontre-debat",
          "label": "Conférence - rencontre - débat"
      },
      {
          "id": 3,
          "value": "exposition",
          "label": "Exposition"
      },
      {
          "id": 4,
          "value": "fete-salon-marche",
          "label": "Fête - salon - marché"
      },
      {
          "id": 5,
          "value": "musique",
          "label": "Musique"
      },
      ...
  ],
  "fieldType": "checkbox",
  "schemaType": "network"
}
```

Gli eventi inseriti e letti nell'agenda avranno i propri dati completati da una chiave che riprende il nome del campo aggiuntivo: `categories`:

```
{
  "title": { "fr": "Festival d'été" },
  ...
  "categories": [4],
  ...
}
```
