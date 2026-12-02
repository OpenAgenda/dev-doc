---
title: Eliminare un luogo
description: Eliminare definitivamente un luogo da un'agenda
sidebar_position: 5
---

# Eliminazione di un luogo

```bash
DELETE /v2/agendas/{agendaUID}/locations/{locationUID}
```

## In breve

* `agendaUID` è l'identificativo univoco dell'agenda in cui il luogo è registrato, `locationUID` è l'identificativo univoco del luogo
* È richiesta un'[autenticazione](/authentification) in scrittura tramite token di accesso
* La risposta contiene i valori associati al luogo eliminato sotto una chiave `location`

## Eliminazione tramite un identificativo esterno a OpenAgenda

```bash
DELETE /v2/agendas/{agendaUID}/locations/ext/{key}/{value}
```

Consultare [questa pagina](/lieux/structure#identificativi-esterni) per saperne di più sugli identificativi esterni.