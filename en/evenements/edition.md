# Editing an event

## Standard method[​](#standard-method "Direct link to Standard method")

```
[POST/PATCH] /v2/agendas/${agendaUID}/events/${eventUID}
```

### In brief[​](#in-brief "Direct link to In brief")

This route allows updating an event **in the context of an agenda**. This means that beyond the values of the event's [standard fields](https://developers.openagenda.com/en/en/evenements/structure.md#standard-fields), the values associated with the agenda's additional fields can be updated, as well as the state (published, to moderate...) or its featured status.

* `agendaUID` is the unique identifier of the agenda where the event is referenced, `eventUID` is the unique identifier of the event
* A write [authentication](https://developers.openagenda.com/en/en/authentification.md) via access token is required
* A `lang` parameter can be specified in the header (`lang:fr`) to simplify formatting for monolingual events
* The response contains the details of the updated event under an `event` key
* The `POST` method should be used for full updates, `PATCH` for partial updates
* With `application/json`, the data defining the event goes directly in the request body; it is detailed [here](https://developers.openagenda.com/en/en/evenements/structure.md). Wrapping it in a `data` key is also accepted: both forms are equivalent.
* If an image is uploaded as a file with the event, the `Content-Type` must be `multipart/form-data`. The event data is then JSON-encoded and placed under a `data` key, the image being a file placed under the `image` key.

## Update by external identifier[​](#update-by-external-identifier "Direct link to Update by external identifier")

An event can be updated via an [external identifier](https://developers.openagenda.com/en/en/evenements/structure.md#external-identifiers) external to OpenAgenda. The same route also serves for creations when an event does not exist for the given identifier.

```
PUT /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

### In brief[​](#in-brief-1 "Direct link to In brief")

* `key` is the name of the identifier, `value` is its value
* If the event already exists, it will be updated
* An event can be associated with multiple external identifiers
* An event associated with one or more external identifiers retains a unique OpenAgenda `UID` identifier.
