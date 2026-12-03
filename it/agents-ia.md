# Per i vostri agenti IA

## Documentazione[​](#documentazione "Link diretto a Documentazione")

Una sintesi: [llms.txt](https://developers.openagenda.com/llms.txt)<br /><!-- -->Il dettaglio: [llms-full.txt](https://developers.openagenda.com/llms-full.txt)

## Server MCP[​](#server-mcp "Link diretto a Server MCP")

OpenAgenda pubblica un server [MCP](https://modelcontextprotocol.io) all'indirizzo `https://mcp.openagenda.com/mcp`. Si basa sull'API v3, distinta dall'API v2 documentata da questo sito. Un assistente compatibile vi si connette con il proprio account OpenAgenda e può fare tutto ciò che essa consente, entro i limiti accettati al momento della connessione.

Installazione negli strumenti del proprio computer (Claude Code, Cursor, VS Code…), con Node.js:

```
npx add-mcp https://mcp.openagenda.com/mcp
```

Gli altri client e il funzionamento del server sono descritti su [mcp.openagenda.com](https://mcp.openagenda.com).

Lo stesso server può essere avviato anche sulla propria macchina con il pacchetto [`@openagenda/mcp`](https://www.npmjs.com/package/@openagenda/mcp): in tal caso agisce con i permessi della chiave API che gli viene fornita.

L'API v3 non è stabilizzata

L'API v3 è allo stato di bozza. Fino alla pubblicazione della versione `3.0.0`, le sue rotte, i suoi parametri e la forma delle sue risposte possono cambiare o scomparire senza preavviso, e il server MCP evolve con essa. Per un'integrazione destinata a durare, utilizzare l'API v2 documentata da questo sito.

Documentazione dell'API v3: [api.openagenda.com/v3](https://api.openagenda.com/v3)<br /><!-- -->Contratto OpenAPI dell'API v3: [openapi.yaml](https://api.openagenda.com/v3/openapi.yaml)

## Plugin Claude Code[​](#plugin-claude-code "Link diretto a Plugin Claude Code")

Un marketplace di plugin [Claude Code](https://docs.claude.com/en/docs/claude-code) è pubblicato su [OpenAgenda/claude-plugins](https://github.com/OpenAgenda/claude-plugins). Il plugin `openagenda` guida e semplifica la realizzazione di integrazioni di programmazioni: sincronizzare una fonte di dati (portale CKAN, API di biglietteria, file CSV…) verso una o più agende.

Installazione, da Claude Code:

```
/plugin marketplace add OpenAgenda/claude-plugins
/plugin install openagenda
```

Il plugin fornisce:

* lo skill `build-openagenda-sync`: un metodo in tre fasi — analisi della fonte, modellazione dello schema dell'agenda di destinazione, messa in opera di una sincronizzazione con stato — corredato di punti di revisione, di un repertorio delle insidie incontrate sull'API e di uno scheletro di progetto (client di scrittura, nucleo di sincronizzazione, trasformazioni) da copiare in ogni nuovo progetto;
* il comando `/openagenda:oa-new-sync` per avviare un'integrazione a partire da una fonte.

Da leggere prima: [Preparare una fonte di dati](https://developers.openagenda.com/it/it/guides/source-de-donnees.md).
