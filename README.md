# SearXNG Search Hub (searxng-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for SearXNG.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream SearXNG
  `/healthz` endpoint (default `http://127.0.0.1:8080`).
- **Webhook bridge**: `POST /v2/proxy/searxng-sso/api/webhook` normalizes SearXNG audit/search
  event payloads (`type`/`action` or `event` strings; `search`/`data` blocks or flat fields):
  - searches: `search-query` (low), `search-error` (high)
  - engines: `engine-error` (high), `engine-event` (medium)
  - security: `rate-limit` (medium), `bot-detected` (medium), `admin-login-failed` (high), `admin-login` (low)
  - config: `config-changed` (medium), generic `error` (high)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=searxng-sso --name="SearXNG Search Hub" \
  --adapter=searxng --upstream=http://127.0.0.1:8080 \
  --repo=https://github.com/yv-meng/searxng-sso --version=1.0.0
python3 test_deb_local.py searxng-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/searxng-sso.sock` | TOS platform proxy |
| `/usr/local/searxng-sso/data`, `logs` | config + audit logs |
| system user/group `searxng-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
