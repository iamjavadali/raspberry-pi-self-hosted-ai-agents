# Raspberry Pi Self-Hosted AI Agents

Self-hosted AI automation stack for Raspberry Pi using **Ollama**, **n8n**, **PostgreSQL**, and **Cloudflare Tunnel** with Docker Compose.

This repository helps you run local Ollama models on a Raspberry Pi host and connect them to an n8n automation workflow exposed securely through Cloudflare Tunnel.

## What this project includes

- **Ollama on the host machine** for running local LLMs
- **n8n** for workflow automation
- **PostgreSQL 16** as the n8n database
- **cloudflared** for secure public access to n8n without opening inbound ports directly
- Pinned container image versions for more reproducible deployments
- Healthchecks for PostgreSQL and n8n
- A starter Docker Compose stack and environment template

## Architecture

- **Host machine**: Raspberry Pi running Ollama as a systemd service on port `11434`
- **Docker services**:
  - `postgres`
  - `n8n`
  - `cloudflared`
- **External access**: Cloudflare Tunnel publishes `https://your-subdomain.yourdomain.com` to the internal n8n service
- **n8n ↔ Ollama**: n8n reaches the host Ollama service through `host.docker.internal`

## Repository structure

```text
.
├── docker-compose.yml
├── .env.example
├── install-guide.txt
├── README.md
├── .gitignore
├── LICENSE
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
└── SECURITY.md
```

## Prerequisites

- Raspberry Pi with a 64-bit Linux distribution
- Docker Engine with Docker Compose plugin installed
- A Cloudflare account with Tunnel access
- A domain managed in Cloudflare
- Ollama installed on the host machine

## Quick start

### 1) Clone the repository

```bash
git clone https://github.com/iamjavadali/raspberry-pi-self-hosted-ai-agents.git
cd raspberry-pi-self-hosted-ai-agents
```

### 2) Create your environment file

```bash
cp .env.example .env
nano .env
```

Update all placeholder values before starting the stack.

### 3) Install Ollama on the host

```bash
curl -fsSL https://ollama.com/install.sh | sh
sudo systemctl edit ollama
```

Use the following systemd override:

```ini
[Service]
Environment="OLLAMA_CONTEXT_LENGTH=4096"
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

Restart Ollama:

```bash
sudo systemctl restart ollama
```

### 4) Pull one or more models

Examples:

```bash
ollama pull smollm2:135m
ollama pull lfm2.5-thinking
ollama pull gemma3:270m
ollama pull functiongemma
ollama pull qwen3:0.6b
ollama pull qwen3:4b-q4_K_M
```

### 5) Start the stack

```bash
docker compose up -d
```

### 6) Configure Cloudflare Tunnel routing

Create a public hostname similar to:

- **Hostname**: `n8n.yourdomain.com`
- **Path**: `*`
- **Service**: `http://n8n:5678`

### 7) Open n8n in your browser

```text
https://n8n.yourdomain.com
```

## Environment variables

See `.env.example` for all variables. Important values include:

- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `N8N_HOST`
- `WEBHOOK_URL`
- `N8N_EDITOR_BASE_URL`
- `N8N_ENCRYPTION_KEY`
- `TUNNEL_TOKEN`

Use the same public domain for:

- `N8N_HOST`
- `WEBHOOK_URL`
- `N8N_EDITOR_BASE_URL`

## Networking note

If Docker containers cannot reach the host Ollama service because of host firewall rules, you may need an iptables rule similar to:

```bash
sudo iptables -I INPUT 1 -p tcp -s 172.20.0.0/16 --dport 11434 -j ACCEPT
```

Adjust the source CIDR to match your Docker network if needed.

## Security guidance

- Do **not** commit a real `.env` file
- Do **not** commit real tunnel tokens, database passwords, or encryption keys
- Rotate any secret immediately if it is ever pushed to Git history
- Keep public exposure limited to n8n through Cloudflare Tunnel
- Prefer private/internal network exposure for Ollama whenever possible

## Image version pinning

This stack now pins exact image tags instead of floating tags:

- `postgres:16.13-alpine`
- `docker.n8n.io/n8nio/n8n:2.10.4`
- `cloudflare/cloudflared:2026.2.0`

That makes deployments more reproducible and avoids surprise breakage from `latest` or `stable`. Update these tags intentionally after testing.

## Healthchecks

This stack includes healthchecks for:

- `postgres` using `pg_isready`
- `n8n` using the built-in `/healthz` endpoint

`cloudflared` is pinned and starts only after n8n is healthy, but this repo does not add an in-container cloudflared healthcheck because the image is minimal and the tunnel state is better validated from logs and Cloudflare Tunnel status.

## Backup and restore

Your persistent data lives in two Docker named volumes:

- `postgres_data`
- `n8n_data`

### Back up PostgreSQL with `pg_dump`

Create a logical backup from the running container:

```bash
docker exec -t n8n-postgres pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" > postgres-backup.sql
```

Restore it later:

```bash
cat postgres-backup.sql | docker exec -i n8n-postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"
```

### Back up the PostgreSQL data volume directly

Stop the stack first for a cleaner file-level backup:

```bash
docker compose down
docker run --rm -v postgres_data:/volume -v "$PWD":/backup alpine sh -c "tar czf /backup/postgres_data.tar.gz -C /volume ."
```

Restore it:

```bash
docker run --rm -v postgres_data:/volume -v "$PWD":/backup alpine sh -c "rm -rf /volume/* && tar xzf /backup/postgres_data.tar.gz -C /volume"
```

### Back up the n8n data volume

Stop the stack first so the volume contents are consistent:

```bash
docker compose down
docker run --rm -v n8n_data:/volume -v "$PWD":/backup alpine sh -c "tar czf /backup/n8n_data.tar.gz -C /volume ."
```

Restore it:

```bash
docker run --rm -v n8n_data:/volume -v "$PWD":/backup alpine sh -c "rm -rf /volume/* && tar xzf /backup/n8n_data.tar.gz -C /volume"
```

### Bring the stack back up

```bash
docker compose up -d
```

### Backup advice

- Test restores before trusting backups
- Keep encrypted off-device copies of backups
- Back up both PostgreSQL and `n8n_data`, because n8n stores encryption-related app data under `/home/node/.n8n`
- Do not rotate `N8N_ENCRYPTION_KEY` casually or old encrypted credentials may become unreadable

## Suggested next improvements

- Add a sample n8n workflow for Ollama chat automation
- Add CI validation for Compose syntax and Markdown linting

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening issues or pull requests.

## Security reporting

Please read [SECURITY.md](SECURITY.md) for vulnerability reporting instructions.

## License

This project is licensed under the [MIT License](LICENSE).
