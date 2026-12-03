# Ricerca

Elencare e ricercare le agende pubblicate e indicizzate su OpenAgenda

```
GET /v2/agendas
```

## Parametri[​](#parametri "Link diretto a Parametri")

### Filtri[​](#filtri "Link diretto a Filtri")

| Chiave          | Tipo      | Descrizione                                                                                                               | Valori                                                                                                            |
| --------------- | --------- | ------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `official`      | booleano  | Filtrare in base al carattere ufficiale o meno delle agende                                                               | Non definito per impostazione predefinita. `0` per filtrare sulle agende non ufficiali, `1` per quelle ufficiali. |
| `search`        | testo     | Ricerca testuale sul titolo e sui termini chiave di un'agenda, derivati dagli eventi pubblicati: geografia, parole chiave | Esempi: `?search=Festival` o `search=Loiret`                                                                      |
| `network`       | intero    | Filtrare in base all'identificativo della rete di agende desiderata                                                       | Esempio: `?network=34480426`                                                                                      |
| `locationSet`   | intero    | Filtrare in base all'identificativo dell'insieme di luoghi desiderato                                                     | Esempio: `?locationSet=3892749`                                                                                   |
| `updatedAt.gte` | timestamp | Filtrare sulle agende aggiornate dopo un dato momento. È possibile anche la variante `updatedAt.lte`.                     | Esempio: `?updatedAt.gte=2025-07-16T12:19:00.000Z`                                                                |
| `uid`           | intero\[] | Filtrare su una o più agende tramite i loro identificativi univoci.                                                       | Esempio: `?uid=123` o `?uid[]=123&uid[]=456`                                                                      |
| `slug`          | testo\[]  | Filtrare su una o più agende tramite i loro codici URL                                                                    | Esempio: `?slug=loiret` o `slug[]=cite-des-sciences&slug[]=versailles`                                            |

### Contenuto[​](#contenuto "Link diretto a Contenuto")

| Chiave          | Variante | Tipo     | Descrizione                                                                                               | Valori                                                                                                                             |
| --------------- | -------- | -------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `includeFields` | `if`     | testo\[] | Elenco dei campi da recuperare. Utile per limitare allo stretto necessario il volume dei dati trasferiti. | `uid`, `title`, `image`, `description`, `official`, `slug`, `summary`, `schema`, `network`, `createdAt`, `locationSet`, `settings` |

### Navigazione[​](#navigazione "Link diretto a Navigazione")

| Chiave  | Tipo      | Descrizione                                                                           | Valori                                                                                                                                                                                                                                  |
| ------- | --------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `after` | intero\[] | Chiave da fornire per recuperare l'insieme successivo. Viene indicata nella risposta. | Esempio: `?after[]=1&after[]=36668061`                                                                                                                                                                                                  |
| `size`  | intero    | Numero di agende da recuperare in una chiamata. Massimo: 100.                         | Esempio: `?size=20`                                                                                                                                                                                                                     |
| `sort`  | testo     | Filtrare per agende ufficiali                                                         | `createdAt.desc` o `recentlyAddedEvents.desc`. Se non definito e con un criterio `search` definito, l'ordinamento sarà per pertinenza, altrimenti per ordine crescente di identificativo. L'ordinamento predefinito potrebbe evolvere\` |

## Esempi[​](#esempi "Link diretto a Esempi")

### curl[​](#curl "Link diretto a curl")

```
curl -H "key: VOTRE_CLE_PUBLIQUE" \
  "https://api.openagenda.com/v2/agendas?size=2&official=1"
```

...restituisce:

```
{
  "after": [1, 125325],
  "agendas": [
    {
      "uid": 62695,
      "image": "https://cdn.openagenda.com/main/agenda62695.jpg",
      "description": "Retrouvez tous les événements du patrimoine sur Grand Châtellerault",
      "official": true,
      "title": "Patrimoine Grand Châtellerault",
      "slug": "patrimoine-grand-chatellerault"
    },
    {
      "uid": 125325,
      "image": "https://cdn.openagenda.com/main/agenda125325.jpg",
      "description": "EPCC pour la connaissance, la valorisation, la conservation et la restauration des patrimoines ethnologique et muséographique en Normandie.",
      "official": true,
      "title": "La Fabrique de patrimoines en Normandie",
      "slug": "fabrique"
    }
  ],
  "total": 3886
}
```

E:

```
curl -H "key: VOTRE_CLE_PUBLIQUE" \
  "https://api.openagenda.com/v2/agendas?size=2&official=1&after[]=1&after[]=125325"
```

... per recuperare l'insieme di risultati successivo.
