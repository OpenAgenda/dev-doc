# Codice di incorporamento

Questo codice è disponibile nella finestra modale di esportazione di qualsiasi agenda pubblicata su OpenAgenda. Permette di integrare facilmente in un sito un'agenda funzionante, con filtri, vista elenco e vista di dettaglio.

![Finestra modale di esportazione di un\&#39;agenda](/it/assets/images/embed-modal-82077b57bc4d251fec4b8f7ca074f21a.png) *Finestra modale di esportazione di un'agenda*

La finestra modale permette di effettuare le regolazioni più comuni. Questa documentazione permette di andare oltre, completando il codice con parametri il cui funzionamento è descritto in dettaglio nella sezione seguente. Seguono 2 casi d'uso che illustrano come ottenere determinati risultati:

1. Come non ritagliare le immagini nella vista elenco.
2. Come creare 2 varianti del codice per consentire la navigazione da un'anteprima nella home page di un sito verso una pagina agenda che presenta l'intera programmazione.

## Parametri[​](#parametri "Link diretto a Parametri")

Elenco completo dei parametri di configurazione del codice.

### Indicare l'URL della pagina che ospita l'agenda[​](#indicare-lurl-della-pagina-che-ospita-lagenda "Link diretto a Indicare l'URL della pagina che ospita l'agenda")

**Attributo**: `data-base-url`

Questo attributo permette di indicare la pagina agenda verso la quale saranno indirizzati gli utenti quando fanno clic su un evento dell'elenco.

**Importante:** L'URL indicato deve puntare a un'implementazione di agenda esistente: il codice di incorporamento si limita a rinviare il visitatore che fa clic su una scheda evento verso questo link, completato dal codice URL dell'evento. Questo funzionamento è compatibile con un'implementazione realizzata con il [modulo Drupal](https://developers.openagenda.com/module-drupal/) o con la libreria [agenda-portal](https://www.npmjs.com/package/@openagenda/agenda-portal).

Aggiungendo l'attributo `data-base-url="https://mon-site.com/agenda"` al `<blockquote>` del codice di incorporamento, gli eventi verranno aperti in una nuova scheda del browser alla pagina `https://mon-site.com/agenda/slug-evenement`.

Esempio:

```
<blockquote
  data-base-url="https://mon-site.com/agenda"
  class="oa-agenda"
  align="center"
>
  <p lang="fr">Voir les événements de 
    <a
      href="https://openagenda.com/agendas/5109558?relative%5B0%5D=current&relative%5B1%5D=upcoming">
      <strong>Fête de la musique 2024</strong>
    </a>
  </p>
</blockquote>
<script async src="https://cdn.openagenda.com/js/widgets.js" charset="utf-8"></script>
```

Indicando **oa** come valore anziché un URL, il visitatore verrà rinviato al dettaglio dell'evento su [openagenda.com](https://openagenda.com)

### Indicare la modalità di apertura degli eventi su cui si fa clic[​](#indicare-la-modalità-di-apertura-degli-eventi-su-cui-si-fa-clic "Link diretto a Indicare la modalità di apertura degli eventi su cui si fa clic")

**Attributo**: `data-base-url-target`

Questo attributo specifica se un evento deve aprirsi in una nuova scheda del browser, nella pagina padre o nel documento di livello più alto se sono presenti più livelli di iframe; i valori possibili sono \_*blank*, *\_parent*, *\_top.*

```
<blockquote
  data-base-url="https://mon-site.com/agenda"
  data-base-target="_blank"
  class="oa-agenda"
  align="center"
>
  <p lang="fr">Voir les événements de <a
    href="https://openagenda.com/agendas/5109558?relative%5B0%5D=current&relative%5B1%5D=upcoming"
      >
          <strong>Fête de la musique 2024</strong>
      </a>
  </p>
</blockquote>
<script async src="https://cdn.openagenda.com/js/widgets.js" charset="utf-8"></script>
```

### Scelta dei filtri visualizzati[​](#scelta-dei-filtri-visualizzati "Link diretto a Scelta dei filtri visualizzati")

**Attributo**: `data-filters`

Questo attributo permette di definire l'elenco dei filtri da visualizzare nell'integrazione. I codici da fornire, separati da virgole, sono gli stessi utilizzati nell'URL quando dei filtri sono attivi nella home page dell'agenda o nella sua amministrazione.

Esempio:

```
<blockquote
  class="oa-agenda"
  align="center"
  data-filters="search,geo,timings,themes,publics"
>
  <p lang="fr">Voir les événements de 
    <a href="https://openagenda.com/agendas/64168411?relative%5B0%5D=current&relative%5B1%5D=upcoming">
      <b>Limoges</b>
    </a>
  </p>
</blockquote>
<script async src="https://cdn.openagenda.com/js/widgets.js" charset="utf-8"></script>
```

### Scelta del colore primario[​](#scelta-del-colore-primario "Link diretto a Scelta del colore primario")

**Attributo**: `data-primary-color`

Questo attributo permette di indicare un colore principale che verrà utilizzato nell'integrazione.

Esempio in cui il colore scelto è l'arancione vivo (#FF5733)

```
<blockquote
  class="oa-agenda"
  align="center"
  data-primary-color="#FF5733"
>
  <p lang="fr">Voir les événements de 
    <a href="https://openagenda.com/agendas/64168411?relative%5B0%5D=current&relative%5B1%5D=upcoming">
      <b>Limoges</b>
    </a>
  </p>
</blockquote>
<script async src="https://cdn.openagenda.com/js/widgets.js" charset="utf-8"></script>
```

### Regolazione delle dimensioni della mappa[​](#regolazione-delle-dimensioni-della-mappa "Link diretto a Regolazione delle dimensioni della mappa")

**Attributo**: `data-map-size`

Permette di specificare un'altezza o un rapporto per la mappa.

* **height**: Per un'altezza fissa (es: `data-map-size="height:400px"`)
* **ratio**: Per mantenere un rapporto (es: `data-map-size="ratio:16/9"`)
* **maxHeight**: Insieme al rapporto, limita a un'altezza massima (es: `data-map-size="ratio:16/9;maxHeight:400px"`

### Regolazione del numero di eventi caricati per pagina[​](#regolazione-del-numero-di-eventi-caricati-per-pagina "Link diretto a Regolazione del numero di eventi caricati per pagina")

**Attributo**: `data-page-size`

Per impostazione predefinita vengono caricati 12 eventi.

### Scelta dell'ordinamento degli eventi[​](#scelta-dellordinamento-degli-eventi "Link diretto a Scelta dell'ordinamento degli eventi")

**Attributo**: `data-sort`

Permette di specificare l'ordinamento degli eventi visualizzati. Valori accettati:

* `lastTimingWithFeatured.asc` (predefinito): prima gli eventi in evidenza, poi per data;
* `timingsWithFeatured.asc`, `timings.asc`, `lastTiming.asc`: per data;
* `updatedAt.desc`, `updatedAt.asc`: per data di aggiornamento;
* `location.<champ>.asc` o `location.<champ>.desc`: per luogo, dove `<champ>` vale `name`, `city`, `region`, `countryCode`, `department`, `district` oppure da `adminLevel1` a `adminLevel6`.

**Nota**: quando viene effettuata una ricerca testuale, l'ordinamento cambia e i risultati visualizzati sono presentati in ordine di pertinenza. Per mantenere l'ordinamento scelto durante una ricerca, aggiungere `|fixed` al valore:

```
<blockquote
  class="oa-agenda"
  align="center"
  data-filters="search"
  data-sort="timings.asc|fixed"
>
  <p lang="fr">Voir les événements de 
    <a href="https://openagenda.com/agendas/64168411">
      <strong>Limoges</strong>
    </a>
  </p>
</blockquote>
<script async src="https://cdn.openagenda.com/js/widgets.js" charset="utf-8"></script>
```

Un valore non riconosciuto viene ignorato e si applica l'ordinamento predefinito.

### Soglia di pertinenza della ricerca[​](#soglia-di-pertinenza-della-ricerca "Link diretto a Soglia di pertinenza della ricerca")

**Attributo**: `data-threshold`

Agisce solo durante una ricerca testuale. Una ricerca fa emergere anche gli eventi che menzionano il termine una sola volta, di sfuggita in una lunga descrizione. Questa soglia esclude tali risultati poco pertinenti.

* `off` (predefinito): nessun filtraggio, vengono visualizzati tutti i risultati;
* `auto`: la soglia viene calcolata per ogni ricerca, in corrispondenza del primo calo marcato di pertinenza;
* un numero (es: `data-threshold="5"`): punteggio di pertinenza minimo. I punteggi variano da una ricerca all'altra: questo valore è adatto solo a una ricerca precisa, testata in precedenza. Preferire `auto`.

La soglia si applica all'elenco, al totale e alla mappa. Si combina con `|fixed`: `data-sort="timings.asc|fixed" data-threshold="auto"` visualizza i risultati pertinenti di una ricerca, in ordine cronologico.

### Non indicare il luogo sulla scheda[​](#non-indicare-il-luogo-sulla-scheda "Link diretto a Non indicare il luogo sulla scheda")

**Attributo**: `data-hide-location`

Utile per le agende di luoghi in cui l'indirizzo è invariabile e l'indicazione del luogo ridondante.

### Nascondere il logo[​](#nascondere-il-logo "Link diretto a Nascondere il logo")

**Attributo**: `data-logo`

Permette di nascondere il logo OpenAgenda quando all'attributo viene fornito il valore "hide".

### Visualizzazione del totale[​](#visualizzazione-del-totale "Link diretto a Visualizzazione del totale")

**Attributo**: `data-display-total`

Permette di specificare se il totale degli eventi visualizzati deve comparire in testa all'elenco. Per impostazione predefinita viene visualizzato. Indicare "0" per non visualizzarlo.

```
<blockquote
  class="oa-agenda"
  align="center"
  data-display-total="0"
>
  <p lang="fr">Voir les événements de 
    <a href="https://openagenda.com/agendas/64168411">
      <strong>Limoges</strong>
    </a>
  </p>
</blockquote>
<script async src="https://cdn.openagenda.com/js/widgets.js" charset="utf-8"></script>
```

### Visualizzazione di un menu di esportazione[​](#visualizzazione-di-un-menu-di-esportazione "Link diretto a Visualizzazione di un menu di esportazione")

**Attributo**: `data-export-modal`

Visualizza in testa all'elenco un link "Esporta" che apre una finestra modale con esportazioni in diversi formati: PDF, foglio di calcolo, ics... Indicare "1": `data-export-modal="1"`

### Presentazione delle immagini[​](#presentazione-delle-immagini "Link diretto a Presentazione delle immagini")

**Attributo**: `data-image-list`

Permette di controllare l'aspetto delle immagini visualizzate nel widget. È possibile indicare più valori che agiscono su aspetti diversi delle immagini. In tal caso vanno separati da un punto e virgola `;`.

* **`contain` o `cover`**: Corrisponde alla proprietà CSS `object-fit`.
* **`ratio`**: Definisce il rapporto d'aspetto tramite `aspect-ratio` (esempio: `ratio:1` per un quadrato).
* **`maxHeight` o `height`**: Controlla l'altezza massima o fissa tramite `max-height` o `height` (esempio: `maxHeight:400px`).

Nell'esempio seguente, le immagini utilizzeranno la modalità `contain` per mantenere le proprie proporzioni e avranno un'altezza massima di 400 pixel.

```
<blockquote
  class="oa-agenda"
  align="center"
  data-image-list="contain;maxHeight:400px"
>
  <p lang="fr">Voir les événements de 
    <a href="https://openagenda.com/agendas/64168411?relative%5B0%5D=current&relative%5B1%5D=upcoming">
      <b>Limoges</b>
    </a>
  </p>
</blockquote>
<script async src="https://cdn.openagenda.com/js/widgets.js" charset="utf-8"></script>
```

Nell'esempio successivo, le immagini verranno visualizzate in modalità `cover` con un rapporto d'aspetto quadrato (1:1).

```
<blockquote
  class="oa-agenda"
  align="center"
  data-image-list="cover;ratio:1"
>
  <p lang="fr">Voir les événements de 
    <a href="https://openagenda.com/agendas/64168411?relative%5B0%5D=current&relative%5B1%5D=upcoming">
      <strong>Limoges</strong>
    </a>
  </p>
</blockquote>
<script async src="https://cdn.openagenda.com/js/widgets.js" charset="utf-8"></script>
```

### Larghezza minima delle schede[​](#larghezza-minima-delle-schede "Link diretto a Larghezza minima delle schede")

**Attributo**: `data-item-min-width`

In `px`. Permette di fissare la larghezza minima di una scheda evento nella vista elenco. Esempio: `data-item-min-width="200px"`.

## Casi d'uso[​](#casi-duso "Link diretto a Casi d'uso")

### Non ritagliare le immagini nella vista elenco[​](#non-ritagliare-le-immagini-nella-vista-elenco "Link diretto a Non ritagliare le immagini nella vista elenco")

Per impostazione predefinita, le immagini vengono ritagliate, allo scopo di uniformare l'altezza delle schede visualizzate nella vista elenco.

![](/it/assets/images/embed-list-preview-7852ed7d81c869df94ac432292c247a2.png)

Per visualizzare le immagini in un formato non ritagliato, è sufficiente aggiungere un parametro al codice indicando la modalità di visualizzazione e l'altezza massima dell'immagine: **data-image-list="contain;maxHeight:400px"**

### Visualizzare nella propria home page un'anteprima di una variante completa presente in una pagina agenda del proprio sito[​](#visualizzare-nella-propria-home-page-unanteprima-di-una-variante-completa-presente-in-una-pagina-agenda-del-proprio-sito "Link diretto a Visualizzare nella propria home page un'anteprima di una variante completa presente in una pagina agenda del proprio sito")

Il codice di incorporamento permette di visualizzare facilmente nella propria home page una selezione di eventi in anteprima che, al clic, rinviano a una pagina agenda con una programmazione più completa.

Per creare un'anteprima saranno utili 3 parametri, documentati in dettaglio nella sezione precedente:

* `data-display-total`: a "0" per non visualizzare il totale nell'anteprima
* `data-base-url`: per indicare la pagina in cui è presentata l'agenda
* `&size=3` nel link dell'agenda per presentare solo 3 eventi nell'anteprima

Ecco un codice che può essere inserito nella home page di un'agenda. Rinvierà gli utenti a una pagina /agenda in cui sarà stato inserito il codice dell'agenda incorporata completa:

```
<blockquote
  class="oa-agenda"
  align="center"
  data-base-url="/agenda"
  data-display-total="0"
>
  <p lang="fr">Voir les événements de 
    <a href="https://openagenda.com/agendas/64168411?size=3">
      <strong>Limoges</strong>
    </a>
  </p>
</blockquote>
<script async src="https://cdn.openagenda.com/js/widgets.js" charset="utf-8"></script>
```

## Configurare il gestore di widget OpenAgenda[​](#configurare-il-gestore-di-widget-openagenda "Link diretto a Configurare il gestore di widget OpenAgenda")

Il modo più semplice per creare un widget OpenAgenda per siti web (un'agenda, un evento) consiste nel copiare e incollare il codice HTML generato nella finestra modale di esportazione.

### Per prestazioni e affidabilità ottimali, includere lo script widgets.js nel proprio template[​](#per-prestazioni-e-affidabilità-ottimali-includere-lo-script-widgetsjs-nel-proprio-template "Link diretto a Per prestazioni e affidabilità ottimali, includere lo script widgets.js nel proprio template")

Includere il gestore di widget OpenAgenda una sola volta nel template di pagina per ottimizzare le prestazioni della pagina web.

Se il sito utilizza più widget, è possibile configurare una sola volta i widget OpenAgenda nelle pagine, il che renderà il sito più veloce.

```
<script>window.oa = (function(d, s, id) {
  var js, fjs = d.getElementsByTagName(s)[0],
    t = window.oa || {};
  if (d.getElementById(id)) return t;
  js = d.createElement(s);
  js.id = id;
  js.src = '/index.js';
  js.async = true;
  fjs.parentNode.insertBefore(js, fjs);

  t._e = [];
  t.ready = function(f) {
    t._e.push(f);
  };

  return t;
}(document, 'script', 'oa-wjs'));</script>
```

Questo frammento di codice ottimizza il caricamento nel modo seguente:

* Assegna all'elemento un identificativo (ID) HTML univoco, `oa-wjs`, per verificare facilmente se il file JavaScript è già presente nella pagina. Se questo ID esiste già, il caricamento viene interrotto immediatamente.
* Carica il JavaScript di OpenAgenda in modo asincrono per migliorare le prestazioni dei siti web.
* Inizializza una coda di funzioni asincrone per conservare le funzioni dipendenti finché lo script non è disponibile.
* Inserire questo frammento prima di qualsiasi altro JavaScript della pagina che potrebbe dipendere dalla coda di funzioni asincrone `oa.ready`.

### Ignorare i tag script delle integrazioni[​](#ignorare-i-tag-script-delle-integrazioni "Link diretto a Ignorare i tag script delle integrazioni")

Se si include il caricatore JavaScript di Twitter in ogni pagina, non è necessario includere l'elemento `<script>` generato da una finestra modale di esportazione. È possibile rimuovere l'elemento `<script>` aggiuntivo dal codice HTML generato.

## Inizializzazione del contenuto incorporato dopo il caricamento di una pagina[​](#inizializzazione-del-contenuto-incorporato-dopo-il-caricamento-di-una-pagina "Link diretto a Inizializzazione del contenuto incorporato dopo il caricamento di una pagina")

La maggior parte delle integrazioni di OpenAgenda sarà ben servita dal codice di incorporamento consigliato che si trova nella finestra modale di esportazione, ma può essere utile ottimizzare come e quando i widget JavaScript di OpenAgenda analizzano il DOM della pagina per individuare nuovi elementi HTML idonei a essere trasformati in widget.

Se il contenuto viene inserito dinamicamente in una pagina (ad esempio in caso di caricamento differito o utilizzando una tecnica `pushState` per navigare tra le pagine), è necessario analizzare i nuovi widget tramite la funzione `oa.widgets.load()`.

```
oa.widgets.load();
```

Chiamato senza argomenti, `widgets-js` cercherà i widget non inizializzati nell'intero albero DOM di `document.body`. Per prestazioni migliori, passare un oggetto `HTMLElement` per limitare la ricerca ai soli figli dell'elemento.

Esempio:

```
oa.widgets.load(document.getElementById("container"));
```

## Eventi di sistema[​](#eventi-di-sistema "Link diretto a Eventi di sistema")

### Attesa di risorse asincrone[​](#attesa-di-risorse-asincrone "Link diretto a Attesa di risorse asincrone")

Caricare il file `widgets.js` in modo asincrono richiede di attendere prima di associare gli eventi: le funzioni chiamate non esistono ancora. Occorre incapsulare le associazioni di eventi in una funzione di callback come la coda di funzioni asincrone `oa.ready`, che verrà invocata una volta che tutto sarà stato caricato.

```
oa.ready(function (oa) {
  // ...
});
```
