# Changelog

Notable changes to the tnfy.link frontend, newest first. Version headings correspond to the project's git tags; `[Unreleased]` covers changes made since the latest tag.

## [Unreleased]

### Maintenance

- Upgraded `github.com/klauspost/compress` to 1.20.5.

## [0.3.6] - 2026-07-09

### Maintenance

- Upgraded `github.com/gofiber/fiber/v2` to 2.52.14 and `golang.org/x/net` to 0.55.0.

## [0.3.5] - 2026-05-07

### Maintenance

- Upgraded `github.com/gofiber/fiber/v2` to 2.52.13.

## [0.3.4] - 2026-02-25

### Maintenance

- Upgraded `github.com/gofiber/fiber/v2` to 2.52.12.

## [0.3.3] - 2026-02-10

### Maintenance

- Upgraded `github.com/gofiber/fiber/v2` to 2.52.11.

## [0.3.2] - 2026-01-06

### Maintenance

- Pinned the Alpine base image to 3.22.2 for container builds.
- Updated lint configuration and GitHub Actions.

## [0.3.1] - 2025-11-20

### New Features

- **Request validation** — `POST /api/links` now validates that `targetUrl` is a required HTTP(S) URL and returns a 400 with an error message when invalid.

### Maintenance

- Upgraded the Go version used in Docker builds.
- Upgraded `golang.org/x/crypto`, `golang.org/x/net`, `github.com/gofiber/fiber/v2`, and `github.com/redis/go-redis/v9`.
- Refreshed Makefile and CI/CD workflows.

## [0.3.0] - 2025-03-06

### New Features

- **Local shorten API** — added `POST /api/links` so the UI can create links through this service instead of calling the backend directly.

## [0.2.3] - 2025-03-04

### New Features

- **Expiry display** — the result card now shows when the shortened link is valid until.

## [0.2.2] - 2025-01-16

### New Features

- **Activity indicator** — the shorten button shows a loading spinner while a request is in flight.

## [0.2.1] - 2025-01-15

### Bug Fixes

- Fixed cache key corruption when a link ID was stored and read concurrently — the ID is copied before it is passed to the cache.

## [0.2.0] - 2025-01-12

### New Features

- **Local link cache** — resolved links are cached in memory until their expiry so repeat redirects do not hit the backend on every request.

### Maintenance

- Upgraded `golang.org/x/net`.
- Verified the deploy webhook exists at the workflow level before running it.

## [0.1.0] - 2024-12-20

### New Features

- **Initial release** — web UI for shortening URLs, `GET /:id` redirect endpoint, error page with shared layout, favicon handling, all-catch 404, and GitHub Actions CI.
