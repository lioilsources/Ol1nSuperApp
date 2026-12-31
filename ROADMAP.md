# ROADMAP — Ol1nSuperApp

Flutter super-appka (`superol1n_app`) + Go brána (`superol1n`: AI, Sonarr, Radarr, SABnzbd, události) + UseNet archiv `ol1n-vault` s krypto platbami.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: spí (rozestavěné)
- Poslední commit 2026-11-22
- Sdílené balíčky: žádné; chybí Ol1n Pass, telemetrie, žádost o hodnocení

## Zbývá

- [ ] Brána: modul Plex chybí (plán počítá s `/api/plex/*`) (`Prompts/01-PLAN-SUPEROL1N.md`)
- [ ] Brána: poslední práce „ollama → nim“ byla WIP, ověřit konfiguraci AI modulu (`git log`: 2026-07-03 „wip ollama->nim“) (neověřeno)
- [ ] Vault: Flutter integrace (obrazovka nahrání/stažení, platba) není v appce (`Prompts/02-PLAN-VAULT.md` §9)
- [ ] Vault: blockchain notarizace je jen stub; nasazení na NAS a Caddy/Cloudflare Tunnel (`Prompts/02-PLAN-VAULT.md` §8, §10) (neověřeno)
- [ ] CI netestuje Go služby (jen Flutter); doplnit `go vet`/`go test` (`.github/workflows/ci.yml`)
- [ ] Appka je v1.0.0+1 bez vlastního README (zůstal šablonový text Flutteru)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
