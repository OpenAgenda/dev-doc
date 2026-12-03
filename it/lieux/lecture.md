# Lettura dei luoghi

## Elencare[​](#elencare "Link diretto a Elencare")

```
GET /v2/agendas/{agendaUID}/locations
```

### In breve[​](#in-breve "Link diretto a In breve")

* `agendaUID` è l'identificativo univoco dell'agenda in cui i luoghi sono registrati
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in lettura o tramite token di accesso
* La risposta contiene un segmento dell'archivio completo dei luoghi dell'agenda. Se il totale supera il numero di luoghi restituiti in una chiamata, sarà necessario predisporre un ciclo di lettura.

### Parametri[​](#parametri "Link diretto a Parametri")

#### Filtri[​](#filtri "Link diretto a Filtri")

| Chiave          | Tipo    | Descrizione                                          | Valori possibili / Esempio                         |
| --------------- | ------- | ---------------------------------------------------- | -------------------------------------------------- |
| `updatedAt.gte` | data    | Restituisce i luoghi aggiornati dopo questa data     | Formato: `YYYY-MM-DD` o `YYYY-MM-DDTHH:MM:SS+ZZZZ` |
| `updatedAt.lte` | data    | Restituisce i luoghi aggiornati prima di questa data | Idem                                               |
| `createdAt.gte` | data    | Restituisce i luoghi creati dopo questa data         | Idem                                               |
| `createdAt.lte` | data    | Restituisce i luoghi creati prima di questa data     | Idem                                               |
| `search`        | stringa | Richiesta di ricerca testuale sui luoghi             | Esempio: `"musée"`                                 |
| `state`         | intero  | Filtro per stato di verifica                         | `0` (non verificato), `1` (verificato)             |

#### Contenuto[​](#contenuto "Link diretto a Contenuto")

| Chiave     | Tipo     | Descrizione                          | Valori possibili / Esempio |
| ---------- | -------- | ------------------------------------ | -------------------------- |
| `detailed` | booleano | Restituisce tutti i campi dei luoghi | `true` o `false`           |

#### Navigazione[​](#navigazione "Link diretto a Navigazione")

| Chiave  | Tipo    | Descrizione                            | Valori possibili / Esempio                                 |
| ------- | ------- | -------------------------------------- | ---------------------------------------------------------- |
| `size`  | intero  | Numero massimo di luoghi da restituire | Esempio: `20`                                              |
| `after` | stringa | Cursore per la paginazione             | Valore fornito nella risposta precedente (`after`)         |
| `order` | stringa | Ordinamento                            | `name.asc`, `name.desc`, `createdAt.asc`, `createdAt.desc` |

### Risposta[​](#risposta "Link diretto a Risposta")

Il corpo della risposta presenta tre chiavi:

* `locations` : elenco dei luoghi corrispondenti ai criteri.
* `total` : numero totale di risultati.
* `after` : valore da utilizzare per la pagina successiva.

## Leggere un luogo[​](#leggere-un-luogo "Link diretto a Leggere un luogo")

### Tramite il suo identificativo univoco (uid)[​](#tramite-il-suo-identificativo-univoco-uid "Link diretto a Tramite il suo identificativo univoco (uid)")

```
GET /v2/agendas/{agendaUID}/locations/{locationUID}
```

La risposta conterrà tutti i dati disponibili sul luogo.

**Nota**: per limitarsi a verificare l'esistenza del luogo, utilizzare il metodo `HEAD`, che eviterà un trasferimento di dati inutile.

### Tramite un identificativo esterno (extId)[​](#tramite-un-identificativo-esterno-extid "Link diretto a Tramite un identificativo esterno (extId)")

1. Se all'identificativo esterno non è associata alcuna chiave particolare (chiave "default"):

```
/v2/agendas/{agendaUID}/locations/ext/{value}
```

2. Se l'identificativo esterno è associato a una chiave

```
/v2/agendas/{agendaUID}/locations/ext/{key}/{velue}
```
