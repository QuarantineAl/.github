<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/QuarantineAl/.github/main/profile/readme-header-dark.svg">
    <img src="https://raw.githubusercontent.com/QuarantineAl/.github/main/profile/readme-header-light.svg" alt="quarantine" height="56">
  </picture>
</p>

<p align="center">
  <strong>Everything your apps need, on a server you own.</strong><br/>
  Free, open-source software for a Linux server. It gives your apps a secure address, one login and a database, and one web page to manage it all. Our own products run on it.
</p>

<p align="center">
  <a href="https://quarantine.al">Website</a> ·
  <a href="https://github.com/QuarantineAl/platform">Get started</a> ·
  <a href="https://github.com/QuarantineAl/.github/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

<p align="center">
  <a href="https://github.com/QuarantineAl/platform/releases/latest"><img src="https://img.shields.io/github/v/release/QuarantineAl/platform?label=platform&amp;color=555" alt="Latest platform release"></a>
</p>

---

## Quickstart

On a Debian or Ubuntu server with a domain on Cloudflare DNS:

```bash
curl -fsSL https://raw.githubusercontent.com/QuarantineAl/platform/main/install.sh | sudo bash
quarantine init
quarantine start
```

`init` asks for your domain, environment and Cloudflare token. `start` brings everything up and is safe to re-run. See the [platform README](https://github.com/QuarantineAl/platform) for prerequisites and flags.

Setting it up for your own organization, with a private repository and your own dev and prod servers? Follow [Use the platform for your organization](https://github.com/QuarantineAl/platform/blob/main/docs/site/guides/organizations/start.md).

## What's inside

| Layer | Tool | Why |
|---|---|---|
| Orchestration | **Docker Compose v2** | Everything runs on one server, without Kubernetes |
| Reverse proxy | **Traefik v3** | Gives every app its own https:// address |
| Identity & SSO | **Zitadel** + oauth2-proxy | One account opens every app, even apps with no login of their own |
| Database | **PostgreSQL** (shared) | One database server; each app gets its own database |
| File storage | **Garage** (S3-compatible) | Any app gets its own bucket by asking for one |
| Panel | [**panel**](https://github.com/QuarantineAl/panel) | One page for every server: a live map of what runs and what needs attention, turning apps on and off, people and roles, settings and secrets. Every change is a commit you can undo |
| VPN | **WireGuard**, with [**vpn-ui**](https://github.com/QuarantineAl/vpn-ui) | Private access for laptops and phones, switched on per environment |
| Backups | **restic**, via `quarantine backup` | Nightly and encrypted, sent off the server; restore a volume, a database or a single file, checked by a monthly drill. Postgres can also go back to a point in time |
| Notifications | [**notify**](https://github.com/QuarantineAl/notify) (early) | One service for every app: bell, live updates, phone push and email |
| Observability | **SigNoz** + OpenTelemetry | Errors, slow requests and logs in one place, when you switch it on |
| Deployments | **GitHub Actions** on self-hosted runners | Merged code goes live; every pull request can get a temporary copy to test |
| Secrets | **SOPS + age** | Passwords and API keys, saved only in encrypted form |

## Built on quarantine

| Product | What it does |
|---|---|
| **Lazzaretto** | Work with AI coding assistants such as Claude Code from your browser. Not public yet; an iPhone and Android app is being tested |
| **toolkit** | The buttons, icons, colors and maps our web and phone apps share |

## Principles

- **Quick to try.** Three commands on a spare server.
- **Works without much setup.** The defaults are usable as they are. Change them only if you need to.
- **Your data stays with you.** It runs on your servers and sends nothing back to us.
- **The basics come first.** HTTPS, sign-in and a database are on from the first start. Backups and monitoring can be switched on.

## Status

Still early. We already run our own test and live servers on it. If something breaks for you, please open an issue.

## Contributing

Contributions are welcome. Read the [contributing guide](https://github.com/QuarantineAl/.github/blob/main/CONTRIBUTING.md) first.

## License

Open source. See each repository for its license.
