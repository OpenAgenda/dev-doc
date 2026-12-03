# Integrazione dei dati di biglietteria: le offerte

L'API espone le tariffe e le disponibilità degli eventi venduti su una biglietteria. Questa pagina descrive il funzionamento **attuale** dell'API v2.

La funzionalità è in produzione e **si attiva agenda per agenda**, su richiesta, durante la fase di test. Oggi i dati sono alimentati da connettori di sincronizzazione che scrivono tramite l'API. Su un'agenda in cui non è attivata, una scrittura di biglietteria viene rifiutata (`422 offers.disabled`, vedere [Scrittura](#scrittura)).

I campi di biglietteria sono **additivi**: `registration`, `conditions` e gli altri campi esistenti mantengono il loro formato. Un evento senza biglietteria non viene modificato.

Per il contesto di questa evoluzione, consultare [questa pagina](https://doc.openagenda.com/fr/article/integration-des-infos-de-billetteries-1rwtkhr/). Per qualsiasi osservazione: <support@openagenda.com>.

## Panoramica[​](#panoramica "Link diretto a Panoramica")

```
{
  "uid": 31148791,
  "title": { "fr": "INCONSTANCE" },

  "offers": [ /* catalogo: chi vende, a quali tariffe */ ],
  "offersAggregate": { /* riepilogo calcolato in lettura */ },
  "availabilityUpdatedAt": "2026-11-25T13:00:31.000Z",

  "timings": [
    {
      "id": "6G3S74",
      "begin": "2027-02-18T20:00:00+01:00",
      "end": "2027-02-18T21:15:00+01:00",
      "availability": [ /* stato della vendita, una riga per biglietteria */ ]
    }
  ]
}
```

* `offers` è una **lista**: uno stesso evento può essere venduto su più biglietterie (10 fonti al massimo).
* `offersAggregate` riassume l'evento per una visualizzazione breve: disponibilità, categoria di prezzo, fascia di prezzo, link di prenotazione.
* `timings[].availability` indica, per ogni data e ogni biglietteria, se è possibile prenotare.
* `availabilityUpdatedAt` permette di seguire i cambiamenti di disponibilità senza rileggere tutta l'agenda.

## Lettura[​](#lettura "Link diretto a Lettura")

| Rotta                                                   | Che cosa restituisce                                                                       |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `GET /v2/agendas/{agendaUID}/events/{eventUID}`         | Tutti i campi, comprese le etichette delle tariffe                                         |
| `GET /v2/agendas/{agendaUID}/events/ext/{key}/{value}`  | Come la precedente, tramite identificativo esterno                                         |
| `GET /v2/agendas/{agendaUID}/events?detailed=1`         | `offers` **senza le etichette delle tariffe**, `offersAggregate`, `timings[].availability` |
| `GET /v2/agendas/{agendaUID}/events` (senza `detailed`) | Nessun campo di biglietteria                                                               |

Le etichette delle tariffe (`offers[].tiers[].label`) sono restituite solo nella lettura di un singolo evento. Rappresentano la maggior parte del peso di un catalogo, e un elenco non ne ha bisogno: `offersAggregate` è pensato per questo. Per visualizzare la griglia completa, leggere la scheda dell'evento.

Con `includeFields[]`, indicare `offers`, `offersAggregate` o `timings` non basta: aggiungere anche `registration`, è lui che attiva il caricamento del catalogo. Senza di esso, i campi di biglietteria e le righe `timings[].availability` non vengono restituiti.

Le copie `firstTiming`, `lastTiming` e `nextTiming` non contengono l'inventario: va letto in `timings[]`.

## `offers` — il catalogo per biglietteria[​](#offers--il-catalogo-per-biglietteria "Link diretto a offers--il-catalogo-per-biglietteria")

Esempio reale (ridotto a due tariffe):

```
"offers": [
  {
    "provider": "mapado",
    "currency": "EUR",
    "pricing": "paid",
    "syncedAt": "2026-11-19T13:30:00.099Z",
    "source": {
      "ref": "842800",
      "url": "https://billetterie-ligeria.sainte-luce-loire.com/event/842800-inconstance"
    },
    "tiers": [
      {
        "sourceRef": "28503608",
        "label": { "fr": "Tarif solidaire" },
        "offerType": "standard",
        "priceCents": 1700,
        "saleStart": "2026-06-23T12:00:00+02:00"
      },
      {
        "sourceRef": "28503580",
        "label": { "fr": "Plein tarif" },
        "offerType": "standard",
        "priceCents": 2500,
        "saleStart": "2026-06-23T10:00:00+02:00"
      }
    ]
  }
]
```

| Campo                                                | Note                                                                                                                                                                                                       |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `provider`                                           | `billetweb` \| `eventbrite` \| `helloasso` \| `mapado` \| `weezevent` \| `passculture` \| `manual`                                                                                                         |
| `currency`                                           | Codice ISO 4217. Una fonte = una valuta.                                                                                                                                                                   |
| `pricing`                                            | Categoria dichiarata dalla fonte: `free` \| `paid` \| `donation` \| `mixed` \| `unknown`                                                                                                                   |
| `source.ref`                                         | Identificativo dell'evento lato biglietteria                                                                                                                                                               |
| `source.url`                                         | Pagina pubblica di prenotazione                                                                                                                                                                            |
| `syncedAt`                                           | Ultima sincronizzazione del catalogo (non dell'inventario, che ha il proprio `syncedAt` per riga)                                                                                                          |
| `onSaleFromBeforeBegin` / `onSaleThroughBeforeBegin` | Opzionali. Finestra di vendita relativa a ogni data, espressa come durata ISO 8601 (es. `P30D`: apertura 30 giorni prima). Già applicata a `availability`: da leggere come una regola, non da ricalcolare. |
| `tiers[]`                                            | La griglia delle tariffe, 50 al massimo per fonte. Assente se la fonte non ne ha ancora inviate, `[]` se è stata svuotata.                                                                                 |

### `tiers[]` — una tariffa[​](#tiers--una-tariffa "Link diretto a tiers--una-tariffa")

| Campo                   | Note                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `sourceRef`             | Identificativo della tariffa lato biglietteria. Obbligatorio.                                                       |
| `label`                 | Oggetto multilingue, con almeno una lingua compilata. **Restituito solo nella lettura di un singolo evento.**       |
| `offerType`             | `standard` (predefinito) \| `donation` \| `membership`                                                              |
| `priceCents`            | Intero, nell'unità minore della valuta (`1700` = 17,00 €)                                                           |
| `minAmountCents`        | Importo minimo di una tariffa `donation` (prezzo libero), se ne ha uno. Una tariffa `donation` non ha `priceCents`. |
| `saleStart` / `saleEnd` | Per la visualizzazione («in vendita fino al 12 novembre»). Non entrano nel calcolo di `availability`.               |

## `offersAggregate` — il riepilogo[​](#offersaggregate--il-riepilogo "Link diretto a offersaggregate--il-riepilogo")

Calcolato a ogni lettura, presente su ogni evento che ha un catalogo. È il campo da utilizzare per una scheda o un elenco.

```
"offersAggregate": {
  "availability": "available",
  "pricing": "paid",
  "price": { "minCents": 1700, "maxCents": 2500, "currency": "EUR" },
  "links": [
    {
      "provider": "mapado",
      "url": "https://billetterie-ligeria.sainte-luce-loire.com/event/842800-inconstance"
    }
  ]
}
```

| Campo          | Note                                                                                                                                                                                                                                                                                                                  |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `availability` | Una stringa: `available` \| `limited` \| `notYetOnSale` \| `soldOut` \| `salesClosed` \| `unknown` \| `mixed`, oppure `null` quando non si può dire nulla (tutte le date passate, nessuna riga utilizzabile).                                                                                                         |
| `pricing`      | Categoria consolidata sulle fonti e sulle date. `mixed` se divergono (una data gratuita, un'altra a pagamento).                                                                                                                                                                                                       |
| `price`        | Fascia di prezzo, nell'unità minore. `null` quando non può essere calcolata sull'intera griglia: una fonte senza tariffe, una tariffa `membership` senza prezzo, fonti con valute diverse. Una fascia parziale sarebbe errata. `maxCents: null` significa **senza tetto massimo** (prezzo libero), non «sconosciuto». |
| `links`        | Una voce per ogni biglietteria che ha un URL di prenotazione, nell'ordine del catalogo. `null` se non ce n'è nessuna, e su un evento annullato.                                                                                                                                                                       |

`price` tiene conto delle tariffe specifiche di una data (vedere [Sovrascrittura per data](#sovrascrittura-per-data--timingsoffers)), cosa che la griglia `offers` non mostra. Per «a partire da X €», utilizzare `price.minCents`.

### Come viene consolidato `availability`[​](#come-viene-consolidato-availability "Link diretto a come-viene-consolidato-availability")

Contano solo le date **che non sono terminate** e che hanno almeno una riga. Ogni data viene prima riassunta a partire dalle sue righe (stati risolti, vedere più avanti):

```
available     se una biglietteria vende la data
limited       altrimenti, se una biglietteria ha pochi posti
notYetOnSale  altrimenti, se una biglietteria non ha ancora aperto la vendita
soldOut       se tutte le biglietterie sono al completo
salesClosed   se la vendita è chiusa presso tutte
unknown       altrimenti (ad esempio una biglietteria al completo e una chiusa)
```

Poi l'evento, a partire dalle sue date:

```
available     se almeno una data è available
limited       altrimenti, se almeno una data è limited
soldOut       se tutte le date sono soldOut
notYetOnSale  se tutte le date sono notYetOnSale
salesClosed   se tutte le date sono salesClosed
unknown       se tutte le date sono unknown
mixed         altrimenti: le date non dicono la stessa cosa (da visualizzare come «vedere le date»)
```

`null` se non resta alcuna data futura con una riga. Lo stato dell'evento ha la precedenza sulle righe: un evento **al completo** è `soldOut`, un evento **annullato** è `salesClosed`.

## `timings[].id` — l'identificativo di data[​](#timingsid--lidentificativo-di-data "Link diretto a timingsid--lidentificativo-di-data")

```
{ "id": "6G3S74", "sourceRef": "3200414", "begin": "2027-02-18T20:00:00+01:00", "end": "2027-02-18T21:15:00+01:00" }
```

* **Formato**: 6 caratteri, cifre e maiuscole senza `I`, `L`, `O`, `U` (`^[0-9ABCDEFGHJKMNPQRSTVWXYZ]{6}$`).
* **Stabile**: conservato da una scrittura all'altra. Una data inviata senza `id` viene abbinata a una data memorizzata tramite il suo `sourceRef`, poi tramite il suo orario di inizio; una data che nessun abbinamento ritrova riceve un nuovo `id`. Un `id` inviato nel formato corretto viene conservato tale e quale. Il server non sposta mai un `id` verso un'altra data.
* **Assente** su una data che non ne ha ancora ricevuto uno (un evento vecchio mai riscritto).
* `sourceRef` (opzionale) è la propria chiave per la data. Alla sincronizzazione successiva, una data inviata con lo stesso `sourceRef` mantiene il suo `id` anche se i suoi orari sono cambiati: è ciò che permette a un connettore di seguire una sessione rinviata.

È questo `id` che identifica una data nella rotta di inventario (vedere [Scrittura](#scrittura)).

## `timings[].availability` — l'inventario[​](#timingsavailability--linventario "Link diretto a timingsavailability--linventario")

Una lista per data, **una riga per biglietteria**: la stessa data può essere al completo sul pass Culture e aperta al grande pubblico.

```
"availability": [
  {
    "provider": "mapado",
    "status": "available",
    "sourceRef": "3200414",
    "syncedAt": "2026-11-25T13:00:00.112Z",
    "onSaleThrough": "2027-02-18T21:00:00+01:00"
  }
]
```

| Campo                          | Note                                                                                                                                                                                         |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `provider`                     | La biglietteria interessata                                                                                                                                                                  |
| `status`                       | `available` \| `limited` \| `soldOut` \| `notYetOnSale` \| `salesClosed` \| `unknown` (`mixed` esiste solo nell'aggregato)                                                                   |
| `syncedAt`                     | Momento in cui il connettore ha letto questo stato presso la biglietteria                                                                                                                    |
| `sourceRef`                    | Identificativo della sessione lato biglietteria                                                                                                                                              |
| `onSaleFrom` / `onSaleThrough` | Finestra di vendita assoluta, con scostamento orario                                                                                                                                         |
| `closedBySource`               | Restituito solo con `salesClosed`: `true` se la vendita è stata chiusa da qualcosa di diverso dalla fine della finestra (la biglietteria stessa, o l'annullamento dell'evento)               |
| `bookingUrl`                   | Pagina di prenotazione specifica di questa data e di questa biglietteria, quando il connettore ne ha fornita una (vedere [Sovrascrittura per data](#sovrascrittura-per-data--timingsoffers)) |

### Lo stato viene restituito risolto[​](#lo-stato-viene-restituito-risolto "Link diretto a Lo stato viene restituito risolto")

Il connettore scrive lo stato **grezzo** della biglietteria. La lettura restituisce uno stato **risolto**, al momento della richiesta:

```
evento annullato                          → salesClosed (closedBySource: true, senza finestra di vendita)
evento al completo                        → soldOut
stato della biglietteria unknown          → unknown
prima di onSaleFrom                       → notYetOnSale
dopo onSaleThrough                        → salesClosed
soldOut o limited                         → invariato
notYetOnSale, onSaleFrom passato          → available
salesClosed dalla finestra, riaperta      → available  (closedBySource: false, onSaleThrough futuro)
altrimenti                                → lo stato della biglietteria
```

Le finestre relative del catalogo (`onSaleFromBeforeBegin`…) si applicano allo stesso modo. Lo stato ricevuto va preso così com'è: non riapplicare autonomamente `onSaleFrom` / `onSaleThrough`. Per sapere se uno stato deriva dall'evento stesso (al completo, annullato), leggere il campo `status` dell'evento.

### Seguire i cambiamenti: `availabilityUpdatedAt`[​](#seguire-i-cambiamenti-availabilityupdatedat "Link diretto a seguire-i-cambiamenti-availabilityupdatedat")

Una scrittura di inventario **non** modifica `updatedAt`: un «restano 3 posti» non è una modifica del contenuto. Fa avanzare `availabilityUpdatedAt`, che ha il proprio filtro e il proprio ordinamento:

```
GET /v2/agendas/{agendaUID}/events?detailed=1&availabilityUpdatedAt[gte]=2026-11-25T12:55:00.000Z&sort=availabilityUpdatedAt.asc
```

* Avanza anche quando l'evento diventa **al completo** o **annullato**, o smette di esserlo.
* È assente dagli eventi che non hanno mai avuto un inventario: il filtro `[gte]` li esclude naturalmente.
* Non cambia quando un evento viene eliminato o ne viene revocata la pubblicazione: seguire anche `updatedAt` per rilevare le uscite.
* L'indicizzazione segue la scrittura a breve distanza, e non sempre nell'ordine: ripartire da qualche minuto prima dell'ultimo valore visto ed eliminare i duplicati.

## Sovrascrittura per data — `timings[].offers`[​](#sovrascrittura-per-data--timingsoffers "Link diretto a sovrascrittura-per-data--timingsoffers")

Un connettore può assegnare a una data una pagina di prenotazione o una griglia di tariffe diverse da quelle dell'evento (chiavi `provider`, `tiers`, `bookingUrl`).

Questa sovrascrittura **non viene restituita** tale e quale. Il suo effetto si legge altrove:

* la sua pagina di prenotazione in `timings[].availability[].bookingUrl`, sulla riga della stessa biglietteria (se la data non ha una riga per questa biglietteria, la pagina non viene restituita da nessuna parte);
* le sue tariffe in `offersAggregate.price` e `offersAggregate.pricing`.

## Coesistenza con `registration`[​](#coesistenza-con-registration "Link diretto a coesistenza-con-registration")

`registration` (link, telefono, e-mail) e `conditions` mantengono il loro formato. Per un evento che ha un catalogo, ogni `offers[].source.url` viene **aggiunto in lettura** a `registration`, sotto forma di link:

```
"registration": [
  { "type": "email", "value": "contact@orga.fr" },  // inserito dall'organizzatore
  { "type": "link", "value": "https://billetterie-ligeria.sainte-luce-loire.com/event/842800-inconstance" }  // aggiunto da offers
]
```

* Aggiunto solo in lettura, mai memorizzato.
* Deduplicato sull'URL normalizzato: un link già inserito dall'organizzatore non compare due volte.
* Le voci dell'organizzatore vengono per prime, nel loro ordine, poi i link di biglietteria.
* Le pagine di prenotazione specifiche di una data non vi vengono aggiunte.
* Un evento **annullato** non riceve alcun link di biglietteria; ciò che l'organizzatore ha inserito resta.

Se la propria integrazione legge `registration` per il pulsante «Prenota», non cambia nulla.

## Scrittura[​](#scrittura "Link diretto a Scrittura")

### Il catalogo, con l'evento[​](#il-catalogo-con-levento "Link diretto a Il catalogo, con l'evento")

`offers` si scrive nel corpo delle consuete rotte di scrittura:

```
POST  /v2/agendas/{agendaUID}/events
POST  /v2/agendas/{agendaUID}/events/{eventUID}
PATCH /v2/agendas/{agendaUID}/events/{eventUID}
PUT   /v2/agendas/{agendaUID}/events/ext/{key}/{value}
PATCH /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

* La biglietteria deve essere attivata sull'agenda, altrimenti `422 offers.disabled` (solo `offers: []` è accettato ovunque).

* Una scrittura di `offers` **sostituisce** il catalogo. Non inviare il campo lo conserva; `offers: null` equivale a non inviarlo.

* Validazione:

  <!-- -->

  * `currency` ISO 4217; importi interi ≥ 0;
  * 50 tariffe per fonte, 10 fonti per evento al massimo; due fonti non possono avere la stessa biglietteria e la stessa `source.ref`;
  * `label` multilingue anche quando è compilata una sola lingua;
  * date con scostamento orario esplicito;
  * `syncedAt` obbligatorio; su una riga di inventario, non può essere nel futuro;
  * una fonte `free` o `donation` non può contenere una tariffa a pagamento (`offers.pricing.contradicts`).

### L'inventario, tramite la propria rotta[​](#linventario-tramite-la-propria-rotta "Link diretto a L'inventario, tramite la propria rotta")

```
PATCH /v2/agendas/{agendaUID}/events/{eventUID}/availability
Content-Type: application/json
```

```
{
  "6G3S74": {
    "mapado": {
      "status": "available",
      "syncedAt": "2026-11-25T13:00:00.112Z",
      "sourceRef": "3200414",
      "onSaleThrough": "2027-02-18T21:00:00+01:00"
    }
  },
  "6G3S75": { "mapado": null }
}
```

* Il corpo è indicizzato per **`id` di data**, poi per biglietteria. Cambiano solo le coppie indicate; `null` rimuove la riga di questa biglietteria per questa data.
* Inviare lo stato **grezzo** della biglietteria con la sua finestra di vendita: è la lettura a occuparsi di applicarla.
* Questa rotta fa avanzare `availabilityUpdatedAt` e non modifica `updatedAt`, salvo quando deve assegnare un `id` a una data che non ne aveva ancora uno.
* Autenticazione: token di accesso con il diritto di scrittura, **in un header** (`access-token` o `Authorization: Bearer …`), non nel corpo. Occorrono il diritto di modificare l'evento e la biglietteria attivata sull'agenda (altrimenti `422 offers.disabled`).
* **Leggere il corpo della risposta, non solo il codice HTTP.** La risposta è `200` con `{ success, applied, written, errors }`, anche quando non è stato scritto nulla. Una data sconosciuta viene segnalata in `errors` senza bloccare le altre; `success` vale `false` non appena c'è un errore. `applied` elenca le coppie scritte (`"6G3S74.mapado"`).

### E l'inventario inviato con l'evento?[​](#e-linventario-inviato-con-levento "Link diretto a E l'inventario inviato con l'evento?")

Una scrittura ordinaria **trasporta** l'inventario, non lo scrive: per una data che l'evento ha già (ritrovata tramite il suo `id`, il suo `sourceRef` o il suo orario di inizio, vedere [`timings[].id`](#timingsid--lidentificativo-di-data)), le righe `availability` del corpo vengono ignorate e le righe memorizzate vengono conservate. Un client che rilegge un evento e lo reinvia non può quindi sovrascrivere l'inventario che un connettore ha appena scritto.

* **La soluzione più semplice: non reinviare `availability`.** Una data la cui voce non menziona il campo mantiene le sue righe. Non bisogna invece rimuovere la data stessa: `timings` viene sostituito per intero, e una data assente viene eliminata insieme al suo inventario.
* **Una data che l'evento non ha ancora** è l'eccezione: le righe inviate con essa vengono registrate. È quindi possibile creare un evento con il suo inventario in una sola chiamata.
* **`availabilityAuthority`**: un connettore che vuole scrivere l'inventario nel corpo dell'evento dichiara le biglietterie per le quali fa autorità, ad esempio `"availabilityAuthority": ["mapado"]`. Per queste, su ogni data la cui voce contiene un array `availability`, fa fede il corpo: una riga presente viene scritta, una riga assente viene rimossa. Una data che non menziona il campo mantiene le sue righe, e quelle delle altre biglietterie restano intatte. Questo campo non viene memorizzato.

## JSON-LD[​](#json-ld "Link diretto a JSON-LD")

La pagina pubblica di un evento OpenAgenda emette un `schema.org/Event` **per ogni data futura** (20 al massimo). Quando l'evento ha un catalogo, ogni `Event` contiene una `Offer`, salvo se l'evento è annullato o rinviato:

```
{
  "@type": "Event",
  "name": "INCONSTANCE",
  "startDate": "2027-02-18T20:00:00+01:00",
  "endDate": "2027-02-18T21:15:00+01:00",
  "offers": {
    "@type": "Offer",
    "url": "https://billetterie-ligeria.sainte-luce-loire.com/event/842800-inconstance",
    "price": 17,
    "priceCurrency": "EUR",
    "availability": "https://schema.org/InStock"
  }
}
```

* `price` è il prezzo minimo (`offersAggregate.price.minCents`). Viene omesso quando la fascia è sconosciuta, e quando vale 0 su un evento che non è gratuito.
* `availability`: `InStock` se una biglietteria vende la data (disponibile o pochi posti), `SoldOut` se tutte sono al completo o se l'evento è al completo. Altrimenti, la proprietà viene omessa.
* `url`: la pagina di prenotazione della biglietteria che vende la data (quella della data se ne ha una, altrimenti quella dell'evento presso questa biglietteria). Se la data non ha righe, la pagina della biglietteria quando ce n'è una sola, altrimenti il link inserito dall'organizzatore.

## Appendici[​](#appendici "Link diretto a Appendici")

### A. Evento gratuito[​](#a-evento-gratuito "Link diretto a A. Evento gratuito")

```
"offers": [
  {
    "provider": "mapado",
    "currency": "EUR",
    "pricing": "free",
    "tiers": [
      { "sourceRef": "tier-42", "label": { "fr": "Entrée libre" }, "offerType": "standard", "priceCents": 0 }
    ],
    "source": { "ref": "form-soiree-printemps", "url": "https://mapado.com/..." },
    "syncedAt": "2026-11-20T09:00:00+01:00"
  }
]
```

### B. Offerta libera[​](#b-offerta-libera "Link diretto a B. Offerta libera")

```
"offers": [
  {
    "provider": "helloasso",
    "currency": "EUR",
    "pricing": "donation",
    "tiers": [
      { "sourceRef": "tier-don", "label": { "fr": "Participation libre" }, "offerType": "donation", "minAmountCents": 500 }
    ],
    "source": { "ref": "form-collecte", "url": "https://www.helloasso.com/..." },
    "syncedAt": "2026-11-20T09:00:00+01:00"
  }
]
```

`offersAggregate.price` vale allora `{ "minCents": 500, "maxCents": null, "currency": "EUR" }`: un importo minimo, senza tetto massimo.
