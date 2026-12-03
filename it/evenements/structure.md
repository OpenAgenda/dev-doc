# Struttura di un evento

## Campi standard[​](#campi-standard "Link diretto a Campi standard")

### Riepilogo[​](#riepilogo "Link diretto a Riepilogo")

Sono i campi presenti su **tutti gli eventi** pubblicati su OpenAgenda, i cui vincoli devono essere rispettati qualunque sia l'agenda.

| Campo                                                              | Codice             | Modificabile | Obbligatorio | Valore predefinito | Descrizione                                                                                         |
| ------------------------------------------------------------------ | ------------------ | ------------ | ------------ | ------------------ | --------------------------------------------------------------------------------------------------- |
| [**Identificativo univoco**](#identificativo-univoco)              | `uid`              |              |              |                    | Identificativo univoco OpenAgenda dell'evento                                                       |
| [**Codice URL**](#codice-url)                                      | `slug`             |              |              |                    | Identificativo testuale univoco OpenAgenda dell'evento                                              |
| [**Identificativi esterni**](#identificativi-esterni)              | `extIds`           | ✅           |              |                    | Elenco di coppie chiave/valore che identificano l'evento in insiemi di dati esterni a OpenAgenda    |
| [**Titolo**](#titolo)                                              | `title`            | ✅           | ✅           |                    | Il titolo dell'evento                                                                               |
| [**Descrizione breve**](#descrizione-breve)                        | `description`      | ✅           | ✅           |                    | La descrizione breve dell'evento                                                                    |
| [**Descrizione lunga**](#descrizione-lunga)                        | `longDescription`  | ✅           |              |                    | La descrizione lunga dell'evento                                                                    |
| [**Condizioni**](#condizioni)                                      | `conditions`       | ✅           |              |                    | Descrizione libera delle condizioni di partecipazione all'evento                                    |
| [**Parole chiave**](#parole-chiave)                                | `keywords`         | ✅           |              |                    | Elenco di parole chiave                                                                             |
| [**Immagine**](#immagine)                                          | `image`            | ✅           |              |                    | Illustrazione principale                                                                            |
| [**Crediti immagine**](#crediti-immagine)                          | `imageCredits`     | ✅           |              |                    | Crediti relativi all'illustrazione                                                                  |
| [**Iscrizione**](#strumenti-di-iscrizione)                         | `registration`     | ✅           |              |                    | Elenco delle modalità di iscrizione: numeri di telefono, email o collegamenti ipertestuali          |
| [**Accessibilità**](#accessibilit%C3%A0)                           | `accessibility`    | ✅           |              |                    | Tipi di disabilità per i quali sono previsti adattamenti                                            |
| [**Orari**](#orari)                                                | `timings`          | ✅           | ✅           |                    | Elenco di fasce orarie                                                                              |
| [**Età di riferimento**](#et%C3%A0-del-pubblico-di-riferimento)    | `age`              | ✅           |              |                    | Intervallo min/max di età dei partecipanti a cui l'evento è rivolto                                 |
| [**Modalità di partecipazione**](#modalit%C3%A0-di-partecipazione) | `attendanceMode`   | ✅           |              | 1 (In presenza)    | Modalità di partecipazione all'evento (in presenza o online)                                        |
| [**Identificativo del luogo**](#identificativo-del-luogo)          | `locationUid`      | ✅           | ✅ ⁽ˡ⁾       |                    | Identificativo univoco OpenAgenda del luogo associato                                               |
| [**Link di accesso**](#link-di-accesso)                            | `onlineAccessLink` | ✅           |              |                    | Collegamento ipertestuale di accesso a un evento online o misto                                     |
| [**Link arricchiti**](#link-arricchiti)                            | `links`            |              |              |                    | Elenco di coppie link / codici arricchiti                                                           |
| [**Indirizzo canonico**](#indirizzo-canonico)                      | `canonicalUrl`     | ✅           |              | Pagina OpenAgenda  | Indirizzo di riferimento dell'evento, sul sito del suo editore                                      |
| [**Fuso orario**](#fuso-orario)                                    | `timezone`         | ✅           |              | Fuso del luogo     | Fuso orario di riferimento. Per gli eventi online, il fuso predefinito è Europe/Paris               |
| [**Stato dell'evento**](#stato-dellevento)                         | `status`           | ✅           |              | 1 (Programmato)    | Rinviato, Annullato, Al completo…                                                                   |
| [**Stato di moderazione**](#stato-di-moderazione)                  | `state`            | ✅           |              | In base all'agenda | Stato nell'agenda: Pubblicato (2), Pronto per la pubblicazione (1), Da moderare (0), Rifiutato (−1) |
| [**Data di creazione**](#data-di-creazione)                        | `createdAt`        |              |              |                    | Istante di creazione                                                                                |
| [**Data di aggiornamento**](#data-di-aggiornamento)                | `updatedAt`        |              |              |                    | Istante dell'ultimo aggiornamento                                                                   |
| [**Diritti**](#diritti)                                            | `rights`           |              |              |                    | Licenza, concedente ed editore dell'evento                                                          |

⁽ˡ⁾ Campo collegato: obbligatorio in base a un valore definito in un campo correlato. Vedere il dettaglio del campo per maggiori precisazioni ⁽ᵈ⁾ Viene definito un valore predefinito quando per questo campo non è indicato esplicitamente alcun valore.

### Dettaglio[​](#dettaglio "Link diretto a Dettaglio")

#### Identificativo univoco[​](#identificativo-univoco "Link diretto a Identificativo univoco")

Identificativo univoco OpenAgenda dell'evento. Assegnato alla creazione dell'evento e non modificabile.<br />**codice**: `uid`<br />**tipo**: `intero`

#### Codice URL[​](#codice-url "Link diretto a Codice URL")

Identificativo utile per costruire un URL leggibile derivato dal titolo dell'evento.<br />**codice**: `slug`<br />**tipo**: `testo`

#### Identificativi esterni[​](#identificativi-esterni "Link diretto a Identificativi esterni")

È possibile associare a un evento OpenAgenda identificativi diversi dal suo identificativo univoco (UID). Gli identificativi esterni possono essere definiti sia tramite un aggiornamento classico, sia tramite le rotte dedicate agli identificativi esterni.

**codice**: `extIds`<br />**tipo**: `oggetto({ key, value })[]`

##### Esempio[​](#esempio "Link diretto a Esempio")

```
{
  ...
  "extIds": [{
    "value": "9f15474c-58cd-42a4-9c93-7114b1ee44f0",
    "key": "Albi"
  }],
  ...
}
```

#### Titolo[​](#titolo "Link diretto a Titolo")

Il titolo dell'evento.<br /><!-- -->Campo **obbligatorio** che non può superare i **140** caratteri per lingua.<br />**codice**: `title`<br />**tipo**: `testo multilingue`<br />**schema.org**: [name](https://schema.org/name)

##### Esempio[​](#esempio-1 "Link diretto a Esempio")

```
{
  ...
  "title": {
    "fr": "Le Coin Vert de Stéphane",
    "en": "The Green Corner of Stéphane",
    "es": "El rincón verde de Esteban",
    "de": "Le Coin Vert de Stéphane",
    "it": "La Zona Verde di Stéphane"
  },
  ...
}
```

#### Descrizione breve[​](#descrizione-breve "Link diretto a Descrizione breve")

Sommario, variante breve o estratto della descrizione dell'evento. Viene utilizzata a complemento del titolo nelle viste ridotte (elenco) dell'evento.<br /><!-- -->Campo **obbligatorio** che non può superare i **200** caratteri per lingua.<br />**codice**: `description`<br />**tipo**: `testo multilingue`<br />**schema.org**: [disambiguatingDescription](https://schema.org/disambiguatingDescription)

#### Descrizione lunga[​](#descrizione-lunga "Link diretto a Descrizione lunga")

Descrizione dell'evento.<br /><!-- -->Campo facoltativo che non può superare i **10000** caratteri per lingua.<br />**codice**: `longDescription`<br />**tipo**: `testo multilingue markdown`<br />**schema.org**: [description](https://schema.org/description)

##### Informazioni sul formato[​](#informazioni-sul-formato "Link diretto a Informazioni sul formato")

La descrizione è memorizzata in formato [markdown](https://fr.wikipedia.org/wiki/Markdown). È anche il formato restituito per impostazione predefinita in una lettura tramite API. Sempre in **lettura**, un'[opzione](https://developers.openagenda.com/it/it/evenements/lecture.md) da passare all'API consente di effettuare una conversione e di ottenere la descrizione in formato `HTML`. In **scrittura**, invece, un formato HTML viene convertito automaticamente in markdown prima del salvataggio nel database.

##### Contenuti arricchiti[​](#contenuti-arricchiti "Link diretto a Contenuti arricchiti")

Alcuni link inseriti nella descrizione lunga vengono estratti alla creazione o all'aggiornamento e sono associati a codici di integrazione arricchiti, resi disponibili nel campo links dell'evento e nella variante html della descrizione lunga.

I servizi integrabili includono: *Allociné, Arte, Calameo, Dailymotion, Eventbrite, Flickr, Google Forms, INA, Instagram, PictoAccess, Prezi, Soundcloud, Twitch, Twitter, Vimeo, WeMap, Youtube*

##### Esempio[​](#esempio-2 "Link diretto a Esempio")

```
{
  ...
  "longDescription": {
      "fr": "**Explorez les multiples visages de l’Afrique du Sud à travers une dégustation commentée de trois vins soigneusement sélectionnés, témoins de la richesse et de la diversité de ses terroirs.**\n\nPartez pour un voyage au cœur de l’un des plus vastes vignobles du nouveau monde, où traditions anciennes et modernité s’entrelacent. À travers cette exploration, vous plongerez dans l’histoire viticole de l’Afrique du sud, mise en valeur par trois régions emblématiques.\n\nChaque cuvée vous révèlera un style singulier, reflet fidèle de son terroir, entre influences maritimes, diversité des sols et caractère des cépages.\n\nDégustation de 3 vins\n\nVous participez régulièrement à nos afterworks de dégustation ? Pensez à notre carte de fidélité Afterwork ! Dès 5 ateliers afterworks effectués, nous vous offrons le 6ème ! Votre carte de fidélité fonctionne pour des ateliers en tarif plein mais aussi en tarif réduit et abonnés. N'oubliez pas de la demander à nos sommeliers.\n\n**Animé par : Raul Vega**, animateur-sommelier à la Cité du Vin\n\n**En partenariat avec** : Wines of South Africa\n\n**Avec le soutien de** : Maison Johanès Boubée"
  },
  ...
}
```

#### Condizioni[​](#condizioni "Link diretto a Condizioni")

Dettagli delle condizioni di partecipazione all'evento.<br /><!-- -->Campo facoltativo che non può superare i **255** caratteri per lingua.<br />**codice**: `conditions`<br />**tipo**: `testo multilingue`

#### Parole chiave[​](#parole-chiave "Link diretto a Parole chiave")

Elenco di parole chiave.<br /><!-- -->Campo facoltativo che non può superare i **255** caratteri per lingua<br />**codice**: `keywords` **tipo**: `elenchi di testi per lingua`<br />**schema.org**: [keywords](https://schema.org/keywords)

##### Esempio[​](#esempio-3 "Link diretto a Esempio")

```
{
    ...
    "keywords": {
        "fr": ["musique", "concert", "rock"]
    },
    ...
}
```

#### Immagine[​](#immagine "Link diretto a Immagine")

Illustrazione principale dell'evento.<br /><!-- -->Campo facoltativo il cui formato varia a seconda dell'operazione.<br />**codice**: `image`<br />**tipo**: `file` **schema.org**: [image](https://schema.org/image)

##### In lettura[​](#in-lettura "Link diretto a In lettura")

Quando è definita un'immagine vengono proposte più varianti, sempre in formato `jpeg`:

* **base**: l'immagine ridimensionata in larghezza e non ritagliata per rientrare in 700 pixel.
* **full**: l'immagine nelle dimensioni originali
* **thumbnail**: l'immagine ridimensionata e ritagliata per rientrare in un rettangolo di 200x200 pixel

Per ogni variante sono indicate le dimensioni e la rotta a cui è accessibile.

###### Esempio[​](#esempio-4 "Link diretto a Esempio")

```
{
  ...
  "image": {
    "filename": "23fc5619015849848ffe4843c98a03e2.base.image.jpg",
    "size": {
      "width": 700,
      "height": 394
    },
    "variants": [
      {
        "filename": "23fc5619015849848ffe4843c98a03e2.full.image.jpg",
        "size": {
          "width": 1920,
          "height": 1080
        },
        "type": "full"
      },
      {
        "filename": "23fc5619015849848ffe4843c98a03e2.thumb.image.jpg",
        "size": {
          "width": 200,
          "height": 200
        },
        "type": "thumbnail"
      }
    ],
    "base": "https://cdn.openagenda.com/main/"
  },
  ...
}
```

##### In scrittura[​](#in-scrittura "Link diretto a In scrittura")

Un'immagine può essere fornita tramite `URL` o tramite file durante un'operazione di aggiornamento o di creazione. Deve essere pubblicamente disponibile per poter essere caricata nell'evento. Una volta caricata, viene convertita e ridimensionata per essere proposta secondo i criteri descritti nella sezione precedente.

Vincoli:

* **Formati**: sono accettati i formati di immagine più comuni (JPEG, PNG, WebP, GIF…). L'immagine viene sempre convertita in `jpeg`.
* **Peso**: un'immagine fornita tramite `URL` non deve superare i 20 MB.
* **Dimensioni**: nessun minimo. Un'immagine di oltre 64 megapixel viene ridotta prima di essere salvata.
* **Tramite file**: la richiesta deve essere in `multipart/form-data`, vedere [questo esempio](https://developers.openagenda.com/it/it/evenements/creation.md#evento-con-immagine-fornita-tramite-file).

Un'immagine rifiutata produce una risposta `400` la cui lista `errors` riguarda il campo `image`, con uno dei codici seguenti:

| Codice               | Significato                                                 |
| -------------------- | ----------------------------------------------------------- |
| `url.invalid`        | L'URL fornito non è ben formato                             |
| `image.unreachable`  | Non è stato possibile recuperare l'immagine all'URL fornito |
| `size.tooLarge`      | L'immagine supera i 20 MB                                   |
| `format.unknown`     | Il file non è un'immagine leggibile                         |
| `size.tooManyPixels` | L'immagine resta troppo grande anche dopo la riduzione      |

###### Esempio[​](#esempio-5 "Link diretto a Esempio")

```
{
  ...,
  "image": {
    "url": "https://i.pinimg.com/originals/d1/d9/ae/d1d9aec6e351baa115000b4b75e02b1b.jpg"
  }
  ...
}
```

#### Crediti immagine[​](#crediti-immagine "Link diretto a Crediti immagine")

Crediti relativi all'illustrazione.<br /><!-- -->Campo facoltativo che può essere definito **solo** quando è definita anche un'immagine. Non può superare i **255** caratteri.<br />**codice**: `imageCredits`<br />**tipo**: `testo` **schema.org**: [image.caption](https://schema.org/caption)

#### Strumenti di iscrizione[​](#strumenti-di-iscrizione "Link diretto a Strumenti di iscrizione")

Elenco delle modalità di iscrizione: numeri di telefono, email o collegamenti ipertestuali. Campo facoltativo che non può superare i 2000 caratteri in totale.<br />**codice**: `registration`<br />**tipo**: elenco di valori di tipo `link` (collegamento ipertestuale), `phone` (numero di telefono) o `email` (indirizzo email)

##### Esempio in lettura[​](#esempio-in-lettura "Link diretto a Esempio in lettura")

```
{
  ...,
  "registration": [
    {
      "type": "link",
      "value": "https://formationcontinue.univ-rennes1.fr/cafeinfo"
    },
    {
      "type": "email",
      "value": "formcont@univ-rennes1.fr"
    },
    {
      "type": "phone",
      "value": "0203040506"
    }
  ],
  ...,
}
```

##### Esempio in scrittura[​](#esempio-in-scrittura "Link diretto a Esempio in scrittura")

Per le operazioni di scrittura è accettato il formato seguente. I tipi vengono dedotti dai valori letti:

```
{
  ...
  "registration": [
    "https://formationcontinue.univ-rennes1.fr/cafeinfo",
    "formcont@univ-rennes1.fr",
    "0203040506"
  ],
  ...
}
```

#### Accessibilità[​](#accessibilità "Link diretto a Accessibilità")

Campo facoltativo che elenca i codici corrispondenti ai tipi di disabilità per i quali sono previsti adattamenti volti a rendere l'evento accessibile.<br />**codice**: `accessibility`<br />**tipo**: `oggetto` di codici di accessibilità.

##### Codici[​](#codici "Link diretto a Codici")

* `hi` (Hearing impairment): Disabilità uditiva
* `vi` (Visual impairment): Disabilità visiva
* `pi` (Psychic impairment): Disabilità psichica
* `mi` (Motor impairment): Disabilità motoria
* `ii` (Intellectual impairment): Disabilità intellettiva

##### Esempio[​](#esempio-6 "Link diretto a Esempio")

```
{
  ...
  "accessibility": {
    "hi":false,
    "ii":false,
    "vi":true,
    "mi":false,
    "pi":false
  },
  ...
}
```

#### Orari[​](#orari "Link diretto a Orari")

Elenco delle fasce orarie durante le quali si svolge l'evento.<br /><!-- -->Campo **obbligatorio** che non deve superare le **800** fasce orarie. Una fascia non può superare le 24 ore di durata e non può sovrapporsi a un'altra fascia.<br />**codici**: `timings`<br />**tipo**: `object[{begin: Date, end: Date}]`<br />**schema.org**: [eventSchedule](https://schema.org/eventSchedule), [startDate](https://schema.org/startDate), [endDate](https://schema.org/endDate), [duration](https://schema.org/duration)

**Importante**: il fuso orario. È importante.

##### Esempio[​](#esempio-7 "Link diretto a Esempio")

Uno spettacolo teatrale che si tiene tutti i giorni per una settimana dalle 17 alle 19:

```
[
  {
    "begin": "2026-02-23T17:00:00+0200",
    "end": "2026-02-23T19:00:00+0200"
  },
  {
    "begin": "2026-02-24T17:00:00+0200",
    "end": "2026-02-24T19:00:00+0200"
  },
  {
    "begin": "2026-02-25T17:00:00+0200",
    "end": "2026-02-25T19:00:00+0200"
  },
  {
    "begin": "2026-02-26T17:00:00+0200",
    "end": "2026-02-26T19:00:00+0200"
  },
  {
    "begin": "2026-02-27T17:00:00+0200",
    "end": "2026-02-27T19:00:00+0200"
  }
]
```

#### Età del pubblico di riferimento[​](#età-del-pubblico-di-riferimento "Link diretto a Età del pubblico di riferimento")

Intervallo min/max di età dei partecipanti a cui l'evento è rivolto.<br /><!-- -->Campo facoltativo; non è possibile annunciare un evento adatto a persone di età superiore a 120 anni.<br />**codice**: `age`<br />**tipo**: `oggetto {min: intero, max: intero}`<br />**schema.org**: [typicalAgeRange](https://schema.org/typicalAgeRange)

##### Esempio[​](#esempio-8 "Link diretto a Esempio")

Valore del campo età per un evento destinato ai bambini fino a 6 anni:

```
{
    ...
    "age": {
        "min":0,
        "max":6
    },
    ...
}
```

#### Modalità di partecipazione[​](#modalità-di-partecipazione "Link diretto a Modalità di partecipazione")

Modalità di partecipazione all'evento (in presenza/in loco o online).<br /><!-- -->Per impostazione predefinita, l'evento è in loco/in presenza (valore `1`).

**codice**: `attendanceMode`<br />**tipo**: `intero(1|2|3)`<br />**schema.org**: [eventAttendanceMode](https://schema.org/eventAttendanceMode)

##### Valori possibili[​](#valori-possibili "Link diretto a Valori possibili")

* `1` (offline): Partecipazione in presenza nel luogo in cui si svolge l'evento
* `2` (online): Partecipazione online tramite un link
* `3` (mixed): Partecipazione mista

#### Identificativo del luogo[​](#identificativo-del-luogo "Link diretto a Identificativo del luogo")

Identificativo univoco OpenAgenda del luogo associato, da indicare nelle operazioni di *scrittura*. In *lettura* viene fornito un oggetto `location`.<br />**Obbligatorio** per gli eventi la cui modalità di partecipazione è in presenza/offline (`1`) o mista (`3`). Nelle operazioni di `lettura` vengono fornite le informazioni descritte in [Luoghi > Struttura](https://developers.openagenda.com/it/it/lieux/structure.md).<br />**codice**: `locationUid` in *scrittura* o `location.uid` in *lettura*.<br />**tipo**: `intero`

#### Link di accesso[​](#link-di-accesso "Link diretto a Link di accesso")

Collegamento ipertestuale che consente l'accesso a un evento online o misto.<br /><!-- -->Campo **obbligatorio** per gli eventi la cui modalità di partecipazione (codice `attendanceMode`) è *online* (valore `2`) o *mista* (valore `3`). Campo non pertinente per gli eventi esclusivamente in presenza.<br />**codice**: `onlineAccessLink`<br />**tipo**: `collegamento ipertestuale`<br />**schema.org**: [VirtualLocation](https://schema.org/VirtualLocation)

#### Link arricchiti[​](#link-arricchiti "Link diretto a Link arricchiti")

Elenco di coppie di valori link / codice arricchito estratti dalla descrizione lunga.<br /><!-- -->Questo campo è definito da un'elaborazione interna all'API.

**codice**: `links`<br />**tipo**: `[{link, data}]`

##### Esempio[​](#esempio-9 "Link diretto a Esempio")

```
[
  {
    "link": "https://fr.calameo.com/read/0000531370e47329f0819",
    "data": {
      "url": "https://www.calameo.com/read/0000531370e47329f0819",
      "type": "rich",
      "version": "1.0",
      "title": "Activités Petite Enfance - Vacances d'Hiver / 0-6 ans",
      "author": "Ville de Roubaix",
      "author_url": "https://www.calameo.com/accounts/53137",
      "provider_name": "calameo.com",
      "description": "Activités 0-6 ans Petite Enfance vacances d’Hiver...",
      "thumbnail_url": "https://p.calameoassets.com/210205112752-fc92911ad9.../p1.jpg",
      "thumbnail_width": 1125,
      "thumbnail_height": 1596,
      "html": "<div style=\"left: 0; width: 100%;....</div>",
      "cache_age": 86400
    }
  }
]
```

#### Indirizzo canonico[​](#indirizzo-canonico "Link diretto a Indirizzo canonico")

Indirizzo di riferimento dell'evento: la pagina a esso dedicata sul sito del suo editore. Consente a chi riutilizza i dati di rimandare alla fonte dell'evento, ad esempio nella menzione della [licenza](https://developers.openagenda.com/it/it/licence.md), e ai motori di ricerca di identificare la pagina di origine (`rel="canonical"`).<br /><!-- -->Campo facoltativo che non può superare i **1000** caratteri. Per impostazione predefinita è nascosto nel modulo di inserimento: un amministratore dell'agenda può visualizzarlo dalla configurazione del modulo. Resta modificabile tramite l'API, che il campo sia visualizzato o meno.

**codice**: `canonicalUrl`<br />**tipo**: `collegamento ipertestuale`<br />**schema.org**: [url](https://schema.org/url)

##### In lettura[​](#in-lettura-1 "Link diretto a In lettura")

Quando non è dichiarato alcun indirizzo, viene fornita la pagina dell'evento nella sua agenda di origine, nella forma `https://openagenda.com/{slugAgendaOrigine}/events/{uid}_{slug}`.

```
{
  ...
  "canonicalUrl": "https://www.theatredunord.fr/la-mouette",
  ...
}
```

##### In scrittura[​](#in-scrittura-1 "Link diretto a In scrittura")

* Per dichiarare un indirizzo, fornire un collegamento ipertestuale completo.
* Per rimuovere un indirizzo dichiarato, fornire il valore `null`: in lettura verrà nuovamente fornita la pagina OpenAgenda dell'evento.
* Un indirizzo che designa una delle pagine dell'evento su OpenAgenda non viene salvato ed equivale a `null`. Un evento letto e poi rinviato tale e quale durante una sincronizzazione non dichiara quindi un indirizzo per errore.

#### Fuso orario[​](#fuso-orario "Link diretto a Fuso orario")

Nome del fuso orario di riferimento. Vedere [l'elenco degli identificativi TZ](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).<br /><!-- -->Campo definito automaticamente a partire dal luogo associato all'evento per gli eventi con modalità di partecipazione `attendanceMode` in presenza `1` o mista `3`. Per gli eventi online senza luogo associato, il valore predefinito di questo campo è `Europe/Paris`.

**codice**: `timezone`<br />**tipo**: `testo`<br />**esempio**: `Europe/Paris`

#### Stato dell'evento[​](#stato-dellevento "Link diretto a Stato dell'evento")

Lo stato di un evento informa l'utente sulla sua disponibilità. Quando il valore definito non è quello predefinito (l'evento è programmato), l'informazione diventa essenziale quanto il titolo.

**codice**: `status`<br />**tipo**: `intero(1|2|3|4|5|6)`<br />**valore predefinito**: Programmato (`1`)<br />**schema.org**: [eventStatus](https://schema.org/eventStatus)

##### Valori[​](#valori "Link diretto a Valori")

* **Programmato** (`1`): Stato predefinito. L'evento è programmato negli orari indicati
* **Riprogrammato** (`2`): Gli orari sono cambiati
* **Spostato online** (`3`): L'evento, che si svolgeva in un luogo fisico, è ora accessibile solo online
* **Rinviato** (`4`): L'evento non si svolge più negli orari indicati; i nuovi orari non sono ancora disponibili
* **Al completo** (`5`): L'evento non è più accessibile a nuovi partecipanti
* **Annullato** (`6`): L'evento non è più programmato negli orari indicati e non è rinviato.

#### Stato di moderazione[​](#stato-di-moderazione "Link diretto a Stato di moderazione")

Indica lo stato dell'evento nell'ambito del circuito di moderazione di un'agenda. L'evento è accessibile pubblicamente solo se il suo stato è "Pubblicato" (`2`). Gli eventi con un altro stato sono visibili solo agli utenti membri dell'agenda con un ruolo di **moderatore** o di **amministratore**.

**codice**: `state`<br />**tipo**: `intero(-1|0|1|2)`

##### Valori[​](#valori-1 "Link diretto a Valori")

* **Pubblicato** (`2`): L'evento è visualizzato nei flussi e nella pagina dell'agenda.
* **Pronto per la pubblicazione** (`1`): L'evento è stato visto e gestito da un membro moderatore o amministratore. L'evento è visibile solo ai membri autorizzati.
* **Da moderare** (`0`): L'evento non è ancora stato gestito da un membro moderatore o amministratore dell'agenda. L'evento è visibile solo ai membri autorizzati.
* **Rifiutato** (`-1`): L'evento è stato gestito ed è stato rifiutato da un membro moderatore o amministratore dell'agenda. In linea di principio, un evento con questo stato non sarà mai pubblicato nell'agenda.

#### Data di creazione[​](#data-di-creazione "Link diretto a Data di creazione")

Istante della creazione dell'evento.<br /><!-- -->Questo campo non è modificabile.

**codice**: `createdAt`<br />**tipo**: `date`

#### Data di aggiornamento[​](#data-di-aggiornamento "Link diretto a Data di aggiornamento")

Istante dell'ultimo aggiornamento dell'evento.<br /><!-- -->Questo campo non è modificabile.

**codice**: `updatedAt`<br />**tipo**: `date`

#### Diritti[​](#diritti "Link diretto a Diritti")

Licenza con cui l'evento è diffuso, nonché il concedente dei diritti e l'editore dell'evento. Queste informazioni condizionano il riutilizzo dell'evento: [consultare questa pagina](https://developers.openagenda.com/it/it/licence.md) per il dettaglio della chiave e delle condizioni da rispettare.<br /><!-- -->Questo campo non è modificabile.

**codice**: `rights`<br />**tipo**: `oggetto {license, licensor, publisher}`<br />**schema.org**: [license](https://schema.org/license), [publisher](https://schema.org/publisher)

## Campi aggiuntivi[​](#campi-aggiuntivi "Link diretto a Campi aggiuntivi")

Il modello standard di un evento OpenAgenda può essere completato da campi aggiuntivi. Sono definiti a livello di un'agenda o di una rete di agende. Per saperne di più, consultare [questa pagina](https://developers.openagenda.com/it/it/agendas/schemas.md).
