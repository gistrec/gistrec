## Aleksandr Kovalko

Backend & cloud engineer (C++, Python, Linux), 8+ years of experience.

I build backend services and low-level tools, run my server fleet as code, write MCP servers for ad and business APIs, and look for vulnerabilities in open-source Python packages.

### Security research

- [bug-hunt](https://bug-hunt.gistrec.cloud) — 40 advisories published by maintainers and 16 CVEs, including [modelcontextprotocol/python-sdk](https://github.com/advisories/GHSA-vj7q-gjh5-988w), [pdm](https://github.com/advisories/GHSA-fv38-chg5-6pg2) and [lxml_html_clean](https://github.com/advisories/GHSA-vfhw-gfwp-vxfj). Found with my harness of LLM agents: each finding is reproduced in an isolated container and reviewed by a second model before I file it.

### Infrastructure

- [infra](https://github.com/gistrec-cloud/infra) — my server fleet as code. Ansible: SSH hardening, nftables + fail2ban, nginx + Let's Encrypt, WireGuard mesh, MySQL with GTID replication, Netdata. Terraform: Cloudflare and Gcore DNS, AWS Lambda, Hetzner, Timeweb, Confluent Cloud Kafka, Yandex Cloud.
- [hindsight](https://github.com/gistrec-cloud/hindsight) — self-hosted agent memory on single-node k3s: Postgres with pgvector, ONNX embedding models, nightly backups.
- [embedder](https://github.com/gistrec-cloud/embedder) — shared RAG stack for my projects: text embeddings over HTTP on fastembed (ONNX Runtime, no torch) and a self-hosted Qdrant vector database.
- API relays on AWS Lambda for servers in regions where the APIs are blocked: [OpenAI](https://github.com/gistrec-cloud/openai-relay), [Anthropic](https://github.com/gistrec-cloud/anthropic-relay), [Telegram](https://github.com/gistrec-cloud/telegram-relay), [GitHub](https://github.com/gistrec-cloud/github-relay).
- [nginx-scanner-trap](https://github.com/gistrec/nginx-scanner-trap) — turns an nginx box into a honeypot: the first probe of `/.env` or `/.git` gets the scanner banned on all ports via fail2ban + nftables.

### MCP servers

- [Ask Ads](https://github.com/askads) — MCP servers for [Yandex Direct](https://github.com/askads/mcp-yandex-direct), [VK Ads](https://github.com/askads/mcp-vk-ads), [Yandex Metrica](https://github.com/askads/mcp-yandex-metrica), [Yandex Wordstat](https://github.com/askads/mcp-yandex-wordstat) and [Yandex Webmaster](https://github.com/askads/mcp-yandex-webmaster). TypeScript, published to npm and the MCP Registry, 8k+ npm downloads a month.
- [A1-x-Tech](https://github.com/A1-x-Tech) — 24 more MCP servers: Google Workspace, Business Profile, Merchant Center, Tag Manager and Search Console, Yandex Delivery, Yango, Avito Ads, Shopify.
- [mcp-mysql-client](https://github.com/gistrec/mcp-mysql-client) — MCP server for one MySQL or MariaDB database: schema inspection, read-only queries, EXPLAIN plans and opt-in guarded writes.

### Systems & tools

- [filecast](https://github.com/gistrec/filecast) — file transfer over LAN via UDP broadcast with packet-loss recovery (C++, Linux/macOS/Windows). Installable via [Homebrew](https://github.com/gistrec/homebrew-filecast).
- [geo-utils-cpp](https://github.com/gistrec/geo-utils-cpp) — header-only C++17 library for lat/lng geometry: distance, bearing, area, point-in-polygon. Packaged for [vcpkg](https://github.com/microsoft/vcpkg/tree/master/ports/geo-utils-cpp) and [xmake](https://github.com/xmake-io/xmake-repo/tree/master/packages/g/geo-utils-cpp).
- [market-data-collector](https://github.com/gistrec/market-data-collector) — Binance and Kraken trade streams into Apache Kafka (Confluent Cloud), archived in ClickHouse.
- [C-P2P-Chat](https://github.com/gistrec/C-P2P-Chat) — decentralized P2P chat in pure C: UDP, non-blocking I/O, peer auto-discovery, ncurses TUI.
- [RakLib-Proxy](https://github.com/gistrec/RakLib-Proxy) — proxying UDP packets inside a Linux kernel module.
- [maxkit](https://github.com/gistrec/maxkit) — maintained fork of the archived aiomax framework for the Max Bot API, published on [PyPI](https://pypi.org/project/maxkit/).

### Open source contributions

- [xmake-repo on Repology](https://repology.org/repository/xrepo) — wrote the package index generator for xmake-repo and the [Repology parser](https://github.com/repology/repology-updater/pull/1594) for it.

### Side projects

- [trade-lab](https://trade-lab.gistrec.cloud) — Python research framework for backtesting and paper-trading market strategies ([source](https://github.com/gistrec/trade-lab)).
- [askads.ru](https://askads.ru) — AI assistant for ad accounts: connects to Yandex Direct and VK Ads and answers questions about campaigns in plain language.
- [vkadstool.ru](https://vkadstool.ru) — SaaS that automates VK Ads: monitors campaigns, pauses underperforming ones, and sends Telegram alerts.
- [clear-transcript-bot.ru](https://clear-transcript-bot.ru) — Telegram & Max bot for audio/video transcription with summaries and long-file support.

### Toolbox

C++17, C, Python, TypeScript, Bash, Linux, nginx, nftables and fail2ban, WireGuard, Netdata, Ansible, Terraform, Docker, k3s, AWS, MySQL, PostgreSQL and pgvector, Qdrant, ClickHouse, Kafka
