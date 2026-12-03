# Export JSON

⚠️ **Nota importante:** Non utilizzare questo export per nuove implementazioni. Utilizzare [le funzioni di lettura descritte qui](https://developers.openagenda.com/it/it/evenements/lecture.md) - L'export JSON documentato qui sarà ritirato definitivamente alla fine del 2025

[È disponibile una guida](https://developers.openagenda.com/it/it/evenements/export-json-migration.md) che descrive i principali elementi da considerare per una migrazione.

Utilizzare questo export per sfruttare gli eventi pubblicati di un'agenda dalla propria applicazione o dal proprio sito web.

```
https://openagenda.com/agendas/{uid}/events.json
```

L'**uid** dell'agenda è visibile in fondo alla barra laterale della pagina dell'agenda.

Una chiamata restituisce le informazioni seguenti:

* **total**: il numero totale di eventi dell'agenda che corrispondono alla richiesta
* **limit:** il numero massimo di eventi presenti nella risposta
* **offset**: la posizione degli eventi forniti nella chiave **events** rispetto all'elenco completo degli eventi che corrispondono alla richiesta
* **events**: l'elenco degli eventi della porzione corrente

Aggiungere la chiave del proprio account OpenAgenda per ottenere prestazioni migliori nelle richieste. Nei periodi di carico elevato, le richieste effettuate senza chiave saranno le prime a risentirne.

```
https://openagenda.com/agendas/{uid}/events.json?key={cléDeVotreCompteOA}
```

## Navigazione[​](#navigazione "Link diretto a Navigazione")

Per navigare nell'elenco, utilizzare il parametro "page" oppure "limit" e "offset". Se si utilizza page, gli eventi vengono paginati a gruppi di 20.

Esempio:

```
https://openagenda.com/agendas/{uid}/events.json?page=2
```

oppure:

```
https://openagenda.com/agendas/{uid}/events.json?limit=100&offset=200
```

Il valore massimo possibile per limit è 300.

## Filtri[​](#filtri "Link diretto a Filtri")

I filtri sono indicati in una chiave **oaq** della richiesta e funzionano in modo identico a quelli utilizzati nelle pagine agenda di [OpenAgenda](https://openagenda.com)

```
https://openagenda.com/agendas/{uid}/events.json?oaq\[passed\]=1&oaq\[tags\]\[\]=cinema
```

**passed**: Includere gli eventi passati.

* oaq\[passed]=0 : (valore predefinito) gli eventi passati sono esclusi dai risultati
* oaq\[passed]=1 : gli eventi passati sono inclusi

**featured**: Limitare i risultati agli eventi in evidenza

* oaq\[featured]=1 : restituire solo gli eventi in evidenza
* oaq\[featured]=0 : escludere gli eventi in evidenza

Per filtrare per paese, aggiungere il codice del paese come parametro. Esempio:

```
https://openagenda.com/agendas/{uid}/events.json?oaq\[countryCode\]=de
```

**lang**: Restituire solo gli eventi inseriti in una determinata lingua

```
https://openagenda.com/agendas/{uid}/events.json?oaq\[lang\]=de
```

**tags**: Limitare i risultati agli eventi associati ai valori a scelta singola o multipla indicati in questa chiave. Nei risultati compariranno solo gli eventi associati a tutti i tag.

```
https://openagenda.com/agendas/{uid}/events.json?oaq\[tags\]\[\]=patrimoine&oaq\[tags\]\[\]=exposition-visite
```

**tagsOperator**: Cambiare l'operatore applicato alla selezione di tag indicata.

* oaq\[tagsOperator]=and : valore predefinito. Ogni evento deve essere associato a tutti i tag indicati nella richiesta
* oaq\[tagsOperator]=or : Ogni evento deve essere associato ad almeno uno dei tag indicati per comparire nei risultati

**lat, lng, radius**: Effettuare una ricerca centrata su un punto geografico, delimitata da un raggio in km

```
https://openagenda.com/agendas/{uid}/events.json?oaq\[lat\]=43.94&oaq\[lng\]=2.133&oaq\[radius\]=3
```

**neLat, neLng, swLat, swLng** : Delimitare una ricerca a un riquadro geografico

**updatedAtAfter** : limitare una ricerca agli eventi aggiornati più di recente

* Esempio: [https://openagenda.com/fetedelascience2019\\\_bretagne?oaq\\\[updatedAtAfter\\\]=2019-10-04T14:25](https://openagenda.com/fetedelascience2019%5C_bretagne?oaq%5C%5BupdatedAtAfter%5C%5D=2019-10-04T14:25)

**filtro per date** : oaq\[from]=2016-07-13\&oaq\[to]=2016-07-17

**filtro per etichetta** : oaq\[tags]\[]=slug

**filtro per luogo** : oaq\[location]=73516559

**filtro per uno o più eventi**: oaq\[uids]\[]=uidev1\&oaq\[uids]\[]=uidev2

**filtro per luoghi con un riferimento esterno** : oaq\[locationExtId]=someextref123

**filtro per zona geografica** : oaq\[neLat]=49.368\&oaq\[neLng]=2.153\&oaq\[swLat]=44.887\&oaq\[swLng]=-4.87

**filtro per prossimità geografica** : ?geolocate= Attenzione, funziona solo sugli URL in HTTPS.

**filtro per organizzazione** : oaq\[org]=code-organisation

**filtro su ricerca libera** : oaq\[what]=alaouanagaine

**filtro accessibilità**: oaq\[accessibility]\[]=mi\&oaq\[accessibility]\[]=pi

**filtro ricerca mirata: città** : oaq\[what]=paris\&oaq\[scope]=city

**filtro ricerca mirata: quartiere** : oaq\[what]=Centre-Ville\&oaq\[scope]=district ([esempio ad Arles, quartiere Centre-ville](https://openagenda.com/arles-agenda?oaq%5Bwhat%5D=Centre%20Ville\&oaq%5Bscope%5D=district))

**filtro ricerca mirata: dipartimento** : oaq\[what]=Charente\&oaq\[scope]=department

**filtro ricerca mirata: regione** : oaq\[what]=Bretagne\&oaq\[scope]=region

**ambiti possibili per la ricerca** : title, description, keywords, placename, city, region, department, postcode, district, country, category, tags

**Nota** : è possibile combinare i filtri per una selezione più precisa (utilizzando "&"), es.: [https://openagenda.com/agendas/84693279/events.json?oaq\[uids\]\[\]=95031995\&oaq\[uids\]\[\]=81710536](https://openagenda.com/agendas/84693279/events.json?oaq%5Buids%5D%5B%5D=95031995\&oaq%5Buids%5D%5B%5D=81710536)

## Ordinamenti[​](#ordinamenti "Link diretto a Ordinamenti")

L'ordinamento predefinito colloca per primi gli eventi in evidenza, seguiti dagli eventi ordinati per occorrenza più vicina. Le alternative di ordinamento sono le seguenti:

Prima gli eventi aggiornati più di recente:

```
https://openagenda.com/agendas/85158148/events.json?oaq\[order\]=update
```

Prima le prossime occorrenze in arrivo:

```
https://openagenda.com/agendas/85158148/events.json?oaq\[order\]=upcoming
```

Prima le ultime occorrenze:

```
https://openagenda.com/agendas/85158148/events.json?oaq\[order\]=latest
```

Prima gli eventi più vicini (i parametri oaq\[lat] e oaq\[lng] devono essere indicati):

```
https://openagenda.com/agendas/85158148/events.json?oaq\[order\]=proximity
```

## Struttura di un evento dell'export[​](#struttura-di-un-evento-dellexport "Link diretto a Struttura di un evento dell'export")

Ecco l'elenco dei campi disponibili per ogni evento presente nell'export:

* **uid**: identificativo univoco dell'evento

* **slug**: variante del titolo utilizzabile per un url (es.: lo slug di "L'événement" è 'l-evenement'

* **canonicalUrl**: url canonico dell'evento

* **title**: Campo multilingue. Titolo dell'evento

* **description**: Campo multilingue. Descrizione breve dell'evento.

* **longDescription**:Facoltativo<!-- -->. Campo multilingue Markdown. Descrizione lunga dell'evento.

* **keywords**:Facoltativo<!-- -->. Campo multilingue di elenchi. Parole chiave dell'evento

* **html**: Facoltativo. Variante HTML del campo **longDescription**

* **image**: Facoltativo. immagine formattata dell'evento. Ridimensionata per rientrare in una larghezza di 600px. In formato jpg

* **thumbnail**: Facoltativo. Miniatura dell'evento ( 200x200 pixel ) in formato jpg

* **originalImage**:Facoltativo<!-- -->. Immagine nelle dimensioni originali in formato jpg.

* **age**:Facoltativo<!-- -->. Età del pubblico di riferimento ( valore predefinito: null ). Se definito, oggetto `{ min, max }`

* **accessibility\[]**: Elenco. Disponibilità di strutture per persone con disabilità motoria ( mi ), psichica ( pi ), uditiva ( hi ), visiva ( vi ), mentale ( mei )

* **updatedAt**: data dell'ultimo aggiornamento dell'evento

* **range**: Campo multilingue. Riepilogo degli orari.

* **imageCredits**: Facoltativo. Crediti dell'immagine associata

* **conditions**: Facoltativo. Campo multilingue. Condizioni di accesso all'evento ( tariffe, gratuità, iscrizione obbligatoria.. )

* **registration\[]**: elenco delle modalità di iscrizione

* **value**: valore

* **type**: tipo del valore: "phone": telefono, "email": email, "link": collegamento ipertestuale

* **prefix**: utile per comporre un link html. "mailto:" o "tel:"

* **firstDate:** "2020-03-10"

* **firstTimeStart:** "20:30"

* **firstTimeEnd:** "22:00"

* **lastDate:** "2020-03-10"

* **lastTimeStart:** "20:30"

* **lastTimeEnd:** "22:00"

* **origin**: agenda in cui l'evento è stato inserito

* **uid**: identificativo univoco dell'agenda di origine

* **title**: titolo dell'agenda di origine

* **url**: url associato all'agenda di origine

* **slug**: codice url dell'agenda di origine

* **oaUrl**: url OpenAgenda dell'agenda di origine

* **timings\[]**

* **start**: ora di inizio ( formato 2018-09-29T12:00:00.000Z )

* **end**: ora di fine ( stesso formato )

* **location**: luogo in cui si svolge l'evento

* **uid**: identificativo univoco del luogo

* **name**: nome del luogo

* **slug**: nome del luogo codificato per url

* **address**: indirizzo completo del luogo

* **image**: Facoltativo. immagine del luogo

* **imageCredits**: Facoltativo. crediti dell'immagine del luogo

* **postalCode**: Facoltativo. codice postale

* **city**:Facoltativo<!-- -->. città / comune

* **district**:Facoltativo<!-- -->. quartiere

* **department**:Facoltativo<!-- -->. dipartimento

* **region**:Facoltativo<!-- -->. regione

* **countryCode**: codice del paese

* **latitude**: coordinata geografica

* **longitude**: coordinata geografica

* **description**:Facoltativo<!-- -->. Campo multilingue. Descrizione del luogo.

* **access**:Facoltativo<!-- -->. Campo multilingue. Accesso al luogo

* **website**:Facoltativo<!-- -->. sito web del luogo

* **links\[]**: altri link ( facebook, twitter, ecc. )

* **insee**:Facoltativo<!-- -->. codice insee del comune

* **phone**:Facoltativo<!-- -->. numero di telefono del luogo

* **timezone**: fuso orario ( es.: Europe/Paris )

* **updatedAt**: ora e data dell'ultimo aggiornamento

* **country**: Campo multilingue. Etichette del paese e codice.

* **extId**: un identificativo dell'evento esterno a OpenAgenda

* **tagGroups\[]**: Campi personalizzati: gruppi di tag

* **name**: Nome del gruppo

* **access**: accesso in lettura ( public, private )

* **slug**: nome codificato per url

* **tags\[]**: elenco dei tag

* **label**: etichetta di un tag

* **slug**: codice url di un tag

* **id**: identificativo di un tag

## Opzioni[​](#opzioni "Link diretto a Opzioni")

* **include\_embedded**: aggiungere questo parametro all'url per includere i contenuti arricchiti nei campi html degli eventi. Esempio: [https://openagenda.com/agendas/85158148/events.json?oaq\\\[featured\\\]=1\&include\\\_embedded=1](https://openagenda.com/agendas/85158148/events.json?oaq%5C%5Bfeatured%5C%5D=1\&include%5C_embedded=1)
