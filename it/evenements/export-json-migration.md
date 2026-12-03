# Migrazione dall'export JSON all'API

L'export JSON, attivo dal 2015 e deprecato dal 2022, giunge a fine vita alla fine del 2025. Occorre prevedere un aggiornamento degli script e delle applicazioni che lo utilizzano per passare all'API v2, attiva dal 2018. Questa guida ha l'obiettivo di fornire gli elementi utili per garantire una migrazione nelle migliori condizioni.

## Alcuni dettagli:[​](#alcuni-dettagli "Link diretto a Alcuni dettagli:")

* **L'export JSON** : Chiamiamo qui "export JSON" il link che veniva fornito nel menu di esportazione delle pagine agenda su <https://openagenda.com> per leggere il contenuto di un'agenda in formato JSON. Ha la forma seguente: `https://openagenda.com/agendas/{agendaUid}/events.json` ed è documentato qui: <https://developers.openagenda.com/export-json-dun-agenda/>
* **Lettura API v2** : Il punto di lettura degli eventi di un'agenda tramite l'API v2, documentato in questa pagina <https://developers.openagenda.com/10-lecture/>, ha la forma `https://api.openagenda.com/v2/agendas/{agendaUid}/events`

Ogni migrazione deve tenere conto dei tre aspetti descritti nelle sezioni seguenti:

1. **I filtri** : la sintassi cambia, in particolare per i filtri temporali e per i tag/categorie, che sono sostituiti da campi aggiuntivi,
2. **La navigazione** : le chiavi da utilizzare cambiano,
3. **I contenuti** : tag e categorie scompaiono e sono sostituiti da campi aggiuntivi; altri adeguamenti sono descritti di seguito.

## I filtri[​](#i-filtri "Link diretto a I filtri")

L'export JSON raggruppa tutti i filtri in una chiave di richiesta *oaq*. I filtri dell'API di lettura v2 si collocano direttamente al primo livello.

**Importante** : per impostazione predefinita, l'export JSON presenta solo gli eventi futuri, ordinati dal più vicino al più lontano nel tempo. Sull'API v2 vengono presentati tutti gli eventi pubblicati: prima quelli futuri, dal più vicino al momento presente al più lontano, seguiti da quelli passati, dal più vicino al presente al più lontano. Per limitare la selezione sull'API v2 agli eventi in corso e futuri, occorre utilizzare il filtro seguente:

`?relative[]=ongoing&relative[]=upcoming`

Ad esempio, una richiesta che delimita gli eventi che si svolgono in una giornata precisa si esprime nel modo seguente sull'export JSON:

`https://openagenda.com/agendas/{agendaUid}/events.json?oaq[from]=2021-02-07`

... e nel modo seguente sull'API v2:

`https://api.openagenda.com/v2/agendas/{agendaUid}/events?timings[gte]=2022-02-01T23:00:00.000Z&timings[lte]=2022-02-02T22:59:59.999Z`

Esistono piccole variazioni per ciascun filtro, documentate nelle pagine indicate all'inizio dell'articolo. Il cambiamento principale riguarda la sostituzione della nozione di *tag* su openagenda.com con la nozione di *campi aggiuntivi*: sull'export JSON, la chiave oaq\[*tags]* è utilizzata per filtrare su un valore proveniente da un campo a scelta del modulo evento dell'agenda corrispondente. Sull'API v2, la chiave da utilizzare è quella del campo stesso, indicata nella configurazione dell'agenda ([documentata qui](https://developers.openagenda.com/it/it/agendas/lecture.md)).

I valori da indicare non sono più i codici dei tag ma gli identificativi. Così, il filtro seguente sull'export JSON:

`https://openagenda.com/agendas/{agendaUid}/events.json?oaq[tags][]=atelier&key=VOTRECLE`

... diventa sull'API v2:

`https://api.openagenda.com/v2/agendas/{agendaUid}/events?categories-metropolitaines[]=3&key=VOTRECLE`

## La navigazione[​](#la-navigazione "Link diretto a La navigazione")

In entrambi i casi, i risultati sono paginati. Nel caso dell'export JSON, è possibile solo una navigazione che utilizza le chiavi ?offset e \&limit.

L'equivalente sull'API v2 si ottiene utilizzando le chiavi `?from` e `&size`.

**Importante**: per la lettura di programmazioni intere, l'API v2 propone una chiave *after* da utilizzare nell'ambito di un ciclo di lettura. Occorre evitare di iterare un gran numero di volte con la chiave *from*. Più il valore di *from* è elevato, meno la richiesta è performante. I valori troppo elevati di *from* possono essere bloccati.

## I contenuti[​](#i-contenuti "Link diretto a I contenuti")

Per impostazione predefinita, sull'API vengono presentati solo alcuni campi. Per ottenere il dettaglio degli orari e i campi aggiuntivi, occorre aggiungere un ?detailed=1 alla richiesta per accedervi nella loro interezza.

Vanno tenute in considerazione le evoluzioni dei campi seguenti.

### Campo immagine[​](#campo-immagine "Link diretto a Campo immagine")

Sull'export JSON, le immagini erano presentate al primo livello sotto le chiavi *image, thumbnail* e *originalImage*

Ora i dati dell'immagine sono presentati sotto un'unica chiave image, come documentato qui: <https://developers.openagenda.com/00-structure-evenement/#image>

### Elenco delle fasce orarie[​](#elenco-delle-fasce-orarie "Link diretto a Elenco delle fasce orarie")

Sull'export, sotto la chiave `timings` viene fornito un elenco di elementi con chiavi `{ start, end }`, i cui valori sono espressi nel fuso UTC.

Sull'API, la chiave *start* è sostituita da una chiave *begin.* Gli orari sono forniti nel fuso locale.

Ad esempio, un dato *start* di un primo elemento dell'elenco *timings* dell'export JSON con valore *2022-02-07T09:00:00.000Z* sarà presentato sotto la chiave *begin* nell'API con il valore *2022-02-07T10:00:00+0100*; il fuso è fornito sotto la chiave `timezone`.

### I tag e i campi custom[​](#i-tag-e-i-campi-custom "Link diretto a I tag e i campi custom")

I tag e i campi custom dell'export JSON sono presentati sotto 3 chiavi: *tags* e *tagGroups* per i tag, *custom* per i dati specifici delle agende.

Su OpenAgenda, i tag e i campi custom sono ora integrati in una nozione di *campi aggiuntivi.* I codici *tags, tagGroups* o *custom* dell'export JSON non sono ripresi nell'API v2. I valori di ciascun campo aggiuntivo sono presentati sotto chiavi proprie di ciascun campo. Queste chiavi, così come gli identificativi delle selezioni proposte dai campi aggiuntivi a scelta, sono elencati nella [configurazione dell'agenda](https://developers.openagenda.com/it/it/agendas/lecture.md).

### La descrizione lunga[​](#la-descrizione-lunga "Link diretto a La descrizione lunga")

L'export JSON declina la descrizione lunga in due chiavi: *longDescription* e *html.* Un'opzione (include\_embedded) consente di sostituire i link che puntano a contenuti multimediali con i loro equivalenti "embed".

L'API presenta ormai solo il campo *longDescription*, il cui formato può essere controllato tramite il parametro *longDescriptionFormat*, come descritto qui: <https://developers.openagenda.com/10-lecture/>

### I luoghi[​](#i-luoghi "Link diretto a I luoghi")

Tutti i dati relativi al luogo in cui si svolge l'evento si trovano ora sotto la chiave *location.*

**Nota**: è ora possibile definire eventi online su OpenAgenda. In tal caso, l'inserimento del luogo diventa facoltativo.

### Adattamenti per l'accessibilità[​](#adattamenti-per-laccessibilità "Link diretto a Adattamenti per l'accessibilità")

La struttura del dato sotto la chiave *accessibility* elenca ora tutti i tipi possibili sotto forma di oggetto. Esempio:

```
{
  ...
  "accessibility":{"ii":false,"hi":false,"vi":false,"pi":false,"mi":true}
  ...
}
```

### Altro[​](#altro "Link diretto a Altro")

* *origin* si chiama ora *originAgenda.* Questo dato descrive l'agenda in cui l'evento è stato inserito. Si aggiunge *sourceAgenda*, che fa riferimento all'agenda da cui proviene l'evento, in caso di aggiunta automatica da una delle fonti dell'agenda.
* *firstDate*, *firstTimeStart* e *firstTimeEnd* sono sostituiti da *firstTiming*, *lastDate*, *lastTimeStart* e *lastTimeEnd* sono sostituiti da *lastTiming*. *nextTiming* consente di ottenere l'orario successivo.
