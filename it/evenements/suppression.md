# Eliminazione di un evento

## Metodo abituale[​](#metodo-abituale "Link diretto a Metodo abituale")

```
DELETE /v2/agendas/{agendaUID}/events/{eventUID}
```

### In breve[​](#in-breve "Link diretto a In breve")

* `agendaUID` è l'identificativo univoco dell'agenda in cui è referenziato l'evento, `eventUID` è il suo identificativo univoco
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in scrittura tramite token di accesso
* La risposta contiene i valori associati al luogo eliminato sotto una chiave `event`

Si presentano due casi:

1. L'agenda è *l'agenda di origine* dell'evento: l'evento viene eliminato se è stato inserito come contributo sull'agenda.
2. L'agenda non è *l'agenda di origine*, l'evento è stato aggiunto tramite condivisione o aggregazione: viene allora semplicemente rimosso.

## Eliminazione tramite un identificativo esterno a OpenAgenda[​](#eliminazione-tramite-un-identificativo-esterno-a-openagenda "Link diretto a Eliminazione tramite un identificativo esterno a OpenAgenda")

```
DELETE /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

Consultare [questa pagina](https://developers.openagenda.com/it/it/evenements/structure.md#identificativi-esterni) per saperne di più sugli identificativi esterni.
