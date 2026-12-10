# vault

Installs HashiCorp Vault as a single-node server with integrated (raft) storage on
Debian / Raspberry Pi OS (64-bit kernel). Only `ansible.builtin` modules — no collections.

- Binary from releases.hashicorp.com, SHA256-verified, kept per version in `/opt/vault/dist/<ver>/`
- `/usr/local/bin/vault` symlinks the active version → change `vault_version` to upgrade
- TLS: `selfsigned` (default), `provided` (mkcert / FreeIPA PEMs), or `none`
- Hardened systemd unit (based on HashiCorp's), health check at the end

## Key variables

| Variable | Default | Notes |
|---|---|---|
| `vault_version` | `2.2.2` | |
| `vault_fqdn` | `ansible_fqdn` | Set per host; used for api_addr and cert CN |
| `vault_tls_source` | `selfsigned` | `selfsigned` / `provided` / `none` |
| `vault_tls_cert` / `vault_tls_key` / `vault_tls_ca` | `""` | PEM content when `provided` |
| `vault_tls_extra_sans` | `[]` | Extra SANs for the self-signed cert |
| `vault_disable_mlock` | `true` | Recommended for raft |
| `vault_download_base_url` | HashiCorp releases | Override for a local mirror |

See `defaults/main.yml` for the rest.

## Behaviour on change

- Cert changes → `systemctl reload vault` (SIGHUP, stays unsealed)
- Config / unit / version changes → restart → **Vault comes back sealed** (unseal again)

## After the first run (on the host)

```bash
vault operator init -key-shares=3 -key-threshold=2   # save keys + root token offline
vault operator unseal   # x2
vault status
```
