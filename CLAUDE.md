# Ol1nSuperApp

## Účel
Osobní „super-appka“ pro domácí NAS: Flutter klient (`superol1n_app/`) a Go brána (`superol1n/`), která pod jedním API skládá AI chat, Sonarr, Radarr, SABnzbd a události (WebSocket). Vedle je samostatná služba `ol1n-vault/`: UseNet archiv s krypto platbami (NOWPayments). Plány: `Prompts/01-PLAN-SUPEROL1N.md`, `Prompts/02-PLAN-VAULT.md`.

## Build a test
```
cd superol1n_app && flutter pub get && flutter analyze --no-fatal-infos && flutter test   # gate = CI
cd superol1n && make build        # go build ./cmd/server; make build-nas = linux/amd64
cd ol1n-vault && make build       # make test, make vet; build-nas bez CGO
```
CI (`.github/workflows/ci.yml`) staví jen appku (analyze, test, Android debug APK, iOS bez podpisu); Go služby CI netestuje. Release workflows na tag `v*`.
Konfigurace brány: `cp superol1n/config.yaml.example superol1n/config.yaml` (gitignorované, skutečné hodnoty jen tam); vault čte `.env` podle `ol1n-vault/.env.example`.

## Mapa
- `superol1n/cmd/server` — vstup; `internal/gateway` (server, router, middleware auth/cors/logger); `internal/module` (rozhraní modulu, každý modul se připojí pod `/api/<prefix>/`)
- `superol1n/internal/modules/` — `ai` (LLM klient), `sonarr`, `radarr`, `sabnzbd`, `events` (hub pro `/ws/events`); `db/sqlite.go`; `systemd/` unit pro NAS
- `superol1n_app/lib/` — `core/` (api_client, config, websocket, settings), `modules/` (`ai`, `media`, `downloads`, `events`; jeden adresář na funkci), `shared/`; stav přes `provider`, navigace `go_router`, HTTP `dio`
- `ol1n-vault/` — chi router, `internal/nntp` (klient, yEnc, NZB), `payment` (NOWPayments + webhook), `jobs` (upload/download worker), `sse`, `db` (SQLite, migrace); vlastní `CLAUDE.md` s kritickými pravidly (HMAC webhooků, idempotence)
- `Prompts/` — plány; `.github/workflows/` — CI a release (z Distribution)

## Invarianty
- Konfigurace a klíče jen v gitignorovaných souborech; do repa patří jen `*.example`.
- Modul brány se přidává implementací `module.Module` a registrací v `cmd/server/main.go`.
- Vault: webhook `/upload/payment-confirm` je veřejný, ostatní endpointy chrání `X-Vault-Key`; podrobnosti v `ol1n-vault/CLAUDE.md`.
- Plán je širší než kód: appka nemá obrazovku pro vault a brána nemá modul Plex.

## Odchylky
- Go modul brány se jmenuje `github.com/ol1ne/superol1n` (ne `lioilsources`); je to jen název modulu.

## Kam dál
- Stav a pořadí práce: `Prompts/01-PLAN-SUPEROL1N.md` (brána, moduly), `Prompts/02-PLAN-VAULT.md` (vault, §11 pořadí implementace)
- Vydání appky: skill `release-flutter`
