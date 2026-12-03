---
title: Lettura dei luoghi
description: Elencare o consultare un luogo di un'agenda
sidebar_position: 2
---

# Lettura dei luoghi

## Elencare

```bash
GET /v2/agendas/{agendaUID}/locations
```

### In breve

* `agendaUID` è l'identificativo univoco dell'agenda in cui i luoghi sono registrati
* È richiesta un'[autenticazione](/authentification) in lettura o tramite token di accesso
* La risposta contiene un segmento dell'archivio completo dei luoghi dell'agenda. Se il totale supera il numero di luoghi restituiti in una chiamata, sarà necessario predisporre un ciclo di lettura.

### Parametri

#### Filtri

| Chiave           | Tipo    | Descrizione                                           | Valori possibili / Esempio                                 |
| ---------------- | ------- | ----------------------------------------------------- | ---------------------------------------------------------- |
| `updatedAt.gte` | data    | Restituisce i luoghi aggiornati dopo questa data      | Formato: `YYYY-MM-DD` o `YYYY-MM-DDTHH:MM:SS+ZZZZ`         |
| `updatedAt.lte` | data    | Restituisce i luoghi aggiornati prima di questa data  | Idem                                                       |
| `createdAt.gte` | data    | Restituisce i luoghi creati dopo questa data          | Idem                                                       |
| `createdAt.lte` | data    | Restituisce i luoghi creati prima di questa data      | Idem                                                       |
| `search`         | stringa | Richiesta di ricerca testuale sui luoghi              | Esempio: `"musée"`                                         |
| `state`          | intero  | Filtro per stato di verifica                          | `0` (non verificato), `1` (verificato)                     |

#### Contenuto

| Chiave           | Tipo     | Descrizione                                    | Valori possibili / Esempio                                 |
| ---------------- | -------- | ---------------------------------------------- | ---------------------------------------------------------- |
| `detailed`       | booleano | Restituisce tutti i campi dei luoghi           | `true` o `false`                                           |

#### Navigazione

| Chiave           | Tipo    | Descrizione                                    | Valori possibili / Esempio                                 |
| ---------------- | ------- | ---------------------------------------------- | ---------------------------------------------------------- |
| `size`           | intero  | Numero massimo di luoghi da restituire         | Esempio: `20`                                              |
| `after`          | stringa | Cursore per la paginazione                     | Valore fornito nella risposta precedente (`after`)         |
| `order`          | stringa | Ordinamento                                    | `name.asc`, `name.desc`, `createdAt.asc`, `createdAt.desc` |

### Risposta

Il corpo della risposta presenta tre chiavi:

* `locations` : elenco dei luoghi corrispondenti ai criteri.
* `total` : numero totale di risultati.
* `after` : valore da utilizzare per la pagina successiva.

## Leggere un luogo

### Tramite il suo identificativo univoco (uid)

```bash
GET /v2/agendas/{agendaUID}/locations/{locationUID}
```

La risposta conterrà tutti i dati disponibili sul luogo.

**Nota**: per limitarsi a verificare l'esistenza del luogo, utilizzare il metodo `HEAD`, che eviterà un trasferimento di dati inutile.

### Tramite un identificativo esterno (extId)

1. Se all'identificativo esterno non è associata alcuna chiave particolare (chiave "default"):

```bash
/v2/agendas/{agendaUID}/locations/ext/{value}
```

2. Se l'identificativo esterno è associato a una chiave

```bash
/v2/agendas/{agendaUID}/locations/ext/{key}/{velue}
```