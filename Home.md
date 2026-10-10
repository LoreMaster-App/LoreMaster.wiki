# LoreMaster documentation

Start here, then dive into the architecture decisions.

## Using it

- [Getting started](Getting-started-syncing-a-workspace-to-Confluence) — install, connect, and run your first sync.
- [Choosing what goes where](Choosing-what-goes-where) — send some pages to Pages, some to
  Confluence and some to the wiki, with exclude and include lists.
- [GitHub wiki](Publishing-to-a-GitHub-wiki) — publish the Markdown as the repository's wiki pages, beside
  or instead of a Pages site.
- [Generators](Generators-pages-written-from-your-projects-artifacts) — pages written from your test reports (and later source docs),
  synced like any other page.
- [A documentation agent](A-documentation-agent-that-follows-the-LoreMaster-structure) — create an agent for Claude Code, VS Code or `AGENTS.md` that writes
  docs the way the sync expects.
- [Using the MCP server](Using-the-MCP-server) — let an AI agent learn LoreMaster's nesting rules and
  check its files against them.

## Architecture (the decisions the design rests on)

- [Engine and shells](ADR-One-Go-engine-thin-editor-shells) — one Go sidecar over JSON-RPC,
  thin editor shells, and the alternatives rejected.
- [Confluence editions](Confluence-editions-the-facts-the-design-rests-on) — the verified per-edition API
  facts the client is built on.
- [The MCP server](The-MCP-server) — why it lives in the engine, the six tools,
  and the "one source of truth" invariant.
- [Vertical feature slices](ADR-Vertical-feature-slices-in-Go-and-TypeScript) — how the Go and
  TypeScript code is organised.

## Maintaining it

- [Confluence tenant for recorded fixtures](Confluence-tenant-for-recorded-fixtures) — the
  credentials and setup for recording the #29/#30 fixtures.

See also the project `README.md`, `ROADMAP.md`, and
`CLAUDE.md` at the repository root.
