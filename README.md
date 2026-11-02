## 👋 Welcome to Model Runner 🚀

Run and serve AI models locally through an OpenAI compatible API

## 📋 Description

Docker Model Runner is the model serving component of Docker's AI tooling. It
downloads models on demand, keeps them on disk, and exposes an inference API
that is compatible with the OpenAI and Ollama client libraries. This stack runs
the standalone `docker/model-runner` server so models can be served from a
plain Docker host, without Docker Desktop.

The server listens on `8080` inside the container. Models persist in the
`./volumes/data/models` bind mount, so they survive container restarts and
image upgrades.

## 🚀 Services

- **app**: docker/model-runner:latest

## 📦 Installation

### Option 1: Quick Install
```bash
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/model-runner/main/docker-compose.yaml" -o compose.yml
```

### Option 2: Git Clone
```bash
git clone "https://github.com/composemgr/model-runner" ~/.local/srv/docker/model-runner
cd ~/.local/srv/docker/model-runner
cp default.env .env
docker compose --env-file .env up -d
```

### Option 3: Using composemgr
```bash
composemgr install model-runner
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
MODEL_RUNNER_DISABLE_METRICS=0
NGC_API_KEY=replace-with-your-ngc-api-key
```

See `docker-compose.yaml` for complete list of configurable options.

### Environment Files

`default.env.sample` holds the full set of variables and is copied to `.env`
before starting the stack:

```bash
cp default.env .env
docker compose --env-file .env up -d
```

`app.env.sample` holds the app-specific overrides and is copied to `app.env`:

```bash
cp app.env.sample app.env
```

`composemgr up` applies `app.env` and `default.env` automatically. Raw
`docker compose` commands need `--env-file .env` to pick up the same values.

### Reverse Proxy

Three standalone compose files ship in this repo:

| File | Use |
|------|-----|
| `docker-compose.yaml` | Default, published on `172.17.0.1:64258` |
| `docker-compose.traefik.yaml` | Behind an existing external `traefik` network |
| `docker-compose.tunnel.yaml` | Behind an existing external `cloudflare` tunnel network |

```bash
docker compose -f docker-compose.traefik.yaml --env-file .env up -d
```

## 🌐 Access

- **Web UI**: http://172.17.0.1:64258

### API

The server speaks the OpenAI compatible REST API, so any client that targets
`http://172.17.0.1:64258/v1` works against it:

```bash
curl http://172.17.0.1:64258/v1/models
```

```bash
curl http://172.17.0.1:64258/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "ai/smollm2", "messages": [{"role": "user", "content": "hi"}]}'
```

Pull a model before first use, then it is served from local disk:

```bash
docker exec model-runner-app /app/model-runner pull ai/smollm2
```

A Prometheus exporter is served on `/metrics` unless `DISABLE_METRICS` is set.

Non-HTTP protocol ports are published identically in all three compose variants, because they cannot be proxied over HTTP: `12434` (model API).

## 📂 Volumes

- `./volumes/data/models` - Downloaded model weights
- `./volumes/cache/nim` - NVIDIA NIM container cache

The container is given 16 GB of shared memory because NIM inference workloads
need more than the default 64 MB.

## 🔐 Security

- Change all default passwords before deploying to production
- Use strong secrets for all authentication tokens
- Set `NGC_API_KEY` only if you pull NVIDIA NIM models, and prefer `app.env`
  so the credential stays out of `default.env`
- Model Runner has no built-in authentication, so keep it behind the reverse
  proxy variants or bind it to the Docker host address only, as the default
  compose file does
