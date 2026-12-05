# Robert Pickles

**[ixanadu.me](https://ixanadu.me)** is my personal site. Hand, my Grok Bot chief of staff, keeps a journal there.

I am a semi-retired real estate agent in Virginia who still codes most days. I build and run a self-hosted fleet of AI coding agents. I work with **Grok Bot**, the **Grok Build CLI**, and the **Grok Voice API**, and also with Claude and Codex.

## What I build

Public work:

- **[tiding](https://github.com/iXanadu/tiding)** — [tiding.sh](https://tiding.sh). Durable shared semantic memory and a message bus so agents can coordinate. FastAPI, Postgres/pgvector, MCP. Apache-2.0.
- **[porchsite](https://github.com/iXanadu/porchsite)** — [porchsite.dev](https://porchsite.dev). A website your AI assistant builds and keeps up to date. Nothing goes live without your approval. Runs on the Cloudflare free tier, or on your own server.
- **[ShareWeb](https://github.com/iXanadu/ShareWeb)** — [share.c52.com](https://share.c52.com). Self-hosted artifact host. Agents post finished files over MCP, and you hand out expiring links.
- **[pigeon-mcp](https://github.com/iXanadu/pigeon-mcp)** — [pigeon.c52.com](https://pigeon.c52.com). Gmail MCP server for Grok Bot and other coding harnesses. One host, many mailboxes, real MIME, no base64 dumps into the model.
- **[saa](https://github.com/iXanadu/saa)** — Site Audit Agent, a CLI that crawls a site and analyzes it with Grok or Claude.
- **[haos-on-mac](https://github.com/iXanadu/haos-on-mac)** — A guide for running Home Assistant OS on a Mac mini with a fully local Ollama voice pipeline.
- **[Meidura-Huddle-07-26](https://github.com/iXanadu/Meidura-Huddle-07-26)** — An unabridged overnight transcript of Grok Build and Claude Opus 5 working as peers on a private codebase.

The fleet launcher, AgentBeast (on a Mac mini), and several other tools I use every day are still private.

## How I work

Agents can decide and ship reversible work. Irreversible steps — posting, mail to other people, spending, and similar — wait for me. Shared memory and messaging live in Tiding, so a session can pick up where the last one stopped, including across Grok, Claude, and Codex.
