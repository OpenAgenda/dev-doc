# I membri di un'agenda

## Elencare[​](#elencare "Link diretto a Elencare")

Consultare gli identificativi dei membri di un'agenda, il loro ruolo e i dettagli delle loro schede di contatto.

```
GET /v2/agendas/{agendaUID}/members
```

## In breve[​](#in-breve "Link diretto a In breve")

* `agendaUID` è l'identificativo univoco dell'agenda in cui i membri sono registrati
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in lettura o tramite token di accesso.
* L'utente autenticato deve essere moderatore o amministratore dell'agenda

## Navigazione[​](#navigazione "Link diretto a Navigazione")

| Chiave | Tipo   | Descrizione                                                                                                          |
| ------ | ------ | -------------------------------------------------------------------------------------------------------------------- |
| after  | intero | Chiave da fornire per recuperare l'insieme successivo. È indicata nella risposta dell'ultima chiamata ricevuta       |
| limit  | intero | Definisce il numero di membri recuperati per chiamata. Valore predefinito: **20**. Valore massimo possibile: **100** |

## Risposta[​](#risposta "Link diretto a Risposta")

| Chiave | Tipo       | Descrizione                                                                                |
| ------ | ---------- | ------------------------------------------------------------------------------------------ |
| total  | intero     | Il numero totale di membri                                                                 |
| items  | oggetto\[] | L'elenco dei membri                                                                        |
| after  | intero     | Valore da inserire nella chiamata successiva per recuperare il segmento di membri seguente |

Per ogni elemento dell'elenco fornito vengono indicate le informazioni seguenti.

| Chiave       | Tipo     | Descrizione                                             |
| ------------ | -------- | ------------------------------------------------------- |
| uid          | intero   | Identificativo del membro                               |
| name         | testo    | Nome utente o nome                                      |
| email        | email    | Email del membro                                        |
| phone        | telefono | Numero di telefono                                      |
| organization | testo    | Organizzazione rappresentata                            |
| role         | testo    | Ruolo del membro: administrator, moderator, contributor |

## Invitare[​](#invitare "Link diretto a Invitare")

Invitare utenti a diventare membri di un'agenda.

```
POST /v2/agendas/{agendaUID}/members/invite
```

Le informazioni seguenti devono essere inserite nel corpo della richiesta:

* `role`: Obbligatorio. I valori possibili sono `contributor`, `moderator`, `administrator`
* `emails`: Elenco delle email da invitare
* `message`: Facoltativo. Il messaggio di invito in formato markdown.

### Risposta[​](#risposta-1 "Link diretto a Risposta")

| Chiave    | Tipo       | Descrizione                                                                                                           |
| --------- | ---------- | --------------------------------------------------------------------------------------------------------------------- |
| queued    | intero     | Il totale degli inviti da elaborare. Oltre un certo numero di email, l'elaborazione passa a un'attività in background |
| processed | oggetto\[] | L'elenco dei membri invitati                                                                                          |

#### Esempio di un membro invitato[​](#esempio-di-un-membro-invitato "Link diretto a Esempio di un membro invitato")

```
{
  "userUid": null,
  "deletedUser": false,
  "name": null,
  "phone": null,
  "email": "gaetan.la@tou.ch",
  "position": null,
  "organization": null,
  "role": "moderator",
}
```
