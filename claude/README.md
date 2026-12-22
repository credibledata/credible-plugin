# Credible plugin for Claude

Search your [Credible](https://credibledata.com) semantic models and run governed Malloy queries on your data, from Claude.

The plugin bundles:

- The Credible **MCP server** at `https://mcp.credibledata.com/global/`, with the `get_context`, `execute_query` and `search_malloy_docs` tools. Every tool is read-only.
- **Skills** that teach Claude the analysis workflow, Malloy query patterns and chart selection.

You need a Credible account with access to at least one published package. The first time you use the plugin, Claude asks you to sign in to Credible. Queries run with your own Credible permissions.

## Install

In Claude Code:

```
/plugin marketplace add credibledata/credible-plugin
/plugin install credible@credible
```

In Cowork or Claude Desktop, upload `credible.zip` from the [latest release](https://github.com/credibledata/credible-plugin/releases/latest) under *Plugins → Upload plugin*.

## More

- Full instructions and example prompts: <https://github.com/credibledata/credible-plugin>
- Docs: <https://www.credibledata.com/docs>
- Support: support@credibledata.com
- Privacy: [PRIVACY.md](./PRIVACY.md)
- License: [LICENSE](./LICENSE)
