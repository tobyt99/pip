# Pip

Pip is my personal AI agent, built on [n8n's open-source Nod](https://github.com/n8n-io/nod) rather than from scratch.

- **Runs on** a 2018 Mac mini with Ubuntu, at home.
- **Talks to me** over Telegram.
- **Has its own identity:** its own Gmail account and its own phone for SMS.
- **Routes through n8n**, so inputs like SMS pass through my own n8n layer and I can swap the agent later.

The rule I'm following: use what Nod already offers (memory, skills, connectors, Vault, rules) before changing any code, and never fork.

See the [build log](build-log/index.md) for progress.

TODO: add a short "why" paragraph in my own words.
