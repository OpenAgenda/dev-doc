---
description: Documentazione sull'API OpenAgenda e altre informazioni tecniche
sidebar_position: 1
slug: /
---

# Introduzione

OpenAgenda mette a disposizione un'API REST che permette di leggere e modificare contenuti relativi a eventi in modo programmatico.

I dati delle agende pubblicate sono disponibili sotto licenza, nella maggior parte dei casi la [Licence Ouverte](https://www.data.gouv.fr/pages/legal/licences/etalab-2.0/). Il loro riutilizzo deve rispettarne le condizioni: [consultare questa pagina](/licence) per saperne di più. Sono disponibili esportazioni in diversi formati: PDF, foglio di calcolo, ICS, testo.

Sebbene l'utilizzo dell'API sia gratuito, è richiesta un'autenticazione sia in consultazione sia in modifica. Questo vincolo ci permette di contrastare più efficacemente gli usi abusivi.

Per saperne di più sull'autenticazione, [consultare questa pagina](/authentification)

## Entità principali

### Agende

OpenAgenda permette di gestire contenuti relativi a eventi all'interno di agende. Queste agende sono amministrate da una comunità di moderatori o amministratori che decidono la configurazione del modulo di inserimento e il percorso di contribuzione che devono seguire i contributori, con i quali possono dialogare tramite una messaggistica propria dell'agenda. Le agende possono essere esplorate tramite la rotta seguente: 

```
https://api.openagenda.com/v2/agendas
```

La configurazione di un'agenda può essere consultata tramite la rotta seguente:

```
https://api.openagenda.com/v2/agendas/{agendaUID}
```

[Consultare questa pagina](/agendas) per maggiori dettagli.

### Eventi

Gli eventi di un'agenda possono essere consultati, modificati, pubblicati e ricercati tramite il gruppo di rotte seguente:

```
https://api.openagenda.com/v2/agendas/{uid}/events
```

[Consultare questa pagina](/evenements) per maggiori dettagli.

### Luoghi

I luoghi di un'agenda possono essere consultati, modificati ed eliminati tramite il gruppo di rotte seguente:

```
https://api.openagenda.com/v2/agendas/{uid}/locations
```

[Consultare questa pagina](/lieux) per maggiori dettagli.

## Per iniziare

Per cominciare a utilizzare l'API OpenAgenda:

1. [Creare un account](https://openagenda.com/signup) se non se ne possiede già uno
2. Recuperare la propria chiave API nelle [impostazioni](https://openagenda.com/settings/apiKey)
3. Consultare la sezione [Autenticazione](/authentification) per imparare a utilizzare la chiave
4. Esplorare la sezione [Agende](/agendas) per vedere come consultare e modificare le agende
5. Esplorare la sezione [Eventi](/evenements) per vedere come consultare e modificare gli eventi pubblicati nelle agende

