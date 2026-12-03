# Licenza e condizioni d'uso

I dati letti tramite l'API OpenAgenda sono pubblicati dalle agende con una licenza che ne disciplina il riutilizzo. Quando si visualizzano questi dati su un sito, un'applicazione o qualsiasi altra piattaforma, è obbligatorio rispettare le condizioni di tale licenza.

A questo scopo, i dati esportati riportano una chiave `rights` che precisa la licenza applicabile nonché il concedente e l'editore dei dati.

## In breve[​](#in-breve "Link diretto a In breve")

* Ogni evento letto tramite l'API riporta una chiave `rights` che ne descrive la licenza, il concedente e l'editore.
* La chiave `rights` è in sola lettura: non è modificabile tramite le rotte di creazione o di modifica.
* Prima di visualizzare o ridistribuire dei dati, consultare la licenza indicata in `rights.license` e rispettarne le condizioni.

## La chiave `rights`[​](#la-chiave-rights "Link diretto a la-chiave-rights")

### Esempio[​](#esempio "Link diretto a Esempio")

```
{
  ...
  "rights": {
    "license": {
      "name": "Licence Ouverte 2.0",
      "id": "etalab-2.0",
      "url": "https://www.data.gouv.fr/pages/legal/licences/etalab-2.0/"
    },
    "licensor": {
      "agendaUid": 6862496,
      "name": "RNCAP",
      "url": "https://rncap.org/"
    },
    "publisher": {
      "agendaUid": 6862496,
      "name": "RNCAP",
      "url": "https://rncap.org/"
    }
  },
  ...
}
```

### Dettaglio[​](#dettaglio "Link diretto a Dettaglio")

| Chiave                | Tipo    | Descrizione                                                                                         |
| --------------------- | ------- | --------------------------------------------------------------------------------------------------- |
| `license`             | oggetto | La licenza con cui i dati sono diffusi                                                              |
| `license.name`        | testo   | Nome leggibile della licenza, da riportare nelle menzioni                                           |
| `license.id`          | testo   | Identificativo stabile della licenza (es. `etalab-2.0`), da utilizzare nel proprio codice           |
| `license.url`         | link    | Link al testo della licenza                                                                         |
| `licensor`            | oggetto | Il concedente: l'entità che detiene i diritti sui dati e li mette a disposizione secondo la licenza |
| `licensor.agendaUid`  | intero  | Identificativo dell'agenda del concedente                                                           |
| `licensor.name`       | testo   | Nome del concedente, da citare come fonte dei dati                                                  |
| `licensor.url`        | link    | Sito web del concedente                                                                             |
| `publisher`           | oggetto | L'editore: l'entità che pubblica i dati su OpenAgenda                                               |
| `publisher.agendaUid` | intero  | Identificativo dell'agenda dell'editore                                                             |
| `publisher.name`      | testo   | Nome dell'editore                                                                                   |
| `publisher.url`       | link    | Sito web dell'editore                                                                               |

### Concedente ed editore[​](#concedente-ed-editore "Link diretto a Concedente ed editore")

Il concedente (`licensor`) e l'editore (`publisher`) sono spesso la stessa entità, come nell'esempio qui sopra. Possono tuttavia essere diversi, ad esempio quando un'agenda ridiffonde eventi prodotti da un'altra agenda. In tal caso, è il **concedente** che deve essere citato come fonte dei dati.

I dati di una stessa agenda possono provenire da più concedenti. Occorre quindi leggere la chiave `rights` evento per evento anziché presupporre una licenza unica per un'intera agenda.

## Licence Ouverte 2.0[​](#licence-ouverte-20 "Link diretto a Licence Ouverte 2.0")

La [Licence Ouverte / Open Licence 2.0](https://www.data.gouv.fr/pages/legal/licences/etalab-2.0/) (identificativo `etalab-2.0`) è la licenza di riferimento per i dati pubblici in Francia. È compatibile con le licenze [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr), [Open Government Licence](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) e [ODC-BY](https://opendatacommons.org/licenses/by/).

### Che cosa consente[​](#che-cosa-consente "Link diretto a Che cosa consente")

La licenza autorizza liberamente, anche a fini commerciali:

* la riproduzione e la copia dei dati;
* il loro adattamento, la loro modifica, estrazione e trasformazione, in particolare per creare dati derivati;
* la loro comunicazione e la loro diffusione;
* il loro sfruttamento, in particolare combinandoli con altri dati o integrandoli in un prodotto o in un servizio.

### Che cosa impone[​](#che-cosa-impone "Link diretto a Che cosa impone")

Il riutilizzo è subordinato alla **menzione della paternità** dei dati, che deve indicare:

* la **fonte** dei dati, come minimo il nome del concedente (`rights.licensor.name`), ad esempio sotto forma di link al suo sito (`rights.licensor.url`);
* la **data dell'ultimo aggiornamento** dei dati, disponibile nel campo `updatedAt` dell'evento.

Tale menzione non deve né conferire un carattere ufficiale al riutilizzo, né suggerire un qualsiasi avallo da parte del concedente.

### Esempio di menzione[​](#esempio-di-menzione "Link diretto a Esempio di menzione")

```
<p class="event-credits">
  Fonte: <a href="https://rncap.org/">RNCAP</a>
  — <a href="https://www.data.gouv.fr/pages/legal/licences/etalab-2.0/">Licence Ouverte 2.0</a>
  — aggiornato il 12/10/2026
</p>
```

## Buone pratiche di visualizzazione[​](#buone-pratiche-di-visualizzazione "Link diretto a Buone pratiche di visualizzazione")

* **Visualizzare le menzioni il più vicino possibile ai dati**: nella pagina dell'evento o accanto a ciascun evento in un elenco. Se tutti gli eventi visualizzati condividono la stessa licenza e lo stesso concedente, è sufficiente un'unica menzione visibile nella pagina.
* **Mantenere aggiornate le menzioni**: la chiave `rights` può cambiare nel tempo. Se i dati vengono sincronizzati nella propria base di dati, aggiornarla a ogni sincronizzazione, insieme al resto dell'evento.
* **Conservare i crediti dell'immagine**: le immagini hanno crediti propri, indicati nel campo [`imageCredits`](https://developers.openagenda.com/it/it/evenements/structure.md#crediti-immagine). Si aggiungono alla menzione della licenza e devono essere visualizzati insieme all'immagine.

## Condizioni d'uso dell'API[​](#condizioni-duso-dellapi "Link diretto a Condizioni d'uso dell'API")

* L'utilizzo dell'API è gratuito. Richiede un'[autenticazione](https://developers.openagenda.com/it/it/authentification.md), sia in lettura sia in scrittura, per consentire di contrastare gli usi abusivi.
* Riutilizzando i dati letti tramite l'API, ci si impegna a rispettare la licenza di ciascun dato, così come indicata dalla chiave `rights`.
* I dati sono forniti così come pubblicati dalle agende. La loro esattezza rientra nella responsabilità dei rispettivi editori.
