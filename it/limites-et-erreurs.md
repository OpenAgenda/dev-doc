# Limiti e codici di errore

## Limiti di scrittura[​](#limiti-di-scrittura "Link diretto a Limiti di scrittura")

Le scritture (creazioni, aggiornamenti ed eliminazioni) sono conteggiate **per account**, sommando tutte le chiavi e tutti i token di accesso.

| Account                           | Limite                                         |
| --------------------------------- | ---------------------------------------------- |
| Account convalidato da OpenAgenda | 3000 scritture al minuto                       |
| Account non ancora convalidato    | 10 scritture al minuto e 100 scritture all'ora |

Un account che ha appena creato la sua prima chiave segreta non è ancora convalidato. Per far convalidare il proprio account o innalzare un limite, scrivere a <support@openagenda.com> precisando l'uso previsto e il volume atteso.

Una scrittura oltre il limite non viene elaborata. L'API risponde con il codice `429` e un header `Retry-After` che indica il numero di secondi da attendere prima di riprovare:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 43

{
  "message": "too many writes: an account OpenAgenda has not validated writes at most 10 times a minute and 100 times an hour; contact support@openagenda.com to raise the limit"
}
```

Una richiesta rifiutata non viene conteggiata: per riprendere è sufficiente attendere l'intervallo indicato.

## Limiti di lettura[​](#limiti-di-lettura "Link diretto a Limiti di lettura")

Le letture sono conteggiate **per account**, sommando tutte le chiavi e tutti i token di accesso, e sono soggette a due limiti:

| Limite       | Valore                  |
| ------------ | ----------------------- |
| Chiamate     | 1000 chiamate al minuto |
| Volume letto | 500 MB al giorno        |

Il volume letto è la dimensione complessiva delle risposte alle letture e alle ricerche di eventi. Una risposta con 300 eventi completi pesa molto più di una risposta con 10 identificativi: viene conteggiato questo peso, non il numero di eventi. A titolo indicativo, un evento completo pesa circa 6 kB, cioè nell'ordine di 80 000 eventi completi al giorno.

Un account che supera uno di questi limiti può vedersi rifiutare le richieste con il codice `429`.

Se l'uso previsto richiede di più, scrivere a <support@openagenda.com> precisando l'uso previsto e il volume atteso.

### Ridurre il volume letto[​](#ridurre-il-volume-letto "Link diretto a Ridurre il volume letto")

Quattro parametri riducono il volume di una sincronizzazione. Sono descritti in dettaglio nella [lettura degli eventi](https://developers.openagenda.com/it/it/evenements/lecture.md#sincronizzare-una-base-di-dati-di-eventi).

| Parametro             | Effetto                                                                                               | Esempio                               |
| --------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------- |
| `includeFields`, `if` | Restituisce solo i campi elencati. Da usare al posto di `detailed=1` fin dal passaggio in produzione. | `if[]=uid&if[]=title`                 |
| `updatedAt[gte]`      | Restituisce solo gli eventi modificati a partire da una data.                                         | `updatedAt[gte]=2026-12-01T06:00:00Z` |
| `removed`             | Con `null`, include gli eventi rimossi dall'ultimo passaggio.                                         | `removed=null`                        |
| `monolingual`         | Restituisce una sola lingua.                                                                          | `monolingual=fr`                      |

## Dimensione delle richieste[​](#dimensione-delle-richieste "Link diretto a Dimensione delle richieste")

* Un corpo della richiesta in `application/json` è limitato a 100 kB. Oltre questa soglia, l'API risponde `400` con il messaggio `request body is too large`.
* I vincoli sulle immagini sono descritti in dettaglio nella [struttura di un evento](https://developers.openagenda.com/it/it/evenements/structure.md#immagine).

## Durata di validità del token di accesso[​](#durata-di-validità-del-token-di-accesso "Link diretto a Durata di validità del token di accesso")

Un token di accesso è valido un'ora. Vedere [Autenticazione](https://developers.openagenda.com/it/it/authentification.md#utilizzo-del-token).

## Codici di errore[​](#codici-di-errore "Link diretto a Codici di errore")

Le risposte di errore sono in formato JSON.

| Codice | Significato                                                                                                        | Corpo della risposta                                                    |
| ------ | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| `400`  | Dati non validi o corpo della richiesta illeggibile                                                                | `errors`: l'elenco dei campi in errore (vedere sotto), oppure `message` |
| `401`  | Chiave segreta non valida alla richiesta di un token, oppure autenticazione mancante                               | `message`                                                               |
| `403`  | Token di accesso assente, non valido o scaduto, chiave non riconosciuta, oppure permessi insufficienti sull'agenda | `error` o `message`                                                     |
| `404`  | Agenda, evento, luogo o rotta non trovati                                                                          | `error` o `message`                                                     |
| `409`  | Operazione in conflitto con lo stato attuale, ad esempio la rimozione dell'ultimo amministratore di un'agenda      | `message`                                                               |
| `429`  | [Limite di scrittura](#limiti-di-scrittura) o [di lettura](#limiti-di-lettura) raggiunto                           | `message`, con l'header `Retry-After`                                   |
| `500`  | Errore lato server                                                                                                 | `message`. Se l'errore persiste, scrivere a <support@openagenda.com>    |

### Errori di validazione[​](#errori-di-validazione "Link diretto a Errori di validazione")

Quando un evento o un luogo viene rifiutato in fase di creazione o di aggiornamento, la risposta `400` descrive in dettaglio ogni campo in errore:

```
{
  "errors": [
    {
      "field": "title",
      "code": "required",
      "message": "a string is required",
      "lang": "fr",
      "step": "validation"
    }
  ]
}
```

* `field`: il campo interessato
* `code`: il codice dell'errore, stabile, da utilizzare nelle proprie elaborazioni
* `message`: una spiegazione in inglese, destinata allo sviluppatore

### Token scaduto[​](#token-scaduto "Link diretto a Token scaduto")

Una scrittura effettuata con un token scaduto riceve un codice `403`:

```
{
  "error": "access token is expired"
}
```

È quindi sufficiente [richiedere un nuovo token](https://developers.openagenda.com/it/it/authentification.md#ottenimento-del-token-di-accesso) e ripetere la richiesta.
