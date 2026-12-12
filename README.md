# tnfy.link Frontend

[![GitHub license](https://img.shields.io/github/license/tnfy-link/frontend)](https://github.com/tnfy-link/frontend/blob/master/LICENSE)
[![Go Version](https://img.shields.io/github/go-mod/go-version/tnfy-link/frontend)](https://github.com/tnfy-link/frontend)
[![Docker Image](https://img.shields.io/badge/docker-ghcr.io-blue)](https://github.com/tnfy-link/frontend/pkgs/container/frontend)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Ftnfy.link)](https://tnfy.link)

- [tnfy.link Frontend](#tnfylink-frontend)
  - [About The Project](#about-the-project)
  - [Features](#features)
  - [Tech Stack](#tech-stack)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Using the Pre-built Docker Image](#using-the-pre-built-docker-image)
    - [Using a Pre-built Binary](#using-a-pre-built-binary)
    - [Building from Source](#building-from-source)
  - [Usage](#usage)
    - [Web UI](#web-ui)
    - [Shorten API](#shorten-api)
    - [Redirects](#redirects)
  - [Configuration](#configuration)
  - [Contributing](#contributing)
  - [License](#license)
  - [Contact](#contact)
  - [Acknowledgments](#acknowledgments)

## About The Project

tnfy.link is a URL shortener service. This repository holds the Go frontend: the web UI where users shorten links, the public redirect endpoint, and a small internal API that the UI uses to create links via the [tnfy-link/backend](https://github.com/tnfy-link/backend) service.

It is intended for operators running the full tnfy.link stack (this frontend plus the backend and Redis) and for local development against those services. Configuration is read from environment variables or a `.env` file and ships with a Docker Compose setup for local use.

## Features

- **Web UI** — shorten URLs from a single-page form with copy-to-clipboard and link expiry display
- **Public redirects** — serve `GET /:id` with a temporary redirect to the target URL
- **Internal shorten API** — `POST /api/links` proxies link creation to the backend
- **Link cache** — in-memory TTL cache of link lookups to cut backend round-trips on redirects
- **Redirect statistics** — enqueue redirect events (with validated UTM labels) onto a Redis queue for the backend to process
- **Client-side rate limit** — one shortened link per second in the UI
- **Embedded assets** — templates and static files compiled into the binary
- **Structured logging** — JSON logging with Zap, plus development logging via `DEBUG`
- **Dependency injection** — component wiring with Uber fx
- **Docker support** — local builds and published images on GHCR

## Tech Stack

- **Language**: Go 1.26+
- **Web Framework**: [Fiber v2](https://github.com/gofiber/fiber)
- **Views**: [Fiber HTML engine](https://github.com/gofiber/template) with embedded templates
- **Backend client**: [tnfy-link/client-go](https://github.com/tnfy-link/client-go)
- **Queue**: [Redis](https://redis.io/) via [go-redis](https://github.com/redis/go-redis)
- **Caching**: [ttlcache](https://github.com/jellydator/ttlcache)
- **Logging**: [Uber Zap](https://github.com/uber-go/zap)
- **Dependency Injection**: [Uber fx](https://github.com/uber-go/fx)
- **Containerization**: Docker

## Getting Started

### Prerequisites

- Docker and Docker Compose (pre-built image only)
- Redis server (for redirect statistics queue)
- The tnfy-link backend reachable at `LINKS__URL` (for shortening)
- Go 1.26 or later (source build only)
- `golangci-lint` (source build only; required by `make all`)

### Using the Pre-built Docker Image

Published images are available at `ghcr.io/tnfy-link/frontend` with a `latest` tag. The image expects Redis and the backend to be reachable; start them first, then:

```bash
docker network create tnfy
docker run -d --name tnfy-redis --network tnfy redis:7
docker run -d --name tnfy-backend --network tnfy -p 3000:3000 \
  -e HTTP__ADDRESS=:3000 \
  -e STORAGE__URL=redis://tnfy-redis:6379/0 \
  ghcr.io/tnfy-link/backend:latest
docker run -d --name tnfy-frontend --network tnfy -p 3001:3000 \
  -e HTTP__ADDRESS=:3000 \
  -e HTTP__PROXY_HEADER=X-Forwarded-For \
  -e HTTP__PROXIES=127.0.0.1 \
  -e QUEUE__URL=redis://tnfy-redis:6379/0 \
  -e LINKS__URL=http://tnfy-backend:3000/api/ \
  ghcr.io/tnfy-link/frontend:latest
```

The repository's `compose.yaml` builds and runs the frontend alone (exposed on port `3001`); Redis and the backend must already be available at the configured URLs.

### Using a Pre-built Binary

Each tagged release publishes archives for Linux, macOS, and Windows on the [Releases page](https://github.com/tnfy-link/frontend/releases). Download the archive for your platform, extract the `frontend` binary, and run it:

```bash
# Example for Linux x86_64
curl -sSLO https://github.com/tnfy-link/frontend/releases/latest/download/frontend_Linux_x86_64.tar.gz
tar -xzf frontend_Linux_x86_64.tar.gz
chmod +x frontend
./frontend
```

Redis must be reachable at `QUEUE__URL` and the backend at `LINKS__URL` (see [Configuration](#configuration)).

### Building from Source

Requires Go 1.26 or later, a reachable Redis server, and `golangci-lint` for `make all`:

```bash
git clone https://github.com/tnfy-link/frontend.git
cd frontend
go mod download
cp .env.example .env
# Edit .env with your configuration
go run main.go
```

To build a container image locally instead, run `docker compose up --build -d` from the cloned repository.

## Usage

### Web UI

Open the server root (`/`) in a browser, enter a URL, and submit. The UI calls `POST /api/links`, shows the shortened URL with its expiry, and offers a copy button. The form allows one request per second.

### Shorten API

```http
POST /api/links
Content-Type: application/json

{
  "targetUrl": "https://docs.example.com"
}
```

Response:

```json
{
  "url": "https://tnfy.link/3uqH4m",
  "validUntil": "2026-12-20T12:53:12.76979501Z"
}
```

`targetUrl` must be a valid HTTP(S) URL. The short ID and expiry come from the backend; this service does not generate them itself.

### Redirects

```http
GET /3uqH4m
```

Responds with `307 Temporary Redirect` to the stored target. Lookups use a local TTL cache; each redirect also enqueues a statistics event (link ID plus optional `utm_source`, `utm_medium`, `utm_campaign` labels) on the Redis queue for the backend to consume. Unknown or expired IDs return a 404 page.

## Configuration

Configuration is read from environment variables, or from a `.env` file in the working directory. All variables have working local defaults; set the ones below when Redis or the backend are not on localhost. See [.env.example](.env.example) for the full reference (listen address, proxy settings, timeout, `DEBUG`).

| Variable     | Description                                               | Default                      |
| ------------ | --------------------------------------------------------- | ---------------------------- |
| `QUEUE__URL` | Redis connection URL for the redirect statistics queue    | `redis://localhost:6379/0`   |
| `LINKS__URL` | Backend API base URL used to create and resolve links     | `http://localhost:3000/api/` |

`LINKS__URL` must point at the backend's `/api/` base (for example `http://localhost:3000/api/` or `https://api.tnfy.link/api/`). `QUEUE__URL` must point at the same Redis instance the backend uses for statistics.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Run `make all` to format, lint, test, and benchmark the project before submitting; this requires `golangci-lint` to be installed.

## License

This project is licensed under the Apache 2.0 License - see the [LICENSE](LICENSE) file for details.

## Contact

- Support: support@tnfy.link
- Repository: https://github.com/tnfy-link/frontend
- Website: https://tnfy.link

## Acknowledgments

- [Fiber](https://github.com/gofiber/fiber), [Uber fx](https://github.com/uber-go/fx), and [Uber Zap](https://github.com/uber-go/zap)
- [Redis](https://redis.io/) and [go-redis](https://github.com/redis/go-redis)
- [tnfy-link/backend](https://github.com/tnfy-link/backend) and [tnfy-link/client-go](https://github.com/tnfy-link/client-go)
