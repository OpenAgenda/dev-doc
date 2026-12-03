# Modifica di un evento

## Metodo abituale[​](#metodo-abituale "Link diretto a Metodo abituale")

```
[POST/PATCH] /v2/agendas/${agendaUID}/events/${eventUID}
```

### In breve[​](#in-breve "Link diretto a In breve")

Questa rotta consente l'aggiornamento di un evento **nel contesto di un'agenda**. Ciò significa che, oltre ai valori dei [campi standard](https://developers.openagenda.com/it/it/evenements/structure.md#campi-standard) dell'evento, è possibile aggiornare i valori associati ai campi aggiuntivi dell'agenda, nonché lo stato (pubblicato, da moderare...) o ancora la sua messa in evidenza.

* `agendaUID` è l'identificativo univoco dell'agenda in cui è referenziato l'evento, `eventUID` è l'identificativo univoco dell'evento
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in scrittura tramite token di accesso
* Un parametro `lang` può essere indicato nell'header (`lang:fr`) per semplificare la formattazione degli eventi monolingue
* La risposta contiene il dettaglio dell'evento aggiornato sotto una chiave `event`
* Il metodo `POST` va utilizzato per gli aggiornamenti completi, `PATCH` per gli aggiornamenti parziali
* In `application/json`, i dati che definiscono l'evento vanno inseriti direttamente nel corpo della richiesta; sono descritti in dettaglio [qui](https://developers.openagenda.com/it/it/evenements/structure.md). È ammesso anche racchiuderli in una chiave `data`: le due forme sono equivalenti.
* Se con l'evento viene caricata un'immagine tramite file, il `Content-Type` deve essere di tipo `multipart/form-data`; in tal caso i dati dell'evento vanno codificati in JSON e inseriti sotto una chiave `data`, mentre l'immagine è un file inserito sotto la chiave `image`.

## Aggiornamento tramite identificativo esterno[​](#aggiornamento-tramite-identificativo-esterno "Link diretto a Aggiornamento tramite identificativo esterno")

Un evento può essere aggiornato tramite un [identificativo esterno](https://developers.openagenda.com/it/it/evenements/structure.md#identificativi-esterni) a OpenAgenda. La stessa rotta serve anche per le creazioni, quando non esiste alcun evento per l'identificativo indicato.

```
PUT /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

### In breve[​](#in-breve-1 "Link diretto a In breve")

* `key` è il nome dell'identificativo, `value` il suo valore
* Se l'evento esiste già, verrà aggiornato
* Un evento può essere associato a più identificativi esterni
* Un evento associato a uno o più identificativi esterni conserva un identificativo OpenAgenda univoco `UID`.
