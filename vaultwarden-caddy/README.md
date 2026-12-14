# Vaultwarden + Caddy (HTTPS local) sur TrueNAS

[English below](#english)

Gestionnaire de mots de passe Vaultwarden, servi en HTTPS sur ton réseau local par Caddy (certificat interne).

## Avant d'installer

1. Crée le dataset `tank/vaultwarden` (préréglage **Apps**).
2. Dans [compose.yaml](compose.yaml), adapte :
   - `truenas.local` : le nom de ton NAS (à deux endroits : `DOMAIN` et le Caddyfile) ;
   - `TZ` : ton fuseau horaire ;
   - `/mnt/tank/...` : si ton pool ne s'appelle pas `tank`.

## Installation

TrueNAS : **Apps > Discover Apps > ⋮ > Install via YAML**, colle le contenu de `compose.yaml`.

Ouvre ensuite `https://truenas.local:8443`. Le navigateur affichera un avertissement de certificat : c'est normal avec `tls internal`.

## Après avoir créé ton compte

Remets `SIGNUPS_ALLOWED: "false"` et redéploie l'app, sinon n'importe qui sur ton réseau peut créer un compte.

---

## English

Vaultwarden password manager, served over HTTPS on your local network by Caddy (internal certificate).

**Before installing:** create the `tank/vaultwarden` dataset (**Apps** preset), then in `compose.yaml` adjust `truenas.local` (in `DOMAIN` and the Caddyfile), `TZ`, and the `/mnt/tank/...` paths if your pool has another name.

**Install:** TrueNAS **Apps > Discover Apps > ⋮ > Install via YAML**, paste `compose.yaml`. Open `https://truenas.local:8443`; the certificate warning is expected with `tls internal`.

**After creating your account:** set `SIGNUPS_ALLOWED: "false"` and redeploy, otherwise anyone on your network can sign up.
