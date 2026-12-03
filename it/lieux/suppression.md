# Eliminazione di un luogo

```
DELETE /v2/agendas/{agendaUID}/locations/{locationUID}
```

## In breve[​](#in-breve "Link diretto a In breve")

* `agendaUID` è l'identificativo univoco dell'agenda in cui il luogo è registrato, `locationUID` è l'identificativo univoco del luogo
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in scrittura tramite token di accesso
* La risposta contiene i valori associati al luogo eliminato sotto una chiave `location`

## Eliminazione tramite un identificativo esterno a OpenAgenda[​](#eliminazione-tramite-un-identificativo-esterno-a-openagenda "Link diretto a Eliminazione tramite un identificativo esterno a OpenAgenda")

```
DELETE /v2/agendas/{agendaUID}/locations/ext/{key}/{value}
```

Consultare [questa pagina](https://developers.openagenda.com/it/it/lieux/structure.md#identificativi-esterni) per saperne di più sugli identificativi esterni.
