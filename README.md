## Aleksandr Kovalko

Backend & cloud engineer (C++, Python, Linux), 8+ years of experience.

### Security research

- [bug-hunt](https://bug-hunt.gistrec.cloud) — 40 advisories published by maintainers and 16 CVEs, including [modelcontextprotocol/python-sdk](https://github.com/advisories/GHSA-vj7q-gjh5-988w), [pdm](https://github.com/advisories/GHSA-fv38-chg5-6pg2) and [lxml_html_clean](https://github.com/advisories/GHSA-vfhw-gfwp-vxfj). Found with my harness of LLM agents: each finding is reproduced in an isolated container and reviewed by a second model before I file it.

### Infrastructure

- [infra](https://github.com/gistrec-cloud/infra) — my server fleet as code: Ansible and Terraform across Hetzner, AWS, Cloudflare and Yandex Cloud, WireGuard mesh, MySQL replication.
- [hindsight](https://github.com/gistrec-cloud/hindsight) — self-hosted agent memory on single-node k3s: Postgres with pgvector, ONNX embedding models, nightly backups.
- [embedder](https://github.com/gistrec-cloud/embedder) — shared RAG stack for my projects: text embeddings over HTTP on fastembed (ONNX Runtime, no torch) and a self-hosted Qdrant vector database.
- API relays on AWS Lambda for servers in regions where the APIs are blocked: [OpenAI](https://github.com/gistrec-cloud/openai-relay), [Anthropic](https://github.com/gistrec-cloud/anthropic-relay), [Telegram](https://github.com/gistrec-cloud/telegram-relay), [GitHub](https://github.com/gistrec-cloud/github-relay).

### MCP servers

- [Ask Ads](https://github.com/askads) — MCP servers for Yandex Direct, VK Ads, Yandex Metrica, Wordstat and Webmaster. TypeScript, published to npm and the MCP Registry, 8k+ npm downloads a month.
- [A1-x-Tech](https://github.com/A1-x-Tech) — 24 more MCP servers: Google Workspace, Search Console, Merchant Center, Tag Manager, Yandex Delivery, Avito Ads, Shopify.

### Systems & tools

- [filecast](https://github.com/gistrec/filecast) — file transfer over LAN via UDP broadcast with packet-loss recovery (C++, Linux/macOS/Windows), installable via [Homebrew](https://github.com/gistrec/homebrew-filecast).
- [geo-utils-cpp](https://github.com/gistrec/geo-utils-cpp) — header-only C++17 library for lat/lng geometry, packaged for [vcpkg](https://github.com/microsoft/vcpkg/tree/master/ports/geo-utils-cpp) and [xmake](https://github.com/xmake-io/xmake-repo/tree/master/packages/g/geo-utils-cpp).
- [xmake-repo on Repology](https://repology.org/repository/xrepo) — wrote the package index generator for xmake-repo and the [Repology parser](https://github.com/repology/repology-updater/pull/1594) for it.

### Side projects

- [askads.ru](https://askads.ru) — AI assistant for ad accounts: answers questions about Yandex Direct and VK Ads campaigns in plain language.
- [vkadstool.ru](https://vkadstool.ru) — SaaS that automates VK Ads: monitors campaigns, pauses underperforming ones, sends Telegram alerts.
- [clear-transcript-bot.ru](https://clear-transcript-bot.ru) — Telegram & Max bot for audio/video transcription with summaries.

### Toolbox

C++, Python, TypeScript, Linux, Ansible, Terraform, Docker, k3s, AWS, MySQL, PostgreSQL and pgvector, Qdrant, ClickHouse, Kafka
