# Autenticazione

Come autenticarsi prima delle chiamate API in consultazione o in modifica.

## In breve[​](#in-breve "Link diretto a In breve")

Le chiavi si creano dalla [sezione API](https://openagenda.com/settings/apiKey) delle impostazioni del proprio account OpenAgenda. Ne esistono due tipi, che non vedono gli stessi contenuti:

| Chiave       | Prefisso | Che cosa vede                                                                                                                                                   | Dove collocarla                                    |
| ------------ | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Pubblica** | `oa_pk_` | Ciò che vede un visitatore non connesso: gli eventi **pubblicati** delle agende pubbliche                                                                       | Può comparire in una pagina web                    |
| **Segreta**  | `oa_sk_` | Ciò che si vede una volta connessi, in base al proprio ruolo in ciascuna agenda (eventi da controllare, rifiutati, campi riservati). Permette anche di scrivere | **Solo lato server**, mai nel codice di una pagina |

Una chiave pubblica non rappresenta il suo titolare

Anche se si amministra un'agenda, una chiave pubblica la legge come un visitatore anonimo. Per leggere eventi non pubblicati, utilizzare una chiave segreta.

La procedura di autenticazione cambia a seconda che si desideri leggere o modificare dei contenuti. La procedura prevista per le modifiche funziona anche per le letture.

## Sola consultazione[​](#sola-consultazione "Link diretto a Sola consultazione")

Per le operazioni di consultazione è sufficiente passare una chiave nell'header della richiesta.

Un esempio:

```
curl -H "key: VOTRE_CLE" https://api.openagenda.com/v2/agendas
```

**Nota**:

* È anche possibile inserire la chiave nella query: `?key=votreclé`. Questo metodo è sconsigliato perché lascia tracce della chiave in log e cronologie. Non utilizzarlo mai con una chiave segreta.
* Anche un **token di accesso** ottenuto con **la chiave segreta** di un account può essere utilizzato per le operazioni di lettura.
* Dalla scheda *Avanzate* dell'amministrazione di un'agenda è possibile creare delle **chiavi di agenda**. Leggono soltanto quell'agenda, con i permessi di un amministratore (eventi non pubblicati compresi): vanno conservate lato server.
* Le chiavi **senza prefisso** sono le chiavi ereditate dal vecchio sistema di chiavi. Una chiave pubblica senza prefisso legge con i permessi del proprio account, eventi non pubblicati compresi: non va inserita in una pagina web; per questo uso è preferibile generare una chiave pubblica `oa_pk_`.

## Modifica[​](#modifica "Link diretto a Modifica")

Per la modifica di contenuti tramite API è necessaria una chiave segreta.

### Recupero della chiave[​](#recupero-della-chiave "Link diretto a Recupero della chiave")

1. Accedere al proprio account OpenAgenda
2. Aprire la [sezione "API"](https://openagenda.com/settings/apiKey) nelle impostazioni
3. Se necessario, generare una nuova chiave API segreta facendo clic sull'azione associata al campo in cui è mostrata la chiave.

### Utilizzo[​](#utilizzo "Link diretto a Utilizzo")

La chiave segreta permette di ottenere un token di accesso dalla durata limitata, che dovrà essere passato nell'header di tutte le richieste successive:

#### Ottenimento del token di accesso[​](#ottenimento-del-token-di-accesso "Link diretto a Ottenimento del token di accesso")

È sufficiente una richiesta `POST` sulla rotta `https://api.openagenda.com/v2/requestAccessToken` con, nell'header, la chiave segreta associata a una chiave `code`. Ecco alcuni esempi:

##### bash[​](#bash "Link diretto a bash")

```
curl -X POST "https://api.openagenda.com/v2/requestAccessToken" -H "Content-Type: application/json" -d'
{
  "code": VOTRE_CLE_SECRETE
}'
```

##### node.js[​](#nodejs "Link diretto a node.js")

```
const response = await fetch('https://api.openagenda.com/v2/requestAccessToken', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    code: VOTRE_CLE_SECRETE
  }),
});

const {
  access_token,
  expires_in
} = await response.json();
```

#### Utilizzo del token[​](#utilizzo-del-token "Link diretto a Utilizzo del token")

Una volta ottenuto, il token va passato nell'header della richiesta sotto una chiave `access-token` finché non è scaduto. Alla scadenza, deve essere generato un nuovo token.

Un token è valido **un'ora**. Il valore `expires_in` della risposta indica la sua durata di validità residua in secondi. Una richiesta effettuata con un token scaduto riceve un codice `403`, vedere [Limiti e codici di errore](https://developers.openagenda.com/it/it/limites-et-erreurs.md#token-scaduto).

##### bash[​](#bash-1 "Link diretto a bash")

```
curl -X GET "https://api.openagenda.com/v2/agendas" -H "Content-Type: application/json" -H "access-token: VOTRE_TOKEN"
```

##### node.js[​](#nodejs-1 "Link diretto a node.js")

```
const response = await fetch('https://api.openagenda.com/v2/agendas', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'access-token': VOTRE_TOKEN
  }
});
```

## Permessi delle chiavi[​](#permessi-delle-chiavi "Link diretto a Permessi delle chiavi")

Ogni chiave può avere una data di scadenza e un elenco di operazioni autorizzate, in lettura o in scrittura, configurabili dalla [sezione API](https://openagenda.com/settings/apiKey) delle impostazioni. Una richiesta che esce da queste autorizzazioni viene rifiutata. Vedere [Permessi delle chiavi API](https://developers.openagenda.com/it/it/evolutions/cles-api.md).
