# For your AI agents

## Documentation[​](#documentation "Direct link to Documentation")

A summary: [llms.txt](https://developers.openagenda.com/llms.txt)<br /><!-- -->The details: [llms-full.txt](https://developers.openagenda.com/llms-full.txt)

## MCP server[​](#mcp-server "Direct link to MCP server")

OpenAgenda runs an [MCP](https://modelcontextprotocol.io) server at `https://mcp.openagenda.com/mcp`. It is built on the v3 API, which is separate from the v2 API this site documents. A compatible assistant connects with your OpenAgenda account and can do anything that API allows, within what you approve when connecting.

To install in the tools on your computer (Claude Code, Cursor, VS Code…), with Node.js:

```
npx add-mcp https://mcp.openagenda.com/mcp
```

Other clients and how the server works are described on [mcp.openagenda.com](https://mcp.openagenda.com).

The same server also runs on your own machine with the [`@openagenda/mcp`](https://www.npmjs.com/package/@openagenda/mcp) package: it then acts with the rights of the API key you give it.

The v3 API is not stable yet

The v3 API is a draft. Until version `3.0.0` is released, its paths, parameters and response shapes may change or be removed without notice, and the MCP server changes with them. For an integration that must keep working, use the v2 API this site documents.

v3 API documentation: [api.openagenda.com/v3](https://api.openagenda.com/v3)<br /><!-- -->v3 API OpenAPI contract: [openapi.yaml](https://api.openagenda.com/v3/openapi.yaml)

## Claude Code plugin[​](#claude-code-plugin "Direct link to Claude Code plugin")

A [Claude Code](https://docs.claude.com/en/docs/claude-code) plugin marketplace is published at [OpenAgenda/claude-plugins](https://github.com/OpenAgenda/claude-plugins). The `openagenda` plugin guides and simplifies the building of event programme integrations: synchronising a data source (a CKAN portal, a ticketing API, a CSV file…) into one or more agendas.

To install, from Claude Code:

```
/plugin marketplace add OpenAgenda/claude-plugins
/plugin install openagenda
```

The plugin provides:

* the `build-openagenda-sync` skill: a three-step method — analyse the source, model the target agenda schema, set up a stateful synchronisation — with human-review checkpoints, a reference of the pitfalls met on the API, and a project scaffold (write client, sync core, transforms) to copy into each new project;
* the `/openagenda:oa-new-sync` command to start an integration from a source.

Worth reading first: [Preparing a data source](https://developers.openagenda.com/en/en/guides/source-de-donnees.md).
