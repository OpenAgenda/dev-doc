---
title: Eliminazione di un evento
description: Eliminare un evento o rimuoverlo da un'agenda
sidebar_position: 5
---

# Eliminazione di un evento

## Metodo abituale

```bash
DELETE /v2/agendas/{agendaUID}/events/{eventUID}
```

### In breve

* `agendaUID` è l'identificativo univoco dell'agenda in cui è referenziato l'evento, `eventUID` è il suo identificativo univoco
* È richiesta un'[autenticazione](/authentification) in scrittura tramite token di accesso
* La risposta contiene i valori associati al luogo eliminato sotto una chiave `event`

Si presentano due casi:

1. L'agenda è _l'agenda di origine_ dell'evento: l'evento viene eliminato se è stato inserito come contributo sull'agenda.
2. L'agenda non è _l'agenda di origine_, l'evento è stato aggiunto tramite condivisione o aggregazione: viene allora semplicemente rimosso.

## Eliminazione tramite un identificativo esterno a OpenAgenda

```bash
DELETE /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

Consultare [questa pagina](/evenements/structure#identificativi-esterni) per saperne di più sugli identificativi esterni.
