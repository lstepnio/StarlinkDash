# StarlinkDash

Apparently having internet in the woods wasn't enough. I wanted to know why the movie stopped.

Did the dish lose sight of the sky? Did the router switch to the backup connection? Was Plex busy transcoding? I built StarlinkDash so I could check all three without opening three different dashboards.

## What you can see

Start with the dish. StarlinkDash plots latency, packet loss, and throughput, keeps an outage history, and shows where the dish sees obstructions. Everything else is optional.

| Connect | What it adds |
| --- | --- |
| EdgeRouter Lite over SNMP | Which WAN is active, interface status, and when the router failed over |
| Speedtest Tracker | Speed test history alongside live traffic |
| Uptime Kuma | Which of your monitored services went down |
| Tautulli | Active Plex streams, transcodes, and an [estimate of stream health](STREAM_HEALTH.md) |

The stream score is an estimate based on what Plex and Tautulli report. Only the person on the couch knows for sure whether the movie froze.

## Quick Start

You'll need Docker Compose and a host that can reach the dish. The default Starlink address is `192.168.100.1:9200`.

```sh
cp .env.example .env
docker compose up --build
```

Open [the dashboard](http://localhost:8088) and give it a few polling cycles. If the dish is somewhere else on your network, set `STARLINK_TARGET` in `.env` and run `docker compose up` again. Leave the optional services blank until you need them.

[First run](QUICKSTART.md) · [Troubleshooting](TROUBLESHOOTING.md) · [Deployment](DEPLOYMENT.md)

## Architecture

A FastAPI service polls the dish over gRPC, stores history in SQLite, and streams updates over a WebSocket to a React dashboard. The same container serves the built frontend. Docker Compose keeps the database in a named volume.

[Architecture](ARCHITECTURE.md) · [Configuration](CONFIGURATION.md) · [Example environment](.env.example)

## Configuration

| Integration | Variables |
| --- | --- |
| Dish and storage | `STARLINK_TARGET`, `DB_PATH` |
| Router | `ROUTER_TARGET`, `ROUTER_COMMUNITY`, `ROUTER_LAN_IFACE`, `ROUTER_WAN_IFACE`, `ROUTER_WAN2_IFACE` |
| Speedtest Tracker | `SPEEDTEST_URL`, `SPEEDTEST_API_TOKEN` |
| Uptime Kuma | `UPTIME_KUMA_URL`, `UPTIME_KUMA_API_KEY` |
| Tautulli | `TAUTULLI_URL`, `TAUTULLI_API_KEY` |

Leave `ROUTER_TARGET` and `ROUTER_COMMUNITY` empty to disable router polling. For logging, retention, polling intervals, and `CORS_ALLOWED_ORIGINS`, check the [configuration reference](CONFIGURATION.md). If you use Compose, make sure the [service environment](docker-compose.yml) passes through any extra variables you set.

## Deployment

You can build locally with Compose or use the image published to GHCR. The app exposes `/healthz`, `/readyz`, and `/api/health`. See the [deployment guide](DEPLOYMENT.md) for details.

## Security Notes

Keep `.env`, SNMP community strings, and API tokens out of Git. Rotate any credentials you've shared accidentally. If a reverse proxy needs cross-origin access, set `CORS_ALLOWED_ORIGINS` explicitly. See the [security notes](SECURITY.md).

## Project Status

StarlinkDash is in early public beta. The [release checklist](RELEASE_READINESS.md) tracks known limitations and remaining work.

## Contributing

See [Contributing](CONTRIBUTING.md) for the local development setup and pull request workflow.
