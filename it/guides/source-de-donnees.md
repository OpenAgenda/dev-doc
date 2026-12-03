# Preparare una fonte di dati

Buone pratiche per la predisposizione di un'esportazione che fungerà da fonte di dati principale per una sincronizzazione verso un OpenAgenda.

L'API rende possibile la sincronizzazione dell'agenda del proprio sito/sistema informativo con una o più agende su OpenAgenda. I punti seguenti sono importanti da tenere in considerazione affinché la ripresa di una programmazione avvenga nel modo più completo possibile.

I dati presentati sul proprio OpenAgenda sono destinati a essere diffusi verso altri OpenAgenda e altri siti: approssimazioni troppo marcate - ma necessarie quando la fonte di dati non è sufficientemente dettagliata - ridurranno la leggibilità degli eventi.

I **formati strutturati abituali** potranno essere elaborati da una sincronizzazione: il formato JSON è di gran lunga il più diffuso.

## I campi principali[​](#i-campi-principali "Link diretto a I campi principali")

Ogni evento è definito come minimo da un **titolo**, una **descrizione** e **un elenco di fasce orarie**. Per gli eventi *in presenza* (non esclusivamente su internet), deve essere indicato **un luogo fisico**.

I campi descrittivi (titolo, descrizione breve, descrizione lunga, parole chiave, condizioni) possono essere **multilingue**.

**Varianti della descrizione**: nello schema standard OpenAgenda esistono due campi di descrizione. Una descrizione breve obbligatoria, utilizzata nelle visualizzazioni di dimensioni ridotte degli eventi (es.: in una vista elenco), e una lunga per le viste dettagliate.

Il formato della descrizione lunga è il *[markdown](https://fr.wikipedia.org/wiki/Markdown)*: i formati HTML o testo sono accettati e verranno convertiti durante la sincronizzazione.

L'elenco dei campi che compongono un evento è disponibile [facendo clic qui](https://developers.openagenda.com/00-structure-evenement/).

**Un'immagine** non è obbligatoria ma è importante per la visibilità dell'evento: la sincronizzazione potrà utilizzare un URL per farne una copia su OpenAgenda. Per quanto possibile, associare dei crediti per evitare eventuali controversie.

## Le fasce orarie[​](#le-fasce-orarie "Link diretto a Le fasce orarie")

Su OpenAgenda, un evento può essere descritto da una o più fasce orarie. Ogni fascia oraria ha un inizio e una fine. Una fascia oraria non può superare le 24 ore.

```
[{ begin: '2024-05-07T10:00:00+0200', end: '2024-05-07T12:00:00+0200' }]
```

Qualora la fonte di dati non raggiunga questo livello di dettaglio, durante l'elaborazione degli eventi dovranno essere stabilite delle approssimazioni.

Ecco alcune approssimazioni frequenti:

* L'orario di fine non è noto: se la durata dell'evento non è nota, verrà definita una durata predefinita.
* Solo una data è formattata correttamente, mentre gli orari sono inseriti in forma libera: un'estrazione degli orari è possibile solo se il formato nel dato di origine è sufficientemente regolare (es.: dalle 14 alle 17). Diventa difficile con inserimenti troppo variabili. In questo caso, l'evento non può essere ripreso senza una forte approssimazione sull'orario: verrà utilizzato un orario di inizio e di fine generico.

## La localizzazione[​](#la-localizzazione "Link diretto a La localizzazione")

A seconda della modalità di partecipazione, un evento OpenAgenda è collegato a un luogo, che è un oggetto separato: un OpenAgenda è associato a un repertorio di luoghi che gli è proprio oppure che è condiviso tra più OpenAgenda.

Un luogo è definito come minimo da un nome e da un indirizzo postale completo. L'API si occupa quindi di effettuare una geolocalizzazione per poterlo collocare su una mappa. Esempio di nome: *Salle polyvalente Corraze ...* e di indirizzo postale completo: *3 bis, rue Raymond Corraze, 31500 Toulouse*

Se sono disponibili ulteriori informazioni relative al luogo, queste verranno riprese: la geolocalizzazione, una descrizione, un dettaglio sugli accessi, un'immagine, numeri di telefono, email e sito internet.

Idealmente, viene messa a disposizione una fonte di dati separata che elenca i luoghi, associata a una seconda fonte di dati che elenca gli eventi.

Il dettaglio dei campi che compongono un luogo su OpenAgenda è riportato [qui](https://developers.openagenda.com/10-structure-lieu/).

### Eventi più completi[​](#eventi-più-completi "Link diretto a Eventi più completi")

Per quanto possibile, durante la sincronizzazione deve poter essere ripreso il massimo delle informazioni. Il dettaglio dei campi che definiscono un evento su OpenAgenda è consultabile qui. Ecco i più comuni:

**Condizioni**: Un campo (facoltativamente multilingue) che riceve un testo che descrive le condizioni di accesso all'evento. Es.: a pagamento, gratuito, su iscrizione, tariffe.

**Strumenti di iscrizione**: un elenco di valori che consentono al pubblico di iscriversi all'evento. Si tratta di collegamenti ipertestuali, numeri di telefono oppure email.

**Parole chiave**: un elenco di testi brevi (facoltativamente multilingue) per qualificare gli eventi, utili per la ricerca e l'indicizzazione delle pagine (tag meta)

Inoltre, compilare il maggior numero possibile dei campi descritti [qui](https://developers.openagenda.com/00-structure-evenement/) migliorerà la qualità della descrizione dell'evento.

## I campi aggiuntivi[​](#i-campi-aggiuntivi "Link diretto a I campi aggiuntivi")

Alcuni campi specifici di determinate agende o reti di agende consentono di aggiungere dettagli di categorizzazione o specificità proprie di alcuni tipi di eventi. Nella maggior parte dei casi si tratta di un elenco discreto di tematiche/tipi di eventi/categorie. Il dettaglio dei valori possibili è fornito da una chiamata API sulla [configurazione di un'agenda](https://developers.openagenda.com/agenda/lecture).

Se questi campi sono stati definiti come obbligatori, lo script di sincronizzazione dovrà associare loro un valore per consentire l'aggiunta degli eventi sull'OpenAgenda di destinazione. In questo caso, la fonte di dati dovrà presentare un dato che consenta una corrispondenza con i valori proposti dai campi aggiuntivi.

Ad esempio, la rete di agende della metropoli di Tolosa richiede l'inserimento di una o più *Thématiques métropolitaines* i cui valori possibili sono *Culture, Économie, Éducation, Emploi, Loisirs, Nature - Environnement, Participation citoyenne, Patrimoine, Social - Santé, Sports*. La fonte di dati dovrà proporre per ogni evento una categorizzazione analoga.

## Domande?[​](#domande "Link diretto a Domande?")

Per qualsiasi domanda relativa alla predisposizione di un'esportazione, è possibile contattarci:

* tramite lo strumento di chat disponibile in basso a destra in questa pagina
* via email: <support@openagenda.com>

Oltre a ricevere una risposta, le domande poste ci consentiranno di comprendere meglio i vincoli di ciascuno e di adattare di conseguenza questa documentazione.
