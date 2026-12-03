# Lettura di eventi

## Elencare gli eventi di un'agenda[​](#elencare-gli-eventi-di-unagenda "Link diretto a Elencare gli eventi di un'agenda")

```
GET /v2/agendas/{agendaUID}/events
```

**In breve**

* `agendaUID` è l'identificativo univoco dell'agenda in cui sono referenziati gli eventi.
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in lettura o tramite token di accesso.
* La risposta contiene un segmento di eventi anziché l'elenco completo. Se il totale supera il numero di eventi restituiti in una chiamata, sarà necessario predisporre un ciclo di lettura.
* Ogni evento è diffuso con una licenza, indicata dalla sua chiave `rights`, le cui condizioni devono essere rispettate per qualsiasi riutilizzo. Vedere le [condizioni d'uso](https://developers.openagenda.com/it/it/licence.md).

### Filtri[​](#filtri "Link diretto a Filtri")

#### Filtri standard[​](#filtri-standard "Link diretto a Filtri standard")

I parametri seguenti agiscono sulla selezione degli eventi restituiti da una chiamata.

| Chiave          | Tipo                 | Descrizione                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| --------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| removed         | booleano(0\|1\|null) | Per impostazione predefinita, gli eventi rimossi o eliminati non sono più presentati nell'agenda. Questo parametro impostato a `1` ne farà emergere l'identificativo `uid` e il momento della rimozione `updatedAt`. Ciò consente ai processi di sincronizzazione di seguire le rimozioni tra due intervalli di eliminazione.                                                                                                                                                          |
| adminLevel4     | testo\[]             | Filtrare per città.<br />Esempio: `?adminLevel4[]=Lausanne&city[]=Genève`                                                                                                                                                                                                                                                                                                                                                                                                              |
| adminLevel2     | testo\[]             | ...per Dipartimento (in Francia).<br />Esempio: `?adminLevel2[]=Hauts-de-Seine`                                                                                                                                                                                                                                                                                                                                                                                                        |
| adminLevel1     | testo\[]             | ...per Regione (in Francia).<br />Esempio: `?adminLevel1=Normandie`                                                                                                                                                                                                                                                                                                                                                                                                                    |
| timings\[gte]   | data                 | ...per orario successivo a ...<br />Esempio: `?timings[gte]=2025-...:00:00.000Z`                                                                                                                                                                                                                                                                                                                                                                                                       |
| timings\[lte]   | data                 | Filtro per orario precedente a ...<br />Esempio: `?timings[lte]=2021-02-18T...00Z`                                                                                                                                                                                                                                                                                                                                                                                                     |
| updatedAt\[gte] | data                 | Aggiornato dopo il ...<br />Esempio: `?updatedAt[gte]=2021-02-1...:00.000Z`                                                                                                                                                                                                                                                                                                                                                                                                            |
| updatedAt\[lte] | data                 | Aggiornato prima del ...<br />Esempio: `?updatedAt[lte]=2021-02-...00.000Z`                                                                                                                                                                                                                                                                                                                                                                                                            |
| search          | testo\[]             | Ricerca sintattica<br />Esempio: `?search=Concert`                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| threshold       | testo\|numero        | Soglia minima di pertinenza sui risultati di `search`, per scartare le corrispondenze deboli. Senza effetto in assenza di `search`. Valori: `off` (predefinito, nessun filtraggio), `auto` (soglia dinamica consigliata), oppure un numero (punteggio minimo assoluto).<br />Esempio: `?search=concert&threshold=auto`                                                                                                                                                                 |
| uid             | testo\[]             | Filtro per identificativo<br />Esempio: `?uid[]=56158955&uid[]=55895615`                                                                                                                                                                                                                                                                                                                                                                                                               |
| slug            | testo\[]             | Filtro per codice URL<br />Esempio: `?slug=festival-dete`                                                                                                                                                                                                                                                                                                                                                                                                                              |
| featured        | testo\[]             | In evidenza<br />Esempio: `?featured=1` (in evidenza) vs `?featured=0` (non in evidenza)                                                                                                                                                                                                                                                                                                                                                                                               |
| relative        | testo\[]             | Passato / In corso / Futuro<br />Esempio: `?relative[]=passed` (eventi passati), `?relative[]=upcoming` (eventi futuri), `?relative[]=current`(eventi in corso: con fasce orarie passate E future)                                                                                                                                                                                                                                                                                     |
| state           | testo\[]             | Stato nell'agenda<br />Esempio: `?state=2` (pubblicato - valore predefinito), `?state=1` (pronto per la pubblicazione), `?state=0` (da controllare), `?state=-1` (rifiutato).<br />Questo filtro è applicato soltanto con una chiave segreta (o un token di accesso) di un moderatore o amministratore dell'agenda, oppure con una chiave di agenda. In caso contrario viene **ignorato**: sono restituiti soltanto gli eventi pubblicati, e un elenco vuoto non segnala alcun errore. |
| keyword         | testo\[]             | Parole chiave<br />Esempio: `?keyword[]=gratuit&keyword[]=exposition` funziona in `AND` logico                                                                                                                                                                                                                                                                                                                                                                                         |
| geo             | testo\[]             | Filtrare su un riquadro geografico<br />Esempio: `?geo[northEast][lat]=48.9527&geo[northEast][lng]=2.4484&geo[southWest][lat]=48.8560&geo[southWest][lng]=2.1801`                                                                                                                                                                                                                                                                                                                      |
| locationUid     | testo\[]             | Filtro per identificativo di luogo<br />Esempio: `?locationUid[]=123&locationUid[]=456`                                                                                                                                                                                                                                                                                                                                                                                                |
| accessibility   | testo\[]             | Filtrare per accessibilità specifica<br />Esempio: `?accessibility[]=hi&accessibility[]=vi`                                                                                                                                                                                                                                                                                                                                                                                            |
| status          | testo\[]             | Filtrare per stato<br />Esempio: `?status[]=1`                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| age\[gte]       | intero               | Filtrare per fascia d'età: restituisce soltanto gli eventi la cui età massima è superiore o uguale al valore indicato.<br />Esempio: `?age[gte]=6`                                                                                                                                                                                                                                                                                                                                     |
| age\[lte]       | intero               | Filtrare per fascia d'età: restituisce soltanto gli eventi la cui età minima è inferiore o uguale al valore indicato.<br />Esempio: `?age[lte]=12`. Combinato con `age[gte]`, consente di individuare gli eventi la cui fascia d'età si sovrappone a un dato intervallo (es: `?age[gte]=6&age[lte]=12`).                                                                                                                                                                               |

#### Filtri sui campi aggiuntivi[​](#filtri-sui-campi-aggiuntivi "Link diretto a Filtri sui campi aggiuntivi")

Anche i campi aggiuntivi di tipo a scelta (checkbox, radio, select) possono servire da base per i filtri. La chiave è in tal caso il codice del campo interessato, i valori sono gli identificativi da selezionare.

Un esempio per un campo aggiuntivo Catégories Métropolitaines il cui codice sia `categories-metropolitaines`:

```
GET /v2/agendas/{agendaUID}/events?categories-metropolitaines[]=2
```

Il funzionamento dei campi aggiuntivi è descritto in dettaglio [qui](https://developers.openagenda.com/it/it/agendas/schemas.md)

### Contenuto[​](#contenuto "Link diretto a Contenuto")

| Chiave                | Tipo           | Descrizione                                                                                                                                                                                                                                                                                                                                                             |
| --------------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| detailed              | booleano(0\|1) | Se uguale a 1, restituisce la totalità dei dati pubblici legati a ciascun evento.                                                                                                                                                                                                                                                                                       |
| monolingual           | testo          | Indicare un codice lingua (fr, en, it, de) per restituire una sola lingua per i campi multilingue o le etichette dei campi aggiuntivi. Se la lingua scelta non è definita, verrà utilizzata una lingua disponibile.                                                                                                                                                     |
| longDescriptionFormat | testo          | `markdown` per impostazione predefinita. `HTML`: il contenuto del campo longDescription è restituito in formato HTML. `HTMLWithEmbeds`: il contenuto del campo longDescription è restituito in formato HTML e ogni link che punta a contenuti multimediali di piattaforme note (Youtube, Soundcloud, Eventbrite, Pixlr...) sarà sostituito da un contenuto incorporato. |
| includeLabels         | booleano(0\|1) | Includere le etichette nei campi aggiuntivi a scelta.<br />Esempio: `{"categorie": 1}` diventa `{"categorie": {"id": 1, "label": {"fr": "Spectacle"}}}`.                                                                                                                                                                                                                |
| includeFields         | testo\[]       | Indica i dati da restituire per ciascun evento; utile per ottimizzare i tempi di risposta e la larghezza di banda. Variante breve: `if[]=` Es: `if[]=uid&if[]=location.city`                                                                                                                                                                                            |
| includeSort           | booleano(0\|1) | Includere i valori di ordinamento per ciascun evento. Consente di capire perché gli eventi compaiono in un dato ordine.<br />Esempio: `?includeSort=1`                                                                                                                                                                                                                  |

***Pro tip***: utilizzare `detailed` in fase di sviluppo e `includeFields` in produzione per ridurre il volume di dati in transito e migliorare i tempi di risposta.

### Navigazione[​](#navigazione "Link diretto a Navigazione")

| Chiave | Tipo     | Descrizione                                                                                                                                                                                                     |
| ------ | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| after  | testo\[] | Serve a recuperare i risultati successivi al primo insieme di eventi restituito, quando il totale risultante dai filtri attivi è superiore al totale del segmento restituito.                                   |
| from   | intero   | Alternativa a `after`. Consente di recuperare i risultati a partire dall'n-esimo evento. Preferire l'uso della chiave after per prestazioni migliori, in particolare per le letture più complete (> 500 eventi) |
| size   | intero   | Definisce il numero di eventi recuperati per chiamata. Valore predefinito: **20**. Valore massimo possibile: **300**                                                                                            |
| sort   | testo    | Scelta dell'ordinamento da applicare                                                                                                                                                                            |

#### Ordinamenti[​](#ordinamenti "Link diretto a Ordinamenti")

Sono possibili gli ordinamenti seguenti. Vanno inseriti in un parametro `sort`:

| Valore                     | Descrizione                                                                                                                                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| timingsWithFeatured.asc    | Ordinamento predefinito. Prima gli eventi in evidenza, poi ordinamento cronologico in base alla prossima fascia oraria futura.                                                                                                             |
| timings.asc                | Ordinamento cronologico in base alla prossima fascia oraria futura. Prima gli eventi con le fasce orarie future più vicine, fino a quelle più lontane, seguiti dagli eventi con le fasce orarie passate dalle più vicine alle più lontane. |
| lastTiming.asc             | Ordinamento cronologico in base all'ultima fascia oraria futura, seguito dagli eventi con le fasce orarie passate dalle più vicine alle più lontane.                                                                                       |
| lastTimingWithFeatured.asc | Come lastTiming.asc ma con gli eventi in evidenza per primi.                                                                                                                                                                               |
| updatedAt.desc             | Prima gli eventi aggiornati più di recente                                                                                                                                                                                                 |
| updatedAt.asc              | Per ultimi gli eventi aggiornati più di recente                                                                                                                                                                                            |

##### Comprendere l'ordine dei risultati con includeSort[​](#comprendere-lordine-dei-risultati-con-includesort "Link diretto a Comprendere l'ordine dei risultati con includeSort")

Il parametro `includeSort` consente di ottenere una spiegazione dettagliata dell'ordine in cui gli eventi sono restituiti. Quando è attivato, ogni evento della risposta include un campo `sort` contenente i valori utilizzati per l'ordinamento.

**Interpretazione dei valori**

| Chiave      | Descrizione                                                                                               |
| ----------- | --------------------------------------------------------------------------------------------------------- |
| featured    | `true` se l'evento è in evidenza, `false` altrimenti                                                      |
| relative    | Posizione temporale: `'upcoming'` (futuro), `'passed'` (passato)                                          |
| lastTiming  | Data dell'ultima fascia oraria, in formato ISO (es: `2025-09-07T20:00:00.000Z`)                           |
| firstTiming | Data della prima fascia oraria, in formato ISO                                                            |
| location.\* | Valori di localizzazione (es: `location.adminLevel1` per la regione, `location.adminLevel4` per la città) |
| search      | Punteggio di pertinenza della ricerca testuale (numero decimale)                                          |
| updatedAt   | Data dell'ultimo aggiornamento                                                                            |

**Esempio di utilizzo**

Per un ordinamento per localizzazione e poi per data:

```
GET /v2/agendas/{agendaUID}/events?sort[]=location.region.asc&sort[]=location.region.asc&sort[]=timings.asc&includeSort=1
```

Risposta:

```
{
  "total": 45,
  "sort": ["location.region.asc", "location.region.asc", "timings.asc"]
  "events": [
    {
      "uid": 78901,
      "title": "Festival de musique",
      "location": {
        "city": "Lyon",
        "region": "Auvergne-Rhône-Alpes"
      },
      "sort": [
        { "key": "location.adminLevel1", "value": "Auvergne-Rhône-Alpes" },
        { "key": "location.adminLevel4", "value": "Lyon" },
        { "key": "relative", "value": "upcoming" },
        { "key": "lastTiming", "value": "2025-08-15T22:00:00.000Z" }
      ],
      ...
    },
    {
      "uid": 78902,
      "title": "Exposition d'art",
      "location": {
        "city": "Villeurbanne",
        "region": "Auvergne-Rhône-Alpes"
      },
      "sort": [
        { "key": "location.adminLevel1", "value": "Auvergne-Rhône-Alpes" },
        { "key": "location.adminLevel4", "value": "Villeurbanne" },
        { "key": "relative", "value": "upcoming" },
        { "key": "lastTiming", "value": "2025-08-20T18:00:00.000Z" }
      ],
      ...
    }
  ]
}
```

In questo esempio si vede chiaramente che gli eventi sono dapprima raggruppati per regione (`Auvergne-Rhône-Alpes`), poi ordinati per città (`Lyon` prima di `Villeurbanne`) e infine per data.

### Risposta[​](#risposta "Link diretto a Risposta")

La risposta presenta i dati sotto le chiavi seguenti:

| Chiave | Tipo       | Descrizione                                                                                |
| ------ | ---------- | ------------------------------------------------------------------------------------------ |
| total  | intero     | Il numero totale di membri                                                                 |
| events | oggetto\[] | Segmento di eventi corrispondenti ai filtri                                                |
| sort   | testo      | Ordinamento effettivo                                                                      |
| after  | testi\[]   | Valori da inserire nella chiamata successiva per recuperare il segmento di eventi seguente |

Gli eventi sono presentati secondo la struttura descritta in dettaglio [qui](https://developers.openagenda.com/it/it/evenements/structure.md).

### Alcuni casi d'uso[​](#alcuni-casi-duso "Link diretto a Alcuni casi d'uso")

#### Recuperare tutti gli eventi futuri pubblicati su un'agenda[​](#recuperare-tutti-gli-eventi-futuri-pubblicati-su-unagenda "Link diretto a Recuperare tutti gli eventi futuri pubblicati su un'agenda")

Quando l'obiettivo è riprendere la totalità degli eventi corrispondenti a un dato filtro, sarà necessaria una serie di chiamate se il totale supera il numero massimo di eventi recuperabili in una chiamata (`300`).

In questo esempio si desidera recuperare tutti gli eventi in corso e futuri pubblicati sull'agenda: in questo caso serve il filtro `relative`. Una prima chiamata viene effettuata per recuperare il primo segmento dei risultati:

```
GET /v2/agendas/{agendaUID}/events?relative[]=current&relative[]=upcoming
```

Il risultato restituito ha la forma seguente e fornisce i primi 20 eventi degli 872 corrispondenti al filtro richiesto:

```
{
  "total": 872,
  "events": [...],
  "after": ["0", "000001758268800", "1758472200000", "5335740"]
}
```

I valori forniti sotto la chiave `after` consentono di recuperare i 20 eventi successivi:

```
GET /v2/agendas/{agendaUID}/events?relative[]=current&relative[]=upcoming&after[]=0&after[]=000001758268800&after[]=1758472200000&after[]=5335740
```

E così via fino ad arrivare agli ultimi eventi. L'ultima risposta fornirà un `after` a `null`, a indicare che non ci sono altri eventi da recuperare.

```
{
  "total": 872,
  "events": [...],
  "after": null
}
```

***

#### Sincronizzare una base di dati di eventi[​](#sincronizzare-una-base-di-dati-di-eventi "Link diretto a Sincronizzare una base di dati di eventi")

Uno script che sincronizza a intervalli regolari la programmazione di un'agenda con una base di dati di terze parti può funzionare recuperando l'intera programmazione alla prima esecuzione e poi **limitandosi** a trattare le **aggiunte, modifiche ed eliminazioni** tra un'esecuzione e la successiva. I parametri seguenti sono utili a tale scopo:

* **updatedAt\[gte]**: indicare l'ultima esecuzione dello script per limitare la selezione agli eventi aggiornati da allora
* **removed**: `null` per **includere** gli eventi che sono stati rimossi dalla programmazione
* **sort**: `updatedAt.asc`: facoltativamente, ordinare la selezione secondo l'ordine degli aggiornamenti per semplificare la lettura

... e in questo esempio ci interessano soltanto i testi in francese.

Prima del passaggio in produzione

Una volta messa a punto la sincronizzazione, indicare con `includeFields` (forma breve `if`) soltanto i campi necessari. Le risposte sono più leggere e più rapide, e il volume letto conteggiato nei [limiti di lettura](https://developers.openagenda.com/it/it/limites-et-erreurs.md#limiti-di-lettura) diminuisce di conseguenza.

```
GET /v2/agendas/{agendaUID}/events?updatedAt[gte]=2025-07-11T13:49:58.000Z&removed=null&monolingual=fr
```

Il risultato sarà simile a questo:

```
{
  "total": 462,
  "events": [
    {
      "uid": 50976230,
      "removed": true,
      "updatedAt": "2025-07-11T13:49:59.024Z"
    },
    {
      "uid": 1325588,
      "removed": false,
      "updatedAt": "2025-07-11T13:52:05.000Z",
      "createdAt": "2025-07-11T13:52:05.000Z",
      "title": "Visite de l'Hôtel de ville de Belfort",
      ...
    },
    ...
  ],
  "after": ["1753800986069", "43733206"]
}
```

Gli identificativi degli eventi rimossi sono sufficienti per riportare l'operazione di rimozione sulla base di dati sincronizzata; gli altri eventi possono essere creati oppure aggiornati

### Export JSON[​](#export-json "Link diretto a Export JSON")

L'export JSON proposto in passato nella finestra modale di esportazione delle agende OpenAgenda è **a fine vita**. La documentazione di questo export [è consultabile qui](https://developers.openagenda.com/it/it/evenements/export-json.md), un aiuto per migrare le sincronizzazioni [è proposto qui](https://developers.openagenda.com/it/it/evenements/export-json-migration.md).

## Consultare un evento[​](#consultare-un-evento "Link diretto a Consultare un evento")

### Identificativo univoco[​](#identificativo-univoco "Link diretto a Identificativo univoco")

```
GET /v2/agendas/{agendaUID}/events/{eventUID}
```

**In breve**

* `agendaUID` è l'identificativo univoco dell'agenda in cui è referenziato l'evento, `eventUID` il suo identificativo univoco (uid).
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in lettura o tramite token di accesso.

### Identificativo esterno[​](#identificativo-esterno "Link diretto a Identificativo esterno")

```
GET /v2/agendas/{agendaUID}/events/ext/{key}/{value}
```

**In breve**

* `agendaUID` è l'identificativo univoco dell'agenda in cui è referenziato l'evento, `key` è il codice dell'identificativo esterno (extId) e `value` il suo valore.
* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in lettura o tramite token di accesso.

### Parametri[​](#parametri "Link diretto a Parametri")

| Chiave                | Tipo           | Descrizione                                                                                                                                                                                                                                                                                                                                                             |
| --------------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| longDescriptionFormat | testo          | `markdown` per impostazione predefinita. `HTML`: il contenuto del campo longDescription è restituito in formato HTML. `HTMLWithEmbeds`: il contenuto del campo longDescription è restituito in formato HTML e ogni link che punta a contenuti multimediali di piattaforme note (Youtube, Soundcloud, Eventbrite, Pixlr...) sarà sostituito da un contenuto incorporato. |
| includeLabels         | booleano(0\|1) | Includere le etichette nei campi aggiuntivi a scelta.<br />Esempio: `{"categorie": 1}` diventa `{"categorie": {"id": 1, "label": {"fr": "Spectacle"}}}`.                                                                                                                                                                                                                |

## Lettura trasversale[​](#lettura-trasversale "Link diretto a Lettura trasversale")

Consente di elencare gli eventi recenti e futuri pubblicati su agende pubbliche indicizzate su OpenAgenda. Si desidera utilizzare questa rotta? Scrivere a <support@openagenda.com> per richiederne l'accesso.

```
GET /v2/events
```

**In breve**

* È richiesta un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md) in lettura o tramite token di accesso.
* I parametri di questa rotta sono gli stessi [proposti per la lettura degli eventi di un'agenda](https://developers.openagenda.com/it/it/evenements/lecture.md#elencare-gli-eventi-di-unagenda). Soltanto i valori propri delle agende (stato, campi aggiuntivi, messa in evidenza) non hanno equivalenti nella ricerca trasversale. Anche i dati della risposta sono strutturati allo stesso modo.
* Gli eventi passati vengono regolarmente rimossi dall'indice trasversale. Il filtro `relative` è utile per escluderli dalle letture: `?relative[]=current&relative[]=upcoming`.
* Ogni evento è diffuso con una licenza, indicata dalla sua chiave `rights`, le cui condizioni devono essere rispettate per qualsiasi riutilizzo. Vedere le [condizioni d'uso](https://developers.openagenda.com/it/it/licence.md).
