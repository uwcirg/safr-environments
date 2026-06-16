# Development Configuration

Sets up a development SAFR deployment (Aidbox FHIR server) with Traefik ingress.

## Prerequisites

- Docker Compose
- External [Traefik](https://traefik.io/) reverse proxy on Docker network `external_web`

## Setup

Copy the default env files:

    cp default.env .env
    cp aidbox.env.default aidbox.env

Modify `.env` and set `BASE_DOMAIN` (required). Lines that are not commented-out are required; commented lines are optional.

Set `BOX_LICENSE` in `aidbox.env` (required for Aidbox). See [Aidbox licensing](https://docs.aidbox.app/overview/editions-and-pricing#text-aidbox-licenses).

Default Aidbox admin password is `admin` (override with `BOX_ADMIN_PASSWORD` in `.env`).

## Deploy

To pull the latest configured docker images and re-deploy services as necessary:

    docker compose pull && docker compose up --detach

## Services

| Service | URL | Notes |
|---------|-----|-------|
| Aidbox | `https://aidbox.${BASE_DOMAIN}` | FHIR server and admin UI |
| PostgreSQL | internal only | Database for Aidbox (`aidbox` database) |

## Verify

    docker compose config   # should list only aidbox and db
    curl -f https://aidbox.${BASE_DOMAIN}/health
